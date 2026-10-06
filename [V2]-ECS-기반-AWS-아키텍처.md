
<img width="832" height="623" alt="image" src="https://github.com/user-attachments/assets/d02e22a4-737b-4fe1-bc25-1a9376c8ce56" />


<h2>0. ECS 기본 정보</h2>
<p>2가지 실행 모드</p>
<ul>
<li>ECS on <strong>EC2</strong> : 일반적인 컴퓨팅</li>
<li>ECS <strong>Fargate :Serverless</strong> compute for containers (컨테이너를 위한 서버리스 컴퓨팅)</li>
</ul>
<h3>구성 요소</h3>

ECS 요소 | 의미 | AWS에서 실제 구현 | LookDDak 예시
-- | -- | -- | --
Cluster | ECS 자원들을 논리적으로 묶는 가장 큰 단위 | ECS에서 생성하는 논리적인 그룹 | lookddak-dev-cluster,
lookddak-prod-cluster |   |   |  
Service | 정해진 수의 Task를 계속 실행하고 관리 | ECS Service | spring-api-service, nextjs-service
Task Definition | 컨테이너를 어떻게 실행할지 적어둔 설계도 | JSON 형태의 ECS 실행 명세 | Spring 이미지, CPU 1개, 메모리 2GB, 포트 8080
Task | Task Definition을 사용해 실제 실행한 컨테이너 묶음 | 실행 중인 컨테이너 단위 | 현재 실행 중인 Spring Boot 컨테이너 한 개
Container Instance | ECS Task가 실행되는 실제 서버 | ECS에 등록된 EC2 인스턴스 | c7g.large EC2 한 대

```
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

#### a. cluster

ECS 구성요소를 묶는 논리적인 공간

```
lookddak-dev-cluster
lookddak-prod-cluster
```

<h4>b. service</h4>
<p>특정 Task를 원하는 개수만큼 계속 유지하는 관리자</p>
<pre><code>Service 이름: spring-api-service
Task Definition: spring-api:7
Desired Count: 2개
최소 Task: 2개
최대 Task: 10개
</code></pre>

Service | 역할
-- | --
nextjs-service | 프론트엔드 및 SSR
spring-api-service | 인증, 채팅, 찜, 알림 API
ai-chat-service | AI 채팅 처리
vton-worker-service | SQS의 가상 피팅 작업 처리


<h4>c. Task Definition</h4>
<p>컨테이너를 어떻게 실행할지 적어둔 설계도</p>
<pre><code>Task Definition: spring-api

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
</code></pre>
<h4>d. Task</h4>
<p>Task Definition으로 실제 실행한 결과물</p>
<p><strong>Task 하나에는 컨테이너가 하나 이상 들어갈 수 있음</strong></p>
<pre><code>Spring Task
├─ spring-container
└─ monitoring-agent-container
</code></pre>
<h4>e. container instance</h4>
<p>ECS Task가 실행되는 실제 EC2 서버</p>
<p>EC2에 ECS Agent가 설치되고 특정 ECS Cluster에 등록되면 ECS에서는 이를 <code>Container Instance</code>라고 부름</p>
<pre><code>EC2-A: c7g.large
- 2 vCPU
- 4GB 메모리
- Spring Task 1개
- Next.js Task 1개
</code></pre>
<pre><code>ECS on EC2:
Task → 사용자의 Container Instance(EC2)에서 실행

ECS Fargate:
Task → AWS가 관리하는 실행 환경에서 실행
</code></pre>
<h4>참고자료</h4>
<p><a href="https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html">https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html</a></p>
<p><a href="https://docs.aws.amazon.com/AmazonECS/latest/developerguide/asg-capacity-providers.html">https://docs.aws.amazon.com/AmazonECS/latest/developerguide/asg-capacity-providers.html</a></p>


<h2>1. V2 ECS 세부 설계</h2>
<blockquote>
<p>기본 방향 — <strong>ECS + ALB + SQS + DB 분리(Postgres 포함)</strong></p>
</blockquote>

<h3>1-1. ECS 실행 모드 — Fargate</h3>
<ul>
<li>
<p>하나의 cluster 안에 EC2, Fargate가 존재 가능하지만, 하나의 ECS Service가 다음과 같이 동작하는 것은 <strong>불가능</strong></p>
<pre><code>Spring Service
→ 평소에는 EC2 사용
→ EC2가 꽉 차면 자동으로 Fargate 사용
</code></pre>
<p>Spring Service가 EC2 방식을 선택했다면 새 Task도 EC2에서 실행(EC2 Auto Scaling Group이 새 EC2 추가)</p>
</li>
<li>
<p>혼합하려면,</p>
<pre><code>Spring EC2 Service
└─ EC2에서 실행

Spring Fargate Service
└─ Fargate에서 실행
</code></pre>
<ul>
<li>별도의 자동화 로직 필요</li>
</ul>
<pre><code>1. EC2 여유 공간 또는 Pending Task 감지
2. CloudWatch 알람 발생
3. Lambda 등으로 Fargate Service의 Desired Count 증가
4. ALB가 EC2와 Fargate 양쪽에 요청 분배
5. 트래픽 감소 시 Fargate Task 제거
</code></pre>
<p>→ 관리 포인트 증가</p>
</li>
</ul>

항목 | ECS on EC2 | ECS Fargate
-- | -- | --
과금 단위 | EC2가 실행된 시간 전체 | Task에 지정한 CPU·메모리 실행 시간
유휴 비용 | EC2에 Task가 없어도 비용 발생 | Task가 없으면 컴퓨팅 비용 없음
동일 자원 단가 | 보통 저렴 | EC2보다 다소 비쌈
자원 활용 | 여러 Task를 한 EC2에 잘 채우면 효율적 | Task별 예약 자원에 대해 과금
서버 관리 | EC2 AMI, OS 패치, ECS Agent, ASG 관리 | AWS가 호스트와 런타임 패치
오토스케일링 | Task와 EC2를 각각 확장해야 함 | Task 개수만 확장
시작 속도 | 기존 EC2에 자리가 있으면 빠름. 새 EC2가 필요하면 느림 | 비교적 일관적이지만 이미지를 매번 다운로드
고가용성 | 여러 AZ에 EC2를 최소 2대 이상 운영해야 함 | Task를 여러 AZ에 배치하기 쉬움
컨테이너 격리 | 같은 EC2의 Task들이 호스트 자원을 공유 | Task마다 격리된 실행 환경
인스턴스 제어 | SSH, 커스텀 AMI, privileged, GPU 등 자유로움 | 호스트 접근 불가, 일부 기능 제한
GPU | GPU EC2 사용 가능 | GPU 미지원
저장 공간 | EBS 크기와 파일 시스템을 자유롭게 설정 | 기본 20GB 임시 스토리지, 추가분 과금
Spot | EC2 Spot 사용 가능, 최대 90% 할인 | Fargate Spot 사용 가능, 최대 70% 할인
장기 할인 | Compute/EC2 Instance Savings Plans | Compute Savings Plans
적합한 상황 | 사용량이 높고 일정하며 운영 인력이 있는 경우 | 운영 인력이 적고 트래픽 변동이 큰 경우

<ol>
<li>
<p>비용 자체는 Fargate가 더 비쌈</p>
<ul>
<li>Fargate의 순수 컴퓨팅 단가는 EC2보다 약 7~13% 비싼 수준</li>
<li>다만, EC2 고가용성을 위해 multi-az를 사용한다면 비용 2배(남는 공간이 생길 수 있음)</li>
<li><strong>Fargate는 task 별로 필요한 크기만 선택 가능</strong></li>
</ul>
</li>
<li>
<p>Booting 시간</p>
<ul>
<li>EC2에 여유가 있다면, 실행 시간 빠름 — 이미지 캐시 적용 가능</li>
<li>Fargate — 이미지 캐시X, 이미지 전부 다운로드해야함
<ul>
<li>이미지를 작게 유지해야 할 필요 있음</li>
</ul>
</li>
<li>EC2가 꽉 차 새 EC2 띄워야 할 경우 — 느림</li>
</ul>
</li>
</ol>
<p><strong>어떤게 적합할까</strong></p>
<ol>
<li>
<p><strong>운영 인원이 많지 않음</strong></p>
<p>EC2 선택 시, OS 보안 패치, ECS Agent 업데이트, 인스턴스 타입 및 용량과 같은 부분을 다 관리해줘야 함</p>
<p>Fargate는 <strong>EC2에 비해 관리포인트가 줄음</strong> — Task Definition, Network, IAM, Log, Auto scaling 정도(host 관련 작업 제외)</p>
</li>
<li>
<p><strong>서비스별 트래픽 특성이 다름</strong></p>

서비스 | 특성
-- | --
Next.js | SSR 요청량에 따라 CPU 증가
Spring | 일반 API, DB 연결, 외부 호출
AI Chat | 외부 LLM 응답 대기와 스트리밍
VTON Worker | 이미지 처리와 긴 비동기 작업
크롤러 | 특정 시간에만 실행되는 배치

<ol>
<li>
<p><strong>서비스별 트래픽 특성이 다름</strong></p>

서비스 | 특성
-- | --
Next.js | SSR 요청량에 따라 CPU 증가
Spring | 일반 API, DB 연결, 외부 호출
AI Chat | 외부 LLM 응답 대기와 스트리밍
VTON Worker | 이미지 처리와 긴 비동기 작업
크롤러 | 특정 시간에만 실행되는 배치

- EC2에서는 해당 task들이 같은 서버에 섞임
    
    Ex. VTON Worker가 메모리를 많이 쓰면 다른 Task를 배치할 공간이 부족해질 수 있음
    
- Fargate는 서비스마다 Task 크기를 따로 정할 수 있음
    
    ```
    Next.js       0.5 vCPU / 1GB
    Spring        1 vCPU / 2GB
    AI Chat       0.5~1 vCPU / 1~2GB
    VTON Worker   1 vCPU / 2GB 이상
    ```

<ol>
<li>
<p>Peak 트래픽 특성</p>
<ul>
<li>LookDDak은 출퇴근·점심·저녁 시간에 사용량이 몰릴 것으로 가정</li>
<li>평상시와 피크의 차이가 있는 편 — Task 단위로 늘렸다 줄일 수 있는 Fargate가 잘 맞아보임</li>
<li>EC2는 피크에 맞춰 빈 공간을 미리 남겨두거나, 피크 발생 후 새 EC2가 준비될 때까지 기다려야 함</li>
</ul>
</li>
<li>
<p>비용 자체는 RDS에서 대부분이 발생할 것으로 예상</p>
<ul>
<li>
<p>LookDDak V2는 MySQL과 PostgreSQL/pgvector를 분리하고, 고가용성까지 적용할 가능성 있음</p>
</li>
<li>
<p>ECS Fargate 비용 예상</p>

서비스 | Task 크기(예시) | 최소/평균 개수 | 월 추정
-- | -- | -- | --
Next.js | 0.5 vCPU / 1GB | 2개 | 약 $33
Spring | 1 vCPU / 2GB | 2개 | 약 $66
AI Chat | 0.5 vCPU / 1GB | 2개 | 약 $33
VTON Worker | 1 vCPU / 2GB | 평균 1개 | 약 $33
합계 |   |   | 약 $166/월


</li>
</ul>
</li>
</ol>
<!-- notionvc: 003fe14c-2b63-4406-be24-99266ade1152 -->