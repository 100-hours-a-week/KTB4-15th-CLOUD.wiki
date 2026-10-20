# V2 Dev·Prod 서버 Terraform 기반 구축

## 1. V2 Dev 서버 구축

VPC

- v1 dev - v2 dev 동일
- v1 prod - v2 prod 동일

총 2개로 운영

### 작업 순서

**숙지사항**

- 모든 PR에서 Prod 리소스 변경이 0인지 확인
- 각 번호가 issue & pr 단위
- V2 코드는 `infra/environments/dev/v2/` 아래에 배치
- 루트 모듈 연결은 기존 `main.tf`를 수정하지 않고 `infra/environments/dev-v2.tf`에서 처리
- 기존 V1 Dev VPC `10.30.0.0/16`와 DB subnet을 재사용
- Dev는 운영과 같은 구성 요소·네트워크 경로·Task 크기를 사용 — 평상시 Task 수만 서비스별 1개로 축소
- MySQL Green은 현재 Terraform으로 생성하지 않음
- V1 EC2 → PostgreSQL RDS 연결도 지금은 허용하지 않는다. 마이그레이션 단계에서 별도 SG 변경으로 연다
- 평상시 개발 중에는 V2 PostgreSQL 쓰기를 허용한다. 리허설 시작 전에 데이터를 초기화하고 쓰기 주체를 통제
- SQS는 Spring이 VTON 작업을 발행하고 FastAPI가 소비하기 위한 큐
- Crawler는 EventBridge Scheduler로 실행되며 29CM 크롤링 후 PostgreSQL을 갱신

#### 1. V2 네트워크(완료)

```
기존 Public 2a  10.30.1.0/24
신규 Public 2c  10.30.2.0/24

Private App 2a  10.30.21.0/24
Private App 2c  10.30.22.0/24

기존 Private DB 2a  10.30.11.0/24
기존 Private DB 2c  10.30.12.0/24
```

추가로 아래 리소스 구축

- Public 2c subnet
- Public 2c route table
- 기존 Dev VPC의 Internet Gateway 조회
- NAT Gateway 1개
- NAT용 EIP
- Private App route table
- Private App 2a/2c route association
- V2 전용 Security Group

NAT(1개)

```
Public 2c:
  Internet Gateway 연결
  NAT Gateway 배치

Private App 2a:
  0.0.0.0/0 → NAT Gateway

Private App 2c:
  0.0.0.0/0 → NAT Gateway
```

#### 2. V2 보안그룹(완료)

```
lookddak-dev-v2-alb-sg
lookddak-dev-v2-nextjs-sg
lookddak-dev-v2-spring-sg
lookddak-dev-v2-fastapi-sg
lookddak-dev-v2-crawler-sg
lookddak-dev-v2-postgresql-sg
```

주요 통신 규칙

```
Internet:
  ├─ 80 → ALB
  └─ 443 → ALB

ALB:
  ├─ 3000 → Next.js
  └─ 8080 → Spring

Spring:
  ├─ 3306 → 기존 Dev MySQL
  ├─ 8000 → FastAPI
  └─ SQS SendMessage

FastAPI:
  ├─ 5432 → PostgreSQL RDS
  ├─ 443 → OpenAI·Runware 및 AWS API
  └─ SQS ReceiveMessage/DeleteMessage

Crawler:
  ├─ 5432 → PostgreSQL RDS
  └─ 443 → 29CM 크롤링 대상

PostgreSQL RDS:
  ├─ 5432 ← FastAPI
  └─ 5432 ← Crawler
```

#### 3. V2 IAM·ECS Cluster 기반 구성(완료)

- ECS Cluster `lookddak-dev-v2`
- Container Insights 활성화
- ECS Task Execution Role
- 서비스별 Task Role
- CloudWatch Log Group

Role

- Execution Role
    
    모든 Task가 공통으로 필요한 권한:
    
    - ECR 이미지 pull
    - 필요한 Parameter Store 조회
    - SecureString용 KMS decrypt

- Next.js Task Role
    - 기본적으로 AWS 권한 없음
    - 실제 서버 측 S3 접근이 확인될 때만 S3 권한 추가
    
- Spring Task Role
    - Dev S3 읽기·쓰기
    - VTON SQS `SendMessage`
    - 필요한 AWS API 접근
    
- FastAPI Task Role
    - Dev S3 읽기·쓰기
    - Message Visibility 변경
    - Queue 속성 조회
    
- Crawler Task Role
    - PostgreSQL 접속은 IAM이 아니라 네트워크와 DB 계정으로 제어
    - 크롤링 결과에서 S3가 실제 필요한 경우에만 Dev S3 권한 추가
    
- Crawler Scheduler Role
    - `ecs:RunTask`
    - Crawler Task Role과 Execution Role에 대한 `iam:PassRole`

#### 4. V2 ALB & Staging DNS(완료)

- Internet-facing ALB
- HTTP 80 Listener → HTTPS Redirect
- HTTPS 443 Listener
- ACM 인증서
- V2 Next.js Target Group
- V2 Spring Target Group
- V1 Dev Target Group 연동
- Listener Rule 기반 V1/V2 경로 분리
- Route 53 `dev.lookddak.com`
- CDN 제외
- 서비스용 DNS A Alias는 ECS Service 연결 이후 생성

```yaml
Domain: dev.lookddak.com

V2 Dev Frontend:
  https://dev.lookddak.com/v2
  https://dev.lookddak.com/v2/*

V2 Dev API:
  https://dev.lookddak.com/v2/api
  https://dev.lookddak.com/v2/api/*
```

*v1 dev 도메인은 작업 범위에서 제외

ALB 구성

```yaml
Name: lookddak-dev-v2-alb
Type: Application Load Balancer
Scheme: internet-facing
IP address type: ipv4
Security Group: lookddak-dev-v2-alb-sg
```

subnet

```yaml
기존 Public 2a  10.30.1.0/24  ap-northeast-2a
신규 Public 2c  10.30.2.0/24  ap-northeast-2c
```

ALB는 서로 다른 두 AZ의 subnet을 요구

routing

```
stg.lookddak.com/
  └─ Next.js Target Group : 3000

stg.lookddak.com/api
stg.lookddak.com/api/*
  └─ Spring Target Group : 8080
```

Target Group 설정

```yaml
# Next.js
Name: lookddak-dev-v2-nextjs-tg
Target type: ip
Protocol: HTTP
Port: 3000
Protocol version: HTTP1
Target 등록: 하지 않음

# Spring
Name: lookddak-dev-v2-spring-tg
Target type: ip
Protocol: HTTP
Port: 8080
Protocol version: HTTP1
Target 등록: 하지 않음
```

현재는 ECS Service가 없으므로 Target Group만 생성하고 Target은 등록하지 않는다.
커스텀 헬스 체크 설정은 작성하지 않는다. Target Group에 기본 설정이 존재하더라도 등록된 Target이 없으므로 현재 단계에서는 헬스 상태를 평가하지 않는다.

Listener 구성

```yaml
# HTTP Listner
Port: 80
Protocol: HTTP

Default action:
  Redirect:
    Protocol: HTTPS
    Port: 443
    Status code: HTTP_301

# HTTPS Listener
Port: 443
Protocol: HTTPS
Certificate: dev.lookddak.com을 포함하는 ACM 인증서

Default action:
  Fixed response:
    Status code: 404
    Content type: text/plain
```

routing

```yaml
dev.lookddak.com/v2:
  └─ V2 Next.js Target Group : 3000

dev.lookddak.com/v2/*:
  └─ V2 Next.js Target Group : 3000

dev.lookddak.com/v2/api:
  └─ V2 Spring Target Group : 8080

dev.lookddak.com/v2/api/*:
  └─ V2 Spring Target Group : 8080

그 외 경로:
  └─ HTTP 404
```

ACM 인증서

```yaml
Region: ap-northeast-2
Domain: dev.lookddak.com
Validation: Route 53 DNS validation
Attach: ALB HTTPS 443 Listener
```

- 서울 리전에 `stg.lookddak.com`을 포함하는 `ISSUED` 인증서 조회
- 기존 `.lookddak.com` 인증서가 있으면 재사용
- 사용할 수 있는 인증서가 없으면 `stg.lookddak.com` 인증서 생성
- Route 53 DNS 검증 레코드 생성
- 인증서 발급 완료 후 HTTPS Listener  연결

#### 5. RDS Postgres 생성(완료)

```yaml
Identifier:              lookddak-dev-postgresql
Engine:                  PostgreSQL 16.15
Parameter family:        postgres16
Instance class:          db.t4g.small

Storage type:            gp3
Allocated storage:       20GiB
Max allocated storage:   100GiB

Deployment:              Multi-AZ DB instance
Standby:                 RDS가 다른 AZ에 자동 생성
Public access:           false
Subnet:                  기존 Private DB 2a/2c
Security Group:          lookddak-dev-v2-postgresql-sg

Encryption:              true
Backup retention:        7일
Deletion protection:     true
Skip final snapshot:     false
Final snapshot:          삭제 시 필수

Logs:
  - postgresql
  - upgrade

Extension:
  pgvector: 0.8.2
```

**Multi-AZ 구성**

```yaml
Primary:
  위치: Private DB subnet 중 한 AZ
  역할: 애플리케이션 연결 및 읽기·쓰기

Standby:
  위치: 다른 AZ
  역할: 동기식 복제 및 장애 시 승격
  직접 연결: 불가능
  읽기 분산: 불가능

Endpoint:
  애플리케이션은 하나의 RDS Endpoint 사용
  장애 조치 시 Endpoint가 새로운 Primary를 가리킴
```

- Primary와 Standby를 Terraform 리소스 두 개로 생성하지 않는다.
- `aws_db_instance` 하나에 `multi_az = true`를 지정한다.
- Multi-AZ는 가용성 구성이지 V1→V2 데이터 마이그레이션 수단이 아니다.
- Multi-AZ 비용은 Primary와 Standby 두 인스턴스를 기준으로 발생한다.

Parameter group

```
rds.logical_replication           = 1
max_replication_slots             = 10
max_wal_senders                   = 10
max_logical_replication_workers   = 4
max_worker_processes              = 8
max_slot_wal_keep_size            = 2048
```

| 파라미터 | 역할 | 이번 구성에서 필요한 이유 |
| --- | --- | --- |
| `rds.logical_replication` | RDS의 논리 WAL 생성을 활성화 | RDS가 역방향 복제의 Publisher가 되기 위해 필요 |
| `max_replication_slots` | 유지 가능한 Slot 및 Subscription 추적 수의 상한 | 정방향 Subscription과 역방향 Slot, 초기 테이블 동기화용 여유 확보 |
| `max_wal_senders` | WAL을 외부 Subscriber에 전달할 수 있는 연결 수 | RDS → V1 역방향 복제 연결에 필요 |
| `max_logical_replication_workers` | Apply·초기 동기화·병렬 적용 Worker 상한 | RDS가 정방향 Subscriber로 동작할 때 변경 사항 적용에 필요 |
| `max_worker_processes` | 논리 복제를 포함한 전체 Background Worker 상한 | 논리 복제 Worker가 실행될 상위 Worker Pool 제공 |
| `max_slot_wal_keep_size` | Slot으로 보존할 WAL 크기의 안전 상한 | 복제 중단 시 WAL이 계속 누적되어 스토리지를 소진하는 상황 방지 |

pgvector 설치

```sql
CREATE EXTENSION IF NOT EXISTS vector VERSION '0.8.2';
```

- RDS 엔진이 pgvector를 지원한다고 해서 확장이 자동 활성화되지는 않는다.
- RDS 생성 후 Migration 계정 또는 Admin 계정으로 대상 Database에 확장을 생성한다.
- 논리 복제 초기화 전에 V1과 V2의 확장 및 스키마를 동일하게 준비한다.

Parameter Store

```
# Terraform 관리: String
/lookddak/dev/postgresql/admin/username
/lookddak/dev/postgresql/host
/lookddak/dev/postgresql/port
/lookddak/dev/postgresql/database
/lookddak/dev/postgresql/app/username
/lookddak/dev/postgresql/migration/username

# 콘솔에서 수동 생성: SecureString
/lookddak/dev/postgresql/admin/password
/lookddak/dev/postgresql/app/password
/lookddak/dev/postgresql/migration/password
```

원칙은 다음을 고수한다.

- `host`, `port`, `database`, `username`은 Terraform이 `String`으로 생성한다.
- 비밀번호는 Terraform 리소스로 생성하지 않는다.
- Terraform 코드에는 SecureString의 경로만 `locals`, IAM 정책 또는 문서로 정의한다.
- 빈 값이나 `CHANGE_ME` 같은 임시 값은 넣지 않는다.
- Parameter Store는 값 없이 Parameter 이름만 생성할 수 없으므로, SecureString의 실제 리소스는 콘솔에서 값을 입력할 때 생성한다.
- 전체 `DATABASE_URL`은 저장하지 않고 ECS Task 시작 시 개별 Parameter를 조합한다.
- Admin 계정은 애플리케이션에서 사용하지 않는다.
- App 계정과 Migration 계정을 분리한다.
- App/Migration DB Role 생성은 별도 SQL 작업으로 수행한다.

#### 6. Crawler 기반 구성(완료)

**작업 범위**

- Crawler용 Dev ECR
- Crawler ECS Task Definition
- EventBridge Scheduler Group
- EventBridge Schedule
- 기존 Scheduler 실행 Role 연결
- 초기 Schedule 상태 `DISABLED`
- SQS 및 Queue 관련 IAM 권한 제외
- CloudWatch Log Group 및 로그 설정

Crawler 실행 구조

```yaml
EventBridge Scheduler:
  └─ ECS RunTask
      └─ Crawler Fargate Task
          ├─ HTTPS 443 → NAT Gateway → 29CM
          └─ PostgreSQL 5432 → 상품 데이터 INSERT/UPDATE
```

```sql
ECS Cluster:
  lookddak-dev-v2

Task Execution Role:
  lookddak-dev-v2-task-execution

Crawler Task Role:
  lookddak-dev-v2-crawler-task

Scheduler Role:
  lookddak-dev-v2-crawler-scheduler

Security Group:
  lookddak-dev-v2-crawler-sg

Private App Subnet:
  Private App 2a
  Private App 2c
```

- Crawler Task Role은 현재 AWS API 권한이 없다.
- PostgreSQL 접속은 IAM이 아니라 Security Group과 DB 계정으로 제어한다.
- Scheduler Role에는 Crawler Task에 대한 `ecs:RunTask`와 필요한 Role에 대한 `iam:PassRole`이 이미 구성되어 있다.
- Crawler의 HTTPS 및 PostgreSQL 통신 규칙도 이미 구성되어 있다.
- 동일한 IAM Role과 Security Group을 중복 생성하지 않는다.

Crawler ECR

```yaml
Name: lookddak-dev-crawler
Image tag mutability: IMMUTABLE
Image scanning: true
Encryption: AES256

Lifecycle:
  Untagged image: 1일 후 삭제
  Tagged image: 최신 10개 유지
```

- 현재 Dev ECR 네이밍과 수명 주기 정책에 맞춰 `lookddak-dev-crawler` 네이밍
- 운영 환경에서는 별도 `lookddak-crawler`를 생성하거나 이미지 승격 정책을 별도로 설계
- Task Definition에는 `latest`가 아니라 Git SHA 이미지 태그를 사용
- Crawler 저장소용 GitHub Actions ECR Push 권한은 별도 CI/CD 작업에서 구성

Task Definition

```yaml
Family: lookddak-dev-v2-crawler
Launch type: FARGATE
Network mode: awsvpc
Operating system: LINUX

Execution Role:
  lookddak-dev-v2-task-execution

Task Role:
  lookddak-dev-v2-crawler-task

Container name:
  crawler

Image:
  lookddak-dev-crawler:<git-sha>

Essential:
  true
```

Network

```yaml
Subnets:
  - Private App 2a
  - Private App 2c

Security Group:
  lookddak-dev-v2-crawler-sg

Assign public IP:
  false

External access:
  NAT Gateway를 통해 29CM HTTPS 접근
```

- Crawler는 ECS Service로 생성하지 않는다.
- ALB 및 Target Group에 연결하지 않는다.
- Scheduler가 필요할 때마다 독립적인 Fargate Task를 실행한다.
- Health Check는 구성하지 않는다.
- CloudWatch Log Group 및 `awslogs` 설정은 이번 작업에서 제외한다.

PostgreSQL 연결

```yaml
Host:
  /lookddak/dev/v2/postgresql/host

Port:
  /lookddak/dev/v2/postgresql/port

Database:
  /lookddak/dev/v2/postgresql/database
```

**EventBridge Scheduler**

```yaml
Group:
  lookddak-dev-v2

Schedule:
  lookddak-dev-v2-crawler

State:
  DISABLED

Flexible time window:
  OFF

Target:
  ECS Cluster: lookddak-dev-v2
  Task Definition: lookddak-dev-v2-crawler
  Launch type: FARGATE
  Task count: 1
  Platform version: LATEST

Network:
  Private App 2a/2c
  lookddak-dev-v2-crawler-sg
  Assign public IP: false
```

- Schedule 이름은 기존 Scheduler Role의 IAM 조건과 일치하도록 `lookddak-dev-v2-crawler` 접두사를 사용한다.
- Scheduler는 ECS Task 실행 요청 성공 여부만 확인하며, Crawler 프로세스의 최종 성공·실패까지 감시하지 않는다.
- Task 종료 상태 모니터링은 이후 PLG 또는 ECS Task State Change 연동 단계에서 구성한다.
- Crawler가 기존 `lookddak_app` 계정을 재사용

최종

```yaml
crawler:
  execution_model:
    type: ECS Standalone Task
    launch_type: FARGATE
    service: false
    behavior: 스케줄 시각에 실행하고 작업 완료 후 종료

  ecr:
    name: lookddak-dev-crawler
    image_tag_mutability: IMMUTABLE
    image_scanning: true
    encryption: AES256

    lifecycle:
      untagged_images:
        expire_after_days: 1
      tagged_images:
        keep_latest: 10

    deployment:
      push_tag: "<git-sha>"
      task_definition_image: "686496667254.dkr.ecr.ap-northeast-2.amazonaws.com/lookddak-dev-crawler@sha256:<digest>"
      base_template_image: "686496667254.dkr.ecr.ap-northeast-2.amazonaws.com/lookddak-dev-crawler@sha256:REPLACED_BY_CI"

  task_definition:
    management: JSON 기본 템플릿
    family: lookddak-dev-v2-crawler

    runtime:
      launch_type: FARGATE
      network_mode: awsvpc
      operating_system: LINUX
      cpu_architecture: X86_64

    resources:
      cpu: 1024
      memory: 2048
      ephemeral_storage: 20GiB

    iam:
      execution_role: lookddak-dev-v2-task-execution
      task_role: lookddak-dev-v2-crawler-task

    container:
      name: crawler
      essential: true
      privileged: false
      readonly_root_filesystem: false

      command:
        configured: false
        behavior: Docker 이미지의 ENTRYPOINT/CMD 사용

      port_mapping:
        configured: false

      health_check:
        configured: false

      logging:
        configured: false
        cloudwatch_log_group: 제외

      environment:
        configured: false
        reason: Crawler 코드의 실제 환경변수 이름 확정 후 추가

      secrets:
        configured: false
        reason: Crawler 코드의 실제 환경변수 이름 확정 후 추가

  postgresql:
    account: lookddak_app
    permissions:
      - SELECT
      - INSERT
      - UPDATE

    parameter_store:
      host: /lookddak/dev/v2/postgresql/host
      port: /lookddak/dev/v2/postgresql/port
      database: /lookddak/dev/v2/postgresql/database
      username: /lookddak/dev/v2/postgresql/app/username
      password: /lookddak/dev/v2/postgresql/app/password

    connection_control:
      iam: false
      security_group: lookddak-dev-v2-postgresql-sg
      database_role: lookddak_app

  network:
    subnets:
      - Private App 2a
      - Private App 2c

    security_group: lookddak-dev-v2-crawler-sg
    assign_public_ip: false

    external_access:
      destination: 29CM
      port: 443
      path: NAT Gateway

    database_access:
      destination: PostgreSQL RDS
      port: 5432

    alb:
      connected: false

    target_group:
      connected: false

  scheduler:
    group: lookddak-dev-v2
    name: lookddak-dev-v2-crawler
    role: lookddak-dev-v2-crawler-scheduler

    schedule:
      expression: "cron(0 4 * * ? *)"
      timezone: Asia/Seoul
      description: 매일 오전 4시 실행
      flexible_time_window: OFF
      initial_state: DISABLED

    target:
      service: ECS
      api: RunTask
      cluster: lookddak-dev-v2
      task_definition_family: lookddak-dev-v2-crawler
      launch_type: FARGATE
      platform_version: LATEST
      task_count: 1

      network:
        subnets:
          - Private App 2a
          - Private App 2c
        security_group: lookddak-dev-v2-crawler-sg
        assign_public_ip: false

    retry:
      maximum_event_age_seconds: 3600
      maximum_retry_attempts: 2
      dead_letter_queue: 제외

    monitoring:
      task_exit_monitoring: 제외
      future_integration:
        - PLG
        - ECS Task State Change

  exclusions:
    - SQS
    - Queue 관련 IAM 권한
    - ECS Service
    - ALB 및 Target Group
    - Health Check
    - CloudWatch Log Group
    - awslogs 설정
    - Crawler GitHub Actions 권한
    - Task 종료 상태 모니터링

  deployment_flow:
    - Git SHA 태그로 Crawler 이미지 빌드
    - lookddak-dev-crawler ECR에 Push
    - Git SHA 태그의 Image Digest 조회
    - Task Definition JSON의 REPLACED_BY_CI 교체
    - 새 Task Definition Revision 등록
    - Scheduler 활성화 전 수동 RunTask 검증
    - 검증 완료 후 Schedule을 ENABLED로 변경
```

#### 7. **V2 애플리케이션 Task Definition(완료)**

확정 필요한 것들

- V2 이미지 태그: Git SHA
- 배포 시 실제 Image Digest 고정
- 각 서비스 필수 환경 변수
- 실제 Health Check URL
- Spring → FastAPI 주소
- Crawler 실행 Command
- Crawler CPU/Memory
- ARM64 이미지 지원 여부

Task Definition

```
lookddak-dev-v2-nextjs
lookddak-dev-v2-spring
lookddak-dev-v2-fastapi
```

| Task | CPU | Memory | Port | 실행 형태 |
| --- | --- | --- | --- | --- |
| Next.js | 0.5 vCPU | 1GiB | 3000 | ECS Service |
| Spring | 1 vCPU | 2GiB | 8080 | ECS Service |
| FastAPI | 1 vCPU | 2GiB | 8000 | ECS Service |
| Crawler | 측정 후 확정 | 측정 후 확정 | 없음 | Scheduler RunTask |
- Service Connect  사용
- Crawler는 일단 작업 범위에서 제외

공통 실행 설정

```yaml
Launch type: FARGATE
Network mode: awsvpc
Operating system: LINUX
Container count: Task당 1개
Essential container: true
Public IP: false

Execution Role:
  lookddak-dev-v2-task-execution
```

Task Role

```yaml
Next.js:
  lookddak-dev-v2-nextjs-task

Spring:
  lookddak-dev-v2-spring-task

FastAPI:
  lookddak-dev-v2-fastapi-task
```

ECR 저장소

```yaml
Next.js:
  lookddak-dev-nextjs

Spring:
  lookddak-dev-spring

FastAPI:
  lookddak-dev-fastapi
```

1. Git SHA 태그로 이미지 빌드
2. Dev ECR에 push
3. ECR에서 해당 태그의 Image Digest 조회
4. Task Definition에는 Digest가 포함된 URI 등록

`latest`와 Git SHA 태그만으로 실행하지 않고 Digest까지 고정

**Port Mapping**

Service Connect 사용을 위해 Port Mapping에 이름을 지정

```yaml
Next.js:
  name: nextjs-http
  containerPort: 3000
  protocol: tcp
  appProtocol: http

Spring:
  name: spring-http
  containerPort: 8080
  protocol: tcp
  appProtocol: http

FastAPI:
  name: fastapi-http
  containerPort: 8000
  protocol: tcp
  appProtocol: http
```

Service Connect 기본이름

```yaml
Namespace:
  lookddak-dev-v2

Discovery name:
  Next.js: nextjs
  Spring: spring
  FastAPI: fastapi

Internal address:
  Spring → FastAPI: http://fastapi:8000
```

`SPRING_FASTAPI_URL`처럼 애플리케이션에 전달할 실제 환경 변수 이름은 Spring 코드가 확정된 뒤 추가

Service Connect Namespace와 실제 Service Connect 연결 설정은 Task Definition이 아니라 ECS Service 단계에서 생성한다. Task Definition에서는 이름이 지정된 Port Mapping만 준비

스토리지 및 기본 보안 설정

```yaml
Ephemeral storage:
  Fargate 기본값 20GiB

Privileged:
  false

Readonly root filesystem:
  애플리케이션 확인 전 false

Host port:
  Container port와 동일
```

Task Definition 관리 소유 형태

```yaml
Terraform:
  - ECS Cluster
  - IAM Role
  - Network
  - ECS Service
  - Service Connect
  - Auto Scaling

애플리케이션 GitHub Actions:
  - 이미지 빌드 및 ECR Push
  - Git SHA의 Image Digest 조회
  - 새 Task Definition Revision 등록
  - ECS Service에 새 Revision 배포
```

- `Task Definition 기본 JSON` 은 클라우드 인프라에 저장 — 코드 베이스에 저장

```yaml
현재:
  Task Definition 기본 JSON만 준비됨
  AWS 등록 안 됨
  GitHub Actions 연결 안 됨
  Terraform apply 대상 아님

향후 V2 CI/CD 작업:
  CLOUD 저장소 checkout 로직 추가
  JSON에 실제 Image Digest 반영
  Task Definition 등록
  ECS Service 배포
```

#### 8. ECS Service 생성(완료)

- ECS Service Terraform 모듈 및 설정 작성
- Service Connect Namespace 생성
- 서비스별 네트워크·Security Group·Target Group 연결 구조 작성
- Auto Scaling 설정 코드 작성
- `create_services = false`
- 실제 ECS Service, Task 및 Auto Scaling 리소스 생성 보류

ECS Service

```
Next.js:
  Name: lookddak-dev-v2-nextjs-service

Spring:
  Name: lookddak-dev-v2-spring-service

FastAPI:
  Name: lookddak-dev-v2-fastapi-service
```

작업 범위

```yaml
create_services: false

생성:
  - Service Connect Namespace
  - Next.js → Spring 통신용 Security Group 규칙

코드만 작성:
  - ECS Service
  - Target Group 연결
  - Service Connect 설정
  - Auto Scaling Target
  - Auto Scaling Policy

생성하지 않음:
  - ECS Service
  - Fargate Task
  - Auto Scaling 리소스
  - Service Connect Endpoint
```

`create_services = false`이므로 Terraform apply를 해도 애플리케이션 컨테이너는 실행되지 않는다.

공통 설정

```yaml
Cluster:
  lookddak-dev-v2

Launch type:
  FARGATE

Scheduling strategy:
  REPLICA

Platform version:
  LATEST

Network mode:
  awsvpc

Subnets:
  - Private App 2a
  - Private App 2c

Assign public IP:
  false

Desired count:
  Next.js: 1
  Spring: 1
  FastAPI: 1
```

sired Count는 향후 `create_services = true`로 전환할 때 사용한다. 현재는 ECS Service 자체가 생성되지 않으므로 Task도 실행되지 않는다.

서비스 네트워크 연결

```yaml
Next.js:
  Security Group:
    lookddak-dev-v2-nextjs-sg

  Target Group:
    lookddak-dev-v2-nextjs-tg

  Container:
    Name: nextjs
    Port: 3000

Spring:
  Security Group:
    lookddak-dev-v2-spring-sg

  Target Group:
    lookddak-dev-v2-spring-tg

  Container:
    Name: spring
    Port: 8080

FastAPI:
  Security Group:
    lookddak-dev-v2-fastapi-sg

  Target Group:
    연결하지 않음

  Container:
    Name: fastapi
    Port: 8000
```

- Next.js와 Spring만 기존 ALB Target Group에 연결한다.
- FastAPI는 외부에 노출하지 않고 Service Connect를 통한 내부 통신만 허용한다.
- ALB Listener Rule, URL 경로, DNS는 이번 작업에서 변경하지 않는다.
- Target Group 연결 코드는 작성하지만 `create_services = false` 상태에서는 실제 연결되지 않는다.

**Service Connect Namespace**

```yaml
Resource:
  AWS Cloud Map HTTP Namespace

Name:
  lookddak-dev-v2

Terraform:
  aws_service_discovery_http_namespace
```

- Namespace는 ECS Service와 별도로 미리 생성한다.
- 실제 Service Connect Endpoint는 ECS Service가 생성될 때 등록된다.
- Route 53 Private Hosted Zone은 생성하지 않는다.
- Service Connect 내부 주소는 사용자용 DNS와 별개다.

Service connect 통신 구조

```yaml
외부 사용자
  ├─ ALB → Next.js:3000
  └─ ALB → Spring:8080

Next.js SSR
  └─ Service Connect → spring:8080

Spring
  └─ Service Connect → fastapi:8000
```

```yaml
Next.js:
  Mode: Client only
  Namespace: lookddak-dev-v2
  Internal request:
    http://spring:8080

Spring:
  Mode: Client and server
  Namespace: lookddak-dev-v2

  Port name:
    spring-http

  Discovery name:
    spring

  Client alias:
    DNS: spring
    Port: 8080

  Internal request:
    http://fastapi:8000

FastAPI:
  Mode: Client and server
  Namespace: lookddak-dev-v2

  Port name:
    fastapi-http

  Discovery name:
    fastapi

  Client alias:
    DNS: fastapi
    Port: 8000
```

Next.js는 SSR 과정에서 Spring을 호출해야 하므로 Service Connect Client로 구성한다.

Spring은 Next.js의 요청을 받고 FastAPI를 호출하므로 Client이면서 Server로 구성한다.

FastAPI는 Spring의 요청을 받으므로 Server Endpoint를 제공한다. FastAPI가 다른 내부 서비스를 호출할 가능성을 고려해 동일한 Namespace에 참여시킨다.

Next.js를 호출하는 내부 서비스는 없으므로 `nextjs:3000` Service Connect Endpoint는 생성하지 않는다. Next.js의 외부 요청은 ALB를 통해서만 받는다.

**Service Connect용 Security Group 규칙**

```yaml
Next.js Security Group:
  Egress:
    TCP 8080 → Spring Security Group

Spring Security Group:
  Ingress:
    TCP 8080 ← Next.js Security Group
```

*최종 내부 통신

```yaml
Next.js:
  └─ TCP 8080 → Spring

Spring:
  └─ TCP 8000 → FastAPI

FastAPI:
  └─ TCP 5432 → PostgreSQL
```

**Auto Scaling**

Next.js:

```
Min: 1
Max: 5
Metric: ECSServiceAverageCPUUtilization
Target: 60%
Scale-out cooldown: 180초
Scale-in cooldown: 300초
```

Spring:

```
Min: 1
Max: 5
Metric: ECSServiceAverageCPUUtilization
Target: 60%
Scale-out cooldown: 120초
Scale-in cooldown: 300초
```

FastAPI:

```
Min: 1
Max: 5
Metrics:
  - ECSServiceAverageCPUUtilization: 70%
  - ECSServiceAverageMemoryUtilization: 70%
Scale-out cooldown: 300초
Scale-in cooldown: 300초
```

#### 9. CI/CD 설정

#### 10. SQS 구성

| 용도 | 권장 실제 큐 이름 | 설정 |
| --- | --- | --- |
| BE → AI 요청 | `lookddak-dev-v2-be-fitting-request` | Visibility 120초, 보관 4일 |
| 요청 DLQ | `lookddak-dev-v2-be-fitting-request-dlq` | 보관 14일 |
| AI 내부 후처리 | `lookddak-dev-v2-ai-fitting-response` | Visibility 300초, 보관 4일 |
| 후처리 DLQ | `lookddak-dev-v2-ai-fitting-response-dlq` | 보관 14일 |
| AI → BE 결과 | `lookddak-dev-v2-be-fitting-response` | Visibility 60초, 보관 4일 |
| 결과 DLQ | `lookddak-dev-v2-be-fitting-response-dlq` | 보관 14일 |
- Queue type: Standard
- `maxReceiveCount = 3`
- `receive_wait_time_seconds = 20`
    - Long Polling으로 빈 조회 요청과 비용을 줄임
- `delay_seconds = 0`
- 메시지 최대 크기: `256 KiB`
    - 실제 이미지나 Base64를 넣지 않고 ID, S3 Key, 상태 정보만 전달
- 암호화: `SSE-SQS`
    - `sqs_managed_sse_enabled = true`
    - 별도 KMS 키와 복호화 권한이 필요 없어 dev에 적합
- 각 DLQ의 Redrive Allow Policy는 대응하는 메인 큐 하나만 허용
- TLS가 아닌 요청을 거부하는 Queue Policy 적용
- 태그:
    - `Environment = dev`
    - `Version = v2`
    - `Component = sqs`
    - `Service = fitting`

**구현 방식**

```sql
infra/environments/dev/v2/sqs/
├── main.tf
├── alarms.tf
├── variables.tf
└── outputs.tf
```

- `main.tf`
    - 메인 큐 3개와 DLQ 3개 생성
    - 메인 큐와 DLQ 연결
    - Redrive Policy 및 Redrive Allow Policy 설정
    - 암호화 및 TLS Queue Policy 설정
- `alarms.tf`
    - 메인 큐 지연 알람 3개 생성
    - DLQ 메시지 발생 알람 3개 생성
- `outputs.tf`
    - 각 Queue URL과 ARN 출력
    - IAM과 ECS Task Definition에서 사용할 수 있도록 제공

루트 `dev-v2.tf`에서 SQS 모듈을 호출하고, 생성된 Queue ARN을 V2 IAM 모듈에 전달한다.

**메시지 처리 방식**

별도의 Worker ECS Service는 생성하지 않는다.

기존 Spring/FastAPI 애플리케이션이 실행될 때 코드에 구현된 SQS Consumer도 함께 실행되는 구조를 사용한다.

```
Spring ECS Service
├── 기존 HTTP API 처리
├── be-fitting-request 메시지 발행
└── be-fitting-response 메시지 수신 및 처리

FastAPI ECS Service
├── 기존 HTTP/Webhook API 처리
├── be-fitting-request 메시지 수신 및 처리
├── ai-fitting-response 메시지 발행 및 처리
└── be-fitting-response 메시지 발행
```

따라서 기존 Spring/FastAPI ECS Service와 Task Definition을 그대로 사용하며, 새로운 Worker용 ECS Service와 Task Definition은 생성하지 않는다

**IAM 권한 설계**

SQS 권한은 ECS Task Execution Role이 아니라 **각 애플리케이션 Task Role**에 부여한다. Execution Role은 ECS 에이전트가 이미지와 시크릿을 준비할 때 사용하고, 애플리케이션이 SQS API를 호출할 때는 Task Role을 사용한다.

- spring(lookddak-dev-v2-spring-task)
    
    
    | 큐 | 권한 |
    | --- | --- |
    | `be-fitting-request` | `sqs:SendMessage` |
    | `be-fitting-response` | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility` |
- fastapi(lookddak-dev-v2-fastapi-task)
    
    
    | 큐 | 권한 |
    | --- | --- |
    | `be-fitting-request` | `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility` |
    | `ai-fitting-response` | `sqs:SendMessage`, `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:ChangeMessageVisibility` |
    | `be-fitting-response` | `sqs:SendMessage` |

권한은 `Resource = "*"`로 열지 않고 각 큐의 ARN으로 제한한다.

Queue URL을 환경변수로 직접 전달하기 때문에 `sqs:GetQueueUrl`은 기본 권한에 포함하지 않는다. 사용 중인 라이브러리가 큐 속성 조회를 요구하는 경우에만 `sqs:GetQueueAttributes`를 추가한다.

애플리케이션 Task Role에는 DLQ 조회, 삭제 및 Redrive 권한을 부여하지 않는다.

ECS 환경 변수

Queue URL은 민감정보가 아니므로 Parameter Store가 아닌 ECS Task Definition의 일반 환경변수로 전달한다.
****

Spring

```sql
BE_FITTING_REQUEST_QUEUE_URL
BE_FITTING_RESPONSE_QUEUE_URL
AWS_REGION=ap-northeast-2
```

**FastAPI**

```sql
BE_FITTING_REQUEST_QUEUE_URL
AI_FITTING_RESPONSE_QUEUE_URL
BE_FITTING_RESPONSE_QUEUE_URL
AWS_REGION=ap-northeast-2
```

AWS Access Key와 Secret Key는 환경변수로 전달하지 않는다. Spring과 FastAPI는 ECS Task Role이 제공하는 임시 자격 증명을 사용한다.

Cloudwatch 모니터링

- 메인 queue 지연 알람
    
    
    | 큐 | 알람 조건 |
    | --- | --- |
    | `be-fitting-request` | 가장 오래된 메시지가 180초를 초과한 상태가 2회 연속 발생 |
    | `ai-fitting-response` | 가장 오래된 메시지가 600초를 초과한 상태가 2회 연속 발생 |
    | `be-fitting-response` | 가장 오래된 메시지가 120초를 초과한 상태가 2회 연속 발생 |

공통 설정:

- Metric: `ApproximateAgeOfOldestMessage`
- Period: 1분
- Statistic: `Maximum`
- Missing data: 정상으로 처리

- DLQ 알람
    
    각 DLQ에 메시지가 1개 이상 존재하면 알람을 발생시킨다.
    
    - Metric: `ApproximateNumberOfMessagesVisible`
    - Period: 1분
    - 평가 횟수: 1회
    - Missing data: 정상으로 처리

알람 이름은 `lookddak-` 접두사로 생성하여 기존 알림 파이프라인을 사용한다.

```sql
CloudWatch Alarm
→ 기존 EventBridge 규칙
→ lookddak-alert-queue
→ Discord 알림 Lambda
→ Discord
```

DLQ 운영 방식

메시지가 동일한 메인 큐에서 3회 처리되지 못하면 대응하는 DLQ로 이동한다.

```sql
처리 실패 3회
→ DLQ 이동
→ CloudWatch 알람
→ Discord 알림
→ 인프라 운영자가 원인 확인
```

DLQ 메시지는 자동으로 재처리하지 않는다.
원인을 수정하고 중복 처리 가능성을 확인한 후, 기존 AWS 운영 권한을 가진 인프라 담당자가 원래 메인 큐로 수동 Redrive한다.

### 작업 상황

| 영역 | 상태 | 설명 |
| --- | --- | --- |
| VPC·Subnet·NAT·보안 그룹 | 완료 | ECS가 실행될 네트워크 준비 완료 |
| ECS Cluster | 완료 | 빈 클러스터만 존재 |
| ECS Task Definition | 미완료 | JSON 초안만 있고 AWS에는 등록된 Task Definition이 없음 |
| ECS Service | 미완료 | Terraform 코드는 있지만 생성 옵션이 꺼져 있음 |
| 실행 중인 ECS Task | 없음 | Next.js·Spring·FastAPI 모두 0개 |
| ALB·HTTPS 인증서·Target Group | 기반 완료 | 연결할 ECS 컨테이너가 없어서 Target이 비어 있음 |
| Service Connect | 부분 완료 | Namespace만 있고 등록된 서비스는 없음 |
| PostgreSQL·MySQL | 인프라 완료 | DB는 실행 중이나 PostgreSQL 내부 설정은 별도 점검 필요 |
| S3·ECR | 부분 완료 | 앱 저장소에는 이미지가 있지만 Crawler 저장소는 비어 있음 |
| SQS·DLQ·알람·IAM | 완료 | 6개 큐와 6개 알람이 AWS에 실제 생성됨 |
| Crawler Scheduler | 부분 완료 | 스케줄은 있지만 비활성화 상태이며 실행할 Task Definition이 없음 |
| CloudWatch 앱 로그 | 완료 | V2 애플리케이션용 Log Group과 로그 설정이 없음 |
| V2 CI/CD | 미구축 | 앱 빌드부터 ECS 재배포까지 자동화가 없음 |
| Route 53 전환 | 미진행 | `dev.lookddak.com`은 아직 V1 EC2를 가리킴 |
| PLG 모니터링 | 미구축 | Prometheus·Loki·Grafana 미구축 |

#### 11. V2 dev ECS 런타임 설정 및 CloudWatch Logs 구성(완료)

1. **CloudWatch Log Group 생성**
    - V2 전용 로그 그룹을 생성
        
        ```sql
        /lookddak/dev/v2/nextjs
        /lookddak/dev/v2/spring
        /lookddak/dev/v2/fastapi
        /lookddak/dev/v2/crawler
        ```
        
        *보관 기간 14일
        

1. Task Execution Role에 로그 전송 권한 추가
    
    ```sql
    logs:CreateLogStream
    logs:PutLogEvents
    ```
    
    권한 대상은 전체 Log Group이 아니라 위 V2 Log Group ARN으로 제한
    

1. 기존 Task Definition JSON에 로그 설정 추가
    
    ```json
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/lookddak/dev/v2/spring",
        "awslogs-region": "ap-northeast-2",
        "awslogs-stream-prefix": "ecs"
      }
    }
    ```
    

1. Spring 런타임 설정 보완
    
    일반 환경변수:
    
    ```
    SPRING_PROFILES_ACTIVE
    AWS_REGION
    S3_BUCKET_NAME
    AI_SERVER_URL
    BE_FITTING_REQUEST_QUEUE_URL
    BE_FITTING_RESPONSE_QUEUE_URL
    TZ
    ```
    
    Parameter Store에서 주입할 값:
    
    ```
    DB_URL
    DB_USERNAME
    DB_PASSWORD
    JWT_SECRET
    AI_INTERNAL_API_KEY
    SENTRY_DSN
    ```
    
    Spring에서 FastAPI를 호출하는 주소는 외부 주소가 아니라 Service Connect 내부 주소를 사용
    
    ```
    http://fastapi:8000
    ```
    
2. FastAPI 런타임 설정 보완
    
    일반 환경변수:
    
    ```
    AWS_REGION
    S3_BUCKET_NAME
    BE_FITTING_REQUEST_QUEUE_URL
    AI_FITTING_RESPONSE_QUEUE_URL
    BE_FITTING_RESPONSE_QUEUE_URL
    TZ
    ```
    
    Parameter Store에서 주입할 값:
    
    ```
    DATABASE_URL 또는 PostgreSQL 개별 연결 정보
    CHECKPOINT_DSN
    INTERNAL_API_KEY
    OPENAI_API_KEY
    RUNWARE 관련 API KEY
    BODY_IMAGE_VALIDATION_URL
    BODY_IMAGE_VALIDATION_PROXY_KEY
    BODY_IMAGE_VALIDATION_PROXY_SECRET
    BODY_IMAGE_VALIDATION_API_KEY
    ```
    
    네 개의 BODY IMAGE 값은 앞서 구성한 공유 Parameter Store 경로를 그대로 사용 
    
    비밀번호와 API Key는 Task Definition의 일반 `environment`에 넣지 않고 반드시 `secrets`로 연결
    
3. Next.js 런타임 설정 보완
    - 서버 런타임 환경변수만 Task Definition에 추가
    - `NEXT_PUBLIC_*` 값은 향후 애플리케이션 CI/CD가 빌드 시 주입하도록 구분
    - `/v2` base path 사용 여부 확인
    - CloudWatch Logs 설정 추가

1. Crawler Task Definition 보완
    - CloudWatch Logs 설정
    - DB 연결 환경변수와 시크릿
    - AWS Region·S3 등 공통 설정
    - Task Role·Execution Role 연결

#### 12. **V2 ALB 배포 전제 정비(완료)**

- Spring Target Group 헬스 체크를 `/actuator/health`로 설정
- Next.js Target Group은 우선 `/`로 헬스 체크

- `v2-dev.lookddak.com`을 V2 ALB에 연결
- `/api/*`는 Spring, 나머지는 Next.js로 전달
- FastAPI는 외부 ALB에 연결하지 않고 Service Connect로만 접근

- `/v2` URL prefix는 사용하지 않음
- V2 검증 완료 전까지 `dev.lookddak.com`은 V1 유지

#### 13. **Task Definition 최초 등록(완료)**

- Next.js, Spring, FastAPI의 사용할 ECR 이미지 digest 확인
- 기존 JSON의 placeholder를 실제 digest로 치환
- `aws ecs register-task-definition`으로 최초 revision 등록
- Crawler는 제외

#### 14. **ECS Service 및 Task 활성화(완료)**

- 등록된 Task Definition ARN 입력
- `create_services = true`
- 로컬 `terraform plan`
- PR 병합 후 기존 Terraform GitHub Actions로 적용

ECS Service 모듈은 Task Definition 변경을 Terraform이 계속 덮어쓰지 않도록 `ignore_changes`가 설정되어 있어서, 이후 애플리케이션 CD가 새 revision으로 서비스를 업데이트해도 충돌하지 않는 구조입니다.

- Terraform에서 Spring Service의 ECS Exec 활성화
- Spring Task Role에 다음 `ssmmessages` 권한 추가
    - `CreateControlChannel`
    - `CreateDataChannel`
    - `OpenControlChannel`
    - `OpenDataChannel`
- 적용 후 Spring Task 새로 배포

#### 15. **런타임 검증(완료)**

- ECS Task가 재시작 없이 유지되는지
- ALB Target이 Healthy인지
- CloudWatch에 로그 스트림이 생성되는지
- Spring/FastAPI DB 연결 여부
- Service Connect 내부 통신
- S3 및 SQS IAM 권한

애플리케이션에 SQS producer/consumer 코드가 아직 반영되지 않았다면 큐 자체와 IAM까지만 검증 가능하고, 전체 메시지 흐름 검증은 관련 이미지가 나온 뒤 해야 합니다.

#### 16. **테스트 도메인 연결 및 E2E 확인**

- `v2-dev.lookddak.com`으로 V2 테스트
- 프론트 → Spring → FastAPI → DB 흐름 확인

V2 dev 인프라 구성 완료했습니다. MQ 제외하고 다 검증 완료했습니다.

테스트 도메인 https://v2-dev.lookddak.com 에서 프론트 로그인 화면이 표시되는 것을 확인했습니다.

현재 확인된 항목

- Next.js, Spring, FastAPI ECS Service 실행
- Next.js와 Spring ALB Target Healthy
- CloudWatch Logs 스트림 생성 및 애플리케이션 로그 확인
- Spring의 V2 MySQL 연결 확인
- FastAPI의 PostgreSQL 연결 확인
- Spring 컨테이너에서 `http://fastapi:8000` 호출 성공
    - FastAPI가 HTTP 404 응답을 반환해 Service Connect를 통한 실제 통신을 확인 완료
    - `/` 경로가 FastAPI의 유효 API가 아니라서 404가 나온 것이며, 통신 오류는 아님
- Spring/FastAPI Task Role의 S3·SQS 권한을 정책 및 IAM 시뮬레이션으로 확인

따라서 인프라와 서비스 간 기본 연결은 확인됐고, 실제 기능 E2E 및 SQS 메시지 흐름 검증은 관련 애플리케이션 코드가 준비된 뒤 진행하면 됩니다. CI/CD 구성은 별도 담당 범위로 제외했습니다.


## 2. V2 Prod 서버 구축

### 재사용 범위

| 구분 | 실제 재사용 | 새로 생성 |
| --- | --- | --- |
| 네트워크 | Prod VPC, IGW, 기존 Public 2a, Private DB 2a/2c | Public 2c, Private App 2a/2c, Route Table, NAT |
| 이미지 | Next.js·Spring·FastAPI ECR 저장소 | Crawler ECR이 없다면 신규 |
| DNS | `lookddak.com` Hosted Zone | V2 검증용 레코드, 최종 Alias 레코드 |
| 파일 | `lookddak-prod-images` S3 | 필요 시 V2 전용 prefix와 IAM 정책 |
| 알림 | 기존 CloudWatch Alarm → EventBridge → Discord 파이프라인 | V2용 Alarm |
| Secret | 공용 API Key는 기존 경로를 계속 사용할 수 있음 | PostgreSQL 계정과 V2 전용 설정 |
| 애플리케이션 인프라 | Terraform 모듈 코드만 재사용 | ALB, CloudFront, ECS, IAM, SG, SQS, Log Group 등 |

### 숙지사항

- 각 번호를 가능하면 Issue와 PR 단위로 나눈다.
- 모든 Terraform PR에서 V1 리소스의 삭제·교체가 없는지 확인한다.
- V2 Prod 코드는 `infra/environments/prod/v2/`에 분리한다.

- PostgreSQL 논리 복제 중에는 V2 PostgreSQL에 임의로 쓰지 않는다.
- MySQL과 PostgreSQL 전환은 같은 시간에 진행하지 않는다.

- Crawler와 SQS Consumer는 최종 전환 전까지 비활성화한다.
- DB 스키마 변경은 복제 시작부터 롤백 기간 종료까지 중단한다.
- `latest` 태그 대신 검증한 이미지 Digest를 사용합니다.

### 작업계획표

| 순서 | 작업 | 핵심 내용 |
| --- | --- | --- |
| 1 | 운영 리소스 확인 | VPC·Subnet·ECR·S3·Route53·Parameter Store 현황 및 Terraform 변경 범위 확인 |
| 2 | V2 네트워크 구축 | Public 2c·Private App 2a/2c·NAT Gateway·Route Table 구성 |
| 3 | V2 보안그룹 구축 | ALB·Next.js·Spring·FastAPI·Crawler·PostgreSQL SG 구성 |
| 4 | PostgreSQL RDS 구축 | Multi-AZ·pgvector·백업·암호화·삭제 방지·논리 복제 설정 |
| 5 | V1 Prod EC2 마이그레이션 설정 | PostgreSQL 백업·논리 복제·복제 계정·사설 포트·PgBouncer·전환 스크립트 설정 |
| 6 | PostgreSQL 논리 복제 구성 | 스키마·권한·시퀀스 준비, EC2→RDS 정방향 복제 및 RDS→EC2 롤백 복제 준비 |
| 7 | V2 실행 환경 구축 | ECS·IAM·Parameter Store·SQS·CloudWatch Logs·Service Connect·Crawler 구성 |
| 8 | V2 배포 환경 구축 | ALB·CloudFront·ACM·Task Definition·ECS Service·Auto Scaling·CI/CD 구성 |
| 9 | 사전 검증 및 DB 전환 | 임시 도메인 E2E 검증 후 PgBouncer PAUSE·복제 동기화·RDS 전환·롤백 상태 유지 |
| 10 | V2 최종 컷오버 | DB 안정화 후 `lookddak.com`을 CloudFront로 전환하고 모니터링·Crawler 활성화·V1 롤백 대기 |

### 1. 운영 리소스 확인(완료)

| 리소스 | 결과 |
| --- | --- |
| Route53 Hosted Zone | 재사용 가능 |
| 운영 이미지 S3 | 재사용 가능 |
| PostgreSQL 백업 S3 | 재사용 가능 |
| Next.js ECR | 재사용 가능 |
| Spring ECR | 재사용 가능 |
| FastAPI ECR | 재사용 가능 |
| Crawler ECR | 운영용 없음·신규 필요 |
| 알림 SQS·EventBridge·Lambda | 재사용 가능 |
| 운영 CloudWatch Log Group | 기존 V1용 존재 |
| 운영 ECS Cluster | 없음 |
| 운영 ALB | 없음 |
| CloudFront | 없음 |
| Prod용 ACM 인증서 | 없음 |

### 2. V2 네트워크 구축(완료)

#### 작업범위

기존 Prod VPC를 재사용하고, V2 ALB와 ECS Fargate가 사용할 Subnet과 NAT Gateway를 구성한다.

- ALB: Public Subnet 2a/2c
- ECS Task: Private App Subnet 2a/2c
- ECS 외부 통신: NAT Gateway 1개
- RDS: 기존 Private DB Subnet 2a/2c 재사용

#### 기존 리소스 재사용

| 리소스 | 값 |
| --- | --- |
| Prod VPC | `vpc-00846a80381ac4f45` |
| VPC CIDR | `10.20.0.0/16` |
| Internet Gateway | `igw-0ffce181f07088953` |
| Public 2a | `10.20.1.0/24` |
| Private DB 2a | `10.20.11.0/24` |
| Private DB 2c | `10.20.12.0/24` |

#### 신규 리소스

| 리소스 | CIDR·구성 | 용도 |
| --- | --- | --- |
| Public 2c | `10.20.2.0/24` | ALB와 NAT Gateway |
| Private App 2a | `10.20.21.0/24` | ECS Fargate |
| Private App 2c | `10.20.22.0/24` | ECS Fargate |
| NAT EIP | 1개 | NAT Gateway 고정 공인 IP |
| NAT Gateway | Public 2c 배치 | ECS 외부 통신 |
| Public 2c Route Table | `0.0.0.0/0 → IGW` | Public 인터넷 연결 |
| Private App Route Table | `0.0.0.0/0 → NAT` | ECS 아웃바운드 통신 |
| Route Association | 3개 | 신규 Subnet과 Route Table 연결 |

```json
Prod VPC 10.20.0.0/16
│
├─ Public 2a 10.20.1.0/24
│  └─ 기존 V1 EC2
│
├─ Public 2c 10.20.2.0/24
│  └─ NAT Gateway
│
├─ Private App 2a 10.20.21.0/24
│  └─ 0.0.0.0/0 → NAT Gateway
│
├─ Private App 2c 10.20.22.0/24
│  └─ 0.0.0.0/0 → NAT Gateway
│
├─ Private DB 2a 10.20.11.0/24
└─ Private DB 2c 10.20.12.0/24
```

### 3. V2 보안그룹 구축(완료)

| 구분 | 허용할 통신 |
| --- | --- |
| ALB SG | 인터넷 → ALB `80/443`, ALB → Next.js `3000`, Spring `8080` |
| Next.js SG | ALB → Next.js `3000`, Next.js → Spring `8080` |
| Spring SG | ALB·Next.js → Spring `8080`, Spring → FastAPI `8000` |
| FastAPI SG | Spring → FastAPI `8000`, FastAPI → PostgreSQL `5432` |
| Crawler SG | Crawler → PostgreSQL `5432` |
| PostgreSQL SG | FastAPI·Crawler → PostgreSQL `5432`, V1 Prod EC2와 마이그레이션 통신 `5432` |

추가로 Next.js, Spring, FastAPI, Crawler에는 AWS API·외부 API 호출을 위한 HTTPS `443` 아웃바운드를 허용합니다.

#### PG Migration 통신

운영 PostgreSQL 무중단 마이그레이션을 위해 기존 V1 Prod EC2 보안그룹과 신규 PostgreSQL 보안그룹 사이에 양방향 연결 규칙을 준비한다.

- V2 PostgreSQL → V1 Prod EC2 `5432`
    - RDS가 EC2 PostgreSQL에 연결해 논리 복제를 받는 경로
- V1 Prod EC2 → V2 PostgreSQL `5432`
    - 점검, 전환 및 롤백 복제를 위한 경로

보안그룹 전체를 공유하거나 CIDR로 넓게 열지 않고 서로의 보안그룹 ID를 참조한다.

### 4. PostgreSQL RDS 구축(완료)

#### 4-1. 구축 범위

| 구분 | 구성 |
| --- | --- |
| RDS | PostgreSQL 16, `lookddak-prod-v2-postgresql` |
| 가용성 | Multi-AZ 활성화, 2a Primary + 2c Standby |
| 네트워크 | 기존 Prod Private DB 2a/2c Subnet 재사용 |
| 보안그룹 | 이번에 만든 `lookddak-prod-v2-postgresql-sg` 연결 |
| 스토리지 | gp3, 암호화, 자동 확장 |
| 백업 | 자동 백업, 삭제 방지, 삭제 시 최종 Snapshot |
| 로그 | PostgreSQL·Upgrade 로그를 CloudWatch로 전송 |
| 확장 | RDS 생성 후 `pgvector` 활성화 |
| 복제 | 논리 복제용 Parameter Group 구성 |
| 접속 정보 | `/lookddak/prod/v2/postgresql/...` Parameter Store 구성 |

#### 4-2. Dev와 운영의 차이

| 항목 | V2 Dev | V2 Prod |
| --- | --- | --- |
| RDS 식별자 | `lookddak-dev-postgresql` | `lookddak-prod-v2-postgresql` |
| 인스턴스 | `db.t4g.small` | `db.t4g.small` |
| 엔진 | PostgreSQL 16.15 | PostgreSQL 16.15 |
| Multi-AZ | 활성화 | 활성화 |
| 스토리지 | gp3 20GiB | gp3 20GiB |
| 최대 스토리지 | 100GiB | 100GiB |
| 암호화 | 활성화 | 활성화 |
| 자동 백업 보관 | 7일 | **14일** |
| 삭제 방지 | 활성화 | 활성화 |
| 삭제 시 Snapshot | 생성 | 생성 |
| CloudWatch 로그 | PostgreSQL, Upgrade | PostgreSQL, Upgrade |
| 논리 복제 설정 | 활성화 | 동일하게 활성화 |
| Parameter 경로 | `/lookddak/dev/v2/postgresql/...` | `/lookddak/prod/v2/postgresql/...` |
| 보안그룹 | Dev V2 PostgreSQL SG | Prod V2 PostgreSQL SG |
| DB Subnet | Dev Private DB 2a/2c | Prod Private DB 2a/2c |

#### 4-3. **논리 복제 설정**

```json
rds.logical_replication             = 1
max_replication_slots               = 10
max_wal_senders                     = 10
max_logical_replication_workers     = 4
max_worker_processes                = 8
max_slot_wal_keep_size              = 2048
```

#### 4-4. pgvector 설정

RDS가 만들어진 다음 `lookddak` 데이터베이스에 관리자 계정으로 접속해 다음 SQL을 별도로 실행해야 한다.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

SELECT extname, extversion
FROM pg_extension
WHERE extname = 'vector';
```

논리 복제는 테이블 데이터는 복제하지만 Extension, 테이블 구조, 인덱스 같은 DDL은 자동으로 옮기지 않습니다. 따라서 실제 복제를 시작하기 전에 다음 순서가 필요하다.

1. `pgvector` 활성화
2. V2 스키마 생성
3. 테이블·Sequence·인덱스 생성
4. V1과 V2 스키마 비교

#### 4-5. Parameter store

```
/lookddak/prod/v2/postgresql/admin/username
/lookddak/prod/v2/postgresql/host
/lookddak/prod/v2/postgresql/port
/lookddak/prod/v2/postgresql/database
/lookddak/prod/v2/postgresql/app/username
/lookddak/prod/v2/postgresql/migration/username
```

직접 생성 SecureString:

```
/lookddak/prod/v2/postgresql/admin/password
/lookddak/prod/v2/postgresql/app/password
/lookddak/prod/v2/postgresql/app/database-url
/lookddak/prod/v2/postgresql/app/checkpoint-dsn
/lookddak/prod/v2/postgresql/migration/password
```

#### 4-6. DB 계정 구성

RDS 생성 후 PostgreSQL 내부에는 역할을 분리한다.

- `lookddak_admin`
    - RDS 관리·스키마 초기화·Extension 설치
- `lookddak_app`
    - FastAPI와 Crawler가 사용하는 애플리케이션 계정
    - 필요한 테이블·Sequence에만 권한 부여
- `lookddak_migration`
    - 논리 복제와 마이그레이션 작업 전용
    - 일반 애플리케이션에서는 사용하지 않음

비밀번호는 모두 Parameter Store SecureString으로 관리

### 5. V1 Prod EC2 마이그레이션 설정(완료)

#### 5-1. 작업 범위

| 순서 | 작업 | 핵심 내용 |
| --- | --- | --- |
| 1 | PostgreSQL 백업 | V1 Prod PostgreSQL을 백업하고 복구 가능한지 확인 |
| 2 | PgBouncer 설정 | V1 FastAPI가 PostgreSQL에 직접 연결하지 않고 PgBouncer를 거치도록 변경 |
| 3 | 논리 복제 설정 | V1 PostgreSQL에 `wal_level=logical` 등 복제 설정 적용 |
| 4 | 사설 포트 설정 | PostgreSQL `5432` 포트를 EC2 사설 IP에만 열고 V2 RDS에서만 접근 허용 |
| 5 | DB 계정 설정 | EC2와 RDS에 동일한 `lookddak_app`, `lookddak_migration` 계정과 권한 구성 |
| 6 | 양방향 복제 준비 | EC2→RDS 복제를 시작하고, RDS→EC2 롤백 복제는 비활성 상태로 준비 |
| 7 | 전환 스크립트 설정 | PgBouncer 정지·전환·재개·롤백·상태 확인 스크립트 준비 |
| 8 | 사전 검증 | 복제 지연, 데이터 건수, PgBouncer 연결, 스크립트 안전장치 확인 |

#### 5-2. V1 Prod EC2 설정

```
wal_level = logical
max_replication_slots = 10
max_wal_senders = 10
max_slot_wal_keep_size = 2GB
```

설정 적용 과정에서 PostgreSQL 재시작이 필요한 경우에는 PgBouncer의 `PAUSE`와 `RESUME`을 사용해 애플리케이션 요청을 잠시 대기시킨다.

PostgreSQL 포트는 외부 전체에 공개하지 않고 다음과 같이 구성한다.

- EC2의 사설 IP에만 `5432` 포트 연결
- V2 PostgreSQL RDS 보안그룹에서 들어오는 연결만 허용
- Public IP 또는 `0.0.0.0/0`에는 개방하지 않음

#### 5-3. PgBouncer 설정

V1 Prod FastAPI의 DB 연결을 다음 구조로 변경한다.

```
V1 FastAPI → PgBouncer → V1 EC2 PostgreSQL
```

기본 설정은 Dev 리허설에서 검증한 값을 사용한다.

```
pool_mode = transaction
default_pool_size = 10
reserve_pool_size = 5
max_db_connections = 20
max_client_conn = 100
max_prepared_statements = 200
track_extra_parameters = search_path
```

PgBouncer의 연결 대상 설정은 다음과 같이 분리한다.

- 현재 V1 EC2 PostgreSQL 설정
- 전환할 V2 PostgreSQL RDS 설정
- 장애 발생 시 복구할 V1 EC2 PostgreSQL 설정

#### 5-4. 논리 복제 구성

정상 전환용 복제는 다음 방향으로 구성한다.

```
V1 Prod EC2 PostgreSQL
    → V2 Prod PostgreSQL RDS
```

- EC2에 Forward Publication 생성
- RDS에 Forward Subscription 생성
- 초기 데이터 복사 완료 확인
- 이후 변경 데이터가 계속 RDS로 복제되는지 확인

롤백용 복제는 반대 방향으로 미리 준비한다.

```
V2 Prod PostgreSQL RDS
    → V1 Prod EC2 PostgreSQL
```

롤백 복제는 이 단계에서 실행하지 않고 **비활성 상태로 생성**한다. 실제 컷오버 직전에 활성화한다.

#### 5-5. 전환 스크립트

Dev 리허설에서 마지막으로 검증한 스크립트를 운영용으로 수정한다.

- 마이그레이션 상태 확인
- PgBouncer `PAUSE`
- 남은 요청 처리 대기
- 복제 지연 `0` 확인
- PgBouncer 연결 대상을 RDS로 변경
- PgBouncer `RESUME`
- 롤백 복제 활성화
- 장애 발생 시 안전한 복구

운영 스크립트에는 다음 안전장치를 포함한다.

- 동시 실행 방지
- 단계별 제한 시간 설정
- 전체 `PAUSE` 시간 최대 30초 제한
- 비밀번호를 로그나 스크립트에 직접 기록하지 않음
- Parameter Store에서 인증정보 조회
- 실행 결과를 고유한 작업 ID로 보관

#### 5-6. 이 단계의 완료 상태

5단계가 끝나면 다음 상태가 되어야 한다.

- V1 FastAPI는 PgBouncer를 통해 기존 EC2 PostgreSQL을 사용
- EC2→RDS 논리 복제가 정상 실행
- RDS 데이터가 V1과 계속 동기화
- RDS→EC2 롤백 복제는 비활성 상태로 준비
- 전환·복구 스크립트의 사전 점검 완료
- 아직 PgBouncer 연결 대상과 `lookddak.com`은 전환하지 않음

### 6. PostgreSQL 논리 복제 구성(완료)

### 7. V2 실행 환경 구축(완료) *MySQL 시크릿 값 paramter store 세팅 제외 완료

#### 7-1. 구축 범위

| 구분 | 구성 |
| --- | --- |
| ECS Cluster | `lookddak-prod-v2`, Container Insights 활성화 |
| IAM | Task Execution Role, 서비스별 Task Role, Crawler Scheduler Role |
| Parameter Store | 운영 공용 시크릿 재사용, PostgreSQL·MySQL V2 접속값 추가 |
| SQS | 피팅 처리용 Main Queue 3개와 DLQ 3개 |
| CloudWatch Logs | Next.js·Spring·FastAPI·Crawler 로그 그룹 |
| Service Connect | `lookddak-prod-v2` Namespace와 내부 서비스 이름 설정 |
| ECS Service | Next.js·Spring·FastAPI 서비스 설정 코드 작성, 최초에는 비활성화 |
| Crawler | Task 실행 환경과 매일 04시 스케줄 생성, 스케줄은 비활성화 |
| ECR | 기존 운영 저장소 재사용, Crawler 저장소만 신규 생성 |
| Task Definition | 운영용 4개 JSON 템플릿 작성, 실제 등록은 이미지 준비 후 진행 |

#### 7-2. ECS 구성

설계문서에 있는 운영 수치를 사용한다.

| 서비스 | CPU·메모리 | 평상시 Task | 최대 Task | 스케일링 |
| --- | --- | --- | --- | --- |
| Next.js | 0.5 vCPU / 1GB | 2 | 5 | CPU 60% |
| Spring | 1 vCPU / 2GB | 2 | 5 | CPU 60% |
| FastAPI | 1 vCPU / 2GB | 2 | 5 | CPU 70%, Memory 70% |
| Crawler | 1 vCPU / 2GB | 상시 실행 없음 | RunTask 1개 | 매일 04시 실행 |

Dev는 서비스별 1개였지만 Prod는 설계문서대로 2개로 구성한다. CPU·메모리와 Cooldown은 Dev와 동일하게 유지한다.

Task는 모두 다음과 같이 배치한다.

- Prod Private App 2a/2c Subnet
- 공인 IP 없음
- 서비스별 Prod V2 보안그룹 사용
- ARM64: Next.js, Spring, FastAPI
- X86_64: Crawler

#### 7-3. Service Connect

```
Next.js → http://spring:8080
Spring  → http://fastapi:8000
```

- Namespace: `lookddak-prod-v2`
- Next.js: Client
- Spring: Client/Server, `spring:8080`
- FastAPI: Client/Server, `fastapi:8000`
- Crawler: Service Connect 불필요

FastAPI는 외부 ALB에 직접 연결하지 않고 Spring을 통해서만 호출한다.

#### 7-4. IAM

다음 Role을 신규 생성한다.

```
lookddak-prod-v2-task-execution
lookddak-prod-v2-nextjs-task
lookddak-prod-v2-spring-task
lookddak-prod-v2-fastapi-task
lookddak-prod-v2-crawler-task
lookddak-prod-v2-crawler-scheduler
```

주요 권한은 다음과 같다.

- Execution Role
    - ECR 이미지 Pull
    - Parameter Store 조회
    - SecureString KMS 복호화
    - CloudWatch Logs 기록
- Spring Task Role
    - Prod 이미지 S3 읽기·쓰기
    - 피팅 요청 SQS 전송
    - 피팅 결과 SQS 수신
    - ECS Exec
- FastAPI Task Role
    - Prod 이미지 S3 읽기·쓰기
    - 피팅 요청 SQS 수신
    - AI 처리 Queue 송수신
    - 피팅 결과 SQS 전송
- Next.js·Crawler Task Role
    - 별도 AWS 권한 없음
- Crawler Scheduler Role
    - 지정된 Cluster에서 Crawler Task만 실행
    - Crawler Task Role과 Execution Role만 PassRole

기존 운영 이미지 버킷인 `lookddak-prod-images-686496667254-ap-northeast-2`는 그대로 사용한다.

#### 7-5. Parameter Store

현재 존재하는 운영 공용 시크릿은 재사용한다.

```
/lookddak/prod/spring/jwt-secret
/lookddak/prod/spring/sentry_dsn
/lookddak/prod/internal/ai-api-key
/lookddak/prod/fastapi/openAI-api-key
/lookddak/prod/fastapi/runware-llm-api-key
/lookddak/prod/fastapi/runware-vton-api-key
```

다음 V2 전용 값은 추가로 필요하다.

```
/lookddak/prod/v2/postgresql/app/database-url
/lookddak/prod/v2/postgresql/app/checkpoint-dsn

/lookddak/prod/v2/mysql/jdbc-url
/lookddak/prod/v2/mysql/app/username
/lookddak/prod/v2/mysql/app/password
```

전신 이미지 검증용 운영 파라미터도 현재 없으므로 추가한다.

```
/lookddak/prod/fastapi/body-image-validation/url
/lookddak/prod/fastapi/body-image-validation/proxy-key
/lookddak/prod/fastapi/body-image-validation/proxy-secret
/lookddak/prod/fastapi/body-image-validation/api-key
```

PostgreSQL URL은 지금 만들 수 있지만, MySQL 경로는 팀원의 신규 MySQL 구축·마이그레이션이 끝난 뒤 값을 등록한다. 빈 값을 Terraform에 넣지는 않는다.

#### 7-6. SQS

Dev와 동일한 구조로 운영 Queue 6개를 만든다.

```
lookddak-prod-v2-be-fitting-request
lookddak-prod-v2-ai-fitting-response
lookddak-prod-v2-be-fitting-response

lookddak-prod-v2-be-fitting-request-dlq
lookddak-prod-v2-ai-fitting-response-dlq
lookddak-prod-v2-be-fitting-response-dlq
```

설정도 Dev에서 검증한 값을 유지한다.

- Long Polling 20초
- 처리 실패 3회 후 DLQ 이동
- Main Queue 보관 4일
- DLQ 보관 14일
- SQS 관리형 암호화
- HTTPS가 아닌 요청 거부
- Queue 지연·DLQ 적재 CloudWatch Alarm 생성

Alarm 이름을 `lookddak-`으로 시작하게 하면 기존 EventBridge → Discord 알림 파이프라인을 그대로 사용할 수 있다.

#### 7-7. CloudWatch Logs

```
/lookddak/prod/v2/nextjs
/lookddak/prod/v2/spring
/lookddak/prod/v2/fastapi
/lookddak/prod/v2/crawler
```

Dev는 14일이지만 Prod는 기존 운영 로그 정책과 맞춰 **30일 보관**으로 설정한다.

#### 7-8. Crawler

- 신규 ECR: `lookddak-crawler`
- 기존 ECR과 동일하게 Immutable Tag·Scan on Push·최근 35개 보관
- EventBridge Scheduler: 매일 `04:00 Asia/Seoul`
- Private App Subnet과 Crawler SG 사용
- Task 1개 실행
- 최대 2회 재시도
- 실패한 이벤트 유효시간 1시간
- 최초 상태는 `DISABLED`

Crawler는 PostgreSQL 데이터를 변경하므로 논리 복제와 데이터 검증이 끝난 후 수동 RunTask로 먼저 확인하고, 마지막에 스케줄을 활성화한다.

#### 7-9. 이번 단계에서 실제로 활성화하지 않는 것

아직 다음 조건이 충족되지 않았기 때문에 서비스는 띄우지 않는다.

- PostgreSQL 테이블·인덱스·Sequence 미생성
- 논리 복제 미구성
- 신규 MySQL 접속정보 미확정
- Prod ALB Target Group 미구성
- Prod 이미지와 Task Definition 리비전 미등록

Terraform에는 Dev와 동일하게 `prod_v2_create_services` 플래그를 두고 기본값을 `false`로 설정한다.

이번 단계의 결과는 다음 상태가 된다.

```
ECS Cluster·IAM·SQS·로그·Service Connect 준비 완료
Task Definition 템플릿 준비 완료
Crawler Schedule 생성 완료(DISABLED)
ECS Service 미생성
실제 Task 실행 없음
운영 DB 데이터 변경 없음
```

### 8. 배포 환경 구축

#### **8-1. ALB/ACM 구성**

- V2 Prod ALB 생성
- Public 2a/2c에 배치
- Next.js Target Group 생성
    - 포트 `3000`
    - 헬스 체크 `/onboarding`
- Spring Target Group 생성
    - 포트 `8080`
    - 헬스 체크 `/actuator/health`
- ALB 라우팅
    - `/api`, `/api/*` → Spring
    - 나머지 → Next.js
- FastAPI는 ALB에 연결하지 않음
- HTTP `80` → HTTPS `443` 리다이렉트
- 서울 리전 ACM 인증서
    - `origin-v2-prod.lookddak.com`
- Route53 origin 레코드
    - `origin-v2-prod.lookddak.com` → ALB

ALB는 CloudFront Origin Facing Prefix List에서 들어오는 `443`만 허용해 직접 우회 접근을 막는다.

#### 8-2. CloudFront·글로벌 ACM 구성

CloudFront 인증서는 반드시 `us-east-1`에 만들어야 한다.

- 인증서 대상:
    - `v2-prod.lookddak.com`
    - `lookddak.com`
- CloudFront Origin:
    - `origin-v2-prod.lookddak.com`
- Viewer HTTP → HTTPS 리다이렉트
- HTTP/2·HTTP/3 활성화
- 압축 활성화
- Route53
    - `v2-prod.lookddak.com` A/AAAA Alias → CloudFront
    - `lookddak.com`은 변경하지 않음

초기 캐시 정책은 안전하게 구성합니다.

| 경로 | 캐시 |
| --- | --- |
| `/api/*` | 비활성화 |
| Next.js SSR·일반 페이지 | 우선 비활성화 |
| `/_next/static/*` | 장기 캐시 |
| 쿠키·쿼리 파라미터 | 필요한 요청은 Origin으로 전달 |

처음부터 공격적으로 캐시하면 로그인·개인화·SSR 응답이 잘못 공유될 수 있으므로 정적 파일만 캐시하도록 구성한다.

#### 8-3. Task Definition 최초 등록

CI/CD가 없으므로 Dev 구축 때처럼 ECR 이미지 digest를 직접 선택해 최초 revision을 등록한다.

- Next.js
- Spring
- FastAPI
- Crawler

진행 방식

1. ECR에 존재하는 이미지와 digest 확인
2. 사용할 배포 버전 확정
3. JSON의 `REPLACED_BY_CI`를 실제 digest로 치환
4. `aws ecs register-task-definition` 실행
5. 반환된 Task Definition ARN을 Terraform에 연결

주의할 점

- Spring Task Definition은 등록할 수 있습니다.
- 다만 MySQL Parameter 3개가 없기 때문에 Spring Task를 실행하면 실패
- Crawler도 Task Definition까지만 준비하고 Scheduler는 계속 비활성 상태로 둔다.

#### 8-4.ECS Service·Auto Scaling 골격 구성

지금 바로 Task를 2개씩 실행하지 않는다.

- Spring은 MySQL이 없어 기동 불가
- V2 RDS는 현재 V1에서 논리 복제를 받는 중
- FastAPI가 기동하면서 예기치 않은 DB 쓰기나 초기화 작업을 수행할 가능성
- 전체 E2E 검증이 아직 불가능

따라서 먼저 ECS Service를 다음 상태로 생성한다.

```
Service 생성: O
Target Group 연결: O
Service Connect 연결: O
Auto Scaling 정책 생성: O

desired_count: 0
Auto Scaling min: 0
Auto Scaling max: 5
실제 Task 실행: X
```

현재 코드는 `create_services` 하나로 세 서비스를 한꺼번에 켜고 `desired_count=2`, `min=2`로 실행합니다. 이를 다음처럼 분리해야 합니다.

```
서비스 생성 여부
서비스 실제 활성화 여부
서비스별 desired/min/max
```

MySQL 준비 후에는 다음 값으로 전환합니다.

| 서비스 | Desired | Auto Scaling |
| --- | --- | --- |
| Next.js | 2 | min 2 / max 5 |
| Spring | 2 | min 2 / max 5 |
| FastAPI | 2 | min 2 / max 5 |

이 방식이면 ALB·Service Connect·Auto Scaling 연결 구조는 미리 완성하면서, 불완전한 환경에서 운영 Task가 실행되는 것은 막을 수 있습니다.

#### 이번 작업에서 제외할 범위

- 애플리케이션 CI/CD Workflow
- GitHub Actions 배포 Role 변경
- 자동 이미지 배포
- V2 MySQL RDS
- MySQL Parameter 3개
- 실제 ECS Task 실행
- Crawler 활성화
- `lookddak.com` DNS 전환
- PgBouncer의 RDS 전환
