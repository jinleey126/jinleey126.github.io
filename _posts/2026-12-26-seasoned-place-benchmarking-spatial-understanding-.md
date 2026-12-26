---
title: "Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots"
description: "장기 거주 환경에서 시간적 규칙성과 사용자 활동(Event)이 객체 재배치에 미치는 영향을 평가하는 실세계 멀티모달 공간 이해 벤치마크"
date: 2024-12-25 09:00:00 +0900
categories:
  - Paper Reviews
  - robotics
paper_authors:
  - Jonguk Cheon
  - Jeonghwa Heo
  - Seokjin Park
  - Yeonsoo Park
  - Gyeongrak Choe
  - H. Jin Kim
  - Youngseok Jang
paper_url: "https://arxiv.org/pdf/2612.41439v1"
tags:
  - Spatial AI
  - Embodied AI
  - Lifelong Robotics
  - 3D Scene Understanding
  - Object State Tracking
toc: true
mermaid: false
---

## 3줄 요약

1. 장기간 동일 환경에서 작동하는 자율 로봇(Seasoned Robot)이 사용자 활동과 시간 경과에 따라 동적으로 변화하는 3D 공간을 이해할 수 있도록 설계된 실세계 벤치마크 **Seasoned Place**(180개 시계열 세션, 362개 객체 인스턴스, 정밀 센서 및 활동 어노테이션)를 제안합니다.
2. 공간 히스토리 구축, 3D 변화 감지 및 맵핑, 미래 객체 상태 예측, 목표 지향 활동 추론을 포괄하는 5가지 핵심 태스크를 정의하여 시간적 규칙성(Temporal Routine)과 사용자 활동 맥락(Event Context)의 영향을 분리 측정합니다.
3. 정형화된 루틴이 깨진 환경에서 LLM 기반 물체 위치 예측 시 활동(Event) 맥락을 주입하면 변화된 객체의 수납처(Receptacle) 예측 정확도가 39.5%에서 79.9%로 대폭 향상됨을 실증하였습니다.

---

## 논문이 해결하는 문제

전통적인 로보틱스 및 3D 비전 연구는 주로 단일 시점의 정적(Static) 3D 환경을 스캔한 데이터셋(예: ScanNet, Matterport3D)을 기반으로 발전해 왔습니다. 그러나 가정이나 오피스 같은 실생활 공간에 장기 배치(Long-term deployment)되는 로봇은 다음과 같은 문제에 직면합니다:

- **객체 상태의 지속적 가변성(Dynamic Disarrangement):** 사용자의 일상 활동(식사, 청소, 업무 등)에 따라 물품의 위치, 기립 상태, 수납처가 지속적으로 변합니다.
- **시간적 주기성과 비정형적 이벤트의 혼재:** 일정한 시간대(예: 아침 출근 전)에 발생하는 반복적 루틴이 존재하는 반면, 불규칙한 이벤트(예: 주말 파티, 가구 재배치)에 의해 위치가 급변할 수 있습니다.
- **인과적 연결고리의 부재:** 기존 다중 세션 데이터셋은 "A 위치에서 B 위치로 이동했다"는 기하학적 차이만 기록할 뿐, "사용자가 어떤 활동을 수행했기에 이동했는가"에 대한 인과적 이벤트 주석이 결여되어 있습니다.

본 논문은 로봇이 오랜 기간 공간에 머물며 축적한 관측 이력(History)과 사용자의 행동(Event)을 결합하여 공간 상태를 추론하는 **'숙련된 로봇(Seasoned Robot)'** 관점의 벤치마크 구축을 목표로 합니다.

---

## 기존 방법의 한계

1. **단일 세션 중심 3D 데이터셋의 한계**
   - ScanNet, SUN RGB-D 등은 단일 타임스탬프 스냅샷에 의존하므로, 시간에 따른 객체 라이프사이클이나 재방문(Re-visit) 시 상태 변화를 학습할 수 없습니다.
2. **다중 세션 데이터셋의 인과 정보 부재**
   - 3RScan, Rio, ARKitScenes와 같은 다중 방문 3D 데이터셋은 시간차를 둔 스캔을 제공하지만, 세션 수가 제한적이며 물체 이동을 유발한 인간의 활동(Human activity/event context) 라벨이 전혀 없습니다.
3. **가상 시뮬레이터(Synthetic Environments)의 Sim-to-Real Gap**
   - VirtualHome, AI2-THOR 등은 장기 인터랙션을 모사할 수 있으나, 정밀한 센서 노이즈(RGB-D 드리프트, LiDAR 반사 왜곡), 물리적 가려짐(Occlusion), 복잡한 실세계 기하학 구조를 온전히 반영하지 못합니다.

---

## 핵심 기여

- **Seasoned Place 벤치마크 공개:** 실내 2개 공간(Room 1, Room 2)에서 수집된 180개의 연속 시계열 세션, 362개의 고유 객체 인스턴스에 대한 멀티모달(RGB-D, LiDAR, IMU) 데이터와 6DoF 포즈, 정밀 메쉬를 제공합니다.
- **정밀한 Persistent Object & Event Annotation:** 180개 세션 전체에 걸쳐 일관된 글로벌 인스턴스 ID를 부여하고, 세션 간 객체 상태 변화의 원인이 되는 사용자 활동(Event)을 텍스트 및 범주형으로 상세히 라벨링했습니다.
- **5단계 공간 추론 태스크 정의:**
  1. *Cross-session Object Association* (다중 세션 인스턴스 매칭)
  2. *Active Change Mapping* (상태 변화 영역 감지 및 3D 맵 업데이트)
  3. *Future Object State Prediction* (시간 및 이벤트 기반 객체 위치/상태 예측)
  4. *Goal-driven Event Inference* (물체 위치 변화 관측을 통한 과거 활동 추론)
  5. *Activity-conditioned State Estimation* (특정 활동 후 최종 공간 배치 예측)
- **시간 규칙성과 활동 맥락의 분리 평가:** 일상 루틴에서는 단순 타임스탬프(Time)만으로도 유의미한 예측이 가능하지만, 루틴이 붕괴된 비정형 시나리오에서는 이벤트(Event) 맥락이 성능을 좌우한다는 점을 실험적으로 증명했습니다.

---

## 제안 방법과 주요 수식

### 1. 공간 히스토리와 상태의 수학적 정식화

연속된 $T$개의 세션을 $\mathcal{S} = \{S_1, S_2, \dots, S_T\}$라 할 때, 임의의 세션 $S_t$는 타임스탬프 $\tau_t$, 다중 센서 관측 시퀀스 $\mathcal{O}_t = \{I_t, D_t, L_t\}$ (각각 RGB, Depth, LiDAR), 직전 세션 $S_{t-1}$과 $S_t$ 사이에 발생한 사용자 활동 이벤트 집합 $\mathcal{E}_t$, 그리고 공간 내 존재하는 $N_t$개의 객체 상태 집합 $\mathcal{X}_t$로 정의됩니다.

$$\mathcal{X}_t = \{x_{t,i}\}_{i=1}^{N_t}, \quad x_{t,i} = \left(c_i, \mathbf{T}_{t,i}, \mathcal{M}_i, r_{t,i}\right)$$

여기서 $c_i$는 인스턴스 $i$의 의미론적 클래스, $\mathbf{T}_{t,i} \in \mathrm{SE}(3)$는 월드 좌표계 기준 6DoF 포즈, $\mathcal{M}_i$는 고유 3D 메쉬 형상, $r_{t,i} \in \mathcal{R}$은 해당 객체가 놓인 지지 평면/수납처(Receptacle ID)를 의미합니다.

### 2. 미래 객체 상태 예측 모델링 (Object State Prediction)

로봇이 과거 세션들로부터 축적한 공간 히스토리 $\mathcal{H}_{<t} = \{(\mathcal{X}_k, \tau_k, \mathcal{E}_k)\}_{k=1}^{t-1}$를 보유하고 있을 때, 특정 시점 $\tau_t$와 이벤트 $\mathcal{E}_t$ 조건 하에서 객체 $i$의 수납 위치 $r_{t,i}$ 및 포즈 $\mathbf{T}_{t,i}$를 예측하는 사후 확률 분포는 다음과 같이 정식화됩니다:

$$P(x_{t,i} \mid \mathcal{H}_{<t}, \tau_t, \mathcal{E}_t) = \underbrace{P(r_{t,i} \mid \mathcal{H}_{<t}, \tau_t, \mathcal{E}_t)}_{\text{Receptacle Selection}} \cdot \underbrace{P(\mathbf{T}_{t,i} \mid r_{t,i}, \mathcal{H}_{<t}, \tau_t, \mathcal{E}_t)}_{\text{6DoF Pose Regression}}$$

활동 이벤트 $\mathcal{E}_t$가 주어지지 않은 일반적인 상황에서는 시간적 사전 확률(Temporal Prior)에 의존합니다:

$$P(x_{t,i} \mid \mathcal{H}_{<t}, \tau_t) = \sum_{e \in \Omega_{\mathcal{E}}} P(x_{t,i} \mid \mathcal{H}_{<t}, e) P(e \mid \tau_t)$$

- $\Omega_{\mathcal{E}}$는 가능한 사용자 활동 이벤트 공간입니다.
- 평상시에는 $P(e \mid \tau_t)$(특정 시간대에 특정 행동을 할 확률)의 엔트로피가 낮아 시간 정보만으로 높은 예측력을 보이지만, 루틴이 깨지면 $P(e \mid \tau_t)$가 균등 분포에 가까워져 직접적인 $\mathcal{E}_t$ 관측 없이는 예측 오차가 급증하게 됩니다.

### 3. 포즈 평가 손실 및 메트릭

예측된 6DoF 포즈 $\hat{\mathbf{T}} = [\hat{\mathbf{R}} \mid \hat{\mathbf{t}}]$와 참값 $\mathbf{T}^* = [\mathbf{R}^* \mid \mathbf{t}^*]$ 사이의 오차는 이동 변위 유클리드 거리와 회전 측지 거리(Geodesic distance)로 측정됩니다:

$$\mathcal{L}_{\text{trans}} = \|\hat{\mathbf{t}} - \mathbf{t}^*\|_2$$

$$\mathcal{L}_{\text{rot}} = \arccos \left( \frac{\mathrm{Tr}(\hat{\mathbf{R}}^T \mathbf{R}^*) - 1}{2} \right)$$

수납 위치(Receptacle) 분류에 대해서는 Top-1 정확도(Top-1 Accuracy)를 메인 메트릭으로 사용합니다.

---

## 핵심 구조

<figure style="text-align: center; margin: 1.5em 0;">
  <img src="https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg" alt="Seasoned Place Conceptual Architecture" style="max-width: 80%; height: auto;" />
  <figcaption style="font-size: 0.85em; color: #555; margin-top: 0.5em;">[검토 안내: arXiv 기본 로고가 연결되어 있으므로, 프로덕션 배포 시 논문 Figure 1 또는 Figure 2의 'Seasoned Place 데이터셋 수집 파이프라인 및 태스크 분류 다이어그램'으로 교체 필요]</figcaption>
</figure>

### 아키텍처 및 데이터 흐름 상세 기술

논문에서 제안하는 벤치마크의 전체 파이프라인은 세 가지 주요 스테이지로 구성됩니다:

1. **Multi-Modal Data Acquisition & Reconstruction (데이터 수집 및 복원):**
   - 로봇 핸드헬드/플랫폼 센서 셋업(Ouster LiDAR, Intel RealSense RGB-D, IMU)을 통해 각 방에서 180번의 독립적인 스캔을 수행합니다.
   - SLAM 및 3D Surface Reconstruction을 통해 세션별 조밀한 전역 메쉬(Global Mesh)를 생성하고 정밀 정렬을 수행합니다.
2. **Persistent Association & Annotation Pipeline (일관된 인스턴스 추적 및 라벨링):**
   - 세션 간(Inter-session) 동일 객체에 고유 식별자(Persistent Instance ID)를 할당합니다.
   - 각 세션 사이에 사용자가 수행한 인터랙션(예: "책을 읽고 테이블에 둠", "청소기로 바닥 청소")을 텍스트 및 정형화된 Action-Object-Target 트리플렛 형태의 이벤트 $\mathcal{E}_t$로 주석화합니다.
3. **Reasoning & Benchmarking Interface (추론 벤치마크 인터페이스):**
   - 수집된 세션 히스토리를 텍스트 기반 시계열 로그(LLM/VLM용) 및 3D Point Cloud/Bounding Box 시퀀스(3D 모델용)로 변환하여 5가지 다운스트림 태스크 모델에 입력합니다.

---

## 실험 설정과 결과

### 실험 셋업
- **공간 구성:** Room 1(오피스/연구실 환경), Room 2(주거/원룸 환경).
- **규모:** 총 180개 세션(각 방 90개 세션), 362개 고유 인스턴스, 40개 이상의 Receptacle 카테고리.
- **평가 모델:**
  - LLM/VLM 기반 에이전트: GPT-4o, Claude 3.5 Sonnet, Llama-3-70B.
  - 3D 표현 기반 모델: ScanNet 기반 사전학습 검출기 + Multi-view Matching.

### 주요 정량적 결과

#### 1. Future Object State Prediction (객체 수납처 Receptacle 정확도, %)

| 입력 조건 (Condition) | 전체 객체 (All Objects) | 변화된 객체 (Changed Objects) |
| :--- | :---: | :---: |
| History Only | 72.4% | 24.1% |
| History + Time ($\tau_t$) | 78.6% | 39.5% |
| History + Event ($\mathcal{E}_t$) | 89.2% | 71.8% |
| **History + Time + Event** | **92.5%** | **79.9%** |

- **루틴 기반 정적 물체:** 이동하지 않는 대다수의 물체는 단순 History 또는 History + Time만으로도 70% 이상의 높은 정확도를 보입니다.
- **상태 변화 객체(Changed Objects):** 실제로 사용자의 손을 타서 위치가 이동한 객체들의 경우, Time 정보만 추가했을 때는 정확도가 39.5%에 불과했으나, 사용자 활동(Event) 맥락을 주입했을 때 **79.9%**로 급상승(약 40.4%p 증가)하였습니다.

#### 2. Goal-driven Event Inference
- 객체의 위치 변화량$(\Delta \mathbf{T})$만 관측하고 "사용자가 어떤 활동을 했는가"를 역추론하는 태스크에서, VLM/LLM은 주요 도구(예: 컵, 노트북)의 위치 전이를 기반으로 73.1%의 정확도로 사용자 활동 범주를 유추해 냈습니다.

---

## 잘한 점

- **실제 세계 기반의 장기 시계열 구축:** 합성(Synthetic) 데이터가 아닌 실제 물리 공간에서 180회에 걸친 정밀 계측을 완수하여 실세계 센서 노이즈와 현실적인 인간 행동 패턴을 고스란히 담아냈습니다.
- **Temporal Routine과 Event Context의 상호작용 규명:** 단순 시간 경과에 따른 통계적 위치 추론과 행동 기반 인과 추론의 성능 한계를 정량적으로 비교 분석하여, 실내 서비스 로봇 설계 시 어떤 모달리티가 언제 필수적인지를 명확히 제시했습니다.
- **확장 가능한 태스크 디자인:** 객체 추적(Low-level 3D)부터 에이전트 추론(High-level LLM reasoning)까지 유기적으로 연결된 5대 벤치마크 태스크를 구성하여 다양한 로보틱스 서브필드의 연구자들이 활용할 수 있도록 했습니다.

---

## 한계와 의문점

- **환경 스케일의 제한성:** 2개의 방(Rooms)에서 수집되었으므로, 공간의 기하학적 다양성(다양한 주거 양식, 다층 구조 등) 측면에서 일반화(Generalization) 성능을 완벽히 검증하기에는 데이터셋의 공간적 다양성이 다소 제한적입니다.
- **센서 스캔 시점의 이산성(Discreteness):** 인간의 행동이 진행되는 실시간 연속 스트림이 아니라, 행동이 완료된 전/후 정적 상태(Pre-event / Post-event snapshot) 위주로 스캔이 수행되어 동적 인간-로봇 상호작용(HRI) 도중의 실시간 궤적 예측에는 추가 연구가 필요합니다.
- **프라이버시 및 실시간 주석 이슈:** 실제 가정에서 180세션 수준의 Event Annotation을 획득하기 위해서는 상시 비전 모니터링이 필요한데, 프라이버시 침해 문제 없이 이를 자가 지도(Self-supervised) 방식으로 획득할 방안에 대한 고민이 더 요구됩니다.

---

## 실무 적용 가능성

- **가정용 청소 및 정리 로봇 (Home Tidying Robots):**
  - "퇴근 후 책상 위에 어지럽혀진 물건들"을 정리할 때, 단순히 원래 자리(디폴트 위치)로 되돌리는 것이 아니라 사용자의 최근 활동 맥락(예: "내일도 재택근무 예정")에 맞춰 적절한 임시 수납처를 선택하는 지능형 정리 알고리즘에 직접 활용될 수 있습니다.
- **스마트 홈 및 앰비언트 AI (Ambient Assisted Living):**
  - 고령자의 일상 물품 위치 변화를 감지하여 비정상적인 루틴(낙상, 약물 복용 망각 등)을 역추론하는 헬스케어 모니터링 시스템 구축에 유용합니다.

---

## 관련 연구와 연결점

- **3RScan & Rio:** 다중 방문 기반 3D 변화 감지(Change Detection) 연구를 계승하되, 인간의 '행동(Activity)'이라는 인과적 의미 정보를 결합하여 Scene Graph의 동적 진화 연구로 확장했습니다.
- **ConceptGraphs & SayPlan:** LLM/VLM을 활용한 오픈보캐블러리 3D 시맨틱 맵 구축 흐름 속에서, 정적 맵을 넘어 시간에 따라 갱신되는 'Spatial-Temporal Episodic Memory'의 필요성을 입증하는 벤치마크 역할을 합니다.

---

## 원문 정보

- **Title:** Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots
- **Authors:** Jonguk Cheon, Jeonghwa Heo, Seokjin Park, Yeonsoo Park, Gyeongrak Choe, H. Jin Kim, Youngseok Jang
- **Venue/Repository:** arXiv (arXiv:2612.41439v1) / Project page: [https://seasoned-place.github.io](https://seasoned-place.github.io)
- **Published:** 2024 (arXiv preprint)
- **URL:** [https://arxiv.org/pdf/2612.41439v1](https://arxiv.org/pdf/2612.41439v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.