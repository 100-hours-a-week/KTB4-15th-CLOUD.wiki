<h1>V3 서킷 브레이커</h1>
<h2>1. 목표</h2>
<p>AI 외부 의존성(Modal·Runware·OpenAI)이 장애일 때 요청이 timeout까지 기다리지 않고 <strong>즉시 실패</strong>하게 하고, 복구되면 <strong>자동으로 원래대로</strong> 돌아오게 한다.</p>
<h2>2. 방식: Istio Outlier Detection</h2>

항목 | 내용
-- | --
정체 | DestinationRule outlierDetection — 호출 쪽 Envoy가 실제 응답을 보고 실패가 이어진 대상(Pod·외부 host)을 잠시 뺌
서킷 브레이커가 되는 이유 | maxEjectionPercent: 100 + panic 꺼짐(minHealthPercent 기본 0) → 대상이 모두 빠지면 Envoy가 즉시 503(UH)
함께 쓰는 것 | connectionPool — 동시 요청 한도를 넘으면 대기 없이 즉시 503(UO)
필요 조건 | Envoy가 그 경로에 있어야 함. Ambient에서는 ztunnel(L4)만으로는 불가 → waypoint 필요


<p>상태 전이</p>

<pre><code>CLOSED   정상. 대상별로 연속 실패를 센다
  ↓ 연속 실패 3회
OPEN     퇴출. 모두 퇴출되면 waypoint가 즉시 503 (외부 호출 없음)
  ↓ baseEjectionTime × 퇴출 횟수 (상한 300s)
HALF_OPEN 다시 넣고 실제 요청으로 시험
  ├ 성공 → CLOSED (정상인 동안 퇴출 횟수 감소)
  └ 실패 3회 → 더 길게 OPEN
</code></pre>
<h2>3. 적용 지점</h2>
<pre><code>identity-api ─▶ ztunnel ─▶ waypoint (lookddak-identity) ─▶ body-image-validator ─▶ Modal (GPU 검증)
chat-ai ─http─▶ ztunnel ─▶ egress-waypoint (lookddak-chat) ─TLS─▶ api.runware.ai (LLM) / api.openai.com (임베딩)
</code></pre>

지점 | 판정 | 퇴출 | 동시 한도 | 잡는 장애
-- | -- | -- | -- | --
body-image-validator | 502·503·504 연속 3, 연결 실패·reset 연속 3 | 30s × 횟수, 100% | 200 / 대기 100 | Pod 죽음·멈춤, Modal 장애(앱이 502~504로 응답), Modal 지연(앱 deadline → 504)
Runware·OpenAI | 5xx 연속 3, 연결 실패 연속 3 | 15s × 횟수, 100% | 50 / 대기 20 | LLM·임베딩 5xx·다운, 연결 지연(3s)

<h2>4. 판정 기준</h2>

결정 | 이유
-- | --
앱 500은 판정 제외 (body-image) | 코드 버그는 모든 Pod가 같이 냄 → 빼도 소용없고 오판만
body-image는 502·503·504만 | 앱이 Modal 실패를 이 코드로 응답 (외부 장애 신호)
외부 API는 5xx 전부 | 외부 공급자의 5xx는 장애 신호
연결 실패를 따로 셈 (splitExternalLocalOriginErrors) | 응답 코드 없는 실패(연결 거부·reset·연결 timeout)를 별도 기준으로
100% 퇴출 + panic 꺼짐 | 대상 전체 장애 시 즉시 실패 (기본값이면 남은 대상으로 계속 보냄)
지연 판정 없음 | Envoy에 지연 기반 퇴출 없음. body-image는 앱 deadline 504로, LLM은 앱 timeout으로 간접 처리
재시도는 Istio 기본값 | 503·연결 실패만 재시도(처리 안 된 요청). 502·504는 재시도 안 함 → 생성 비용 중복 없음

<h2>5. 관측</h2>

항목 | 위치
-- | --
퇴출 중 대상·퇴출 사유 | Grafana LookDDak / 메시·네트워크 → "서킷 브레이커 (AI waypoint)"
대기열 초과·연결 실패 | envoy_cluster_upstream_rq_pending_overflow, upstream_cx_connect_fail
수집 설정 | istiod proxyStatsMatcher로 lookddak Service·Runware·OpenAI 클러스터의 outlier·overflow 통계만 노출 → Alloy 수집

<h2>6. 장애 시험 계획</h2>

# | 주입 | 기대
-- | -- | --
1 | body-image-validator Pod 1개 종료 중 검증 요청 | 그 Pod만 30s 퇴출, 오류 거의 없음
2 | Modal 차단 (body-image-validator egress 정책에서 Modal 임시 제거) | 502~504 3회 → 전체 퇴출 → 즉시 503 → 해제 후 30s 내 정상
3 | Runware 차단 (egress-waypoint 정책에서 Runware 임시 제거) | 연결 실패 3회 → 즉시 503 → chat-ai 즉시 오류 이벤트 → 해제 후 15s 내 정상
4 | 동시 요청 폭주 | 한도 초과분 즉시 503(UO)


<!-- notionvc: aefd5762-9ddc-4a09-a3cf-aca07401d5ae -->