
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
## 2. Task Scale-out 기준
