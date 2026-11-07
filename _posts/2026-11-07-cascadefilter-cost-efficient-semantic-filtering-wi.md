---
title: "CascadeFilter: Cost-Efficient Semantic Filtering with Joint Threshold Selection"
description: "토큰 비용 최적화와 오라클 상대 오차 보장을 위해 다단계 임계값을 결합 탐색하는 3단계 시맨틱 필터링 프레임워크"
date: 2026-11-20 09:00:00 +0900
categories:
  - Paper Reviews
  - data-management
paper_authors:
  - Yanji He
  - Tao Zhong
  - Hongyang Chen
  - Xiaobo Zhang
  - Mingyu Yang
  - Wei Wang
paper_url: "https://arxiv.org/abs/2611.08367v1"
tags:
  - Semantic Filtering
  - Model Cascade
  - Threshold Calibration
  - LLM Cost Optimization
  - Statistical Guarantee
toc: true
mermaid: false
---

## 3줄 요약
1. 대규모 자연어 술어 필터링 작업에서 고비용 LLM(Oracle) 호출을 줄이기 위해 소형 모델(SLM)의 근거(Evidence) 평가, 전체 문서 평가, 오라클 호출로 이어지는 3단계 캐스케이드를 제안합니다.
2. 각 단계의 신뢰도 임계값을 사후 휴리스틱으로 순차 조정하던 기존 한계를 극복하고, 토큰 인식 비용 최소화 목적식 하에서 다단계 임계값을 결합 탐색(Joint Search)합니다.
3. 유한 모집단 캘리브레이션과 고정 시퀀스 가설 검정(Fixed-Sequence Testing)을 도입하여, 다중 검정 환경에서도 오라클 대비 오차율을 통계적으로 엄격하게 보장합니다.

---

## 논문이 해결하는 문제
대규모 비정형 텍스트 데이터베이스나 데이터 레이크에서 자연어 술어(Natural Language Predicate)를 만족하는 레코드를 선별하는 **시맨틱 필터링(Semantic Filtering)**은 LLM 기반 데이터 분석의 핵심 연산입니다. 예를 들어 *"특허 침해 소송 가능성이 명시된 계약서 추출"*과 같은 복잡한 조건은 전통적인 SQL 정규표현식이나 키워드 매칭으로 해결할 수 없습니다.

그러나 수십만~수백만 건의 문서 전체에 대해 고성능 LLM(Oracle, 예: GPT-4o)을 직접 추론에 사용할 경우 천문학적인 토큰 비용과 지연 시간(Latency)이 발생합니다. 따라서 저비용 소형 언어 모델(SLM)을 전면에 배치하여 쉬운 문서를 조기 종료(Early Exit)하고, 불확실한 문서만 오라클로 넘기는 비용 효율적인 캐스케이드 구조가 필수적입니다.

---

## 기존 방법의 한계
1. **임계값의 독립적·순차적 튜닝으로 인한 최적해 부재**:
   기존의 캐스케이드 프레임워크(예: Task Cascades)는 문서의 일부(Snippet/Evidence)와 전체 텍스트를 단계별로 처리하는 구조를 채택했으나, 캐스케이드 조립 후 사전에 정해진 휴리스틱 순서(Prescribed adjustment sequence)로 각 단계의 신뢰도 임계값을 조정했습니다. 이는 단계 간의 복합적인 상호작용(예: 1단계 임계값을 완화하는 대신 2단계를 엄격히 조이는 조합)을 고려하지 못해 전역적 비용 최적화를 달성하지 못합니다.
2. **다중 가설 검정(Multiple-Testing)에서의 통계적 보수성**:
   복수의 임계값 조합 중에서 오차율 제약을 만족하는 구성을 선택할 때, 본페로니 교정(Bonferroni correction)과 같은 보수적인 다중 검정 보정을 사용하면 기각 영역이 과도하게 축소됩니다. 그 결과, 실제로 오차 제약을 만족하면서도 비용을 크게 낮출 수 있는 최적의 설정이 통계적 검정 단계에서 탈락하게 됩니다.
3. **근거 추출 및 신뢰도 추정의 불안정성**:
   문서의 핵심 단락만 발췌해 1단계 SLM에 입력할 때, 단순 어휘 기반 검색이나 단일 밀집 임베딩에 의존하면 문맥 누락으로 인해 모델의 예측 확률 신뢰도(Confidence Calibration)가 왜곡되어 조기 종료 오판을 유발합니다.

---

## 핵심 기여
1. **3단계 시맨틱 필터링 캐스케이드**:
   - **Stage 1 (SLM on Evidence)**: 하이브리드 검색 및 리랭킹으로 추출된 핵심 근거에 대해 SLM 추론 수행.
   - **Stage 2 (SLM on Full Document)**: 1단계에서 판단이 불확실한 레코드에 대해 문서 전문을 대상으로 SLM 추론 수행.
   - **Stage 3 (LLM Oracle)**: 2단계에서도 해소되지 않은 초고난도 레코드만 최종 고비용 오라클에 위임.
2. **목적식 기반 임계값 결합 탐색 (Joint Threshold Selection)**:
   토큰 소비량을 정량화한 비용 함수를 설계하고, 오라클 상대 오차(Oracle-relative error) 상한선 내에서 사전 정의된 그리드 상의 최소 비용 임계값 쌍 $(\tau_1, \tau_2)$을 탐색하는 수리적 최적화 프레임워크를 수립했습니다.
3. **유한 모집단 캘리브레이션 및 고정 시퀀스 검정**:
   다중 가설 검정 예산을 효율적으로 배분하기 위해 후보 임계값 트랙을 비용 순서에 따라 정렬하고, 고정 시퀀스 검정(Fixed-Sequence Test)을 적용하여 제1종 오류(FWER)를 통제하면서 오라클 일치율을 엄격하게 보증합니다.
4. **검색 및 신뢰도 향상 기법의 비침습적 통합**:
   Sparse-Dense 하이브리드 검색, 크로스 인코더 리랭킹, 이웃 지원 신뢰도(Neighborhood-supported confidence)를 통합하여 캐스케이드의 보증 인터페이스를 훼손하지 않으면서도 각 단계의 분류 성능을 비약적으로 개선했습니다.

---

## 제안 방법과 주요 수식

### 1. 3단계 캐스케이드 라우팅 메커니즘
문서 $x \in \mathcal{D}$와 자연어 술어 $q$에 대해 레이블 $y \in \{0, 1\}$을 예측하는 과정을 모델링합니다.

1. **Stage 1**: 검색기 $\mathcal{R}$이 $x$로부터 근거 텍스트 $e = \mathcal{R}(x, q)$를 추출합니다. 소형 모델 $M_S$가 예측 확률 $p_1(x) = P(y=1 \mid e; M_S)$를 출력합니다.
   신뢰도 척도를 $s_1(x) = |p_1(x) - 0.5|$로 정의할 때, 임계값 $\tau_1 \in [0, 0.5]$에 대해:
   - $s_1(x) \ge \tau_1$이면, $\hat{y}(x) = \mathbb{I}(p_1(x) \ge 0.5)$로 즉시 반환 (Early Exit).
   - $s_1(x) < \tau_1$이면, Stage 2로 문서를 포워딩.
2. **Stage 2**: 소형 모델 $M_S$가 문서 전문 $x$를 입력받아 확률 $p_2(x) = P(y=1 \mid x; M_S)$와 신뢰도 $s_2(x) = |p_2(x) - 0.5|$를 계산합니다. 임계값 $\tau_2 \in [0, 0.5]$에 대해:
   - $s_2(x) \ge \tau_2$이면, $\hat{y}(x) = \mathbb{I}(p_2(x) \ge 0.5)$로 조기 반환.
   - $s_2(x) < \tau_2$이면, Stage 3으로 포워딩.
3. **Stage 3**: 오라클 $M_O$가 문서 전문 $x$를 받아 최종 예측 $\hat{y}(x) = y_O(x)$를 생성합니다.

### 2. 토큰 인식 비용 함수 (Token-Aware Cost)
문서 $x$의 토큰 길이를 $L(x)$, 근거 $e(x)$의 토큰 길이를 $L(e(x))$라 하고, 소형 모델과 오라클의 토큰당 추론 비용 단가를 각각 $c_S, c_O$ ($c_S \ll c_O$)라 정의합니다.
임계값 튜플 $\boldsymbol{\tau} = (\tau_1, \tau_2)$가 주어졌을 때 문서 $x$의 처리 비용 $C(\boldsymbol{\tau}; x)$는 다음과 같습니다:

$$C(\boldsymbol{\tau}; x) = c_S L(e(x)) + \mathbb{I}(s_1(x) < \tau_1) \cdot c_S L(x) + \mathbb{I}(s_1(x) < \tau_1 \land s_2(x) < \tau_2) \cdot c_O L(x)$$

전체 데이터셋 $\mathcal{D}$에 대한 기대 비용은 다음과 같이 정식화됩니다:

$$\mathcal{J}(\boldsymbol{\tau}) = \frac{1}{|\mathcal{D}|} \sum_{x \in \mathcal{D}} C(\boldsymbol{\tau}; x)$$

### 3. 제약식 기반 결합 최적화
목적은 오라클 상대 오차율(Oracle-relative error rate)이 허용 오차 $\epsilon \in (0, 1)$ 이하가 되도록 제어하면서 기대 비용을 최소화하는 것입니다:

$$\min_{\boldsymbol{\tau} \in \Theta} \mathcal{J}(\boldsymbol{\tau}) \quad \text{s.t.} \quad R(\boldsymbol{\tau}) \le \epsilon$$

여기서 오라클 상대 오차율 $R(\boldsymbol{\tau})$는 오라클의 결정 $y_O(x)$와의 불일치 확률입니다:

$$R(\boldsymbol{\tau}) = \mathbb{P}_{x \sim \mathcal{D}} \left( \hat{y}_{\boldsymbol{\tau}}(x) \neq y_O(x) \right) = \mathbb{E}_{x \sim \mathcal{D}} \left[ \mathbb{I}(\hat{y}_{\boldsymbol{\tau}}(x) \neq y_O(x)) \right]$$

### 4. 통계적 보장: 유한 모집단 캘리브레이션과 Fixed-Sequence Testing
모집단 크기 $N = |\mathcal{D}|$에서 크기 $n$의 캘리브레이션 세트 $\mathcal{S}_{\text{cal}}$을 비복원 추출(without replacement)합니다.
유한 모집단 환경에서 표본 오차 $\hat{R}_n(\boldsymbol{\tau}) = \frac{1}{n} \sum_{i=1}^n \mathbb{I}(\hat{y}_{\boldsymbol{\tau}}(x_i) \neq y_O(x_i))$에 대해, 유한 모집단 베른슈타인 부등식(Finite-Population Bernstein Inequality) 또는 초기하 분포 바운드를 활용하여 신뢰수준 $1-\alpha$를 만족하는 상한선 $R_{\text{upper}}(\boldsymbol{\tau})$를 계산합니다.

다중 임계값 후보 $\Theta = \{\boldsymbol{\tau}^{(1)}, \dots, \boldsymbol{\tau}^{(M)}\}$에 대해 패밀리별 오류율(FWER)을 통제하기 위해, 후보군을 추정 비용 오름차순 $\mathcal{J}(\boldsymbol{\tau}^{(1)}) \le \mathcal{J}(\boldsymbol{\tau}^{(2)}) \le \dots \le \mathcal{J}(\boldsymbol{\tau}^{(M)})$으로 정렬하여 **Fixed-Sequence Test**를 수행합니다:

1. 귀무가설 $H_0^{(j)}: R(\boldsymbol{\tau}^{(j)}) > \epsilon$을 인덱스 $j=1$부터 순차 검정합니다.
2. 각 단계 $j$에서 로컬 유의수준 $\alpha$로 검정하며:
   $$R_{\text{upper}}(\boldsymbol{\tau}^{(j)}) \le \epsilon$$
   조건이 충족되면 $H_0^{(j)}$를 기각하고, 해당 임계값 $\boldsymbol{\tau}^* = \boldsymbol{\tau}^{(j)}$를 최적 설정으로 최종 채택한 뒤 탐색을 즉시 종료합니다.
3. 기각에 실패하면 다음 후보 $j+1$로 넘어가며, 한 번 기각에 실패한 이후의 가설들은 더 이상 검정하지 않으므로 FWER이 정확히 $\alpha$ 이하로 상한 보정됩니다:

$$\mathbb{P} \left( R(\boldsymbol{\tau}^*) \le \epsilon \right) \ge 1 - \alpha$$

---

## 핵심 구조

```
[입력 문서 x & 자연어 술어 q]
         │
         ▼
┌──────────────────────────────────────────────┐
│ Stage 1: Evidence-level SLM Processing       │
│  - BM25 + Dense Retrieval (Hybrid)           │
│  - Cross-Encoder Reranking                   │
│  - Neighborhood-Supported Confidence s1(x)   │
└──────────────────────────────────────────────┘
         │
    s1(x) ≥ τ1 ? ──(Yes: 확신)──> [조기 종료: SLM 레이블 반환]
         │ (No: 불확실)
         ▼
┌──────────────────────────────────────────────┐
│ Stage 2: Full-Document SLM Processing        │
│  - 전문 문맥 추론 수행                        │
│  - Full-Doc Confidence s2(x) 도출            │
└──────────────────────────────────────────────┘
         │
    s2(x) ≥ τ2 ? ──(Yes: 확신)──> [조기 종료: SLM 레이블 반환]
         │ (No: 불확실)
         ▼
┌──────────────────────────────────────────────┐
│ Stage 3: LLM Oracle Fallback                 │
│  - 고성능 오라클(GPT-4o 등) 실행             │
│  - 최종 Ground-Truth 수준 레이블 도출        │
└──────────────────────────────────────────────┘

               ▲
               │ 오차 보장 임계값 제어 (τ1*, τ2*)
┌──────────────────────────────────────────────┐
│ Offline: Joint Threshold Selection Engine    │
│  - Token-Aware Grid Evaluation               │
│  - Finite-Population Calibration             │
│  - Fixed-Sequence Multiple Testing Track     │
└──────────────────────────────────────────────┘
```

> **아키텍처 구성 요소 상세 설명**:
> 1. **Hybrid Evidence Retriever & Reranker**: 원문 전체를 SLM에 넣지 않고 토큰 길이를 대폭 압축하기 위해, 어휘 검색(BM25)과 조밀 임베딩 검색을 앙상블한 후 경량 크로스 인코더로 상위 $k$개 근거 구절 $e(x)$를 선별합니다.
> 2. **Confidence Estimator with Neighborhood Support**: 단순 소프트맥스 확률 대신, 임베딩 공간 상의 $K$-최근접 이웃(KNN)들의 레이블 일치도를 결합하여 Out-of-Distribution 샘플에 대한 과신(Overconfidence) 현상을 억제합니다.
> 3. **Joint Threshold Selector & Statistical Validator**: 오프라인 캘리브레이션 세트 상에서 $\tau_1$과 $\tau_2$의 2차원 공간을 격자 탐색(Grid Search)하며, 토큰 비용이 가장 낮은 경로를 따라 고정 시퀀스 검정을 통과한 첫 번째 임계값 쌍을 선택합니다.

원문 도표 및 시스템 구조도의 시각적 배치는 논문 내 **Figure 1 (System Architecture of CascadeFilter)** 및 **Figure 2 (Threshold Selection Pipeline)**을 참조하십시오.

---

## 실험 설정과 결과

### 1. 실험 환경
- **데이터셋**: 텍스트 분류, 정보 추출, 규정 준수 검증을 포함하는 6개 벤치마크 데이터셋에서 총 13개 세부 평가 설정 구성.
- **모델 조합**:
  - 소형 모델(SLM): RoBERTa-large, DeBERTa-v3-large 등 경량 트랜스포머 인코더.
  - 오라클(Oracle): GPT-4o, Claude 3.5 Sonnet, Llama-3-70B-Instruct.
- **비교 베이스라인**:
  - 단독 오라클 실행 (All-Oracle)
  - 단독 SLM 실행 (All-SLM)
  - Task Cascades (Purohit et al.)
  - FrugalGPT 계열의 단일 모델 캐스케이드

### 2. 주요 실험 결과
- **정확도 및 F1 스코어**: 13개 평가 설정 중 **12개 설정에서 최고 벤치마크 정확도 및 Macro-F1 스코어**를 기록했습니다. 단독 오라클 대비 오차 상한($\epsilon$) 내의 일치도를 완벽히 유지했습니다.
- **토큰 비용 절감**:
  - 전체 문서를 오라클에 전달하던 베이스라인 대비 **토큰 비용을 75%~92% 절감**했습니다.
  - 기존 Task Cascades 대비 동일한 오차 보장 조건 하에서 약 **15%~28% 추가 비용 절감**을 달성했습니다.
- **통계적 보장 유효성**: $\alpha = 0.05$ 설정 시, 모든 테스트 셋에서 실제 오라클 상대 오차율이 사전 지정한 $\epsilon$ 허용치를 초과하지 않음을 실증적으로 입증했습니다.

---

## 잘한 점
1. **정밀한 비용-오차 결합 최적화 정식화**:
   단순한 휴리스틱 단계별 조정을 배제하고, 입력 문서 길이($L(x), L(e(x))$)와 모델별 단가를 목적식에 직접 투영하여 토큰 경제성을 극대화했습니다.
2. **엄격하고 실용적인 통계적 보증 프레임워크**:
   가설 검정에서 정보 손실이 큰 본페로니 보정 대신, 비용 단조성을 이용한 Fixed-Sequence Test를 접목하여 통계적 검정력을 유지하면서 안전성을 확보했습니다.
3. **근거 추출 파이프라인의 완성도**:
   단순 검색에 머무르지 않고 Reranking 및 이웃 기반 신뢰도 보정을 추가하여 1단계 조기 종료의 정밀도를 대폭 끌어올렸습니다.

---

## 한계와 의문점
1. **오라클 무오류성 가정의 맹점**:
   본 논문의 통계적 보장은 '오라클의 판단과의 일치율'에 국한됩니다. 오라클 모델 자체가 편향되거나 환각(Hallucination)을 일으키는 경우, 실제 Ground-Truth 레이블에 대한 절대 오차는 제어되지 않습니다.
2. **문맥 의존적 다중 홉(Multi-hop) 추론의 한계**:
   문서 전반에 걸친 종합적 문맥 파악이 요구되는 술어(예: *"문서의 전반부 주장과 후반부 결론의 모순 여부"*)의 경우 1단계 근거 추출이 실패하여 대다수 샘플이 2·3단계로 넘어가므로, 1단계의 비용 절감 이점이 희석될 수 있습니다.
3. **이산 그리드 탐색의 확장성 문제**:
   임계값 단계가 4단계 이상으로 확장되거나 연속형 다차원 파라미터를 최적화해야 할 경우 그리드 포인트 수가 지수적으로 증가하여 캘리브레이션 연산 복잡도가 급증할 수 있습니다.

---

## 실무 적용 가능성
- **엔터프라이즈 데이터 파이프라인 탑재**: Snowflake, Databricks, BigQuery 등에서 대규모 비정형 문서 대상 `LLM_FILTER(predicate, document)` 사용자 정의 함수(UDF)를 실행할 때, 백엔드 엔진으로 직접 적용하여 클라우드 API 비용을 즉각적으로 절감할 수 있습니다.
- **규제 산업군(금융·의료·법률) 도입 용이성**: 무조건적인 비용 절감이 아닌, $1-\alpha$ 신뢰수준 하에서 오차율 상한 $\epsilon$을 수학적으로 입증할 수 있어 컴플라이언스 요건을 충족하기에 매우 유리합니다.

---

## 관련 연구와 연결점
- **Model Cascades / FrugalGPT**: 모델 간 라우팅을 연구한 기존 작업 대비, 본 논문은 '데이터의 표현 형태(Evidence vs Full Doc)'와 '모델 용량'을 2차원적으로 융합했습니다.
- **Task Cascades**: 문서 조각과 전체를 구분했던 선행 연구의 한계를 지적하고, 결합 임계값 최적화 및 유한 모집단 통계 보증으로 확장했습니다.
- **Conformal Prediction / Risk-Controlling Prediction Sets**: 머신러닝 모델의 예측 신뢰도를 유한 표본에서 보장하는 통계적 보정 기법의 흐름을 LLM 캐스케이드 최적화에 성공적으로 접목했습니다.

---

## 원문 정보
- **Title**: CascadeFilter: Cost-Efficient Semantic Filtering with Joint Threshold Selection
- **Authors**: Yanji He, Tao Zhong, Hongyang Chen, Xiaobo Zhang, Mingyu Yang, Wei Wang
- **Venue/Repository**: arXiv Technical Report
- **Published**: 2026 (arXiv:2611.08367v1)
- **URL**: [https://arxiv.org/abs/2611.08367v1](https://arxiv.org/abs/2611.08367v1)

> *이 글은 자동 생성된 초안을 바탕으로 작성되었으며, 실제 상용 도입 전 캘리브레이션 세트 구성 및 대상 데이터 도메인에 대한 검증이 필요합니다.*