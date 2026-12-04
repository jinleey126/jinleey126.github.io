---
title: "Grounded Policy Learning for Computer Use Agents"
description: "컴퓨터 제어 에이전트가 화면을 보지 않고 사전 행동 이력에 의존해 그럴듯한 행동을 맹목적으로 수행하는 문제를 반사실적 상태 쌍 기반 강화학습(GPL)과 민감도 벤치마크(CUASense)로 해결한 연구"
date: 2026-03-31 09:00:00 +0900
categories:
  - Paper Reviews
  - multimodal-agents
paper_authors:
  - Hyunseo Yang
  - Byungwoo Jeon
  - Jinheon Baek
  - Jinwoo Shin
paper_url: "https://arxiv.org/pdf/2612.04357v1"
tags:
  - Computer Use Agents
  - Reinforcement Learning
  - Multimodal LLM
  - Visual Grounding
  - Counterfactual Learning
toc: true
mermaid: false
---

## 3줄 요약
- **문제 정의**: 기존 Computer Use Agent(CUA)는 완벽한 인간 시연 데이터 기반 모방 학습(SFT)의 한계로 인해, 현재 스크린을 정밀하게 읽지 않고 지시문과 과거 행동 이력에만 의존해 그럴듯한(plausible) 행동을 맹목적으로 생성함.
- **해결 방안**: 지시문과 과거 이력은 유지한 채 현재 스크린 및 스크린 텍스트 설명에 반사실적(counterfactual) 섭동을 가한 상태 쌍을 구성하고, 화면 접지 여부를 직접 보상하는 **Grounded Policy Learning (GPL)** 강화학습 프레임워크를 제안함.
- **주요 성과**: 화면 변경 시 행동 변화율을 측정하는 **CUASense** 벤치마크를 도입하고, 1K 시연 데이터만으로 OSWorld-Verified 성공률을 Qwen3.5-9B 기준 37.6%에서 48.0%로 대폭 개선함.

---

## 논문이 해결하는 문제
멀티모달 대규모 언어 모델(MLLM) 기반의 CUA(Computer Use Agent)는 데스크톱 스크린샷 $s_t$을 관찰하고 마우스 클릭, 키보드 입력, 좌표 지정 등의 액션 $a_t$을 순차적으로 수행합니다. 그러나 실제 운영 환경에서 에이전트는 애플리케이션의 로딩 지연, 예기치 않은 팝업 창, UI 레이아웃 변경 등 화면 상의 명확한 시각적 단서를 무시한 채, 오직 사용자 지시문 $x$와 과거 성공 이력 $a_{<t}$에만 기반하여 다음 행동을 추론하는 **비접지적 행동(ungrounded open-loop execution)** 문제를 빈번하게 노출합니다.

이로 인해 잘못된 UI 요소 클릭, 로딩 중인 화면에 대한 조기 입력, 닫힌 모달 창 재클릭 등 심각한 실행 실패가 누적되며 장기적(long-horizon) 제어 성능이 급격히 저하됩니다.

---

## 기존 방법의 한계
1. **모방 학습(Imitation Learning) 데이터셋의 완벽성 편향(Perfection Bias)**:
   대다수 CUA는 인간 전문가가 기록한 성공 궤적(demonstration)을 통해 지도 학습(Supervised Fine-Tuning, SFT)됩니다. 이 데이터에서는 모든 이전 액션이 즉각적으로 의도한 상태 전이를 유발하므로, 에이전트는 $P(a_t \mid x, a_{<t}, s_t)$를 최적화할 때 정보 밀도가 높은 $s_t$를 세밀하게 인코딩하기보다 $P(a_t \mid x, a_{<t})$만으로도 훈련 손실을 쉽게 낮출 수 있는 지름길(shortcut) 학습에 빠집니다.
2. **사후 검증(Self-Correction/Critique) 방식의 비효율성**:
   행동을 실행한 뒤 추가적인 피드백 LLM이나 환경 보상을 통해 재시도하는 방식은 에이전트의 롤아웃 비용을 크게 증가시키며, 원천적으로 정책 신경망(policy network)이 시각 입력을 무시하는 원인을 직접 교정하지 못합니다.
3. **화면 민감도(Screen Sensitivity) 평가 지표의 부재**:
   기존 벤치마크(OSWorld, WebArena 등)는 최종 태스크 성공 여부만 측정하므로, 에이전트가 화면을 정밀하게 읽어서 성공한 것인지, 아니면 우연히 정적 스크립트 실행처럼 맞아떨어진 것인지 구별할 수 없습니다.

---

## 핵심 기여
1. **GPL (Grounded Policy Learning) 제안**: 에이전트가 화면을 무시하고 행동을 결정할 수 없도록 반사실적 상태 쌍(Counterfactual State Pairs)을 구축하고, 현재 화면에 실제로 근거한 행동에 대해서만 명시적 마진 보상을 부여하는 정책 강화학습 파이프라인을 구축했습니다.
2. **세밀한 반사실적 상태 합성 기법**: 
   - 스크린 설명 문장 중 단 하나를 인접 스텝(이전 또는 다음)의 문장으로 대체하거나,
   - 원본 스크린샷 내 특정 UI 요소를 타 스크린샷의 유사 인터페이스 요소로 패치 치환하여, 오직 화면의 미세 차이에 의해서만 참/거짓 행동이 갈리도록 환경을 증강했습니다.
3. **CUASense 벤치마크 및 SSI 지표 도입**: 지시문과 과거 이력은 고정한 채 현재 스크린샷만 교란했을 때 에이전트의 정책 출력이 얼마나 반응하는지를 수치화하는 **Screen Sensitivity Index (SSI)**를 정의했습니다.
4. **소규모 데이터 대비 고성능 달성**: 단 1,000건의 AgentNet 시연 데이터만으로 OSWorld-Verified에서 Qwen3.5-9B는 10.4%p, UI-Venus-2-9B는 4.7%p 성공률을 향상시켰습니다.

---

## 제안 방법과 주요 수식

### 1. 반사실적 상태 쌍 구성 (Counterfactual State Generation)
에이전트에게 주어지는 입력 상태는 컨텍스트 $c_t = (x, a_{<t})$, 현재 스크린샷 $s_t$, 그리고 행동 전 에이전트가 스스로 생성하는 스크린 요약/설명 $d_t$로 구성됩니다:

$$S_t = (c_t, s_t, d_t)$$

GPL은 동일한 컨텍스트 $c_t$에 대해 실제 상태 $S_t^+$와 조작된 반사실적 상태 $S_t^-$의 쌍 $(S_t^+, S_t^-)$을 합성합니다.
- **설명 섭동($\tilde{d}_t$)**: $d_t$를 구성하는 복수의 설명 문장 중 하나를 $d_{t-1}$ 또는 $d_{t+1}$의 문장으로 치환하여 현재 시각 정보와 모순을 유발합니다.
- **이미지 섭동($\tilde{s}_t$)**: 검출된 Bounding Box 영역의 UI 아이콘/버튼을 타 스크린의 기능이 다른 컴포넌트로 합성(Inpainting/Blit)합니다.

### 2. Grounded Reward 설계
정책 $\pi_\theta(a_t, d_t \mid c_t, s_t)$가 생성한 행동 $a_t$에 대해, 해당 행동이 실제 화면 $s_t^+$에 부합하는 정답 행동 $a_t^*$인지 판별합니다. 반사실적 상태 $S_t^-$에서 에이전트가 원본 상태의 행동 $a_t^*$를 그대로 출력하면(즉, 화면 변경을 인지하지 못하면) 페널티를 부여합니다:

$$R_{\text{grounded}}(S, a) = 
\begin{cases} 
+1 & \text{if } S = S^+ \text{ and } \text{Match}(a, a^*) \\
-1 & \text{if } S = S^- \text{ and } \text{Match}(a, a^*) \\
0 & \text{otherwise}
\end{cases}$$

여기서 $\text{Match}(a, a^*)$는 클릭 좌표의 허용 오차 반경 $r$ 이내 포함 여부 및 키보드 입력 문자열 일치 여부를 판단하는 함수입니다.

### 3. 강화학습 목적 함수 (GPL Objective)
정책 최적화는 Direct Preference Optimization(DPO) 변형 또는 정책 경사(Policy Gradient) 방식을 적용할 수 있으며, 선호도 기반 최적화 수식은 다음과 같이 정의됩니다:

$$\mathcal{L}_{\text{GPL}}(\theta) = -\mathbb{E}_{(S^+, S^-, a^+, a^-)}\left[ \log \sigma \left( \beta \log \frac{\pi_\theta(a^+ \mid S^+)}{\pi_{\text{ref}}(a^+ \mid S^+)} - \beta \log \frac{\pi_\theta(a^- \mid S^-)}{\pi_{\text{ref}}(a^- \mid S^-)} \right) \right]$$

- $\pi_{\text{ref}}$: 사전 훈련된(SFT) 기준 모델.
- $\beta$: 기준 모델과의 KL 발산을 조절하는 하이퍼파라미터.
- $a^+$: 실제 화면 $S^+$에서 실행되어야 하는 정답 grounded action.
- $a^-$: 반사실적 화면 $S^-$에 맞추어 변형되었거나 회피해야 하는 ungrounded action.

### 4. Screen Sensitivity Index (SSI)
화면 접지 민감도를 정량화하기 위해 제안된 메트릭입니다:

$$\text{SSI} = \frac{1}{N} \sum_{i=1}^N \mathbb{I}\left( \pi_\theta(\cdot \mid c_i, s_i) \neq \pi_\theta(\cdot \mid c_i, \tilde{s}_i) \right) \times 100$$

- $s_i, \tilde{s}_i$: 원본 스크린과 단일 UI 요소가 변경된 스크린.
- $\mathbb{I}(\cdot)$: 두 상태에서 정책이 생성한 상위 액션(클릭 위치 및 커맨드)이 상이할 경우 1을 반환하는 지시 함수.

---

## 핵심 구조

```
[사용자 지시문 (x) & 이전 행동 이력 (a_<t)] (Context c_t 유지)
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
  [실제 화면 (s_t+)]     [반사실적 화면 (s_t-)]
  [실제 텍스트 (d_t+)]   [치환된 텍스트 (d_t-)]
         │                       │
         ▼                       ▼
   MLLM Policy             MLLM Policy
         │                       │
         ▼                       ▼
   Action (a_t+)           Action (a_t-)
         │                       │
         └───────────┬───────────┘
                     ▼
          GPL Contrastive Reward
  (화면 차이를 포착하여 다른 액션을 생성할 때 +보상,
   화면을 무시하고 동일 액션을 반복하면 -페널티 부여)
```

아래는 본 논문의 구조적 메커니즘을 나타내는 아키텍처 개요입니다:

![GPL Architecture Overview](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)
*(Figure 1 대체 이미지 URL: 논문 내 핵심 파이프라인 아키텍처 다이어그램 참조)*

### 아키텍처 상세 설명
1. **Dual Branch 구조**: 동일한 $c_t = (x, a_{<t})$ 입력 하에서 좌측의 정답 분기(Positive branch)와 우측의 반사실적 분기(Negative/Counterfactual branch)가 병렬로 처리됩니다.
2. **Screen Perturbation Engine**: 현재 화면에서 중요도가 높은 액티브 윈도우, 모달 팝업, 폼 입력 필드 등을 객체 검출 모델로 분할한 뒤 다른 프레임의 요소와 스와핑하거나 텍스트의 선후관계를 뒤섞는 데이터 파이프라인이 포함됩니다.
3. **Contrastive Feedback Loop**: 에이전트 정책 $\pi_\theta$는 화면의 변화를 읽어내지 못하면 Positive 브랜치와 Negative 브랜치에서 거의 동일한 토큰 확률 분포를 출력하게 되며, 이는 GPL 목적 함수에 의해 직접적인 손실 패널티를 받아 화면 인코더와 디코더의 시각적 결합도(grounding attention)를 강제 증폭시킵니다.

---

## 실험 설정과 결과

### 1. 실험 환경
- **기본 모델(Base Models)**: Qwen3.5-9B, UI-Venus-2-9B
- **학습 데이터**: AgentNet 시연 데이터 1,000건(1K demonstrations)
- **평가 벤치마크**: 
  - **OSWorld-Verified**: 실제 OS(Ubuntu) 데스크톱 상의 복잡한 소프트웨어 조작 태스크
  - **CUASense**: 화면 요소 편집에 따른 액션 변화를 측정하는 신규 진단 벤치마크

### 2. 주요 실험 결과

| 모델 | 기법 | OSWorld-Verified 성공률(%) | CUASense SSI (민감도) |
| :--- | :--- | :---: | :---: |
| **Qwen3.5-9B** | Baseline (SFT) | 37.6% | 54.7 |
| **Qwen3.5-9B** | **GPL (Ours)** | **48.0% (+10.4%p)** | **63.0 (+8.3)** |
| **UI-Venus-2-9B** | Baseline (SFT) | 63.6% | - |
| **UI-Venus-2-9B** | **GPL (Ours)** | **68.3% (+4.7%p)** | - |

*(참고: 수치는 논문 Abstract 및 본문 요약 결과 기반)*

### 3. 정성적 분석
- 기본 모델은 화면에 "다운로드 진행 중(Loading 45%)" 창이 떠 있어도 다음 단계인 "파일 열기" 버튼 위치를 맹목적으로 클릭하여 태스크를 실패로 이끌었음.
- GPL 모델은 진행 중 상태를 화면에서 인지하고 대기(wait)하거나 화면 렌더링 완료 후 정확한 요소를 클릭하는 정밀한 접지 능력을 보임.

---

## 잘한 점
1. **문제의 본질을 꿰뚫은 원인 분석**: CUA의 환각과 비접지적 행동 원인이 모델 구조 자체보다는 "항상 성공만 기록된 시연 데이터셋의 구조적 결함"에 있음을 명확히 증명했습니다.
2. **비용 효율적인 데이터 엔지니어링**: 실제 환경에서 대규모 실시간 롤아웃을 수집하기 어려운 OS 조작 환경에서, 1K개의 오프라인 시연 데이터로부터 반사실적 상태를 규칙 기반으로 증강하여 RL을 수행하는 극도의 효율성을 보여주었습니다.
3. **평가 지표의 표준화(CUASense)**: 태스크 완료 여부에만 매몰되던 에이전트 평가 방식에서 벗어나 시각적 입력 교란에 대한 반응성을 측정할 수 있는 진단 도구를 커뮤니티에 제공했습니다.

---

## 한계와 의문점
1. **반사실적 상태의 분포 외 왜곡(Out-of-Distribution Artifacts)**:
   - UI 요소 패치 치환 시 생기는 시각적 이음새(artifact)나 부자연스러운 레이아웃을 모델이 화면 접지 대신 '합성 흔적'을 감지하는 또 다른 Shortcut으로 악용할 위험이 있습니다.
2. **동적 인터랙션(Dynamic/Video) 부재**:
   - 단일 정적 스크린샷 섭동에 의존하므로, 드래그 앤 드롭, 비디오 재생, 스크롤링과 같은 연속적 시간축 시각 정보에 대한 접지력 개선 효과는 검증이 더 필요합니다.
3. **고해상도 다중 모니터 확장성**:
   - 해상도가 매우 크거나 듀얼 모니터 환경에서 미세한 픽셀 단위 조작이 필요할 때 반사실적 치환 엔진의 Bounding Box 추출 정확도에 지나치게 의존하게 됩니다.

---

## 실무 적용 가능성
- **RPA(Robotic Process Automation) 신뢰도 제고**: 시스템 응답 지연이나 브라우저 팝업에 취약한 기존 자동화 스크립트 대비 환경 변화 감지 능력이 월등하여 산업용 업무 자동화에 즉각 도입 가능합니다.
- **에이전트 디버깅 및 품질 관리**: 신규 CUA를 배포하기 전 CUASense를 활용하여 에이전트가 화면 UI를 정상적으로 참조하고 있는지 단위 테스트(Unit Test) 지표로 채택할 수 있습니다.
- **데이터 파이프라인의 경량화**: 대규모 환경 인프라 구축 없이 1,000건 안팎의 로그 데이터만으로 정책 모델을 효과적으로 파인튜닝할 수 있어 엔터프라이즈 환경의 온프레미스 구축에 적합합니다.

---

## 관련 연구와 연결점
- **WebArena & OSWorld**: 컴퓨터/웹 조작 벤치마크의 표준 연구이며, 본 논문은 이 환경들에서 나타나는 에이전트의 구조적 오작동을 직접 공략합니다.
- **DPO / RLHF for Multimodal Agents**: 텍스트 도메인에서 발전한 선호도 학습을 에이전트의 스크린 접지 여부에 적용한 확장선상에 위치합니다.
- **Visual Grounding & Hallucination Mitigation**: MLLM의 객체 환각(Object Hallucination)을 줄이기 위한 대비 학습(Contrastive Decoding) 연구의 방법론적 직계 발전형입니다.

---

## 원문 정보
- **Title**: Grounded Policy Learning for Computer Use Agents
- **Authors**: Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin
- **Venue/Repository**: arXiv (CoRR)
- **Published**: 2024 (arXiv:2612.04357v1) *(정확한 발표 일자는 arXiv 원문 메타데이터 검증 필요)*
- **URL**: [https://arxiv.org/pdf/2612.04357v1](https://arxiv.org/pdf/2612.04357v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.