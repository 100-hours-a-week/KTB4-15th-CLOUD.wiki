

## 방식: binlog 위치 기반 Native 복제 + ProxySQL

## 0. 결정 사항과 이유

| 결정 | 이유 |
| --- | --- |
| **Native 복제**  | 같은 엔진 간 이동, 추가 인프라가 없고, 지연이 가장 짧다. |
| **위치 기반** | 구 RDS가 GTID OFF. 켜려면 Single-AZ 재부팅 2~3회 필요 → **위치 기반 복제 사용** |
| **ProxySQL로 전환**  | 전환 중 쿼리를 에러가 아니라 **수 초 대기**로 처리 |
| **RDS Blue/Green** | 전환 때 연결이 끊김(앱에서 에러), 전환 시점 제어 불가 |

## 1. 목표와 원칙

#### 목표

| 목표 | 방법 |
| --- | --- |
| 데이터 유실·중복 0 | binlog 위치를 정확히 기록하고, 쓰기 경로를 항상 하나로 유지 |
| 사용자 에러 0 | 전환 순간 쿼리를 **에러가 아니라 대기**시킴 (ProxySQL) |

#### 원칙

1. 앱 쓰기 경로는 항상 하나. 두 DB가 동시에 앱 쓰기를 받으면 같은 행 덮어쓰기, AUTO_INCREMENT 충돌, 이중 처리가 생기고 되돌릴 수 없다.
2. 위치(binlog 좌표) 3개를 정확히 기록한다. 
    1. 초기 복제 시작점
    2. 구 DB 마지막 쓰기 지점 
    3. 신 DB 시작 지점(롤백용)

---

## 2. 전체 구성

| 구성 요소 | 역할 |
| --- | --- |
| Spring | DB 주소 대신 ProxySQL(`proxysql:6033`)에 접속. DB가 바뀌어도 Spring 설정·재시작 불필요 |
| ProxySQL | 쓰기 대상 DB를 고르고, 전환 순간 쿼리를 붙잡아 둠 |
| 구 DB → 신 DB 복제 | 전환 전: 구 DB의 모든 변경을 신 DB가 실시간으로 따라감 |
| `cutover.sh` | 위 상태를 수 초 안에 실행하는 스크립트 |

---

## 3. 준비 단계

| 단계 | 작업 | 중단 |
| --- | --- | --- |
| 1 | 구 DB 준비: binlog 보존 72시간, `repl` 계정(`REQUIRE SSL`) | 없음 |
| 2 | ProxySQL 도입 | V1만 DB 제외 재시작 (롤링, 블루그린 배포 시 무중단으로 가능) |
| 3 | 리드 레플리카 생성 (신 DB) | 스냅샷 중 짧은 I/O 정지 가능 |
| 4 |   1. 레플리카 복제 중지
  2. 중지된 복제 위치 기록
  3. 승격 | 없음 |
| 5 | 신 DB에서 `rds_set_external_source(..., 1)` → 으로 수동 복제 시작(외부 복제 연결 방식) | 없음 |
| 6 | 전환 (아래 [cutover.sh](http://cutover.sh/) 에서 상세 설명) | 수 초 쓰기 대기 |

### 3-1. 왜 리드 레플리카 생성 → 레플리카 복제 중지 → 기록 → 승격 → 수동복제 인가?

**사본은 RDS 기능으로 무중단으로 만들고, 데이터 사본과 정확히 맞는 binlog 위치를 얻은 다음, 전환과 롤백을 우리가 원하는 시점에 직접 제어하기 위해서입니다.**

1. **리드 레플리카 생성**: 덤프 방식은 데이터와 위치를 맞추려면 구 DB에 전역 잠금을 걸어야 하고, 그동안 서비스 쓰기가 멈춥니다. 리드 레플리카는 RDS가 스냅샷으로 사본을 만들기 때문에 구 DB에 미치는 영향이 거의 없습니다.
2. **복제 중지 → binlog 위치 기록**: 복제를 멈추면 데이터가 고정되고, 그 데이터가 구 DB binlog의 어디까지 반영했는지를 정확히 읽을 수 있습니다. 승격하면 이 정보가 사라지기 때문에 승격 전에 기록해야 합니다.
3. **승격**: RDS가 관리하는 레플리카 상태로는 쓰기를 받으려면 수 분짜리 승격을 거쳐야 합니다. 이러면 전환 단계에서 승격을 하게 된다면 대기 시간이 길어집니다.
4. **수동 복제**: 승격하는 동안에도 구 DB의 변경은 계속 쌓입니다. 이 데이터를 다시 수동 복제 설정으로 따라갑니다.
5. 이러면 전환할 준비가 완료됩니다. 

### 3-2. 왜 mysqldump를 안 쓰는가?

| 방법 | 한 쌍을 얻는 방식 | 구 DB 영향 |
| --- | --- | --- |
| 덤프 (`mysqldump`) | 덤프하는 동안 데이터가 바뀌면 위치와 맞지 않는다.  `--single-transaction --source-data`는 위치를 읽는 순간 전역 읽기 잠금(`FLUSH TABLES WITH READ LOCK`)을 건다. 이 잠금은 **실행 중인 쓰기가 끝날 때까지 기다리고, 기다리는 동안 새 쓰기도 모두 막는다.** 잠금을 못 쓰면 덤프하는 내내 앱 쓰기를 멈춰야 한다 | 긴 쓰기·트랜잭션이 있으면 그만큼 구 DB 쓰기가 멈춤. 덤프 읽기 부하, 덤프·적재 시간은 데이터 크기에 비례 |
| 리드 레플리카 | RDS가 스냅샷으로 사본을 만들고 복제를 연결한다. 복제를 멈추면 사본 = 멈춘 위치까지 반영된 상태로 고정되고, 그 값은 `SHOW REPLICA STATUS`로 읽는다 | 스냅샷 시작 순간 짧은 I/O 정지만 (Single-AZ) |

#### 1. `mysqldump`가 오래 걸리는 이유 (애플리케이션 레이어)

`mysqldump`는 데이터베이스 엔진(MySQL Server)에 접속하여 **SQL 쿼리문으로 데이터를 한 줄씩 읽어오는 방식**입니다.

- **동작 방식**: 서버 내부에서 모든 테이블을 일일이 순회하며 SELECT 쿼리를 날려 텍스트 파일로 뽑아냅니다.
- **시간이 오래 걸리는 이유**: 디스크에 저장된 raw 데이터를 그냥 복사하는 게 아니라, DB 엔진이 테이블을 스캔하고 파싱해서 텍스트로 변환하는 과정을 거치기 때문에 **데이터 양에 비례해 수십 분~수 시간**이 걸립니다. 이 시간 동안 락이나 트랜잭션 유지로 인해 서비스 쓰기가 지연됩니다.

#### 2. RDS 스냅샷이 짧은 이유 (스토리지 레이어)

RDS 스냅샷은 데이터베이스 엔진 내부를 거치지 않고, **AWS 클라우드 스토리지(EBS/Amazon Aurora 볼륨) 레벨**에서 동작합니다.

- **동작 방식**: 디스크에 저장된 블록(Block) 단위의 데이터 상태를 그대로 복제(Point-in-time snapshot)합니다.
- **빨리 끝나는 이유**: 데이터를 읽어서 텍스트로 변환하는 작업이 아니라, "현재 디스크 블록들의 스냅샷 메타데이터를 저장하라"고 스토리지 시스템에 명령을 내리는 것이기 때문에 물리적 복사 작업 자체가 백그라운드에서 비동기로 이루어집니다.

```sql

[구 DB (Source)]                                    [신 DB (RDS Replica)]
       │                                                      │
       │ 1. 스냅샷 생성 (구 DB 쓰기 영향 최소화)                      │
       ├─────────────────────────────────────────────────────►│ (스냅샷으로 신 DB 초기화)
       │                                                      │
       │ === 실시간 쓰기 작업 진행 중 (구 DB 멈추지 않음) ===          │
       │                                                      │
       │ -- binlog 기록 --                                     │
       │    ... 000855 ... 000856(Pos: 578) ... 000859 ...    │
       │                                                      │
       │                                                      │ 2. 복제 중지
       │                                                      │    rds_stop_replication()
       │                                                      │    (정확히 위치 000856:578에 고정)
       │                                                      │
       │                                                      │ 3. 위치 확인
       │                                                      │    SHOW REPLICA STATUS
       │                                                      │    (Relay_Source_Log_File & Exec_Source_Log_Pos 확인)
       │                                                      │
       │                                                      │ 4. 독립 인스턴스로 승격
       │                                                      │    replicate_source_db = null
       │                                                      │    (RDS 관리 복제 연결 해제)
       │                                                      │
       │ 5. 외부 복제 연결    ───────────────────────────────────┤
       │    rds_set_external_source('구DB', ..., '000856', 578, 1)
       │    rds_start_replication()                           │
       │                                                      │
       └─────────────────────────────────────────────────────►│
          (신 DB가 000856:578 이후의 변경분을 이어서 받아 동기화)
```

```sql
[구 DB (Source)]                                    [신 DB (새 RDS)]
       │                                                      │
       │ 1. 덤프 명령 실행 (예: mysqldump --single-transaction --source-data=2)
       ├──────────────────────────────────────────────────────┤
       │                                                      │
       │ 2. Binlog 위치(이정표) 획득 및 기록                        │
       │    (백업 파일 상단에 "mysql-bin.000856, Pos: 578" 기록).  │
       │                                                      │
       │ 3. 데이터 덤프 파일 생성 진행 (데이터 크기에 비례해 소요)         │
       │    ⚠️ [주의] 이 과정이 길어질수록 구 DB의 쓰기 작업이           │
       │        대기하거나 부하를 받음                              │
       │                                                      │
       │ 4. 덤프 완료 및 트랜잭션 락 해제                            │
       │                                                      │
       │                                                      │ 5. 덤프 파일 적재 (Import)
       │                                                      ├─────────────────────────►
       │                                                      │    (구 DB의 특정 시점 데이터가
       │                                                      │     신 DB에 그대로 채워짐)
       │                                                      │
       │                                                      │ 6. 외부 복제 연결 설정
       │                                                      │    rds_set_external_source('구DB', ..., '000856', 578, 1)
       │                                                      │    rds_start_replication()
       │                                                      │
       └─────────────────────────────────────────────────────►│
          (신 DB가 000856:578 이후의 변경분을 이어서 받아 동기화)
```

---

## 4. 전환: `cutover.sh` 상세

```
./cutover.sh dev <TARGET> [--check]
```

- **SOURCE**: ProxySQL hostgroup 10에서 지금 `ONLINE`인 DB (자동 판별)
- **TARGET**: 전환할 DB (인자). SOURCE를 복제 중이어야 함

### 4-1. 전환 단계

**[1] SOURCE → `OFFLINE_SOFT`** 

[ProxySQL]

```sql
UPDATE mysql_servers SET status='OFFLINE_SOFT' WHERE hostgroup_id=10 AND hostname='<SOURCE>';
LOAD MYSQL SERVERS TO RUNTIME;
```

- 이 순간부터 새 쿼리는 어떤 DB에도 가지 않고 ProxySQL에서 대기한다 (hostgroup에 ONLINE 없음).
- 이미 실행 중인 쿼리·트랜잭션은 SOURCE에서 끝까지 수행된다.

**[2a] 연결 반납·실행 중 작업 0 대기 (최대 10초)** — 0.2초 간격으로 확인 

[ProxySQL][구 DB]

| 조건 | 확인 방법 |
| --- | --- |
| ProxySQL이 SOURCE 연결을 모두 반납 | `stats_mysql_connection_pool`의 `SUM(ConnUsed) = 0` |
| SOURCE에 열린 트랜잭션 없음 | `information_schema.innodb_trx` (자기 연결 제외) = 0 |
| SOURCE에 실행 중인 앱 쿼리 없음 | `processlist`에서 앱 계정(관리자·`repl`·`rdsadmin`·`event_scheduler`·`system user` 제외)의 `command <> 'Sleep'` = 0 |
- **사용 중인 연결은 끊지 않는다.** 확인과 끊기 사이에 시작된 쿼리를 끊으면 "DB에는 커밋됐는데 앱은 에러로 받는"(결과 불명) 경우가 생길 수 있기 때문이다.
- 10초 안에 0이 안 되면 원복 (세션 고정이 남아 있는 경우 등).

**[2b] SOURCE → `OFFLINE_HARD`**

[ProxySQL]

- [2a]를 통과했으므로 남아 있는 것은 놀고 있는 연결(`ConnFree`)뿐 → 앱 에러 없이 닫힌다.
- TARGET은 아직 OFFLINE이라 새 쿼리는 계속 대기한다.

**[2c] 펜스 확인 (최대 5초)**

[구 DB]

- SOURCE `processlist`의 앱 계정 연결 수 = 0, `innodb_trx` = 0
- 이 시점부터 **SOURCE에 앱 쓰기가 들어올 경로가 없다** (ProxySQL은 보내지 않고, 앱이 직접 붙은 연결도 없음).

**[3] 중단 위치 기록** 

[구 DB]

1. 구 DB(Source)에서 위치 확인 및 스크립트 내부 변수로 저장

```sql
SHOW BINARY LOG STATUS;          -- ② = (File, Position)
```

1. 신 DB(Target)에서 해당 위치까지 반영했는지 확인

```sql
SELECT SOURCE_POS_WAIT('<② File>', <② Position>, 10);
-- TARGET의 SQL 스레드가 SOURCE 좌표 ②까지 실행을 마칠 때까지 기다리는 함수입니다.
```

**[4] 시작 위치 기록 (백업 용) + TARGET 복제 중지·해제**

[신 DB]

```sql
SHOW BINARY LOG STATUS;                  -- TARGET: ③ = 신 쓰기 대상의 시작 위치
CALL mysql.rds_stop_replication;         -- 약 3초 (쓰기 대기의 대부분) -> 개선할 점
CALL mysql.rds_reset_external_source;    -- TARGET의 복제 설정 삭제
```

- TARGET에서 복제를 끊는 이유: 이제 TARGET이 원본이 되므로, SOURCE에서 오는 복제가 남아 있으면 안 된다.

**[5] TARGET → `ONLINE`**

[ProxySQL]

```sql
REPLACE INTO mysql_servers (hostgroup_id, hostname, port, use_ssl, max_connections, status)
  VALUES (10, '<TARGET>', 3306, 1, 100, 'ONLINE');
DELETE FROM mysql_servers WHERE hostgroup_id=10 AND hostname='<SOURCE>';
LOAD MYSQL SERVERS TO RUNTIME;   -- ← 실제 전환 시점
SAVE MYSQL SERVERS TO DISK;
```

- `LOAD`하는 순간 대기하던 쿼리가 TARGET에서 실행된다. 앱 입장에서는 그 쿼리들이 약 4초 늦게 응답한 것뿐이다.

---

## 5. 다음: 부하 리허설

사용자 요청이 계속 들어오는 상황을 확인한다. 

```
부하 머신(같은 리전 EC2, k6) ──HTTPS──▶ dev.lookddak.com ─▶ Spring ─▶ ProxySQL ─▶ 쓰기 대상 DB
    T+0 부하 시작 ── T+3분 전환 ── T+7분 롤백 ── T+12분 종료 → 검증
```

| 측정 | 기대 |
| --- | --- |
| 전환·롤백 시각의 응답 시간 | 약 4초 튐, 그 외 구간은 기준 측정과 같음 |
| HTTP 실패·`stats_mysql_errors` | 0 |
| 클릭 카운터 (`product 1`) | DB `click_count` 증가량 = k6 `clicks_ok`, 두 DB 같음 |
| refresh token 교체 | 재로그인(`relogins`) 0 |
| `verify-sync.sh` | 모든 테이블 일치 |