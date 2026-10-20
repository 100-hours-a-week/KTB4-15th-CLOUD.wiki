# 데이터 정합성 측정 방법

## 1. 정합성 측정 기준


목록 | 질문 | 깨지면 생기는 일
-- | -- | --
1 | 성공 응답을 받은 쓰기가 DB에 있는가 (유실 없음) | 사용자는 저장됐다고 알고 있는데 데이터가 없음
2 | 쓰기가 한 번만 반영됐는가 (중복 없음) | 카운터·잔액이 요청보다 많이 바뀜


<!-- notionvc: ddc1dae7-713c-428f-8ebc-a61d74153590 -->

## 2. 전체 흐름

```
          [부하 머신 / 로컬]                         [dev EC2]
1. k6 부하 (3분)
   - 요청마다 결과(상태 코드)와 태그를 CSV로 기록          2. T+1분 30초 cutover
 
3. 앱이 성공으로 받은 것 (기댓값)
             └─────────────────────────────────▶ 4. 기댓값 vs DB 실제 값 비교
```

---

## 3. 앱 결과와 DB 비교

<h3>3-1. 왜 일반 API 결과만으로는 안 되나</h3>
<p>일반 쓰기는 &quot;성공 응답을 받았다&quot;만 알고 &quot;DB에 어떤 값이 있어야 하는지&quot;를 모른다. 그래서 <strong>기대값을 정확히 계산할 수 있는 쓰기 두 가지</strong>를 부하에 넣었다.</p>

쓰기 | 성질 | 검증할 수 있는 것
-- | -- | --
채팅방 제목 변경 (PATCH /chat-rooms/{id}) | 덮어쓰기 (멱등) | 최종 값 = 마지막 성공 요청의 값 → 유실
상품 클릭 (POST /products/1/purchase-link-clicks) | click_count + 1 (누적, 비멱등) | 증가량 = 성공 응답 수 → 유실과 중복


<h3>3-2. 회원 가입(기각)</h3>
<p><strong>응답 시간이 DB가 아니라 CPU에 묶입니다.</strong></p>
<p>가입은 비밀번호 해시(BCrypt류)를 계산하는데, 이 계산은 일부러 느리게 설계된 CPU 작업입니다.</p>
<ul>
<li>초당 수십 건을 보내면 Spring 서버(t4g.medium)의 CPU가 먼저 한계에 닿습니다.</li>
<li>이번 측정에서 최대 응답 2.7~3.2초는 부하 구간이 아니라 setup 단계(가입·로그인)에서 나왔습니다.</li>
<li>따라서 제외합니다.</li>
</ul>

### 3-3. 채팅방 제목 수정(승인)

**k6 쪽 설계 (`loadtest.js`)**

- VU(가상 사용자) 하나 = 테스트 계정 하나 = 채팅방 하나. 한 채팅방을 바꾸는 주체는 VU 하나뿐이다
- VU 안의 요청은 순서대로 하나씩 나간다(이전 응답을 받아야 다음 요청). 그래서 한 채팅방에 대한 쓰기 순서 = VU의 반복 순번
- 제목은 요청마다 고유값 `lt-<VU번호>-<반복순번>` (예: `lt-3-957`)
    - → DB 값만 보고 어느 요청이 마지막으로 반영됐는지 알 수 있다
- 요청마다 k6 CSV에 태그 `room`, `title`과 응답 상태 코드가 남는다

→ **마지막으로 성공 응답을 받은 제목 = DB 최종 값이어야 한다.**

### 3-4. 클릭 카운터(승인)

**k6 쪽**: 클릭 응답마다 `clicks_ok`(2xx) 또는 `clicks_not_ok`(그 외·타임아웃)를 센다. 여러 VU가 같은 상품 1을 누르므로 집계로만 비교한다.

**시작값**: 부하 전에 DB의 `click_count`를 기록 (5차: 7,151).

**판정**: 증가량 = 현재 `click_count` − 시작값

<h2>4. 결과</h2>

>API 요청 7,240건 중 실패 0건. 컷오버 동안 0.963초간 쿼리 처리가 멈췄지만 에러 없이 대기했다가 신 DB에서 실행됐고, 데이터 유실·중복 0건, 두 DB 완전 일치.

항목 | 내용
-- | --
경로 | 로컬 k6 → dev.lookddak.com → nginx → Spring → ProxySQL → RDS MySQL
부하 | 초당 40건, VU 30 (새 계정 30개, 채팅방 67~96 전용)

<h3>4-1. 채팅방 제목이 마지막 수정으로 변경된 것 확인</h3>
<p><strong>방법</strong>: k6 원본 CSV에서 채팅방별로 마지막으로 성공(2xx)한 제목을 뽑고, 신·구 DB의 <code>SELECT id, title</code> 결과와 비교</p>

대상 | k6 마지막 성공 제목 = 신 DB = 구 DB | 판정
-- | -- | --
채팅방 67~96 (30개) | 30 / 30 일치 | 유실 0


<details><summary><h4>k6 CSV 추출 결과와 DB 조회 결과</h4></summary>

```
# k6 원본 CSV: 채팅방별 마지막 성공(2xx) 제목
$ gzcat r5.csv.gz | awk -F, '$1=="http_reqs" && $10=="chat_title" && $14 ~ /^2/ { split($18, kv, "&"); r=""; t=""; for (i in kv) { split(kv[i], p, "="); if (p[1]=="room") r=p[2]; if (p[1]=="title") t=p[2] } last[r]=t } END { for (r in last) print r, last[r] }' | sort -n
67 lt-1-235
68 lt-2-236
69 lt-3-235
70 lt-4-236
71 lt-5-237
72 lt-6-235
73 lt-7-237
74 lt-8-234
75 lt-9-229
76 lt-10-237
77 lt-11-237
78 lt-12-234
79 lt-13-234
80 lt-14-235
81 lt-15-235
82 lt-16-235
83 lt-17-236
84 lt-18-238
85 lt-19-234
86 lt-20-236
87 lt-21-236
88 lt-22-233
89 lt-23-237
90 lt-24-231
91 lt-25-234
92 lt-26-233
93 lt-27-235
94 lt-28-232
95 lt-29-235
96 lt-30-233

# 신 DB (구 DB도 30줄 모두 같은 값)
mysql> SELECT id, title FROM chat_room WHERE id BETWEEN 67 AND 96 ORDER BY id;
+----+-----------+
| id | title     |
+----+-----------+
| 67 | lt-1-235  |
| 68 | lt-2-236  |
| 69 | lt-3-235  |
| 70 | lt-4-236  |
| 71 | lt-5-237  |
| 72 | lt-6-235  |
| 73 | lt-7-237  |
| 74 | lt-8-234  |
| 75 | lt-9-229  |
| 76 | lt-10-237 |
| 77 | lt-11-237 |
| 78 | lt-12-234 |
| 79 | lt-13-234 |
| 80 | lt-14-235 |
| 81 | lt-15-235 |
| 82 | lt-16-235 |
| 83 | lt-17-236 |
| 84 | lt-18-238 |
| 85 | lt-19-234 |
| 86 | lt-20-236 |
| 87 | lt-21-236 |
| 88 | lt-22-233 |
| 89 | lt-23-237 |
| 90 | lt-24-231 |
| 91 | lt-25-234 |
| 92 | lt-26-233 |
| 93 | lt-27-235 |
| 94 | lt-28-232 |
| 95 | lt-29-235 |
| 96 | lt-30-233 |
+----+-----------+
```

</details>

<h3>4-2. 클릭 카운터 데이터 일치 확인</h3>

항목 | 값 | 출처
-- | -- | --
시작값 | 7,151 | 신 DB binlog, 부하 중 첫 클릭 변경의 변경 전 값 (@2=7151 → 7152 → 7153 …)
종료값 | 8,603 (신 DB = 구 DB) | SELECT click_count FROM product WHERE id = 1
증가량 | 1,452 | 8,603 − 7,151
k6 성공 응답 | 1,452 | k6 원본 CSV product_click 200


<p>→ <strong>증가량 = 성공 응답 수. 유실 0, 중복 0.</strong></p>

<details><summary><h4>DB 조회, binlog 변경 전 값</h4></summary>

```
# 신 DB / 구 DB
mysql> SELECT id, click_count FROM product WHERE id = 1;
+----+-------------+
| id | click_count |
+----+-------------+
|  1 |        8603 |
+----+-------------+
+----+-------------+
| id | click_count |
+----+-------------+
|  1 |        8603 |
+----+-------------+

# 신 DB binlog (mysqlbinlog -v), 상품 1 클릭 변경의 변경 전 행 (@2 = click_count)
### UPDATE `lookddak`.`product`
### WHERE
###   @1=1
###   @2=7151
### UPDATE `lookddak`.`product`
### WHERE
###   @1=1
###   @2=7152
### UPDATE `lookddak`.`product`
### WHERE
###   @1=1
###   @2=7153
```

</details>


<h3>4-3. 컷오버 중 쿼리 흐름 (ProxySQL 쿼리 로그)</h3>

확인 | 결과
-- | --
구 DB 마지막 쿼리 종료 | 10:18:12.622
신 DB 첫 쿼리 종료 | 10:18:13.585
그 사이에 끝난 쿼리 (어느 DB든) | 0건 → 0.963초 동안 쿼리 처리 정지, 두 DB가 동시에 쓰기를 받은 순간 없음
정지 구간에 들어온 쿼리 | 10건. 12.635 ~ 12.861에 시작, 13.585 ~ 13.605에 신 DB에서 정상 종료 (0.73 ~ 0.97초 대기)
에러 쿼리 | 0건 / DB로 간 쿼리 27,242건 (구 15,180, 신 12,062)

<ul>
<li>대기한 쿼리가 10건뿐인 이유: Spring 커넥션 풀(Hikari)이 10개라 ProxySQL에 동시에 들어올 수 있는 쿼리가 최대 10건이다. 나머지 요청은 Spring 안에서 연결을 기다렸다</li>
</ul>


<img width="1920" height="720" alt="Image" src="https://github.com/user-attachments/assets/719d2793-4067-42c0-8edf-0a9e5db1fb73" />


초별 쿼리를 실행한 DB. 파랑(구 DB) → 주황(신 DB), 겹치는 초 없음

<img width="1920" height="720" alt="Image" src="https://github.com/user-attachments/assets/512dc1d2-35e1-4466-83fa-aab8474f282d" />

컷오버 ±2초를 100ms 단위로 확대. 0.963초 공백 뒤 신 DB에서 몰려 실행

<img width="1920" height="720" alt="Image" src="https://github.com/user-attachments/assets/f1a7541c-3d6d-485b-bc29-3f1e72348898" />

쿼리별 소요 시간. 공백 직후 신 DB에서 1초 가까이 걸린 10건 = 대기했던 쿼리

<details><summary><h4>쿼리 로그 (query 필드 제거)</h4></summary>

```
== 구 DB 마지막 쿼리
{"client":"172.21.0.3:57956","digest":"0x695FBF255DBEB0DD","duration_us":4880,"endtime":"2026-10-16 01:18:12.621911","endtime_timestamp_us":1792113492621911,"errno":0,"event":"COM_QUERY","hostgroup_id":10,"rows_affected":0,"rows_sent":0,"schemaname":"lookddak","server":"lookddak-dev-mysql.xxxxxxxxxxxx.ap-northeast-2.rds.amazonaws.com:3306","starttime":"2026-10-16 01:18:12.617031","starttime_timestamp_us":1792113492617031,"thread_id":25328,"username":"lookddak_app"}
== 신 DB 첫 쿼리 (12.73에 들어와 0.85초 대기 후 신 DB에서 실행)
{"client":"172.21.0.3:57956","digest":"0x381189051821BA35","duration_us":850195,"endtime":"2026-10-16 01:18:13.584973","endtime_timestamp_us":1792113493584973,"errno":0,"event":"COM_QUERY","hostgroup_id":10,"rows_affected":0,"rows_sent":1,"schemaname":"lookddak","server":"lookddak-dev-v2-mysql.xxxxxxxxxxxx.ap-northeast-2.rds.amazonaws.com:3306","starttime":"2026-10-16 01:18:12.734778","starttime_timestamp_us":1792113492734778,"thread_id":25328,"username":"lookddak_app"}
== 0.5초 이상 걸린 쿼리: 10건 (전부 신 DB), errno != 0: 0건
시작                         종료                         소요(us)
2026-10-16 01:18:12.634971  2026-10-16 01:18:13.604505  969534
2026-10-16 01:18:12.658183  2026-10-16 01:18:13.599308  941125
2026-10-16 01:18:12.683769  2026-10-16 01:18:13.603411  919642
2026-10-16 01:18:12.710640  2026-10-16 01:18:13.603513  892873
2026-10-16 01:18:12.734778  2026-10-16 01:18:13.584973  850195
2026-10-16 01:18:12.759072  2026-10-16 01:18:13.603860  844788
2026-10-16 01:18:12.784173  2026-10-16 01:18:13.585800  801627
2026-10-16 01:18:12.808963  2026-10-16 01:18:13.605162  796199
2026-10-16 01:18:12.832425  2026-10-16 01:18:13.586661  754236
2026-10-16 01:18:12.860656  2026-10-16 01:18:13.588951  728295
```

</details>

<h3>4-4. 모든 쓰기가 신 DB에 적용됐는지 (쿼리 로그 ↔ 신 DB binlog)</h3>
<p>신 DB는 복제로 받은 변경도 자기 binlog에 남기고, 그 변경을 <strong>처음 실행한 DB의 server_id</strong>를 보존한다. 따라서 신 DB binlog 하나로 &quot;구 DB가 실행해 복제로 받은 쓰기&quot;와 &quot;신 DB가 직접 실행한 쓰기&quot;를 모두 셀 수 있다. 이를 쿼리 로그에서 센 쓰기와 쿼리 종류·실행 DB별로 맞춰 봤다.</p>

쓰기 | 구 DB 실행 (쿼리 로그 / binlog) | 신 DB 실행 (쿼리 로그 / binlog) | k6 성공
-- | -- | -- | --
채팅방 제목 UPDATE chat_room | 1,554 / 1,554 | 1,287 / 1,287 | 2,841
상품 클릭 UPDATE product | 789 / 789 | 663 / 663 | 1,452
토큰 발급 INSERT refresh_token | 438 / 438 | 313 / 313 | 갱신 719 + 로그인 30 (+ setup 2)
이전 토큰 폐기 UPDATE refresh_token | 406 / 406 | 313 / 313 | 719


<ul>
<li>집계 구간: 01:16:33.000 ~ 01:19:35 UTC (binlog을 초 단위로 읽어 쿼리 로그도 같은 구간으로 셈). binlog의 <code>mysql.rds_heartbeat2</code> 1행은 RDS 내부 쓰기라 제외</li>
<li>컷오버 경계: binlog의 server_id가 구 DB(2122607239) → 신 DB(358390045)로 바뀌는 지점이 <code>mysql-bin-changelog.000502</code> Pos 3631과 4436 사이 한 곳뿐이다</li>
</ul>

<img width="1920" height="832" alt="Image" src="https://github.com/user-attachments/assets/0fa05f10-460b-4c52-9b99-fe0f6d395e63" />

쓰기 종류마다 왼쪽(쿼리 로그)과 오른쪽(binlog) 막대의 높이·색 구간이 같다


→ **ProxySQL을 거친 쓰기는 컷오버 전후 어느 DB에서 실행됐든 하나도 빠짐없이 신 DB에 적용됐다.**

<details><summary><h4>신 DB binlog (SHOW BINLOG EVENTS, mysqlbinlog 집계)</h4></summary>

```
mysql> SHOW BINLOG EVENTS IN 'mysql-bin-changelog.000502' LIMIT 60;   (Table_map / Write_rows / Update_rows만)
 Pos    Event_type       Server_id    Info
  318   Table_map        2122607239   table_id: 151 (lookddak.product)
  401   Update_rows      2122607239   table_id: 151 flags: STMT_END_F
 1192   Table_map        2122607239   table_id: 105 (lookddak.refresh_token)
 1272   Write_rows       2122607239   table_id: 105 flags: STMT_END_F
 1385   Table_map        2122607239   table_id: 105 (lookddak.refresh_token)
 1465   Update_rows      2122607239   table_id: 105 flags: STMT_END_F
 1856   Table_map        2122607239   table_id: 149 (lookddak.chat_room)
 1935   Update_rows      2122607239   table_id: 149 flags: STMT_END_F
 2266   Table_map        2122607239   table_id: 149 (lookddak.chat_room)
 2345   Update_rows      2122607239   table_id: 149 flags: STMT_END_F
 2674   Table_map        2122607239   table_id: 151 (lookddak.product)
 2757   Update_rows      2122607239   table_id: 151 flags: STMT_END_F
 3548   Table_map        2122607239   table_id: 151 (lookddak.product)
 3631   Update_rows      2122607239   table_id: 151 flags: STMT_END_F
 4436   Table_map         358390045   table_id: 149 (lookddak.chat_room)
 4515   Update_rows       358390045   table_id: 149 flags: STMT_END_F
 4860   Table_map         358390045   table_id: 149 (lookddak.chat_room)
 4939   Update_rows       358390045   table_id: 149 flags: STMT_END_F
 5284   Table_map         358390045   table_id: 149 (lookddak.chat_room)
 5363   Update_rows       358390045   table_id: 149 flags: STMT_END_F
 5708   Table_map         358390045   table_id: 149 (lookddak.chat_room)
 5787   Update_rows       358390045   table_id: 149 flags: STMT_END_F
 6121   Table_map         358390045   table_id: 105 (lookddak.refresh_token)
 6201   Write_rows        358390045   table_id: 105 flags: STMT_END_F
 6314   Table_map         358390045   table_id: 105 (lookddak.refresh_token)
 6394   Update_rows       358390045   table_id: 105 flags: STMT_END_F

# mysqlbinlog --read-from-remote-server --start-datetime="2026-10-16 01:16:33" --stop-datetime="2026-10-16 01:19:35" --base64-output=DECODE-ROWS -v
# server_id·문장·테이블별 행 변경 수
2122607239 INSERT `lookddak`.`chat_message` 2
2122607239 INSERT `lookddak`.`chat_room` 2
2122607239 INSERT `lookddak`.`member` 2
2122607239 INSERT `lookddak`.`refresh_token` 438
2122607239 UPDATE `lookddak`.`chat_room` 1554
2122607239 UPDATE `lookddak`.`product` 789
2122607239 UPDATE `lookddak`.`refresh_token` 406
2122607239 UPDATE `mysql`.`rds_heartbeat2` 1
358390045 INSERT `lookddak`.`refresh_token` 313
358390045 UPDATE `lookddak`.`chat_room` 1287
358390045 UPDATE `lookddak`.`product` 663
358390045 UPDATE `lookddak`.`refresh_token` 313
```

</details>

<details><summary><h4>쿼리 로그 쓰기 집계 (digest·실행 DB별 rows_affected 합)</h4></summary>

```
# 조건: server 있음, errno = 0, rows_affected > 0, 종료 시각 01:16:33.000 ~ 01:19:35.000 UTC
# 괄호: 행 수가 같은 binlog 항목
digest              구 DB  신 DB
0x1A8F8B4E0E1E2708  1554   1287   (UPDATE chat_room)
0x621B6289B71FD094   789    663   (UPDATE product)
0x7675A55F5FAB86E9   438    313   (INSERT refresh_token)
0x0B91B4A62F5358DF   406    313   (UPDATE refresh_token)
0x7EBC92EC7DFB105B     2      0
0xBA61658EA097B978     2      0
0xF93F6C491B9AF652     2      0
```

</details>

### 4-6. 두 DB 일치 (CHECKSUM TABLE)

- 컷오버 후 구 DB가 신 DB를 역방향 복제로 따라오게 해 두었다 (롤백 경로). 구 DB 적용 위치 `000502:1343761`
- 이 상태에서 두 DB의 전체 15개 테이블 `CHECKSUM TABLE` → **15개 모두 같음**

<details><summary><h4>복제 상태, CHECKSUM TABLE</h4></summary>

```
# ProxySQL 쓰기 대상
| hostgroup_id | hostname                                                            | status |
| 10           | lookddak-dev-v2-mysql.xxxxxxxxxxxx.ap-northeast-2.rds.amazonaws.com | ONLINE |

# 구 DB: SHOW REPLICA STATUS
                  Source_Host: lookddak-dev-v2-mysql.xxxxxxxxxxxx.ap-northeast-2.rds.amazonaws.com
        Relay_Source_Log_File: mysql-bin-changelog.000502
           Replica_IO_Running: Yes
          Replica_SQL_Running: Yes
          Exec_Source_Log_Pos: 1343761
        Seconds_Behind_Source: 0
# 신 DB: SHOW BINARY LOG STATUS
| mysql-bin-changelog.000502 |  1343761 |

# CHECKSUM TABLE (신 DB / 구 DB 동일)
+-------------------------------------+------------+------------+
| Table                               | 신 DB      | 구 DB      |
+-------------------------------------+------------+------------+
| lookddak.chat_message               | 1400712942 | 1400712942 |
| lookddak.chat_room                  | 1205327986 | 1205327986 |
| lookddak.fitting_candidate          |          0 |          0 |
| lookddak.fitting_job                |          0 |          0 |
| lookddak.fitting_job_product        |          0 |          0 |
| lookddak.fitting_result             |          0 |          0 |
| lookddak.fitting_temp_result        |          0 |          0 |
| lookddak.full_body_image_validation |          0 |          0 |
| lookddak.member                     | 3567014913 | 3567014913 |
| lookddak.member_profile             | 2309106764 | 2309106764 |
| lookddak.product                    |  968766567 |  968766567 |
| lookddak.recommendation             |  428020363 |  428020363 |
| lookddak.recommendation_product     |  767738760 |  767738760 |
| lookddak.refresh_token              | 1782734243 | 1782734243 |
| lookddak.wishlist                   |          0 |          0 |
+-------------------------------------+------------+------------+
```

</details>

<h3>4-7. 사용자 영향 (k6)</h3>

항목 | 결과
-- | --
HTTP 실패 | 0 / 7,240 (setup 포함)
응답 시간 | 평소 p50 약 20ms, 컷오버 초 최대 1,180ms
Spring 로그 에러 | 0건


<img width="1920" height="800" alt="Image" src="https://github.com/user-attachments/assets/0cd08568-10b1-4846-9c6f-18cd698f95fa" />

3분 동안 응답 시간. 시작 직후 튐(1,887ms)은 VU 30개 첫 로그인 워밍업, 컷오버 튐은 1,180ms

<details><summary><h4>k6 요청 이름·상태 코드별 개수, 종료 요약</h4></summary>

```
$ gzcat r5.csv.gz | awk -F, '$1=="http_reqs" {n[$10" "$14]++} END {for (k in n) print k, n[k]}' | sort
auth_refresh 200 719
chat_rooms 200 1026
chat_title 200 2841
login 200 60
member_me 200 1082
product_click 200 1452
setup 201 60

# k6 종료 요약 (summary.json)
http_req_failed: passes 0, fails 7240, value 0
http_reqs: count 7240
clicks_ok: count 1452
```

</details>