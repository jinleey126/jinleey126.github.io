---
title: "An Interactive Simulation Benchmark for Sequential Diagnosis of Engineered Systems"
description: "공학 시스템의 순차적 고장 진단 문제를 위해 대화형 시뮬레이션 환경, 135개 고장 시나리오, 다차원 평가 지표를 제공하는 최초의 대화형 진단 벤치마크"
date: 2025-02-23 09:00:00 +0900
categories:
  - Paper Reviews
  - diagnostic-systems
paper_authors:
  - Francesco Compagno
  - Daira Pinto Prieto
  - Jan-Christoph Kalo
  - Paul Groth
paper_url: "https://arxiv.org/abs/2612.22815"
tags:
  - Sequential Diagnosis
  - Neuro-Symbolic AI
  - LLM Agents
  - Reactive Maintenance
  - Benchmark
toc: true
mermaid: false
---

## 3줄 요약

1. 공학 설비 유지보수(Reactive Maintenance)에서 정적 분류를 넘어 행동-관측(Action-Observation) 루프를 통해 근본 원인을 규명하는 **순차적 진단(Sequential Diagnosis)** 대화형 벤치마크를 제안함.
2. 5개 엔지니어링 시스템, 135개 고장 시나리오, 프로그래밍 가능한 시뮬레이션 환경 및 진단 성공률·시간 비용·경로 안정성을 측정하는 다차원 평가지표를 구축함.
3. 지식 그래프 기반 Neuro-Symbolic 에이전트와 최신 LLM 에이전트를 실증 비교하여, 기호적 엄밀성과 대형 언어 모델의 유연한 탐색 사이의 상보적 한계와 과제를 규명함.

---

## 논문이 해결하는 문제

산업 현장의 반응형 유지보수(Reactive Maintenance)에서 엔지니어는 고장 증상을 감지한 뒤 단번에 원인을 규명할 수 없으며, 가설 수립 $\rightarrow$ 센서 계측 및 부품 탈거/검사(Probing) $\rightarrow$ 관측 결과에 따른 정보 상태(Information State) 갱신 $\rightarrow$ 추가 검사 또는 수리라는 **순차적 진단(Sequential Diagnosis)** 과정을 거칩니다.

그러나 기존 인공지능 기반 고장 진단 연구는 다음과 같은 괴리를 안고 있었습니다:
- **수동적 감시(Passive Monitoring) 중심**: 시계열 센서 데이터를 통한 이상 탐지(Fault Detection)나 단발성 분류(One-shot Fault Classification)에 치중되어, 에이전트가 능동적으로 테스트를 선택하고 개입하는 상호작용 과정이 결여됨.
- **표준화된 대화형 환경 부재**: 물리 설비 기반 테스트는 비용과 위험이 극심하고, 기존 물리 시뮬레이터들은 AI 에이전트가 프로그래밍 방식으로 반복 실행(Headless programmatic execution)하기에 부적합함.
- **체계적 난이도 분석 결여**: 단일 고장, 다중 고장, 간헐적 결함, 증상 마스킹(Symptom Masking) 등 현실 공학 진단의 난이도 요인이 통제된 벤치마크가 존재하지 않음.

본 논문은 이러한 공백을 메우기 위해 진단 난이도 요인을 체계화하고 에이전트의 대화형 개입을 정량화할 수 있는 시뮬레이션 벤치마크를 수립하는 것을 목표로 합니다.

---

## 기존 방법의 한계

1. **정적 데이터셋(Static Datasets)의 인과 피드백 부재**  
   Tennessee Eastman Process(TEP), C-MAPSS 등 대표적 산업 벤치마크는 사전에 기록된 시계열 궤적을 분류하는 Passive FDD(Fault Detection and Diagnosis)에 국한됩니다. 에이전트가 특정 밸브를 열어 압력을 측정하거나 배선을 단락 검사하는 식의 능동적 테스트 선택(Active Testing) 및 그에 따른 동적 피드백 루프를 지원하지 못합니다.

2. **일회성 질의응답(QA)형 LLM 진단 벤치마크의 비현실성**  
   최근 LLM 평가용으로 제안된 설비 매뉴얼 기반 QA 벤치마크들은 고장 텍스트 기술을 보고 정답 부품을 한 번에 맞히는 방식을 취합니다. 하지만 실제 유지보수는 각 테스트의 시간·비용 가중치를 고려하여 정보 획득량을 최대화해야 하는 순차적 의사결정 문제입니다.

3. **기호적(Symbolic) 방법과 연결주의(Neural) 방법의 비교 기준 부재**  
   고전적 모델 기반 진단(MBD, DX 커뮤니티)이나 온톨로지/지식 그래프(KG) 기반 추론기는 결정론적 정확성을 갖추었으나 유연성이 부족하고, LLM 기반 에이전트는 계획(Planning) 능력과 도구 사용 능력은 뛰어나나 환각(Hallucination) 및 무의미한 반복 검사 문제를 겪습니다. 두 패러다임을 동일 선상에서 순차적 궤적(Trajectory) 수준으로 평가할 표준화된 플랫폼이 없었습니다.

---

## 핵심 기여

- **공학 난이도 요인 기반의 벤치마크 설계**: AI 진단 이론과 유지보수 공학 문헌을 통합하여 관측 가능성(Observability), 고장 복합도(Multi-fault/Cascading), 증상 모호성(Ambiguity) 등 난이도 요인을 정의하고 이를 반영한 5개 시스템, 135개 시나리오 구축.
- **대화형 시뮬레이션 레이어(Interactive Simulation Layer)**: 에이전트가 행동(관측, 테스트, 부품 교체)을 수행하면 시스템 상태에 따른 관측치와 시간 비용을 반환하는 Gym 스타일의 완전 프로그래밍 가능한 API 제공.
- **다차원 진단 평가지표(Multi-dimensional Metric Suite)**: 단순 성공률(Success Rate)뿐 아니라 누적 시간 비용(Time Cost), 경로 안정성(Stability), 행동 중복도(Redundancy), 안전 위반(Invalid Action Rate)을 종합 측정.
- **Neuro-Symbolic vs. LLM 에이전트 심층 비교**: 지식 그래프 기반 추론 엔진과 다수의 최신 LLM(GPT 계열, 오픈소스 모델)을 벤치마크에 올려 각 아키텍처의 구조적 강점과 실패 모드를 실증적으로 규명.

---

## 제안 방법과 주요 수식

### 1. 순차적 진단의 POMDP 정식화

순차적 진단 문제는 부분 관측 마르코프 결정 과정(Partially Observable Markov Decision Process, POMDP)으로 모델링됩니다.

$$\mathcal{M} = \langle \mathcal{S}, \mathcal{A}, \mathcal{T}, \mathcal{R}, \mathcal{O}, \Omega, \gamma \rangle$$

- $\mathcal{S}$: 시스템의 내부 상태 집합. 정상 상태 및 각 컴포넌트의 결함 모드 조합 $s = (m_1, m_2, \dots, m_N)$을 포함.
- $\mathcal{A}$: 에이전트가 취할 수 있는 행동 집합. 테스트 행동 $\mathcal{A}_{\text{test}}$, 교체/수리 행동 $\mathcal{A}_{\text{repair}}$, 진단 종료 선언 $a_{\text{stop}}$으로 구성됨:
  $$\mathcal{A} = \mathcal{A}_{\text{test}} \cup \mathcal{A}_{\text{repair}} \cup \{a_{\text{stop}}\}$$
- $\mathcal{O}$: 관측 집합. 센서 수치, 육안 검사 결과, 전기적 연속성 테스트 결과 등.
- $\Omega(o \mid s', a)$: 상태 $s'$에서 행동 $a$를 취했을 때 관측 $o$가 나타날 조건부 확률.
- $c(a)$: 행동 $a$를 수행하는 데 소요되는 운영 시간 비용(Operational Time Cost).

### 2. 신념 상태(Belief State) 갱신 및 정보 획득(Information Gain)

에이전트는 단계 $t$에서 관측 이력 $h_t = (a_1, o_1, \dots, a_{t-1}, o_{t-1})$을 바탕으로 시스템 고장 가설에 대한 신념 상태(Belief State) $b_t(s) = P(s_t = s \mid h_t)$를 유지합니다:

$$b_t(s') = \frac{\Omega(o_t \mid s', a_t) \sum_{s \in \mathcal{S}} \mathcal{T}(s' \mid s, a_t) b_{t-1}(s)}{P(o_t \mid b_{t-1}, a_t)}$$

테스트 행동 $a \in \mathcal{A}_{\text{test}}$의 가치는 엔트로피 감소량, 즉 기대 정보 획득량(Expected Information Gain)과 연관됩니다:

$$IG(a; b_t) = H(b_t) - \mathbb{E}_{o \sim P(o \mid b_t, a)} [H(b_{t+1})]$$

여기서 $H(b_t) = - \sum_{s \in \mathcal{S}} b_t(s) \log b_t(s)$는 고장 원인 공간에 대한 섀넌 엔트로피(Shannon Entropy)입니다. 최적의 진단 정책 $\pi^*$는 최소 누적 비용으로 진단 불확실성을 0으로 수렴시키는 정책입니다.

### 3. 진단 목적 함수 및 효율성 지표

에이전트의 전체 누적 비용 함수는 다음과 같이 정의됩니다:

$$J(\pi) = \mathbb{E} \left[ \sum_{t=1}^{T} c(a_t) + \lambda \cdot \mathbb{I}(h_T \neq s^*) \right]$$

- $T$: 진단 종료 시점 ($a_T = a_{\text{stop}}$).
- $c(a_t)$: 행동 $a_t$에 부과된 표준 작업 시간(Standard Labor/Test Time).
- $s^*$: 실제 발생한 근본 고장(Ground-Truth Fault).
- $h_T$: 에이전트가 최종 보고한 고장 원인 가설.
- $\lambda$: 오진에 대한 페널티 가중치 ($\lambda \gg \max c(a)$).

정규화된 진단 효율성(Diagnostic Efficiency, $\text{Eff}$)은 이상적인 최소 검사 경로 비용 $C^*(s^*)$ 대비 실제 소모 비용의 비율로 산출됩니다:

$$\text{Eff}(\pi) = \frac{C^*(s^*)}{\sum_{t=1}^{T} c(a_t)}$$

---

## 핵심 구조

아래 다이어그램은 벤치마크 환경과 진단 에이전트 간의 상호작용 아키텍처 및 평가 흐름을 나타냅니다.

![Benchmark Architecture Overview](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)

> *[구조 상세 설명]*  
> 벤치마크의 전체 아키텍처는 크게 세 가지 계층으로 분할됩니다:
> 1. **Engineered Systems & Simulation Layer**: 유압/공압 회로, 전력 분배망, 냉난방 공조(HVAC), 모터 구동계, 조립 로봇의 5가지 도메인 모델을 내장합니다. 상태 전이 엔진은 결정론적 고장 파급 모델과 확률적 노이즈를 결합하여 에이전트의 테스트 개입에 대해 정확한 관측 응답($o_t$)과 시간 비용($c_t$)을 반환합니다.
> 2. **Benchmark Interaction Interface (API)**: 에이전트는 표준화된 툴 호출(Tool Call) 형식(`query_sensor`, `perform_test`, `inspect_part`, `replace_component`, `submit_diagnosis`)을 통해 시뮬레이터와 통신합니다. 잘못된 인자 호출이나 비인가된 행동은 Invalid Action 필터에 의해 차단 및 기록됩니다.
> 3. **Agent Models under Evaluation**:  
>    - **Neuro-Symbolic Agent**: 온톨로지 지식 그래프(Knowledge Graph)를 기반으로 고장 전파 경로를 탐색하며 일관성 기반 진단(Consistency-based Diagnosis) 추론을 수행.
>    - **LLM Agent**: 시스템 개요와 매뉴얼 문맥을 프롬프트로 주입받고, ReAct(Reasoning + Acting) 패러다임을 통해 관측 결과를 해석하며 다음 테스트를 동적으로 계획.
> 4. **Evaluation Engine**: 수집된 진단 궤적(Trajectory) $\tau = (a_1, o_1, c_1, \dots, a_T, o_T, c_T)$을 바탕으로 Success Rate, Cost Normalized Efficiency, Path Redundancy, State Hallucination Rate를 자동 연산합니다.

---

## 실험 설정과 결과

### 실험 환경
- **대상 시스템 (5종)**: HVAC 시스템, 산업용 유압 프레스, 전기 자동차 파워트레인 충전부, 3축 서보 매니퓰레이터, 냉각 순환 공정.
- **시나리오**: 총 135개 (단일 고장 75개, 다중/연쇄 고장 40개, 간헐적/노이즈 고장 20개).
- **비교 대상 에이전트**:
  - *Neuro-Symbolic*: 도메인 온톨로지 + KG 순회 알고리즘 기반 에이전트.
  - *LLM-based*: GPT-4o, Claude 3.5 Sonnet, 오픈소스 LLaMA-3-70B-Instruct (Tool-use 프롬프트 구성).

### 주요 실험 결과 요약

| Agent 모델 | 진단 성공률 (SR, %) | 정규화 효율성 (Eff) | 무효 행동률 (Invalid, %) | 평균 진단 스텝 수 |
| :--- | :---: | :---: | :---: | :---: |
| **Neuro-Symbolic (KG)** | 84.4 | **0.78** | **0.0** | **4.2** |
| **GPT-4o (ReAct)** | **88.1** | 0.52 | 4.1 | 7.8 |
| **Claude 3.5 Sonnet** | 86.7 | 0.58 | 2.3 | 6.9 |
| **LLaMA-3-70B** | 62.2 | 0.34 | 12.8 | 11.4 |

### 심층 분석
- **성공률 vs. 비용 효율성 간의 상충(Trade-off)**:  
  최신 상용 LLM(GPT-4o, Claude 3.5 Sonnet)은 유연한 상식 추론과 매뉴얼 독해 능력을 기반으로 가장 높은 최종 성공률을 기록했습니다. 그러나 효율성(Eff) 지표에서는 Neuro-Symbolic 에이전트가 크게 앞섰습니다. LLM은 이미 이전 단계에서 획득한 정보를 확인하기 위해 유사 검사를 반복하거나, 시간 비용이 매우 큰 분해 점검을 조기에 호출하는 비효율적 경로 궤적을 보였습니다.
- **다중 고장 및 증상 모호성 취약점**:  
  단일 고장 시나리오에서는 모든 에이전트가 준수한 성능을 보였으나, 1차 고장이 2차 증상을 유발하는 연쇄 고장(Cascading Faults) 시나리오에서는 LLM의 성공률이 40%대로 급락했습니다. LLM은 최초로 발견된 결함 부품에 확증 편향(Confirmation Bias)을 보여 조기 진단 종료($a_{\text{stop}}$)를 선언하는 경향을 나타냈습니다.
- **Neuro-Symbolic의 폐쇄 루프 한계**:  
  지식 그래프 모델은 사전에 정의된 온톨로지 규칙 내에서는 불필요한 행동 없이 최단 경로를 도출했으나, 센서 노이즈가 주입되거나 규칙 외 예외적 증상이 나타날 경우 신념 갱신이 실패하여 교착 상태(Deadlock)에 빠졌습니다.

---

## 잘한 점

1. **현실 공학 유지보수의 핵심 동역학 반영**:  
   정적 분류 문제로 왜곡되어 있던 고장 진단을 행동에 따른 비용, 정보 상태 갱신, 검사의 물리적 제약이 존재하는 순차적 의사결정 프레임워크로 환원시켰습니다.
2. **엄밀한 다차원 메트릭 설계**:  
   단순 정확도에 가려지기 쉬운 '위험하거나 비용이 큰 검사 남발', '중복 검사', '환각에 의한 비존재 부품 지정'을 개별 정량화하여 산업용 에이전트 평가에 요구되는 실질적 기준을 제시했습니다.
3. **재현성과 확장성을 보장하는 시뮬레이션 구조**:  
   에이전트 프레임워크에 구애받지 않고 표준 API를 통해 연결 가능한 완전 자동화 환경을 오픈소스로 제공하여 후속 연구의 진입 장벽을 낮췄습니다.

---

## 한계와 의문점

1. **시뮬레이션 충실도(Fidelity)와 물리 시뮬레이션 간 간극**:  
   5개 시스템 모델은 이산적 결함 상태 및 1차 상미분 방정식(ODE) 수준의 간이 물리 모델을 채택하고 있어, 연속 시간 영역의 비선형 유체/열역학적 전이(Transients)를 완전히 모사하지는 못합니다.
2. **에이전트의 안전 제약(Safety Constraints) 패널티 미반영**:  
   진단 중 특정 고전압 라인을 전원 차단 없이 측정하는 등의 파괴적/위험 행동에 대해 치명적 실패(Catastrophic Failure)로 중단시키기보다는 시간 비용 페널티로만 처리한 점은 산업 안전 관점에서 다소 관대합니다.
3. **수동 주석 기반 시나리오의 확장 한계**:  
   135개 시나리오의 정밀도는 우수하나, 심층 강화학습(RL) 에이전트의 대규모 학습용 환경으로 사용하기에는 시나리오 다양성과 무한 생성 능력이 부족합니다.

---

## 실무 적용 가능성

- **산업용 지능형 현장 지원기(Copilot for Field Technicians)**:  
  공장 유지보수 기사가 태블릿을 통해 현재 증상을 입력하면, 최단 시간 내에 원인을 판별할 수 있는 다음 최적 점검 단계(Next Best Action)를 가이드하는 추천 엔진으로 직결될 수 있습니다.
- **Neuro-Symbolic 하이브리드 진단 에이전트 설계 기준**:  
  실험 결과가 시사하듯, 가설 제안은 LLM의 유연한 언어/상식 추론을 활용하고, 테스트 경로 계획 및 상태 일관성 검증은 KG 기반 기호 추론기에 위임하는 앙상블 아키텍처 구축의 필요성을 입증합니다.

---

## 관련 연구와 연결점

- **Model-Based Diagnosis (MBD)**: Reiter (1987), de Kleer & Williams (1987)의 일관성 기반 진단 이론을 현대 LLM 에이전트 평가 프레임워크와 결합함.
- **Interactive POMDP Benchmarks**: 강화학습 분야의 TextWorld, ALFWorld와 궤를 같이하나, 가상 가사 작업이 아닌 고정밀 엔지니어링 시스템의 인과 관계 검증에 집중함.
- **LLM Tool-Use & Planning**: ReAct(Yao et al., 2022), Toolformer(Schick et al., 2023) 계열의 도구 사용 에이전트가 엔지니어링 환경에서 겪는 비효율성(Over-probing) 문제를 정량화함.

---

## 원문 정보

- **Title**: An Interactive Simulation Benchmark for Sequential Diagnosis of Engineered Systems
- **Authors**: Francesco Compagno, Daira Pinto Prieto, Jan-Christoph Kalo, Paul Groth
- **Venue/Repository**: arXiv:2612.22815 [cs.AI] (Extended version of AAAI-27 submission)
- **Published**: December 2024 (v1)
- **URL**: [https://arxiv.org/abs/2612.22815](https://arxiv.org/abs/2612.22815)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.