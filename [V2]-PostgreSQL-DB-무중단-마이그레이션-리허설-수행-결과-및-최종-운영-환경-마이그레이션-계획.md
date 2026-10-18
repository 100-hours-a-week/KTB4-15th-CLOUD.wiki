# 제1부. 사전 설계 및 리허설 환경 구성

<details>
<summary><h2>1. 리허설 구조</h2></summary>


| 구분 | 데이터·부하 | 리허설 내용 | 핵심 합격 기준 |
| --- | --- | --- | --- |
| **사전 준비** | 현재 데이터 | Dev RDS 준비, PgBouncer 투입·재시작 리허설, 복제 연결, 측정 도구(pgbench·k6·복제/정합성 쿼리), | PgBouncer 기능 정상, PAUSE 뒤 PG 재시작 실패 0건 (**PAUSE 구간 안에 들어간 요청 포함**), 복제·롤백 준비 완료 |
| **R1 작은 부하** | 원본 크기 데이터<br>· 쓰기 pgbench 약 2~5 TPS<br>· 읽기 k6 약 10 RPS | 초기 복사 → PAUSE 전환 → 역복제 → 롤백<br>· 전환 전에 만든 대화를 전환 후 앱으로 불러오기 | Runbook 그대로 성공(즉석 수정 시 재실행)<br>· 전환·롤백 구간 실패 0건<br>· 유실·중복·덮어쓰기 0건<br>· PAUSE 시점 체크섬 일치<br>· 전환 후 RDS 신규 쓰기 PK 충돌 0건<br>· PAUSE 시간과 복제 지연은 **기록만**(R2 기준값) |
| **R2 큰 부하** | 대량 데이터(상품 5만·체크포인트 100만)<br>· 쓰기 TPS 단계 상승(예: 5 → 10 → 20)<br>· 읽기 k6 10~20 RPS | 전환을 가로지르는 긴 AI 작업<br>· **별도 실행**으로 긴 트랜잭션·복제 지연 주입 | R1 기준 전부<br>· 합의한 PAUSE 허용 시간 안에 전환, 연속 2회<br>· 사고 주입 실행은 "정해 둔 대로 멈췄는가"로 판정<br>· 단계별 결과로 **운영 작업 가능 부하 상한** 기록 |

</details>

<details>
<summary><h2>2. 리허설 사전 준비</h2></summary>


| 순서 | 준비 작업 | 핵심 내용 | 완료 기준 |
| --- | --- | --- | --- |
| 1 | Dev RDS 준비 | RDS 생성(`rds.logical_replication=1`은 만들 때 켜 둠)<br>· 운영 DB에서 뽑은 스키마로 pgvector·테이블·인덱스·권한을 만들어 둠 | 두 DB의 테이블 구조와 pgvector가 같음 |
| 2 | PgBouncer 투입 + 재시작 리허설(k6 켠 상태) | ① FastAPI를 PgBouncer 주소로 다시 띄우고 채팅·추천·사용량 기록을 써 봄<br>② 요청이 들어오는 중에 PAUSE → PG 재시작(`wal_level=logical`) → RESUME | 기능 정상<br>· ①에서 멈춘 시간 기록<br>· ②에서 실패 0건<br>· `SHOW wal_level` 결과가 logical(실패하면 R1로 가지 않고 방식 재검토) |
| 3 | 복제 연결 준비 | 복제 전용 계정<br>· 보안 그룹에서 RDS → EC2 접속 허용<br>· socat 중계 컨테이너로 포트 열기<br>· `max_slot_wal_keep_size` 한도 설정<br>· 롤백용 역방향 구독을 꺼 둔 상태로 미리 만들어 둠(`enabled=false`, `copy_data=false`) | 정방향 복제를 시작할 수 있음<br>· 역방향 구독이 만들어져 있음 |
| 4 | 측정 도구 준비 | k6 스크립트(요청마다 고유 ID) · 행 수·중복·벡터 검색 결과 비교 쿼리 · 사용량이 "처음 값 + 성공한 요청 수"와 같은지 비교 · 복제 지연 조회 | 유실·중복·멈춘 시간·복제 지연을 숫자로 잴 수 있음 |
| 5 | 기준·Runbook 확정 | PAUSE 허용 시간, 롤백 조건, 롤백 창 종료 조건(닫혀야 앱 이전 시작) · 전환 명령: PAUSE → 복제 지연 0 확인 → 시퀀스 맞추기 → RELOAD → RESUME → 역방향 복제 켜기 · 롤백은 같은 순서로 반대 방향 · 동결 범위(롤백 창 동안 V2를 RDS에 붙이지 않음) | 명령이 적혀 있고 그대로 실행할 수 있으면 R1 시작 |

### 2-1. Dev RDS 준비

- [x]  EC2 SG ↔ V2 Postgres RDS 보안그룹 규칙 추가
- [x]  pgvector 버전 조회
- [x]  계정 만들기
- [x]  pgvector 설치
- [x]  스키마 옮기기

작업은 다음과 같이 완료했다.

| 항목 | 출발지 | 도착지 |
| --- | --- | --- |
| 서버 | V1 Dev EC2 `lookddak-dev-app-v1` | RDS `lookddak-dev-postgresql` |
| PostgreSQL | Docker 컨테이너 `lookddak-postgresql` | AWS RDS |
| DB 이름 | `lookddak_ai` | `lookddak` |
| PostgreSQL 버전 | `16.15` | `16.15` |
| pgvector 버전 | `0.8.6` | `0.8.2` |
| 사용 스키마 | `public`, `langgraph` | `public`, `langgraph` |

#### 완료 작업 내역

| 작업 | 수행 내용 | 확인 결과 |
| --- | --- | --- |
| **EC2 → RDS 접속 허용** | EC2 보안그룹에서 RDS로 나가는 TCP 5432 연결을 허용하고, RDS 보안그룹에서 해당 EC2의 연결을 받도록 설정 | 실제 RDS 접속 성공 |
| **pgvector 버전 조회** | 원본 버전과 RDS에서 설치 가능한 버전 확인 | 원본 `0.8.6`, RDS `0.8.2` 확인 |
| **계정 만들기** | 앱 계정과 복제 계정을 분리하고 필요한 권한 부여 | 두 계정 생성 및 역할 설정 확인 |
| **pgvector 설치** | RDS의 `lookddak` DB에서 `vector` 확장을 `public`에 활성화 | `0.8.2` 설치 및 거리 계산 결과 `0` 확인 |
| **스키마 옮기기** | V1 Dev에서 데이터 없이 테이블 구조만 추출해 RDS에 복원 | 복원 종료 코드 `0`, 객체와 권한 확인 완료 |

**보안 그룹 추가 규칙**

| 보안그룹 | 방향 | 허용 대상 |
| --- | --- | --- |
| EC2 `sg-07f9e743bc8b52fc3` | 아웃바운드 | RDS SG `sg-0e95dfd3170f6db68`의 TCP 5432 |
| RDS `sg-0e95dfd3170f6db68` | 인바운드 | EC2 SG `sg-07f9e743bc8b52fc3`에서 오는 TCP 5432 |

**계정 및 권한 설정**

| 계정 | 용도 | 설정한 권한 |
| --- | --- | --- |
| `lookddak_admin` | 관리자·구조 복원 작업 | 복원한 테이블과 시퀀스의 소유자 |
| `lookddak_app` | 앱의 DB 사용 | DB 접속, 스키마 사용, 테이블 읽기·쓰기, 시퀀스 사용. `langgraph`에는 객체 생성 권한도 부여 |
| `lookddak_migration` | 복제 연결 | DB 접속, 스키마 사용, 복제 대상 테이블 읽기, `rds_replication` 역할 |

**복원한 테이블**

| 스키마 | 테이블 | 용도 |
| --- | --- | --- |
| `public` | `products` | 상품 정보와 검색용 벡터 |
| `public` | `usage_amount` | 사용량 기록 |
| `langgraph` | `checkpoints` | 대화 상태 |
| `langgraph` | `checkpoint_blobs` | 체크포인트 데이터 |
| `langgraph` | `checkpoint_writes` | 중간 처리 기록 |
| `langgraph` | `checkpoint_migrations` | 체크포인터 구조 변경 이력 |

### 2-2. PgBouncer 투입 + 재시작 리허설

#### 1. 작업 목적

PgBouncer 주입 및 PG 재시작을 PAUSE 뒤로 숨겨지는지를 검증하는 작업을 수행한다.

```
변경 전: FastAPI → PostgreSQL

변경 후: FastAPI → PgBouncer → PostgreSQL
```

이번 작업에서는 다음 내용을 확인했다.

- FastAPI가 PgBouncer를 통해 PostgreSQL에 연결
- PgBouncer의 `transaction` 모드에서 기존 DB 기능의 정상 동작 여부
- PostgreSQL 재시작 중 요청을 잠시 대기시킬 수 있는지
- 논리 복제에 필요한 `wal_level=logical` 적용

k6 대신 FastAPI 컨테이너에서 초당 약 1회의 `SELECT 1`을 실행했다. 이는 서버 성능을 측정하는 부하 테스트가 아니라, PAUSE 중 쿼리의 대기와 실패 여부를 확인하기 위한 저강도 관찰 테스트의 목적을 지닌다.

> **transaction mode:** 트랜잭션이 시작될 때만 DB 실제 커넥션을 할당하고, 트랜잭션이 끝나면(Commit/Rollback) 즉시 커넥션을 회수하여 다른 클라이언트에게 넘겨주는 방식

pgBouncer의 트랜잭션 모드는 HAProxy와 달리 TCP 연결 레벨이 아닌 **트랜잭션 종료 시점을 트래킹하기 때문에 쿼리를 실행 도중에 자르지 않고 트랜잭션의 경계에서 안전하게 중지시킬 수 있다는 장점**이 있다.

wal_level은 변경 로그를 얼마나 구체적으로 기록할지에 대한 설정 정도이다.

| 설정 | 기록 수준 | 주요 용도 |
| --- | --- | --- |
| `minimal` | 복구에 필요한 최소 정보 | 일부 특수 환경 |
| `replica` | 물리 복제와 장애 복구에 필요한 정보 | 읽기 복제본, PITR |
| `logical` | 변경 내용을 논리적으로 해석할 수 있는 추가 정보 | 논리 복제, CDC |

상위 단계는 하위 단계에 필요한 정보를 포함합니다. 따라서 `logical`도 장애 복구와 물리 복제에 필요한 정보는 유지한다.

#### 2. 사전 기능 검증

FastAPI의 PostgreSQL 연결 주소가 Pgbouncer를 가리키고 있는 상황에서, `transaction` 모드로 동작하며 다음 기능을 검증했다.

| 검증 항목 | 결과 |
| --- | --- |
| Prepared statement 백엔드 전환 | 정상 |
| LangGraph 체크포인트 쓰기·읽기 | 10회 성공 |
| pgvector 상품 추천 검색 | 30회 성공 |
| 사용량 기록 UPSERT | 10회 성공 |
| 테스트 데이터 정리 | 모두 ROLLBACK |
| 관련 오류 로그 | 없음 |

따라서 채팅 상태 저장, 상품 추천, 사용량 기록에 필요한 PostgreSQL 기능은 PgBouncer를 거쳐도 정상 동작한다고 판단했다.

#### 3. 첫 번째 재시작 시도

진행 순서는 다음과 같다.

```
연속 DB 쿼리 시작
→ PgBouncer PAUSE
→ PostgreSQL 재시작
→ wal_level 확인
→ PgBouncer RESUME
```

`PAUSE` 실행 후 `SHOW DATABASES`에서 `paused=1` 을 확인해 PgBouncer가 PostgreSQL로 새 쿼리를 전달하지 않고 대기시키는 상태를 유지하는지 확인했다.

> **[이미지 위치]** PgBouncer PAUSE 적용과 연속 DB 쿼리 관찰

PgBouncer PAUSE 적용과 연속 DB 쿼리 관찰

그 이후 PostgreSQL의 `wal_level`을 `replica`에서 `logical`로 변경하고 재시작했다.

```
재시작 시작: 2026-10-14 19:50:09 KST
준비 완료: 2026-10-14 19:50:23 KST
재시작 시간: 약 14초
```

재시작 이후 설정은 다음과 같다.

```
wal_level=logical
max_replication_slots=10
max_wal_senders=10
pending_restart=false
```

따라서 논리 복제에 필요한 PostgreSQL 설정은 정상적으로 적용됐다.

> **[이미지 위치]** image.png

다만 첫 번째 시도에서는 PgBouncer의 `query_wait_timeout`은 120초 설정으로 인해 연결이 종료되는 에러가 발생했다. **PostgreSQL 자체 재시작은 약 14초**였지만, PAUSE 상태에서 여러 확인 명령을 수동으로 실행하면서 전체 PAUSE 시간이 약 2분 30초까지 늘어났다. 이 때문에 쿼리가 120초 제한을 초과했다.

이를 바탕으로 절차를 다음과 같이 변경했다.

```
기존:
PAUSE → 여러 수동 점검 → 재시작 → 여러 점검 → RESUME

개선:
사전 점검 완료 → PAUSE → 즉시 재시작
→ PG 준비 확인 → wal_level 확인 → 즉시 RESUME
→ 상세 점검은 RESUME 후 수행
```

#### 4. 재검증

다음과 같은 절차로 수행했다.

```
PAUSE
→ PostgreSQL 재시작
→ pg_isready
→ wal_level 확인
→ SELECT 1
→ RESUME
```

결과는 다음과 같다.

| 확인 항목 | 결과 |
| --- | --- |
| PgBouncer PAUSE | 성공 |
| PostgreSQL 재시작 | 성공 |
| `wal_level` | `logical` |
| PgBouncer RESUME | 성공 |
| 최종 `paused` 상태 | `0` |
| 관찰 쿼리 실패 | 0건 |
| 최대 쿼리 응답 시간 | 0.166초 |
| PAUSE~RESUME 측정값 | 약 1초 |
| 최종 FastAPI DB 연결 | 성공 |

> **[이미지 위치]** 개선된 절차 재검증 — 실패 0건 및 정상 복구

개선된 절차 재검증 — 실패 0건 및 정상 복구

#### 5. 최종 결론

절차를 개선한 뒤 재검증한 결과는 다음과 같다.

```
관찰 쿼리 실패: 0건
관찰된 최대 쿼리 응답 시간: 0.166초
PAUSE~RESUME 명령 수행 시간: 약 1초
wal_level: logical
PgBouncer paused 상태: 0
FastAPI 컨테이너의 신규 DB 연결: 정상
```

- `paused=1`: 해당 DB가 일시정지 상태
- `paused=0`: `RESUME`이 적용되어 정상 요청 처리 상태

따라서 **PgBouncer와 PostgreSQL 연결 계층에 대한 사전 검증은 통과**로 판정하며, R1 기본 리허설로 진행할 수 있다.

이번 결과로 확인된 흐름은 다음과 같다.

1. PgBouncer가 `PAUSE` 명령을 정상적으로 처리했다.
2. PostgreSQL을 재시작하고 `wal_level=logical` 적용을 확인했다.
3. `RESUME` 후 `paused=0`으로 정상 복귀했다.
4. FastAPI 컨테이너에서 PgBouncer를 거쳐 새 DB 연결과 쿼리가 성공했다.

다만 이번 테스트는 실제 HTTP 요청이나 k6를 사용한 동시 요청 시험이 아니다. R1에서는 실제 API 요청, 데이터 유실·중복, 역복제와 롤백까지 추가로 검증을 시행한다.

### 2-3. 복제 연결 준비

EC2에서 Docker 컨테이너로 운영 중인 PostgreSQL과 Dev RDS PostgreSQL 사이에 논리 복제를 구성하기 위한 사전 작업을 완료했다. 정방향 복제는 EC2 데이터를 RDS로 옮기는 용도이며, 역방향 복제는 전환 이후 문제가 발생했을 때 RDS의 신규 데이터를 기존 EC2 PostgreSQL로 되돌리기 위한 롤백 용도다.

#### 1. EC2 PostgreSQL 복제 전용 계정 구성

EC2 컨테이너 PostgreSQL에 `lookddak_migration` 복제 전용 계정을 생성했다. 애플리케이션 계정과 복제 계정을 분리해 복제 작업에 필요한 권한만 부여했다.

| 권한 | 설명 |
| --- | --- |
| `LOGIN` | 이 계정으로 PostgreSQL에 로그인할 수 있음 |
| `REPLICATION` | 복제 슬롯을 사용하고 데이터 변경 내용을 받을 수 있음 |
| 테이블 `SELECT` | 최초 복사 때 기존 데이터를 읽을 수 있음 |
| DB `CONNECT` | `lookddak_ai` 데이터베이스에 접속할 수 있음 |
| 스키마 `USAGE` | `public`, `langgraph` 안의 테이블에 접근할 수 있음 |

PostgreSQL 공식 문서에서도 복제 연결에 `LOGIN`과 `REPLICATION`, 최초 데이터 복사에 테이블 `SELECT`를 요구한다. 복제 대상 6개 테이블에 대한 조회 권한을 확인했으며, 불필요한 `SUPERUSER`, 데이터 변경 및 DB 생성 권한은 부여하지 않았다. 

https://www.postgresql.org/docs/16/logical-replication-security.html

#### 2.EC2와 RDS 보안 그룹 연결 설정

논리 복제는 데이터를 받는 쪽의 `subscription`이 데이터를 제공하는 쪽의 `publication`으로 접속하는 구조다. 이에 따라 TCP 5432 포트를 기준으로 양방향 연결 경로를 준비했다.

| 복제 방향 | 연결 시작 위치 | 보안 그룹 경로 |
| --- | --- | --- |
| 정방향: EC2 → RDS | RDS | RDS 아웃바운드 → EC2 인바운드 |
| 역방향: RDS → EC2 | EC2 | EC2 아웃바운드 → RDS 인바운드 |

#### 3. 컨테이너 PostgreSQL 사설 포트 개방

RDS가 EC2 PostgreSQL에 직접 접속할 수 있도록 Docker Compose의 `ports` 설정을 사용했다.

```
ports:
  "${POSTGRES_BIND_IP:?POSTGRES_BIND_IP is required}:5432:5432"
```

설정 반영을 위해 PostgreSQL 컨테이너만 재생성했고, 기존 데이터 볼륨을 그대로 사용했다. 재생성 후 PostgreSQL·PgBouncer·FastAPI의 정상 상태와 사설 IP를 통한 DB 연결을 확인했다.

#### 4. 복제 슬롯의 WAL 보관 한도 설정

EC2 PostgreSQL의 `max_slot_wal_keep_size`는 기본값 `-1`, 즉 무제한 상태였다. 이 상태에서는 RDS 복제가 장시간 중단될 경우 복제 슬롯이 필요한 WAL을 계속 보관해 EC2 디스크가 가득 찰 수 있다.

이를 방지하기 위해 다음과 같이 최대 보관량을 `2GB`로 설정했다.

해당 설정은 PostgreSQL 설정 reload만으로 반영했으며 재시작은 필요하지 않았다. 한도를 초과할 정도로 복제가 오래 중단되면 디스크를 보호하는 대신 복제 슬롯이 사용할 수 없게 되어 재동기화가 필요할 수 있다.

> **[이미지 위치]** `max_slot_wal_keep_size` 2GB 설정

`max_slot_wal_keep_size` 2GB 설정

#### 5. 정방향·역방향 Publication과 Subscription 준비

복제 방향에 맞춰 양쪽 PostgreSQL에 publication과 subscription을 구성했다.

| 방향 | Publication | Subscription |
| --- | --- | --- |
| 정방향 EC2 → RDS | EC2 `lookddak_pg_forward_pub` | RDS `lookddak_pg_forward_sub` |
| 역방향 RDS → EC2 | RDS `lookddak_pg_rollback_pub` | EC2 `lookddak_pg_rollback_sub` |

최종 검증 결과 RDS의 정방향 subscription이 EC2 컨테이너 PostgreSQL에 연결했고, EC2의 역방향 subscription도 RDS에 연결했다. 양쪽 연결 정의는 준비됐지만 subscription이 비활성 상태이므로 초기 데이터 복사와 실시간 변경 데이터 복제는 아직 시작되지 않았다.

### 2-4. 측정 도구 준비

리허설에서 **”끊기지 않았는가(무중단)”**와 **”데이터가 맞는가(정합성)”**를 숫자로 판정하기 위해 아래 다섯 가지를 준비한다.

| 번호 | 무엇을 보나 | 도구 | 실행 위치 → 대상 |
| --- | --- | --- | --- |
| 1 | DB 쓰기 부하 | pgbench | EC2의 일회성 컨테이너 → PgBouncer |
| 2 | 애플리케이션 관찰 | k6 | 로컬 PC → nginx → FastAPI |
| 3 | 복제 관찰 | 복제 상태 뷰 조회 SQL | 컨테이너 PG, RDS |
| 4 | 정합성 검증 | **고유 ID 검증** + 스냅샷 체크섬 | 컨테이너 PG, RDS |
| 5 | 장기 트랜잭션 | pgbench 별도 시나리오 | EC2 → PgBouncer |

| 번호 | 질문 | 잡을 수 있는 문제 |
| --- | --- | --- |
| 1. pgbench | 전환 중에도 DB 쓰기가 정상적으로 처리됐나? | 쓰기 실패, 유실, 중복, UPSERT 덮어쓰기 |
| 2. k6 | 사용자 요청이 실패하거나 오래 기다리지 않았나? | HTTP 오류, 타임아웃, 긴 응답 시간 |
| 3. 복제 관찰 | 데이터가 RDS까지 모두 도착했나? | 복제 중단, 지연, WAL 소실 위험 |
| 4. 정합성 검증 | 두 DB의 실제 내용이 같은가? | 조용한 데이터 누락·변조·중복, 시퀀스 충돌 |
| 5. 장기 트랜잭션 | 오래 실행 중인 작업이 있을 때 안전하게 멈추나? | PAUSE 장기 대기, 요청 적체, 비상정지 실패 |

#### 1. DB 쓰기 부하 — pgbench

**목적**

- 전환하는 순간에도 쓰기가 계속 들어오는 상황을 만든다.
- 실제 채팅 API는 외부 LLM 호출 비용이 들기 때문에, FastAPI를 거치지 않고 **PgBouncer에 직접** 쓰기를 넣는다.

**pgbench**

- PostgreSQL에 기본으로 들어 있는 도구로, 같은 SQL을 반복 실행하면서 초당 처리한 트랜잭션 수를 잰다.
- 직접 작성한 스크립트 파일을 지정해서 원하는 시나리오를 돌릴 수 있다(`f`).
- 속도를 정해 두고 실행할 수 있고(`-rate`), 트랜잭션 하나하나의 결과를 로그 파일로 남길 수 있다(`-log`).

**방법**

- 실행: EC2에 자원 제한을 건 **일회성 컨테이너**에서 PgBouncer로 직접 보낸다.
- 스크립트는 두 종류로 나눈다.
    
    
    | 스크립트 | 쓰는 곳 | 확인하는 것 |
    | --- | --- | --- |
    | 장부용 | `migration_test_events` | 쓰기가 사라지거나(유실) 두 번 들어갔는지(중복) 세기 |
    | 실제 패턴 흉내 | 실제 테이블에 **테스트 전용 키**로 (`thread_id`는 `mig-test-…`, 테스트 사용자 ID 범위) | 체크포인트의 큰 데이터, 사용량 UPSERT, 벡터가 제대로 복제되는지 |
- 끝나면 테스트 키로 쓴 행만 지운다.

- **ID는 클라이언트가 만든다.** (`run_id` + 클라이언트 번호 + 순번)
    - 시퀀스(DB의 자동 번호)는 복제되지 않는다. 그래서 DB가 번호를 붙이면 전환 후 RDS에서 번호가 겹친다.
    - pgbench 스크립트에는 클라이언트 세션마다 고유 번호를 담은 `client_id` 변수가 있어서, 이걸로 ID를 만들 수 있다.
    
- **사전 작업**
    - `migration_test_events`를 RDS에도 같은 구조와 PK로 미리 만든다. 테이블 구조(DDL)는 복제되지 않기 때문이다.
    - 정방향과 역방향 publication 모두에 이 테이블을 추가하고, 받는 쪽에서 `ALTER SUBSCRIPTION ... REFRESH PUBLICATION`을 실행해 반영한다.
    

**판정에 쓰는 숫자**

- pgbench가 끝날 때 출력하는 요약에는 **실제로 처리된 트랜잭션 수**와 **실패한 트랜잭션 수**가 나온다.

**근거**

- PostgreSQL 16 — pgbench — 개요, Options(`f`, `-rate`, `-log`), 출력 예시
- pgbench (Debian man) — Custom Scripts의 `client_id`
- AWS — RDS 논리 복제 (REFRESH PUBLICATION 예시)
- PostgreSQL 16 — Logical Replication Restrictions — DDL과 시퀀스는 복제되지 않음 (점검 보고서에서 인용)

#### 2. 애플리케이션 관찰

**목적**: 전환하는 동안 **사용자 입장에서** 요청이 실패했는지, 얼마나 기다렸는지 기록한다.

**k6 이용한 관찰**

- k6는 앱 내부를 들여다보지 않는다. **사용자 자리에서** 요청을 보내고 그 결과를 기록한다.
- 요청마다 자동으로 남는 기록:
    - `http_req_duration`: 응답 시간
    - `http_req_failed`: 실패 비율
    - `checks`: 응답 내용이 맞는지 직접 거는 검사

**방법**

- 경로: 로컬 PC → nginx → FastAPI. 실제 사용자 요청이 지나가는 길과 같다.
- 요청: 비용이 들지 않는 **읽기 API**를 **초당 약 10건** 보낸다.
    - 2-2에서 초당 1건으로 관찰했을 때는, 약 1초짜리 PAUSE 구간에 요청이 하나도 들어가지 않았을 가능성이 있었다. 그래서 더 촘촘하게 보낸다.
    - `constant-arrival-rate` 방식은 서버 응답이 빠르든 느리든 정해진 속도로 요청을 시작한다.
    
- **꼭 넣을 시나리오**: 전환 전에 만든 대화를 전환 후에 앱으로 불러온다. 복제된 데이터를 앱이 실제로 읽을 수 있는지 확인하기 위한 목적이다.
- 설정
    - `timeout`: 실제 사용자 쪽 타임아웃과 똑같이 맞춘다. k6의 기본값은 60초라서, 그대로 두면 사용자는 이미 포기했을 요청까지 k6는 끝까지 기다린다.
    - `tags`: API마다 태그를 붙여 결과를 나눠 본다. 태그를 붙인 요청은 태그별로 따로 집계된다.
    - `X-Request-ID` 헤더: nginx와 FastAPI 로그에도 같은 ID가 남게 한다.
    
- 와이파이 끊김에 의한 실패가 섞이고, 노트북과 EC2의 시계가 다를 수 있다. 그래서 **시각 판정은 서버의 nginx 로그를 기준**으로 한다.
- 앱의 쓰기 경로 (읽기만으로는 보이지 않음)
    - 사전 준비·R1: 앱의 쓰기가 LLM 호출을 감싸지 않는 짧은 트랜잭션인지 코드로 확인하고, 그 모양을 1번 pgbench로 흉내 낸다.
    - R2: 가짜 LLM을 켠 채팅 요청을 소량 섞는다.

| 계층 | 볼 곳 | 이 계층이 문제라는 신호 |
| --- | --- | --- |
| 사용자 | k6 결과 (요청 ID, 시각, 상태 코드) | 언제 무엇이 실패했나 |
| nginx | `$request_time` vs `$upstream_response_time` | 두 값의 차이가 크면 nginx나 네트워크 쪽. FastAPI까지 가지 못한 요청은 `$upstream_*` 값이 `-`로 남음 |
| 앱 | FastAPI 로그 (요청 ID + 예외 종류) | DB 연결 에러인지, 쿼리 에러인지, 앱 자체 예외인지 |
| 프록시 | PgBouncer `SHOW POOLS`의 `cl_waiting`·`maxwait` | 서버 연결을 기다리는 클라이언트가 쌓이면 PgBouncer 쪽 |
| 쿼리·DB | PG `pg_stat_activity`, PG 로그 | 쿼리가 오래 걸리거나 잠금을 기다림 |

**근거**

- Grafana k6 — What k6 measures
- Grafana k6 — Constant arrival rate
- Grafana k6 — HTTP Params — timeout 기본값
- Grafana k6 — Thresholds — tagged requests
- Netdata — NGINX $request_time vs $upstream_response_time
- PgBouncer Usage — SHOW POOLS
- 2-2 재검증 결과 (초당 1회 관찰, 최대 응답 0.166초)

#### 3. 복제 관찰

**목적**: 정방향·역방향 복제가 살아 있는지, 얼마나 뒤처졌는지, **지금 전환해도 되는지** 판단한다.

**원리**

- LSN은 WAL(변경 일지) 안의 **위치(주소)**다.
- 보내는 쪽의 "어디까지 썼나"와, 받는 쪽이 "어디까지 받았다고 확인했나"를 비교하면, 아직 건너가지 못한 양을 알 수 있다.

**보는 곳**

| 위치 | 뷰 | 컬럼 | 뜻 |
| --- | --- | --- | --- |
| 보내는 쪽 | `pg_replication_slots` | `confirmed_flush_lsn` | 받는 쪽이 받았다고 확인한 위치 |
| 보내는 쪽 | `pg_replication_slots` | `wal_status`, `safe_wal_size` | WAL 보관 상태. `lost`이면 그 슬롯은 더 이상 쓸 수 없음 (2GB 한도 근접 여부 확인용) |
| 받는 쪽 | `pg_stat_subscription` | `received_lsn`, `latest_end_time` | 지금 받고 있는가 |
| 받는 쪽 | `pg_stat_subscription_stats` | `apply_error_count`, `sync_error_count` | 에러로 멈췄는가 |

```sql
-- 보내는 쪽
SELECT slot_name, active, confirmed_flush_lsn, wal_status, safe_wal_size,
       pg_current_wal_lsn() AS now_lsn
FROM pg_replication_slots;

-- 받는 쪽
SELECT subname, received_lsn, latest_end_lsn, latest_end_time FROM pg_stat_subscription;
SELECT subname, apply_error_count, sync_error_count FROM pg_stat_subscription_stats;
```

- `latest_end_time`이 멈추거나 에러 수가 늘면 받는 쪽 로그를 바로 확인한다.
- `active`: 구독자가 현재 연결돼 있는가
- `confirmed_flush_lsn`: 구독자가 받은 것으로 확인한 마지막 지점
- `wal_status`: 필요한 WAL이 안전하게 남아 있는가
- `safe_wal_size`: 슬롯이 위험 상태가 되기 전까지 남은 WAL 여유

**전환 판정: 목표 LSN 방식**

1. PAUSE 직후 보내는 쪽에서 `pg_current_wal_lsn()`을 찍어 **목표 지점**으로 기록한다.
2. `confirmed_flush_lsn`이 목표 지점 이상이 되면 "다 건너갔다"고 판정한다.
- 이렇게 하는 이유: 쓰기를 멈춰도 WAL 위치는 다른 이유로 조금씩 움직일 수 있어서, "지연 0"이 정확히 나오지 않을 수 있다.

**근거**

- PostgreSQL 16 — pg_replication_slots
- ParadeDB — Logical replication operational guide — 모니터링 쿼리

#### 4. 정합성 검증

| 방식 | 언제 | 잡는 문제 |
| --- | --- | --- |
| ① 장부 대조 | 쓰기가 계속되는 중에도 가능 | 유실, 중복, 덮어쓰기 |
| ② 스냅샷 체크섬 | PAUSE 후 목표 LSN에 도달한 직후 | 두 DB의 내용 자체가 같은가 |
| ③ 시퀀스 확인 | 전환 직후 | RDS에서 새로 쓸 때 번호 충돌 |

**① 장부 대조**

1. 1번 pgbench가 쓸 때마다 고유한 `event_id`와 `run_id`를 함께 넣는다.
2. pgbench가 보고한 성공 건수를 N이라고 한다.
3. 최종 DB에서 비교한다.
    - `count(*) WHERE run_id = …`가 N과 같으면 유실도 중복도 없다.
    - `count(DISTINCT event_id) = count(*)`이면 중복이 없다.
4. **애매한 건은 따로 분류한다**. 커밋 직후 연결이 끊겨서 클라이언트는 실패로 봤는데 DB에는 들어간 경우다.
5. **사용량은 카운터로 본다.** UPSERT를 n번 성공했다면 최종값 = 시작값 + n이어야 한다. 값이 모자라면 덮어쓰기가 일어난 것이다.

**② 스냅샷 체크섬**

```sql
SET TimeZone = 'UTC';   -- 양쪽 똑같이
SELECT count(*), md5(string_agg(md5(t::text), '' ORDER BY <pk>)) FROM <table> t;
```

- **같은 논리적 시점**에 양쪽에서 같은 쿼리를 실행해야 비교가 의미 있다. 그래서 쓰기가 멈춘 PAUSE 중에만 한다.
- 큰 테이블은 PK 범위로 나눠서 조각별 해시를 비교한다. 그래야 어느 구간이 다른지도 바로 보인다.
- **함정**
    - 행을 텍스트로 바꿔서 해시하는 방식이라, `TimeZone` 같은 세션 설정이 다르면 같은 데이터도 다른 값이 나온다.
    - pgvector 버전이 다르다(0.8.6과 0.8.2). 벡터를 텍스트로 출력한 결과가 같은지 확인해야 한다.
    - 그래서 **데이터가 같은 게 확실한 상태에서 먼저 한 번 돌려 일치하는지 보정**하고 시작한다.

**③ 시퀀스 확인**

- 시퀀스는 복제되지 않는다.
- 전환할 때 `setval`로 맞춘 뒤, RDS에서 새로 쓴 행에 PK 충돌이 0건인지 확인한다.

**근거**

- StackHarbor — Verifying data parity between source and target — 같은 시점 비교, PK 범위 분할
- pg-upgrade-data-check — ID 범위별 행 해시 비교
- PostgreSQL 16 — pgbench — 처리 건수·실패 건수 출력

#### 5. 장기 트랜잭션 — pgbench 별도 시나리오

**목적**: 전환하는 순간 오래 걸리는 트랜잭션이 있으면 **PAUSE가 얼마나 길어지는지**, 그리고 **정해 둔 대로 멈추는지** 확인한다.

현재 PgBouncer는 `pool_mode=transaction` 이다.

**원리**

- 트랜잭션 풀링에서 PAUSE는 **진행 중인 트랜잭션이 끝날 때까지** 기다린 뒤에 반환된다.
- 그래서 긴 트랜잭션이 있으면 PAUSE도 그만큼 길어지고, 그동안 다른 요청은 모두 기다린다.

**방법**

- 트랜잭션을 연 채로 `pg_sleep`으로 시간을 끈다.
    - `pg_sleep`은 현재 세션의 프로세스를 지정한 초만큼 멈추는 함수다.
    - PostgreSQL 문서는 잠금을 쥔 채로 잠들면 다른 세션이 그 세션을 기다려야 할 수 있다고 경고한다. 이번 시나리오는 바로 그 상황을 일부러 만드는 것이다.

```sql
BEGIN;
INSERT INTO migration_test_events (...) VALUES (...);
SELECT pg_sleep(:hold_sec);   -- 실행할 때 -D hold_sec=값 으로 길이 지정
COMMIT;
```

**판정은 둘로 나눈다**

| 실행 | 판정 |
| --- | --- |
| 합격 판정용 (긴 트랜잭션 없음) | PAUSE가 합의한 허용 시간 안에 끝나는가 |
| 사고 주입용 (긴 트랜잭션 있음) | **정해 둔 대로 멈췄는가** (PAUSE가 길어지는 건 당연하므로 시간으로 판정하지 않음) |

**주의**

- PgBouncer의 `query_wait_timeout`은 기본 120초다. 이보다 오래 기다린 요청은 연결이 끊긴다. 2-2의 첫 번째 시도에서 실제로 이 에러가 났다.
- 그래서 허용 시간을 넘으면 작업을 멈추는 규칙(비상정지)이 필요하다.
- PAUSE 도중에 `RESUME`으로 취소할 수 있는지는 아직 확인하지 않았다. **R2에서 직접 시험해서 기록한다.**

**근거**

- PgBouncer Usage — PAUSE — 트랜잭션 풀링에서는 트랜잭션 완료까지 대기
- PgBouncer Config — query_wait_timeout
- PostgreSQL 문서 커밋 — pg_sleep 설명과 잠금 경고
- PostgreSQL 16 — pgbench Options (`D`)
- 2-2 첫 번째 재시작 시도 기록 (PAUSE 약 2분 30초 → 120초 초과 에러)

#### 추가 세팅

**장부 테이블과 복제 대상 구성**

**측정 스크립트 준비**

pgbench 쓰기·장기 트랜잭션, k6 읽기 관찰, 복제 지연 조회, 누락·중복·체크섬 비교 스크립트를 작성해야 한다.

1. **pgbench 스크립트**
    
    EC2에서 발생시킨 쓰기 작업이 RDS로 실시간 복제될 때, 각 트랜잭션이 빠짐없이 전달됐는지 확인하기 위한 테스트 스크립트
    
    1. pgbench가 EC2 PostgreSQL에 쓰기 트랜잭션을 발생시킨다
    2. 트랜잭션마다 `r1-0-1`, `r1-0-2` 같은 고유한 ID를 남긴다.
    3. PostgreSQL 논리 복제가 그 ID 데이터를 RDS로 전달한다.
    4. 테스트가 끝난 후 EC2와 RDS의 ID를 비교한다.

1. **k6 스크립트**
    
    DB를 전환하는 동안 실제 사용자 요청이 끊기거나 느려지지 않는지 계속 두드려 보는 감시 스크립트
    
    ```sql
    초당 일정한 수의 읽기 요청 전송
                ↓
    응답 상태 코드와 내용 확인
                ↓
    응답 시간과 실패 건수 기록
                ↓
    DB 전환 시점에 요청 실패나 지연이 있었는지 확인
    ```
    
    다음을 확인한다.
    
    - Nginx가 정상적으로 요청을 받는가
    - 애플리케이션 서버가 응답하는가
    - DB 전환 중 오류 응답이 발생하는가
    - 전환 때문에 응답 시간이 길어지는가

1. **복제 지연 조회 스크립트**
    
    복제가 정상적으로 실행 중인지, 아직 RDS로 전달되지 않은 데이터가 얼마나 남았는지 확인한다.
    
    ```sql
    EC2에서 쓰기 발생
           ↓
    PostgreSQL WAL 생성
           ↓
    복제 슬롯이 WAL 보관
           ↓
    RDS 구독자가 WAL을 받아서 적용
           ↓
    현재 어디까지 처리했는지 조회
    ```
    
2. **누락·중복·체크섬 비교 스크립트**
    
    복제가 끝난 다음 EC2와 RDS에 저장된 데이터가 실제로 같은지 확인한다.
    
    ```sql
    EC2 쓰기 중단
          ↓
    RDS가 target_lsn까지 도착한 것 확인
          ↓
    EC2에서 정합성 결과 생성
          ↓
    RDS에서 같은 정합성 결과 생성
          ↓
    두 결과 파일 비교
          ↓
    누락·중복·변경 여부 판정
    ```
    

1. Nginx 설정
    - k6가 보낸 `X-Request-ID`가 있으면 그대로 사용
    - 요청 ID를 Nginx 접근 로그에 `request_id="..."`로 기록
    - 같은 요청 ID를 Spring/Next.js 업스트림에도 전달

1. pgBouncer — RDS 연결

#### 리허설 기준 및 실행 절차

1. 공통 원칙

- 한 시점에는 **EC2와 RDS 중 한쪽만 쓰기 DB**로 사용한다.
- 복제 방향을 바꿀 때는 반드시 PgBouncer를 `PAUSE`한 상태에서 진행한다.
- 리허설 중에는 테이블·컬럼 등 DDL을 변경하지 않는다.
- 롤백 창이 끝날 때까지 V2 애플리케이션을 RDS에 연결하지 않는다.
- 실행마다 새로운 `RUN_ID`를 사용한다.
- R1 도중 Runbook을 즉석에서 수정했다면 해당 실행은 합격으로 보지 않고 처음부터 다시 실행한다.

2. 합격 기준

| 구분 | 합격 기준 |
| --- | --- |
| 애플리케이션 | k6 HTTP 실패 0건, 응답 검사 성공률 100% |
| 요청 발생 | k6 `dropped_iterations` 0건 |
| DB 쓰기 | pgbench 실패 트랜잭션 0건 |
| 정방향 복제 | EC2 목표 LSN까지 RDS가 도달 |
| 역방향 복제 | RDS 목표 LSN까지 EC2가 도달 |
| 복제 상태 | Apply Worker 정상, 복제 오류 증가 없음, `wal_status` 정상 |
| 장부 검증 | pgbench 성공 건수와 장부 행 수가 같음 |
| 누락·중복 | 누락 0건, 중복 0건, 이벤트별 체크섬 일치 |
| 전체 정합성 | 복제 대상 7개 테이블의 행 수와 체크섬 일치 |
| 시퀀스 | 전환·롤백 후 신규 쓰기 PK 충돌 0건 |
| 기능 검증 | 전환 전에 만든 대화를 전환 후 앱에서 조회 가능 |
| 롤백 | RDS 신규 데이터가 EC2에 반영된 후 정상적으로 EC2로 복귀 |
| PAUSE 시간 | R1에서는 기록, R2에서는 사전에 정한 허용 시간 이내 |

3. R1 실행 절차

복제 대상은 다음 7개 테이블

```
public.products
public.usage_amount
public.migration_test_events
langgraph.checkpoint_blobs
langgraph.checkpoint_migrations
langgraph.checkpoint_writes
langgraph.checkpoints
```

관찰 도구 시작

다음 도구를 먼저 실행하고 결과를 각각 저장한다.

- [ ]  k6 읽기 요청 시작: 약 10 RPS
- [ ]  pgbench 쓰기 시작: 약 2~5 TPS
- [ ]  복제 상태 조회 시작
- [ ]  Nginx 로그에 k6의 `X-Request-ID`가 기록되는지 확인
- [ ]  전환 전에 앱에서 테스트 대화를 만들고 식별자를 기록

이 시점의 데이터 흐름은 다음과 같습니다.

```
애플리케이션·pgbench
        ↓
    PgBouncer
        ↓
EC2 PostgreSQL
```

3-3. 정방향 복제 시작

- [ ]  RDS의 정방향 Subscription을 초기 복사와 함께 시작
- [ ]  정방향 복제 슬롯이 `active=true`인지 확인
- [ ]  복제 대상 7개 테이블이 모두 `ready` 상태인지 확인
- [ ]  `apply_error_count`, `sync_error_count`가 증가하지 않는지 확인
- [ ]  초기 복사가 끝난 후 EC2의 신규 장부 행이 RDS에 도착하는지 확인

데이터 흐름은 다음과 같습니다.

```
EC2 PostgreSQL
      ↓ 정방향 복제
RDS PostgreSQL
```

4. EC2에서 RDS로 전환

아래 순서는 중간에 상세 점검을 추가하지 않고 그대로 실행한다.

1. PgBouncer `PAUSE`
2. 진행 중인 트랜잭션이 끝나고 `PAUSE`가 완료됐는지 확인
3. EC2의 `pg_current_wal_lsn()`을 목표 LSN으로 기록
4. RDS가 목표 LSN까지 도달할 때까지 대기
5. 정방향 복제 오류가 없는지 확인
6. RDS의 정방향 Subscription 비활성화
7. EC2와 RDS의 7개 테이블 행 수·체크섬 비교
8. RDS 시퀀스를 EC2 최종값에 맞춤
9. EC2의 역방향 Subscription 활성화
10. 역방향 복제 Worker와 슬롯 연결 확인
11. PgBouncer 대상 DB를 RDS로 변경하고 `RELOAD`
12. PgBouncer가 실제 RDS에 연결되는지 확인
13. PgBouncer `RESUME`

방향 전환 중에는 정방향과 역방향 Subscription을 동시에 활성화하지 않습니다.

전환 후 데이터 흐름은 다음과 같습니다.

```
애플리케이션·pgbench
        ↓
    PgBouncer
        ↓
 RDS PostgreSQL
        ↓ 역방향 복제
 EC2 PostgreSQL
```

5. 전환 후 검증

- [ ]  k6 실패·타임아웃·`dropped_iterations`가 0인지 확인
- [ ]  pgbench 실패 트랜잭션이 0인지 확인
- [ ]  RDS에서 신규 쓰기가 성공하고 PK 충돌이 없는지 확인
- [ ]  RDS에서 생성한 장부 행이 EC2로 역복제되는지 확인
- [ ]  전환 전에 만든 대화를 앱에서 정상적으로 불러오는지 확인
- [ ]  Nginx 요청 ID로 전환 구간의 요청을 추적
- [ ]  PAUSE 시작부터 RESUME까지 걸린 시간을 기록
- [ ]  정방향 복제 지연, 역방향 복제 지연을 기록

이 단계에서 문제가 없다면 일정 시간 동안 RDS를 쓰기 DB로 유지하며 롤백 가능 상태를 관찰한다.

6. RDS에서 EC2로 롤백

1. PgBouncer `PAUSE`
2. 진행 중인 RDS 트랜잭션이 끝났는지 확인
3. RDS의 `pg_current_wal_lsn()`을 목표 LSN으로 기록
4. EC2가 역방향 목표 LSN까지 도달할 때까지 대기
5. 역방향 복제 오류가 없는지 확인
6. EC2의 역방향 Subscription 비활성화
7. RDS와 EC2의 7개 테이블 행 수·체크섬 비교
8. EC2 시퀀스를 RDS 최종값에 맞춤
9. RDS의 정방향 Subscription 활성화
10. PgBouncer 대상 DB를 EC2로 변경하고 `RELOAD`
11. PgBouncer가 실제 EC2에 연결되는지 확인
12. PgBouncer `RESUME`
13. 애플리케이션 읽기·쓰기와 pgbench가 정상 복구됐는지 확인

롤백 후에는 RDS에서 생성했던 장부 행이 EC2에 존재해야 한다.

7. 즉시 중단 조건

전환 전에 다음 중 하나라도 발생하면 RDS로 전환하지 않고 EC2를 계속 사용한다.

- 목표 LSN에 도달하지 못함
- 복제 Worker가 내려감
- 복제 오류 수가 증가함
- `wal_status=lost`
- 테이블 행 수 또는 체크섬 불일치
- 장부 데이터 누락·중복 발견
- Subscription 방향 전환 실패
- 시퀀스 정렬 실패

전환 후 다음 문제가 발생하면 롤백 절차를 시작한다.

- 애플리케이션 요청 실패 또는 타임아웃
- RDS 신규 쓰기 실패 또는 PK 충돌
- 역방향 복제 중단
- RDS 신규 데이터가 EC2에 도착하지 않음
- 전환 전에 만든 대화를 조회할 수 없음

8. 반드시 보관할 결과

- k6 결과와 실패 요청 ID
- Nginx 전환 구간 로그
- pgbench 요약과 트랜잭션 로그
- PAUSE·RELOAD·RESUME 시각
- 정방향·역방향 목표 LSN과 도달 결과
- 복제 오류 통계
- EC2·RDS 장부 비교 결과
- 7개 테이블 행 수와 체크섬
- 시퀀스 정렬 결과
- 전환·롤백 소요 시간
- 최종 합격 또는 중단 사유


</details>

# 제2부. Dev 리허설 수행 결과

<details>
<summary><h2>3. R1 — 작은 부하 리허설</h2></summary>


### 3.1 사전 읽기 요청 검증

리허설 수행 전 로그인 정보를 넣은 비용 없는 읽기 요청이 실제 Dev 서비스에서 성공하고, k6가 실패·지연·요청 누락을 제대로 측정하는지 확인했다.

- 브라우저에서 복사한 `Cookie`로 로그인 인증이 정상 처리됨
- k6가 `https://dev.lookddak.com/api/v1/chat-rooms`를 호출할 수 있음
- Nginx → 애플리케이션까지 요청이 정상 전달됨
- 총 4번의 요청이 모두 HTTP `200`으로 성공함
- 실패율 `0%`, 보내지 못한 요청 `0건`
- 응답 시간은 평균 약 `40ms`, p99 약 `58ms`
- 각 요청에 고유한 `X-Request-ID`가 붙기 때문에 나중에 Nginx 로그와 연결해 추적할 수 있음

### 3.2 R1 1차 리허설

#### 결과

- 실행일: 2026-10-15
- 대상: Dev EC2 PostgreSQL → Dev RDS PostgreSQL
- 실행 ID: `r1-20261015-01`
- 최종 판정: **부분 성공 / R1 합격 보류**

#### 리허설 수행

| 실행 위치 | 작업 |
| --- | --- |
| 로컬 Mac | k6로 Dev 서비스 읽기 요청을 계속 보냄 |
| Dev EC2 | pgbench 쓰기 부하, 복제 상태 조회, 전환·롤백 수행 |
| 브라우저 | 전환 전후 실제 화면이 정상인지 확인 |

#### 1. 리허설 목적

EC2 PostgreSQL의 데이터를 RDS로 복제하고, 서비스 요청과 DB 쓰기가 계속되는 상황에서도 데이터가 빠짐없이 전달되는지 확인했다. 마지막에는 PgBouncer의 연결 대상을 EC2에서 RDS로 바꾸어 서비스 중단 없이 전환할 수 있는지 점검했다.

#### 2. 테스트 부하

| 도구 | 부하 | 확인한 내용 |
| --- | --- | --- |
| k6 | 10 RPS | 외부에서 Dev 서비스 요청이 계속 성공하는지 확인 |
| pgbench | 약 3 TPS | PostgreSQL 쓰기가 중단되지 않고 처리되는지 확인 |

#### 3. 리허설 결과

##### 3.1 초기 복제 성공

- EC2의 복제 대상 테이블 7개가 RDS로 정상 복사됐다.
- 초기 검증 데이터 1,324건이 EC2와 RDS에서 동일했다.
- EC2에 테스트 데이터 1건을 추가하자 RDS에도 바로 반영됐다.
- 복제 오류는 없었고 WAL 지연은 0 byte였다.

##### 3.2 실시간 복제 성공

- pgbench가 EC2 PostgreSQL에 약 3 TPS로 계속 데이터를 입력했다.
- 입력된 데이터가 RDS에 거의 실시간으로 전달됐다.
- 복제 오류는 없었고 확인 당시 WAL 지연은 1,608 bytes로 매우 작았다.

즉, **EC2에서 RDS로 보내는 초기 복제와 실시간 복제는 모두 정상적으로 동작했다.**

##### 3.3 RDS 전환 준비 성공

RDS로 연결을 바꾸기 전에 다음 작업을 수행했다.

1. PgBouncer를 `PAUSE`하여 새로운 DB 작업을 잠시 대기시켰다.
2. EC2에서 발생한 마지막 변경 사항까지 RDS에 모두 반영됐는지 확인했다.
3. 논리 복제로 자동 전달되지 않는 `products_id_seq` 값을 양쪽 모두 49,980으로 맞췄다.
4. EC2 → RDS 정방향 복제를 중지했다.
5. 문제가 생기면 EC2로 돌아갈 수 있도록 RDS → EC2 역방향 복제를 켰다.

여기까지는 정상적으로 완료됐다.

##### 3.4 PgBouncer의 RDS 연결 성공

PgBouncer 설정을 EC2 PostgreSQL에서 RDS PostgreSQL로 변경했다. 전환 후 새로 만든 DB 연결은 RDS에 정상적으로 접속했다.

따라서 RDS 주소, 보안 그룹, 계정, 비밀번호, TLS 및 PgBouncer의 RDS 연결 설정은 정상이다.

#### 4. 무중단 전환 실패 원인

PgBouncer를 멈춘 시점부터 다시 연 시점까지 **138초**가 걸렸다.

```yaml
PAUSE 시작: 2026-10-15T08:41:43Z
RESUME 완료: 2026-10-15T08:44:01Z
총 대기 시간: 138초
PgBouncer 대기 한도: 120초
```

전환 시간이 대기 한도를 18초 초과하면서 기존 pgbench 연결 4개가 유지되지 못했다. PgBouncer를 다시 연 뒤 새 연결은 RDS에 성공했지만, 전환 전부터 사용하던 pgbench 연결은 인증 오류와 함께 종료됐다.

즉, **RDS에 연결하지 못한 것이 아니라 RDS로 바꾸는 동안 기존 연결을 너무 오래 대기시킨 것이 문제였다.** 이 때문에 pgbench 쓰기 부하가 중간에 중단됐고, 이번 리허설을 무중단 성공으로 판정할 수 없다.

pgbench가 전환 직후 중단됐기 때문에 RDS에서 새로 입력한 데이터가 EC2로 되돌아오는 역방향 실시간 복제도 충분히 테스트하지 못했다.

#### 5. 데이터 및 롤백 결과

리허설 종료 후 RDS의 마지막 변경 사항을 EC2에 반영하고 서비스 연결을 원래 EC2 PostgreSQL로 복구했다.

| 확인 항목 | EC2 | RDS | 결과 |
| --- | --- | --- | --- |
| 검증 이벤트 데이터 | 1,370건 | 1,370건 | 일치 |
| 고유 `event_id` | 1,370건 | 1,370건 | 중복 없음 |
| `products_id_seq` | 49,980 | 49,980 | 일치 |

- PgBouncer 연결 대상: EC2 PostgreSQL
- 정방향·역방향 구독: 모두 비활성화
- EC2·RDS 복제 슬롯: 모두 제거
- PostgreSQL·PgBouncer·pgbench·FastAPI·Nginx: 모두 healthy

롤백 중 PgBouncer가 이전 RDS 설정의 강제 사용자 정보를 메모리에 유지해 EC2 인증이 잠시 실패했다. PgBouncer 컨테이너만 재시작해 정상 복구했으며 PostgreSQL, FastAPI, Nginx는 재시작하지 않았다.

#### 6. 최종 결론

이번 리허설에서 확인한 결과는 다음과 같다.

- **성공:** EC2 → RDS 초기 복제
- **성공:** 쓰기 부하 중 EC2 → RDS 실시간 복제
- **성공:** PgBouncer의 최종 RDS 연결
- **성공:** RDS의 데이터를 EC2에 반영하고 원래 환경으로 롤백
- **실패:** 기존 DB 연결을 유지한 무중단 전환

따라서 복제 기능과 RDS 연결 자체는 정상이다. 실패 원인은 전환 작업이 138초 걸려 PgBouncer의 120초 대기 한도를 넘긴 것이다. 다음 리허설에서는 전환 명령을 자동화해 `PAUSE` 시간을 충분히 줄이고, 기존 pgbench 연결이 유지되는지 다시 확인해야 한다.

#### 사진 첨부

> **[이미지 위치]** pgbench 쓰기 부하 주입

> **[이미지 위치]** 초기 복제

### 3.3 R1 2차 리허설

#### 1. 리허설 개요

| 항목 | 내용 |
| --- | --- |
| 실행 ID | `r1-20261015-02` |
| 테스트 데이터 ID | `r1-20261015-02-live` |
| 전환 방향 | EC2 PostgreSQL → RDS PostgreSQL |
| 읽기 관찰 부하 | k6 10 RPS |
| 쓰기 부하 | pgbench 약 3 TPS |
| 최종 결과 | 실패 — 기존 pgbench 연결 유지 실패 |

이번 리허설은 1차 리허설과 동일하게 서비스 요청과 DB 쓰기가 계속 발생하는 상태에서 PgBouncer의 연결 대상을 EC2 PostgreSQL에서 RDS PostgreSQL로 전환하고, 기존 연결이 끊기지 않는지 확인하기 위해 수행했다.

#### 2. 수행 결과

| 검증 항목 | 결과 | 내용 |
| --- | --- | --- |
| 사전 검사 | 성공 | 컨테이너 상태, 정방향 복제, pgbench 실행 상태 확인 |
| PgBouncer PAUSE | 성공 | 전환 작업 동안 2초간 PAUSE |
| 정방향 복제 동기화 | 성공 | RDS가 EC2의 목표 WAL 위치까지 반영, 첫 번째 확인에서 완료 |
| 시퀀스 동기화 | 성공 | `products_id_seq=49980`을 RDS에 반영 |
| 복제 방향 전환 | 성공 | 정방향 복제를 끄고 역방향 복제를 활성화 |
| RDS 신규 연결 | 성공 | `lookddak` DB의 `lookddak_app` 사용자로 연결 확인 |
| 기존 pgbench 연결 유지 | 실패 | 기존 연결 4개가 RDS 인증에 실패하며 종료 |
| 실패 후 EC2 복구 | 성공 | PgBouncer와 정방향 복제를 EC2 기준으로 복구 |
| 테스트 데이터 확인 | 성공 | EC2와 RDS 모두 1,913건으로 일치 |

#### 3. 실패 원인

EC2와 RDS에서 사용하는 PostgreSQL 애플리케이션 역할이 서로 달랐다.

| 구분 | EC2 PostgreSQL | RDS PostgreSQL |
| --- | --- | --- |
| 애플리케이션 역할 | `lookddak_ai_app` | `lookddak_app` |
| PgBouncer 백엔드 사용자 지정 | 없음 | `user=lookddak_app` |

전환 후 새로 생성한 연결에는 RDS용 설정의 `user=lookddak_app`이 적용되어 정상적으로 연결됐다. 하지만 전환 전에 이미 열려 있던 pgbench 연결은 기존 `lookddak_ai_app` 사용자 정보를 유지했다. RDS에는 이 역할이 없으므로 다음 인증 오류가 발생했고 pgbench 프로세스가 종료됐다.

```
FATAL: password authentication failed for user "lookddak_ai_app"
```

즉, EC2에서 RDS로 연결 대상은 정상적으로 바뀌었지만, **기존 세션의 백엔드 사용자가 양쪽 DB에서 동일하지 않아 연결 연속성 검증에 실패**했다.

#### 4. 복구 상태

실패 감지 후 자동 복구 로직이 실행되어 서비스 연결을 EC2 PostgreSQL로 되돌렸다.

- PgBouncer: EC2 PostgreSQL 연결, healthy
- 정방향 구독: 활성화
- 정방향 복제 슬롯: active
- 역방향 구독: 비활성화
- 역방향 복제 슬롯: 제거됨
- EC2 테스트 데이터: 1,913건
- RDS 테스트 데이터: 1,913건

#### 5. 결론과 다음 조치

R1 2차 리허설에서는 WAL 동기화, 시퀀스 동기화, 복제 방향 전환, RDS 신규 연결과 2초 PAUSE까지 성공했다. 하지만 기존 pgbench 연결이 종료되었으므로 무중단 전환 합격 기준은 충족하지 못했다.

다음 리허설 전에는 EC2에도 같은 `lookddak_app` 역할과 비밀번호를 만들고 필요한 스키마·테이블·시퀀스 권한을 부여한다. FastAPI와 pgbench도 PgBouncer에 `lookddak_app`으로 접속하게 하여 클라이언트와 양쪽 PostgreSQL 백엔드 역할을 통일한 뒤, 새로운 실행 ID로 R1 3차 리허설을 수행한다.

### 3.4 R1 3차 리허설(성공)

#### 1. 리허설 개요

| 항목 | 내용 |
| --- | --- |
| 실행 ID | `r1-20261016-03-final` |
| 테스트 데이터 ID | `r1-20261016-03-final-live-retry1` |
| 전환 방향 | EC2 PostgreSQL → RDS PostgreSQL → EC2 PostgreSQL |
| 읽기 관찰 부하 | k6 10 RPS |
| 쓰기 부하 | pgbench 약 3 TPS |
| 최종 결과 | 성공 |

이번 리허설은 EC2와 RDS의 애플리케이션 역할을 `lookddak_app`으로 통일한 뒤, 서비스 요청과 DB 쓰기가 계속 발생하는 상태에서 PgBouncer의 연결 대상을 EC2 PostgreSQL에서 RDS PostgreSQL로 전환하고 다시 EC2로 원복하는 과정을 검증했다.

핵심 목표는 전환 전부터 사용하던 pgbench 연결이 끊어지지 않는지, 전환 중 발생한 데이터가 양쪽 PostgreSQL에 빠짐없이 반영되는지 확인하는 것이었다.

#### 2. 수행 결과

| 검증 항목 | 결과 | 내용 |
| --- | --- | --- |
| 사전 검사 | 성공 | 컨테이너, 복제 방향, 복제 슬롯, pgbench 실행 상태 확인 |
| 정방향 복제 동기화 | 성공 | RDS가 EC2의 목표 WAL 위치까지 첫 번째 확인에서 따라옴 |
| EC2 → RDS 전환 | 성공 | PgBouncer PAUSE부터 RESUME까지 2초 소요 |
| RDS 신규 연결 | 성공 | `lookddak` DB에 `lookddak_app` 역할로 연결 |
| 기존 pgbench 연결 유지 | 성공 | 전환 전 프로세스가 종료되지 않았고 새 오류 0건 |
| RDS 전환 후 쓰기 | 성공 | 테스트 이벤트가 823건에서 868건으로 증가 |
| 역방향 복제 | 성공 | RDS의 868건이 EC2에도 868건까지 반영됨 |
| EC2 원복 | 성공 | PgBouncer를 EC2로 되돌리고 정방향 복제를 다시 활성화 |
| 원복 후 연결 유지 | 성공 | 대기 중이던 요청이 처리된 뒤 약 3 TPS와 수 ms 지연으로 회복 |
| pgbench 결과 | 성공 | 전체 관찰 구간에서 `0 failed` |
| 시퀀스 동기화 | 성공 | `products_id_seq`가 EC2와 RDS 모두 `49980`, `is_called=true`로 일치 |
| 최종 WAL 동기화 | 성공 | pgbench 종료 후 RDS가 EC2의 마지막 WAL까지 첫 번째 확인에서 따라옴 |
| 데이터 정합성 | 성공 | 7개 복제 대상 테이블의 행 수·중복·이벤트·체크섬 비교 결과 일치 |
| 서비스 읽기 관찰 | 성공 | k6 약 14분 실행, 8,509건 완료, 중단 및 실패 요청 로그 없음 |

자동 전환 스크립트의 핵심 성공 결과는 다음과 같다.

```
PGBENCH_CONTINUITY_OK pid_alive=true new_errors=0
LIVE_WRITES_OK before=823 rds_after=868 ec2_after=868
SWITCHOVER_TO_RDS_SUCCEEDED pause_seconds=2
```

#### 3. 전환 결과

EC2 → RDS 전환 과정에서 PgBouncer는 새로운 DB 작업을 잠시 대기시키고, RDS가 EC2의 마지막 WAL까지 반영한 것을 확인한 뒤 복제 방향과 연결 대상을 변경했다.

전환에 걸린 PAUSE 시간은 2초였다. 기존 pgbench 프로세스는 종료되지 않았으며, EC2와 RDS에서 같은 `lookddak_app` 역할과 SCRAM 인증 정보를 사용해 RDS에 정상적으로 다시 연결됐다.

RDS 전환 직후 일부 요청의 지연 시간이 일시적으로 증가했지만 실패는 발생하지 않았다. 이후 약 3 TPS와 9ms 수준으로 안정화됐다.

이는 2차 리허설에서 발생했던 `lookddak_ai_app`과 `lookddak_app`의 역할 불일치 문제가 해결됐음을 의미한다.

#### 4. EC2 원복 결과

RDS에서 발생한 마지막 WAL이 EC2에 반영된 것을 확인한 뒤 다음 순서로 원복했다.

1. PgBouncer PAUSE
2. RDS → EC2 역방향 복제 따라잡기
3. `products_id_seq`를 RDS 기준으로 EC2에 반영
4. 역방향 구독 비활성화 및 역방향 복제 슬롯 제거
5. EC2 → RDS 정방향 구독 재활성화
6. PgBouncer 연결 대상을 EC2 PostgreSQL로 변경
7. PgBouncer RESUME

원복 중 PgBouncer에 새 서버 연결이 준비될 때까지 일부 요청이 큐에서 대기했다. 이 구간에서 최대 약 24초의 지연이 관찰됐지만 요청 실패는 없었다. 밀린 요청은 일시적으로 약 10.5 TPS로 처리된 뒤 다시 약 3 TPS와 2~4ms 수준으로 회복됐다.

따라서 데이터 유실이나 연결 종료는 없었지만, 실제 운영 전환에서는 원복 명령도 자동화해 요청 대기 시간을 줄일 필요가 있다.

#### 5. 데이터 정합성 결과

pgbench를 정상 종료한 뒤 EC2의 마지막 WAL이 RDS까지 반영된 것을 확인했다.

이후 EC2와 RDS에서 다음 항목을 비교했다.

- 마이그레이션 테스트 이벤트 행 수
- 고유 이벤트 수와 중복 여부
- 이벤트별 데이터 체크섬
- `products`, `usage_amount`, `migration_test_events`
- LangGraph 체크포인트 관련 4개 테이블

최종 비교 결과는 다음과 같다.

```
FORWARD_CAUGHT_UP_FINAL attempt=1
CONSISTENCY_OK
```

`CONSISTENCY_OK`는 7개 복제 대상 테이블의 비교 결과에 차이가 없다는 뜻이다.

#### 6. 서비스 요청 관찰 결과

k6는 약 14분 동안 10 RPS로 실행됐으며 8,509건의 요청을 완료했다. 실행 로그에서 중단된 iteration과 실패 요청은 확인되지 않았다.

다만 k6를 수동 종료하는 과정에서 최종 threshold 요약과 `k6-summary.json` 파일이 생성되지 않았다. 따라서 이번 결과에는 실행 로그를 근거로 기록하며, 다음 리허설에서는 종료 신호를 k6 프로세스에 직접 전달해 최종 요약 파일까지 보관해야 한다.

#### 7. 진행 중 보완한 사항

##### pgbench 디버그 옵션 제거

최초 pgbench 명령의 `-d lookddak_ai`가 데이터베이스 지정이 아니라 디버그 옵션으로 처리됐다. 해당 실행을 중지하고 데이터베이스 이름을 명령 마지막에 배치해 다시 시작했다.

```
pgbench ... lookddak_ai
```

재실행부터는 약 3 TPS와 `0 failed`가 정상적으로 기록됐다.

##### 이전 전환 프로세스 잠금 제거

이전 명령의 `timeout`과 `sudo` 프로세스가 전환 잠금 파일을 계속 열고 있어 첫 번째 전환 실행이 시작 전에 중단됐다. 남아 있던 프로세스를 종료하고 잠금 상태를 초기화한 뒤 사전 검사를 다시 통과했다.

이 오류가 발생했을 때는 실제 PAUSE나 복제 방향 변경이 시작되지 않았으므로 현재 부하를 유지한 상태로 리허설을 이어갔다.

##### 시퀀스 Boolean 값 재동기화

원복 명령에서 PostgreSQL Boolean 출력인 `true`를 `t`로만 비교해 EC2의 `is_called`가 일시적으로 `false`로 설정됐다. 값을 즉시 다시 읽어 `true`와 `t`를 모두 처리하도록 수정했고, 최종적으로 양쪽 값을 다음과 같이 맞췄다.

```ini
RDS=49980|t
EC2=49980|t
```

#### 8. 최종 상태

리허설 종료 후 서비스 경로와 복제 상태는 기존 EC2 기준으로 정상 복구됐다.

- PgBouncer 연결 대상: EC2 PostgreSQL
- PgBouncer PAUSE: 해제
- 정방향 구독: 활성화
- 정방향 복제 슬롯: `active=true`, `wal_status=reserved`
- 역방향 구독: 비활성화
- 역방향 복제 슬롯: 제거
- pgbench: 정상 종료
- EC2와 RDS 데이터: 일치

#### 9. 결론과 다음 조치

R1 3차 리허설에서는 EC2 → RDS 전환, 기존 DB 연결 유지, 실시간 쓰기, RDS → EC2 역방향 복제, EC2 원복과 최종 데이터 정합성 검증까지 모두 성공했다.

2차 리허설의 실패 원인이었던 PostgreSQL 역할 불일치는 `lookddak_app` 통일로 해결됐다. 전환 중 요청 실패와 데이터 유실은 확인되지 않았다.

다음 단계에서는 다음 두 항목을 보완한다.

1. RDS → EC2 원복 명령을 자동화해 현재 약 24초까지 발생한 요청 대기 시간을 줄인다.
2. k6 종료와 결과 저장 절차를 개선해 최종 threshold 요약과 `k6-summary.json`을 항상 보관한다.

</details>

<details>
<summary><h2>4. R2 — 큰 부하 리허설</h2></summary>


### 4.1 R2 조건

| 항목 | R2 조건 |
| --- | --- |
| 상품 데이터 | 25,178건 |
| pgbench 쓰기 | 30 TPS |
| k6 읽기 | 20 RPS |
| 체크포인트 | 현재 데이터 그대로 유지 |
| 정상 전환 | EC2 → RDS → EC2 |
| 반복 | 같은 조건으로 연속 2회 |
| 사고 주입 | 장기 트랜잭션과 복제 지연을 별도 실행 |
| Nginx rate limit | API 제한 30r/s로 상향 |

“**고부하 상태의 무중단 전환 시험**”

> **[이미지 위치]** R2 고부하 상태의 무중단 전환 시험

### 4.2 결과 정리

- 실행일: 2026-10-16
- 대상: Dev EC2 PostgreSQL → Dev RDS PostgreSQL → Dev EC2 PostgreSQL
- 정상 전환 실행 ID: `r2-20261016-01`
- 장기 트랜잭션 실행 ID: `r2-20261016-longtx-01`
- 최종 판정: **성공**

### 4.3 리허설 목적

R1보다 큰 부하에서 EC2 PostgreSQL과 RDS PostgreSQL 사이를 안전하게 전환하고 다시 EC2로 돌아올 수 있는지 확인했다. 정상 전환뿐 아니라 장기 트랜잭션이 실행 중일 때 위험한 전환을 중단하고 기존 EC2 경로를 유지하는지도 점검했다.

이번 리허설에서는 일정에 맞춰 정상 전환 1회와 장기 트랜잭션 사고 주입을 수행했다. 동일 조건 2회 반복과 복제 지연 사고 주입은 최종 범위에서 제외했다.

### 4.4 테스트 조건

| 항목 | 조건 |
| --- | --- |
| 상품 데이터 | 25,178건 |
| 체크포인트 데이터 | 기존 데이터 유지 |
| pgbench 쓰기 | 목표 30 TPS, 10분 |
| k6 읽기 | 20 RPS |
| 정상 전환 | EC2 → RDS → EC2 |
| 사고 주입 | 90초 장기 트랜잭션 실행 중 전환 시도 |
| PostgreSQL 컨테이너 메모리 | 768MiB |

### 4.5 정상 전환 결과

#### 4.5.1 EC2에서 RDS로 전환

쓰기 부하가 실행 중인 상태에서 PgBouncer를 잠시 멈추고 EC2의 마지막 WAL이 RDS에 반영된 것을 확인한 뒤 연결 대상을 RDS로 변경했다.

| 확인 항목 | 결과 |
| --- | --- |
| 전환 전 정방향 복제 | 활성화 |
| 전환 전 역방향 복제 | 비활성화 |
| 마지막 WAL 반영 | 첫 확인에서 완료 |
| `products_id_seq` | 50,000으로 동기화 |
| PgBouncer PAUSE | 2초 |
| 전환 후 RDS 연결 | 성공 |
| 기존 pgbench 프로세스 | 유지 |
| 전환 중 새 pgbench 오류 | 0건 |
| 전환 후 실시간 쓰기 | 정상 |

전환 직후 RDS의 테스트 이벤트는 12,426건에서 12,989건으로 증가했다. 역방향 복제도 활성화되어 RDS에서 발생한 변경이 EC2에 반영됐다.

#### 4.5.2 RDS에서 EC2로 롤백

RDS의 마지막 WAL을 EC2에 반영한 뒤 시퀀스를 맞추고 PgBouncer 연결 대상을 다시 EC2로 변경했다.

| 확인 항목 | 결과 |
| --- | --- |
| 역방향 복제 따라잡기 | 완료 |
| 롤백 시점 테스트 이벤트 | 15,537건 |
| 고유 이벤트 | 15,537건 |
| 이벤트 체크섬 | EC2와 RDS 일치 |
| `products_id_seq` | 50,000으로 동기화 |
| PgBouncer PAUSE | 3초 |
| 기존 pgbench 연결 | 유지 |
| 최종 복제 방향 | EC2 → RDS |
| 역방향 복제 슬롯 | 제거 |

#### 4.5.3 부하 및 데이터 정합성

pgbench는 10분 동안 목표 부하를 유지하며 총 18,153개의 트랜잭션을 처리했다.

| 지표 | 결과 |
| --- | --- |
| 실제 평균 TPS | 30.27 TPS |
| 성공 트랜잭션 | 18,153건 |
| 실패 트랜잭션 | 0건 |
| 건너뛴 트랜잭션 | 0건 |
| 평균 지연 | 16.560ms |
| 최대 지연 | 3,104.998ms |
| 고유 이벤트 | 18,153건 |
| 중복 이벤트 | 0건 |

EC2와 RDS에서 복제 대상 7개 테이블의 행 수와 체크섬을 비교한 결과가 모두 일치했다.

| 테이블 | 행 수 | 결과 |
| --- | --- | --- |
| `public.products` | 25,178 | 일치 |
| `public.usage_amount` | 11 | 일치 |
| `public.migration_test_events` | 24,947 | 일치 |
| `langgraph.checkpoint_blobs` | 3,118 | 일치 |
| `langgraph.checkpoint_migrations` | 10 | 일치 |
| `langgraph.checkpoint_writes` | 6,667 | 일치 |
| `langgraph.checkpoints` | 2,463 | 일치 |

k6는 약 17분 동안 20 RPS로 20,504회의 읽기 요청을 완료했다. 실행 중 기록된 HTTP 오류는 없었다. 전환과 롤백이 끝난 뒤 수동으로 종료했기 때문에 30분 전체 실행과 최종 `THRESHOLDS` 요약은 남지 않았다.

### 4.6 장기 트랜잭션 사고 주입

#### 4.6.1 사고 조건

PgBouncer를 통해 EC2 PostgreSQL에 INSERT를 실행한 뒤 COMMIT 전에 90초 동안 기다리는 트랜잭션을 만들었다. 트랜잭션이 열린 상태에서 EC2 → RDS 전환을 시도했으며 PgBouncer PAUSE 대기 한도는 10초로 설정했다.

#### 4.6.2 전환 중단 및 안전 복구

진행 중인 트랜잭션 때문에 PgBouncer PAUSE가 10초 안에 끝나지 않았다. 전환 자동화는 `exit_code=124`로 작업을 중단하고 EC2 서비스 경로 복구를 실행했다.

```makefile
SWITCHOVER_FAILED phase=pause-pgbouncer exit_code=124
FAILSAFE_BEGIN=restore EC2 service path
FAILSAFE_END=EC2 path recovery attempted
EXPECTED_NONZERO_SWITCH_RC=124
```

> **[이미지 위치]** 장기 트랜잭션으로 PAUSE 제한 시간이 초과되자 RDS 전환을 중단하고 EC2 서비스 경로를 복구한 결과

#### 4.6.3 장기 트랜잭션 처리 결과

전환은 중단됐지만 진행 중이던 트랜잭션은 EC2에서 정상적으로 완료됐다. 커밋된 데이터는 정방향 논리 복제를 통해 RDS에도 동일하게 반영됐다.

| 확인 항목 | 결과 |
| --- | --- |
| 장기 트랜잭션 대기 시간 | 90초 |
| 처리 결과 | 1건 중 1건 성공 |
| 실패 트랜잭션 | 0건 |
| EC2 테스트 이벤트 | 1건 |
| RDS 테스트 이벤트 | 1건 |
| 정방향 복제 지연 | 0 byte |
| 최종 서비스 DB | EC2 PostgreSQL |
| 정방향 복제 | 활성화 |
| 역방향 복제 | 비활성화 |

이 결과는 진행 중인 트랜잭션이 있을 때 RDS 전환을 강행하지 않았고, 기존 트랜잭션을 잃지 않은 채 EC2를 계속 writer로 유지했음을 의미한다.

### 4.7 실행 중 발견하고 수정한 문제

#### 4.7.1 결과 파일 권한 오류

pgbench 연결 정보 파일이 `root` 소유인데 일반 사용자 셸이 입력 리다이렉션으로 먼저 파일을 열면서 권한 오류가 발생했다. 파일을 `sudo awk`가 직접 읽도록 수정했으며 실행 중인 pgbench 부하는 중단하지 않고 이어서 사용했다.

#### 4.7.2 최종 체크섬 조회 시간 초과

25,178개 상품과 18,153개 테스트 이벤트의 체크섬 계산이 기존 5초 제한을 넘었다. 일반 상태 조회 제한은 유지하고 최종 정합성 스냅샷 쿼리에만 15초 제한을 적용했다. 수정 후 7개 테이블의 체크섬 비교가 정상 완료됐다.

### 4.8 최종 결론

이번 R2 리허설에서 다음 내용을 확인했다.

- **성공:** 30 TPS 쓰기 부하에서 EC2 → RDS 전환
- **성공:** 전환 중 기존 pgbench 프로세스와 DB 연결 유지
- **성공:** RDS에서 발생한 데이터를 EC2에 반영한 뒤 원래 환경으로 롤백
- **성공:** 18,153건의 테스트 이벤트에서 실패·누락·중복 0건
- **성공:** 복제 대상 7개 테이블의 EC2·RDS 행 수와 체크섬 일치
- **성공:** 장기 트랜잭션 실행 중 위험한 전환 자동 중단
- **성공:** 장기 트랜잭션 완료 후 EC2와 RDS에 동일한 데이터 1건 보존

따라서 조정된 R2 범위에서 정상 전환, 롤백, 데이터 정합성, 장기 트랜잭션 보호가 모두 정상적으로 동작했다. 현재 서비스 연결은 EC2 PostgreSQL이며 정방향 복제가 다시 활성화된 상태다.

### 4.9 최종 중단 시간

| 리허설 | EC2 → RDS | RDS → EC2 | 왕복 전환 합계 | 요청 실패 기준 중단 |
| --- | --- | --- | --- | --- |
| R1 3차 | 2초 | 최대 약 24초 지연 | 최대 약 26초 | 0초 |
| R2 | 2초 | 3초 | 약 5초 | 0초 |

</details>

# 제3부. 최종 운영 환경 마이그레이션 수행 계획

- 대상: 운영 EC2 PostgreSQL → 운영 RDS PostgreSQL
- 방식: PostgreSQL 논리 복제 + PgBouncer 연결 전환
- 기준 리허설: R1·R2 및 장기 트랜잭션 사고 주입
- 목표: 데이터 유실·중복 없이 짧은 PAUSE로 RDS 전환, 문제 발생 시 EC2로 안전하게 롤백

<details>
<summary><h2>1. 최종 방식</h2></summary>


운영 마이그레이션은 R2에서 검증한 구조와 자동화 순서를 사용한다. 쓰기 연속성과 양방향 복제를 직접 확인하기 위해 `pgbench`로 `public.migration_test_events`에 **30 TPS를 10분 동안** 기록한다. 이 테스트는 FastAPI의 채팅·추천·VTON 기능을 호출하지 않고 PostgreSQL에 테스트 이벤트만 `INSERT`하므로 외부 AI API 비용이 발생하지 않는다.

30 TPS는 문서에서 산정한 **V2 평균 쓰기 트랜잭션 약 27~34 TPS와 비슷**하고, R2에서 평균 30.27 TPS로 실패·누락·중복 없이 검증한 값이다. 다만 운영에서는 실제 사용자 쓰기와 테스트 30 TPS가 합산된다. 실행 직전 실제 PostgreSQL 쓰기 TPS, CPU, 메모리, 연결 수와 복제 지연을 확인하고 여유가 부족하면 테스트 부하를 10 TPS로 낮추거나 전환을 연기한다.

읽기 관찰은 비용이 발생하지 않는 API에 **k6를 10 RPS로 실행**한다. 실제 트래픽이 적고 운영 rate limit에 여유가 확인된 경우 R2와 같은 20 RPS까지 사용할 수 있다. k6는 부하 시험보다 사용자 요청이 전환 중에도 계속 성공하는지 관찰하는 용도로 사용한다.

</details>

<details>
<summary><h2>2. 이 방식을 선택한 근거</h2></summary>


### 2.1 R2(큰 부하 주입 리허설)에서 확인한 정상 전환 성능

| 검증 항목 | R2 결과 | 운영 적용 판단 |
| --- | --- | --- |
| pgbench 쓰기 | 평균 30.27 TPS | 운영에서도 비용 없는 테스트 이벤트를 30 TPS로 실행 |
| EC2 → RDS PAUSE | 2초 | 총 PAUSE 허용 한도 30초 유지 |
| RDS → EC2 PAUSE | 3초 | 같은 자동화 순서로 롤백 가능 |
| 처리 트랜잭션 | 18,153건 | 실패·누락·중복 0건 |
| 복제 대상 | 7개 테이블 | 행 수와 체크섬 모두 일치 |
| pgbench 최대 지연 | 약 3.1초 | 애플리케이션 DB 타임아웃보다 짧음 |
| k6 관찰 | 20 RPS, 20,504회 | 기록된 HTTP 오류 0건 |

R2는 30 TPS에서 정상 동작했지만 Dev 환경의 데이터와 사양을 사용한 결과다. 따라서 운영에서는 실제 사용자 쓰기를 포함한 전체 DB 부하와 자원 상태를 동시에 관찰하고, 테스트 부하 자체가 장애 위험을 만들면 자동 전환 조건을 충족하지 못한 것으로 판단한다.

### 2.2 장기 트랜잭션에 대한 안전 동작

90초 장기 트랜잭션이 열린 상태에서 전환을 시도했을 때 자동화는 PgBouncer PAUSE 제한 시간 10초를 넘기자 전환을 중단했다. 서비스 경로는 EC2에 남았으며 진행 중이던 트랜잭션은 정상 커밋된 뒤 RDS에도 복제됐다.

PgBouncer의 `PAUSE`는 transaction pooling에서 진행 중인 트랜잭션이 끝날 때까지 서버 연결 반환을 기다린다. 따라서 운영에서도 PAUSE가 10초 안에 끝나지 않으면 전환을 강행하지 않고 EC2를 유지해야 한다. PgBouncer 공식 문서

### 2.3 시퀀스와 DDL을 별도로 다뤄야 하는 이유

PostgreSQL 논리 복제는 테이블의 행 변경을 전달하지만 시퀀스 값과 DDL은 자동으로 복제하지 않는다. 따라서 전환 직전에 모든 쓰기 대상 시퀀스를 RDS에 맞추고, 마이그레이션 준비부터 롤백 창이 끝날 때까지 스키마 변경을 금지한다. PostgreSQL 논리 복제 제약

### 2.4 전체 체크섬을 PAUSE 중에 계산하지 않는 이유

R2에서는 25,178개 상품과 18,153개 테스트 이벤트의 전체 체크섬을 계산하는 데 최종 PAUSE가 16초 걸렸다. 운영 데이터는 더 크므로 PAUSE 중 전체 체크섬을 실행하면 사용자 대기 시간이 길어질 수 있다.

운영에서는 PAUSE 전에 전체 행 수·체크섬을 미리 비교한다. PAUSE 중에는 목표 LSN 도달, 복제 오류 0건, 테스트 이벤트 수, 시퀀스 값처럼 빠른 항목만 확인한다. 전체 체크섬은 RDS 전환 후 서비스가 열린 상태에서 다시 수행한다.

### 2.5 이전 리허설 오류와 운영 예방책

R1 1·2·3차와 R2에서 발생한 오류를 운영 Runbook의 사전 차단 조건으로 반영한다.

| 리허설에서 발생한 문제 | 확인된 원인 | 운영 예방책 |
| --- | --- | --- |
| R1 1차에서 PAUSE가 138초 걸리고 pgbench 연결 종료 | 전환 명령을 수동으로 하나씩 실행해 PgBouncer 대기 한도를 초과 | **검증된 단일 자동화 스크립트만 사용**하고 전체 PAUSE 30초, PAUSE drain 10초 제한 적용 |
| PgBouncer가 RDS에 연결한 뒤 기존 pgbench 인증 실패 | EC2와 RDS의 애플리케이션 역할과 PgBouncer backend 사용자가 서로 다름 | 양쪽 DB에 같은 `lookddak_app` 역할과 비밀번호를 사용하고 두 PgBouncer 설정의 backend 사용자도 동일하게 유지 |
| 기존 연결과 신규 연결의 동작 차이 | 설정 변경 후 이전 server connection이 남거나 사용자 정보가 달랐음 | PAUSE 상태에서 설정을 `RELOAD`하고 기존 server connection을 정리한 뒤 실제 backend DB·사용자를 SQL로 확인 |
| k6가 실행 중 401 발생 | access token 만료 및 VU별 쿠키 전달·갱신 문제 | VU별 테스트 계정과 쿠키를 사용하고 45초마다 refresh하며, 본 실행 전에 인증 갱신을 포함한 **75초 smoke test 수행** |
| k6 20 RPS에서 429 발생 | Nginx rate limit 20 RPS에 인증 refresh 요청이 추가됨 | 운영 rate limit을 전체 완화하지 않고, 승인된 부하 발생기 IP만 제한적으로 예외 처리하거나 실제 사용자 트래픽을 포함해 **10 RPS**로 낮춤 |
| 이전 전환 작업의 lock 때문에 다음 실행 차단 | 중단된 `timeout`·`sudo` 프로세스가 lock 파일을 계속 소유 | lock 파일 삭제로 해결하지 않고 `fuser`·`lslocks`로 실제 소유 프로세스를 확인하며, 실행 전 lock 획득 시험 수행 |
| SSM에서 사전 검사 명령이 멈춤 | GNU `timeout`의 background process group이 터미널 입력 대기 상태에 들어감 | 운영 스크립트의 외부 명령은 `timeout --foreground`를 사용하고 운영 EC2의 SSM 세션에서 `check` 모드로 사전 검증 |
| 결과 파일을 읽을 때 Permission denied | `sudo` 명령보다 셸 입력 리다이렉션이 먼저 root 소유 파일을 열려고 함 | 운영 결과 디렉터리의 소유권·모드를 시작 전에 확인하고, root 파일은 `sudo awk`·`sudo cat`처럼 명령 자체가 읽도록 작성 |
| 비활성 subscription에 `REFRESH PUBLICATION` 실행 실패 | PostgreSQL은 비활성 subscription의 REFRESH를 허용하지 않음 | 운영 전날 Publication·Subscription의 대상 테이블 등록과 `ready` 상태를 완료하고 전환 중에는 REFRESH를 실행하지 않음 |
| 복제 준비 스크립트가 RDS 인증에서 실패 | 필요한 migration 비밀번호가 Parameter Store에 없거나 잘못된 계정을 사용 | 운영용 admin·app·migration Parameter Store 항목의 존재와 권한을 전날 검증하고 값은 로그에 출력하지 않음 |
| R2 시작 후 연결 정보 파일 검사 실패 | root 소유 결과 파일을 일반 셸 리다이렉션으로 검사 | 수정된 `sudo awk` 방식과 고유 RUN_ID를 사용하고 운영 스크립트 checksum을 배포 전 비교 |
| R2 최종 체크섬이 statement timeout으로 실패 | 데이터가 증가했지만 검증 쿼리 제한이 5초로 고정 | 상태 조회와 전체 체크섬의 timeout을 분리하고 전체 체크섬은 PAUSE 밖에서 실행 |
| 장기 트랜잭션 때문에 PAUSE 완료 실패 | transaction pooling은 진행 중인 트랜잭션 종료를 기다림 | 10초 이상 열린 트랜잭션이 있으면 시작하지 않고, PAUSE drain 10초 초과 시 EC2를 유지한 채 안전 중단 |
| k6를 수동 종료해 최종 요약과 종료 코드가 없음 | 실행 명령이 `k6.exit`와 summary JSON을 항상 기록하지 않음 | `--summary-export`, `pipefail`, k6 실제 종료 코드 저장을 표준 실행 명령에 포함하고 결과 파일 존재를 종료 조건으로 검사 |

운영 자동화는 Dev 스크립트를 그대로 복사해 실행하지 않는다. 위 수정이 모두 포함된 운영 전용 사본을 만들고, DB 주소·컨테이너명·SSM 경로·복제 객체 이름을 운영값으로 바꾼 뒤 `check` 모드와 셸 문법 검사를 통과한 파일만 사용한다.

</details>

<details>
<summary><h2>3. 운영에서 사용할 부하와 관찰 방법</h2></summary>


| 구분 | 운영 권장값 | 목적 |
| --- | --- | --- |
| 실제 사용자 트래픽 | 그대로 유지 | 실제 운영 부하에서 전환 검증 |
| 테스트 이벤트 쓰기 | 30 TPS, 10분 | V2 평균 쓰기 수준에서 전환 전후 연결·복제·유실·중복 확인 |
| k6 읽기 | 기본 10 RPS, 최대 20 RPS | 외부 사용자 관점의 HTTP 성공 여부 확인 |
| 복제 상태 조회 | 5초 간격 | worker·slot·LSN 지연·오류 확인 |
| 인프라 지표 | 1분 이하 간격 | EC2·RDS CPU, 메모리, 연결 수, 스토리지 확인 |

`pgbench`는 PgBouncer를 통해 `lookddak_app`으로 접속한 뒤 `public.migration_test_events`에 고유한 이벤트 한 건을 트랜잭션 단위로 기록한다. 채팅, 추천, 임베딩, VTON 등 외부 API를 부르는 애플리케이션 경로를 사용하지 않으므로 AI API 요금과 무관하다. 약 10분 동안 30 TPS를 실행하면 이론상 약 18,000개의 테스트 이벤트가 생기며, `run_id`, `event_id`, 클라이언트별 순번과 체크섬으로 누락·중복을 판정한다.

운영에서 30 TPS를 사용할 때는 다음 안전 조건을 적용한다.

- 시작 2분 전에 pgbench를 켜고 정상 30 TPS와 실패 0건을 확인한 뒤 전환한다.
- 전환 후 최소 5분 동안 계속 실행해 기존 연결과 새 연결의 쓰기 연속성을 확인한다.
- PostgreSQL 또는 RDS CPU가 70%를 지속적으로 넘거나, 사용 가능 메모리가 급감하거나, 연결 대기·복제 지연·실패 트랜잭션이 발생하면 pgbench를 먼저 중지하고 전환하지 않는다.
- 운영의 실제 쓰기와 합산한 총부하가 사전 합의한 상한을 넘으면 30 TPS를 고집하지 않고 10 TPS로 낮춘다.
- 테스트 데이터는 롤백 가능 시간이 끝나고 최종 정합성 검증을 마친 뒤 해당 `run_id`만 삭제한다.

### 3.1 자동화 스크립트 목록

운영 EC2에는 아래 파일을 같은 디렉터리 구조로 배포한다. Dev 경로와 값을 그대로 사용하지 않고 운영용 복사본을 만든 뒤 SHA-256 checksum과 `bash -n` 검사를 통과시킨다.

| 파일 | 역할 | 운영 적용 내용 |
| --- | --- | --- |
| `scripts/v1/scripts/prepare-postgresql-replication.py` | 양쪽 스키마·권한 확인, Publication 생성, 정·역방향 Subscription 준비 및 검증 | 운영 SSM 경로, DB 주소, 사설 IP, DB 이름으로 변경하고 비밀번호는 Parameter Store에서만 읽음 |
| `scripts/migration/postgres/rehersal/r1-3-tools.sh` | `start`, `status`, `rollback`, `finish` 단계 통합 | `start`는 4개 지속 연결로 30 TPS·600초를 실행하고, `status`는 연결·복제·이벤트 상태를 확인하며, `rollback`은 RDS→EC2 복귀를 자동화 |
| `scripts/migration/postgres/rehersal/switchover-to-rds-r1-3.sh` | `check`, `run`으로 EC2→RDS 전환 자동화 | PAUSE, 목표 LSN 도달, 시퀀스 동기화, 복제 방향 전환, PgBouncer RELOAD·RECONNECT·RESUME, 기존 pgbench 연결 검증을 한 번에 수행 |
| `scripts/migration/postgres/rehersal/pgbench/ledger-r1-3.sql` | 비용 없는 PostgreSQL 쓰기 부하 생성 | 트랜잭션마다 테스트 이벤트 한 건을 기록하며 일반 실행은 `hold_sec=0`; 외부 API 호출 없음 |
| `scripts/migration/postgres/rehersal/k6/read-observer.js` | HTTP 서비스 중단 관찰 | 비용 없는 읽기 API만 호출하고 VU별 테스트 계정, 45초 인증 갱신, 고유 요청 ID, 실패율 및 p99 기준 사용 |
| `scripts/migration/postgres/rehersal/sql/replication-status.sql` | 슬롯, worker, LSN 지연, 오류, 테이블 ready 상태, 장기 트랜잭션 조회 | 전환 전과 관찰 시간에 실행하며 필요하면 목표 LSN을 인자로 전달 |
| `scripts/migration/postgres/rehersal/sql/data-consistency-r1-3.sql` | 테스트 이벤트 및 7개 테이블 정합성 비교 | 이벤트 수·고유 ID·중복·행 체크섬을 비교하며 전체 체크섬은 PAUSE 밖에서 실행 |
| `scripts/migration/postgres/rehersal/sql/setup-ec2-app-role.sql` | EC2의 공통 애플리케이션 역할과 권한 구성 | 운영 EC2·RDS에 같은 `lookddak_app` 인증값을 사용하고 테이블·시퀀스·기본 권한을 부여 |

`ledger.sql`, `data-consistency.sql`, `switchover-to-rds.sh`는 R1 초기 버전이다. 운영에서는 오류 보완이 반영된 `*-r1-3` 파일만 사용하고 초기 버전은 실행 대상에서 제외한다. `r1-3-tools.sh finish`의 전체 체크섬 검사는 운영용 사본에서 PAUSE 밖으로 분리한다.

### 3.2 자동화 공통 안전장치

- 모든 셸 스크립트는 `set -Eeuo pipefail`과 고유 `RUN_ID`를 사용한다.
- `/tmp/lookddak-postgresql-switchover.lock`을 `flock`으로 잡아 전환 명령의 중복 실행을 막는다.
- 외부 명령 제한 시간은 `timeout --foreground`를 사용해 SSM 세션에서 남는 고아 프로세스를 방지한다.
- 비밀번호는 운영 SSM Parameter Store의 SecureString으로만 읽고 파일·로그·명령 출력에 남기지 않는다.
- PAUSE drain은 10초, 전체 PAUSE는 최대 30초로 제한한다.
- PAUSE 이후 어느 단계든 실패하면 아직 쓰기가 시작되지 않은 쪽을 기준으로 안전한 DB 경로를 유지하고 `RESUME`을 시도한다.
- RDS가 이미 쓰기를 받았다면 EC2로 즉시 되돌리지 않고 역방향 복제 catch-up 뒤 검증된 `rollback`만 수행한다.
- pgbench PID, 종료 코드, 진행 로그, 트랜잭션 로그와 k6 로그·summary JSON·실제 종료 코드를 결과 디렉터리에 저장한다.

### 3.3 PostgreSQL·복제 설정

| 설정 | 값 또는 구성 | 목적 |
| --- | --- | --- |
| `wal_level` | `logical` | 논리 복제에 필요한 변경 정보 기록 |
| `max_replication_slots` | `10` | 정·역방향 슬롯과 운영 여유 확보 |
| `max_wal_senders` | `10` | 복제 송신 연결 허용 |
| `max_slot_wal_keep_size` | `2GB` | 구독 중단 시 슬롯 때문에 EC2 WAL이 무제한 쌓이는 상황 방지 |
| EC2 PostgreSQL 포트 | EC2 사설 IP의 `5432`만 바인딩 | RDS가 정방향 복제를 위해 EC2 PostgreSQL에 접속 |
| 보안 그룹 | RDS SG 아웃바운드 → EC2, EC2 SG 인바운드 ← RDS | 정방향 연결 허용; 역방향은 EC2→RDS 연결 허용 |
| 복제 계정 | `lookddak_migration`에 `LOGIN`, `REPLICATION`, DB `CONNECT`, 스키마 `USAGE`, 대상 테이블 `SELECT` | 최초 복사와 변경 스트림 읽기 |
| 애플리케이션 계정 | EC2·RDS에 같은 `lookddak_app` 역할과 비밀번호 | PgBouncer 전환 뒤 기존·신규 연결 인증 일치 |
| 정방향 | EC2 Publication `lookddak_pg_forward_pub` → RDS Subscription `lookddak_pg_forward_sub` / Slot `lookddak_pg_forward_slot` | EC2 변경을 RDS에 초기 복사하고 실시간 반영 |
| 역방향 | RDS Publication `lookddak_pg_rollback_pub` → EC2 Subscription `lookddak_pg_rollback_sub` / Slot `lookddak_pg_rollback_slot` | RDS 전환 후 변경을 EC2에 반영해 롤백 가능 상태 유지 |
| Subscription origin | `origin='none'` | 양방향 구성에서 복제된 변경이 다시 반대편으로 순환하는 것을 방지 |
| 준비 상태 | 정방향은 초기 복사 완료·활성, 역방향은 `enabled=false`, `copy_data=false` | 평상시 EC2가 writer이고 전환 시에만 역방향을 활성화 |

Publication 대상은 `public.products`, `public.usage_amount`, `public.migration_test_events`, `langgraph.checkpoint_blobs`, `langgraph.checkpoint_migrations`, `langgraph.checkpoint_writes`, `langgraph.checkpoints`의 7개 테이블이다. 운영 실제 스키마가 이 목록과 다르면 자동화의 고정 목록을 먼저 수정하고 양쪽 Publication·Subscription 등록 상태를 다시 준비한다.

### 3.4 PgBouncer·컨테이너·관찰 설정

| 항목 | 설정 | 목적 |
| --- | --- | --- |
| PgBouncer | `pool_mode=transaction`, `default_pool_size=10`, `reserve_pool_size=5`, `max_db_connections=20`, `max_client_conn=100` | 트랜잭션 단위 연결 재사용과 연결 수 제한 |
| Prepared statement | `max_prepared_statements=200`, `track_extra_parameters=search_path` | 애플리케이션 및 LangGraph의 search path와 prepared statement 지원 |
| PgBouncer 운영 파일 | 현재 파일, EC2 대상 파일, RDS 대상 파일을 분리 | 전환 시 승인된 대상 파일을 복사한 뒤 `RELOAD`·`RECONNECT` |
| pgbench 컨테이너 | 호스트 포트 미공개, DB 네트워크만 사용, 스크립트 read-only·결과 디렉터리 write mount | 가벼운 독립 부하 발생기와 결과 보존 |
| pgbench 실행 | `-M simple -c 4 -j 2 -R 30 -L 5000 -T 600 -P 5` | 4개 지속 연결, 총 30 TPS, 최대 지연 5초, 10분 실행 |
| k6 | 비용 없는 읽기 경로, 기본 10 RPS·최대 20 RPS, p99 5초 미만, 실패율 0, dropped iteration 0 | 사용자 관점 중단 여부 판정 |
| Nginx 요청 ID | 전달된 `X-Request-ID` 유지, 없으면 Nginx `$request_id` 생성 및 access log 기록 | k6 요청과 Nginx 로그 연결 |
| 결과 경로 | 실행별 `results/<RUN_ID>/` | pgbench·k6·전환·정합성 결과 분리 |

Dev의 PostgreSQL 컨테이너 메모리 768MB와 사설 IP는 운영 설정으로 복사하지 않는다. 운영에서는 실제 인스턴스 메모리와 기존 사용량을 기준으로 컨테이너 한도를 정하고, 운영 EC2의 실제 사설 IP 및 운영 보안 그룹을 사용한다.

### 3.5 테스트 이벤트 테이블

운영 EC2와 RDS 양쪽에 동일한 `public.migration_test_events` 테이블을 만들고 양쪽 Publication에 포함한다. 이 테이블은 서비스 데이터와 섞이지 않는 마이그레이션 검증 전용 테이블이다.

| 컬럼 | 용도 |
| --- | --- |
| `event_id text PRIMARY KEY` | `run_id-client_id-event_no` 형식의 전역 고유 이벤트 ID |
| `run_id text NOT NULL` | 실행 회차 구분 및 해당 회차 데이터만 조회·삭제 |
| `client_id integer NOT NULL` | pgbench 가상 클라이언트 구분 |
| `event_no bigint NOT NULL` | 클라이언트별 순차 번호 |
| `payload jsonb NOT NULL` | 발생 방향, 클라이언트, 순번, 대기시간 기록 |
| `created_at timestamptz NOT NULL` | DB에 기록된 실제 시각 |

`UNIQUE (run_id, client_id, event_no)`와 `run_id` 인덱스를 두고, `lookddak_app`에는 `SELECT`, `INSERT`, `DELETE`, `lookddak_migration`에는 `SELECT`를 부여한다. pgbench 성공 트랜잭션 수와 해당 `run_id`의 행 수가 같고, `event_id` 중복이 0이며, EC2·RDS 체크섬이 같아야 성공이다.

</details>

<details>
<summary><h2>4. 전환 전 필수 준비</h2></summary>


### 4.1 최소 하루 전

- [ ]  운영 EC2 PostgreSQL의 최신 백업과 복구 가능 여부 확인
- [ ]  운영 RDS 스냅샷 생성 계획 확인
- [ ]  EC2와 RDS의 테이블·컬럼·인덱스·확장·권한이 동일한지 확인
- [ ]  운영 대상 테이블과 Publication 등록 테이블 목록 일치 확인
- [ ]  복제 전용 계정의 `LOGIN`, `REPLICATION`, `CONNECT`, 스키마 `USAGE`, 테이블 `SELECT` 확인
- [ ]  정방향 초기 복사 완료 및 모든 테이블 `ready` 상태 확인
- [ ]  RDS가 초기 데이터를 받은 뒤 EC2의 변경을 실시간으로 따라오는지 확인
- [ ]  운영의 실제 WAL 생성량을 측정하고 `max_slot_wal_keep_size`와 디스크 여유가 복제 장애 복구 시간에 충분한지 확인
- [ ]  운영용 PgBouncer EC2/RDS 설정 파일과 자동화 스크립트의 DB 주소·계정·경로 확인
- [ ]  Dev 이름과 경로가 하드코딩되지 않은 운영 전용 스크립트로 `check` 모드 실행
- [ ]  EC2와 RDS에 동일한 `lookddak_app` 역할이 있고 같은 인증값으로 직접 연결되는지 확인
- [ ]  EC2용·RDS용 PgBouncer 설정이 모두 `lookddak_app`을 backend 사용자로 사용하는지 확인
- [ ]  운영 admin·app·migration 계정의 SSM Parameter Store 항목 존재와 EC2 IAM 읽기 권한 확인
- [ ]  Publication과 Subscription에 운영 대상 테이블이 모두 등록되고 초기 동기화 상태가 `ready`인지 확인
- [ ]  운영 자동화 파일과 승인된 로컬 원본의 SHA-256 checksum 일치 확인
- [ ]  `bash -n`과 SSM 세션의 `check` 모드가 완료되며 `timeout --foreground`가 적용됐는지 확인
- [ ]  결과 디렉터리 생성·쓰기·읽기 권한과 고유 RUN_ID 생성 규칙 확인

논리 복제의 subscriber worker는 `pg_stat_subscription`, 누적 오류는 `pg_stat_subscription_stats`, publisher의 슬롯은 `pg_replication_slots`에서 확인한다. PostgreSQL 논리 복제 모니터링

### 4.2 전환 30분 전

- [ ]  팀에 DB 전환 시작 시간과 배포 동결 공지
- [ ]  FastAPI를 포함해 DB를 사용하는 애플리케이션 배포 중지
- [ ]  DDL, 배치, 데이터 적재, 수동 SQL 작업 중지
- [ ]  RDS 전환 후 EC2로 돌아갈 롤백 담당자와 명령 실행 담당자 지정
- [ ]  k6, 테스트 이벤트 쓰기, 복제 지연, 애플리케이션 오류율 대시보드 시작
- [ ]  최근 15분 실제 쓰기 TPS를 기록하고 테스트 30 TPS를 더한 총부하가 운영 합의 상한 이내인지 확인
- [ ]  RDS CPU가 지속적으로 60% 미만이고 메모리·스토리지·연결 수에 여유가 있는지 확인
- [ ]  EC2와 RDS의 전체 행 수와 체크섬 사전 비교
- [ ]  `/tmp` 전환 lock을 보유한 프로세스가 없는지 `fuser` 또는 `lslocks`로 확인
- [ ]  중단된 pgbench·전환·timeout 프로세스가 남아 있지 않은지 확인
- [ ]  k6 인증 refresh와 읽기 요청을 포함한 75초 smoke test 성공
- [ ]  k6 부하 발생기 IP가 운영 Nginx rate limit 정책과 충돌하지 않는지 확인
- [ ]  k6 summary JSON·실행 로그·종료 코드 파일이 실제 생성되는지 smoke test 결과로 확인
- [ ]  pgbench 30 TPS를 2분간 먼저 실행해 목표 TPS 유지, 실패·skipped 0건, 복제 지연 증가 없음 확인
- [ ]  PostgreSQL·PgBouncer·애플리케이션 컨테이너 또는 서비스가 모두 healthy인지 확인

### 4.3 전환 직전 Go/No-Go 확인

아래 항목이 하나라도 충족되지 않으면 전환하지 않는다.

| 확인 항목 | Go 기준 |
| --- | --- |
| 장기 트랜잭션 | 10초 이상 열린 트랜잭션 0개 |
| 정방향 subscription | 활성화 및 worker 정상 |
| 정방향 replication slot | active, `wal_status` 정상 |
| 복제 오류 | 신규 apply/sync 오류 0건 |
| 복제 지연 | 목표 LSN 도달을 5초 간격으로 2회 확인 |
| 스키마 변경 | 진행 중인 DDL 0건 |
| 테스트 이벤트 | EC2와 RDS 수량·고유 ID 일치 |
| PgBouncer | EC2 연결, PAUSE 해제 상태 |
| 애플리케이션 | 주요 기능과 비용 없는 읽기 API 정상 |
| 담당자 | 실행·감시·롤백 담당자 모두 대기 |
| 실행 잠금 | 다른 전환 프로세스와 lock 소유자 없음 |
| 인증 일치 | EC2·RDS·PgBouncer 모두 `lookddak_app`으로 신규 연결 성공 |
| 결과 저장 | RUN_ID 미사용, 로그·summary·exit 파일 경로 쓰기 가능 |
| 테스트 쓰기 | pgbench 30 TPS 유지, failed·skipped 0건, 트랜잭션 지연 5초 미만 |
| 자원 상태 | EC2 PostgreSQL·RDS CPU 70% 미만, 메모리·연결 수 여유, 지연이 계속 증가하지 않음 |

</details>

<details>
<summary><h2>5. 운영 전환 실행 순서</h2></summary>


### 5.1 관찰 시작

1. k6 읽기 관찰과 30 TPS 테스트 이벤트 쓰기를 시작한다.
2. 애플리케이션 5xx, DB 연결 오류, RDS 지표, 복제 지연을 한 화면에서 확인한다.
3. 전환 시작 시각과 실행 ID를 기록한다.
4. k6 로그, summary JSON, 실제 종료 코드를 각각 별도 파일에 저장한다.
5. 전환 스크립트는 OS lock을 획득한 하나의 프로세스만 실행한다.
6. pgbench가 2분 동안 30 TPS를 유지하고 실패·skipped 0건인 것을 확인한 뒤 전환한다.

### 5.2 EC2에서 RDS로 전환

1. PgBouncer에서 대상 DB를 `PAUSE`한다.
2. PAUSE가 10초 안에 완료되지 않으면 즉시 전환을 중단하고 EC2를 유지한다.
3. EC2의 현재 WAL LSN을 기록하고 RDS가 해당 위치까지 반영했는지 확인한다.
4. 운영에서 사용하는 모든 시퀀스 값을 EC2에서 RDS로 맞춘다.
5. 정방향 구독을 중지한다.
6. RDS에 역방향 복제 슬롯을 만들고 EC2의 역방향 구독을 활성화한다.
7. 역방향 worker와 슬롯이 정상인지 확인한다.
8. PgBouncer 설정을 RDS로 변경하고 `RELOAD`한다.
9. 기존 EC2 서버 연결을 정리한 뒤 PgBouncer를 `RESUME`한다.
10. 전체 PAUSE가 30초를 넘지 않았는지 확인한다.

위 절차는 하나의 승인된 자동화 명령으로 실행한다. PAUSE 이후 명령을 운영자가 수동으로 복사해 이어 붙이지 않으며, 중간 단계가 실패하면 자동 복구 분기가 EC2 또는 이미 쓰기가 시작된 RDS 중 안전한 writer를 유지해야 한다.

새 연결을 모두 같은 시점에 RDS로 보내야 하므로 점진적 전환이 아니라 PAUSE 후 연결 대상을 변경한다. PgBouncer 공식 문서도 모든 연결을 동시에 바꿔야 하는 경우 PAUSE 사용을 안내한다. PgBouncer 관리 명령

### 5.3 전환 직후 확인

전환 후 처음 5분은 배포나 다른 작업을 하지 않고 아래 항목만 확인한다.

- [ ]  PgBouncer를 통한 새 연결의 실제 backend가 RDS인지 확인
- [ ]  기존 애플리케이션 연결과 테스트 이벤트 쓰기가 계속되는지 확인
- [ ]  k6 요청의 HTTP 상태와 p99 지연 확인
- [ ]  RDS에서 테스트 이벤트가 증가하는지 확인
- [ ]  역방향 복제로 같은 이벤트가 EC2에 도착하는지 확인
- [ ]  중복 event ID와 누락 이벤트가 0건인지 확인
- [ ]  RDS CPU·메모리·연결 수·스토리지 이상 여부 확인
- [ ]  복제 apply/sync 오류가 증가하지 않는지 확인

</details>

<details>
<summary><h2>6. 롤백 기준과 실행 순서</h2></summary>


### 6.1 RDS 쓰기 시작 전

PAUSE 중 다음 문제가 발생하면 설정을 바꾸지 않고 EC2에서 다시 RESUME한다.

- PAUSE가 10초 안에 완료되지 않음
- RDS가 목표 LSN까지 따라오지 못함
- 시퀀스 동기화 실패
- 역방향 복제 슬롯 또는 worker 준비 실패
- PgBouncer RDS 설정 검증 실패

장기 트랜잭션 R2에서 이 경로가 검증됐다. 전환 자동화는 RDS로 잘못 넘어가지 않고 EC2 경로를 유지했으며 기존 트랜잭션도 유실되지 않았다.

### 6.2 RDS 쓰기 시작 후

다음 중 하나가 발생하면 신규 배포를 중지하고 롤백 여부를 즉시 결정한다.

- 주요 API 또는 핵심 사용자 기능 실패
- DB 인증·연결 오류가 지속됨
- 통제된 k6 요청에서 연속적인 5xx 또는 timeout 발생
- pgbench failed·skipped 발생, 목표 TPS 급락 또는 트랜잭션 지연 5초 초과
- 역방향 복제 오류 발생 또는 지연이 계속 증가함
- 테스트 이벤트 누락·중복·체크섬 불일치
- RDS CPU·메모리·스토리지 상태가 빠르게 악화됨

롤백 순서는 다음과 같다.

1. PgBouncer를 `PAUSE`한다.
2. RDS의 마지막 WAL이 EC2에 반영될 때까지 기다린다.
3. 테스트 이벤트 수와 고유 ID가 같은지 확인한다.
4. 모든 시퀀스 값을 RDS에서 EC2로 맞춘다.
5. 역방향 구독을 중지하고 정방향 구독을 다시 활성화한다.
6. PgBouncer 연결 대상을 EC2로 되돌린다.
7. 새 연결의 backend가 EC2인지 확인한다.
8. PgBouncer를 `RESUME`한다.
9. 역방향 슬롯을 제거하고 정방향 복제 상태를 확인한다.

</details>

<details>
<summary><h2>7. 롤백 가능 시간 운영</h2></summary>


RDS 전환 후 최소 2시간은 롤백 가능 상태를 유지한다.

- RDS를 유일한 애플리케이션 writer로 사용한다.
- EC2에는 역방향 논리 복제로만 변경을 전달한다.
- V2 애플리케이션이나 별도 writer를 추가하지 않는다.
- DDL과 테이블 구조 변경을 하지 않는다.
- 15분 간격으로 역방향 복제 지연과 오류를 확인한다.
- 운영 기능, 테스트 이벤트, 주요 테이블 행 수를 반복 확인한다.

2시간은 초기 운영 관찰을 위한 기본값이다. 실제 장애 대응에 더 긴 시간이 필요하면 사전에 측정한 WAL 생성량과 슬롯 보관 한도, RDS 스토리지 여유를 근거로 연장한다. 슬롯이 필요한 WAL을 잃으면 단순 재활성화만으로 복제를 재개할 수 없으므로 시간을 임의로 늘리지 않는다.

</details>

<details>
<summary><h2>8. 마이그레이션 종료 조건</h2></summary>


다음 조건을 모두 만족하면 RDS를 최종 운영 DB로 확정한다.

- [ ]  전환 후 2시간 동안 주요 기능 오류 없음
- [ ]  통제된 k6와 실제 트래픽의 오류율이 기존 기준 이내
- [ ]  테스트 이벤트 누락·중복 0건
- [ ]  전체 대상 테이블의 사후 행 수·체크섬 검증 완료
- [ ]  역방향 복제 오류 0건, 지연 0 확인
- [ ]  RDS CPU·메모리·연결 수·스토리지 안정
- [ ]  롤백이 필요하지 않다는 담당자 합의

종료가 확정되면 역방향 구독과 슬롯을 정리하고, EC2 PostgreSQL은 즉시 삭제하지 않고 읽기 전용 보관 기간을 정해 유지한다. RDS 스냅샷을 생성하고 애플리케이션의 최종 DB 연결 정보와 운영 문서를 RDS 기준으로 갱신한다.

</details>

<details>
<summary><h2>9. 운영 중 하지 말아야 할 작업</h2></summary>


- 채팅·추천·임베딩·VTON처럼 외부 AI API 비용이 발생하는 경로로 부하를 만들지 않는다.
- `migration_test_events` 이외의 실제 업무 테이블에 pgbench 테스트 데이터를 기록하지 않는다.
- 실제 사용자 쓰기와 합산한 부하 및 DB 자원 상태를 확인하지 않고 30 TPS를 시작하지 않는다.
- PAUSE 중 전체 테이블 체크섬을 계산하지 않는다.
- 장기 트랜잭션이 열린 상태에서 전환을 강행하지 않는다.
- 정방향과 역방향에서 동시에 애플리케이션 쓰기를 허용하지 않는다.
- 롤백 가능 시간 동안 DDL이나 스키마 마이그레이션을 수행하지 않는다.
- 복제 오류를 무시하고 subscription을 재생성하거나 LSN을 건너뛰지 않는다.
- 비밀번호를 명령행·로그·문서에 기록하지 않는다.
- 비활성 subscription에 전환 도중 `REFRESH PUBLICATION`을 실행하지 않는다.
- lock 파일만 임의로 삭제하거나 소유 프로세스를 확인하지 않은 채 강제 종료하지 않는다.
- Dev 실행 ID, DB 주소, SSM 경로가 남아 있는 스크립트를 운영에서 실행하지 않는다.
- k6 인증 smoke test와 rate limit 확인 없이 본 관찰을 시작하지 않는다.
- 종료 코드와 summary 파일이 없는 k6 실행을 최종 성공 근거로 사용하지 않는다.

</details>

<details>
<summary><h2>10. 최종 판단</h2></summary>


운영에서도 R2와 같은 논리 복제 및 PgBouncer 전환 구조를 사용하는 것이 적절하다. R2에서 30 TPS, 20 RPS, 양방향 복제, 2~3초 PAUSE, 데이터 무결성, 장기 트랜잭션 발생 시 안전 중단까지 확인했기 때문이다.

운영에서는 실제 트래픽을 유지하면서 외부 AI API를 호출하지 않는 테스트 이벤트를 30 TPS로 10분간 기록하고, 비용 없는 읽기 요청으로 서비스 중단 여부를 관찰한다. 30 TPS는 V2 평균 쓰기 트랜잭션 추정치 27~34 TPS와 R2 실측 30.27 TPS를 근거로 한다. 다만 실제 사용자 쓰기와 합산한 부하가 운영 합의 상한을 넘거나 DB 자원 여유가 부족하면 10 TPS로 낮추거나 전환을 연기한다.

전환은 장기 트랜잭션 0개, 복제 지연 0, 복제 오류 0, pgbench 실패·skipped 0건인 시점에 수행한다. PAUSE가 10초 안에 끝나지 않으면 전환을 중단하고, 전체 전환 PAUSE는 30초를 넘기지 않는다.

이 방식은 R2에서 성공한 절차를 유지하면서 운영 데이터 규모와 실제 사용자 트래픽 때문에 발생할 수 있는 추가 위험을 줄인다.

</details>

<details>
<summary><h2>참고 자료</h2></summary>


- PostgreSQL 16 논리 복제
- PostgreSQL 16 논리 복제 모니터링
- PostgreSQL 16 논리 복제 제약
- PostgreSQL 16 논리 복제 충돌
- PgBouncer 관리 명령
- 대상: 운영 EC2 PostgreSQL → 운영 RDS PostgreSQL
- 방식: PostgreSQL 논리 복제 + PgBouncer 연결 전환
- 기준 리허설: R1·R2 및 장기 트랜잭션 사고 주입
- 목표: 데이터 유실·중복 없이 짧은 PAUSE로 RDS 전환, 문제 발생 시 EC2로 안전하게 롤백
</details>