<h2>1. 리허설 구조</h2>

구분 | 리허설 내용 | 핵심 합격 기준
-- | -- | --
G0 사전 준비 | Dev RDS 준비, PgBouncer 투입·재시작 리허설, 복제 연결, 측정 도구, 기준 설정 | PgBouncer 기능 정상, PAUSE 뒤 PG 재시작 실패 0건, 복제·롤백 준비 완료
R1 기본 리허설 | 작은 데이터로 초기 복사 → PAUSE 전환 → 역복제 → 롤백 | 전체 절차 성공, 데이터 유실·중복 0건
R2 실전 리허설 | 확대 데이터와 k6 부하 · 전환을 가로지르는 긴 AI 작업 + 직후 같은 사용자 요청 · 긴 트랜잭션·복제 지연 주입 · 전환·롤백 | 전환·롤백 구간 실패 요청·유실·중복·덮어쓰기 0건, 합의한 PAUSE 시간 안에 전환, 연속 2회 합격

## 2. G0 리허설 사전 준비

| 순서 | 준비 작업 | 핵심 내용 | 완료 기준 |
| --- | --- | --- | --- |
| 1 | Dev RDS 준비 | RDS 생성 (`rds.logical_replication=1`은 만들 때 켜 둠) 

· 운영 DB에서 뽑은 스키마로 pgvector·테이블·인덱스·권한을 만들어 둠 | 두 DB의 테이블 구조와 pgvector가 같음 |
| 2 | PgBouncer 투입 + 재시작 리허설 (k6 켠 상태) | ① FastAPI를 PgBouncer 주소로 다시 띄우고 채팅·추천·사용량 기록을 써 봄 · 

② 요청이 들어오는 중에 PAUSE → PG 재시작(`wal_level=logical`) → RESUME | 기능 정상, ①에서 멈춘 시간 기록, ②에서 실패 0건, `SHOW wal_level` 결과가 logical (실패하면 R1로 가지 않고 방식 재검토) |
| 3 | 복제 연결 준비 | 복제 전용 계정 · 보안 그룹에서 RDS → EC2 접속 허용 

· socat 중계 컨테이너로 포트 열기 

· `max_slot_wal_keep_size` 한도 설정 · 롤백용 역방향 구독을 꺼 둔 상태로 미리 만들어 둠 (`enabled=false`, `copy_data=false`) | 정방향 복제를 시작할 수 있음, 역방향 구독이 만들어져 있음 |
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

*보안 그룹 추가 규칙

| 보안그룹 | 방향 | 허용 대상 |
| --- | --- | --- |
| EC2 `sg-07f9e743bc8b52fc3` | 아웃바운드 | RDS SG `sg-0e95dfd3170f6db68`의 TCP 5432 |
| RDS `sg-0e95dfd3170f6db68` | 인바운드 | EC2 SG `sg-07f9e743bc8b52fc3`에서 오는 TCP 5432 |

*계정 및 권한 설정

| 계정 | 용도 | 설정한 권한 |
| --- | --- | --- |
| `lookddak_admin` | 관리자·구조 복원 작업 | 복원한 테이블과 시퀀스의 소유자 |
| `lookddak_app` | 앱의 DB 사용 | DB 접속, 스키마 사용, 테이블 읽기·쓰기, 시퀀스 사용. `langgraph`에는 객체 생성 권한도 부여 |
| `lookddak_migration` | 복제 연결 | DB 접속, 스키마 사용, 복제 대상 테이블 읽기, `rds_replication` 역할 |

*복원한 테이블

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

*transaction mode — 트랜잭션이 시작될 때만 DB 실제 커넥션을 할당하고, 트랜잭션이 끝나면(Commit/Rollback) 즉시 커넥션을 회수하여 다른 클라이언트에게 넘겨주는 방식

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

<img width="2048" height="1097" alt="image" src="https://github.com/user-attachments/assets/45f34214-e7ee-4cad-8d5a-a4a5bea01023" />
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

<img width="2048" height="1083" alt="image" src="https://github.com/user-attachments/assets/d277e505-6a39-48cf-aee1-8b4b9bdf781c" />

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

<img width="2048" height="1085" alt="image" src="https://github.com/user-attachments/assets/2b16efc0-aa28-46da-b227-24ff479b3d35" />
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

!`max_slot_wal_keep_size` 2GB 설정

`max_slot_wal_keep_size` 2GB 설정

#### 5. 정방향·역방향 Publication과 Subscription 준비

복제 방향에 맞춰 양쪽 PostgreSQL에 publication과 subscription을 구성했다.

| 방향 | Publication | Subscription |
| --- | --- | --- |
| 정방향 EC2 → RDS | EC2 `lookddak_pg_forward_pub` | RDS `lookddak_pg_forward_sub` |
| 역방향 RDS → EC2 | RDS `lookddak_pg_rollback_pub` | EC2 `lookddak_pg_rollback_sub` |

최종 검증 결과 RDS의 정방향 subscription이 EC2 컨테이너 PostgreSQL에 연결했고, EC2의 역방향 subscription도 RDS에 연결했다. 양쪽 연결 정의는 준비됐지만 subscription이 비활성 상태이므로 초기 데이터 복사와 실시간 변경 데이터 복제는 아직 시작되지 않았다.

### 참고 자료

- [PostgreSQL 16 논리 복제 개요](https://www.postgresql.org/docs/16/logical-replication.html)
- [PostgreSQL 16 논리 복제 보안과 권한](https://www.postgresql.org/docs/16/logical-replication-security.html)
- [PostgreSQL 16 CREATE PUBLICATION](https://www.postgresql.org/docs/16/sql-createpublication.html)
- [PostgreSQL 16 CREATE SUBSCRIPTION](https://www.postgresql.org/docs/16/sql-createsubscription.html)
- [PostgreSQL 16 복제 설정과 max_slot_wal_keep_size](https://www.postgresql.org/docs/16/runtime-config-replication.html)
- [PostgreSQL 16 논리 복제 모니터링](https://www.postgresql.org/docs/16/logical-replication-monitoring.html)