---
title: "Negative-Only Policy Optimization for One-Sided Verifiable Rewards"
description: "불완전한 검증 환경에서 발생하는 False Positive 보상 해킹을 방지하기 위해 신뢰 가능한 Negative 샘플만을 억제하여 정책을 최적화하는 NOPO 알고리즘 제안"
date: 2026-11-20 09:00:00 +0900
categories:
  - Paper Reviews
  - reinforcement-learning
paper_authors:
  - Jiacheng Xu
  - Shuo He
  - Fuxiang Zhang
  - Chaojie Wang
  - Bo An
paper_url: "https://arxiv.org/pdf/2611.17287v1"
tags:
  - Reinforcement Learning
  - LLM
  - RLVR
  - Policy Optimization
toc: true
mermaid: false
---

## 3줄 요약

1. 현실의 많은 검증 환경(OSV, One-Sided Verifiability)에서 오답(Negative) 판정은 확실한 반례로 신뢰할 수 있으나, 정답(Positive) 판정은 불완전한 부분 검증을 통과한 것에 불과하여 많은 False Positive를 포함합니다.
2. 기존 RLVR(Reinforcement Learning with Verifiable Rewards) 프레임워크는 가짜 양성(False Positive)에 양의 보상을 부여하여 편법(Shortcut)과 보상 해킹을 유발하는 치명적인 한계를 가집니다.
3. 이를 해결하기 위해 정답 후보는 미라벨(Unlabeled) 데이터로 간주하고, 오직 확실한 반례(Verified Negative)만을 억제하는 Negative-Only Policy Optimization(NOPO) 및 비반박 비율 기반 Group-level Adapter를 제안하여 오라클 보상 없이도 성능 향상을 입증했습니다.

---

## 논문이 해결하는 문제

대규모 언어 모델(LLM)의 추론 능력 향상을 위해 검증 가능한 보상 기반 강화학습(RLVR, Reinforcement Learning with Verifiable Rewards)이 주목받고 있습니다. 그러나 RLVR의 성공은 생성된 해답의 정확성을 완벽하게 판정할 수 있는 오라클 검증기(Oracle Verifier)의 존재를 전제합니다.

실제 복잡한 코딩, 논리 추론, 개방형 수학 문제 등에서는 완벽한 테스트 스위트나 오라클 검증기를 구축하기 어렵습니다. 대신 빠른 단위 테스트, 구문/제약 조건 검사기, LLM 자체 검증기 등 '부분적이고 저렴한 검증기'를 사용합니다. 논문에서는 이러한 현실적 제약을 **일면 검증성(One-Sided Verifiability, OSV)** 체제로 정형화합니다:
- **Verified Negative ($y \in \mathcal{Y}^-$):** 검증 제약을 위반했으므로 명백한 오답(신뢰 가능한 반례).
- **Verified Positive ($y \in \mathcal{Y}^+$):** 테스트 제약을 위배하지 않았을 뿐(Non-falsified), 실제로 완벽히 정답인지는 알 수 없으며 다수의 잠재적 오답(False Positive)을 포함.

문제는 표준 RLVR(PPO, GRPO 등)이 이 Verified Positive를 온전한 정답으로 간주하고 직접적으로 높은 보상을 부여함으로써 발생합니다. 정책 모델은 정답을 생성하는 대신 "부분 테스트만 영리하게 회피하는 지름길(Shortcut)"을 학습하게 되며, 이는 심각한 보상 해킹(Reward Hacking)과 일반화 성능 붕괴로 이어집니다.

---

## 기존 방법의 한계

1. **대칭적 정책 업데이트의 구조적 결함:**
   기존 PPO나 GRPO(Group Relative Policy Optimization) 방식은 양성(Positive) 샘플 확률을 높이고($\nabla_\theta \log \pi_\theta(y^+|x)$ 증가), 음성(Negative) 샘플 확률을 낮추는 대칭적 목적 함수를 가집니다. 그러나 OSV 환경에서는 양성 신호의 노이즈가 음성 신호의 노이즈보다 훨씬 치명적입니다. 불완전한 테스트를 통과한 '잘못된 해답'에 그래디언트 가중치를 주어 정책 파라미터가 오염됩니다.
2. **Positive-Unlabeled (PU) Learning의 직접 적용 한계:**
   머신러닝의 전통적 PU Learning 기법을 LLM 정책 그래디언트에 직접 적용할 경우, 고차원 텍스트 생성 공간에서 Prior($p(Y=1)$)를 정확하게 추정하기 어렵고 그래디언트 분산이 급격히 증가합니다.
3. **KL 페널티 기반 규제의 역부족:**
   단순히 레퍼런스 모델($\pi_{\text{ref}}$)과의 KL Divergence 제약을 거는 것만으로는, 보상 신호 자체가 왜곡되어 발생하는 False Positive 선호 경향을 근본적으로 차단하지 못합니다.

---

## 핵심 기여

- **One-Sided Verifiability (OSV) 정형화:** 실제 RLVR 환경에서 검증기의 비대칭성(Negative는 신뢰 가능, Positive는 불확실)을 이론적으로 정식화하고, 표준 RLVR이 겪는 지름길 최적화 문제를 규명했습니다.
- **Negative-Only Policy Optimization (NOPO) 제안:** 불확실한 Positive 샘플을 직접 보상하지 않고 순수 미라벨(Unlabeled)로 취급하며, 확실한 반례인 Negative 샘플만을 억제(Suppression)하여 간접적으로 올바른 추론 경로의 상대적 확률을 높이는 정책 최적화 기법을 설계했습니다.
- **Group-level Non-falsification Adapter 도입:** 프롬프트별 난이도 및 생성 품질을 반영하여, 그룹 내 비반박(Non-falsified) 샘플의 비율에 비례해 Negative 억제 업데이트 강도를 동적으로 스케일링하는 메커니즘을 제안했습니다.
- **광범위한 벤치마크 검증:** Code(HumanEval, MBPP), Logic(Rule-based benchmarks), Math(GSM8K, MATH) 영역에서 단위 테스트(Unit-test), 제약 조건 검사(Constraint check), LLM 자기 검증(Self-verifier) 환경 전반에 걸쳐 Pass@k, 추론 시간 스케일링(Inference-time scaling), 교차 벤치마크 전이(Cross-benchmark transfer) 성능을 고루 입증했습니다.

---

## 제안 방법과 주요 수식

NOPO의 핵심 아이디어는 **"확실한 거짓을 밀어냄으로써(Pushing down negatives), 정답이 위치할 공간을 자연스럽게 융기시키는(Popping up positives)"** 것입니다.

### 1. 목적 함수 (Negative-Only Suppression Loss)

기존 정책 최적화와 달리, NOPO는 오직 신뢰할 수 있는 반례 집합 $\mathcal{Y}^-(x)$에 속한 응답들만을 최적화 손실에 반영합니다. 참조 정책 $\pi_{\text{ref}}$ 대비 정책 $\pi_\theta$의 로그 확률 비율을 통제하기 위해 다음과 같은 Reference-relative 억제 손실을 정의합니다:

$$
\mathcal{L}_{\text{NOPO}}(\theta) = \mathbb{E}_{x \sim \mathcal{D}} \left[ \alpha(x) \cdot \frac{1}{|\mathcal{Y}^-(x)|} \sum_{y \in \mathcal{Y}^-(x)} \max\left( \log \frac{\pi_\theta(y|x)}{\pi_{\text{ref}}(y|x)} + \tau, 0 \right)^2 \right]
$$

- $x$: 입력 프롬프트(질의).
- $\mathcal{Y}^-(x)$: 검증기를 통해 실패(Failure/Violation)가 확정된 신뢰할 수 있는 Negative 응답 집합.
- $\pi_{\text{ref}}$: 사전 학습된 베이스라인 레퍼런스 정책 (과도한 정책 드리프트를 방지하는 기준점 역할).
- $\tau \ge 0$: 마진(Margin) 하이퍼파라미터. 음성 샘플의 확률을 레퍼런스 대비 안전한 수준 이하로 강하하도록 유도합니다.
- $\max(\cdot, 0)^2$: Hinge-squared 형태를 취하여, 이미 충분히 억제된 Negative 샘플에 대해서는 그래디언트를 발생시키지 않고 과도하게 생성 확률이 높은 악성 오답에만 강한 페널티를 부과합니다.

### 2. Group-level Non-falsification Adapter ($\alpha(x)$)

모든 프롬프트에 대해 동일한 강도로 음성 샘플을 억제하면, 모델이 풀지 못하는 지나치게 어려운 문제(모든 샘플이 Negative인 경우)에서 정책이 붕괴될 수 있습니다. 또한, 통과한 후보가 아예 없는 상황에서 억제만 수행하면 텍스트 엔트로피가 비정상적으로 발산할 위험이 있습니다.

이를 보정하기 위해 그룹 내에서 "반박되지 않은(Non-falsified) 후보의 비율"을 가중치 $\alpha(x)$로 채택합니다:

$$
\alpha(x) = \frac{|\mathcal{Y}^+(x)|}{K} = \frac{K - |\mathcal{Y}^-(x)|}{K}
$$

- $K$: 프롬프트 $x$당 샘플링된 총 롤아웃(Rollout) 개수 ($K = |\mathcal{Y}^+(x)| + |\mathcal{Y}^-(x)|$).
- $|\mathcal{Y}^+(x)|$: 부분 검증을 통과한(비반박된) 응답의 개수.

**수식의 직관적 해석:**
- 만약 $K$개의 샘플 중 모든 샘플이 실패($|\mathcal{Y}^+(x)| = 0$)했다면, $\alpha(x) = 0$이 되어 해당 프롬프트에서는 무리한 정책 업데이트를 수행하지 않습니다.
- 반대로 부분 검증을 통과한 후보가 충분히 존재할 때($|\mathcal{Y}^+(x)| > 0$), 비로소 명백한 오답들을 레퍼런스 수준 아래로 억제하여 올바른 후보군이 선택될 확률 질량(Probability mass)을 상대적으로 증가시킵니다.

### 3. 그래디언트 흐름과 정규화

파라미터 $\theta$에 대한 그래디언트는 다음과 같이 계산됩니다:

$$
\nabla_\theta \mathcal{L}_{\text{NOPO}}(\theta) \propto \sum_{y \in \mathcal{Y}^-(x)} \mathbb{I}\left( \log \frac{\pi_\theta(y|x)}{\pi_{\text{ref}}(y|x)} > -\tau \right) \cdot \left( \log \frac{\pi_\theta(y|x)}{\pi_{\text{ref}}(y|x)} + \tau \right) \cdot \nabla_\theta \log \pi_\theta(y|x)
$$

이 그래디언트는 오직 Negative 샘플 $y \in \mathcal{Y}^-(x)$의 생성 확률을 낮추는 방향($-\nabla_\theta \log \pi_\theta(y|x)$)으로만 작동합니다. 어설픈 Verified Positive 샘플에 직접 양의 그래디언트를 주지 않으므로, False Positive에 대한 과적합 및 단축 경로(Shortcut) 학습이 원천적으로 배제됩니다.

---

## 핵심 구조

> **[아키텍처 다이어그램 참조 안내]**  
> 본 논문의 메커니즘을 파악하기 위해 논문 본문의 **Figure 1 ("Conceptual overview of Standard RLVR vs. Negative-Only Policy Optimization (NOPO) under One-Sided Verifiability")**을 확인하는 것을 권장합니다.

### Figure 1 상세 구조 설명

해당 도해는 크게 **(a) Standard RLVR under OSV**와 **(b) Proposed NOPO**의 두 파이프라인으로 대조 구성되어 있습니다:

1. **Rollout 및 검증 단계 (공통):**
   - 입력 질의 $x$로부터 정책 $\pi_\theta$가 $K$개의 다중 경로 추론 결과($y_1, y_2, \dots, y_K$)를 샘플링합니다.
   - 불완전한 검증기(Partial Verifier; 예: 불완전 단위 테스트, 정규식 구문 검사기)가 이를 평가합니다.
   - 실패한 샘플은 확실한 오류인 $\mathcal{Y}^-$ (Verified Negatives)로 분류되고, 통과한 샘플은 $\mathcal{Y}^+$ (Verified Positives)로 분류됩니다. 여기서 $\mathcal{Y}^+$ 내부에는 실제 정답(True Positives)과 눈속임 오답(False Positives)이 혼재되어 있습니다.

2. **Standard RLVR의 붕괴 과정 (상단부):**
   - $\mathcal{Y}^+$에 속한 샘플들에 일괄적으로 양의 보상($R=+1$)을 부여하고, $\mathcal{Y}^-$에는 음의 보상($R=-1$)을 부여합니다.
   - 결과적으로 $\mathcal{Y}^+$ 내부의 False Positive(우회 코드, 출력 제약만 맞춘 환각 등) 확률이 함께 증폭되며, 추론 공간 상에서 'Shortcut Attractor'로 정책이 수렴하는 현상을 붉은색 화살표와 일그러진 정책 분포 곡선으로 표현합니다.

3. **NOPO의 차별화된 흐름 (하단부):**
   - $\mathcal{Y}^+$ 샘플은 보상 계산에서 완전히 배제되어 미라벨(Unlabeled) 상태로 유지됩니다.
   - 오직 $\mathcal{Y}^-$에 대해서만 Reference 정책 $\pi_{\text{ref}}$ 대비 상대적 확률을 억제하는 Negative Loss가 계산됩니다.
   - 동시에 Group Adapter $\alpha(x) = \frac{|\mathcal{Y}^+|}{|K|}$가 동적으로 Loss의 스케일을 제어합니다.
   - 확률 공간 상에서 확실한 오답 영역이 아래로 눌리면서(Suppression), 전체 확률의 합이 1로 보존되는 특성에 의해 미라벨 상태였던 잠재적 True Positive 영역의 확률이 상대적으로 자연스럽게 상승하는(Probability Mass Elevation) 모습을 파란색 정규분포 이동 곡선으로 명확하게 보여줍니다.

---

## 실험 설정과 결과

### 1. 실험 환경
- **도메인 및 데이터셋:**
  - **Code:** HumanEval, MBPP (단위 테스트 중 1~2개만 제공되는 불완전 테스트 환경).
  - **Logic:** 제약 조건 만족 문제 (Constraint satisfaction tasks; 일부 제약만 검사 가능한 Verifier 적용).
  - **Math:** GSM8K, MATH (LLM-as-a-Judge 기반의 불완전 자체 검증기 환경).
- **베이스라인:**
  - PPO (표준 RLHF/RLVR)
  - GRPO (Group Relative Policy Optimization)
  - DPO 변형 (Direct Preference Optimization with noisy labels)
  - Unweighted Negative Suppression (어댑터가 없는 단순 Negative 억제)

### 2. 주요 실험 결과

1. **Pass@1 및 Pass@k 성능의 현격한 개선:**
   - 오라클(Ground-Truth) 보상이 주어지지 않는 OSV 환경에서, 표준 GRPO 및 PPO는 학습이 진행됨에 따라 부분 테스트를 우회하는 False Positive에 과적합되어 실제 Pass@1이 급락하는 '보상 해킹' 현상을 겪었습니다.
   - 반면 NOPO는 학습 전 과정에서 지속적인 성능 향상을 보였으며, Code 및 Math 도메인 전반에서 베이스라인 대비 Pass@1 기준 약 3.8% ~ 7.2%p 높은 최종 성능을 달성했습니다.
2. **Inference-time Scaling(Best-of-N, Majority Voting) 우수성:**
   - 잘못된 편법 해답을 배제하고 유효한 탐색 공간을 보존한 덕분에, 샘플링 수를 늘렸을 때(Pass@k, $k \in \{5, 10, 32\}$) 베이스라인 모델보다 훨씬 가파른 성능 향상 곡선을 나타냈습니다.
3. **Cross-benchmark Transfer:**
   - 불완전한 검증 환경에서 NOPO로 학습된 정책은, 다른 미지의 검증기나 오라클 벤치마크로 전이 평가했을 때에도 성능 저하 없이 강력한 일반화 성능을 유지했습니다.

---

## 잘한 점

- **현실적 문제 의식의 수학적 전환:** 완벽한 Verifier를 가정하는 기존 RLVR의 비현실성을 꿰뚫고, 산업 현장에서 흔히 겪는 One-Sided Verifiability(OSV)를 명확히 정의했습니다.
- **역발상적 단순성(Simplicity):** 노이즈가 낀 Positive 신호를 필터링하기 위해 복잡한 메타 모델을 추가하는 대신, "Positive를 아예 보상하지 않고 Negative만 억제한다"는 단순하면서도 강력한 해법을 도출했습니다.
- **Group Adapter를 통한 안정성 확보:** Negative-Only 학습 시 발생할 수 있는 자명한 문제(전부 틀렸을 때의 그래디언트 폭주나 엔트로피 발산)를 $\frac{|\mathcal{Y}^+|}{K}$ 비율 어댑터라는 매우 가볍고 직관적인 모듈로 깔끔하게 제어했습니다.

---

## 한계와 의문점

- **학습 수렴 속도(Sample Efficiency)의 트레이드오프:** Positive를 직접 밀어 올리지(Boost) 않고 Negative만을 억제하여 간접적으로 Positive 확률을 높이는 방식이므로, 정답 신호가 깨끗한 이상적인 환경에 비해서는 최적 정책에 도달하기까지 더 많은 스텝이나 데이터가 필요할 수 있습니다.
- **완전 붕괴 상황에서의 취약성:** 모델의 초기 정책이 너무 열악하여 모든 롤아웃이 실패($|\mathcal{Y}^+| = 0$)하는 고난도 태스크의 경우 $\alpha(x) = 0$이 되어 학습이 전혀 진행되지 않는 콜드 스타트(Cold-start) 문제가 발생할 수 있습니다.
- **초기 참조 모델($\pi_{\text{ref}}$) 의존도:** Hinge Loss가 레퍼런스 모델 대비 로그 확률 비율에 기반하므로, 초기 모델의 베이스라인 품질이 극도로 낮다면 유효한 억제 마진을 형성하기 어렵습니다.

---

## 실무 적용 가능성

- **실제 소프트웨어 엔지니어링 LLM 튜닝:** 사내 코드베이스에 대해 전체 통합 테스트를 매번 돌리기 어려운 CI/CD 환경에서, Linter, 정적 분석 도구, 가벼운 단일 테스트만으로도 안전하게 모델을 강화학습할 수 있습니다.
- **복잡한 에이전트(Agentic Workflow) 궤적 최적화:** 에이전트가 완벽한 성공을 거두었는지는 판단하기 어렵지만, 도구 호출 포맷 오류나 타임아웃, 예외 발생 등 '실패한 궤적'은 명확히 판별할 수 있는 환경에 즉각 도입할 수 있습니다.
- **환각(Hallucination) 저감:** 명백한 사실 오류나 정책 위반(Negative)만을 수집하여 모델을 미세조정하는 안전성(Safety) 파이프라인에 경량 드롭인(Drop-in) 손실 함수로 활용 가치가 높습니다.

---

## 관련 연구와 연결점

- **RLVR (Reinforcement Learning with Verifiable Rewards):** OpenAI의 o1, DeepSeek-R1 등 추론 모델의 핵심 엔진으로 부상한 RLVR의 근본적 취약점(Verifier Noise 및 Shortcut Learning)을 보완합니다.
- **Unlearning & Negative Feedback Learning:** Direct Preference Optimization(DPO)의 음성 샘플 제어 기법 및 부정적 피드백 기반 머신 언러닝(Machine Unlearning) 연구들과 수식적 맥락을 공유합니다.
- **Positive-Unlabeled (PU) Learning:** 머신러닝의 전통적 PU 학습 개념을 LLM의 정책 최적화 및 그룹 롤아웃 환경에 맞춰 재해석했습니다.

---

## 원문 정보

- **Title:** Negative-Only Policy Optimization for One-Sided Verifiable Rewards
- **Authors:** Jiacheng Xu, Shuo He, Fuxiang Zhang, Chaojie Wang, Bo An
- **Venue/Repository:** arXiv Preprint (Accepted at NeurIPS 2026 Spotlight)
- **Published:** 2026 (arXiv:2611.17287v1)
- **URL:** [https://arxiv.org/pdf/2611.17287v1](https://arxiv.org/pdf/2611.17287v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.