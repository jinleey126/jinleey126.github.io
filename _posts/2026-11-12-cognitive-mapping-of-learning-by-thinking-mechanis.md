---
title: "Cognitive Mapping of Learning by Thinking Mechanisms in Large Language Models"
description: "인간의 사고를 통한 학습(Learning by Thinking) 메커니즘을 대형 언어 모델의 계산 과정과 매핑하고, 인지 과학적 4대 구조적 비대칭과 붕괴 한계를 분석한 이론적 연구"
date: 2024-11-25 09:00:00 +0900
categories:
  - Paper Reviews
  - llm-theory
paper_authors:
  - Dong Han
  - Jin Zhang
  - Kunyue Yang
paper_url: "https://arxiv.org/abs/2611.14382"
tags:
  - Paper Review
  - LLM
  - Cognitive Science
  - Reasoning
  - Learning by Thinking
toc: true
mermaid: false
---

## 3줄 요약

1. 외부 데이터 없이 내부적 추론, 설명, 시뮬레이션만으로 새로운 통찰을 획득하는 인간의 ‘사고를 통한 학습(Learning by Thinking, LbT)’을 대형 언어 모델(LLM)의 계산적 기법들과 대응시키는 인지 프레임워크를 제안합니다.
2. Chain-of-Thought, Self-Reflection, Tree-of-Thoughts, Self-Instruct 등 대표적인 기법들이 LbT의 네 가지 인지 메커니즘(반성적 추론, 합성 기억 형성, 내부 시뮬레이션, 개념적 자기 조직화)을 어떻게 기능적으로 모사하는지 규명합니다.
3. LLM과 인간 인지 구조 간의 네 가지 구조적 비대칭성(생성자와 감시자의 동일성, 접지 없는 폐루프 학습, 기호적 시뮬레이션 한계, 추론 비용)으로 인해 발생하는 환각 확산, 모델 붕괴, 개념 표류의 본질적 원인을 제시합니다.

## 논문이 해결하는 문제

대형 언어 모델(LLM)은 추가적인 외부 데이터 수집이나 지도 라벨링 없이도 Chain-of-Thought(CoT), Self-Consistency, Self-Reflection, Tree-of-Thoughts(ToT), Self-Instruct, STaR(Self-Taught Reasoner) 등의 추론 및 합성 데이터 생성 기법을 통해 특정 문제 해결 성능을 비약적으로 끌어올릴 수 있음을 입증해 왔습니다.

그러나 이러한 현상이 왜 발생하는지, 인간 인지 과학에서 정의하는 **사고를 통한 학습(Learning by Thinking, LbT)**—즉, 새로운 감각적 경험 없이 내적 설명(Explanation)과 유추(Analogy), 반성(Reflection)을 통해 지식을 재구성하는 과정—과 계산적으로 어떻게 대응되는지에 대한 체계적인 설명 체계가 부재했습니다. 

더불어, 이러한 "스스로 생각하여 개선하는" 프로세스가 특정 조건에서는 성능 향상을 보이지만, 왜 반복 적용 시 환각 확산(Hallucination Diffusion), 모델 붕괴(Model Collapse), 개념 표류(Concept Drift)와 같은 치명적인 질적 저하를 일으키는지에 대한 이론적 설명이 파편화되어 있었습니다. 본 논문은 이 인지적 기제와 실패 양상을 포괄하는 통일된 이론적 프레임워크를 정립하는 문제를 해결하고자 합니다.

## 기존 방법의 한계

기존 LLM 연구는 LbT 관련 방법론들을 단편적인 엔지니어링 기법(Prompting, Synthetic Data Pipeline, Rejection Sampling 등)으로 취급해 왔습니다.

1. **지식 지속성(Durability)의 혼동**:
   Inference-time(추론 시점)에 Context Window 내에서 활성화되는 일시적 계산(예: CoT, ToT)과 파라미터 업데이트를 통해 영구적으로 동화되는 학습(예: Self-Instruct, STaR) 간의 본질적 차이를 분리하여 분석하지 못했습니다.
2. **폐루프(Closed-loop) 훈련의 붕괴 분석 결여**:
   모델 자체의 출력으로 모델을 재학습시키는 과정에서 발생하는 정보 엔트로피 감소 및 왜곡 현상을 단순한 "데이터 품질 저하" 수준으로만 치부하며, 인간 인지에서의 반성(Self-Correction)과 LLM의 자기 평가(Self-Evaluation) 사이의 결정적 차이를 간과했습니다.
3. **인지적 접지(Grounding) 부재**:
   인간은 신체화된(Embodied) 감각 운동적 접지와 물리적 환경 피드백을 통해 내부 시뮬레이션의 오류를 검증하지만, 순수 기호적(Symbolic) 공간에서만 작동하는 LLM의 내부 시뮬레이션이 가지는 구조적 취약성을 형식화하지 못했습니다.

## 핵심 기여

1. **인지적 LbT 프레임워크(Cognitive LbT Framework) 제안**:
   인간 인지 과학의 4대 LbT 메커니즘을 LLM의 주요 계산 기법과 직접 매핑:
   * **반성적 추론 (Reflective Reasoning)** $\leftrightarrow$ CoT, Self-Reflection, Reflexion
   * **합성 기억 형성 (Synthetic Memory Formation)** $\leftrightarrow$ Self-Instruct, STaR, Synthetic Data Fine-tuning
   * **내부 시뮬레이션 (Internal Simulation)** $\leftrightarrow$ Tree-of-Thoughts, Monte Carlo Lookahead
   * **개념적 자기 조직화 (Conceptual Self-Organization)** $\leftrightarrow$ Self-Distillation, 비지도/자기 지도 정렬(Self-Alignment)
2. **4대 구조적 비대칭(Structural Asymmetries) 규명**:
   인간 인지와 LLM 간의 근본적인 계산 구조 차이 4가지를 도출하여 모델 붕괴 및 환각 확산의 근본 원인을 설명:
   * 생성자(Generator)와 감시자(Monitor)의 기능적 동일성
   * 물리적/외부적 접지(Grounding)가 결여된 폐쇄 루프
   * 감각 운동적(Sensorimotor) 기반이 없는 순수 기호적 시뮬레이션
   * 인간의 직관(System 1) 대비 극단적으로 높은 추론 시점의 토큰 계산 비용
3. **검증 가능한 명제(Testable Propositions) 수립**:
   LLM 기반 LbT가 성공하는 경계 조건(성공 명제)과 실패할 수밖에 없는 경계 조건(실패 명제)을 수학적·이론적으로 명문화하여 자율 학습 시스템 설계를 위한 지침을 제공합니다.

## 제안 방법과 주요 수식

논문은 LLM의 LbT 과정을 정적 파라미터 기반 생성과 구별하여, **추론 시점의 연산적 확장** 및 **자가 생성 루프를 통한 파라미터 적응**의 두 가지 축으로 수식화합니다.

```
+------------------------------------------------------------------------+
|                      Cognitive LbT Framework                           |
+------------------------------------------------------------------------+
|  [Reflective Reasoning]        <---> CoT, Self-Reflection, Reflexion   |
|  [Synthetic Memory Formation]  <---> Self-Instruct, STaR               |
|  [Internal Simulation]         <---> Tree-of-Thoughts, Lookahead       |
|  [Conceptual Self-Organization]<---> Self-Distillation, Self-Alignment |
+------------------------------------------------------------------------+
                                    |
          +-------------------------+-------------------------+
          v                                                   v
[Success Modes: Boundary Conditions]          [Failure Modes: Structural Asymmetries]
- Task Verification Feasibility (Verifier > Gen) - Generator-Monitor Identity (Self-Evaluation Bias)
- Sufficient Base Entropy / Diversity         - Ungrounded Closed-Loop (Model Collapse)
- Explicit Symbolic Search Bounds              - Pure Symbolic Simulation (Lack of Embodiment)
                                              - High Inference-time Compute Scaling Limits
```

### 1. 반성적 추론과 자기 일관성의 형식화 (Reflective Reasoning & Self-Consistency)

표준 자기회귀 언어 모델의 디코딩이 입력 $x$에 대해 다음 조건부 확률을 극대화하는 과정이라면:

$$y^* = \arg\max_y P_\theta(y \mid x)$$

반성적 추론(Reflective Reasoning) 기법(CoT, ToT 등)은 잠재 추론 경로(Latent Thought/Rationale) $z$를 명시적 토큰 시퀀스로 인스턴스화하여 추론 공간을 확장합니다. Self-Consistency 메커니즘은 생성된 $K$개의 서로 다른 추론 경로 $\{z^{(1)}, z^{(2)}, \dots, z^{(K)}\}$에 대한 marginalization을 근사합니다:

$$P_\theta(y \mid x) = \sum_{z} P_\theta(y \mid x, z) P_\theta(z \mid x) \approx \frac{1}{K} \sum_{k=1}^K P_\theta(y \mid x, z^{(k)})$$

최종 해답 $y^*$는 다수결(Majority Voting) 또는 앙상블 합의를 통해 도출됩니다:

$$y^* = \arg\max_{y \in \mathcal{Y}} \sum_{k=1}^K \mathbb{I}\left(\arg\max_{y'} P_\theta(y' \mid x, z^{(k)}) = y\right)$$

* $x$: 원본 태스크 프롬프트
* $z^{(k)}$: $k$번째 샘플링된 잠재 사고 연쇄(Chain of Thought)
* $\mathbb{I}(\cdot)$: 지시 함수(Indicator Function)

이 과정은 인간의 인지적 반성 과정에서 직관적 반응(System 1)을 억제하고 중간 추론 단계를 외부화하여 작업 기억(Working Memory)을 확장하는 현상과 일치합니다.

### 2. 합성 기억 형성과 파라미터 동화 (Synthetic Memory Formation & Parameter Adaptation)

STaR(Self-Taught Reasoner) 및 Self-Instruct와 같은 기법은 추론 시점의 연산을 영구적인 모델 파라미터 $\theta$로 압축(Amortization)합니다. 검증 함수 $V(x, y) \in \{0, 1\}$(정답 일치 여부 또는 휴리스틱 평가기)가 주어졌을 때, 파라미터 갱신 목적함수는 다음과 같이 정식화됩니다:

$$\mathcal{L}_{\text{LbT}}(\theta) = - \mathbb{E}_{x \sim \mathcal{D}, z, y \sim P_{\theta_{\text{old}}}(\cdot \mid x)} \left[ V(x, y) \log P_\theta(y, z \mid x) \right]$$

* $\mathcal{D}$: 초기 프롬프트/시드 태스크 분포
* $P_{\theta_{\text{old}}}$: 자가 생성에 사용된 이전 체크포인트 모델
* $V(x, y)$: 검증기(Verifier)의 보상 함수. $V(x, y) = 1$인 성공적인 추론 궤적(Rationale) $(z, y)$만이 모델의 지도 미세조정(SFT) 손실 함수에 반영됩니다.

이 메커니즘은 인간 인지에서 일화적 사건(Episodic Event)이 반복적 반추와 수면 중 재활성화를 거쳐 의미 기억(Semantic Memory)으로 강화되는 응고(Consolidation) 과정의 계산적 모사로 해석됩니다.

### 3. 폐루프 모델 붕괴의 정보이론적 모델링 (Closed-Loop Model Collapse)

외부 접지 없는 자가 생성 데이터로만 반복 학습할 때($\theta_0 \to \mathcal{D}_1 \to \theta_1 \to \mathcal{D}_2 \dots$), 실제 데이터 분포 $P^*$와 생성 분포 $Q_{\theta_t}$ 간의 발산은 정보 엔트로피 손실을 유발합니다. 연속적인 반복 세대 $t$에서 쿨백-라이블러 발산(Kullback-Leibler Divergence)은 다음과 같이 누적됩니다:

$$D_{\mathrm{KL}}\left(P^* \parallel Q_{\theta_t}\right) = D_{\mathrm{KL}}\left(P^* \parallel Q_{\theta_{t-1}}\right) + \mathbb{E}_{P^*}\left[ \log \frac{Q_{\theta_{t-1}}(x)}{Q_{\theta_t}(x)} \right]$$

외부 접지가 없는 조건($V(x, y)$가 불완전하거나 $V \equiv 1$)에서 분산 $\sigma^2$은 매 세대 축소되며, 지지 집합(Support Set)의 꼬리 부분(Tail distribution)이 소실됩니다:

$$\operatorname{supp}(Q_{\theta_t}) \subset \operatorname{supp}(Q_{\theta_{t-1}}) \subset \dots \subset \operatorname{supp}(P^*)$$

이는 다양성 상실과 함께 잘못된 추론 패턴이 강화되는 **환각 확산(Hallucination Diffusion)**의 수학적 근거가 됩니다.

## 핵심 구조

```markdown
INSERT_FIGURE_IMAGE_HERE
```

*Figure 1: Conceptual mapping of the Cognitive Learning by Thinking (LbT) Framework in LLMs.* (캡처 필요: 논문의 메인 아키텍처 다이어그램인 Figure 1)

**다이어그램 상세 구조 및 시각적 해설 (300자 이상):**
논문의 Figure 1은 인간 인지 아키텍처와 대형 언어 모델의 계산 메커니즘 간의 1:1 대응 및 피드백 루프를 시각화한 종합 모식도입니다. 
다이어그램의 상단 영역에는 인지 심리학 기반의 4대 LbT 메커니즘이 배치되어 있습니다. (1) 상위 인지적 모니터링을 나타내는 **Reflective Reasoning**, (2) 작업 기억에서 장기 기억으로의 전환을 의미하는 **Synthetic Memory Formation**, (3) 멘탈 모델 기반 미래 예측을 담당하는 **Internal Simulation**, (4) 스키마 재구성을 설명하는 **Conceptual Self-Organization**이 순환형 블록으로 묘사됩니다. 

하단 영역에는 이에 대응하는 LLM의 구체적 알고리즘이 병렬로 배치되어 있습니다:
- Reflective Reasoning 블록은 CoT 프롬프팅 및 Reflexion의 피드백 화살표와 연결됩니다.
- Synthetic Memory Formation은 Self-Instruct 파이프라인(Seed Task $\to$ Instruction Generation $\to$ Filtering $\to$ SFT)과 STaR의 Rejection Filtering 루프로 사상됩니다.
- Internal Simulation은 상태 공간 트리 탐색인 Tree-of-Thoughts(ToT)와 Lookahead 롤아웃으로 표현됩니다.
- Conceptual Self-Organization은 DPO(Direct Preference Optimization) 및 자가 증류(Self-Distillation) 과정으로 매핑됩니다.

중앙에는 이 둘을 매개하는 **추론 시점 연산(Inference-time Scaling)**과 **가중치 적응(Weight Updating)**의 이중 층위(Dual-Layer) 구조가 화살표로 강조되어 있습니다. 마지막으로 우측 패널에는 4대 구조적 비대칭(생성자-감시자 일치, 비접지 폐루프, 기호적 한계, 추론 비용)이 빨간색 경고 노드로 표시되어, 피드백 루프가 닫힐 때 발생하는 환각 확산과 모델 붕괴의 진입 지점을 명확히 짚어냅니다.

## 실험 설정과 결과

본 논문은 순수 이론 및 메타 분석 연구로서 자체 벤치마크 훈련 외에 기존 문헌의 정량적 실험 결과를 Cognitive LbT 관점에서 재해석하고 체계화했습니다.

### 주요 분석 데이터셋 및 벤치마크
* **명령 추종 및 일반 역량**: Super-NaturalInstructions, AlpacaEval
* **다단계 수학/기호 추론**: GSM8K, MATH, StrategyQA, SVAMP

### 인용된 주요 실증적 성능 결과

| LbT 인지 메커니즘 범주 | 대표 방법론 | 기준 모델 대비 개선 폭 (인용 수치) | 주요 성공 조건 / 관찰 현상 |
| :--- | :--- | :--- | :--- |
| **Synthetic Memory Formation** | Self-Instruct (Wang et al., 2023) | Super-NaturalInstructions **+33%p** 절대 성능 향상 | 175개 시드 태스크에서 52,000개 명령 생성 후 미세조정 (인간 라벨링 없음) |
| **Reflective Reasoning** | STaR (Zelikman et al., 2022) | GSM8K 정확도 **+10~15%p** (초기 모델 대비) | 정답 기반 Rationales 필터링(Verification Grounding) 존재 시 지속적 개선 |
| **Internal Simulation** | Tree-of-Thoughts (Yao et al., 2023) | Game of 24 성공률: IO(7.3%) $\to$ CoT(4.0%) $\to$ **ToT(74.0%)** | 명시적 상태 평가 및 백트래킹 탐색 공간 확보 |
| **Reflective Reasoning** | Self-Consistency (Wang et al., 2022) | 다양한 추론 벤치마크 평균 **+6~12%p** 향상 | 다수결 투표를 통한 잠재 추론 경로 주변화(Marginalization) |

### 실패 양상 분석 결과
* **자가 검증의 한계(Self-Correction Failure)**: 외부 검증기(Ground Truth Checker 또는 엄격한 린터)가 없는 순수 내적 자가 반성(Self-Reflection) 프롬프팅 환경에서는 오류가 교정되기보다 오류를 합리화하는 경향이 발생(Huang et al., 2023 등의 결과 인용).
* **모델 붕괴 현상**: 합성 데이터만을 사용하여 재귀적으로 세대를 거듭 학습시킬 경우(Self-Training without Grounding), 불과 3~5세대 이내에 출력 엔트로피가 급감하며 텍스트 다양성이 파괴되는 현상을 이론적으로 정합화함.

## 잘한 점

1. **학제 간 엄밀한 개념 정립**:
   컴퓨터 과학의 프롬프팅/미세조정 트릭으로 흩어져 있던 연구들을 인지 심리학의 LbT 프레임워크로 일관되게 구조화하여, 모델의 ‘추론’ 행동을 보다 본질적인 계산적 관점에서 조망할 수 있는 분석 틀을 마련했습니다.
2. **지속적 학습과 추론 시점 확장의 명확한 분리**:
   Context Window 내부의 일시적 활성화(In-Context Reasoning)와 가중치 갱신(Weight Update)을 통한 지식 축적을 명확히 구분하여, 추론 시점의 스케일링이 왜 파라미터 수준의 ‘영구적 학습’으로 직결되지 않는지 명쾌하게 설명했습니다.
3. **구조적 비대칭성에 기반한 한계 진단**:
   단순히 "데이터가 부족하다"거나 "모델이 작아서 그렇다"는 식의 통상적 진단을 넘어, LLM 내부에서 생성자와 감시자가 동일 가중치(동일 사전확률 분포)를 공유한다는 점이 자가 평가의 치명적 결함(Self-Evaluation Bias)을 낳는다는 구조적 원인을 날카롭게 지적했습니다.

## 한계와 의문점

1. **신규 실험 데이터의 부재**:
   본 연구는 기존에 발표된 문헌들의 결과를 종합하고 이론화한 서베이/이론적 프레임워크 성격을 띠고 있어, 제안된 4대 비대칭 모델을 직접 검증하기 위해 통제된 환경에서 설계된 새로운 대규모 실험(Ablation Study)이 수반되지 않았습니다.
2. **수학적 경계 조건의 정량화 부족**:
   "어느 정도의 외부 검증(Grounding) 비율이 주어져야 모델 붕괴를 완전히 방지할 수 있는가?"에 대한 정보이론적 임계값(Threshold)을 해석적 방정식(Closed-form)으로 완전히 유도하지는 못했습니다.
3. **OpenAI o1 등 최신 추론형 모델과의 비교 분석 한계**:
   Inference-time compute scaling을 극한으로 끌어올린 최근의 대규모 강화학습 모델(RL with Process-Reward Models)의 내부 메커니즘을 완전히 반영한 심층 실증 분석이 추가될 필요가 있습니다.

## 실무 적용 가능성

1. **합성 데이터 파이프라인 아키텍처 설계 지침**:
   Self-Instruct나 Distillation 파이프라인을 구축할 때, 모델 자체의 평가(LLM-as-a-judge)에만 의존할 경우 반드시 발생할 수밖에 없는 '개념 표류'와 '다양성 붕괴'를 방지하기 위해, 외부 Symbolic Verifier(코드 실행기, 수학 엔진, 지식 베이스 검색)를 결합하는 하이브리드 검증 루프 설계가 필수적임을 시사합니다.
2. **Agentic Workflow 최적화**:
   Self-Reflection 에이전트를 설계할 때 단일 모델에게 "스스로 반성하라"고 지시하는 구조는 생성자-감시자 동일성 비대칭으로 인해 비효율적입니다. 따라서 서로 다른 파라미터 분포를 갖는 이종 모델 간의 토론(Debate) 구조나 비대칭적 Critic 구조를 채택해야 한다는 엔지니어링 통찰을 제공합니다.

## 관련 연구와 연결점

* **Chain-of-Thought / ToT**: Wei et al. (2022), Yao et al. (2023)의 추론 탐색 공간 확장을 인지적 '반성적 추론' 및 '내부 시뮬레이션'으로 이론화.
* **Self-Taught / Synthetic Data**: Wang et al. (2023, Self-Instruct), Zelikman et al. (2022, STaR)의 합성 데이터 훈련 기법을 '합성 기억 응고' 과정과 연결.
* **Model Collapse**: Shumailov et al. (2023)이 제기한 재귀적 훈련 시 모델 붕괴 위험을 '비접지 폐루프 학습'의 구조적 비대칭 결과로 해석.

## 원문 정보

- Title: Cognitive Mapping of Learning by Thinking Mechanisms in Large Language Models
- Authors: Dong Han, Jin Zhang, Kunyue Yang
- Venue/Repository: arXiv cs.AI / cs.CL
- Published: 2024 (arXiv preprint, *Review Note: arXiv ID '2611.14382' appears in the source URL metadata; date and citation index need manual verification upon final publication*)
- URL: https://arxiv.org/abs/2611.14382

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.