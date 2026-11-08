---
title: "Benchmarks as Software: Terminal-Bench and the Case for Continuous Benchmarks"
description: "LLM 에이전트 벤치마크에 누적되는 결함을 '유지보수 부채'로 정의하고, 지속적 검증과 리소스 사양 검증을 통합한 벤치마크 엔지니어링 방법론을 제시한다."
date: 2026-11-20 09:00:00 +0900
categories:
  - papers
  - llm-evaluation
paper_authors:
  - E. Kelly Buchanan
  - Crystal Zhou
  - Scott W. Linderman
  - Christopher Ré
paper_url: "https://arxiv.org/abs/2611.08417"
tags:
  - LLM Agent
  - Benchmark Maintenance
  - Evaluation Methodology
  - Terminal-Bench
toc: true
mermaid: false
---

## 3줄 요약

- **문제 정의**: 에이전트 능력이 향상되면서 기존 검증기(Verifier)가 유효한 해법을 오답 처리하거나 환경 의존성이 깨지는 **벤치마크 유지보수 부채(Benchmark Maintenance Debt)**가 발생함.
- **해결 방안**: 벤치마크를 정적 데이터가 아닌 '소프트웨어'로 취급하고, 커뮤니티 리포트·실행 트레이스·오라클 검증·인간 검수를 결합한 **지속적 유효성 검증(Continuous-Validation) 워크플로우**를 제안함.
- **실증 결과**: Terminal-Bench 2.0 태스크 중 약 30%의 결함을 수정해 2.1 버전을 구축하였으며, 모델 정확도가 최대 10%p 이상 변동하고 리소스 제약(타임아웃)이 에이전트 평가 결론을 크게 왜곡함을 입증함.

---

## 논문이 해결하는 문제

대규모 언어 모델(LLM) 기반의 코딩 및 터미널 에이전트 평가는 실제 소프트웨어 개발 환경을 반영해야 하므로 복잡한 환경 설정, 샌드박스, 검증 스크립트로 구성됩니다. 그러나 배포 시점에 철저한 레드팀(Red-teaming)과 전문가 검수를 거친 벤치마크라 하더라도 시간이 지나면서 점진적으로 신뢰도를 상실합니다.

1. **유효 대안 해법 기각 (False Negatives)**: 모델 추론 능력이 고도화됨에 따라 인간 작성자가 예상하지 못한 유효한 해결 경로를 생성하지만, 경직된 테스트 스크립트가 이를 실패로 판정합니다.
2. **평가 인프라의 마모 (Environment Bit Rot)**: 기본 운영체제 이미지, 패키지 저장소, 외부 네트워크 의존성 등의 변경으로 인해 태스크 전제 조건이 무효화됩니다.
3. **측정 사양과 리소스 제약의 혼재**: 실행 시간(Wall-clock time) 및 연산 한도 등 리소스 제약이 모델 자체의 문제 해결 능력인지 하네스(Harness)의 지연시간인지 분리되지 않은 채 평가 지표를 왜곡합니다.

이로 인해 측정하려는 실제 에이전트 역량과 벤치마크 점수 간의 괴리가 심화되는 **벤치마크 유지보수 부채(Benchmark Maintenance Debt)**가 누적됩니다.

---

## 기존 방법의 한계

- **정적 릴리스(Static Release) 패러다임**: 전통적인 벤치마크는 불변 데이터셋으로 공개된 후 동결됩니다. 버전 관리가 배제되어 결함이 발견되어도 패치되지 않고 누적됩니다.
- **휴리스틱 기반 사후 감사(Post-hoc Auditing)의 확장성 부재**: 문제가 발생했을 때 비정형적인 방식으로 특정 태스크만 수동 수정하므로 시스템 수준의 일관성이 훼손됩니다.
- **리소스 버짓의 메타데이터화 누락**: 실행 시간 제한(Wall-clock limits)을 고정 상수로 간주하여, 하네스 오버헤드가 큰 환경에서는 모델의 역량이 왜곡되어 측정되는 현상을 통제하지 못합니다.

---

## 핵심 기여

1. **Benchmark Maintenance Debt 개념화**: 벤치마크를 정적 데이터셋이 아닌 지속적인 유지보수가 필요한 소프트웨어 시스템으로 재정의하였습니다.
2. **Continuous-Validation Workflow 구축**: 커뮤니티 이슈, 에이전트 실행 트레이스(Execution Traces), 자동화된 오라클(Oracle) 검증, 인간 검수(Human-gated repair)를 결합한 CI/CD 형태의 벤치마크 패치 파이프라인을 제시했습니다.
3. **Terminal-Bench 2.1 릴리스 및 검증**: Terminal-Bench 2.0 태스크의 약 30%에서 결함을 식별하고 수정하여 2.1 버전을 구축했습니다. 이를 통해 모델 정확도가 10%p 이상 상승하고 순위가 최대 3계단 변동함을 보였습니다.
4. **리소스 할당의 측정론적 영향 입증**: 고정 실행 시간 한도가 에이전트 평가 결론을 뒤바꿀 수 있음을 보이고, 리소스 예산이 벤치마크 명세의 필수 요소임을 규명했습니다.

---

## 제안 방법과 주요 수식

### 1. 벤치마크 결함과 관측 점수의 수학적 정식화

태스크 집합을 $\mathcal{D} = \{\tau_i\}_{i=1}^N$, 평가 대상 에이전트 모델을 $m \in \mathcal{M}$이라 할 때, 모델 $m$의 태스크 $\tau$에 대한 실제 참된 해결 여부를 나타내는 잠재 변수를 $Y^*(m, \tau) \in \{0, 1\}$로 정의합니다.

평가 시스템의 검증기(Verifier) 함수를 $\text{Verify}(a, \tau) \in \{0, 1\}$라 할 때, 관측되는 에이전트의 성패 $\hat{Y}(m, \tau)$는 다음과 같이 오차율 파라미터로 모델링됩니다:

$$\hat{Y}(m, \tau) = Y^*(m, \tau) \cdot (1 - \epsilon_{\text{FN}}(\tau, m)) + (1 - Y^*(m, \tau)) \cdot \epsilon_{\text{FP}}(\tau, m)$$

- $\epsilon_{\text{FN}}(\tau, m) = P(\text{Verify}=0 \mid Y^*=1)$: 에이전트 $m$이 올바른 해법을 산출했으나 검증기가 이를 기각하는 **위음성률(False Negative Rate)**.
- $\epsilon_{\text{FP}}(\tau, m) = P(\text{Verify}=1 \mid Y^*=0)$: 에이전트가 요구사항을 충족하지 못했으나 테스트 허점으로 통과하는 **위양성률(False Positive Rate)**.

모델의 관측 정확도 $\hat{S}(m; \mathcal{D})$는 다음과 같이 수렴합니다:

$$\hat{S}(m; \mathcal{D}) = \frac{1}{|\mathcal{D}|} \sum_{\tau \in \mathcal{D}} \hat{Y}(m, \tau)$$

$$\mathbb{E}[\hat{S}(m; \mathcal{D})] = S^*(m; \mathcal{D}) - \frac{1}{|\mathcal{D}|} \sum_{\tau \in \mathcal{D}} \left[ Y^*(m, \tau)\epsilon_{\text{FN}}(\tau, m) - (1 - Y^*(m, \tau))\epsilon_{\text{FP}}(\tau, m) \right]$$

모델 역량이 향상될수록 기존 테스트의 예상 범위를 벗어나는 새로운 경로를 탐색하므로, 고성능 모델일수록 $\epsilon_{\text{FN}}(\tau, m)$이 증가하여 관측 점수가 심각하게 과소평가되는 역설적 왜곡이 발생합니다.

### 2. 리소스 제약(Resource Budget) 결합 평가 함수

에이전트 $m$의 실행 환경 리소스 버짓 벡터를 $\mathcal{B} = (T_{\text{wall}}, C_{\text{steps}}, M_{\text{mem}})$이라 할 때, 자원 소모 비용 함수를 $\text{Cost}(m, \tau) = (t_{\text{wall}}, c_{\text{steps}}, m_{\text{mem}})$로 정의합니다. 

리소스 제약이 적용된 태스크 성패 판정은 지시 함수(Indicator function)로 정의됩니다:

$$Y(m, \tau; \mathcal{B}) = \hat{Y}(m, \tau) \cdot \mathbb{I}\left(\text{Cost}(m, \tau) \preceq \mathcal{B}\right)$$

여기서 $\preceq$는 각 리소스 요소별 상한 조건을 만족함을 의미합니다. 리소스 상한 $\mathcal{B}$가 충분하지 못하면 인프라의 처리 속도 오버헤드가 모델의 지적 능력 $Y^*$를 마스킹하게 됩니다.

### 3. 지속적 유효성 검증 워크플로우 (Continuous-Validation Loop)

```
[Community Issue / Agent Failure Traces]
               │
               ▼
   [Trace & Log Differential Analysis]
               │
               ▼
     [Oracle Sanity Verification] ──(Fails)──> [Infrastructure / Spec Bug]
               │ (Passes)
               ▼
[Alternative Valid Solution Discovery]
               │
               ▼
   [Human-gated Repair & Regression Test]
               │
               ▼
   [Versioned Benchmark Release (v2.1)]
```

- **Trace Analysis**: 실패한 태스크 중 에이전트 로그의 종료 상태 코드, stdout/stderr를 파싱하여 검증 실패 패턴을 분류.
- **Oracle Re-check**: 표준 정답 솔루션(Reference Implementation)을 수정된 테스트베드에서 재실행하여 검증 스크립트 자체의 결함 여부 분리.
- **Human Gatekeeping**: 검증기 수정을 승인하기 전, 정답 인정 기준의 완화가 $\epsilon_{\text{FP}}$(치팅 또는 불완전 해법 통과)를 유발하지 않는지 검토.

---

## 핵심 구조

벤치마크 소프트웨어 라이프사이클의 핵심은 평가 태스크와 인프라의 지속적인 피드백 루프입니다.

![Benchmark Maintenance Architecture](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)

### 아키텍처 구성 요소 분석
1. **Agent Execution Engine**: 다양한 프론티어 LLM과 에이전트 스캐폴딩(Scaffolding)을 결합하여 컨테이너화된 샌드박스에서 실행.
2. **Artifact & Trace Collector**: 환경 스냅샷, diff 파일, 터미널 세션 로그를 아티팩트로 저장.
3. **Automated Verifier Layer**: Deterministic Test Suites 및 Oracle Checks를 수행하여 일관성을 검사.
4. **Maintenance Queue & Regression Test**: 결함이 보고된 태스크를 격리(Quarantine)하고, 패치 적용 후 기존 모델 성능에 대한 회귀 테스트(Regression Testing)를 수행하여 버전 간 점수 전이(Drift)를 추적.

---

## 실험 설정과 결과

### 1. 벤치마크 감사(Audit) 결과
- 대상: **Terminal-Bench 2.0** (사전문자 검수 및 LLM 보조 레드팀을 완료했던 태스크 세트).
- 감사 결과: 전체 태스크의 **약 30%**에서 결함 식별.
  - Verifier 취약점 (유효 대안 해법 기각 등): 약 절반 이상 차지.
  - 패키지 버전 불일치, 네트워크 타임아웃, 권한 설정 오류: 잔여 결함 차지.
- 수정을 거쳐 **Terminal-Bench 2.1** 배포.

### 2. 성능 및 랭킹 변화
- **정확도(Accuracy)**: 수정 후 모델에 따라 점수가 최대 **10%p 이상 상승**.
- **순위 변동**: 개별 에이전트 간 리더보드 순위가 최대 **3계단(3 ranks)** 이동.
- **순위 일관성**: 전체적인 순위 상관관계는 보존됨 (Spearman 순위 상관계수 $\rho = 0.958$). 이는 거시적 벤치마크 유효성은 유지되나 미세한 격차를 다투는 프론티어 모델 비교에서는 30%의 결함이 결론을 뒤바꿀 수 있음을 의미합니다.

### 3. 리소스 할당(Wall-Clock Time) 영향 실증
고정된 시간 제한(Wall-clock timeout)이 서로 다른 하네스 및 모델에 미치는 영향을 평가한 결과:
- **GPT-5.4**: 시간 제한을 완화함에 따라 서로 다른 하네스 간 발생했던 **20%p 성능 격차가 완전히 해소됨**.
- **GPT-5.4 mini**: 시간 확장을 통해 하네스 간 **30%p 격차가 5%p 수준으로 대폭 축소됨**.
- **시사점**: 기존 평가에서 나타난 하네스 간의 우열이 에이전트의 추론 능력이 아닌 인프라 통신 오버헤드와 비효율적 I/O 대기시간에 의한 착시였음을 증명.

---

## 잘한 점

1. **패러다임의 전환**: 벤치마크를 정적인 불변 데이터로 취급하던 학계 관행을 깨고, 버그 리포트와 패치가 수반되는 소프트웨어 라이프사이클로 재정의함.
2. **실증적 충격력**: 철저한 사전 검수를 거쳤다는 벤치마크에서 30%의 결함을 발굴하고, 이것이 실제 리더보드 순위 역전으로 이어짐을 입증하여 주장의 타당성을 확보함.
3. **평가 자원의 사양화**: 하네스의 실행 지연시간과 벽시계 타임아웃이 모델 추론 역량 평가를 오염시키는 메커니즘을 통제 변수 실험으로 명쾌하게 증명함.

---

## 한계와 의문점

1. **버전 전이(Version Drift)와 시계열 비교성 약화**: 벤치마크가 지속적으로 패치되면 구버전 벤치마크에서 측정된 이전 논문들의 점수와 새로운 점수 간의 직접 비교가 불가능해지는 문제가 발생합니다.
2. **휴먼 검수(Human-gating)의 확장 한계**: 복잡한 터미널 환경의 엣지 케이스를 판별하기 위해 여전히 인간 전문가의 개입이 필수적이므로, 지속적 유지보수에 상당한 운영 비용이 요구됩니다.
3. **수정 편향(Patch Bias) 위험**: 실패 리포트가 주로 특정 유명 모델(사용 빈도가 높은 모델)을 테스트하는 과정에서 발굴될 경우, 특정 모델에 유리한 방향으로 verifier가 패치될 위험(Overfitting to specific agents)이 존재합니다.

---

## 실무 적용 가능성

- **사내 LLM 에이전트 평가 파이프라인**: 엔터프라이즈 환경에서 코딩/데브옵스 에이전트를 도입할 때, 일회성 평가 세트를 구축하는 데 그치지 않고 실패 트레이스를 수집하여 평가 스위트를 지속 배포하는 MLOps/LLMOps 프레임워크로 직접 차용 가능합니다.
- **평가 하네스 표준화**: Wall-clock time 대신 에이전트의 Step 수 또는 순수 모델 API 응답 대기 시간을 기준으로 리소스 제약을 정량화함으로써 인프라 편차 없는 공정한 벤치마크 환경을 구축할 수 있습니다.

---

## 관련 연구와 연결점

- **SWE-bench / SWE-bench Verified**: 고정된 깃허브 이슈 기반 벤치마크에서 발생하는 테스트 유효성 결함을 해결하기 위해 인간 검수를 도입한 흐름과 궤를 같이합니다.
- **Data Contamination & Flaky Tests**: 소프트웨어 공학의 테스트 불안정성(Flakiness) 분석 방법론이 AI 벤치마크 엔지니어링 영역으로 본격 이식되는 단계에 위치합니다.

---

## 원문 정보

- **Title**: Benchmarks as Software: Terminal-Bench and the Case for Continuous Benchmarks
- **Authors**: E. Kelly Buchanan, Crystal Zhou, Scott W. Linderman, Christopher Ré
- **Venue/Repository**: arXiv preprint
- **Published**: 2026 (arXiv:2611.08417v1)
- **URL**: [https://arxiv.org/abs/2611.08417](https://arxiv.org/abs/2611.08417)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.