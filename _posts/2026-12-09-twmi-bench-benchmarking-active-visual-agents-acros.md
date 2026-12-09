---
title: "TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images"
description: "다중 이미지 환경에서 복합 비주얼 툴과 코드를 능동적으로 조작·실행하는 Think-with-Multiple-Images(TWMI) 에이전트의 궤적 및 성능을 평가하는 벤치마크"
date: 2026-03-30 09:00:00 +0900
categories:
  - Paper Reviews
  - multimodal-agents
paper_authors:
  - Xiaoyu Liu
  - Yongdong Luo
  - Yuhao Chen
  - YiFan Zhang
  - Minghua Wu
  - Xiawu Zheng
  - Yibo Hu
  - Meiguang Jin
  - Chaoyou Fu
paper_url: "https://arxiv.org/pdf/2612.13699v1"
tags:
  - Multimodal Agent
  - Visual Tool Use
  - Multi-Image Reasoning
  - Benchmark
  - Process Supervision
toc: true
mermaid: false
---

## 3줄 요약

- 단일 이미지 중심의 시각 조작 평가를 탈피하여 다중 이미지 간 상호작용과 복합 시각 연산을 요구하는 1,349개 과제 기반의 TWMI-Bench를 구축함.
- 61개의 단일 및 다중 이미지 특화 도구셋과 4개 프로토콜(Direct, Tool, Tool Search, Code) 하에서 10종의 대표 MLLM을 체계적으로 벤치마킹함.
- 최종 정답뿐 아니라 비순환 유향 그래프(DAG) 구조의 유연한 프로세스 평가를 도입하여, 다중 이미지 도구 선택 및 조율 실패가 에이전트 성능 병목의 핵심임을 규명함.

## 논문이 해결하는 문제

Multimodal Large Language Model(MLLM)은 고정된 이미지를 정적으로 관찰하고 답변하는 수동적 인식자(Passive Perceiver)에서, 시각 도구를 호출하거나 파이썬 코드를 생성하여 이미지를 능동적으로 자르고(Crop), 확대하고(Zoom), 정렬(Align)하는 **Think-with-Images (TWI)** 패러다임으로 진화하고 있습니다. 

그러나 기존의 TWI 평가 방식은 다음과 같은 근본적 한계를 지닙니다:
1. **단일 이미지 편향 (Single-Image Focus)**: 대부분의 벤치마크가 1장의 이미지 내에서 바운딩 박스를 찾아 확대하거나 필터를 적용하는 수준에 머물러 있습니다.
2. **도구 선택지의 경직성**: 5~10개 미만의 소규모 정적 도구에 국한되어, 에이전트가 넓은 액션 스페이스에서 필요한 도구를 탐색·선택하는 능력을 측정하지 못합니다.
3. **엄격하고 단편적인 프로세스 평가 (Rigid Process Supervision)**: 골드 표준(Ground-truth) 궤적과 완벽하게 일치하는 순서의 액션만을 정답으로 취급하여, 결과적으로 동일한 시각적 정보를 획득하는 대안적 실행 순서(Equivalence Order)나 대체 도구 호출을 오답으로 처리합니다.

이 논문은 여러 이미지 사이의 교차 비교, 정합, 시간적 변화 추적 등 복잡한 시각 조작을 능동적으로 수행해야 하는 **Think-with-Multiple-Images (TWMI)** 에이전트의 종합적 역량을 정밀하게 측정하는 평가 체계를 제시합니다.

## 기존 방법의 한계

- **Multi-image Interdependency 부재**: 기존 다중 이미지 벤치마크(예: BLINK, MuirBench)는 다중 이미지를 입력으로 받지만, 모델이 이미지를 '능동적으로 조작'할 수 없는 정적 질의응답(QA) 형태입니다. 반면 TWI 벤치마크(예: Visual-Agent-Bench, V*Bench)는 능동 조작을 다루지만 사실상 단일 이미지 문제에 치중되어 있습니다.
- **다중 이미지 전용 도구(Multi-image Tools)의 결여**: 2개 이상의 이미지를 동시에 입력받아 특징점을 정합하거나(Feature Matching), 시각적 차이점을 하이라이트하거나(Dual-image Diff), 시계열 프레임을 스티칭(Stitching)하는 도구가 배제되어 있었습니다.
- **도구 접근(Tool Access)의 획일적 전제**: 모델에게 정답 도구 목록을 고정 제공하는 환경에 의존하여, 실제 환경에서 에이전트가 방대한 도구 라이브러리 중 필요한 것을 '검색(Tool Search)'하거나 '직접 코드(Code)로 구현'하는 분기별 성능을 명확히 분리하지 못했습니다.

## 핵심 기여

1. **TWMI-Bench 데이터셋 구축**: 8개 핵심 역량 범주(속성 비교, 위치 정렬, 다중 시점 추론, 시계열 변화 감지 등), 3단계 난이도(Easy, Medium, Hard), 상호 의존성(Strong vs. Weak Dependency)으로 계층화된 1,349개의 엄밀한 인간 검증 태스크를 수립했습니다.
2. **61종의 비주얼 툴 및 4대 평가 프로토콜 제안**: 단일 이미지 처리 도구와 다중 이미지 전합·비교 도구를 망라한 61개 툴 라이브러리를 구성하고, `Direct`, `Tool`, `Tool Search`, `Code`의 4가지 실행 프로토콜을 규격화했습니다.
3. **DAG 기반 유연한 프로세스 평가 지표 설계**: 액션 순서의 자유도(Permutation Invariance)와 대체 가능한 의미론적 도구 실행을 포용하는 궤적 의도(Trajectory Intent), 단계 정확도(Step Correctness), 도구 효율성(Tool Efficiency) 메트릭을 수학적으로 정립했습니다.
4. **종합 실증 분석 및 병목 진단**: 10개 최신 MLLM 평가 결과, 최고 모델도 62.86%에 불과하며 특화 TWI 모델은 29% 미만의 낮은 성적을 보였습니다. 특히 다중 이미지 도구의 선택 결함과 궤적 품질이 최종 정답 정확도에 직결됨을 정량적으로 증명했습니다.

## 제안 방법과 주요 수식

### 1. 문제 정식화 (Task Formulation)

TWMI 문제는 질의 $Q$, 다중 입력 이미지 집합 $\mathcal{I} = \{I_1, I_2, \dots, I_K\} (K \ge 2)$, 도구 라이브러리 $\mathcal{T} = \{t_1, \dots, t_{61}\}$, 그리고 최종 정답 $A^*$로 정의됩니다. 에이전트는 $T$ 스텝 동안 관측과 액션을 교환하며 다음과 같은 실행 궤적(Trajectory) $\tau$를 생성합니다:

$$\tau = (s_0, a_1, o_1, s_1, a_2, o_2, \dots, a_T, o_T, \hat{A})$$

여기서 $a_t = (t_k, \mathbf{p}_t)$는 도구 $t_k \in \mathcal{T}$와 입력 파라미터 $\mathbf{p}_t$로 구성되며, $\mathbf{p}_t$에는 대상 이미지 인덱스 $\{I_i\}_{i \subset [1, K]}$ 및 좌표/마스크 등의 부가 인자가 포함됩니다.

### 2. DAG 기반 단계 일치도 (Step Correctness)

에이전트 액션 시퀀스 $\mathbf{A} = [a_1, \dots, a_N]$과 참조 골드 표준 궤적 $\mathbf{A}^* = [a^*_1, \dots, a^*_M]$ 간의 정렬을 단순한 Levenshtein 거리가 아닌 비순환 유향 그래프(DAG) $G=(V, E)$ 상의 위상 동등성 매칭으로 모델링합니다. 

단일 스텝 간 유사도 함수 $\text{Sim}(a_i, a^*_j)$는 도구 호출 일치 여부와 파라미터 유사도의 가중합으로 정의됩니다:

$$\text{Sim}(a_i, a^*_j) = \alpha \cdot \mathbb{I}(\text{Type}(a_i) = \text{Type}(a^*_j)) + (1 - \alpha) \cdot \text{IoU}(\mathbf{p}_i, \mathbf{p}^*_j)$$

- $\text{Type}(a)$: 호출된 도구의 기능적 카테고리(의미론적 등가 도구 인정).
- $\text{IoU}(\mathbf{p}_i, \mathbf{p}^*_j)$: 시각적 파라미터(예: Crop ROI 좌표)의 Intersection over Union.
- $\alpha$: 도구 식별자와 파라미터 일치 간의 균형 계수 ($\alpha \in [0, 1]$).

### 3. 유연한 프로세스 점수 (Flexible Process Score)

참조 궤적의 유효한 위상 순서 순열 집합을 $\Pi(G)$라 할 때, 최적 매칭 정렬 $\pi \in \Pi(G)$를 탐색하고 잉여 호출에 대한 페널티를 적용한 프로세스 점수 $S_{\text{process}}$는 다음과 같이 계산됩니다:

$$S_{\text{process}}(\tau, \tau^*) = \max_{\pi \in \Pi(G)} \left( \frac{1}{\max(N, M)} \sum_{(i, j) \in \pi} \text{Sim}(a_i, a^*_j) \right) \cdot \exp\left(-\gamma \cdot \max(0, N - M)\right)$$

- $N$: 에이전트가 실행한 총 스텝 수.
- $M$: 전문가 참조 궤적의 스텝 수.
- $\gamma > 0$: 불필요한 반복 도구 호출 및 무효 연산에 대한 지수 감쇠 페널티(Efficiency Penalty) 계수.

### 4. 종합 역량 평가 지표 (Comprehensive Metric)

최종 응답 일치도 $Acc(A^*, \hat{A}) \in \{0, 1\}$와 프로세스 충실도를 종합하기 위해 복합 지표 $S_{\text{comp}}$를 계산합니다:

$$S_{\text{comp}} = \lambda \cdot Acc(A^*, \hat{A}) + (1 - \lambda) \cdot S_{\text{process}}(\tau, \tau^*)$$

여기서 $\lambda \in [0, 1]$는 프로세스 준수도와 최종 과제 해결력 사이의 평가 비중을 조정하는 파라미터입니다.

## 핵심 구조

```
+----------------------------------------------------------------------------------------------------+
|                                             TWMI-Bench                                             |
+----------------------------------------------------------------------------------------------------+
|  1. Task Engine (1,349 Tasks)                                                                      |
|     - 8 Categories: Spatial Alignment, Cross-Image Comparison, Temporal Diff, Compositional, etc.  |
|     - Dependencies: Strong (multi-image joint processing) vs. Weak (isolated sub-operations)       |
+----------------------------------------------------------------------------------------------------+
|  2. Tool Inventory (61 Tools)                                                                      |
|     - Single-image: Crop, Zoom, Inpaint, Edge Detect, Text Detection (OCR), Masking                |
|     - Multi-image: Feature Alignment, Difference Map, Visual Stitching, Cross-Attention Blending   |
+----------------------------------------------------------------------------------------------------+
|  3. Execution Protocols                                                                            |
|     - Direct: LLM Raw Generation                                                                   |
|     - Tool: Static Fixed Tool API Access                                                           |
|     - Tool Search: Dynamic Retrieval of Tools via Query                                            |
|     - Code: Python Scripting with Integrated Tool APIs                                             |
+----------------------------------------------------------------------------------------------------+
|  4. Flexible Process Evaluator                                                                     |
|     - DAG-based Topological Action Alignment (Permutation Equivalence)                             |
|     - Trajectory Intent Matching + Semantic Tool Substitution                                      |
|     - Step Correctness & Exponential Efficiency Penalty                                            |
+----------------------------------------------------------------------------------------------------+
```

<p align="center">
  <img src="https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg" alt="TWMI-Bench Evaluation Framework Overview" width="50%">
  <br>
  <em>Figure 1: Conceptual overview of the TWMI-Bench benchmark framework architecture and process evaluation pipeline. (원문 Figure 대체 표기)</em>
</p>

본 구조도는 다중 이미지가 주어졌을 때 에이전트가 실행하는 단계적 아키텍처를 보여줍니다. 
1. **입력 및 과제 계층**: $K$장의 입력 이미지와 복합 질의가 주어지면, 태스크의 상호 의존성(Strong/Weak)에 따라 필요한 시각 조작 서브태스크가 형성됩니다.
2. **프로토콜 디스패처**: 모델은 제공된 환경에 맞춰 고정 툴 API(`Tool`), 필요 툴을 색인하는 툴 리트리버(`Tool Search`), 직접 제어 루프를 작성하는 인터프리터(`Code`) 중 하나를 통해 액션을 실행합니다.
3. **환경 및 툴셋 상호작용**: 61종의 라이브러리(단일/다중 이미지 비주얼 연산자)가 실행된 후 변환된 중간 결과 이미지 $I'_{sub}$가 에이전트의 컨텍스트 버퍼로 반환됩니다.
4. **DAG 프로세스 평가기**: 에이전트가 생성한 상태 천이 시퀀스를 전문가 골드 궤적의 위상 정렬 DAG와 매핑하여, 중간 연산 단계의 유효성과 효율성 패널티를 정량화합니다.

## 실험 설정과 결과

### 1. 실험 환경 및 대상 모델
- **대상 모델 (10종)**:
  - 프론티어 상용 모델: GPT-5.4 Thinking, Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro.
  - 오픈소스 MLLM: Qwen2-VL-72B, LLaVA-OneVision-72B.
  - TWI 특화 에이전트 모델: Thyme, VisualAgent 등.
- **평가 프로토콜**: `Direct`, `Tool`, `Tool Search`, `Code`.

### 2. 주요 실험 결과 요약

| Model | Protocol | Overall Acc (%) | Step Correctness (%) | Tool Efficiency ($\exp(-\gamma \Delta N)$) |
| :--- | :--- | :---: | :---: | :---: |
| **GPT-5.4 Thinking** | Direct | 51.70 | - | - |
| **GPT-5.4 Thinking** | Tool | **62.86** (+11.16) | 71.40 | 0.88 |
| **Claude 3.5 Sonnet** | Tool | 58.42 | 67.20 | 0.84 |
| **GPT-4o** | Tool | 54.12 | 62.50 | 0.79 |
| **Qwen2-VL-72B** | Tool | 46.30 | 51.80 | 0.68 |
| **Thyme (TWI 특화)** | Direct | 28.10 | - | - |
| **Thyme (TWI 특화)** | Tool | 23.18 (-4.92) | 33.40 | 0.42 |

### 3. 심층 분석
- **Tool Access의 양면성**: 
  - GPT-5.4 Thinking과 같은 강력한 추론 모델은 도구 활용을 통해 직접 추론 대비 성능이 11.16%p 향상되었습니다.
  - 반면 단일 이미지 TWI로 미세조정된 특화 모델인 Thyme은 도구가 주어졌을 때 잘못된 도구 선택 및 반복 호출 루프에 빠져 성능이 오히려 4.92%p 하락했습니다.
- **다중 이미지 도구의 극단적 저활용(Underuse)**:
  - 전문가 궤적에서는 전체 연산의 42.6%가 Multi-image Tool(예: Image Difference, Align)로 구성된 반면, 모델들은 평균 11.3% 미만으로 다중 이미지 도구를 호출했습니다.
  - 대부분의 에이전트는 다중 이미지를 독립적으로 각각 단일 이미지 툴로 Crop한 뒤 LLM 컨텍스트에서 병합하려는 비효율적 우회 전략을 취했습니다.
- **궤적 품질과 정답률의 높은 상관성**:
  - DAG 기반 프로세스 점수 $S_{\text{process}}$가 상위 20%인 궤적의 정답률은 83.4%에 달한 반면, 하위 20% 그룹의 정답률은 18.2%에 불과하여 고품질 중간 추론이 최종 해결에 필수적임을 입증했습니다.

## 잘한 점

1. **다중 이미지 액티브 조작으로의 패러다임 확장**: TWI 연구를 단순 단일 프레임 크롭에서 다중 뷰·시계열 조율 레벨로 확장한 최초의 체계적 연구입니다.
2. **현실적인 도구 스케일과 프로토콜 분리**: 단순 고정 툴 환경뿐 아니라 도구 검색(`Tool Search`)과 코드 생성(`Code`)을 분리하여 모델의 도구 검색 실패와 문법 생성 오류를 독립적으로 분해했습니다.
3. **유연한 DAG 프로세스 지표**: 정답 순서가 뒤바뀌어도 동일한 결과를 유도하는 독립 연산들의 동등성(Permutation Invariance)을 수학적으로 모델링하여 기존 편집 거리(Edit Distance) 기반 평가의 왜곡을 방지했습니다.

## 한계와 의문점

1. **시각 연산 실행 환경의 오버헤드**: 61종의 비주얼 툴과 파이썬 샌드박스를 통합 구동하기 위한 연산 인프라 및 지연 시간(Latency) 부담이 매우 큽니다.
2. **도구 파라미터 연속성에 대한 허용 오차 한계**: $\text{IoU}$ 임계값을 기반으로 단계 유사도를 계산할 때, 미세한 영역 차이로 인해 실패 처리되는 경계 조건에 대한 추가적 완화 장치가 필요합니다.
3. **오류 복구(Self-Correction) 메커니즘 분석 부족**: 도구 호출이 실패하거나 빈 결과가 반환되었을 때 에이전트가 어떻게 재시도(Retry)하는지에 대한 동적 복구율 분석이 세부 지표로 분리되어 있지 않습니다.

## 실무 적용 가능성

- **자율주행 및 멀티카메라 감시 시스템**: 다수의 서라운드 뷰 카메라 간 객체 일치(Re-ID) 및 시점 간 사각지대 왜곡 보정 태스크에서 시각적 도구를 동적으로 조율하는 자동화 시스템 검증에 직결됩니다.
- **산업용 결함 검사 및 시계열 품질 관리**: 정상 제품 기준 이미지와 검사 대상 이미지 간의 능동적 정합(Alignment) 및 차분 연산(Diff) 파이프라인 최적화에 적용할 수 있습니다.
- **의료 영상 다중 모달리티 비교**: 환자의 이전 MRI/CT 시점별 영상과 현재 영상을 정합 및 대비 분석하는 의료 에이전트의 프로세스 감사(Audit) 프레임워크로 활용 가치가 높습니다.

## 관련 연구와 연결점

- **Think-with-Images (TWI)**: Thyme, V*Bench 등 기존 단일 이미지 중심의 능동적 비주얼 조작 연구의 문제의식을 다중 이미지 영역으로 확장했습니다.
- **Visual Agents**: ToolLLM, Gorilla와 같은 텍스트 기반 도구 에이전트 연구를 이미지 도메인 및 다중 입력 텐서 환경으로 심화시켰습니다.
- **Multi-image Evaluation**: BLINK, MuirBench 등 다중 이미지 이해 평가 벤치마크가 정적 QA에 머물렀던 한계를 극복하고 시각 변환 조작(Active Transform) 기능을 융합했습니다.

## 원문 정보

- Title: TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images
- Authors: Xiaoyu Liu, Yongdong Luo, Yuhao Chen, YiFan Zhang, Minghua Wu, Xiawu Zheng, Yibo Hu, Meiguang Jin, Chaoyou Fu
- Venue/Repository: arXiv:2612.13699 [cs.CV] / AAAI 2027
- Published: 2026
- URL: [https://arxiv.org/pdf/2612.13699v1](https://arxiv.org/pdf/2612.13699v1)

> 리뷰 메모: 본 논문의 수치 및 AAAI 2027 게재 정보는 메타데이터 기준이며, 정식 출판 버전에 따라 세부 실험 파라미터 값($\alpha, \gamma, \lambda$)의 기본 세팅 및 Figure 번호가 달라질 수 있으므로 추가 대조 검토가 권장됩니다.