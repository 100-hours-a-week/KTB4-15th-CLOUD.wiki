
구분 | V1 출발점 | V2 도착점
-- | -- | --
MySQL | RDS MySQL db.t4g.micro | Multi-AZ RDS MySQL db.t4g.medium
PostgreSQL | EC2 내부 PostgreSQL 컨테이너 | Multi-AZ RDS PostgreSQL db.t4g.small


<ol>
<li>DB Migration — V1 데이터를 V2 RDS로 안전하게 옮기고 전환</li>
<li>고가용성 검증 — V2 RDS 장애 조치 후 애플리케이션이 다시 연결되는지 확인</li>
</ol>
<p><strong>설계 순서</strong></p>
<ol>
<li><strong>MySQL 마이그레이션 설계</strong>
<ul>
<li>엔진 버전 업그레이드 호환성 확인</li>
<li>RDS Blue/Green 또는 별도 V2 RDS+DMS 방식 결정</li>
<li>복제 지연, 전환, 롤백 검증</li>
</ul>
</li>
<li><strong>PostgreSQL 마이그레이션 설계</strong>
<ul>
<li>컨테이너 PostgreSQL 버전·확장·스키마 확인</li>
<li>Dump/Restore 또는 DMS CDC 방식 결정</li>
<li>쓰기 중단 범위와 전환 방법 결정</li>
</ul>
</li>
<li><strong>V2 Multi-AZ 검증</strong>
<ul>
<li>두 RDS 모두 애플리케이션 연결 확인</li>
<li>강제 Failover 실행</li>
<li>Spring/FastAPI/Crawler의 재연결 및 연결 풀 회복 확인</li>
</ul>
</li>
</ol>
<h2>개념정리</h2>
<h4>무중단 Data Migration의 핵심 원리</h4>
<p>Step1. 기존 대용량 데이터 1차 복사(Initial Load) — 마이그레이션 시작시 저장되어 있던 과거 데이터 전체 신규 DB로 1차 복사</p>
<p>Step2. 실시간 변경 내역 감지 및 동기화 — DB 트랜잭션 로그를 실시간으로 감지 → 1차 복사 이후 새롭게 발생한 변경 데이터 실시간 전송 및 반영</p>
<p>Step3. 정합성 검증 및 즉각적인 switch over — 정합성 확보 시, 트래픽의 연결 지점을 신규 시스템으로 순간 전환(다운타임 없이 교체 완료됨)</p>

<h4>세 가지 기술적 요건</h4>
<img width="792" height="200" alt="image" src="https://github.com/user-attachments/assets/b7ee4743-54fe-4164-9a58-0129b3640de3" />

<pre><code>V1 DB는 계속 운영
      ↓
기존 데이터를 V2 DB로 전체 복사
      ↓
복사 중 발생한 변경분도 계속 동기화
      ↓
V1과 V2의 차이가 거의 없어짐
      ↓
잠시 쓰기 중단
      ↓
마지막 변경분 반영
      ↓
애플리케이션을 V2 DB에 연결
</code></pre>
<ol>
<li>
<p><strong>Blue/Green</strong></p>
<p>현재 운영 환경과 새 환경을 동시에 준비한 뒤, 새 환경의 검증이 끝나면 트래픽을 전환하는 방식</p>

구분 | 의미 | 현재 프로젝트
-- | -- | --
Blue | 현재 사용 중인 운영 환경 | V1 DB
Green | 새로 구축하고 검증할 환경 | V2 RDS
Switchover | Green을 새로운 운영 환경으로 만드는 전환 | 애플리케이션 DB 연결을 V2로 전환


<p>Blue는 계속 사용자 요청을 처리하고, Green은 Blue의 데이터를 따라가면서 엔진 업그레이드와 애플리케이션 호환성을 테스트한다.</p>
</li>
<li>
<p><strong>복제 &amp; CDC</strong></p>
<p><strong>복제</strong> — 한 DB의 데이터를 다른 DB로 계속 복사해서 두 DB의 상태를 비슷하게 유지하는 것</p>
<pre><code>V1 DB에 데이터 입력
       │
       ▼
복제 도구가 변경 내용 전달
       │
       ▼
V2 DB에도 동일한 내용 반영
</code></pre>
<p><strong>CDC(Change Data Capture)</strong> — 처음부터 전체 테이블을 계속 복사하는 것이 아니라, 최초 데이터 복사가 끝난 후 발생한 변경 사항만 찾아서 V2에 적용</p>
<img width="702" height="237" alt="image" src="https://github.com/user-attachments/assets/630dcc5f-ec9e-483a-b78e-6d5f50d480c6" /></li>
<li>
<p><strong>Replication Lag</strong></p>
<p>V1에서 발생한 변경이 V2에 아직 반영되지 않은 차이를 의미한다.</p>
<pre><code>10:00:00  V1에 주문 생성
10:00:03  V2에 주문 반영
</code></pre>
<p>이 경우 복제 지연은 약 3초로, V1에서 쓰기 작업이 너무 많이 발생하거나, v2 인스턴스 성능이 부족, 네트워크 속도 등으로 인해 발생할 수 있다.</p>
<p>따라서 switch-over 전에 Replication Lag이 충분히 줄어드는 것을 확인하지 않으면 전환 간에 누락되는 데이터가 발생할 수 있어, 보통 다음과 같은 순서로 DB 마이그레이션을 수행한다.</p>
<ol>
<li>V1의 새로운 쓰기를 잠시 중단</li>
<li>남아 있는 변경분이 V2에 모두 반영되기를 기다린다.</li>
<li>Replication Lag이 0 또는 허용 기준 이하인지 확인한다.</li>
<li>데이터 검증 후 V2로 전환한다.</li>
</ol>
</li>
<li>
<p><strong>Switchover와 Rollback</strong></p>
<p>Switchover — 기존 V1 DB를 사용하던 애플리케이션이 V2 DB를 사용하도록 계획적으로 전환하는 작업</p>
<pre><code>1. V1 쓰기 중단
2. Replication Lag 0 확인
3. V1과 V2 데이터 검증
4. 애플리케이션 DB 주소를 V2 엔드포인트로 변경
5. 애플리케이션 재연결
6. 기능 검증
7. V2 쓰기 재개
</code></pre>
<p><strong>Rollback</strong> — Switchover 후 문제가 발견됐을 때 다시 V1으로 돌아가는 계획</p>
<p>V2에 쓰기 작업이 이루어지기 전이라면, V2 쓰기 작업을 열지 않고 다시 v1으로 연결하면 되지만, V2에 이미 쓰기 작업이 발생한 후라면 v2에 쓰기 작업을 v1에 반영해야 하는 문제가 생긴다. 따라서 다음과 같은 사항을 고려해야 한다.</p>
<ul>
<li>V2 쓰기를 언제부터 허용할 것인지</li>
<li>전환 후 검증 시간을 얼마나 둘 것인지</li>
<li>어떤 문제가 발생하면 되돌릴 것인지</li>
<li>V2에서 발생한 데이터를 V1으로 어떻게 되돌릴 것인지</li>
<li>되돌리기 어려우면 V2에서 문제를 수정할 것인지</li>
<li>V1을 언제까지 삭제하지 않고 보존할 것인지</li>
</ul>
</li>
</ol>
<h4>참고자료</h4>
<p><a href="https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/blue-green-deployments-overview.html">https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/blue-green-deployments-overview.html</a></p>
<p><a href="https://aws.amazon.com/ko/blogs/tech/lg-electronics-blue-green-deployments-in-amazon-aurora-and-amazon-rds/">https://aws.amazon.com/ko/blogs/tech/lg-electronics-blue-green-deployments-in-amazon-aurora-and-amazon-rds/</a></p>
<p><a href="https://aws.amazon.com/ko/blogs/tech/amazon-aurora-postgres-blue-green-with-dms/">https://aws.amazon.com/ko/blogs/tech/amazon-aurora-postgres-blue-green-with-dms/</a></p>
<p><a href="https://www.samsungsds.com/kr/insights/migration_cdc.html">https://www.samsungsds.com/kr/insights/migration_cdc.html</a></p>
<p><a href="https://sbtglobal.tistory.com/97">https://sbtglobal.tistory.com/97</a></p>
<!-- notionvc: 1fd82ecc-5562-425e-9994-fc2344247360 -->