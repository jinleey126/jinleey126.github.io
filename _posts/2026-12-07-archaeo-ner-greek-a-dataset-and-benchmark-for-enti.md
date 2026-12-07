---
title: "Archaeo-NER-Greek: A Dataset and Benchmark for Entity Extraction in Archaeological Texts"
description: "현대 그리스어 고고학 문헌을 위한 최초의 수동 주석 NER 데이터셋을 구축하고 전문 지도학습 모델과 오픈 LLM의 개체명 인식 성능을 실증한 연구"
date: 2025-05-20 09:00:00 +0900
categories:
  - Paper Reviews
  - information-extraction
paper_authors:
  - Stavroula Alexandropoulou
  - Prokopis Prokopidis
paper_url: "https://arxiv.org/abs/2612.07830"
tags:
  - Named Entity Recognition
  - Low-Resource NLP
  - Archaeological NLP
  - Information Extraction
  - LLM Benchmark
toc: true
mermaid: false
---

## 3줄 요약

1. 현대 그리스어 고고학 문헌(보고서, 논문, 도록 등 99건)에서 추출한 1,464개 문장, 5,126개 엔티티(8개 범주)로 구성된 최초의 전문 NER 데이터셋인 `Archaeo-NER-Greek`을 구축함.
2. 195문장에 대한 이중 주석(Double annotation) 결과 0.89 micro-F1의 높은 평가자 간 일치도(IAA)를 기록하여 데이터 품질과 가이드라인의 객관성을 입증함.
3. SpanMarker(0.78 F1), GLiNER2(0.77 F1) 등 특화 지도학습 아키텍처가 제로샷/퓨샷 오픈소스 LLM(최대 0.66 F1)을 큰 폭으로 능가함을 규명함.

---

## 논문이 해결하는 문제

고고학 텍스트는 인공물(Artefact), 발굴 맥락(Context), 연대(Period) 등 다층적이고 고유한 도메인 특화 개체명을 밀집하여 포함합니다. 그러나 현대 그리스어(Modern Greek)와 같은 비영어권 언어의 고고학 문헌은 정제된 개체명 인식(Named Entity Recognition, NER) 골드 스탠더드 데이터셋이 부재하여 학술 문헌 검색, 유적지 아카이빙, 온톨로지 기반 지식 추출 파이프라인 구축에 심각한 병목 현상이 발생하고 있었습니다.

본 연구는 이러한 데이터 공백을 해결하기 위해 현대 그리스어 고고학 문헌을 표준화된 8개 범주로 레이블링한 최초의 수동 주석 데이터셋 `Archaeo-NER-Greek`을 제안하고, 고성능 정보 추출 벤치마크를 정립합니다.

---

## 기존 방법의 한계

1. **도메인 특화 어휘 및 굴절어 처리 실패:** 현대 그리스어는 복합 명사와 풍부한 문법적 굴절(Inflection)을 갖습니다. 기존 범용 NER 모델은 고고학 전문 용어(예: 토기 형태 분류, 지층 및 발굴 단위 용어)의 형태학적 변형을 포착하지 못해 엔티티 경계 인식 오류를 빈번히 유발합니다.
2. **범용 LLM 프롬프팅의 한계:** 대규모 언어 모델(LLM)에 In-Context Learning(Zero-shot, Few-shot)을 적용할 경우, 고고학 문헌 특유의 함축적 맥락(예: 'Context'와 일반 지리적 'Location' 간의 혼동, 'Material'과 'Artefact'의 경계 모호성)을 정확히 분별하지 못하며 환각(Hallucination) 및 스팬 누락이 심화됩니다.
3. **고고학 NER 자원의 서유럽 언어 편중:** 기존 디지털 고고학 연구의 대다수는 영어, 프랑스어, 독일어 등에 국한되어 있어, 지중해 고고학의 핵심 1차 사료가 작성된 현대 그리스어 텍스트에 직접 전이하기 어렵습니다.

---

## 핵심 기여

- **Archaeo-NER-Greek 데이터셋 구축:** 발굴 보고서, 학술 논문, 도록 설명 등 99편의 문헌에서 엄선한 1,464개 문장(5,126개 엔티티)에 8개 도메인 범주를 주석화.
- **높은 주석 품질 검증:** 195문장에 대해 독립적인 이중 주석을 수행하여 0.89 micro-F1의 높은 평가자 간 일치도(Inter-Annotator Agreement)를 달성.
- **체계적인 벤치마크 정립:** 8종의 오픈 가중치 LLM(Zero-shot/Few-shot)과 4종의 지도학습 모델(SpanMarker, GLiNER2, GreekBERT, LoRA 튜닝 LLM) 간 엄밀한 성능 비교 수행.
- **오픈 사이언스 기여:** 데이터셋 및 모델 재현 스크립트를 오픈소스로 공개하여 디지털 인문학 및 자연어 처리 생태계에 기여.

---

## 제안 방법과 주요 수식

### 1. 스팬 기반 개체명 인식 (SpanMarker) 매커니즘

전통적인 토큰 단위 시퀀스 라벨링($\text{BIO}$ 태깅)은 서브워드 토큰화 시 경계 모호성이 발생하기 쉽습니다. SpanMarker는 문장 $X = (x_1, x_2, \dots, x_N)$ 내에서 가능한 모든 유효 스팬 $s = (i, j)$ ($1 \le i \le j \le N, \; j - i < L_{\max}$)에 대해 임베딩을 구성하고 분류합니다.

문맥 인코더(GreekBERT 등)를 거쳐 얻은 서브워드 은닉 벡터 $\mathbf{h}_1, \dots, \mathbf{h}_N$에 대해, 스팬 $s = (i, j)$의 표현 벡터 $\mathbf{h}_{\text{span}}$은 양 끝단 토큰 표현과 스팬 길이 임베딩 $\mathbf{e}_{\text{len}}$을 결합하여 생성됩니다:

$$
\mathbf{h}_{\text{span}} = \left[ \mathbf{h}_i \,\|\, \mathbf{h}_j \,\|\, \mathbf{e}_{j - i + 1} \right]
$$

여기서 $\|$는 벡터 연결(concatenation)을 의미합니다. 최종적으로 클래스 분류기(Softmax 계층)를 통해 엔티티 카테고리 확률을 계산합니다:

$$
P(c \mid s) = \text{softmax}\left( \mathbf{W}_c \mathbf{h}_{\text{span}} + \mathbf{b}_c \right)
$$

### 2. GLiNER의 양방향 Cross-Attention 매칭

GLiNER2는 텍스트 입력과 대상 엔티티 타입 프롬프트(Entity Types: *Artefact, Context, Period, ...*)를 단일 인코더로 결합하여 표현을 획득합니다. 텍스트 스팬 표현 $\mathbf{h}_s$와 엔티티 타입 쿼리 표현 $\mathbf{q}_c$ 사이의 매칭 스코어 $S(s, c)$는 다음과 같은 내적 투영 연산으로 정의됩니다:

$$
S(s, c) = \mathbf{h}_s^\top \mathbf{W}_m \mathbf{q}_c
$$

이 구조는 사전 정의된 레이블 공간뿐만 아니라 의미론적 유사도 기반 추론을 가능케 하여 도메인 특화 엔티티 인식에서 뛰어난 분별력을 보입니다.

### 3. LoRA를 통한 파라미터 효율적 미세조정 (PEFT)

사전 학습된 가중치 행렬 $\mathbf{W}_0 \in \mathbb{R}^{d \times k}$에 대해 저차원 분해 행렬 $\mathbf{B} \in \mathbb{R}^{d \times r}$와 $\mathbf{A} \in \mathbb{R}^{r \times k}$ ($r \ll \min(d, k)$)를 적용하여 순전파를 수행합니다:

$$
\mathbf{h} = \mathbf{W}_0 \mathbf{x} + \Delta \mathbf{W} \mathbf{x} = \mathbf{W}_0 \mathbf{x} + \frac{\alpha}{r} \mathbf{B}\mathbf{A}\mathbf{x}
$$

### 4. 평가 척도 (Mention-Level Exact Match)

예측 스팬 집합 $P = \{(s_p, e_p, c_p)\}$와 실제 레이블 집합 $T = \{(s_t, e_t, c_t)\}$에 대해, 시작점($s$), 끝점($e$), 카테고리($c$)가 완벽히 일치하는 튜플만을 정답으로 인정합니다:

$$
\text{Precision} = \frac{|T \cap P|}{|P|}, \quad \text{Recall} = \frac{|T \cap P|}{|T|}, \quad \text{Micro-F1} = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}
$$

---

## 핵심 구조

![Archaeo-NER-Greek Architecture and Pipeline](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)

> **[리뷰어 안내]** 상기 이미지는 시스템 플레이스홀더입니다. 논문 정식 열람 시 `Figure 1: Overview of dataset creation pipeline and model benchmarking framework` 다이어그램을 참조하십시오.

### 프레임워크 파이프라인 구성 요소
1. **Corpus Acquisition & Preprocessing:** 99편의 그리스 학술 출판물, 현장 발굴 보고서, 유물 카탈로그로부터 텍스트 수집 후 문장 단위 분할 및 토큰 정제.
2. **Annotation Protocol:** 고고학 전문가들이 참여하여 8개 엔티티 클래스(Artefact, Context, Period, Material, Condition 등)에 대한 표준 지침 수립.
3. **Quality Assurance (IAA):** 무작위 추출된 195개 문장에 대해 이중 블라인드 주석을 수행하고 불일치 사례를 중재하여 0.89 micro-F1 일치도 도달.
4. **Benchmarking Layer:**
   - **Supervised SLM:** GreekBERT(전통적 토큰 분류), SpanMarker(스팬 분류), GLiNER2(엔티티 쿼리 매칭).
   - **Fine-tuned LLM:** LoRA 기반 현대 오픈 가중치 언어 모델 미세조정.
   - **Prompt-based LLM:** Zero-shot 및 Few-shot 프롬프팅 기반 8종 오픈소스 모델.

---

## 실험 설정과 결과

### 데이터셋 요약 통계
- **총 문장 수:** 1,464 문장
- **총 엔티티 수:** 5,126 개
- **도메인 범주:** 8개 클래스 (Artefact, Context, Period 등)
- **평가자 간 일치도(IAA):** 0.89 micro-F1 (195 문장 이중 주석 기준)

### 벤치마크 결과 비교 (Mention-Level Exact Match)

| 모델 분류 | 모델명 (Model) | 설정 (Setting) | Micro-F1 |
| :--- | :--- | :--- | :---: |
| **Supervised** | **SpanMarker** | Supervised Span-based | **0.78** |
| **Supervised** | **GLiNER2** | Bidirectional Matching | **0.77** |
| **Supervised** | GreekBERT / LoRA LLM | Supervised Fine-tuning | 0.75 ~ 0.76 |
| **LLMs (Open-weight)** | Best Performing Open LLM | Few-shot Prompting | 0.66 |
| **LLMs (Open-weight)** | 8종 오픈 LLM 군군 | Zero / Few-shot | $\le$ 0.66 |

### 주요 실험적 발견
- **지도학습 경량 모델(SLM)의 우위:** SpanMarker(0.78)와 GLiNER2(0.77)는 수십억 개의 파라미터를 갖는 대규모 LLM 프롬프팅 방식(최대 0.66)을 큰 격차(최소 +11~12%p)로 능가했습니다.
- **스팬 경계 모호성 해소:** 일반 BIO 시퀀스 라벨링 대비 SpanMarker 구조가 다중 단어로 구성된 고고학 유물 명칭 및 발굴 맥락 표현의 시작·종료 지점을 훨씬 정확하게 포착했습니다.

---

## 잘한 점

1. **학술적 희소성이 높은 고품질 골드 데이터셋 구축:** 저자원 언어인 현대 그리스어에 대해 발굴 보고서와 도록이라는 매우 까다로운 전문 문헌을 성공적으로 정량화했습니다.
2. **엄격한 평가자 간 일치도 검증:** 0.89 micro-F1이라는 높은 IAA 수치는 고고학 엔티티 가이드라인이 모호함 없이 견고하게 설계되었음을 입증합니다.
3. **현실적인 실무 벤치마크 제시:** 유행하는 대규모 LLM 프롬프팅 만능주의에 기대지 않고, 특정 전문 도메인에서는 적절히 학습된 경량 지도학습 모델(SpanMarker, GLiNER)이 비용과 성능 양면에서 압도적임을 명확한 수치로 제시했습니다.

---

## 한계와 의문점

1. **데이터셋 규모의 확장성:** 1,464개 문장(5,126개 엔티티)은 벤치마크로서 유의미하나, 빈도가 낮은 일부 엔티티 카테고리의 다양성을 충분히 포괄하기에는 데이터 크기가 다소 작습니다.
2. **OCR 에러 및 문서 레이아웃 노이즈:** 실제 발굴 보고서나 고문헌 스캔본에서 빈번히 나타나는 OCR 결측치 및 테이블/캡션 레이아웃 왜곡에 대한 모델 강건성(Robustness) 평가는 포함되지 않았습니다.
3. **고급 프롬프팅 기법의 탐색 부족:** LLM 평가에서 단순 Few-shot 외에 엔티티 정의문 주입(Glossary injection)이나 사고 연쇄(Chain-of-Thought)를 결합했을 때의 성능 변화가 상세히 다뤄지지 않았습니다.

---

## 실무 적용 가능성

- **박물관 및 국가 문화유산 포털 자동 색인:** 그리스 문화재청 및 박물관 데이터베이스에 축적된 방대한 비정형 발굴 문헌에서 유물, 발굴지, 시대를 자동 추출하여 지식 베이스를 구축할 수 있습니다.
- **경량 온프레미스 배포 최적화:** SpanMarker나 GLiNER2와 같은 모델은 대규모 GPU 인프라 없이도 일반 서버 환경에서 실시간 추론이 가능하므로, 예산이 제한된 인문학 연구소 및 도서관 시스템에 경제적으로 도입 가능합니다.

---

## 관련 연구와 연결점

- **고고학 온톨로지(CIDOC-CRM):** 본 데이터셋의 8개 범주는 문화유산 도메인의 대표 온톨로지 표준인 CIDOC-CRM의 엔티티 체계(E22 Man-Made Object, E53 Place, E52 Time-Span 등)와 자연스럽게 매핑될 수 있습니다.
- **스팬 기반 정보 추출 모델:** 토큰 분류 한계를 극복하기 위해 제안된 SpanMarker(Ye et al., 2022)와 zero-shot/supervised 스팬 매칭 모델인 GLiNER(Zaratiana et al., 2024)가 특수 도메인 저자원 언어에서도 강력함을 재확인했습니다.

---

## 원문 정보

- **Title:** Archaeo-NER-Greek: A Dataset and Benchmark for Entity Extraction in Archaeological Texts
- **Authors:** Stavroula Alexandropoulou, Prokopis Prokopidis
- **Venue/Repository:** Findings of EACL 2027 (arXiv preprint) *(※ 연도 표기는 원문 메타데이터 준수, EACL 2024/2026 등 학회 개최 연도 직접 검수 권장)*
- **Published:** arXiv:2612.07830v1
- **URL:** [https://arxiv.org/abs/2612.07830](https://arxiv.org/abs/2612.07830)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.