---
title: "Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models"
description: "로봇 데이터 수집 없이 가중치 공간에서 Sparse Autoencoder를 활용해 VLA 모델의 다의적 특징을 분해하고 추론 시점 동작을 제어하는 프레임워크를 제안합니다."
date: 2024-12-23 09:00:00 +0900
categories:
  - Paper Reviews
  - robotics
paper_authors:
  - Sweta Jena
  - Shruthi Muthukumar
  - Adithya Casichetty Addepalli
  - Likhit Bhogadi
  - Ronit Jalihal
  - Hemang Jain
  - Ponnurangam Kumaraguru
paper_url: "https://arxiv.org/abs/2612.13645"
tags:
  - VLA
  - Mechanistic Interpretability
  - Sparse Autoencoder
  - Robot Control
toc: true
mermaid: false
---

## 3줄 요약
- 로봇 물리 제어 실패의 위험성에도 불구하고 해석 가능성 연구가 부족했던 Vision-Language-Action(VLA) 모델에 대해, 추가 로봇 데이터 수집 없이 동작을 제어하는 추론 시점 조작(Inference-time Steering) 기법을 제안합니다.
- 가중치 벡터(Weights) 자체에 Sparse Autoencoder(SAE)를 적용해 다의적(Polysemantic) 특징을 단일 개념 단위로 분해하고, 가중치 공간에서 직접 타깃 개념 벡터를 투영·증폭합니다.
- OpenVLA 기반 LIBERO-10 벤치마크 실험 결과, "fast" 개념 개입 시 태스크 성공률을 보존 혹은 개선하면서 실행 시간을 0.5~1.42초 단축하였으며, 개념 간 비대칭적 제어 가능성(Asymmetric Controllability)을 규명했습니다.

---

## 논문이 해결하는 문제
Vision-Language-Action(VLA) 모델(예: OpenVLA, RT-2 등)은 비전 및 언어 입력을 직접 로봇의 연속적 또는 이산화된 Action 토큰으로 변환합니다. 그러나 다음과 같은 핵심 난제가 존재합니다.

1. **치명적인 물리적 영향성**: 거대 언어 모델(LLM)의 텍스트 생성 오류와 달리, VLA 모델의 실패는 로봇 하드웨어 파손, 주변 환경 손상, 인명 피해 등 비가역적인 물리적 위험을 초래합니다.
2. **로봇 데이터의 극심한 희소성**: 로봇 도메인은 고품질 시연 데이터(Demonstration) 수집 비용이 매우 높아, 특정 행동 양식(예: 속도 조절, 조심성 부여 등)을 학습하기 위해 모델을 재학습하거나 파인튜닝하는 방식이 극히 제한적입니다.
3. **사후 제어 가능성(Post-hoc Controllability)의 부재**: 프롬프트 엔지니어링(예: "빠르게 이동하라")만으로는 모델 내부의 행동 제어 특징을 안정적으로 활성화하기 어렵고, 예측 불가능한 궤적 왜곡이 발생합니다.

---

## 기존 방법의 한계
- **프롬프트 기반 개입(Prompt-based Steering)**: 시스템 프롬프트나 태스크 지시어에 "fast", "slow", "carefully" 등의 수식어를 추가하는 방식은 VLA 모델의 프리트레이닝 데이터셋 특성상 지시어 준수율(Instruction Following)이 낮아 유의미한 행동 변화를 유도하지 못하거나 오히려 정책(Policy) 붕괴를 유발합니다.
- **활성화 기반 조작(Activation-based Steering)**: LLM 해석 가능성 분야에서 널리 쓰이는 Activation Addition(CAA, Steering Vectors) 기법은 순전파(Forward Pass) 중 은닉 상태(Hidden States)에 특정 벡터를 더합니다. 그러나 이는 추론 런타임 오버헤드가 발생하며, 각 타임스텝마다 센서-액션 피드백 루프가 돌아가는 실시간 로봇 제어 환경에서 상태 드리프트(State Drift)를 제어하기 어렵습니다.
- **다의성(Polysemy) 문제**: 표준 가중치 공간의 축(Basis)이나 단순 차분 벡터(Difference-in-means vector)는 여러 잠재 개념이 뒤엉켜 있는 Polysemantic 구조를 띠므로, 특정 개념을 증폭할 때 무관한 조작 능력(예: 그리퍼 개폐 제어, 축 정렬 등)까지 교란되어 태스크 실패율이 급증합니다.

---

## 핵심 기여
1. **가중치 기반 SAE 개입 프레임워크 제안**: 추가 로봇 상호작용 데이터 없이, VLA 모델의 가중치 행렬에 직접 Sparse Autoencoder(SAE)를 적용해 개념을 분해하고 가중치를 영구적/조건부로 수정하는 첫 번째 시도를 제시합니다.
2. **다의적 특징 분해를 통한 정밀 조작**: SAE의 희소 직교 사전(Sparse Dictionary)을 통해 대상 개념에 상응하는 잠재 방향(Latent Direction)만을 고립시켜, 기초 정책의 안정성을 훼손하지 않고 특정 행동 속성(예: 동작 속도)만 선택적으로 강화했습니다.
3. **실증적 성능 검증**: OpenVLA-Libero10 벤치마크의 장기 과제(Long-horizon Tasks)에서 "fast" 개념 주입 시 실행 시간을 0.5~1.42초 단축하면서도 성공률을 유지하거나 개선함을 보였습니다.
4. **개념 제어의 비대칭성 규명**: "fast"와 같은 속도 가속 개념은 높은 성공률을 유지하며 선형적으로 제어 가능한 반면, 반대 개념("slow")이나 복합 개념("careful")은 VLA 내부 표상 구조의 비대칭성으로 인해 동일한 방식으로 제어하기 어렵다는 구조적 인사이트를 도출했습니다.

---

## 제안 방법과 주요 수식

### 1. 가중치 공간에서의 Sparse Autoencoder (Weight-SAE) 정식화
VLA 모델의 특정 레이어 $l$에 존재하는 가중치 행렬 $W \in \mathbb{R}^{d_{out} \times d_{in}}$의 개별 행/열 또는 파라미터 벡터 집합 $v \in \mathbb{R}^d$를 분석 대상으로 둡니다. SAE는 입력 벡터 $v$를 고차원의 희소 잠재 공간 $\mathbb{R}^m$ ($m \gg d$)으로 인코딩한 뒤 복원합니다.

$$
z = \text{ReLU}\left(W_{\text{enc}}(v - b_{\text{dec}}) + b_{\text{enc}}\right)
$$

$$
\hat{v} = W_{\text{dec}}z + b_{\text{dec}}
$$

- $W_{\text{enc}} \in \mathbb{R}^{m \times d}$, $b_{\text{enc}} \in \mathbb{R}^m$: SAE 인코더 가중치 및 편향
- $W_{\text{dec}} \in \mathbb{R}^{d \times m}$, $b_{\text{dec}} \in \mathbb{R}^d$: SAE 디코더 사전(Dictionary) 및 편향
- $z \in \mathbb{R}^m$: 희소 활성화 잠재 벡터 (대부분의 성분이 0)

SAE의 손실 함수는 복원 오차(Reconstruction Loss)와 $L_1$ 정규화 항의 합으로 정의됩니다:

$$
\mathcal{L}(v) = \|v - \hat{v}\|_2^2 + \lambda \sum_{i=1}^m |z_i|
$$

여기서 $\lambda$는 잠재 표현의 희소성(Sparsity)을 제어하는 하이퍼파라미터입니다. 학습이 완료되면 $W_{\text{dec}}$의 각 열 벡터 $f_i \in \mathbb{R}^d$ ($i \in \{1, \dots, m\}$)는 다의성이 해소된 단일 의미 단위(Monosemantic Feature)를 나타냅니다.

### 2. 타깃 개념 벡터 식별 (Concept Identification)
특정 행동 개념 $C$(예: "fast")를 표현하는 잠재 인덱스 $k^*$를 찾기 위해, 개념 $C$와 관련된 텍스트 토큰 임베딩 집합 및 관련 가중치 투영 벡터 간의 코사인 유사도(Cosine Similarity)를 산출하거나 대조군 대비 상위 활성화 인덱스를 식별합니다:

$$
k^* = \arg\max_{k \in \{1, \dots, m\}} \text{Sim}\left(f_k, \mathbf{c}\right)
$$

여기서 $\mathbf{c} \in \mathbb{R}^d$는 개념 앵커 벡터(Concept Anchor Vector)이며, $\text{Sim}(\cdot, \cdot)$은 정규화된 내적입니다.

### 3. 가중치 공간 개입 메커니즘 (Weight Steering)
식별된 단일 개념 특성 벡터 $f_{k^*}$를 원래 모델 파라미터 $W$에 직접 주입합니다. 조작 강도(Steering Strength)를 $\alpha \in \mathbb{R}$로 정의할 때, 개입된 가중치 행렬 $W_{\text{steered}}$는 다음과 같이 계산됩니다:

$$
W_{\text{steered}} = W + \alpha \cdot \left( \frac{f_{k^*}}{\|f_{k^*}\|_2} \otimes u^T \right)
$$

- $u \in \mathbb{R}^{d_{in}}$: 개입 대상이 되는 입력 투영 축 (단위 벡터)
- $\otimes$: 외적(Outer Product) 연산으로 행렬 차원을 일치시킴

이 방식은 순전파 과정에서 별도의 훅(Forward Hook)이나 동적 계산 그래프 변경 없이, 가중치를 사전에 갱신($W \leftarrow W_{\text{steered}}$)해 두는 것만으로 영구적 또는 모듈러한 추론 제어가 가능하게 합니다.

---

## 핵심 구조

```
+-----------------------------------------------------------------------------------+
|                        OpenVLA Weight-SAE Steering Framework                      |
|                                                                                   |
|  [ VLA Weights W ] --------> [ Train Weight-SAE ]                                 |
|                                      |                                            |
|                                      v                                            |
|                          [ Monosemantic Dictionary ]                              |
|                          [ f_1, f_2, ..., f_k*, ... ]                             |
|                                      |                                            |
|  Target Concept: "fast" ------------>| (Concept Identification)                   |
|                                      v                                            |
|                           [ Steered Feature f_k* ]                                |
|                                      |                                            |
|  [ Original Weight W ] <-------------+ (W' = W + alpha * f_k*)                    |
|          |                                                                        |
|          v                                                                        |
|  [ Steered VLA Policy ]                                                           |
|          |                                                                        |
|          v                                                                        |
|  [ Fast & Safe Robot Actions: Δx, Δy, Δz, Δroll, Δpitch, Δyaw, Gripper ]         |
+-----------------------------------------------------------------------------------+
```

- **Figure 1 구조 설명**:
  저자들의 아키텍처는 크게 세 단계로 구분됩니다.
  1. **가중치 추출 및 SAE 분해**: OpenVLA-7B 모델(Llama-2 백본 및 DINOv2/SigLIP 비전 인코더)의 선형 레이어 가중치 행렬을 추출하여 Weight-SAE를 통해 과완전 사전(Overcomplete Dictionary)으로 사상합니다.
  2. **개념 매핑 및 벡터 분리**: 사전의 각 원자 벡터(Dictionary Atom) 중에서 "fast", "slow", "careful" 등 로봇 행동 제약과 연관된 고유 방향을 분리합니다.
  3. **추론 시점 가중치 합성**: 실시간 연산량 증가 없이 목표 개념 벡터에 스케일 파라미터 $\alpha$를 곱해 파라미터에 가산하여 변조된 정책 $W_{\text{steered}}$를 구축합니다.

---

## 실험 설정과 결과

### 1. 실험 환경 및 벤치마크
- **모델 백본**: OpenVLA-7B (LIBERO-10 장기 과제 도메인으로 파인튜닝된 체크포인트).
- **벤치마크 도메인**: LIBERO-10 (로봇 조작 태스크 10종, 복잡한 물체 조작 및 시퀀스 의존성이 높은 벤치마크).
- **비교 기준선(Baselines)**:
  1. Base OpenVLA (개입 없음)
  2. Prompt-based Steering (프롬프트 텍스트에 "fast", "slow" 명시)
  3. Activation Addition (기존 LLM의 Forward Activation 수정 방식)
  4. Naive Weight-space Steering (SAE 분해 없이 단순 차분 벡터 주입)

### 2. 주요 정량적 결과
- **실행 시간 단축 효과 ("fast" Steering)**:
  - Base OpenVLA 대비 태스크 완료까지의 소요 시간이 **0.5초에서 최대 1.42초 감소**했습니다.
  - Naive Weight Steering의 경우 속도는 빨라지나 물체를 놓치거나 충돌하는 등 정책 실패가 빈번했던 반면, Weight-SAE Steering은 적정 개입 강도($\alpha \in [1.0, 3.0]$)에서 **태스크 성공률(Success Rate)을 동등 이상(최대 +4%p)으로 유지**했습니다.
- **개념 비대칭성(Asymmetry) 관찰**:
  - "fast" 개념 주입 시에는 로봇 엔드이펙터(End-effector)의 병진 속도(Translational Velocity)가 선형적으로 증가하며 효율적인 궤적을 형성했습니다.
  - 반면 "slow" 및 "careful" 개념 주입 시에는 작은 $\alpha$ 변화에도 액션 예측 분산이 급격히 증가하며 로봇이 정지 상태(Freeze)에 빠지거나 그리퍼가 불안정하게 떨리는 현상이 발생했습니다.

---

## 잘한 점
- **추가 로봇 데이터 배제**: 비싼 로봇 시연 데이터를 수집해 정책을 재학습하지 않고, 기존 파라미터 내부의 잠재 표상만을 재배치하여 행동 양식을 바꾼 점은 경제성 및 확장성 측면에서 매우 우수합니다.
- **다의성 해소의 실증적 검증**: Naive 가중치 조작과 SAE 기반 조작을 엄밀히 비교하여, 희소 사전을 통한 Polysemy 분해가 로봇 조작 안정성 유지에 필수적임을 입증했습니다.
- **추론 지연(Latency) 제로화**: Activation Steering과 달리 가중치 오프셋을 사전 가산(Weight Pre-baking)할 수 있어, 제어 주기가 민감한 실시간 로봇 시스템(예: 10Hz~50Hz 제어 루프)에 오버헤드 없이 즉시 배포할 수 있습니다.

---

## 한계와 의문점
- **개념 제어의 비대칭성 미해결**: "fast" 외에 "slow"나 안전성과 직결되는 "careful" 개념에서 제어가 불안정해지는 원인이 VLA 프리트레이닝 데이터의 편향 때문인지, SAE의 목적함수 한계인지에 대한 수학적·경험적 규명이 완전하지 않습니다.
- **실제 물리 로봇(Real-world) 검증 부재**: 시뮬레이터(LIBERO) 환경에 국한된 실험으로, 실제 로봇 매니퓰레이터의 모터 토크 한계, 기구학적 특이점(Kinematic Singularities), 마찰력 변화 등의 물리적 불확실성 하에서도 안전성이 보장될지 불명확합니다.
- **레이어 선택의 휴리스틱**: 어느 레이어의 가중치 행렬을 조작해야 액션 디코딩에 가장 순수하게 영향을 미치는지에 대한 체계적인 분석 프레임워크가 부족합니다.

---

## 실무 적용 가능성
- **작업 환경별 맞춤형 모드 스위칭**: 단일 VLA 체크포인트를 유지하면서, 가중치 오프셋 레이어($\Delta W = \alpha f_{k^*} \otimes u^T$)만을 플러그인 형태로 교체하여 "표준 모드", "고속 물류 모드" 등으로 즉각 전환하는 아키텍처에 적합합니다.
- **안전 게이지(Safety Guardrail) 개발 연계**: 모델의 특정 다의적 뉴런이 오작동을 유발할 때, 이를 억제(Ablation)하는 안전 패치 기법으로 확장할 수 있습니다.

---

## 관련 연구와 연결점
- **OpenVLA (Kim et al., 2024)**: Llama-2 및 비전 트랜스포머 기반의 오픈소스 7B VLA 모델로 본 연구의 기반 모델.
- **Sparse Autoencoders for Interpretability (Bricken et al., Anthropic 2023 / Cunningham et al., 2023)**: LLM의 내부 활성화를 분해하는 SAE 기법을 가중치 공간(Weight Space)으로 전이.
- **Activation Addition / Steering Vectors (Rimsky et al., 2023; Turner et al., 2023)**: 추론 시점 활성화 조작의 한계를 가중치 직접 변조로 극복.

---

## 원문 정보
- **Title**: Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models
- **Authors**: Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli, Likhit Bhogadi, Ronit Jalihal, Hemang Jain, Ponnurangam Kumaraguru
- **Venue/Repository**: Accepted at the 1st IJCAI Workshop on Safe Physical AI (SPAI), arXiv:2612.13645v1
- **Published**: 2024 (arXiv preprint)
- **URL**: [https://arxiv.org/abs/2612.13645](https://arxiv.org/abs/2612.13645)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.