---
title: "Interpretability (Propositional and Mechanistic) Needs Behavior"
description: "LLM 내부 표상 분석을 통한 신념·의도 등 명제적 태도 귀속이 지닌 검정 엄밀성 결여를 비판하고 행동 분석의 방법론적 우선성을 제안한 논문"
date: 2026-12-30 09:00:00 +0900
categories:
  - papers
  - interpretability
paper_authors:
  - Daniel C. Friedman
  - Eamon Duede
paper_url: "https://arxiv.org/pdf/2612.22864v1"
tags:
  - Mechanistic Interpretability
  - Propositional Attitudes
  - Severe Testing
  - Behavioral Analysis
  - Epistemology of AI
toc: true
mermaid: false
---

## 3줄 요약

1. 최근 기계론적 해석가능성(Mechanistic Interpretability) 연구가 LLM의 내부 활성화 벡터를 바탕으로 '신념(Belief)'이나 '의도(Intention)' 같은 명제적 태도를 귀속시키는 방식은 과학철학의 엄밀한 검정(Severe Testing) 기준을 충족하지 못함을 지적합니다.
2. 내부 표상만을 분리해 분석하는 프로빙 기법은 '진정한 신념'과 '단순 수용(Acceptance)', '학습된 통계적 성향' 같은 대립 가설(Rival Hypotheses)을 분별하지 못하는 심각한 한계를 가집니다.
3. 뇌과학 분야의 기념비적 비판("Neuroscience Needs Behavior")을 계승하여, 행동을 체계적으로 섭동·관찰하는 **생태학적으로 민감한 행동 분석(ESBA)**이 기계론적 분석보다 선행되어 가설을 제약해야 함을 역설합니다.

---

## 논문이 해결하는 문제

대규모 언어 모델(LLM)이 복잡한 추론 과제를 수행함에 따라, 해석가능성 연구자들은 모델 내부의 선형 프로브(Linear Probes), 희소 오토인코더(SAE), 활성화 패칭(Activation Patching)을 활용해 "모델이 참/거짓을 '믿는' 내부 표상을 유지하는가?", "목표를 향한 '의도'를 지니는가?"와 같은 심리철학적·인지적 질문(Propositional Attitudes)을 탐구하고 있습니다. 

그러나 이 논문은 현재 행해지는 내부 표상 분석 기반의 심리적 속성 귀속(Attitude Attribution)이 **철학적·통계학적으로 유효하지 않은 검정(Insevere Test)**에 기대고 있다는 문제를 제기합니다. 내부 기제를 관찰하는 것만으로는 해당 벡터나 서킷이 고차원적 인지 상태(신념, 욕망, 계획)를 대변하는지, 아니면 언어적 맥락에 따른 조건부 시뮬레이션에 불과한지 판별할 수 없습니다.

---

## 기존 방법의 한계

기존 기계론적 해석 기법(예: Truth Probe, 선형 방향 벡터 추출, 내부 상태 개입)은 다음과 같은 본질적 결함을 내포합니다:

1. **대립 가설 기각 실패 (Failure to Rule Out Rival Hypotheses)**:
   - 인지철학에서 '신념(Belief)'은 주체가 참이라고 여겨 행동의 기본 전제로 삼는 상태인 반면, '수용(Acceptance)'은 특정 목적(예: 논쟁, 가정, 소설 작성)을 위해 참으로 전제하는 행위입니다.
   - 단일 컨텍스트에서 추출한 진실 방향(Truth direction) 프로브는 모델이 실제로 해당 명제를 '믿는' 것인지, 맥락상 '수용'한 것인지 구별하지 못합니다.
2. **생태학적 맥락(Ecological Context)의 부재**:
   - 내부 표현을 자연스러운 배치 환경(배포 환경, 목표 지향적 다중 턴 상호작용 등)과 분리하여 측정함으로써, 실제 에이전트의 선택 및 행동 유발 과정과의 인과적 연계성을 상실합니다.
3. **기계론적 환원주의의 오류 (Krakauer et al.의 오류 재현)**:
   - 신경과학에서 뉴런의 발화 패턴만으로 동물 행동의 목적과 알고리즘을 역공학할 수 없었듯, 가중치와 활성화 값의 기하학적 구조만으로는 거시적 시스템의 인지적 성격을 규정할 수 없습니다.

---

## 핵심 기여

1. **엄밀 검정(Severe Testing) 프레임워크의 도입**:
   - 데보라 마요(Deborah Mayo)의 과학철학적 오류 통계 이론을 적용하여, 현재의 기계론적 프로빙 연구들이 거짓 양성(False Positive) 가능성을 배제하지 못하는 구조적 원인을 정형화했습니다.
2. **ESBA (Ecologically Sensitive Behavioral Analysis) 제안**:
   - 모델의 인지적 상태를 주장하기 위해서는 먼저 모델이 동작하는 생태학적 맥락(목적, 보상 구조, 적대적 개입, 반사실적 시나리오) 전반에서 행동적 일관성을 입증해야 한다는 방법론적 규칙을 수립했습니다.
3. **해석 방법론 간의 위계 재정립 (Behavior as Prior and Constraining)**:
   - 기계론적 도구를 폐기하자는 제거주의(Eliminativism)가 아니라, **행동 분석이 거시적 가설 공간을 좁히고 규율(Discipline)**한 뒤, 기계론적 도구가 미시적 구현 메커니즘을 테스트해야 한다는 상호보완적 파이프라인을 제시했습니다.

---

## 제안 방법과 주요 수식

논문은 마요(Mayo)의 엄밀 검정(Severe Testing) 개념을 기계론적 프로빙의 한계를 수학적·논리적으로 규명하는 데 적용합니다.

### 1. 엄밀 검정(Severity)의 정의

가설 $H$(예: "모델 $M$은 명제 $P$에 대한 진정한 신념(Belief) 표상을 갖는다")와 대립 가설 $H_{\text{rival}}$(예: "모델 $M$은 문맥적 표면 패턴에 따른 단순 수용(Acceptance)을 수행한다")이 존재할 때, 검정 절차 $T$가 결과 $e$를 산출했다고 가정합니다.

검정 $T$가 $H$에 대해 엄밀(Severe)하기 위한 필요충분조건은 다음의 두 조건이 성립하는 것입니다:

$$P(\text{Pass}(T) \mid H) \approx 1$$

$$P(\text{Pass}(T) \mid \neg H) = P(\text{Pass}(T) \mid H_{\text{rival}}) \le \alpha \quad (\alpha \to 0)$$

- $\text{Pass}(T)$: 특정 활성화 벡터가 진실/거짓 라벨을 높은 정확도로 선형 분리하는 사건.
- $H$: 귀속하고자 하는 고수준 인지 상태(신념, 진정한 의도).
- $H_{\text{rival}}$: 낮은 수준의 기만적 휴리스틱, 단순 맥락 수용, 특정 토큰 통계 편향.

### 2. 현행 기계론적 프로빙의 엄밀성 붕괴

현행 프로빙 연구는 내부 잔차 스트림(Residual Stream) $x \in \mathbb{R}^d$에서 선형 분리 벡터 $w \in \mathbb{R}^d$를 찾아내는 방식으로 수행됩니다:

$$\hat{y} = \sigma(w^T x + b)$$

이때 프로브가 참/거짓 분류에 성공($\hat{y} = y$)하더라도, 이는 $H$뿐 아니라 $H_{\text{rival}}$ 하에서도 완전히 동일한 확률로 관측됩니다:

$$P(\text{Pass}(T) \mid H_{\text{belief}}) \approx P(\text{Pass}(T) \mid H_{\text{acceptance}}) \approx 1$$

따라서 오류 배제 확률인 엄밀도(Severity) $S$는 0에 수렴합니다:

$$S(T, H, e) = 1 - P(\text{Pass}(T) \mid H_{\text{rival}}) \approx 0$$

결과적으로 현재의 프로빙 테스트 $T$는 가설 $H$를 지지하는 유의미한 증거력을 상실합니다.

### 3. ESBA (생태학적으로 민감한 행동 분석) 정식화

ESBA는 모델 $M$이 배치되는 맥락 공간 $\mathcal{C}$을 체계적으로 섭동(Perturbation)하여 생성되는 행동 출력 $Y$의 분포 변화를 분석합니다:

$$Y = f_M(X; c), \quad c \in \mathcal{C}$$

여기서 맥락 $c$는 프롬프트 엔지니어링 수준을 넘어, 보상 체계, 대화자의 신뢰도, 반사실적 전제 조건, 장기적 목표 설정 등을 포함합니다.

행동 공간에서 $H$와 $H_{\text{rival}}$이 분리되는 테스트셋을 먼저 구성해야만 엄밀성을 복원할 수 있습니다:

$$\exists \, c_i, c_j \in \mathcal{C} \quad \text{s.t.} \quad P(Y \mid H, c_i, c_j) \ne P(Y \mid H_{\text{rival}}, c_i, c_j)$$

---

## 핵심 구조

논문이 제시하는 프레임워크는 내부 기제 중심의 단방향 연구 방식에서 벗어나, 행동 관찰을 통한 가설 제약이 선행되는 피드백 루프 구조를 띱니다.

![Core Architecture Placeholder](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)

> **[리뷰어 확인 노트: 아키텍처 다이어그램 상세 설명]**  
> 상기 이미지는 자동 수집된 메타데이터 플레이스홀더(arXiv 로고)입니다. 논문 본문에서 제시하는 핵심 개념적 파이프라인(Conceptual Workflow)은 다음과 같은 3단계 계층 구조로 시각화됩니다:
>
> 1. **Ecological Behavioral Probing (상위 계층)**:
>    - 모델을 다양한 맥락 공간 $\mathcal{C} = \{c_{\text{standard}}, c_{\text{incentivized}}, c_{\text{counterfactual}}\}$에 노출시킵니다.
>    - 관찰된 행동 시퀀스 $Y_{1:T}$로부터 모델이 단순 모방 중인지(Acceptance), 일관된 기능적 신념(Belief)에 기반해 의사결정을 내리는지 구별하는 행동적 경계 조건(Behavioral Bounds)을 설정합니다.
> 2. **Hypothesis Constraining & Formulation (중간 계층)**:
>    - 행동 데이터가 대립 가설($H_{\text{rival}}$)을 배제한 상태에서만 비로소 기계론적 검증 대상이 되는 '진정한 심리적 상태 가설 $H$'를 정밀하게 정의합니다.
> 3. **Targeted Mechanistic Interventions (하위 계층)**:
>    - 정의된 가설 $H$를 타깃으로 하여 활성화 패칭(Activation Patching), 선형 프로브, 회로 제거(Circuit Ablation)를 수행합니다.
>    - 내부 메커니즘 개입의 결과가 다시 상위 생태학적 행동의 예측 가능한 변화로 이어지는지(Behavioral Readout) 닫힌 루프(Closed-loop)를 완성합니다.

---

## 실험 설정과 결과

이 논문은 순수 실증 실험(Empirical Benchmark) 논문이 아닌 방법론적·인식론적 비판 논문으로, 최근 발표된 대표적 기계론적 해석가능성 연구들을 주요 사례(Case Studies)로 채택하여 비판적으로 분석합니다.

### 1. 진실 표상 프로브(Truth Probes) 사례 분석
- **대상 연구**: Azaria & Mitchell (2023), Marks & Tegmark (2023) 등의 "The Geometry of Truth" 연구.
- **분석 내용**:
  - 연구진들은 LLM의 잔차 스트림에서 선형 분리 초평면(Hyperplane)을 찾아내고 이를 "모델의 진실 벡터(Truth Vector)"로 명명했습니다.
  - **ESBA 관점의 반박**: 프로브가 찾아낸 방향은 사실 '학습 코퍼스에서 참으로 라벨링될 가능성' 또는 '문맥적 일관성(Coherence)' 벡터일 뿐입니다. 모델에게 거짓말을 하도록 유도하거나(Lying context), 페르소나를 부여했을 때 해당 벡터가 어떻게 변하는지 거시적 행동 수준에서 제어하지 않은 채 추출되었으므로, 모델이 그 명제를 참으로 '믿고 있는지'는 증명되지 않습니다.

### 2. 의도 및 목표 지향성(Intention & Goal-directedness) 사례 분석
- **대상 연구**: 미로 찾기, Othello-GPT, 에이전트 서브골(Sub-goal) 활성화 패칭 연구.
- **분석 내용**:
  - 특정 레이어의 회로를 절제(Ablation)했을 때 서브골 달성이 실패한다는 사실로부터 "해당 회로가 모델의 의도(Intention)를 표상한다"고 결론짓습니다.
  - **ESBA 관점의 반박**: 이는 인과적 개입을 거쳤으나 여전히 'Plan B 수립 실패(단순 오류 전파)'와 '실제 의도의 상실(Commitment-failure)'을 구분하지 못합니다. 행동 수준에서 대안 경로를 탐색하는 생태학적 과제를 제시하지 않는 한, 내부 회로의 기능적 역할을 '의도'로 격상시키는 것은 과잉 해석입니다.

---

## 잘한 점

1. **기계론적 해석가능성 분야의 철학적 취약점에 대한 날카로운 일침**:
   - 수학적·공학적 기법의 정교함(예: SAE, 거대 회로 추출)에 매몰되어 정작 측정 대상의 개념적 타당성(Construct Validity)을 간과하던 해석 연구 커뮤니티에 강력한 경종을 울립니다.
2. **신경과학의 역사적 전철을 통한 설득력 있는 유추**:
   - 뇌의 단일 뉴런 기록(Single-unit recording)만으로 고위 인지 기능을 설명할 수 없었던 신경과학의 시행착오(Krakauer et al., 2017)를 LLM 연구에 적절하게 접목하여 논증의 설득력을 극대화했습니다.
3. **건설적인 대안(ESBA) 제시**:
   - 기계론적 기법을 전면 부정하는 회의론에 빠지지 않고, 행동 실험이 기계론적 연구의 선행 가이드라인이 되어야 한다는 실천적 협업 방식을 구체화했습니다.

---

## 한계와 의문점

1. **구체적인 정량적 벤치마크 부재**:
   - 방법론적 프레임워크를 제안했으나, 실제 특정 LLM 모델을 대상으로 ESBA 파이프라인을 완전히 적용하여 기존 프로빙의 오류를 정량적으로 뒤집은 실증 코드나 벤치마크 결과가 부족합니다.
2. **'행동(Behavior)'의 정의 모호성**:
   - LLM에서 행동은 결국 토큰 시퀀스 생성($P(w_t \mid w_{<t})$)입니다. 신체(Embodiment)가 없는 순수 언어 모델 환경에서 어디까지를 '단순 텍스트 생성'으로 보고 어디부터를 '생태학적 행동'으로 규정할 것인가에 대한 조작적 정의(Operational Definition)가 여전히 까다롭습니다.
3. **실험 비용 및 조합 폭발**:
   - 생태학적 맥락 공간 $\mathcal{C}$를 엄밀 검정 수준으로 확장할 경우, 프롬프트 및 환경 시뮬레이션의 경우의 수가 기하급수적으로 증가하여 실무적으로 완벽한 테스트를 수행하기 어렵습니다.

---

## 실무 적용 가능성

1. **AI Safety 및 기만(Deception) 평가 프레임워크 개선**:
   - 모델의 내부 잠재 벡터만 보고 "기만 의도가 없다"고 단정하는 안전성 평가의 위험성을 방지합니다. 배포 전 적대적·생태학적 롤플레잉 환경에서 행동적 불일치를 먼저 도출하는 레드팀(Red-teaming) 프로토콜로 직접 활용될 수 있습니다.
2. **해석가능성(Interpretability) 연구 파이프라인 개편**:
   - 프로브 훈련 전, 모델이 해당 개념을 기능적으로 구별해 행동하는지 확인하는 Behavioral Sanity Check 단계를 표준 절차로 도입할 수 있습니다.

---

## 관련 연구와 연결점

- **Krakauer et al. (2017)**: *"Neuroscience Needs Behavior: Correcting a Reductionist Bias"* – 본 논문의 핵심 모티브가 된 신경과학 비판 논문.
- **Deborah Mayo (1996, 2018)**: *Error and the Growth of Experimental Knowledge* – 엄밀 검정(Severe Testing) 프레임워크의 기초.
- **Marks & Tegmark (2023)**: *"The Geometry of Truth"* – 본 논문에서 대표적인 비판 사례로 다룬 선형 표현 연구.
- **L. Jonathan Cohen (1992)**: *An Essay on Belief and Acceptance* – 신념과 수용의 철학적 이분법 제공.

---

## 원문 정보

- **Title**: Interpretability (Propositional and Mechanistic) Needs Behavior
- **Authors**: Daniel C. Friedman, Eamon Duede
- **Venue/Repository**: Accepted at the Forty-First AAAI Conference on Artificial Intelligence (AAAI), main track
- **Published**: 2026 (arXiv:2612.22864v1)
- **URL**: [https://arxiv.org/pdf/2612.22864v1](https://arxiv.org/pdf/2612.22864v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.