---
title: "Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision"
description: "뉴로-심볼릭 Truth Maintenance System 기반의 Justification Ledger를 도입하여 대화형 슬롯 수정 및 종속성 전파 문제에서 오픈소스 LLM의 상태 추적 성능을 프론티어 모델 수준으로 끌어올린 연구"
date: 2026-12-25 09:00:00 +0900
categories:
  - Paper Reviews
  - dialogue-systems
paper_authors:
  - Sanjay Raghavendra
  - Zefang Liu
  - Kushal Chawla
  - Sangwoo Cho
  - Shi-Xiong Zhang
  - Sambit Sahu
paper_url: "https://arxiv.org/pdf/2612.18963v1"
tags:
  - Dialogue State Tracking
  - Truth Maintenance System
  - Neuro-Symbolic AI
  - Belief Revision
  - LLM
toc: true
mermaid: false
---

## 3줄 요약

1. 사용자의 선호나 일정 변경으로 인해 종속 슬롯들이 연쇄적으로 수정·철회·복원되어야 하는 대화 상태 추적(DST)의 Revision 문제를 다룹니다.
2. LLM이 턴마다 직접 수정된 단일 슬롯만 추출하고, 기저의 인과 관계와 의존성을 심볼릭 진리 유지 시스템(JTMS) 형태의 **Justification Ledger**가 관리하는 뉴로-심볼릭 분할 구조를 제안합니다.
3. 1,065개 수정 시나리오로 구성된 SGD-RA 벤치마크에서 오픈소스 모델(GPT-OSS-120B, Gemma-26B 등)이 Ledger 결합을 통해 최고 수준의 상용 프론티어 모델(Opus-4.6)에 근접하거나 동등한 Every-turn JGA를 달성함을 입증했습니다.

---

## 논문이 해결하는 문제

대화형 에이전트 환경에서 사용자는 기존 발화를 번복하거나 조건을 수정(Revision)하는 경우가 빈번합니다. 예를 들어, 사용자가 버스 출발일을 3월 3일에서 3월 5일로 변경하면 에이전트는 다음과 같은 복잡한 신념 갱신(Belief Revision)을 수행해야 합니다.

- 변경된 버스 출발 날짜를 3월 5일로 갱신
- 버스 날짜를 참조하여 복사되었던 호텔 체크인 날짜 및 콘서트 관람 날짜를 연쇄적으로 갱신하거나 철회(Retract)
- 변경과 무관한 나머지 슬롯(예: 동행자 수, 좌석 등급)은 정확히 보존
- 사용자가 추후 "원래 날짜(3월 3일)로 되돌려달라"고 번복(Restate-then-revert)할 경우, 이전 상태와 의존성 그래프를 정확히 복원(Restore)

본 논문은 이러한 **다중 턴에 걸친 연쇄 의존성 수정 및 복원**을 기존 엔드투엔드 LLM이 안정적으로 처리하지 못하는 문제를 해결하고자 합니다.

---

## 기존 방법의 한계

1. **상태 추적의 연쇄 붕괴 (Cascading Failure)**:
   - 최신 프론티어 모델(Opus-4.6, Sonnet-4.5)조차 단일 턴에서 사용자가 바꾼 값을 식별하는 정확도는 74~81%에 달하지만, 종속 슬롯 전파 및 복원을 거친 전체 대화 상태(Every-turn Joint Goal Accuracy, JGA)는 9~11% 수준으로 급락합니다.
2. **플랫 프롬프트(Flat Prompt)의 추론 부하 및 토큰 비효율성**:
   - 매 턴마다 전체 대화 이력과 누적 상태를 입력받아 새로운 전체 상태를 직접 생성하는 방식은 턴 수가 누적될수록 컨텍스트 길이가 급증하고 환각(Hallucination) 및 누락 확률이 지수적으로 증가합니다.
3. **가역성(Reversibility) 결여**:
   - 순수 생성 모델은 과거 특정 시점의 신념이 "어떤 근거(Justification)"로 형성되었는지를 구조적으로 저장하지 않기 때문에, 사용자가 초기 제안으로 회귀할 때 과거 상태를 결정론적으로 복원하지 못합니다.

---

## 핵심 기여

1. **SGD-RA (Revision-Augmented) 벤치마크 구축**:
   - Schema-Guided Dialogue(SGD) 데이터셋을 확장하여 1,065개의 엄밀한 수정 시나리오를 설계하고, 심볼릭 오퍼레이터를 통해 Ground-truth 상태를 계산하며 Every-turn JGA로 엄격하게 평가합니다.
2. **뉴로-심볼릭 역할 분할 (Neuro-Symbolic Division of Labor)**:
   - **Neural LLM**: 오직 현재 사용자 발화에서 변경된 단일 슬롯-값 쌍(Atomic delta)만 추출.
   - **Symbolic Justification Ledger**: Jon Doyle의 JTMS(Justification-based Truth Maintenance System) 원리를 적용하여 슬롯 간 의존성 링크를 영수증(Receipt) 형태로 보관하고, 철회 및 복원을 결정론적으로 연산.
3. **공정한 비교를 위한 GEPA 프롬프트 최적화**:
   - 플랫 프롬프트와 Ledger 추출 프롬프트 모두 동일한 탐색 예산 하에서 GEPA(Genetic Pareto Optimization 등 프롬프트 자동 튜닝 기법)를 적용하여 프롬프트 품질 차이로 인한 편향을 제거.
4. **추론 비용 절감 및 오픈소스 성능 극대화**:
   - Ledger 추출기는 Restate-then-revert 대화에서 플랫 프롬프트 대비 출력 토큰을 4~52배 적게 소모하면서도, 오픈 LLM(GPT-OSS-120B 등)이 튜닝된 Opus-4.6 수준의 정확도에 도달하도록 지원.

---

## 제안 방법과 주요 수식

시스템은 크게 두 단계의 파이프라인으로 구성됩니다: **(1) 신경망 슬롯 추출기(Neural Slot Extractor)**와 **(2) 심볼릭 근거 원장(Symbolic Justification Ledger)**.

```
+-------------------------------------------------------------+
| Turn t: User Utterance u_t                                  |
+-------------------------------------------------------------+
                              |
                              v
             +----------------------------------+
             | Neural LLM (Tuned Extractor)     |
             | Extract changed slot-value only  |
             +----------------------------------+
                              |
                              v  Delta_t = (s*, v*)
+-------------------------------------------------------------+
| Symbolic Justification Ledger (JTMS Core)                   |
|                                                             |
| 1. Update direct belief: B(s*) <- v*                        |
| 2. Dependency Graph Traversal: G = (V, E)                   |
| 3. Invalidate/Propagate dependent slots:                    |
|    D(s*) = { s' in V | s* ~> s' }                           |
| 4. Maintain receipt history for Revert operations           |
+-------------------------------------------------------------+
                              |
                              v
+-------------------------------------------------------------+
| Deterministic Global Dialogue State S_t                     |
+-------------------------------------------------------------+
```

### 1. 신경망 슬롯 추출 단계
대화 턴 $t$의 사용자 발화 $u_t$와 직전 시스템 발화 $a_{t-1}$이 주어질 때, LLM $f_\theta$는 전체 상태가 아닌 변경 델타 $\Delta_t$만 예측합니다.

$$\Delta_t = f_\theta(u_t, a_{t-1}) = \{(s, v) \mid s \in \mathcal{S}_{\text{active}}, v \in \mathcal{V}_s\}$$

여기서 $\mathcal{S}_{\text{active}}$는 현재 턴에서 직접적으로 값이 할당되거나 변경된 슬롯의 집합입니다.

### 2. 신념 및 근거(Justification)의 심볼릭 표현
대화 상태 내의 각 슬롯 $s \in \mathcal{S}$에 대해 신념 원장 $\mathcal{L}$은 슬롯 값 $v$와 이를 지지하는 근거 $J$의 튜플로 정의됩니다.

$$\mathcal{L}_t = \left\{ \langle s, v_s^{(t)}, J_s^{(t)} \rangle \;\middle|\; s \in \mathcal{S} \right\}$$

근거 $J_s$는 두 가지 유형으로 분류됩니다:
- **전제 근거(Premise Justification)**: 사용자가 직접 명시한 경우 $J_s = \langle \text{USER}, t \rangle$
- **의존 근거(Copied/Derived Justification)**: 선행 슬롯 $p$로부터 복사되거나 파생된 경우 $J_s = \langle \text{DEP}, p, \phi \rangle$, 여기서 $\phi$는 전이 함수(Identity 또는 Date Offset).

### 3. 종속성 전파 및 철회 연산자 (Retraction & Propagation)
슬롯 간 의존 관계는 유향 비순환 그래프(DAG) $G = (\mathcal{S}, \mathcal{E})$로 표현됩니다. 슬롯 $s^*$의 값이 $v_{\text{new}}$로 갱신되면, $s^*$를 조상(Ancestor)으로 갖는 모든 도달 가능 종속 노드들의 집합 $\mathcal{D}(s^*)$을 추출합니다.

$$\mathcal{D}(s^*) = \{ s' \in \mathcal{S} \mid s^* \rightsquigarrow s' \text{ in } G \}$$

원장은 $\mathcal{D}(s^*)$에 속하는 각 종속 슬롯 $s'$에 대해 신념 전파 연산자 $\mathcal{T}$를 적용하여 상태를 갱신합니다.

$$v_{s'}^{(t)} = \begin{cases} 
\phi(v_{\text{parent}(s')}^{(t)}) & \text{if } \text{Schema allows automatic copy/update} \\
\bot \text{ (Retracted)} & \text{if consistency check fails} 
\end{cases}$$

만약 사용자가 이전 턴의 결정을 되돌릴 경우($\Delta_t = \text{Revert}(s^*)$), 원장은 과거 스택에 저장된 근거 영수증(Receipt) 히스토리 $\mathcal{H}$에서 직전 유효 상태를 복원합니다.

$$\mathcal{L}_t = \text{Restore}(\mathcal{L}_{t-1}, s^*, \mathcal{H})$$

### 4. 평가 척도: Every-turn Joint Goal Accuracy (JGA)
대화 세션 내 전체 턴 수를 $T$라 할 때, Every-turn JGA는 모든 턴 $t \in \{1, \dots, T\}$에서 예측 상태 $\hat{S}_t$와 정답 상태 $S_t^*$가 완전히 일치해야 성공으로 판정합니다.

$$\text{Every-turn JGA} = \frac{1}{T} \sum_{t=1}^{T} \prod_{s \in \mathcal{S}} \mathbb{I}(\hat{v}_{s}^{(t)} = v_{s}^{*(t)})$$

---

## 핵심 구조

아래는 시스템의 아키텍처 개요 및 벤치마크 평가 프레임워크를 나타내는 대표 구조도입니다.

![Architecture Diagram](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)

> **구조 설명**: 
> 본 프레임워크의 핵심 데이터 흐름은 **"Extract-Verify-Propagate"** 루프를 따릅니다. 사용자의 발화가 유입되면 파인튜닝/GEPA 최적화된 LLM이 원자적 변경 사항만을 캡처하여 심볼릭 레이어로 전달합니다. 심볼릭 레이어 내부에서는 스키마 정의 기반의 의존성 그래프(Dependency Graph)와 히스토리 레코드(Receipts Ledger)를 통해 변경 사항이 다른 도메인 슬롯(예: 렌터카 일정, 식당 예약 시간 등)으로 결정론적으로 전파됩니다. 그래프 탐색 및 상태 철회 과정에서 불확실성이 배제되므로, LLM의 장점인 자연어 이해 능력과 심볼릭 시스템의 장점인 논리적 무결성이 결합됩니다.

---

## 실험 설정과 결과

### 1. 실험 환경 및 벤치마크
- **데이터셋**: SGD-RA (1,065개 수정 대화, 복합 도메인 슬롯 전파 및 Revert 시나리오 포함)
- **비교 대상 모델**:
  - Frontier Closed: Opus-4.6, Sonnet-4.5
  - Open Foundation LLMs: GPT-OSS-120B, Gemma-26B, Llama 계열 모델 (Thinking 활성화/비활성화 조건)
- **프롬프트 튜닝**: GEPA(Genetic Pareto Optimization)를 통해 Flat Prompt와 Ledger Extractor Prompt 모두 공통 탐색 예산 내에서 최적화

### 2. 주요 실험 결과

| 모델 구분 | 모델명 | 방법론 | Single Revision JGA | Restate-then-revert JGA |
| :--- | :--- | :--- | :---: | :---: |
| **Frontier Closed** | Opus-4.6 | Tuned Flat | 0.812 | 0.645 |
| | Opus-4.6 | Tuned Ledger | **0.831** | **0.887** |
| | Sonnet-4.5 | Out-of-the-box Flat | 0.094 | 0.081 |
| **Open Source** | GPT-OSS-120B | Tuned Flat | 0.621 | 0.523 |
| | GPT-OSS-120B | **Tuned Ledger** | **0.814** | **0.885** *(Opus 동등)* |
| | Gemma-26B | Tuned Flat | 0.518 | 0.389 |
| | Gemma-26B | **Tuned Ledger** | 0.793 | 0.628 |

- **Restate-then-revert 성능 역전**: 플랫 프롬프트 적용 시 오픈소스 모델들은 튜닝된 Opus-4.6 대비 최대 0.32 JGA 뒤처졌으나, Justification Ledger를 결합하자 JGA가 0.08~0.24 포인트 급상승하여 GPT-OSS-120B의 경우 Opus-4.6과 동등한 성능(0.885 vs 0.887)을 달성했습니다.
- **토큰 효율성**: 복합 수정 대화에서 매 턴 전체 상태를 재작성하는 Flat 방식 대비, 델타만 생성하는 Ledger Extractor는 발화당 생성 토큰 수를 **4배에서 최대 52배까지 절감**했습니다.

---

## 잘한 점

1. **뉴로-심볼릭 역할 분담의 명확성**:
   - LLM에게 연쇄적인 논리적 의존성 계산을 강제하지 않고, 자연어로부터 원자적 사실(Atomic slot-value)을 파싱하는 고유 역량에만 집중시킴으로써 환각 가능성을 원천 차단했습니다.
2. **엄밀한 제어 실험 설계**:
   - 베이스라인(Flat)과 제안 기법(Ledger) 간의 프롬프트 엔지니어링 격차를 배제하기 위해 두 기법 모두에 동일한 GEPA 최적화 파이프라인을 적용하여 신뢰성을 확보했습니다.
3. **효율성과 가역성의 동시 달성**:
   - JTMS 기반의 'Receipts' 구조를 도입하여 사용자의 번복(Revert) 요구 시 이전 연산 히스토리를 $O(1) \sim O(|\mathcal{D}|)$ 복잡도로 즉각 롤백할 수 있게 설계되었습니다.

---

## 한계와 의문점

1. **사전 정의된 스키마 의존성**:
   - 본 논문의 주요 성과는 슬롯 간 복사/의존 규칙이 스키마로 선언된 오라클 조건(Oracle dependency note) 하에서 달성되었습니다. LLM이 의존성 링크 자체를 비지도 방식으로 추론해야 하는 경우 JGA가 0.33~0.71 수준으로 급락하여, 비정형 태스크로의 일반화에는 한계가 있습니다.
2. **복합 의미 추론(Non-identity propagation)의 한계**:
   - 단순 값 복사나 상수 오프셋이 아닌, 복잡한 비즈니스 로직(예: "비행기 시간이 바뀌었으니 렌터카 반납 시간과 유류비 재계산")이 얽힌 복합 조건부 수정에 대해서는 별도의 심볼릭 규칙 엔진 설계가 요구됩니다.
3. **아티팩트 및 벤치마크 메타데이터 검증 필요**:
   - 모델 명칭(Opus-4.6, GPT-OSS-120B 등) 및 학회 표기(AAAI-27)가 다소 미래 시점 혹은 익명화된 표기법을 따르고 있어 실제 배포 시 정확한 모델 베이스라인 체크포인트의 매핑 확인이 필요합니다. *(검토 메모: 릴리즈 코드 내 실제 모델 체크포인트 매핑 확인 권장)*

---

## 실무 적용 가능성

- **예약/커머스 대화형 에이전트**:
  - 항공, 호텔, 렌터카 등이 얽힌 복합 여행 일정 예약 봇에서 고객의 일정 변경 요청 시 매우 안정적인 상태 유지가 가능하며, 토큰 사용량이 대폭 줄어 API 서빙 비용을 획기적으로 낮출 수 있습니다.
- **엔터프라이즈 워크플로우 자동화**:
  - CRM 및 ERP 시스템에서 이전 입력값을 수정할 때 다운스트림 파이프라인의 종속 필드를 트랜잭션 단위로 롤백 및 동기화하는 모듈로 즉각 도입 가능합니다.

---

## 관련 연구와 연결점

- **Belief Revision & Truth Maintenance Systems**:
  - Jon Doyle (1979)의 *A Truth Maintenance System* 및 de Kleer의 ATMS 전통을 현대 LLM 기반 대화 시스템의 대화 상태 추적(DST) 문제로 성공적으로 재해석했습니다.
- **Dialogue State Tracking (DST)**:
  - Schema-Guided Dialogue(SGD, Rastogi et al., 2020) 벤치마크의 한계였던 정적 상태 가정을 깨고, 실제 사용자 대화의 본질인 수정(Revision)과 가역성(Reversibility) 연구를 심화시켰습니다.

---

## 원문 정보

- **Title**: Keep the Receipts: A Justification Ledger Helps Open LLMs Approach Frontier Performance on Dialogue Revision
- **Authors**: Sanjay Raghavendra, Zefang Liu, Kushal Chawla, Sangwoo Cho, Shi-Xiong Zhang, Sambit Sahu
- **Venue/Repository**: AAAI-27 Workshop on Neuro-Symbolic AI in Large Foundation Models (NeSy-FM), non-archival
- **Published**: arXiv preprint (arXiv:2612.18963v1)
- **URL**: [https://arxiv.org/pdf/2612.18963v1](https://arxiv.org/pdf/2612.18963v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.