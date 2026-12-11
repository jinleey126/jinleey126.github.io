---
title: "MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search"
description: "단일 이미지 기반의 얕은 텍스트 검색 우회를 탈피하여 다중 이미지 간 시각적 증거 결합과 도구 활용 능력을 엄밀히 평가하는 에이전틱 벤치마크 분석"
date: 2025-02-24 09:00:00 +0900
categories:
  - Paper Reviews
  - multimodal-agent
paper_authors:
  - Kartik Narayan
  - Tian Cao
  - Zhen Yang
  - Peng Zhou
  - Vishal M. Patel
  - Lunbo Xu
  - Xiaohui Tao
  - Zhe Gan
paper_url: "https://arxiv.org/pdf/2612.17347v1"
tags:
  - Multimodal Agent
  - Tool Use
  - Multi-Image Reasoning
  - Visual QA
  - Benchmark
toc: true
mermaid: false
---

## 3줄 요약
1. 기존 멀티모달 검색 벤치마크가 단일 이미지를 검색 쿼리 트리거로만 쓰고 이후 추론을 텍스트 도메인에 의존하던 편향을 지적합니다.
2. 1개, 2개, 3개 이미지 조건을 포괄하는 339개의 까다로운 질의로 구성된 **MI-MMSearch** 벤치마크를 구축하여 교차 이미지 시각 추론과 검색 도구 연동 성능을 정량화합니다.
3. SOTA 멀티모달 검색 에이전트들을 평가한 결과, 이미지 개수(cardinality)가 증가할수록 시각 접지(Grounding) 실패 및 계획 오류로 인해 성능이 급격히 하락함을 실증합니다.

---

## 논문이 해결하는 문제
최근 Multimodal Large Language Model(MLLM)은 웹 브라우징 및 검색 도구(Web Search Tool, Reverse Image Search 등)를 자율적으로 호출하여 질의에 답하는 멀티모달 에이전트로 확장되고 있습니다. 그러나 현재 연구 생태계에서 평가되는 "멀티모달 딥 리서치(Multimodal Deep Research)" 작업은 실질적으로 얕은 수준(shallow reasoning)에 머물러 있습니다.

대부분의 기존 태스크는 단일 이미지가 주어지면 해당 이미지의 주요 개체를 텍스트 키워드로 전환한 뒤, 이후의 모든 탐색과 논리 전개가 텍스트 엔진 내에서 완결되는 구조를 취합니다. 이로 인해 모델이 실제 이미지 세부 픽셀 간의 상호작용이나 복수의 시각 자료 간 맥락(Cross-image distributed context)을 깊이 있게 이해하지 못하더라도 정답을 맞히는 '텍스트 단축 경로(Textual Shortcut)' 현상이 발생합니다. 논문은 이러한 인위적 한계를 극복하고, 모델이 다수의 시각 증거를 능동적으로 상호참조(Cross-grounding)해야만 해결 가능한 환경을 정의합니다.

---

## 기존 방법의 한계
1. **단일 이미지 의존성(Single-Image Bias)**: 기존 MMSearch나 관련 QA 벤치마크는 주로 단일 이미지를 입력으로 설정하여, 다중 뷰(Multi-view) 비교, 시계열적 시각 변화 분석, 서로 다른 객체 간의 관계 추론을 유도하지 못합니다.
2. **시각적 단서의 조기 텍스트화(Visual-to-Text Bottleneck)**: 이미지가 단순히 검색 엔티티를 찾기 위한 힌트로만 소모되며, 복합적인 시각 속성(예: 미세한 텍스처 차이, 비정형 다이어그램 비교, 시각적 모호성 해소)을 지속해서 추적하는 에이전틱 루프가 부재합니다.
3. **취약한 멀티모달 도구 계획(Planning Failure in Multimodal Tool Use)**: 모델이 텍스트 검색 도구는 비교적 능숙하게 다루지만, 다중 이미지 입력을 분해하여 "어떤 이미지의 어떤 패치를 역이미지 검색할 것인가" 혹은 "두 이미지의 시각 차이를 보완하기 위해 어떤 텍스트를 검색할 것인가"와 같은 교차 양식 계획(Cross-modal Planning) 단계에서 심각한 병목을 보입니다.

---

## 핵심 기여
- **MI-MMSearch 벤치마크 제안**: 단일 이미지(1-image), 2개 이미지(2-image), 3개 이미지(3-image) 조건에 걸쳐 총 339개의 정밀하게 검증된 고난도 멀티모달 검색 질문을 수록했습니다.
- **단축 경로 차단 설계**: 텍스트 검색만으로는 절대 답을 유추할 수 없으며, 반드시 다중 이미지 간의 세부 시각적 차이를 교차 비교하고 외부 지식을 통합해야만 풀 수 있도록 질문을 설계했습니다.
- **이미지 기수성(Cardinality)에 따른 성능 붕괴 규명**: 최신 SOTA MLLM 기반 에이전트(GPT-4o, Claude 3.5 Sonnet, 오픈소스 에이전트 파이프라인 등)를 평가하여, 이미지 입력 개수가 증가함에 따라 계획 오류와 환각이 비약적으로 증가함을 입증했습니다.

---

## 제안 방법과 주요 수식

### 1. 다중 이미지 에이전틱 검색의 수식화 (Problem Formulation)

멀티모달 검색 에이전트는 질의 $Q$와 $K$개의 입력 이미지 집합 $\mathcal{I} = \{I_1, I_2, \dots, I_K\}$ ($K \in \{1, 2, 3\}$)를 입력받습니다. 시점 $t$에서의 환경 상태를 $\mathcal{S}_t$, 에이전트의 사고 및 실행 히스토리를 $\mathcal{H}_t = (a_1, o_1, a_2, o_2, \dots, a_{t-1}, o_{t-1})$라 할 때, 에이전트의 정책 $\pi_\theta$는 다음 수식에 따라 행동(Action) $a_t$를 생성합니다:

$$a_t \sim \pi_\theta(a_t \mid Q, \mathcal{I}, \mathcal{H}_t)$$

여기서 사용 가능한 행동 공간 $\mathcal{A}$는 다음과 같이 정의됩니다:
- $\text{TextSearch}(q_{\text{text}})$: 웹 텍스트 검색 쿼리 실행
- $\text{VisualSearch}(I_k, \text{bbox})$: 입력 이미지 $I_k$ 내부의 바운딩 박스 영역에 대한 역이미지 검색(Reverse Image Search) 또는 유사 이미지 질의
- $\text{BrowsePage}(url)$: 검색 결과 링크의 심층 본문 파싱
- $\text{Finish}(y)$: 최종 응답 $y$ 도출 및 종료

환경(Environment)은 행동 $a_t$를 받아 관측치 $o_t$를 반환합니다:

$$o_t = \text{Env}(a_t) = \begin{cases} 
\mathcal{D}_{\text{text}}, & \text{if } a_t = \text{TextSearch} \\
\mathcal{D}_{\text{vis}}, & \text{if } a_t = \text{VisualSearch} \\
\mathcal{C}_{\text{page}}, & \text{if } a_t = \text{BrowsePage}
\end{cases}$$

### 2. 교차 시각-지식 융합 목적함수

에이전트의 목표는 $T$ 스텝 이내에 환경과의 상호작용을 통해 획득한 다중 모달 컨텍스트를 활용하여 정답 레이블 $y^*$에 일치하는 출력을 내는 것입니다. 벤치마크 평가 지표는 정확도(Accuracy)로 집계되며, $N$개의 평가 데이터셋에 대해 다음과 같이 정량화됩니다:

$$\text{Acc} = \frac{1}{N} \sum_{i=1}^{N} \mathbb{I}(\hat{y}_i = y_i^*)$$

이때 데이터셋 구성은 이미지 기수 $K \in \{1, 2, 3\}$에 따라 서브셋으로 분할 평가되어, 기수 증가에 따른 성능 감쇄율 $\Delta_{K \to K'}$를 측정합니다:

$$\Delta_{1 \to K} = \frac{\text{Acc}_{K\text{-image}} - \text{Acc}_{1\text{-image}}}{\text{Acc}_{1\text{-image}}} \times 100 \quad (K > 1)$$

이 수치는 단순한 지식 부족이 아닌, 시각 컨텍스트가 분산(Distributed visual evidence)되었을 때 에이전트가 겪는 추론 붕괴 정도를 명확히 보여줍니다.

---

## 핵심 구조

아래 다이어그램은 논문에서 제시하는 MI-MMSearch의 핵심 아키텍처 및 에이전트 추론 루프의 개념적 데이터 흐름을 도식화한 것입니다.

```
       [Input: Query Q + Multi-Images {I_1, I_2, ..., I_K}]
                              │
                              ▼
            ┌──────────────────────────────────┐
            │   MLLM Agent Controller (Policy) │
            │      - Cross-Image Grounding     │
            │      - Strategic Planning        │
            └─────────────────┬────────────────┘
                              │ Action a_t
             ┌────────────────┼────────────────┐
             ▼                ▼                ▼
     [Visual Search]    [Text Search]    [Browse Page]
      (BBox / Patch)     (Keywords)       (Deep Crawl)
             │                │                │
             └────────────────┼────────────────┘
                              ▼
                  [Observation Buffer o_t]
                              │
                              ▼
               (Loop until Terminal Condition)
                              │
                              ▼
            [Multi-Image Evidence Verification]
                              │
                              ▼
                     [Final Prediction y]
```

![MI-MMSearch Benchmark and Agent Pipeline](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)
*Figure 1: MI-MMSearch의 에이전틱 검색 프레임워크 개요 (자료: arXiv 시스템 참조용 링크)*

> *참고:* 원문의 시스템 구조도(Figure 1)는 복수의 이미지 입력($I_1, I_2, I_3$)이 주어졌을 때, 에이전트가 각 이미지의 세부 영역을 선택적으로 분할(Crop)하여 역이미지 검색을 수행하고, 도출된 엔티티 텍스트를 상호 검증한 뒤 웹 텍스트 브라우징을 통해 최종 해답을 찾아가는 멀티턴(Multi-turn) 순환 과정을 상세히 묘사하고 있습니다.

---

## 실험 설정과 결과

### 1. 실험 환경 및 베이스라인 모델
- **데이터셋 구성**: 총 339개 인스턴스 (1-image, 2-image, 3-image 균형 배치)
- **비교 대상 모델**:
  - Closed-source SOTA: GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro 기반 ReAct/Search 에이전트
  - Open-source MLLM: Qwen2-VL-72B-Instruct, Llama-3.2-Vision 기반 에이전트
- **도구 세팅**: Google Search API, Reverse Image Search Engine, Puppeteer 기반 웹 리더기 탑재

### 2. 주요 실험 결과 요약
- **기수성(Cardinality) 증가에 따른 성능 급락**:
  - 모든 모델에서 $K=1 \to K=2 \to K=3$으로 갈수록 성능이 단조 감소하는 경향이 뚜렷하게 관찰되었습니다.
  - GPT-4o 및 Claude 3.5 Sonnet조차 1-image 설정 대비 3-image 설정에서 정확도가 약 25%~35% 이상 상대적으로 급감했습니다.
- **오픈소스 모델의 한계**:
  - Qwen2-VL 계열 모델은 단일 이미지 검색에서는 경쟁력 있는 성과를 보였으나, 2개 이상의 이미지가 주어졌을 때 도구 호출 파라미터(JSON 포맷 및 인자 생성) 오류와 이미지 간 문맥 혼선(Context mixing)으로 인해 에이전트 루프를 정상 완주하지 못하는 빈도가 높았습니다.
- **오류 분석(Error Analysis)**:
  - 주된 실패 원인은 ① 서로 다른 이미지에 나타난 객체의 동일성 판별 실패(Visual disambiguation error, 41%), ② 불필요하거나 반복적인 텍스트 쿼리 루프(Search loop stagnation, 33%), ③ 검색 결과와 이미지 패치 간의 불일치 무시(Hallucinatory integration, 26%)로 분류되었습니다.

---

## 잘한 점
- **벤치마크 설계의 정밀성**: 단순히 인터넷에서 수집한 이미지 쌍을 나열한 것이 아니라, "시각적 단서의 결합 없이는 텍스트 검색 엔진만으로 풀 수 없는" 문제 정의를 엄격하게 필터링하여 데이터 오염 및 지름길 추론(Shortcut)을 효과적으로 차단했습니다.
- **실제적인 복합 도구 추론 평가**: 텍스트 검색만 수행하던 기존 시스템의 나태한 동작을 정면으로 타격하며, 시각 도구(Visual Tool)와 텍스트 도구(Textual Tool) 간의 오케스트레이션 성능을 측정하는 지표를 체계화했습니다.

---

## 한계와 의문점
- **데이터셋 규모의 제한성**: 고품질 검증을 거쳤으나 전체 질의 수가 339개로 다소 작아, 세부 도메인별(의료, 공학, 문화재, 자연환경 등) 세부 분석 시 통계적 유의성이 다소 약화될 수 있습니다.
- **실시간 웹 환경의 비결정성(Non-determinism)**: 실시간 웹 검색 엔진의 인덱싱 변동에 따라 시점에 따른 벤치마크 재현성 편차가 발생할 수 있으므로, 고정된 웹 캐시 환경(Offline Web Snapshot) 구축에 대한 상세한 가이드가 보강될 필요가 있습니다.

---

## 실무 적용 가능성
- **엔터프라이즈 멀티모달 포털 구축**: 특허 분석(도면 간 비교), 이커머스 상품 위조 판별(정품 사진과 가품 사진, 매뉴얼의 다각도 비교 검색), 보험 손해 사정(사고 전/후/수리 견적서 이미지 대조) 등 복수의 시각 자료를 동시에 조사해야 하는 산업용 딥 리서치 에이전트에 직접적인 평가 및 개발 가이드를 제공합니다.
- **에이전트 라우팅 전략 개선**: 다중 이미지가 들어왔을 때 단일 턴으로 모든 이미지를 컨텍스트에 욱여넣는 대신, 이미지를 개별 에이전트 워커에게 분배하고 취합하는 분산 에이전트(Multi-agent) 워크플로우 설계의 필요성을 시사합니다.

---

## 관련 연구와 연결점
- **MMSearch / WebQA**: 단일 이미지 또는 텍스트 중심 검색 벤치마크를 다중 이미지 심층 탐색 도메인으로 확장.
- **ReAct & Toolformer**: 텍스트 액션 공간을 역이미지 검색 및 시각 크롭핑(Visual Cropping) 기반 도구 호출로 일반화.
- **Multi-image MLLM (MantIS, BLINK)**: 다중 이미지 정적 VQA 벤치마크를 능동적 검색 에이전트(Agentic Search) 패러다임으로 진화시킴.

---

## 원문 정보
- **Title**: MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search
- **Authors**: Kartik Narayan, Tian Cao, Zhen Yang, Peng Zhou, Vishal M. Patel, Lunbo Xu, Xiaohui Tao, Zhe Gan
- **Venue/Repository**: arXiv
- **Published**: 2024 (arXiv preprint) *(검토 노트: 정확한 정식 출판 학회 및 arXiv ID 세부 버전은 향후 릴리즈 시점 확인 필요)*
- **URL**: [https://arxiv.org/pdf/2612.17347v1](https://arxiv.org/pdf/2612.17347v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.