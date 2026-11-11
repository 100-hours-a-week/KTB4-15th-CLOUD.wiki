<h1>V3 Monitoring 구축</h1>
<h2>1. 구성요소</h2>

구성 | Chart(버전) | 형태·배치 | 저장
-- | -- | -- | --
Prometheus | prometheus 29.45.1 | 1, Monitoring Node, Recreate | EBS gp3 30Gi, 7일·25GB
Loki | loki 7.5.0 (SingleBinary) | 1, Monitoring Node | S3 + WAL gp3 10Gi, 7일
Tempo | tempo 3.2.1 | 1, Monitoring Node | S3 + WAL gp3 10Gi, 7일
Alloy Node | alloy 1.15.0 | DaemonSet 전 노드, hostNetwork, 메시 밖 | —
Alloy Cluster | alloy 1.15.0 | Deployment 1, Monitoring Node, Ambient(Pod) | —
kube-state-metrics | kube-state-metrics 9.0.0 | 1, Monitoring Node | —
db-log-tailer | 평문 매니페스트, ECR digest 고정 | 1, Monitoring Node, Ambient | gp3 1Gi (읽은 위치)
Grafana | grafana 14.4.0 | 1, Monitoring Node, Ambient(Pod) | gp3 5Gi
oauth2-proxy | v7.15.4 | 1 | —

<h2>2.수집 상세</h2>
<h3>2-1. Alloy Node (노드마다)</h3>

대상 | 내용
-- | --
Pod 로그 | 자기 노드 Pod만(spec.nodeName), CRI 파싱, 멀티라인(BE·AI: ISO 시각으로 시작, web-bff: 들여쓴 줄 이어붙임)
노드 로그 | kubelet·containerd journal (source=journal, unit, level)
노드 지표 | prometheus.exporter.unix (/host/proc·sys·root)
컨테이너 지표 | kubelet·cAdvisor 10250, 필요한 지표만 keep, 고카디널리티 라벨(id·name·image) 제거
K8s 상태 | kube-state-metrics (노드 라벨 NodePool·인스턴스 타입·Zone 포함)
네트워크 | Cilium agent 9962·operator 9963·Hubble 9965 (DNS·drop·flow·policy·tcp, namespace 단위)

<h3>2-2. Alloy Cluster (메시 안 1개)</h3>

대상 | 방식
-- | --
앱 지표 | 도메인 NS 5개, Spring 8080 /actuator/prometheus, FastAPI 8000 /metrics → job=app
Istio | istiod 15014(필요 지표만), ztunnel·Gateway·waypoint 15020 /stats/prometheus(istio_*, 크기 histogram 제외)
플랫폼 | kube-system·argocd metrics 포트, kube-apiserver(요청 수·지연·inflight·객체 수)
Redis | prometheus.exporter.redis × 6 (노드별 headless FQDN)
MySQL | prometheus.exporter.mysql, 전용 계정 lookddak_v3_exporter(Pod CIDR 한정, SSL 필수, 연결 3개, 조회 권한만), RDS CA 검증
PostgreSQL | prometheus.exporter.postgres, exporter(pg_monitor), sslmode=verify-full
CloudWatch | RDS 9개 지표·SQS(본 큐·DLQ, V2·V3) 6개 지표, 태그(Environment) 검색, 조회 5분·scrape 1분(캐시)
K8s Events | → Loki source=event
RDS 로그 | db-log-tailer push 수신 :3500 → Loki
트레이스 | OTLP 4317·4318 → memory_limiter → probe·메트릭 수집 span 제외 → 전량(100%) → Tempo

<h3>2-3. db-log-tailer</h3>
<ul>
<li>RDS API(<code>DescribeDBLogFiles</code>·<code>DownloadDBLogFilePortion</code>)로 MySQL 감사·error·slowquery, PostgreSQL 로그를 읽음 → 읽은 위치는 PVC에 저장(재시작 시 중복 방지)</li>
</ul>
<h3>2-4. 트레이스 계측</h3>
<ul>
<li>워크로드 차트 <code>tracing.enabled</code>: initContainer가 OTel 에이전트(arm64 digest 고정, V2와 같은 버전)를 <code>/otel</code>로 복사 → 런타임별 적재
<ul>
<li>java: <code>JDK_JAVA_OPTIONS=-javaagent</code>, OTLP gRPC / nodejs: <code>NODE_OPTIONS=--require</code>, HTTP / python: <code>PYTHONPATH</code>(sitecustomize), HTTP</li>
</ul>
</li>
<li>서비스 이름 = 워크로드 이름, 리소스 속성에 namespace·pod·node</li>
<li>대상 9개(Spring 5·FastAPI 3·web-bff), prod 배포된 4개.</li>
</ul>
<h2>3. 저장</h2>

저장소 | 설정
-- | --
Prometheus | remote write 수신 전용(기본 scrape·alertmanager·node-exporter·pushgateway 끔), 60s, 7일·25GB. reloader 이미지 arm64 버전 고정
Loki | auth_enabled: false, tsdb v13, compactor 보존 168h. S3 버킷 IRSA(버킷 한정)
Tempo | OTLP만 수신, 보존 168h, metrics-generator: service-graphs·span-metrics(db.system 차원) → Prometheus. 노드 이름 규칙 V2와 동일
S3 | lookddak-{env}-v3-{loki,tempo}-<계정>-<리전>: SSE-S3, 퍼블릭 차단, HTTPS 외 거부, Lifecycle 14일

<h2>4. Grafana</h2>
<h3>접속·인증</h3>
<pre><code>grafana.v3-{dev,prod}.lookddak.com → CloudFront → NLB → Istio Gateway
  └ ext_authz(CUSTOM AuthorizationPolicy) → oauth2-proxy → Cognito 로그인(PKCE)
  └ 통과 시 X-Auth-Request-Email 헤더 → Grafana auth.proxy
</code></pre>
<ul>
<li>헤더 위조 방지: Grafana 3000·oauth2-proxy 4180은 Gateway에서 온 요청만</li>
</ul>
<h3>대시보드</h3>

대시보드 | 내용
-- | --
클러스터·노드 | 노드 수·NotReady·Pending·재시작, 노드 CPU·메모리·디스크·네트워크, requests/allocatable, Pod IP(ENI)
워크로드 | 상태·재시작·OOM, CPU·메모리·throttling, Spring·FastAPI 요청·5xx·p95
메시·네트워크 | Gateway·waypoint 요청·5xx·p95, ztunnel 연결·전송량, Hubble drop·DNS 오류·verdict, 서킷 브레이커(AI waypoint)
데이터 | Redis·MySQL·PostgreSQL·RDS CloudWatch·SQS(적체·DLQ·가장 오래된 메시지)
모니터링 상태 | job별 up, TSDB·PVC, 모니터링 Pod 자원, db-log-tailer
로그 | Gateway 액세스 로그(상태 코드·경로 Top 10), RDS 쿼리·에러·슬로우, Redis 명령 처리량·SLOWLOG, 앱 에러, Kube API·Warning 이벤트, Hubble drop·ztunnel 오류


<!-- notionvc: c6b351a7-8da9-45dc-ace9-4f2da3340461 -->