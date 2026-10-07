
<img width="884" height="681" alt="image" src="https://github.com/user-attachments/assets/5ee7fcaa-7389-45da-bf3a-246ff1183c0f" />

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

# Subnet

**태스크 구성**: prod는 FE·BE·AI 각 2개, dev는 각 1개다. 상시 9개가 떠 있고, prod는 부하에 따라 늘어난다.

비용만 보면 현재 상시 규모에서는 public이 월 약 $14 싸다. 그 차이로 관리해야 할 지점이 줄어들기 때문에 private을 고른다.

1. **보안성:** 태스크에 공인 IP가 없어서, 누가 보안 그룹을 열어도 인터넷에서 닿지 않는다. 스캐너 대상에서도 빠진다. 
2. **관리 포인트가 줄어든다.** public이면 보안 그룹이 유일한 방어선이다. private은 인터넷 입구(ALB)와 출구(NAT) 두 곳만 관리하면 된다. 태스크마다 공인 IP 대신 출구 IP가 NAT의 탄력적 IP 하나로 고정돼, 외부 서비스의 IP 허용 목록에도 대응할 수 있다.
3. **비용 차이가 작다.** 아래 표처럼 고정비 차이는 월 약 $14다. prod가 스케일 아웃하면 public은 태스크마다 공인 IP 비용이 늘어 차이가 더 좁아지고, 평균 약 13개에서 같아진다.

| 구성 | 공인 IPv4 | NAT 게이트웨이 | 월 고정비 | 추가 비용 |
| --- | --- | --- | --- | --- |
| public | 태스크 9개 × $3.65 | 없음 | $32.85 | 스케일 아웃한 태스크당 +$3.65 |
| **private** | NAT의 탄력적 IP 1개 $3.65 | $43.07 (시간당 $0.059) | **$46.72** | 나가는 데이터 GB당 $0.059 |

공인 IPv4는 시간당 $0.005([AWS 발표](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights)), 서울 NAT는 시간당·GB당 $0.059([호스트웨이 AWS FAQ](https://faq.hostway.co.kr/AWS_HELP/8145))로 730시간 기준 계산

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

---

## 2-5. 스펙 산정

<h1>스펙 산정</h1>
<ol>
<li><strong>메모리는 최대 사용량 + 여유로 잡는다.</strong> 넘으면 OOM으로 태스크가 종료되고, 스케일 아웃으로 해결되지 않는다. 설정에 정해진 상한(힙 크기 등) 위에 런타임 기본 사용량과 여유를 더한다.</li>
<li><strong>CPU는 기동 시간과 요청 처리 특성으로 잡는다.</strong></li>
<li><strong>Fargate가 허용하는 조합만 고른다.</strong> vCPU마다 고를 수 있는 메모리 범위가 정해져 있다.</li>
</ol>

vCPU | 고를 수 있는 메모리
-- | --
0.25 | 0.5, 1, 2GB
0.5 | 1~4GB (1GB 단위)
1 | 2~8GB (1GB 단위)
2 | 4~16GB (1GB 단위)

<h2>FE (Next.js): 0.5 vCPU / 1GB</h2>
<p><strong>CPU 0.5 vCPU</strong></p>
<ul>
<li>페이지가 대부분 클라이언트 컴포넌트를 감싼 틀이라 서버 렌더링 부담이 작다.</li>
<li>Node는 요청을 한 스레드에서 처리해 vCPU를 1 이상 줘도 한 프로세스가 더 빨라지지 않는다. 처리량은 태스크 수로 늘린다.</li>
<li>0.25 vCPU / 1GB로 내리면 태스크당 월 약 $8을 아끼지만, 첫 화면 응답이 느려질 수 있다. 운영 CPU 사용률 평균이 20% 아래로 계속 유지되면 그때 내린다.</li>
<li>운영 CPU 사용률을 모니터링을 하여 CPU 연산이 필요하면 늘린다.</li>
</ul>
<p><strong>메모리 1GB</strong></p>
<ul>
<li>0.5 vCPU에서 고를 수 있는 최소 메모리가 1GB라, 비용 차이 없이 여유를 얻는다.</li>
</ul>
<h2>BE (Spring): 1 vCPU / 2GB</h2>
<p><strong>CPU 1 vCPU</strong></p>
<ul>
<li>Spring Boot는 기동할 때 클래스 적재와 JIT 컴파일로 CPU를 많이 쓴다.</li>
<li>BE의 스케일 아웃 기준이 CPU 60%다. 태스크가 너무 작으면 GC나 일시적 작업만으로도 기준을 넘겨 불필요하게 늘어난다.</li>
<li>운영 CPU 사용률을 모니터링을 하여 CPU 연산이 필요하면 늘린다.</li>
</ul>
<p><strong>메모리 2GB</strong></p>
<ul>
<li>1 vCPU에서 고를 수 있는 최소 메모리가 2GB다.</li>
<li>v1 운영 시 1GB 제한에 <code>MaxRAMPercentage=75</code>로 힙이 최대 768MB였고, OOM 기록은 없다. 앱이 실제로 쓰는 힙은 이보다 작다.</li>
</ul>
<h2>AI (FastAPI): 1 vCPU / 2GB</h2>
<p><strong>CPU 1 vCPU</strong></p>
<ul>
<li><strong>기동 시간</strong>: v1(0.5 CPU)에서 기동에 약 2분 40초가 걸렸고, 대부분이 MediaPipe·TensorFlow Lite 초기화였다. 기동이 짧아질수록 스케일 아웃 쿨다운과 배포 중 공백이 줄어든다.</li>
<li><strong>전신 이미지 검증</strong>: 사람·자세 감지와 배경 제거(rembg, ONNX)를 태스크 안에서 직접 돌린다.</li>
<li>운영 CPU 사용률을 모니터링을 하여 CPU 연산이 필요하면 늘린다.</li>
</ul>
<p><strong>메모리 2GB</strong></p>
<ul>
<li>1 vCPU에서 고를 수 있는 최소 메모리가 2GB다.</li>
<li><strong>이미지 디코딩이 순간적으로 크다.</strong> 최대 2,500만 픽셀 이미지를 받는데, RGB로 풀면 장당 약 75MB고 리사이즈·배경 제거 중 사본이 여러 벌 생긴다.</li>
</ul>
<h1>비용</h1>

서비스 | Fargate 할당 | 태스크당 월 비용 (24시간)
-- | -- | --
FE (Next.js) | 0.5 vCPU / 1GB | 약 $20.72
BE (Spring) | 1 vCPU / 2GB | 약 $41.45
AI (FastAPI) | 1 vCPU / 2GB | 약 $41.45

## 초기 설정값

서비스 | 기동까지 | 늘리기 쿨다운 | 줄이기 쿨다운 | 시작값 | 최대 태스크
-- | -- | -- | -- | -- | --
FE (Next.js) | 약 1분 | 180초 | 300초 | 2 | 5
BE (Spring) | 약 2분 (기동 40초 + 배치·헬스체크) | 120초 | 300초 | 2 | 5
AI (FastAPI) | 약 4분 (모델 적재 2분 40초 + 배치) | 300초 | 300초 | 2 | 5




---
# 3. 개발 서버 및 IaC 설계

## 3-1. 개발 서버

기존 V1에서는 초기 스타트업 단계라는 가정 아래 애자일한 배포와 비용 절감을 위해 별도의 개발 서버를 두지 않았다.

V2에서는 운영 환경과 유사한 Staging 환경을 갖춘 Dev 서버를 구성한다. 도입 근거는 다음과 같다.

#### 1. 로컬에서 확인할 수 없는 AWS 서비스 연동 및 배포 절차 검증

V1과 비교하여 V2에는 SQS와 ALB를 포함한 여러 구성 요소가 도입된다. 따라서 출시 전에 AWS 환경에서 각 서비스의 연동과 실제 배포 절차를 검증할 필요가 있다.
V2는 MAU 100만 명, DAU 20만 명 규모를 가정한다. 이러한 환경에서 배포 검증 없이 출시하여 운영 오류가 발생하면, 커머스 서비스의 특성상 구매 전환율 감소와 금전적인 손해로 이어질 수 있다.

#### 2. 테스트로 인한 운영 데이터 오염 및 외부 부작용 방지

별도의 개발 환경 없이 운영 환경에서 테스트하면 다음과 같은 문제가 발생할 수 있다.

- 운영 RDS에 테스트 데이터 저장
- 운영 SQS에 테스트 메시지 전송
- 실제 사용자에게 가격 알림 발송
- 외부 AI API를 대량 호출

개발 서버가 없다면 위와 같은 운영 데이터 오염과 실제 사용자 영향으로 이어질 가능성이 크다.

#### 3. 실제 병목 및 Auto Scaling 동작 검증

V2에서는 단순히 애플리케이션이 실행되는지만 확인해서는 부족하다. 트래픽이 증가했을 때 전체 시스템이 어떻게 동작하는지도 검증해야 하므로 다중 인스턴스 환경에서의 부하테스트가 필요하다.
운영 환경과 다른 서버에서 검증하면 결과가 왜곡될 수 있다. 따라서 부하테스트가 필요할 때만 Dev 또는 별도 Load Test 환경을 운영과 유사한 사양으로 확장한다.

## 3-2. 개발 서버 구성 방향

> V2에서는 별도의 단일 EC2 개발 서버를 두기보다 운영 환경과 동일한 ECS 기반 Staging 환경을 구성한다. Staging은 배포 전 검증을 위한 환경이므로 운영과 동일한 구성 요소(ECS, ALB, RDS, SQS, IAM)를 사용하되, Task 수와 운영 시간을 줄여 비용을 절감한다.

> 부하테스트는 상시 Staging 환경에서 수행하지 않는다. 필요할 때 Staging 또는 별도의 Load Test 환경을 운영과 유사한 사양으로 일시 확장하고, 테스트 종료 후 다시 축소한다. 이를 반복 가능하게 만들기 위해 Terraform 기반 IaC를 도입한다. Prod와 Staging의 구조는 동일하게 유지하고, Desired Count, Spot 사용 여부 및 스케줄링 등만 변수로 분리한다.

#### 환경별 역할

| 환경 | 목적 | 크기 |
| --- | --- | --- |
| Dev | 배포 전에 AWS 구조가 제대로 동작하는지 검증 | 운영과 같은 구조, 작은 규모 |
| Load Test | 성능, 병목 및 Auto Scaling 검증 | 필요할 때만 운영급으로 확장 |
| Production | 실제 서비스 운영 | 운영 사양 |

#### 평상시 Staging 구성

Staging은 배포 검증을 위한 환경으로 사용하며, 운영 서버와 같은 종류의 구성 요소를 사용한다.

| 구성 요소 | Staging 평상시 구성 |
| --- | --- |
| `nextjs-service` | Task 1개 |
| `spring-api-service` | Task 1개 |
| `fastapi-service` | Task 1개 |
| DB 컨테이너 | 별도 RDS 사용 배제 |
| SQS | Staging 전용 Queue |

#### 부하테스트 시 Staging 확장

부하테스트를 수행할 때는 Staging을 운영급으로 확장한다.

| 항목 | 평상시 Staging | 부하테스트 시 |
| --- | --- | --- |
| ECS Task 수 | 서비스별 1개 | 운영 예상 개수로 증가 |
| Task 크기 | 운영과 동일한 CPU/Memory 권장 | 운영과 동일 |
| 외부 AI API | 소량의 실제 호출 가능 | Stub으로 대체 |
| 데이터 | 적은 양의 합성 데이터 | 대량의 합성 데이터 |

부하테스트 시 외부 API는 Rate Limit으로 인해 Stub으로 대체한다.

#### 환경별 최종 구성안

| 구분 | 권장 구성 |
| --- | --- |
| Dev | ECS Fargate 기반으로 구성하고, 운영과 같은 구조를 작은 규모로 운영 |
| 운영 | ECS Fargate 기반으로 구성 |
| 부하테스트 | 필요할 때 Staging 또는 별도 Load Test 환경을 운영급으로 확장 |
| 인프라 관리 | IaC로 `prod`, `staging`을 구성하고 변수만 다르게 관리 |
| 외부 AI API | 기능 검증 시 실제 호출하고, 부하테스트 시 Stub 사용 |

## 3-3. IaC 도입

앞에서 정의한 Dev, Staging, Load Test 및 Production 구조를 반복 가능하고 일관되게 구성하려면 IaC가 필요하다.

### 현재 인프라 운영 방식의 문제점

#### 1. 인프라 변경 이력이 코드로 남지 않음

V1에서는 AWS 리소스를 Console에서 직접 생성하고 수정했다.

- 현재 인프라가 어떤 구성인지 확인하려면 Console을 직접 확인해야 한다.
- 누가, 언제, 왜 변경했는지 추적할 수 없다.
- 변경 전 리뷰 절차가 없어 잘못된 설정이 그대로 반영될 위험이 있다.

#### 2. 서버 설정 파일과 문서의 이중 관리

`docker-compose.yml`, `deploy.sh`, `nginx.conf` 등 서버 운영에 필요한 설정 파일이 변경될 때마다 그 내용을 Notion 등의 문서에 수동으로 동기화해야 했다.

- 문서와 실제 서버 설정이 어긋나는 경우가 발생한다.
- 어떤 것이 최신 설정인지 판단하기 어렵다.
- 서버를 새로 구성할 때 문서와 기억에 의존하게 된다.

#### 3. V2에서 예상되는 문제의 확대

V2에서는 ECS 기반 오케스트레이션 전환, 개발·운영 환경 분리 및 DB Scale-up 등 인프라 변경이 크게 증가할 예정이다.
수동 관리 방식을 유지하면 기존 문제가 환경 수와 변경 빈도에 비례하여 커진다. 따라서 인프라 구성을 코드로 정의하고 버전 관리할 필요가 있다.

### IaC의 동작 원리

| 구성 | 역할 |
| --- | --- |
| Desired State | 코드에 작성된 원하는 인프라 상태 |
| Current State | 현재 AWS에 실제로 존재하는 리소스 상태 |
| State 파일/Stack 정보 | 해당 코드가 어떤 AWS 리소스를 관리하고 있는지 기록 |
| Provider/API | AWS API를 호출하여 실제 리소스를 생성·수정·삭제 |

### IaC 도구별 상세 비교

| 도구 | 작성 방식 | 실제 반영 방식 | 상태 관리 | 장점 | 단점 | 사용 느낌 |
| --- | --- | --- | --- | --- | --- | --- |
| Terraform | HCL 선언형 문법 | `terraform plan` → `terraform apply` | Terraform State 파일 | 가장 범용적이며 실무 레퍼런스가 많고 AWS 외 환경에서도 사용 가능 | State 관리 개념을 학습해야 함 | 가장 표준적인 IaC |
| AWS CDK | TypeScript, Python, Java 등 | 코드를 CloudFormation Template으로 변환한 후 배포 | CloudFormation Stack | 개발자에게 익숙한 언어를 사용하며 추상화 수준이 높음 | CloudFormation 기반이므로 디버깅 단계가 하나 더 존재 | 코드로 AWS를 조립하는 방식 |
| CloudFormation | YAML/JSON Template | AWS CloudFormation Stack 배포 | AWS가 Stack으로 관리 | AWS 공식 Native 도구이며 별도의 State 파일이 없음 | 문법이 장황하고 작성 피로도가 높음 | AWS 순정 IaC |
| Pulumi | TypeScript, Python, Go 등 | `pulumi preview` → `pulumi up` | Pulumi State | 일반 프로그래밍 언어를 사용하며 유연함 | 팀 내 경험자가 적으면 학습 부담이 있고 Terraform보다 레퍼런스가 적음 | AWS CDK보다 범용적인 코드형 IaC |

### IaC 도구 선택 기준

| 항목 | Terraform | OpenTofu | CloudFormation | AWS CDK | Pulumi |
| --- | --- | --- | --- | --- | --- |
| 롤백 | 자동 롤백 없음 | 자동 롤백 없음 | Stack 전체 자동 롤백 | Stack 전체 자동 롤백 | 자동 롤백 없음 |
| 작성 언어 | HCL | HCL | YAML/JSON | TypeScript, Python, Java 등 | TypeScript, Python, Go 등 |
| 변경 사전 검토 | `plan` | `plan` | Change Set | `cdk diff` | `preview` |
| 레퍼런스 | 매우 많음 | Terraform 자료 대부분 호환 | 많음 | 중간 | 적음 |
| Multi-cloud 및 외부 서비스(Git, Kubernetes) | 지원 | 지원 | 미지원 | 미지원 | 지원 |

#### CloudFormation 및 AWS CDK

- Multi-cloud 및 외부 서비스를 지원하지 않는다.
- 기능은 충분하지만 ECS, ALB, RDS 및 IAM을 YAML로 직접 작성하면 Template이 길어져 리뷰 부담이 커진다.

#### Pulumi

- 기능상 결격 사유는 없다.
- 국내 레퍼런스가 적어 기간이 제한된 프로젝트에서는 문제 해결 시간이 길어질 위험이 크다.

#### OpenTofu와 Terraform

- 두 도구는 코드와 State가 호환되므로 사실상 같은 선택지이다.
- BSL 라이선스는 룩딱 운영에 제약이 없다.
- 기간이 제한된 프로젝트에서 ECS 및 RDS 구성 예제와 Troubleshooting 자료를 빠르게 찾을 수 있도록 레퍼런스가 더 많은 Terraform을 선택한다.

### Terraform 선택

V2의 IaC 도구로 Terraform이 적합하다고 판단한다.

- 운영 인원이 많지 않으므로 인프라 구조가 지나치게 추상화되면 오히려 이해하기 어려울 수 있다.
- AWS 인프라 구성에 대한 실무 레퍼런스와 예제가 풍부하다.
- Terraform의 `plan` 결과를 통해 실제 적용 전에 변경 대상을 확인하기 쉽다.
- 자동 롤백은 제공하지 않지만, 적용에 실패하더라도 성공적으로 생성된 리소스는 State에 남는다. 따라서 실패 원인을 수정한 후 다시 적용할 수 있어 자동 롤백의 필요성이 크지 않다고 판단한다.

### 참고 자료

- [Terraform: Infrastructure as Code](https://docs.hashicorp.com/terraform/tutorials/aws-get-started/infrastructure-as-code)
- [AWS CloudFormation Template Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-guide.html)
- [Pulumi: How Pulumi Works](https://www.pulumi.com/docs/iac/guides/basics/how-pulumi-works/)

