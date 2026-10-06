
<img width="832" height="623" alt="image" src="https://github.com/user-attachments/assets/d02e22a4-737b-4fe1-bc25-1a9376c8ce56" />

# 0. ECS 기본 정보

ECS는 두 가지 실행 모드를 제공한다.

- ECS on **EC2**: 일반적인 컴퓨팅 방식
- ECS **Fargate**: Serverless compute for containers, 즉 컨테이너를 위한 서버리스 컴퓨팅 방식

## 구성 요소

| ECS 요소 | 의미 | AWS에서 실제 구현 | LookDDak 예시 |
|---|---|---|---|
| Cluster | ECS 자원들을 논리적으로 묶는 가장 큰 단위 | ECS에서 생성하는 논리적인 그룹 | `lookddak-dev-cluster`, `lookddak-prod-cluster` |
| Service | 정해진 수의 Task를 계속 실행하고 관리 | ECS Service | `spring-api-service`, `nextjs-service` |
| Task Definition | 컨테이너를 어떻게 실행할지 적어둔 설계도 | JSON 형태의 ECS 실행 명세 | Spring 이미지, CPU 1개, 메모리 2GB, 포트 8080 |
| Task | Task Definition을 사용해 실제 실행한 컨테이너 묶음 | 실행 중인 컨테이너 단위 | 현재 실행 중인 Spring Boot 컨테이너 한 개 |
| Container Instance | ECS Task가 실행되는 실제 서버 | ECS에 등록된 EC2 인스턴스 | `c7g.large` EC2 한 대 |

```text
Cluster
├─ Service: Next.js
│   ├─ Task 1
│   └─ Task 2
│
├─ Service: Spring Boot
│   ├─ Task 1
│   └─ Task 2
│
└─ Container Instance
    ├─ EC2-A
    └─ EC2-B
```

### a. Cluster

Cluster는 ECS 구성 요소를 묶는 논리적인 공간이다.

```text
lookddak-dev-cluster
lookddak-prod-cluster
```

### b. Service

Service는 특정 Task를 원하는 개수만큼 계속 유지하는 관리자 역할을 한다.

```text
Service 이름: spring-api-service
Task Definition: spring-api:7
Desired Count: 2개
최소 Task: 2개
최대 Task: 10개
```

| Service | 역할 |
|---|---|
| `nextjs-service` | 프론트엔드 및 SSR |
| `spring-api-service` | 인증, 채팅, 찜, 알림 API |
| `ai-chat-service` | AI 채팅 처리 |
| `vton-worker-service` | SQS의 가상 피팅 작업 처리 |

### c. Task Definition

Task Definition은 컨테이너를 어떻게 실행할지 적어둔 설계도이다.

```text
Task Definition: spring-api

Docker 이미지:
123456789.dkr.ecr.ap-northeast-2.amazonaws.com/spring-api:v2

CPU:
1 vCPU

메모리:
2GB

포트:
8080

환경변수:
SPRING_PROFILES_ACTIVE=prod

로그:
CloudWatch Logs
```

### d. Task

Task는 Task Definition으로 실제 실행한 결과물이다.

**Task 하나에는 컨테이너가 하나 이상 들어갈 수 있다.**

```text
Spring Task
├─ spring-container
└─ monitoring-agent-container
```

### e. Container Instance

Container Instance는 ECS Task가 실행되는 실제 EC2 서버이다.

EC2에 ECS Agent가 설치되고 특정 ECS Cluster에 등록되면, ECS에서는 이를 `Container Instance`라고 부른다.

```text
EC2-A: c7g.large
- 2 vCPU
- 4GB 메모리
- Spring Task 1개
- Next.js Task 1개
```

```text
ECS on EC2:
Task → 사용자의 Container Instance(EC2)에서 실행

ECS Fargate:
Task → AWS가 관리하는 실행 환경에서 실행
```

### 참고자료

- <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html>
- <https://docs.aws.amazon.com/AmazonECS/latest/developerguide/asg-capacity-providers.html>

---

# 1. V2 ECS 세부 설계

> 기본 방향 — **ECS + ALB + SQS + DB 분리(Postgres 포함)**

## 1-1. ECS 실행 모드 — Fargate

ECS를 ECS on EC2 형태로 실행할지, ECS Fargate로 실행할지, 혼합 구조로 사용할지에 대해 먼저 고민했다.
다만 하나의 Cluster 안에 EC2와 Fargate가 함께 존재할 수 있다. 그러나 하나의 ECS Service가 평소에 EC2를 사용하다가 EC2가 일정 수준에 도달하면 Fargate로 자동 실행하게 동작하는 것은 **불가능**하다.

Spring Service가 EC2 방식을 선택했다면 새 Task도 EC2에서 실행된다. 이 경우 EC2 Auto Scaling Group이 새 EC2를 추가하는 방식으로 확장된다.

혼합 구조를 사용하려면 다음과 같이 Service를 분리해야 한다.

```text
Spring EC2 Service
└─ EC2에서 실행

Spring Fargate Service
└─ Fargate에서 실행
```

이 경우 다음과 같은 별도의 자동화 로직이 필요할 수 있다.

```text
1. EC2 여유 공간 또는 Pending Task 감지
2. CloudWatch 알람 발생
3. Lambda 등으로 Fargate Service의 Desired Count 증가
4. ALB가 EC2와 Fargate 양쪽에 요청 분배
5. 트래픽 감소 시 Fargate Task 제거
```

이에 따라 관리 포인트가 증가한다.

ECS on EC2와 ECS Fargate를 다음과 같은 관점에서 비교해보았다.


### 1. 비용

비용 자체는 Fargate가 더 비싸다.

- Fargate의 순수 컴퓨팅 단가는 EC2보다 약 7~13% 비싼 수준이다.
- 다만 EC2 고가용성을 위해 Multi-AZ를 사용한다면 비용은 2배가 될 수 있으며, 남는 공간이 생길 수 있다.
- **Fargate는 Task별로 필요한 크기만 선택할 수 있다.**

### 2. Booting 시간

Booting 시간은 다음과 같이 비교할 수 있다.

- EC2에 여유가 있다면 실행 시간이 빠르며, 이미지 캐시를 적용할 수 있다.
- Fargate는 이미지 캐시가 없으므로 이미지를 전부 다운로드해야 한다.
  - 따라서 이미지를 작게 유지해야 할 필요가 있다.
- EC2가 일정 수준에 도달해 새 EC2를 띄워야 할 경우에는 느리다.

### 적합성 검토

#### 1. 운영 인원이 많지 않음

EC2 선택 시 OS 보안 패치, ECS Agent 업데이트, 인스턴스 타입 및 용량과 같은 부분을 모두 관리해야 한다.

Fargate는 **EC2에 비해 관리 포인트가 줄어든다.** 관리 대상은 Task Definition, Network, IAM, Log, Auto Scaling 정도이며, host 관련 작업은 제외된다.

#### 2. 서비스별 트래픽 특성이 다름

| 서비스 | 특성 |
|---|---|
| Next.js | SSR 요청량에 따라 CPU 증가 |
| Spring | 일반 API, DB 연결, 외부 호출 |
| FastAPI | 외부 LLM 응답 대기와 스트리밍 & 이미지 처리와 긴 비동기 작업|
| 크롤러 | 특정 시간에만 실행되는 배치 |

#### 3. 서비스별 트래픽 특성이 다름

| 서비스 | 특성 |
|---|---|
| Next.js | SSR 요청량에 따라 CPU 증가 |
| Spring | 일반 API, DB 연결, 외부 호출 |
| AI Chat | 외부 LLM 응답 대기와 스트리밍 |
| VTON Worker | 이미지 처리와 긴 비동기 작업 |
| 크롤러 | 특정 시간에만 실행되는 배치 |

EC2에서는 해당 Task들이 같은 서버에 섞인다.
Fargate는 서비스마다 Task 크기를 따로 정할 수 있다.

#### 4. Peak 트래픽 특성

LookDDak은 출퇴근·점심·저녁 시간에 사용량이 몰릴 것으로 가정한다.

- 평상시와 피크의 차이가 있는 편이므로, Task 단위로 늘렸다 줄일 수 있는 Fargate가 잘 맞다고 판단했다
- EC2는 피크에 맞춰 빈 공간을 미리 남겨두거나, 피크 발생 후 새 EC2가 준비될 때까지 기다려야 한다.

### 1-2. ECS Public Subnet 배치

---

# 2. Task Scale-out 기준

LookDDak V2의 Task Scale-out 기준은 트래픽 형태에서 나오는 공통 전제를 기반으로 설정한다.

#### 1. Peak가 짧고 가파름

V2에서 가정한 Peak RPS는 다음과 같다.

```text
Peak RPS = 평균 96 × 피크 5 × 계절 1.4 = 672 RPS
```

- Peak 시간대는 출퇴근 시간 및 점심 시간으로 특정한다.
- Peak가 평균 RPS에 비해 높은 편이므로 시작되고 나서 **Task가 늘어날 때까지의 반응 시간**이 중요한 변수이다.

#### 2. 반응 속도에 한계 존재

Fargate는 Task 실행 시 매번 이미지를 새로 받는다. 따라서 Task가 새로 뜨기까지 시간이 걸린다.

이 특성 때문에 Scale-out 목표값에는 여유를 두어야 한다. 즉, **예상치 못한 트래픽 증가를 견딜 여유**를 확보해야 한다.

참고자료:

- <https://docs.aws.amazon.com/autoscaling/application/userguide/target-tracking-scaling-policy-overview.html>

---

## 2-1. Next.js

### Scale-out 기준

Next.js의 주 지표는 CPU 사용률이다.

| 항목 | 값 |
|---|---|
| 지표 | `ECSServiceAverageCPUUtilization` |
| 목표값 | 60% |
| 정책 | Target Tracking |
| Cooldown | 180초 |

#### CPU를 사용하는 이유

Next.js가 수행하는 주요 작업은 SSR 렌더링이다. SSR 렌더링은 순수 CPU 연산에 가깝다.

출퇴근길에 사용자가 앱을 여는 요청이 늘어나면 렌더링 연산도 증가하고, 이 부하는 CPU 사용률에 반영된다.

따라서 Next.js의 병목은 Task를 늘리면 실제로 해소될 가능성이 높다.

#### 요청 수를 사용하지 않는 이유

SSR 중 Spring에서 데이터를 받아오느라 기다리는 시간은 Next.js 자체의 병목이 아니다.

요청 수를 기준으로 확장하면 Spring이 느린 상황에서 Next.js만 늘어나는 낭비가 발생할 수 있다. 이 경우 Next.js Task를 늘려도 실제 문제는 해결되지 않는다.

#### 목표값 60%

목표값을 60%로 낮추는 이유는 가파른 Peak와 Fargate 이미지 pull 지연 때문이다.

다만 이 배율은 아직 실측값이 없다. 따라서 60%는 가정값이며, 부하테스트에서 계단식으로 부하를 올리는 ramp 테스트를 통해 재조정해야 한다.

---

## 2-2. Spring

### Scale-out 기준

Spring BE는 AI 작업을 큐에 넣고 결과를 받아 전달하는 역할을 수행한다. 이외에 남는 작업은 JWT 인증, JSON 변환, DB 조회 및 저장이 주를 이룬다.

DB 조회 및 저장의 중앙값은 15ms로 가정하며, 이 작업량은 CPU 사용량에 비례한다.

따라서 Spring BE는 CPU를 기준으로 Scale-out한다.

| 항목 | 값 |
|---|---|
| 지표 | `ECSServiceAverageCPUUtilization` |
| 지표 성격 | ECS 기본 지표, 코드 변경 없음 |
| 정책 | Target Tracking |
| 목표값 | 60% |
| Cooldown 후보 | Scale-out 60초, Scale-in 300초 |
| 최종 Cooldown 설정 | 180초 |

#### 기준으로 사용하지 않는 지표

| 지표 | 사용하지 않는 이유 |
|---|---|
| Tomcat 스레드 | 스레드가 쌓였다면 DB가 막힌 상황일 수 있다. 이 경우 BE를 늘리면 DB가 더 막힐 수 있다. |
| DB 커넥션 | DB 커넥션이 쌓였다면 10/02의 DB 병목 사례(2차 공격)처럼 DB가 막힌 상황일 수 있다. BE를 늘리면 DB가 더 막힐 수 있다. |
| 메모리 | JVM이 힙을 컨테이너 메모리의 75%로 고정하기 때문에, 메모리 사용량이 부하를 잘 반영하지 않는다. |

### 최대 Task 수

Spring의 최대 Task 수는 DB connection 수를 기준으로 제한한다.

1. Task 하나는 DB 연결을 가진다.
2. HikariCP의 기본 pool size는 10개이다.
3. RDS MySQL의 `max_connections` 기본값은 `{DBInstanceClassMemory/12582880}` 식으로 정해진다.

참고자료:

- <https://repost.aws/knowledge-center/rds-mysql-too-many-connections>

`db.t4g.medium`은 4GiB 메모리를 가지므로 다음과 같이 계산할 수 있다.

```text
4,294,967,296 ÷ 12,582,880 ≈ 341
```

또한 배포 중에는 Task가 1.5배까지 증가한다.

- Rolling 배포 설정은 `maximumPercent 150%`이다.
- 배포 중에는 구버전 Task와 신버전 Task가 동시에 떠 있다.
- 각 Task는 각자 DB connection pool을 가진다.

따라서 평상시에 사용할 수 있는 연결 수는 다음과 같다.

```text
341 ÷ 1.5 ≈ 227
```

Task 하나당 DB connection pool size가 10개라면 최대 Task 수는 다음과 같다.

```text
최대 Task 수 = 227 / 10 = 22
```

추후 Connection Pool size 조정 또는 부하테스트 수행 후 병목 지점을 확인해야 한다.

---

## 2-3. AI Server

AI Server는 채팅, VTON, 전신 사진 검증 기능을 함께 담당한다.

초기에는 CPU, Memory, ALB TargetResponseTime을 중심으로 Scale-out을 판단한다. 이후 운영 지표를 보면서 기능별 Custom Metric을 Scale-out 기준으로 도입한다.

### 초기 Scale-out 지표

| 지표 | 이유 |
|---|---|
| CPU 사용률 | 전신사진 검증 부하 감지 |
| Memory 사용률 | 모델/이미지 처리 메모리 압박 감지 |
| AI 서버 전체 요청 수 또는 응답 시간 | 전체 부하 감지 |
| 기능별 busy/rejected count | limiter가 거절하기 시작하는지 확인 |

초기 Scale-out 조건은 다음과 같이 설정한다.

```text
CPU 70% 이상
OR Memory 70% 이상
OR ALB TargetResponseTime 증가
```

### 운영 중 측정할 기능별 지표

초기에는 위 지표를 기반으로 운영하되, 운영 중 다음과 같은 지표를 측정한다.

```text
chat_active
chat_queued
chat_rejected

vton_active
vton_queued
vton_rejected

body_validation_active
body_validation_queued
body_validation_rejected
```

예를 들어 CPU가 낮은데도 `chat` 또는 `vton` 대기열이 차는 현상이 확인되면, 해당 Custom Metric을 Scale-out 기준으로 도입한다.

---

## 2-4. 최종 정리

서비스별 Scale-out 기준은 다음과 같이 정리한다.

| 서비스 | 주 지표 | 목표값 | 보조 지표 | 비고 |
|---|---|---:|---|---|
| Next.js | `ECSServiceAverageCPUUtilization` | 60% | 없음 | SSR 렌더링 부하가 CPU에 반영됨 |
| Spring | `ECSServiceAverageCPUUtilization` | 60% | DB connection 기반 최대 Task 수 | 최대 Task 수 17개 |
| AI Server | CPU, Memory, ALB TargetResponseTime | CPU 70%, Memory 70% | 기능별 active/queued/rejected count | 운영 중 Custom Metric 도입 |

초기에는 ECS 기본 지표를 중심으로 단순하게 시작하고, 부하테스트와 운영 지표를 통해 Custom Metric을 단계적으로 추가한다.

