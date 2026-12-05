---
title: "StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery"
description: "LLM 기반 취약점 탐지 에이전트의 사후 패치 특이도 붕괴와 확률적 최적화 불안정성을 해결하기 위해 단계별 오류 귀인과 통계적 게이트 기반 자기 개선 프레임워크를 제안한 논문"
date: 2024-12-18 09:00:00 +0900
categories:
  - papers
  - software-security
paper_authors:
  - Jingyang Lu
  - Jingwei Zhang
  - Jialin Yu
  - Ting Liu
  - Huang Xia
  - Ke Huang
  - Paul Zhou
  - Shawn Yang
  - Yang Chen
  - Huayi Li
  - Yulong Zhang
  - Zhixian Yan
paper_url: "https://arxiv.org/abs/2612.06134v1"
tags:
  - LLM Agent
  - Vulnerability Discovery
  - Recursive Self-Improvement
  - Benchmark Contamination
toc: true
mermaid: false
---

## 3줄 요약

1. 기존 LLM 취약점 탐지 에이전트는 패치 이전 코드에 대한 높은 재현율(Recall 74.84%~76.96%)에 비해 패치 이후 코드에 대한 특이도(Specificity 39.22%~43.12%)가 무작위 추측 수준으로 붕괴하는 치명적인 결함이 존재합니다.
2. 가설 생성(Stage-1)과 에이전트 검증(Stage-2)을 분리 분석한 결과, 패치 후 거짓 양성(False Positive)의 56.9%가 무관한 코드로 시선이 분산되는 '주제 전이(Topic Shift)'에서 기인함을 규명하였습니다.
3. 데이터 누수를 차단한 쌍체(Paired) 벤치마크와 승자의 저주(Winner's Curse)를 방지하는 통계적 다중 게이트 기반 재귀적 자기 개선(RSI) 루프를 구축하여, 탐색 이득(+2.26%p)과 홀드아웃 검증 이득(+1.83%p)을 검증했습니다.

---

## 논문이 해결하는 문제

대규모 언어 모델(LLM)을 기반으로 자율적으로 소프트웨어 저장소를 탐색하고 보안 취약점을 식별·검증하는 에이전트 시스템이 주목받고 있습니다. 그러나 이러한 에이전트가 자체 실행 궤적(Execution Trajectory)으로부터 스스로 진화하는 재귀적 자기 개선(Recursive Self-Improvement, RSI) 루프를 수행할 때 다음과 같은 세 가지 구조적 장벽에 부딪힙니다.

1. **기존 벤치마크의 데이터 오염(Benchmark Contamination):** 학습 데이터셋에 패치 커밋 정보나 정답 레이블이 누수되어 있거나, 패치 전/후의 극성이 뒤바뀌어 에이전트의 실제 일반화 성능 측정이 불가능합니다.
2. **사후 패치 특이도 붕괴(Post-fix Specificity Collapse):** 엔드-투-엔드(End-to-End) 에이전트들은 취약한 코드($C_{pre}$)에 대해서는 높은 탐지율을 보이지만, 취약점이 패치된 동일 코드($C_{post}$)를 제공했을 때도 여전히 취약점이 존재한다고 판단(False Positive)하여 특이도가 동전 던지기 수준으로 급락합니다.
3. **확률적 최적화의 높은 분산(High-Variance Optimization):** LLM 디코딩 특성상 동일 샘플에 대한 판정이 뒤바뀌는 궤적 플립률(Trajectory Flip Rate)이 14%~15%에 달합니다. 이로 인해 단순한 반성적 프롬프트 개선(Reflective Prompt Evolution)을 적용하면 검증 세트의 우연한 노이즈에 과적합(Overfitting)되거나 특이도를 높이는 대가로 재현율을 희생하는 왜곡 현상이 발생합니다.

---

## 기존 방법의 한계

기존 취약점 탐지 벤치마크 및 LLM 기반 에이전트 접근법은 다음과 같은 근본적 한계를 지닙니다.

- **비쌍체형(Non-paired) 평가 체계:** 단일 취약점 함수나 파일 단위로만 평가하여, 모델이 실제로 취약점의 논리적 메커니즘을 이해했는지 아니면 복잡한 코드 스타일이나 취약점 함수라는 사전 편향에 기대어 무조건 "취약함"을 출력하는지 구별하지 못합니다.
- **단일 단계 평가(Black-box Attribution):** 취약점 가설 설정(Hypothesis Generation)과 도구 기반 동적/정적 검증(Verification)이 단일 루프 안에서 뒤섞여 있어, 패치된 코드에서 거짓 양성이 발생하는 원인이 가설 생성 단계의 오류인지, 검증 에이전트의 환각인지 귀인(Attribution)할 수 없습니다.
- **자기 개선 최적화 시 '승자의 저주(Winner's Curse)':** 유전 알고리즘이나 LLM 기반 프롬프트 돌연변이 기법은 반복 탐색 과정에서 확률적 이상치(Stochastic Outliers)를 실제 성능 향상으로 오인하여 채택함으로써, 홀드아웃 테스트 세트에서 성능이 퇴보하는 통계적 한계를 노출합니다.

---

## 핵심 기여

1. **무누수 쌍체 벤치마크 구축 (PairVuln):** 5단계 자동 정제 파이프라인을 통해 정답 레이블 누수를 원천 차단한 `PairVuln-Single`(1,241쌍)과 다중 파일 대상의 `PairVuln-Multi`(203쌍) 커밋 쌍(Commit-pair) 벤치마크를 정립했습니다.
2. **단계 분리 귀인 기법(Stage-Decoupled Attribution):** 교사 강제 가설 카드(Teacher-Forced Hypothesis Cards) 메커니즘을 도입하여 패치 후 거짓 양성의 56.9%가 Stage-1의 '패치 후 주제 전이(Topic Shift)' 때문임을 수학적·실증적으로 규명했습니다.
3. **StageGate-RSI 프레임워크 제안:** 사분면 대조 쌍 반성(Four-Quadrant Contrastive Reflection)과 승자의 저주를 차단하는 사전 등록 통계 게이트(Pre-registered Multi-gate Statistical Defense Protocol)를 갖춘 7단계 RSI 외부 루프를 설계하여 안정적인 성능 향상을 달성했습니다.

---

## 제안 방법과 주요 수식

### 1. 쌍체 평가 지표 및 목적 함수 정립

커밋 쌍을 $\mathcal{D} = \{(C_{pre}^{(i)}, C_{post}^{(i)})\}_{i=1}^N$이라 정의합니다. 여기서 $C_{pre}$의 정답 레이블은 $y_{pre} = 1$(취약함), $C_{post}$의 레이블은 $y_{post} = 0$(패치됨, 취약하지 않음)입니다. 에이전트의 이진 분류 예측을 $\hat{y} \in \{0, 1\}$이라 할 때, 세 가지 핵심 평가 지표는 다음과 같습니다.

$$R_{pre} = \mathbb{E}_{(C_{pre}, 1) \sim \mathcal{D}} [\mathbb{I}(\hat{y}(C_{pre}) = 1)]$$

$$S_{post} = \mathbb{E}_{(C_{post}, 0) \sim \mathcal{D}} [\mathbb{I}(\hat{y}(C_{post}) = 0)]$$

$$Acc_{pair} = \mathbb{E}_{(C_{pre}, C_{post}) \sim \mathcal{D}} [\mathbb{I}(\hat{y}(C_{pre}) = 1 \land \hat{y}(C_{post}) = 0)]$$

여기서 $\mathbb{I}(\cdot)$는 지시 함수(Indicator Function)입니다. 쌍체 정확도 $Acc_{pair}$는 모델이 취약점 코드를 성공적으로 식별하고, **동시에** 수정된 코드에 대해 거짓 경보를 울리지 않아야만 성공으로 판정하므로 통계적 우연에 의한 점수 상승을 강력하게 배제합니다.

### 2. 단계 분리 귀인 메커니즘 (Stage-Decoupled Attribution)

엔드-투-엔드 시스템의 예측 과정은 가설 생성($H$)과 에이전트 검증($V$)의 결합 확률로 분해됩니다.

$$P(\hat{y} = 1 \mid C) = \sum_{H} P_{Stage1}(H \mid C) \cdot P_{Stage2}(\hat{y} = 1 \mid C, H)$$

저자들은 패치 후 코드 $C_{post}$에서 발생하는 오경보의 근원을 추적하기 위해 교사 강제 가설 카드 $H_{pre}^*$(패치 전 코드 $C_{pre}$에서 생성된 정답 가설)를 강제로 $C_{post}$의 Stage-2 입력으로 주입합니다:

$$S_{post}^{forced} = \mathbb{E}_{C_{post}} [1 - P_{Stage2}(\hat{y} = 1 \mid C_{post}, H_{pre}^*)]$$

실험 결과, $S_{post}^{forced}$는 기본 엔드-투-엔드 $S_{post}$ 대비 **+32.36%p (75.48%)**로 급등합니다. 이는 Stage-2 검증기가 본질적으로 패치 여부를 식별하지 못하는 것이 아니라, Stage-1 가설 생성기가 패치된 코드 $C_{post}$를 보았을 때 기존 버그가 사라지자 무관한 다른 코드 영역으로 시선을 옮겨 억지 가설을 생성하는 '주제 전이(Topic Shift)'가 주요 원인(56.9%)임을 증명합니다.

### 3. 통계적 다중 게이트(Multi-Gate Statistical Defense) 프로토콜

RSI 루프에서 프롬프트 루브릭 $R$이 반복 진화할 때, 우연한 샘플 플립으로 인한 과적합을 방지하기 위해 3단계 게이팅 기준을 사전 등록(Pre-registered)하여 엄격히 적용합니다.

루브릭 갱신 $\Delta R: R_t \to R_{t+1}$이 후보로 주어졌을 때 채택 조건은 다음과 같습니다:

$$\text{Accept}(R_{t+1}) = g_{rec}(\Delta R) \land g_{spec}(\Delta R) \land g_{stat}(\Delta R)$$

여기서 각 게이트의 판정 조건은 다음과 같습니다:

1. **재현율 보존 게이트 ($g_{rec}$):** 특이도를 높이기 위해 취약점 탐지 자체를 회피하는 보수적 퇴행(Conservative Degeneracy)을 방지합니다.
   $$g_{rec} \iff \Delta R_{pre} \ge -\epsilon_{rec} \quad (\epsilon_{rec} \ge 0)$$
2. **특이도 향상 게이트 ($g_{spec}$):** 패치 후 오탐을 감소시키는 최소 마진 $\tau_{spec}$을 확보해야 합니다.
   $$g_{spec} \iff \Delta S_{post} \ge \tau_{spec}$$
3. **승자의 저주 방지 통계 유의성 검정 ($g_{stat}$):** 쌍체 궤적 플립 $\tau \approx 0.15$ 환경에서 성능 차이가 우연이 아님을 맥니마 검정(McNemar's Test) 또는 쌍체 이항 검정을 통해 유의수준 $\alpha = 0.05$ 하에서 검증합니다.
   $$p\text{-value}(\Delta Acc_{pair}) < \alpha$$

---

## 핵심 구조

```
[ PairVuln Benchmark Curation ]
   ├── Commit Extraction & Filtering (Strict Polarity)
   └── Zero-Leakage Ground-Truth Isolation
                   │
                   ▼
[ Stage-Decoupled Vulnerability Agent ]
   ├── Stage-1: Hypothesis Generation ───> [ Hypothesis Card (Location / Trigger) ]
   │                                                 │
   │   (Teacher-Forcing Injection: H_{pre}*)         │
   │                                                 ▼
   └── Stage-2: Agentic Verification <───────────────┘
                   │
                   ▼
[ 7-Slot RSI Outer Loop & Multi-Gate ]
   ├── 4-Quadrant Contrastive Pair Reflection
   │     (Pre-Hit/Post-Hit, Pre-Hit/Post-Miss, etc.)
   └── Pre-Registered Statistical Gating
         ├── Gate 1: Recall Preservation Check
         ├── Gate 2: Specificity Minimum Margin
         └── Gate 3: Hypothesis Significance Test (p < 0.05)
```

> **원문 핵심 다이어그램 설명 (Figure 1: Overview of StageGate-RSI Framework 참조 권장)**  
> 독자는 논문의 1페이지 또는 개요 섹션에 수록된 Figure 1 다이어그램을 참조할 필요가 있습니다. 해당 구조도는 세 개의 주요 블록으로 구성되어 있습니다:  
> 1. **좌측 블록 (PairVuln Curation):** GitHub 저장소 커밋 트리에서 취약점 수정 커밋을 추출한 뒤, 보안 설명글 및 메시지를 마스킹하여 $C_{pre}$와 $C_{post}$ 간의 데이터 누수를 원천 배제하는 5단계 정제 파이프라인.  
> 2. **중앙 블록 (Stage-Decoupled Attribution Architecture):** 입력 코드가 Stage-1(LLM 기반 의심 지점 및 PoC 논리 가설 생성)을 거쳐 표준화된 JSON 규격의 'Hypothesis Card'로 패키징되고, Stage-2(터미널 도구, 코드 탐색기, 동적 검증기를 갖춘 자율 에이전트)로 전달되는 흐름. 여기서 $H_{pre}^*$가 $C_{post}$로 분기되는 Teacher-Forcing 제어 경로가 명시됨.  
> 3. **우측 블록 (Gated RSI Outer Loop):** 4분면(True Positive, False Alarm on Patched, Missed Vulnerability, True Negative) 대조 분석을 통해 Base Rubric을 개선하고, 다중 통계 게이트($g_{rec}, g_{spec}, g_{stat}$)를 통과한 프롬프트 업데이트만 시스템에 영구 커밋되는 피드백 루프.

---

## 실험 설정과 결과

### 1. 벤치마크 및 모델 환경
- **데이터셋:** `PairVuln-Single`(단일 파일 변경, 1,241 쌍), `PairVuln-Multi`(다중 파일 프로젝트 레벨, 203 쌍).
- **기반 LLM 백본:** GPT-4o, Claude 3.5 Sonnet 및 오픈소스 계열 모델.
- **반복 평가:** 확률적 노이즈를 측정하기 위해 온도(Temperature) $T \in [0.2, 0.7]$에서 독립 궤적 3회 이상 샘플링.

### 2. 단계 분리 귀인 실험 결과
엔드-투-엔드 baseline 에이전트는 $C_{pre}$에 대해 74.84%~76.96%의 높은 재현율을 기록했으나, $C_{post}$에 대한 특이도는 **39.22%~43.12%**로 사실상 무용지물 수준이었습니다.

- **Hypothesis Card 강제 주입($H_{pre}^* \to C_{post}$):** 특이도가 **75.48% (+32.36%p)**로 급상승, 쌍체 정확도 $Acc_{pair}$는 **73.23% (+14.25%p)** 달성.
- **오탐 원인 귀인 정량화:** 엔드-투-엔드 오탐 중 **56.9%**는 패치로 인해 원래 취약점이 제거되었음에도 Stage-1이 코드 내 다른 무관한 로직을 취약점으로 지목하는 '주제 전이(Topic Shift)'에 기인함.
- **Location-only 제약 실험:** 위치 정보만 제공되고 취약점 유형 설명이 배제된 상태에서는 Stage-2 검증기의 오탐 중 약 **70%**가 취약점이 아닌 경미한 코드 스멜(Code Smell)이나 성능 이슈를 보안 결함으로 확대 해석한 것임이 확인됨.

### 3. 통계적 게이트 기반 RSI 성능
- **비통제 진화(Naive Evolution):** 검증 세트 점수는 5%p 이상 급등했으나, 홀드아웃 테스트 세트에서는 특이도가 역행하거나 재현율이 붕괴되는 전형적인 승자의 저주 현상 관측.
- **StageGate-RSI 적용:** 
  - 검색 탐색 이득(Search Gain): **+2.26%p** 확정 달성.
  - 홀드아웃 검증 이득(Held-out Validation Gain): **+1.83%p** 및 특이도 **+6.67%p** 향상.
  - 영역 한정 기본 루브릭(Section-bounded base rubric) 진화를 통해 에이전트의 불필요한 과잉 탐색 행동 억제 성공.

---

## 잘한 점

1. **치명적인 벤치마크 맹점 타격:** 기존 보안 에이전트 논문들이 간과했던 '패치된 코드에 대한 오탐(False Positive)' 문제를 정면으로 지적하고, 쌍체 정확도($Acc_{pair}$)라는 엄밀한 평가 잣대를 구축했습니다.
2. **명쾌한 원인 분해론:** 단순 성능 비교에 그치지 않고 가설 생성(Stage-1)과 가설 검증(Stage-2)을 인터페이스 카드로 격리하여, 성능 저하의 주원인이 Stage-2의 검증 실패가 아닌 Stage-1의 산만한 주제 전이임을 엄밀히 증명했습니다.
3. **확률적 최적화의 현실 인정과 통계적 방어:** LLM 에이전트 최적화에서 발생하는 15% 수준의 궤적 변동성(Flip Rate)을 인정하고, 이를 제어하기 위해 승자의 저주 방지용 통계적 가설 검정을 최적화 루프에 내재화한 점은 다른 자율 에이전트 연구에도 시사하는 바가 큽니다.

---

## 한계와 의문점

1. **Stage-1 자율 생성 의존성:** 정답 가설 $H_{pre}^*$를 주입했을 때 특이도가 크게 올랐다는 점은 역으로 실제 완전 자율 배포 환경(정답 가설이 없는 제로데이 탐색 환경)에서 Stage-1의 품질을 통제하기가 여전히 극도로 어렵다는 사실을 반증합니다.
2. **컴퓨팅 비용 장벽:** 7단계 루프와 다중 통계 게이트(유의수준 검정용 반복 샘플링)를 거치려면 단일 최적화 단계마다 수천 번의 에이전트 실행이 요구되므로, 토큰 비용 및 실행 시간 측면에서 실무적 도입 장벽이 높습니다.
3. **동적 실행 인프라 종속성:** 본 연구의 다중 파일 벤치마크(PairVuln-Multi) 검증 시, 복잡한 외부 종속성을 지닌 C/C++ 프로젝트나 레거시 빌드 시스템 환경에서 에이전트 도구의 실행 신뢰도가 어디까지 유지될 수 있는지에 대한 추가 검증이 필요합니다.

---

## 실무 적용 가능성

- **CI/CD 파이프라인 정적/동적 보안 게이트:** StageGate-RSI에서 규명된 '가설 카드 분리' 방식은 실무 SecOps 도구에 즉시 적용 가능합니다. 1차 LLM이 의심 코드를 리포트하면, 독립적인 2차 검증 에이전트가 패치 전후 diff를 대조하여 PR(Pull Request) 병합 여부를 결정하도록 파이프라인을 구축할 수 있습니다.
- **보안 감사 비용 절감:** 사후 특이도가 40% 수준인 기존 도구는 보안 분석가에게 엄청난 양의 오탐 알람 피로를 유발하지만, 특이도를 75% 이상으로 방어함으로써 분석가의 수동 검증 비용을 대폭 줄일 수 있습니다.

---

## 관련 연구와 연결점

- **CyberSecEval / SWE-bench:** 소프트웨어 엔지니어링 및 취약점 탐지 벤치마크로서 본 논문의 PairVuln 파이프라인은 SWE-bench 스타일의 실제 실행 환경 격리 기법을 보안 분야의 쌍체 평가 체계로 확장했습니다.
- **TextGrad / DSPy / Self-Refine:** 프롬프트 최적화 및 에이전트 자기 반성 루프 연구와 직결되며, 본 논문은 이들 기법이 가진 고질적 문제인 '검증 세트 과적합 및 노이즈 피팅'을 통계적 다중 게이트(Statistical Gating)로 해결하는 엔지니어링 패러다임을 제공합니다.

---

## 원문 정보

- **Title:** StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery
- **Authors:** Jingyang Lu, Jingwei Zhang, Jialin Yu, Ting Liu, Huang Xia, Ke Huang, Paul Zhou, Shawn Yang, Yang Chen, Huayi Li, Yulong Zhang, Zhixian Yan
- **Venue/Repository:** arXiv preprint
- **Published:** 2024 (arXiv:2612.06134v1)
- **URL:** [https://arxiv.org/abs/2612.06134v1](https://arxiv.org/abs/2612.06134v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.