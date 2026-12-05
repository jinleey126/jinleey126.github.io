---
title: "Fast Training, Faster Inference: Mask-Driven Multi-Token Prediction for Speech LLMs"
description: "연속된 음향 토큰 구간을 마스크로 치환하여 단일 헤드만으로 추가 파라미터나 검증 단계 없이 최대 K+1개 토큰을 병렬 생성하는 Mask-Driven Multi-Token Prediction 기법 분석"
date: 2026-12-15 09:00:00 +0900
categories:
  - papers
  - speech-processing
paper_authors:
  - Haoning Xu
  - Zhaoqing Li
  - Shuang Liu
  - Huimeng Wang
  - Youjun Chen
  - Wenqian Cui
  - Jiajun Deng
  - Tianzi Wang
  - Wang Geng
  - Xiang Wen
  - Xunying Liu
paper_url: "https://arxiv.org/abs/2612.06192"
tags:
  - Speech LLM
  - Multi-Token Prediction
  - Non-Autoregressive Decoding
  - Fast Inference
toc: true
mermaid: false
---

## 3줄 요약
1. 음성 언어 모델(Speech LLM)의 긴 시퀀스 길이로 인한 느린 합성 속도 및 기존 Multi-Token Prediction(MTP) 기법의 훈련 시퀀스 길이 낭비 문제를 다룹니다.
2. 훈련 시 연속된 음향 토큰을 제자리에서 마스크(`[MASK]`)로 치환해 불완전한 히스토리로부터 미래 토큰을 예측하도록 유도하는 Mask-Driven Speech Multi-Token Prediction(MSMTP)을 제안합니다.
3. 별도의 드래프트 모델이나 검증 단계 없이 단일 순전파에서 최대 $K+1$개 음향 토큰을 생성하여 음질 저하를 최소화하면서 1.34~1.77배의 엔드투엔드 음성 합성 가속을 달성합니다.

---

## 논문이 해결하는 문제
기존 음성 언어 모델(Speech LLM)은 수 초 분량의 오디오를 인코딩하기 위해 초당 수십~수백 개의 discrete acoustic token을 필요로 합니다. 결과적으로 생성 시퀀스 길이가 텍스트 모델 대비 기하급수적으로 길어져, 자귀회귀(Autoregressive, AR) 방식의 순전파 횟수 증가와 심각한 추론 레이턴시(latency)를 유발합니다. 

이를 해결하기 위해 한 번의 순전파로 복수의 토큰을 예측하는 Multi-Token Prediction(MTP) 또는 추측 디코딩(Speculative Decoding) 기법이 시도되고 있으나, 다음과 같은 구조적 병목이 존재합니다:
* **훈련 공간 효율성 저하**: 훈련 시 추가적인 예측 위치(auxiliary position)를 삽입하는 방식은 배치 내에 실제 음성 토큰을 담을 수 있는 유효 컨텍스트 창(effective context window)을 축소시킵니다.
* **추가 파라미터 및 메모리 부하**: 독립된 예측 헤드(Medusa 계열)나 보조 디코더(TiDAR, YLKF 등)를 둘 경우 훈련 연산량과 GPU 메모리 소모가 급증합니다.

---

## 기존 방법의 한계
1. **Speculative Decoding 계열의 검증 오버헤드**:
   * 가벼운 Draft Model을 통해 후보 토큰을 생성하고 본 모델이 이를 검증하는 방식은 음향 토큰처럼 엔트로피가 높고 분산이 큰 도메인에서 기각률(rejection rate)이 높아 실제 속도 개선 폭이 제한적입니다.
2. **독립 헤드 기반 MTP (Multi-Head MTP)**:
   * 미래 $k$번째 토큰을 각각 별도의 Linear Head 또는 잔차 블록으로 예측할 경우, 파라미터가 선형적으로 증가하고 음향 토큰 간 세부 상관관계를 전역 어텐션 메커니즘을 통해 정교하게 포착하기 어렵습니다.
3. **토큰 삽입형 MTP (Token Insertion)**:
   * 시퀀스 중간에 추가 예측 토큰을 끼워 넣는 방식은 시퀀스 길이가 길어져 어텐션 연산량($\mathcal{O}(T^2)$)이 급격히 증가하며, 훈련 배치 크기를 줄여야 하므로 전체 훈련 시간(GPU-hours)이 크게 늘어납니다.

---

## 핵심 기여
1. **Mask-Driven Speech Multi-Token Prediction (MSMTP) 제안**:
   * 시퀀스 길이를 확장하거나 별도의 헤드를 추가하지 않고, 연속된 음향 토큰 구간을 원위치에서 `[MASK]` 토큰으로 치환하여 훈련하는 구조를 설계했습니다.
2. **훈련 및 추론 파이프라인의 단순화**:
   * 단일 네이티브 출력 헤드(native output head)만을 사용하여, 추론 시 마지막 실제 토큰 뒤에 $K$개의 마스크 토큰을 덧붙이는 것만으로 $K+1$개의 토큰을 한 번의 디코더 연산으로 직접 커밋(commit)합니다.
3. **훈련 효율성과 추론 가속의 동시 달성**:
   * VocalNet-8B 기준 4에포크 훈련 시 MSMTP는 116 GPU-hours만을 소비하여 TiDAR(161h), YLKF(467h) 대비 월등한 훈련 속도를 보였습니다.
   * SEED-TTS 및 CosyVoice 기반 벤치마크에서 음질(WER/CER 및 MOS) 저하를 최소화하면서 NVIDIA H800 기준 1.34~1.77배의 음성 파형 합성 가속을 달성했습니다.

---

## 제안 방법과 주요 수식

### 1. 훈련 단계의 스팬 마스킹 (In-place Span Masking)
길이가 $T$인 음향 토큰 시퀀스 $X = (x_1, x_2, \dots, x_T)$가 주어졌을 때, MSMTP는 시퀀스 길이를 유지한 채 임의의 위치 $t$부터 길이 $k \in \{1, \dots, K\}$의 연속된 스팬을 마스크 토큰 $[M]$으로 치환합니다.

손상된 입력 시퀀스를 $\tilde{X} = (\tilde{x}_1, \dots, \tilde{x}_T)$라 하면, 스팬 구간 $j \in \{1, \dots, k\}$에 대해 다음이 적용됩니다:

$$\tilde{x}_{t+j} = [M]$$

표준 음성 언어 모델의 자귀회귀 목적함수가 이전의 모든 실제 토큰에 의존하는 것과 달리, MSMTP에서는 디코더가 일부 음향 토큰이 결측된 히스토리 상태에서도 미래의 실제 음향 토큰을 복원하도록 학습합니다:

$$\mathcal{L}_{\text{MSMTP}}(\theta) = - \sum_{i=1}^T \log P_\theta(x_i \mid \tilde{x}_{<i})$$

여기서 마스킹되지 않은 일반 위치는 일반적인 AR 다음 토큰 예측(Next-Token Prediction)을 수행하며, 마스크 위치에서는 이전 마스크 토큰들 및 직전의 실제 토큰 $x_t$의 은닉 상태를 바탕으로 실제 토큰 $x_{t+j}$를 예측합니다. 이 방식은 시퀀스 패딩이나 길이 팽창이 전혀 발생하지 않아 훈련 복잡도가 $\mathcal{O}(T)$ 수준으로 보존됩니다.

### 2. 추론 단계: 병렬 예측 및 캐시 관리 (Inference & KV Cache Management)
추론 시 시점 $t$까지의 실제 토큰 시퀀스 $x_{\le t}$가 주어지면, 모델은 $K$개의 고정된 마스크 토큰을 디코더에 즉시 추가하여 총 $K+1$개의 예측을 유도합니다:

$$\text{Input}_{\text{step}} = [x_{\le t}, [M]_1, [M]_2, \dots, [M]_K]$$

Causal Attention 마스크 하에서 단일 순전파(forward pass)를 거친 후, 네이티브 출력 헤드를 통해 다음과 같이 $K+1$개의 토큰을 동시에 생성합니다:

$$\hat{x}_{t+1} = \arg\max P(x \mid x_{\le t})$$

$$\hat{x}_{t+1+j} = \arg\max P(x \mid x_{\le t}, [M]_1, \dots, [M]_j), \quad \forall j \in \{1, \dots, K\}$$

* **직접 커밋(Direct Commitment)**: Speculative decoding과 달리 별도의 수락/기각 검증 과정 없이 생성된 $\hat{x}_{t+1}, \dots, \hat{x}_{t+K+1}$을 결과 시퀀스에 즉시 추가합니다.
* **KV-Cache 롤백 및 갱신**: 추론 순전파에 사용된 $K$개의 $[M]$ 토큰에 대한 Key-Value 캐시는 예측 직후 삭제(purge)되며, 확정된 토큰들이 다음 스텝의 입력으로 주입되거나 필요에 따라 증분 갱신됩니다. 이를 통해 모델은 매 순전파마다 $K+1$ 스텝씩 전진합니다.

---

## 핵심 구조

```
[Training Pipeline]
Real Sequence:   [x_t]  -->  [x_{t+1}]  -->  [x_{t+2}]
                  |             |               |
MSMTP Input:     [x_t]  -->   [MASK]   -->    [MASK]
                  |             |               |
Native Decoder:   |             |               |
                  v             v               v
Target:          x_{t+1}       x_{t+2}         x_{t+3}  (No extra sequence length)

[Inference Pipeline]
Context Cache:   [x_1, ..., x_t]
Appended:                        + [MASK]_1  + [MASK]_2
                                      |           |
Single Forward Pass:  Head(x_t)   Head(M_1)   Head(M_2)
                         |           |           |
Predictions:          x_{t+1}     x_{t+2}     x_{t+3}   (Committed directly; Cache purged)
```

![MSMTP Architecture Diagram](https://static.arxiv.org/static/design-system/latest/logos/arxiv-logo.svg)
*Figure 1: (위 이미지는 저장소 기본 로고이며, 실제 논문의 Figure 1은 MSMTP의 훈련 시 In-place Span Masking 구조와 추론 시 Mask Insertion 및 Native Head 기반 병렬 디코딩 워크플로우를 도식화하고 있습니다.)*

* **입력 및 마스크 주입 메커니즘**:
  * 훈련 시에는 별도의 헤드 확장이 필요 없는 인플레이스(in-place) 마스킹이 적용되어 기존 백본 트랜스포머의 구조적 변경이 전무합니다.
  * 추론 시에는 디코더 마지막 위치에 $K$개의 공유 임베딩 `[MASK]`를 덧붙여 Causal Masking을 통해 선행 마스크 토큰들의 표현을 순차적으로 참조하도록 합니다.
* **단일 헤드 디코딩**:
  * 추가적인 선형 투영 레이어나 MLP 블록 없이 사전 훈련된 단일 Output Projection Head를 그대로 공유하여 파라미터 오버헤드가 0입니다.

---

## 실험 설정과 결과

### 1. 훈련 속도 및 리소스 소비 비교 (VocalNet-8B)
동일한 하드웨어(NVIDIA H800 클러스터) 및 4 에포크(seed 2026) 설정에서의 비교:
* **MSMTP**: 116 GPU-hours 소요
* **TiDAR (음성 어댑테이션)**: 161 GPU-hours 소요 (~1.39배 느림)
* **YLKF (음성 어댑테이션)**: 467 GPU-hours 소요 (~4.02배 느림)

MSMTP는 시퀀스 확장이나 다중 헤드 그래디언트 계산이 없어 기본 AR 훈련에 근접한 최소 수준의 연산량만을 필요로 함을 입증했습니다.

### 2. 추론 가속 및 품질 평가 (SEED-TTS & CosyVoice, $K=2$)
$K=2$ 설정(순전파 1회당 최대 3개 토큰 생성) 적용 시 결과:

| 모델 및 데이터셋 | 속도 향상 (Speedup) | WER / CER 변화 | Naturalness MOS (5점 만점) |
| :--- | :---: | :---: | :---: |
| **SEED-TTS (English)** | 1.34x - 1.77x | - | 4.40 - 4.95 |
| **SEED-TTS (Chinese)** | 1.34x - 1.77x | - | 4.40 - 4.95 |
| **CosyVoice 2** | 가속 달성 | English WER +0.25%p / Chinese CER +0.10%p | 안정적 유지 |
| **CosyVoice 3** | 가속 달성 | English WER +1.23%p / Chinese CER +1.38%p | 안정적 유지 |

검증 단계를 제거했음에도 불구하고, CosyVoice 2 기준 인식 오류율 증가는 0.1~0.25%p 내외로 억제되었으며, 청취자 평가에서도 4.40 이상의 높은 자연스러움을 기록했습니다.

---

## 잘한 점
1. **극도의 구조적 단순함**: 
   * 복잡한 Speculative Decoding의 Verification 트리 구조나 다중 예측 헤드 튜닝 없이, 마스킹 전략과 단일 네이티브 헤드만으로 다중 토큰 생성을 구현했습니다.
2. **훈련-추론 효율성의 양립**:
   * 대다수 비자귀회귀/다중 토큰 모델이 훈련 비용을 희생하여 추론 속도를 얻는 반면, MSMTP는 훈련 시간을 기존 SOTA 대비 대폭 절감하면서도 1.7배 이상의 실질 추론 속도 향상을 입증했습니다.
3. **KV Cache 친화적 설계**:
   * 임시 마스크 토큰들의 캐시를 생성 즉시 비우고 실제 예측된 토큰만 유지함으로써 긴 오디오 생성 시 GPU VRAM 누수 문제를 원천 차단했습니다.

---

## 한계와 의문점
1. **오류 전파(Error Propagation)의 위험**:
   * 검증(Verification) 메커니즘 없이 $K$개의 마스크 토큰 예측을 무조건 커밋(Direct Commit)하므로, 첫 번째 마스크 토큰에서 오차가 발생할 경우 이후 토큰들의 음향 붕괴(hallucination 또는 acoustic artifact)로 이어질 가능성이 있습니다.
2. **$K$값 확장의 한계**:
   * 실험은 주로 $K=2$ (스텝당 3토큰) 수준에서 검증되었습니다. 음향 토큰 간의 극도로 조밀한 프레임 종속성을 고려할 때, $K \ge 4$ 이상으로 확장될 경우 음질 및 WER/CER의 비선형적 폭락이 발생할 가능성이 높습니다.
3. **CosyVoice 3에서의 상대적 성능 하락**:
   * CosyVoice 2 대비 CosyVoice 3에서 WER/CER 증가 폭(+1.23%p / +1.38%p)이 상대적으로 컸으며, 모델 아키텍처나 토크나이저의 압축률에 따라 마스킹 민감도가 달라지는 원인에 대한 심층 분석이 필요합니다.

---

## 실무 적용 가능성
* **온디바이스 및 실시간 음성 대화 에이전트 (Real-time Full-duplex Voice AI)**:
   * 지연 시간(First Token Latency 및 Chunk Generation Latency)이 핵심적인 실시간 통화형 AI 파이프라인에서 즉시 도입 가능한 수준의 성능 개선을 제공합니다.
* **대규모 음성 합성 API 서빙 비용 절감**:
   * NVIDIA H800 환경에서 1.34~1.77배의 처리량(Throughput) 개선은 동일 GPU 인프라 대비 동시 서빙 사용자 수를 약 1.5배 이상 확장할 수 있음을 의미합니다.

---

## 관련 연구와 연결점
* **Speculative Decoding**: Leviathan et al. (2023)의 추측 디코딩 패러다임을 따르지 않고 검증 오버헤드를 배제하여 음향 도메인에 최적화함.
* **Medusa / Eagle**: 언어 모델의 Multi-Head 예측 기법을 음성 도메인에 이식하려던 기존 시도 대비, 단일 헤드와 인플레이스 마스킹을 활용해 파라미터 및 훈련 시퀀스 길이 낭비를 근본적으로 해결함.
* **TiDAR / YLKF**: 확산/비자귀회귀 기반 하이브리드 음성 합성 모델들과 비교해 월등한 훈련 연산 효율성(GPU-hours 절감)을 달성함.

---

## 원문 정보
- **Title**: Fast Training, Faster Inference: Mask-Driven Multi-Token Prediction for Speech LLMs
- **Authors**: Haoning Xu, Zhaoqing Li, Shuang Liu, Huimeng Wang, Youjun Chen, Wenqian Cui, Jiajun Deng, Tianzi Wang, Wang Geng, Xiang Wen, Xunying Liu
- **Venue/Repository**: AAAI 2027 (Extended version including the technical appendix) / arXiv
- **Published**: 2026-12 (arXiv:2612.06192v1)
- **URL**: [https://arxiv.org/abs/2612.06192](https://arxiv.org/abs/2612.06192)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.