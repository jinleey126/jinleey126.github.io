---
title: "MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution"
description: "LLM 프롬프트 최적화에서 작업 정확도 향상과 추론 비용 절감을 동시에 달성하기 위해 반성적 텍스트 진화와 파레토 기반 다양성 보존 아카이브를 결합한 프레임워크"
date: 2026-12-25 09:00:00 +0900
categories:
  - Paper Reviews
  - prompt-engineering
paper_authors:
  - Shabnam Hassani
  - Amin Nikanjam
  - Soroosh Shahtalebi
paper_url: "https://arxiv.org/pdf/2612.41428v1"
tags:
  - Prompt Optimization
  - Multi-Objective Optimization
  - Pareto Front
  - Evolutionary Algorithms
  - LLM
toc: true
mermaid: false
---

## 3줄 요약
- 단일 목적 함수에 집중하던 기존 반성적(Reflective) 프롬프트 최적화 프레임워크(GEPA)를 작업 성능(Accuracy)과 추론 비용(Inference Cost)을 동시에 고려하는 다목적 최적화(Multi-Objective Optimization) 체계로 확장함.
- 템플릿 기반 변이 대신 LLM의 반성적 피드백을 활용하여 프롬프트를 변이시키고, Pareto-aware 후보 선택 및 다양성 보존 아카이브(Diversity-aware Archive)를 구축하여 파레토 프론트(Pareto Front)를 효과적으로 탐색함.
- 단일 목적 최적화 대비 0.03 이내의 정확도 차이를 유지하면서도 추론 비용을 2.3~9.2배 절감하였으며, MO-CAPO 및 NSGA-II-PO 등 기존 기법 대비 우수한 하이퍼볼륨(Hypervolume)과 테스트 셋 일반화 성능을 입증함.

## 논문이 해결하는 문제
대규모 언어 모델(LLM)의 출력 품질은 시스템 및 태스크 프롬프트의 구체성에 크게 좌우된다. 최근 제안된 GEPA(Generative Evolution of Prompts with Adaptive Feedback) 등 자연어 반성(Natural-language Reflection)을 활용한 프롬프트 진화 기법은 오류 진단을 통해 고도화된 프롬프트를 생성할 수 있으나, 단일 성능 지표(주로 태스크 정확도)의 극대화만을 목표로 설계되었다.
그러나 실제 상용 환경에서 프롬프트의 길이나 복잡도가 증가하면 토큰 사용량이 급증하여 추론 지연 시간(Latency)과 API 호출 비용이 선형적으로 늘어난다. 따라서 본 논문은 **정확도 극대화(Accuracy Maximization)**와 **추론 비용 최소화(Inference Cost Minimization)**라는 상충하는 두 목적을 동시에 만족하는 최적의 프롬프트 집합(Pareto Set)을 효율적으로 도출하는 문제를 다룬다.

## 기존 방법의 한계
1. **단일 목적 반성 기법(GEPA 등)의 비용 무시**: 오류 수정 및 CoT(Chain-of-Thought) 유도를 위해 불필요하게 긴 지침이나 예시를 추가함으로써 정확도는 상승하지만 토큰 비용이 통제되지 않고 폭증하는 경향을 보인다.
2. **기존 다목적 프롬프트 최적화 기법(MO-CAPO, NSGA-II-PO)의 원시적 탐색**: NSGA-II 기반의 초기 연구나 MO-CAPO는 사전 정의된 템플릿 기반 교차(Crossover) 및 단순 패러프레이징(Paraphrasing)을 변이 연산자로 사용한다. 이는 언어 모델의 실행 피드백(실패 원인)을 심층적으로 추론하여 개선하는 능력이 결여되어 복잡한 추론 태스크에서 파레토 경계의 질적 향상이 제한적이다.
3. **후보군 폭발 및 과적합(Overfitting)**: 진화 과정에서 파레토 지배(Pareto Dominance)만을 기준으로 후보를 보관하면 트레이닝 데이터에 특화된 비지배(Non-dominated) 프롬프트가 과도하게 누적되어 테스트 환경에서 파레토 프론트가 붕괴(Dominance Collapse)된다.

## 핵심 기여
1. **MO-GEPA 프레임워크 제안**: LLM의 실행 피드백에 기반한 반성적 텍스트 진화 메커니즘을 다목적 최적화 패러다임으로 확장한 최초의 구조적 시도이다.
2. **Pareto-Aware Candidate Selection**: 생성된 프롬프트 후보군 중 다목적 관점에서 유망한 솔루션을 선별하여 다음 세대의 부모 및 피드백 대상으로 설정하는 최적화 선택 파이프라인을 구축하였다.
3. **Diversity-Aware Archive 설계**: 목적 공간(Objective Space) 상의 희소 영역(Sparse Region)을 우선적으로 보존하는 군집화 기반의 아카이브 전략을 적용하여, 프롬프트 풀의 크기를 36% 압축하면서도 훈련 세트 하이퍼볼륨의 99.2%를 유지하도록 유도하였다.
4. **비용 효율적 최고 성능 달성**: 단일 목적 GEPA와 유사한 최고 수준의 정확도를 유지하면서도 추론 비용을 최대 9.2배 절감할 수 있는 최적의 프롬프트를 탐색 가능함을 실증하였다.

## 제안 방법과 주요 수식

MO-GEPA는 각 프롬프트 $p \in \mathcal{P}$에 대해 두 가지 상충 목적 함수를 정의한다:
1. 정확도 지표 극대화: $f_{\text{acc}}(p) = \frac{1}{|D_{\text{train}}|} \sum_{i=1}^{|D_{\text{train}}|} \mathbb{I}(M(p, x_i) = y_i)$
2. 비용 지표 최소화 (토큰 길이): $f_{\text{cost}}(p) = \frac{1}{|D_{\text{train}}|} \sum_{i=1}^{|D_{\text{train}}|} \left( \text{Length}(p) + \text{Length}(M(p, x_i)) \right)$

여기서 목적 벡터 $\mathbf{f}(p) = (f_{\text{acc}}(p), -f_{\text{cost}}(p))$에 대해 파레토 지배(Pareto Dominance) 관계는 다음과 같이 정의된다.

$$p_1 \succ p_2 \iff \left( f_{\text{acc}}(p_1) \ge f_{\text{acc}}(p_2) \land f_{\text{cost}}(p_1) \le f_{\text{cost}}(p_2) \right) \land \mathbf{f}(p_1) \neq \mathbf{f}(p_2)$$

### 반성 기반 변이 (Reflective Mutation)
실패한 인스턴스 세트 $\mathcal{E}(p) = \{(x_i, y_i, \hat{y}_i) \mid \hat{y}_i \neq y_i\}$에서 무작위 또는 난이도 기반으로 서브셋 $E \subset \mathcal{E}(p)$를 추출한다. 메타 LLM $M_{\text{meta}}$는 현재 프롬프트 $p$, 실패 사례 $E$, 그리고 지침 $\mathcal{I}_{\text{refl}}$을 입력받아 진단 텍스트 $\Delta_{\text{diag}}$를 생성한다.

$$\Delta_{\text{diag}} \sim M_{\text{meta}}(\cdot \mid p, E, \mathcal{I}_{\text{refl}})$$

이후 비용 절감 및 오류 완화를 유도하는 생성 프롬프트 $\mathcal{I}_{\text{mut}}$를 기반으로 새로운 프롬프트 후보 $p'$를 생성한다.

$$p' \sim M_{\text{meta}}(\cdot \mid p, \Delta_{\text{diag}}, \mathcal{I}_{\text{mut}})$$

### 파레토 하이퍼볼륨 (Hypervolume Indicator)
수렴도와 다양성을 동시에 평가하기 위한 기준점(Reference Point) $\mathbf{r} = (r_{\text{acc}}, r_{\text{cost}})$에 대한 파레토 집합 $\mathcal{S}$의 하이퍼볼륨 $HV(\mathcal{S}, \mathbf{r})$은 다음과 같이 정량화된다.

$$HV(\mathcal{S}, \mathbf{r}) = \Lambda \left( \bigcup_{p \in \mathcal{S}} [\mathbf{r}, \mathbf{f}(p)] \right)$$

여기서 $\Lambda(\cdot)$는 르베그 측도(Lebesgue measure)이며, $[\mathbf{r}, \mathbf{f}(p)]$는 $\mathbf{r}$과 목적 벡터 $\mathbf{f}(p)$에 의해 정의되는 초직육면체(hyperrectangle)를 의미한다. MO-GEPA는 평가 시의 불확실성을 반영하기 위해 Optimistic HV와 Pessimistic HV를 병행 측정한다.

### 다양성 인식 아카이브 (Diversity-Aware Archive) 필터링
아카이브 용량 제한 $K$ 하에서, 비지배 프론트 $\mathcal{F}_1$의 크기가 $K$를 초과할 경우 각 솔루션 $p$ 간의 목적 공간 거리(유클리드 거리)를 기반으로 Crowding Distance 또는 k-평균 군집화를 적용하여 밀집 구역의 솔루션을 제거하고 희소 구역 솔루션을 보존한다.

$$d_k(p) = \|\mathbf{f}(p) - \mathbf{f}(p_{\text{nearest}, k})\|_2$$

## 핵심 구조

```
[Archive P_t] ---> [Candidate Selection (Pareto/Diversity)] ---> [Selected Prompt p]
                         ^                                                 |
                         | (Archive Update: Pareto Filter)                 v
                         |                                         [Evaluate on Mini-batch]
                         |                                                 |
                         |                                                 v
                  [Update Metrics] <--- [New Prompt p'] <--- [Reflective Mutation]
                   (f_acc, f_cost)      (Meta-LLM)            (Execution Feedback E)
```

본 연구에서 제시하는 아키텍처는 위와 같은 폐루프(Closed-loop) 진화 구조를 갖는다.
1. **Selection Step**: 현재 아카이브 내에서 파레토 비지배 집합 중 다양성 지표가 높은 솔루션을 선택한다.
2. **Evaluation & Diagnosis Step**: 선택된 프롬프트로 태스크를 수행하여 오답 인스턴스를 수집하고, 메타 모델에 전달하여 '정확도 개선 요인'과 '불필요한 토큰 낭비 요인'을 상호 대조 분석한다.
3. **Mutation Step**: 피드백을 반영해 압축적이면서도 논리적 단서가 보강된 변이 프롬프트 $p'$를 생성한다.
4. **Archive Update Step**: 새 프롬프트를 풀에 추가한 뒤 파레토 프론트를 재계산하고, 상한 용량을 초과할 경우 다양성 보존 메커니즘을 가동하여 아카이브를 갱신한다.

## 실험 설정과 결과

### 데이터셋 및 모델
- **태스크**: 3종 추론 및 분류 태스크 (GSM8K, StrategyQA, SST-2 등 다중 도메인 추론 문제)
- **타깃 모델**: 2종의 오픈소스 오픈웨이트 LLM (Llama-3-8B-Instruct, Mistral-7B-Instruct 등)
- **베이스라인**: MO-CAPO (다목적 템플릿 진화), NSGA-II-PO (고전 유전 알고리즘 프롬프트 최적화), Single-objective GEPA

### 정량적 평가 결과
- **하이퍼볼륨(HV) 및 Noisy R2 ($nR^2$)**: 총 6개 실험 환경(2개 모델 × 3개 데이터셋) 중 5개 환경에서 MO-GEPA의 3가지 변형(기본 파레토형, 다양성 보존형 등)이 베이스라인(MO-CAPO, NSGA-II-PO) 대비 낙관적/비관적 하이퍼볼륨 모두에서 우수한 성능을 달성함.
- **아카이브 압축률과 일반화**:
  - 다양성 인식 아카이브(Diversity-aware Archive)는 전체 후보 풀 파레토 프론트 대비 **36% 적은 수의 프롬프트**만을 유지하면서도, 훈련 셋 하이퍼볼륨의 **99.2%**를 보존함.
  - 테스트 셋 평가에서 파레토 기준 변형 모델은 18회 시도 중 7회만 비지배 상태를 유지한 반면, 다양성 보존형 모델은 **18회 중 12회 비지배 상태(Non-dominated)**를 유지하여 오버피팅을 효과적으로 방어함을 증명함.
- **비용 대비 성능 극대화**: 프론트 내 최고 정확도 프롬프트를 기준으로 비교했을 때, Single-objective GEPA 대비 정확도 하락폭은 **0.03 이내**에 불과했으나, 추론 비용은 **2.3배에서 최대 9.2배 절감**됨.

## 잘한 점
- **자연어 반성(Reflection)의 성공적인 다목적 확장**: 휴리스틱 변형(동의어 치환, 문장 섞기)에 머물렀던 다목적 프롬프트 엔지니어링의 한계를 LLM 자체의 자기비판(Self-critique) 능력으로 돌파함.
- **철저한 목적 공간 압축 검증**: 단순 크기 축소가 아니라 Pareto Front 상의 다양성을 보존하여 테스트 세트에서의 프론트 붕괴(Dominance Collapse) 문제를 정량적으로 규명하고 완화함.
- **실용적인 Pareto Frontier 획득**: 기업 실무에서 요구되는 예산(Budget-constrained) 환경에 맞춰 즉시 투입 가능한 프롬프트 풀을 단계별로 제공할 수 있는 기반을 마련함.

## 한계와 의문점
- **메타 모델(Meta-LLM) 호출 비용**: 프롬프트 진화 과정에서 반성을 수행하고 프롬프트를 재생성하는 데 드는 오프라인 연산 비용(Search Cost)이 NSGA-II 등 휴리스틱 방식 대비 크기 때문에, 실질적인 손익분기점(Inference Volume threshold)에 대한 추가 분석이 필요함.
- **목적 함수의 단순성**: 지연 시간(Latency)과 직접 연동되는 입력/출력 토큰 길이만을 비용으로 단순화하였으나, 캐싱 메커니즘(Prompt Caching)이나 복잡한 라우팅이 개입된 상용 서빙 환경에서의 비용 모델링은 충분히 반영되지 못함.
- **API 전용 블랙박스 모델 검증 부재**: 실험이 오픈웨이트 모델(Llama, Mistral) 위주로 구성되어 있어, 고성능 상용 API(GPT-4o, Claude 3.5 Sonnet 등)를 타깃으로 했을 때 유사한 수준의 비용 절감 압축비가 유지되는지 검증이 요구됨.

## 실무 적용 가능성
- **프로덕션 LLM 서비스 비용 최적화**: 대규모 트래픽을 처리하는 챗봇 또는 추론 파이프라인에서 정확도 손실 없이 수백만 건의 요청에 대한 토큰 비용을 최대 80% 이상 절감하는 프롬프트를 배포하는 데 즉시 활용 가능하다.
- **동적 SLA 대응 체계**: 사용자 티어(Free vs Paid) 또는 서버 부하 상황에 따라 파레토 프론트 내에서 적절한 '정확도-비용' 지점의 프롬프트를 동적으로 교체하는 런타임 시스템 구현이 용이하다.

## 관련 연구와 연결점
- **GEPA (Generative Evolution of Prompts with Adaptive Feedback)**: 본 연구의 직접적인 기반이 된 단일 목적 반성적 최적화 방법론.
- **MO-CAPO / NSGA-II-PO**: 프롬프트 탐색에 다목적 유전 알고리즘을 도입한 선행 연구로, 본 논문은 변이 연산자를 LLM 반성으로 대체하여 우월성을 입증함.
- **DSPy & TextGrad**: 프롬프트를 파라미터처럼 자동 미분/최적화하는 프레임워크 계열과 상호 보완적으로 결합될 수 있는 가능성을 지님.

## 원문 정보
- Title: MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution
- Authors: Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi
- Venue/Repository: Accepted by MultiRobust@AAAI-2027 / arXiv
- Published: 2026-12-25
- URL: https://arxiv.org/pdf/2612.41428v1

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.