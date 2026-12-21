---
title: "Villanova-2B: European Open Multilingual and Multimodal Language Models"
description: "유럽 5개 언어에 최적화된 2.4B 파라미터 기반 완전 오픈 소스 텍스트 및 시각-언어 모델 패밀리인 Villanova-2B의 파이프라인 및 라이선스 감사 아키텍처"
date: 2026-03-30 09:00:00 +0900
categories:
  - Paper Reviews
  - multimodal-llm
paper_authors:
  - Stefano Simonazzi
  - Kamyar Zeinalipour
  - Matteo Gabburo
  - Daniela Baiamonte
  - Elena Fano
  - Andrea Zugarini
paper_url: "https://arxiv.org/abs/2612.31152"
tags:
  - Multilingual LLM
  - Vision-Language Model
  - Open Source
  - LLaVA
  - Data Licensing
toc: true
mermaid: false
---

## 3줄 요약

- 유럽 주요 5개 언어(영어, 독일어, 프랑스어, 이탈리아어, 스페인어)를 대상으로 4.4조(Trillion) 토큰을 3단계에 걸쳐 사전 학습한 2.4B 파라미터 기반 오픈 소스 파운데이션 모델 패밀리입니다.
- 독점 모델(Proprietary models)의 사용 약관(ToS) 위반 소지가 있는 합성 데이터를 철저히 배제하고, 허용적 라이선스(Permissive open-weight) 기반 모델로만 재생성(Regeneration) 및 감사를 거쳐 상업적 활용성을 극대화했습니다.
- 동일 규모(Sub-3B) 오픈 모델 중 다국어 벤치마크 최고 성능을 달성하였으며, 2단계 LLaVA 스타일 학습 방식을 채택한 비전-언어 모델(Villanova-2B-VL)까지 일관된 오픈 라이선스 파이프라인으로 구축했습니다.

## 논문이 해결하는 문제

대규모 언어 모델(LLM)과 비전-언어 모델(VLM)의 발전은 영어 중심 및 폐쇄형 독점 API 시스템에 편중되어 있습니다. 유럽 연합(EU) 내 다양한 국가 언어(특히 이탈리아어, 독일어, 프랑스어, 스페인어 등)는 데이터 볼륨 및 어휘집(Tokenizer) 최적화 측면에서 소외되어 왔으며, 이는 디지털 주권 및 연구 재현성을 저해합니다. 

더욱이 많은 오픈 가중치(Open-weight) 모델들이 미세 조정(SFT) 및 사전 학습 과정에서 OpenAI, Anthropic 등 독점 상용 LLM의 출력 데이터(Distillation/Synthetic data)를 무단으로 사용하여 서비스 약관(ToS) 위반 및 잠재적 지식재산권 분쟁 위험을 안고 있습니다. 본 논문은 이러한 라이선스 오염(Data licensing contamination) 문제를 정면으로 해결하고, 2.4B 파라미터라는 효율적인 연산 규모에서 완전한 상업적·학술적 재사용이 가능한 다국어 텍스트 및 멀티모달 모델 파이프라인을 제시합니다.

## 기존 방법의 한계

1. **소형 모델의 다국어 전이 성능 저하**: 3B 이하 소형 언어 모델(SLM)은 매개변수 용량(Parameter capacity) 한계로 인해 영어를 제외한 타 언어 토큰 처리 시 성능 저하 및 다국어 간 간섭 현상이 심하게 발생합니다.
2. **합성 데이터의 라이선스 비호환성**: 오픈 커뮤니티에서 널리 쓰이는 SFT 데이터셋(예: ShareGPT, UltraFeedback 파생 데이터 등)의 상당수는 상업적 경쟁 모델 학습을 명시적으로 금지하는 상용 API 모델로부터 생성되었습니다.
3. **유럽 언어 멀티모달 자원의 부재**: 기존 경량 VLM(예: SmolVLM, LLaVA 계열)은 시각 토큰 프로젝션과 지시 튜닝 단계에서 영어가 압도적인 비중을 차지하여, 문서 VQA나 다국어 차트 이해와 같은 실무 작업에서 비영어권 성능이 급격히 저하됩니다.

## 핵심 기여

1. **Villanova-2B-Base**: 5개 유럽 언어 코퍼스를 체계적으로 혼합하여 3단계 점진적 커리큘럼(3 sequential phases)을 통해 4.4조 토큰을 사전 학습한 2.4B 베이스 모델 구축.
2. **완전한 라이선스 감사(Licensing Audit) 및 SFT 데이터 재생성**: 170만 건(1.7M)의 다국어 지시-응답 쌍 중 독점 상용 API 생성 데이터를 전수 감사하여 제거하고, Apache 2.0 등 허용적 라이선스를 가진 오픈 모델을 통해 재구축.
3. **Villanova-2B-VL**: 사전 학습된 베이스 LLM과 비전 인코더를 결합하여 다국어 일반 VQA, 문서 이해(DocVQA), 다이어그램 분석 능력을 갖춘 2단계 LLaVA 파이프라인 완성.
4. **소형 모델 최고 수준(SOTA) 달성**: 동일 매개변수 규모의 완전 오픈 모델 대비 다국어 종합 벤치마크에서 선도적 성능 입증 및 전체 체크포인트 공개.

## 제안 방법과 주요 수식

### 1. 3단계 사전 학습 커리큘럼 (Sequential Pre-training)
2.4B 파라미터 백본 모델은 총 4.4T 토큰을 소비하며 세 단계로 나뉘어 최적화됩니다.

- **Phase 1 (일반 웹 데이터 대규모 주입)**: 대규모 다국어 웹 크롤링 데이터(FineWeb 등 가공본)를 중심으로 일반적인 언어 표현력 및 기본 추론 능력을 확보합니다.
- **Phase 2 (고품질 도메인 및 언어 균형 조정)**: 코드, 수학, 고품질 백과사전 텍스트 및 5개 유럽 언어(EN, DE, FR, IT, ES)의 비율을 상향 조정합니다.
- **Phase 3 (어닐링 및 컨텍스트 확장)**: 학습률(Learning Rate)을 감쇠(Decay)시키며 고품질 합성 데이터 및 긴 문맥 데이터를 투입하여 수렴 품질을 극대화합니다.

사전 학습의 표준 자기회귀 언어 모델링 손실 함수는 다음과 같습니다:

$$\mathcal{L}_{\text{LM}}(\theta) = -\frac{1}{T} \sum_{t=1}^{T} \log P_\theta(x_t \mid x_{<t})$$

여기서 $\theta$는 2.4B 트랜스포머 디코더의 가중치이며, $x_t$는 시퀀스의 $t$번째 토큰을 나타냅니다. 다국어 토큰 샘플링 확률 $p_l$은 언어 $l$의 말뭉치 크기 $S_l$에 대해 지수 평활화(Exponential smoothing) 기법을 적용합니다:

$$p_l \propto S_l^{\alpha}$$

($\alpha \in (0, 1]$는 데이터 크기가 큰 영어로의 과도한 편향을 방지하는 혼합 지수 파라미터입니다.)

### 2. 라이선스 감사(Licensing Audit) 및 지시 튜닝(SFT)
기존 공개 SFT 데이터셋 내에 포함된 독점 모델 파생 토큰을 식별하기 위해 데이터 계보(Lineage) 추적 및 필터링을 수행합니다. 결손된 지시 데이터는 허용적 오픈 가중치 모델(Permissively licensed open-weight LLMs)을 프롬프팅하여 응답을 재생성(Regeneration)합니다. 1.7M 규모의 SFT 데이터셋에 대해 패딩 토큰과 시스템 프롬프트를 마스킹한 후 응답 부분에 대해서만 교차 엔트로피 손실을 계산합니다:

$$\mathcal{L}_{\text{SFT}}(\theta) = -\sum_{i \in \mathcal{Y}} \log P_\theta(y_i \mid \mathbf{x}_{\text{prompt}}, y_{<i})$$

### 3. 멀티모달 확장 (Villanova-2B-VL)
비전 모델은 LLaVA 패러다임을 따르는 2단계 정렬을 채택합니다. 입력 이미지 $I$는 사전 학습된 비전 인코더(Vision Transformer)에 의해 패치 임베딩 $\mathbf{Z}_v \in \mathbb{R}^{N_v \times d_v}$로 인코딩됩니다. 2계층 다층 퍼셉트론(MLP) 프로젝터 $\mathbf{W}_{\text{proj}}$는 이를 언어 모델의 임베딩 차원 $d_{\text{LM}}$으로 변환합니다:

$$\mathbf{H}_v = \text{GELU}(\mathbf{Z}_v \mathbf{W}_1 + \mathbf{b}_1)\mathbf{W}_2 + \mathbf{b}_2 \in \mathbb{R}^{N_v \times d_{\text{LM}}}$$

- **Stage 1 (Feature Alignment)**: 비전 인코더와 LLM 백본을 고정(Freeze)하고 프로젝터 $\mathbf{W}_{\text{proj}}$만 학습하여 시각 특징과 텍스트 공간을 정렬합니다.
- **Stage 2 (Multimodal Multilingual Instruction Tuning)**: LLM 가중치와 프로젝터를 함께 언프리즈(Unfreeze)하여 일반 VQA, 다국어 문서 이해, 다이어그램 파싱 태스크를 다국어로 동시 학습합니다:

$$\mathcal{L}_{\text{VLM}}(\theta_{\text{LM}}, \mathbf{W}_{\text{proj}}) = -\sum_{j=1}^{M} \log P(y_j \mid \mathbf{H}_v, \mathbf{x}_{\text{text}}, y_{<j})$$

## 핵심 구조

```
[다국어/멀티모달 통합 파이프라인]

1. 텍스트 파이프라인:
[4.4T 토큰 (EN/DE/FR/IT/ES)] 
         ↓
  Phase 1 (Web) → Phase 2 (Curated Multi) → Phase 3 (Annealing)
         ↓
[Villanova-2B-Base]
         ↓  + 1.7M Audited Multilingual SFT Data
[Villanova-2B-Instruct]

2. 비전-언어 파이프라인:
[Image Input] ──> [Vision Encoder] ──> [MLP Projector] ──┐
                                                           ├─> [Villanova-2B-VL]
[Text Prompt] ───────────────────────────────────────────┘
```

> **도해 안내 (Figure 1: Villanova-2B Overview & Development Pipeline)**:
> 논문의 전반적 아키텍처 다이어그램은 상단과 하단으로 구분되어 있습니다. 상단 블록은 4.4조 토큰에 걸친 3단계 순차 사전 학습(Phase 1 대규모 크롤링 토큰, Phase 2 다국어/코드/수학 정제 토큰, Phase 3 어닐링)을 거쳐 2.4B Base 모델이 구축되는 과정을 시각화합니다. 이어서 독점 모델 데이터가 완전히 배제된 1.7M SFT 데이터셋을 주입받아 Villanova-2B Instruct 모델로 진화합니다. 
> 
> 하단 블록은 Villanova-2B-VL의 2단계 학습 아키텍처를 보여줍니다. 입력 이미지가 사전 학습된 비전 백본(Vision Encoder)을 거쳐 패치 단위 표현으로 변환된 뒤, 2-layer MLP 프로젝터를 통해 텍스트 토큰 임베딩 공간으로 투영됩니다. 이 투영된 시각 토큰(Visual tokens)과 언어 프롬프트 토큰이 연결(Concatenate)되어 Villanova-2B 언어 디코더로 입력되며, Stage 1(정렬 학습)과 Stage 2(멀티모달 다국어 지시 튜닝)를 거쳐 최종 Villanova-2B-VL 모델로 완성되는 데이터 플로우가 명확히 도시되어 있습니다.

## 실험 설정과 결과

### 1. 텍스트 언어 모델 평가 (Base & Instruct)
- **비교 대상**: 동일 매개변수군(1B~3B)의 주요 오픈 모델(Qwen2.5-1.5B/3B, Llama-3.2-1B/3B, SmolLM-1.7B 등).
- **평가 벤치마크**:
  - 영어 표준: MMLU, ARC-Challenge, HellaSwag, GSM8K.
  - 유럽 다국어 평가: MMLU-Multilingual (IT, ES, FR, DE), ARC-Multilingual.
- **주요 결과**:
  - `Villanova-2B-Base-2603`은 3B 이하 완전 오픈 모델 중 유럽 5개 언어 평균 점수에서 최고 성적을 기록. 특히 이탈리아어 및 스페인어 MMLU에서 기존 2B급 모델 대비 3~5%p 이상의 명확한 성능 우위를 달성함.
  - SFT 모델 `Villanova-2B-2603`은 라이선스 감사를 거쳐 독점 데이터를 일체 사용하지 않았음에도 불구하고, 상용 지시 데이터를 학습한 경쟁 오픈 모델과 대등하거나 높은 지시 이행(Instruction following) 성능을 기록함.

### 2. 비전-언어 모델 평가 (VL)
- **평가 벤치마크**: DocVQA, ChartQA, TextVQA, MathVista, 다국어 Visual VQA.
- **주요 결과**:
  - `Villanova-2B-VL-2603`은 영어 중심의 차트/텍스트 이해(TextVQA, ChartQA)에서 2B 체급의 표준 성능을 충족함과 동시에, 유럽 5개 언어로 번역 및 현지화된 DocVQA 및 다국어 캡셔닝 벤치마크에서 기존 소형 VLM 대비 유의미한 성능 격차를 확보함.

## 잘한 점

1. **철저한 라이선스 컴플라이언스(Licensing Compliance)**: 학술 연구뿐 아니라 엔터프라이즈 환경에서 가장 민감한 문제인 데이터 라이선스 오염을 사전에 차단하고, 완전 재생성 파이프라인을 구축하여 산업적 배포 안정성을 확보했습니다.
2. **소형 모델의 효율적 다국어 커리큘럼**: 2.4B라는 제한된 매개변수 환경에서 다국어 간섭(Negative interference)을 최소화하기 위해 3단계 토큰 분배 및 어닐링 스케줄링을 성공적으로 설계했습니다.
3. **일관된 멀티모달 확장**: 텍스트 백본의 다국어 표현력을 비전 인코더 출력과 매끄럽게 결합하여 유럽 언어 문서 VQA 영역의 오픈 소스 표준을 제시했습니다.

## 한계와 의문점

1. **비전 인코더의 영어 편향성**: 언어 모델 디코더는 유럽 5개 언어에 최적화되었으나, 채택된 비전 인코더(예: CLIP/SigLIP 기반 백본)의 사전 학습 데이터는 여전히 영어-이미지 쌍에 크게 의존하고 있어 비영어권 고유 시각 문화/기호 인식에 병목이 존재할 가능성이 있습니다.
2. **다국어 추론(Complex Reasoning)의 절대적 한계**: 2.4B 매개변수 특성상 고난도 수학(GSM8K, MATH) 및 복합 다단계 다국어 논리 추론 태스크에서는 7B 이상 중대형 모델과의 성능 격차가 뚜렷합니다.
3. **유럽 저자원 언어 확장성**: 5개 주요 언어(EN, DE, FR, IT, ES) 외에 동유럽 및 북유럽의 저자원 언어에 대한 제로샷/퓨샷 전이 성능에 대한 정량적 분석이 부족합니다.

## 실무 적용 가능성

- **온디바이스(Edge/On-Device) 엔터프라이즈 배포**: 2.4B 크기는 모바일 디바이스, 로컬 서버, 또는 경량 엣지 인프라(FP16 기준 약 4.8GB, 4-bit 양자화 시 1.5GB 내외 VRAM)에서 저지연(Low-latency)으로 구동하기에 최적입니다.
- **EU AI 법안(EU AI Act) 규제 준수 솔루션**: 학습 데이터의 출처 및 라이선스 감사가 완료되어 있어, 데이터 출처 투명성과 저작권 규제가 엄격한 유럽 연합 내 금융, 의료, 공공 행정 문서 자동화(DocVQA) 솔루션에 리스크 없이 즉각 통합 가능합니다.

## 관련 연구와 연결점

- **LLaVA (Large Language and Vision Assistant)**: Villanova-2B-VL이 계승한 2단계 프로젝션 기반 멀티모달 학습 아키텍처.
- **SmolLM / Llama-3.2 (1B/3B)**: 유사한 매개변수 크기를 목표로 하는 경량 파운데이션 모델 군.
- **CroissantLLM / EuroLLM**: 유럽 다국어 주권 및 다언어 토큰 최적화를 목표로 진행된 선행 연구들과 철학적 궤를 같이함.

## 원문 정보

- Title: Villanova-2B: European Open Multilingual and Multimodal Language Models
- Authors: Stefano Simonazzi, Kamyar Zeinalipour, Matteo Gabburo, Daniela Baiamonte, Elena Fano, Andrea Zugarini
- Venue/Repository: CLiC-it 2026 (Twelfth Italian Conference on Computational Linguistics) / arXiv:2612.31152v1
- Published: 2026
- URL: https://arxiv.org/abs/2612.31152

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.