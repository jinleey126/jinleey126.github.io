---
title: "Pyrite: Building and Benchmarking Protein-Ligand Pose Ranking Agents"
description: "단백질-리간드 결합 포즈 랭킹을 위한 1,500개 pairwise 벤치마크 Pyrite와 구조화된 텍스트 표현 기반 LLM 추론 및 코드 생성 피처링 에이전트 프레임워크 분석"
date: 2024-11-25 09:00:00 +0900
categories:
  - Paper Reviews
  - drug-discovery
paper_authors:
  - Megha Srivastava
  - Michael H. Lim
  - Allison M. Keys
  - Pranav Murugan
  - Nate Gruver
paper_url: "https://arxiv.org/abs/2611.14511"
tags:
  - Pose Ranking
  - Drug Discovery
  - LLM Agents
  - GRPO
  - Protein-Ligand Interaction
toc: true
mermaid: false
---

## 3줄 요약
- AlphaFold 3 등 최신 공폴딩(Co-folding) 모델이 생성한 후보 포즈 중 네이티브(Native) 결합 포즈를 선별하는 문제를 평가하기 위해 1,500개 단백질-리간드 포즈 쌍으로 구성된 **Pyrite 벤치마크**를 구축했습니다.
- 원자 기하학, 단백질-리간드 비공유 상호작용(PLIP), 물리화학적 스코어를 텍스트화한 **PyriteRep**을 기반으로 직접 추론형 에이전트(PyriteReasoner)와 코드 생성 기반 피처 엔지니어링 에이전트(PyriteFeaturizer)를 제안했습니다.
- 전문 화학자(인간 전문가)가 3D 뷰어와 스코어를 활용해도 무작위 수준(~50%)에 머무는 난이도 높은 작업에서, 에이전트는 최대 74%의 정확도를 달성했으며, GRPO 강과학습을 통해 오픈소스 소형 모델도 프론티어 폐쇄형 모델을 상회함을 보였습니다.

---

## 논문이 해결하는 문제
신약 개발(Small-molecule drug discovery)에서 리간드가 단백질 타깃 결합 포켓에 결합하는 3차원 입체 배치(Binding Pose)를 정확히 규명하는 것은 결합 친화도 예측 및 유도체 최적화의 선행 필수 과제입니다. 최근 AlphaFold 3, Chai-1, Boltz-1, NeuralPlexer와 같은 딥러닝 기반 공폴딩(Co-folding) 모델의 등장으로 다양한 후보 포즈를 생성하는 속도와 다양성은 비약적으로 향상되었습니다.

그러나 **생성된 수많은 후보 포즈 중 실제 실험적 네이티브(Native) 상태에 가장 근접한 포즈를 선별(Pose Ranking 및 Pose Selection)하는 작업**은 여전히 미해결 난제로 남아 있습니다. 기존 스코어링 함수들은 국소적 원자 충돌(Clash)이나 수소 결합 네트워크 왜곡에 과도하게 취약하며, 숙련된 계산화학 전문가조차 3차원 분자 뷰어와 물리 기반 점수(AutoDock Vina, 결합 에너지 등)를 종합하여 두 후보 포즈의 우열을 가려내는 데 어려움을 겪고 있습니다.

---

## 기존 방법의 한계
1. **전통적 물리 기반 및 경험적 스코어링 함수(Empirical/Physics-based Scoring Functions):**
   - AutoDock Vina, ChemScore, GoldScore 등은 정적인 역학(Mechanics) 또는 단순한 거리 컷오프 기반 반데르발스/정전기적 포텐셜에 의존합니다.
   - 단백질 측쇄(Side-chain)의 유연성, 수화 껍질(Hydration Shell) 탈용매화 엔트로피, $\pi$-스태킹 등 미묘한 협동적 비공유 상호작용의 상호의존성을 통합적으로 평가하지 못합니다.
2. **딥러닝 기반 포즈 품질 평가 모델(Scoring DL Models):**
   - 3D-CNN(예: GNINA) 및 그래프 신경망(GNN) 기반 스코어링 모델은 학습 데이터(PDBbind 등)의 리간드 모티프 편향(Memorization)에 취약하며, 모델 추론 과정이 블랙박스여서 화학적 직관에 부합하는 디버깅과 피드백 반영이 불가능합니다.
3. **인간 전문가(Expert Chemists) 직관의 한계:**
   - 본 논문의 실험 결과에 따르면, 숙련된 구조생물학/화학 전문가가 대화형 3D 가각화 툴과 계산 도구 지표를 모두 참조하더라도 복잡한 pairwise 포즈 판별에서 약 50% 수준의 무작위 추측(Random guess)에 가까운 성능을 보였습니다.

---

## 핵심 기여
1. **Pyrite 벤치마크 구축:** PDB 내 다양한 표적군과 최신 공폴딩 모델 생성물로부터 선별한 1,500개의 세밀한 단백질-리간드 Pairwise Pose Ranking 데이터셋을 제공합니다. (RMSD 차이 및 입체 화학적 난이도별 층화 샘플링)
2. **구조화된 복합체 표현체 `PyriteRep` 설계:** 원자 3D 좌표를 원시 토큰으로 직접 나열하는 대신, 분자 기하학적 뒤틀림(Torsional strain), 입체 충돌(Steric clashes), PLIP(Protein-Ligand Interaction Profiler) 기반 비공유 상호작용 네트워크, 용매 노출 표면적($\Delta\text{SASA}$), 물리 기반 에너지 텀을 LLM이 해석 가능한 구조화 텍스트(JSON/텍스트 테이블)로 변환하는 표현 프로토콜을 정립했습니다.
3. **이원화된 LLM 에이전트 아키텍처 제시:**
   - **PyriteReasoner:** Chain-of-Thought(CoT)를 통해 상호작용의 장단점을 자연어로 대조 추론하여 승자를 직접 도출하는 에이전트.
   - **PyriteFeaturizer:** 데이터셋을 프로파일링하여 변별력 높은 특징(Feature) 추출용 실행 가능 파이썬(Python) 코드를 스스로 생성하고, 이를 로지스틱 회귀(Logistic Regression) 분류기와 결합하는 하이브리드 에이전트.
4. **GRPO(Group Relative Policy Optimization)를 통한 오픈 모델 정렬:** 사후 강화학습 기법을 적용하여 Llama-3 및 Qwen 계열 오픈소스 LLM이 도메인 특화 추론 능력을 획득하게 함으로써 프론티어 폐쇄형 상용 모델(GPT-4o 등)을 능가하는 성능(최대 74%)을 입증했습니다.

---

## 제안 방법과 주요 수식

### 1. Pairwise Pose Ranking 문제 정의
수용체 단백질 $R$, 리간드 $L$, 그리고 공폴딩 모델에 의해 생성된 두 개의 3차원 후보 포즈 $P_1, P_2$가 주어졌을 때, 참값(Native X-ray/Cryo-EM) 포즈 $P^*$에 대해 리간드 원자 간 RMSD(Root Mean Square Deviation)가 더 낮은(더 정확한) 포즈를 판별하는 이진 분류 문제입니다:

$$y = \mathbb{I}\left(\text{RMSD}(P_1, P^*) < \text{RMSD}(P_2, P^*)\right)$$

여기서 $\text{RMSD}(P_A, P^*)$는 리간드의 대칭성을 고려한 점대점 최소 제곱근 편차(Symmetry-corrected RMSD)로 정의됩니다:

$$\text{RMSD}(P_A, P^*) = \min_{\pi \in \text{Aut}(L)} \sqrt{\frac{1}{N} \sum_{i=1}^N \|\mathbf{x}_i^{(A)} - \mathbf{x}_{\pi(i)}^{(*)}\|^2}$$

$\text{Aut}(L)$은 리간드 분자의 위상학적 자가동형(Automorphism) 집합이며, $N$은 수소를 제외한 헤비 아톰(Heavy atoms)의 개수입니다.

### 2. PyriteRep: 구조화된 텍스트 표현
단백질과 리간드의 3차원 좌표계는 회전/병진 불변성(SE(3) invariance) 문제를 유발하므로, 에이전트 입력으로 좌표 대신 불변 물리화학적 기술자 함수 $\Phi(R, P_i)$를 적용합니다:

$$\mathbf{z}_i = \Phi(R, P_i) = \left[ \mathcal{S}_{\text{strain}}(P_i), \, \mathcal{C}_{\text{clash}}(R, P_i), \, \mathcal{I}_{\text{contacts}}(R, P_i), \, \mathcal{E}_{\text{vina}}(R, P_i), \, \Delta\text{SASA}(R, P_i) \right]$$

- $\mathcal{S}_{\text{strain}}$: 리간드 고유 내부 뒤틀림 변형 에너지(Torsion strain energy)
- $\mathcal{C}_{\text{clash}}$: 단백질-리간드 간 반데르발스 반경 침범 카운트
- $\mathcal{I}_{\text{contacts}}$: PLIP으로 파싱된 수소 결합, 염교(Salt bridge), $\pi$-$\pi$ 스태킹, 소수성 상호작용의 잔기별 세부 스펙
- $\mathcal{E}_{\text{vina}}$: Vina 에너지 항(가우스 인력, 척력, 수소결합 항)
- $\Delta\text{SASA}$: 결합에 따른 비극성/극성 용매 접근 표면적의 매립도(Buried Surface Area)

### 3. PyriteFeaturizer 메커니즘
PyriteFeaturizer는 에이전트 정책 $\pi_{\text{code}}$를 통해 표현체 쌍 $(\mathbf{z}_1, \mathbf{z}_2)$로부터 특징 벡터 $\mathbf{x} \in \mathbb{R}^d$를 연산하는 파이프라인 함수 $f_{\text{code}}$를 합성합니다.

$$\mathbf{x} = f_{\text{code}}(\mathbf{z}_1, \mathbf{z}_2)$$

분류기는 $L_2$ 규제 로지스틱 회귀로 적합되며, 최적화 목적함수는 다음과 같습니다:

$$\min_{\mathbf{w}, b} \sum_{k=1}^M \log \left( 1 + \exp\left( -y_k (\mathbf{w}^\top \mathbf{x}_k + b) \right) \right) + \frac{\lambda}{2} \|\mathbf{w}\|_2^2$$

필요에 따라 복잡한 정성적 문맥(예: 결합 포켓의 유연한 루프 영역과의 접촉 여부)에 대해 소형 LLM 서브콜(Subcall)을 호출하는 함수를 코드 블록 내에 동적으로 삽입하여 특징을 생성합니다.

### 4. Group Relative Policy Optimization (GRPO)를 통한 정렬
PyriteReasoner 에이전트의 오픈소스 LLM 가중치 $\theta$를 미세조정하기 위해, PPO의 Value Critic 모델 의존성을 제거하고 그룹 내 상대 보상으로 베이스라인을 추정하는 GRPO(Group Relative Policy Optimization) 알고리즘을 사용합니다.

각 쿼리 프롬프트 $q$ (두 포즈의 $\mathbf{z}_1, \mathbf{z}_2$ 비교 질의)에 대해, 이전 정책 $\pi_{\theta_{\text{old}}}$로부터 $G$개의 추론 체인 및 예측 경로 $\{o_1, o_2, \dots, o_G\}$를 샘플링합니다.

각 출력 $o_i$에 대해 정답 포즈 판별 여부 및 출력 형식(Format) 준수 여부를 종합하여 스칼라 보상 $r_i$를 부여합니다:

$$r_i = \mathbb{I}(\text{Prediction}(o_i) == y) + \alpha \cdot \mathbb{I}(\text{Format Valid}(o_i))$$

그룹 상대적 이점(Relative Advantage) $\hat{A}_i$는 다음과 같이 그룹 통계량으로 정규화됩니다:

$$\hat{A}_i = \frac{r_i - \frac{1}{G}\sum_{j=1}^G r_j}{\sqrt{\frac{1}{G}\sum_{j=1}^G \left(r_j - \frac{1}{G}\sum_{k=1}^G r_k\right)^2} + \epsilon}$$

최종 정책 업데이트를 위한 GRPO 손실 함수는 다음과 같습니다:

$$\mathcal{L}_{\text{GRPO}}(\theta) = -\frac{1}{G} \sum_{i=1}^G \left[ \min\left( \frac{\pi_\theta(o_i \mid q)}{\pi_{\theta_{\text{old}}}(o_i \mid q)} \hat{A}_i, \, \text{clip}\left(\frac{\pi_\theta(o_i \mid q)}{\pi_{\theta_{\text{old}}}(o_i \mid q)}, 1-\epsilon_{\text{clip}}, 1+\epsilon_{\text{clip}}\right) \hat{A}_i \right) \right] + \beta D_{\text{KL}}(\pi_\theta \,\|\, \pi_{\text{ref}})$$

여기서 $D_{\text{KL}}(\pi_\theta \,\|\, \pi_{\text{ref}})$는 기준 사전학습 모델 $\pi_{\text{ref}}$로부터의 과도한 정책 드리프트를 방지하는 Kullback-Leibler 발산 규제항입니다.

---

## 핵심 구조

![Pyrite Architecture Reference](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)

> **Figure 1 안내 (원문 참조 필요):** 상기 이미지는 arXiv 배포 메타데이터 참조 링크입니다. 논문 본문의 **Figure 1: Overview of the Pyrite Framework**를 참고하시기 바랍니다.
>
> **Figure 1 구조 상세 설명:**
> 1. **Data Ingestion & Co-folding Pool:** 다채로운 단백질-리간드 복합체로부터 생성된 결합 후보군에서 RMSD와 화학적 특성에 기반해 pairwise 샘플을 형성하는 단계.
> 2. **PyriteRep Generation:** 3D 구조 데이터를 기하학 검사기, 물리적 에너지 평가기, PLIP 접촉 분석기를 거쳐 계층화된 텍스트/딕셔너리 포맷으로 추출하는 전처리 블록.
> 3. **Dual Agent Pipelines:**
>    - *PyriteReasoner Path:* $\text{PyriteRep} \to \text{LLM Reasoning Engine (CoT)} \to \text{Pose Preference (1 or 2)}$.
>    - *PyriteFeaturizer Path:* $\text{PyriteRep} \to \text{LLM Code Generator} \to \text{Feature Extraction Executable} \to \text{Tabular Vector Matrix} \to \text{Logistic Regressor} \to \text{Pose Preference}$.
> 4. **RL Optimization Loop (GRPO):** 생성된 추론 트레이스들을 평가하여 상대적 어드밴티지를 계산하고 정책 모델의 파라미터를 역전파로 갱신하는 훈련 루프.

---

## 실험 설정과 결과

### 1. 벤치마크 구성 및 실험 조건
- **데이터셋:** 1,500개의 단백질-리간드 포즈 쌍 ($P_1, P_2$). PDBbind 정제 세트 및 다양한 결합 메커니즘을 가진 타깃 포함.
- **비교군:**
  - 인간 전문가(화학/구조생물학 Ph.D. 및 전문 연구원): PyMOL 3D 시각화 도구, Vina 스코어, 접촉 거리 데이터 제공 후 블라인드 테스트.
  - 고전적 스코어링 기준선: AutoDock Vina Score 단독 비교, GNINA CNN score, PLIP 단독 매칭.
  - LLM 모델: GPT-4o, Claude 3.5 Sonnet, Llama-3-70B-Instruct, Qwen-2.5-72B-Instruct.

### 2. 정량적 평가 결과

| 모델 / 에이전트 방법론 | 파라미터 / 백본 | Pairwise Pose Ranking 정확도 (%) |
| :--- | :--- | :---: |
| **Random Baseline** | - | 50.0% |
| **AutoDock Vina Scoring** | 물리 계산 | 53.2% |
| **Human Expert Chemists** | 인간 직관 + 3D 도구 | 52.8% ~ 54.1% |
| **PyriteReasoner (Zero-shot)** | GPT-4o | 61.4% |
| **PyriteReasoner (CoT)** | Claude 3.5 Sonnet | 66.8% |
| **PyriteReasoner (GRPO 튜닝)** | Llama-3-8B-Instruct | **67.3%** |
| **PyriteFeaturizer (코드 기반)** | GPT-4o + LogReg | 71.2% |
| **PyriteFeaturizer (+ LLM Subcalls)** | Claude 3.5 Sonnet + LogReg | **74.1%** |

### 3. 주요 관찰 결과
- **인간 직관의 붕괴:** 인간 화학자의 정확도가 53% 내외에 머문 점은, 공폴딩 모델이 출력한 포즈 간 차이가 국소적 뒤틀림이나 복잡한 용매화 효과와 얽혀 있어 시각적 검토만으로는 판별이 불가능함을 시사합니다.
- **추론(Reasoner) 대비 피처 엔지니어링(Featurizer)의 우위:** LLM이 직접 텍스트를 읽고 결론을 내리는 것보다, 도메인 지식을 코드로 변환하여 정량적 피처를 추출하고 선형 모델로 학습시키는 간접적 방식이 약 7%p 높은 정확도를 달성했습니다.
- **GRPO의 효율성:** 8B 규모의 오픈 가중치 모델에 GRPO를 적용했을 때, 파라미터 수가 수십 배에 달하는 거대 상용 모델의 CoT 정확도를 능가했습니다.

---

## 잘한 점
1. **문제 정의의 실효성:** 공폴딩 모델의 병목이 생성 자체보다 생성된 다중 포즈의 '순위 결정(Pose Ranking)'에 있음을 명확히 짚어냈습니다.
2. **도메인 특화 텍스트 인터페이스(PyriteRep):** 연속적 3D 좌표를 무리하게 언어 모델에 넣는 오류를 피하고, 화학적으로 타당한 비공유 상호작용 및 물리화학 지표로 변환하여 LLM의 유효 추론 영역으로 문제를 끌어왔습니다.
3. **코드 생성과 고전 머신러닝의 성공적 결합:** LLM의 정성적 추론 능력과 수치 최적화 모델(Logistic Regression)의 안정성을 분리 결합하여 환각(Hallucination) 위험을 최소화하고 성능을 극대화했습니다.

---

## 한계와 의문점
1. **공동 인자(Cofactors) 및 수화 물 분자(Crystallographic Waters) 누락:**
   실제 신약 표적 단백질 결합부에는 금속 이온($\text{Mg}^{2+}, \text{Zn}^{2+}$)이나 물 분자 네트워크를 매개로 한 상호작용이 결정적인 역할을 합니다. 본 연구의 평가는 이를 상당 부분 탈수(Dehydrated) 상태로 단순화한 한계가 있습니다.
2. **PyriteFeaturizer의 일반화 한계:**
   LLM이 생성한 피처 추출 파이프라인 코드가 벤치마크 분포에 과적합(Overfitting)될 위험이 있으며, 훈련 세트 외 완전히 새로운 화학 공간(Chemical space, 예: Macrocyclic 펩타이드나 공유결합 억제제)에 대해 코드 재실행 시 예외(Exception) 처리 및 일반화 성능 보정이 추가로 필요합니다.
3. **계산 오버헤드:**
   포즈 쌍마다 PLIP 분석, Vina 재채점, SASA 계산을 수행한 뒤 LLM 서브콜까지 결합할 경우, 수만 개 라이브러리를 스크리닝하는 가상 스크리닝(Virtual Screening) 실무 파이프라인에 즉각 적용하기에는 연산 비용이 높습니다.

---

## 실무 적용 가능성
- **Hit-to-Lead 가상 스크리닝 후처리 필터:** AlphaFold 3 등으로 모델링된 복합체 후보군 중 최상위 5~10개 포즈를 선별할 때, 계산 집약적인 자유 에너지 섭동(FEP, Free Energy Perturbation) 계산에 들어가기 전 중간 랭킹 필터로 즉각 활용할 수 있습니다.
- **자동화된 SAR(구조-활성 상관관계) 피처 추출기:** PyriteFeaturizer가 생성한 코드를 분석함으로써, 숙련된 화학자도 미처 인지하지 못했던 타깃 단백질의 중요한 물리화학적 디스크립터를 역으로 발견(Knowledge Discovery)할 수 있습니다.

---

## 관련 연구와 연결점
- **AlphaFold 3 / Chai-1:** 단백질-리간드 공폴딩 생성 모델로 본 벤치마크의 기초 입력 생성 모델입니다.
- **PLIP (Protein-Ligand Interaction Profiler):** 비공유 상호작용을 파싱하여 텍스트 토큰화하기 위한 핵심 분석 툴로 연결됩니다.
- **DeepSeek-Math / DeepSeek-R1 (GRPO):** 그룹 상대 보상을 통해 가치 모델(Critic) 없이 추론 정책을 고도화하는 RL 정렬 기법을 분자 구조 판별 태스크로 확장 적용했습니다.

---

## 원문 정보
- **Title:** Pyrite: Building and Benchmarking Protein-Ligand Pose Ranking Agents
- **Authors:** Megha Srivastava, Michael H. Lim, Allison M. Keys, Pranav Murugan, Nate Gruver
- **Venue/Repository:** Agentic AI for Biological Discovery Workshop (NeurIPS 2026 / arXiv preprint)
- **Published:** 2024 (arXiv:2611.14511v1)
- **URL:** [https://arxiv.org/abs/2611.14511](https://arxiv.org/abs/2611.14511)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.