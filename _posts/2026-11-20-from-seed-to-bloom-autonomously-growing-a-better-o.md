---
title: "From Seed to BLOOM: Autonomously Growing a Better Out-of-Order Core"
description: "LLM 에이전트 기반 자율 시스템 MiracleGro를 통해 BOOM Out-of-Order 코어의 사이클 수준 병목 분석, Chisel RTL 수정 및 ASIC 합성을 반복하여 2.34배의 실행 속도 향상을 달성한 연구"
date: 2024-11-20 09:00:00 +0900
categories:
  - Paper Reviews
  - hardware-architecture
paper_authors:
  - Angela Cui
  - Ferran Hermida-Rivera
  - Jack Toubes
  - Jim Fang
  - Chengyi Lux Zhang
  - Borivoje Nikolić
  - Christopher W. Fletcher
  - Sagar Karandikar
paper_url: "https://arxiv.org/abs/2611.26517v1"
tags:
  - Microarchitecture
  - Out-of-Order Core
  - LLM Agent
  - Hardware Design Automation
toc: true
mermaid: false
---

## 3줄 요약
1. 고성능 비순차적(Out-of-Order, OoO) 프로세서의 RTL 설계 및 PPA 최적화는 고도의 전문 인력과 막대한 엔지니어링 리소스가 요구되는 병목 영역이다.
2. 본 논문은 LLM 기반 자율 에이전트 시스템인 **MiracleGro**를 제안하여, 대표적 오픈소스 RISC-V OoO 코어인 BOOM의 사이클 수준 성능 프로파일링, Chisel RTL 수정, 물리 합성 피드백을 완전 자동화된 폐루프(closed-loop)로 구성하였다.
3. SkyWater 130nm 공정 및 SPEC CPU2017 전체 벤치마크(30조 명령어) 평가 결과, 85%의 IPC 향상과 27%의 동작 주파수 개선을 동시에 달성하여 총 2.34배의 Wall-Clock 실행 시간 단축을 입증하였다.

---

## 논문이 해결하는 문제
현대 고성능 마이크로프로세서 설계는 마이크로아키텍처 성능 모델링, RTL(Register-Transfer Level) 구현, 그리고 ASIC 타이밍·면적·전력(PPA) 수렴 간의 복잡한 트레이드오프를 수반합니다. 대기업은 수백 명의 엔지니어를 투입하여 이를 해결하지만, 소규모 연구 그룹이나 스타트업은 복잡한 OoO(Out-of-Order) 프로세서의 병목을 진단하고 RTL을 재설계하는 데 막대한 엔지니어링 한계에 직면합니다. 

특히 상위 수준 시뮬레이터(e.g., gem5) 기반 탐색은 실제 물리 합성 결과(Critical Path Delay, Fan-out, Area)와 큰 괴리가 존재하며, RTL 수준에서의 수작업 수정은 미묘한 데드락(Deadlock)과 기능적 버그를 유발하기 쉽습니다. 본 논문은 인간의 개입 없이 cycle-exact 성능 분석과 ASIC 합성 피드백을 기반으로 복잡한 OoO 프로세서 RTL을 자율 최적화할 수 있는지를 탐구합니다.

---

## 기존 방법의 한계
1. **분리된 모델링과 RTL 구현 (Abstraction Gap)**:
   기존 아키텍처 연구는 C++ 기반 사이클 시뮬레이터에서 파라미터 튜닝을 수행한 뒤 RTL로 수동 포팅합니다. 이 과정에서 파이프라인 레지스터 배치, 와이어 혼잡(Wire Congestion), 논리 게이트 깊이(Logic Depth)로 인한 주파수 저하를 사전에 파악하기 어렵습니다.
2. **단편적 모듈 생성 중심의 기존 하드웨어 LLM 연구**:
   최근의 LLM 기반 RTL 생성 연구(RTLLM, VeriGen 등)는 가산기, FIFO, 정렬기 등 소규모 단독 모듈 생성에 국한되어 있습니다. 현대 OoO 코어처럼 분기 예측기(Branch Predictor), 레지스터 리네이밍(Rename), 재정렬 버퍼(ROB), 로드/스토어 큐(LSQ)가 복잡하게 얽힌 시스템 레벨에서의 병목 완화 및 RTL 리팩토링 능력은 검증되지 않았습니다.
3. **PPA 트레이드오프의 단방향 최적화**:
   IPC를 높이기 위해 구조를 확장(예: Issue Queue 엔트리 확장, 포트 추가)하면 크리티컬 패스가 길어져 클록 주파수($f_{\text{clk}}$)가 급격히 저하됩니다. 기존 자동화 기법은 IPC 개선과 타이밍 클로저(Timing Closure)를 동시에 만족시키는 폐루프 튜닝을 수행하지 못했습니다.

---

## 핵심 기여
1. **완전 자율형 에이전트 마이크로아키텍처 최적화 시스템 (MiracleGro)**:
   사이클 수준 하드웨어 성능 카운터 분석, 병목 진단, 가설 수립, Chisel RTL 코드 수정, 기능 검증, 물리 합성을 단일 루프로 통합한 에이전트 프레임워크를 구축했습니다.
2. **실제 오픈소스 OoO 코어(BOOM) 대상 End-to-End 실증**:
   장난감 수준의 코어가 아닌, 업계 표준 수준의 오픈소스 RISC-V 비순차 코어인 Berkeley Out-of-Order Machine(BOOM)을 직접 수정 대상으로 채택하여 실질적인 설계 복잡도를 다루었습니다.
3. **엄격한 대규모 벤치마크 및 물리 구현 검증**:
   SPEC CPU2017 intspeed 전체 워크로드(약 30조 개 명령어)에 대해 full reference input을 실행하여 성능을 검증하고, SkyWater 130nm ASIC PDK를 통해 합성된 실제 클록 주파수 향상을 동시에 입증(IPC +85%, Frequency +27%, Wall-clock speedup 2.34x)했습니다.

---

## 제안 방법과 주요 수식

### 1. 최적화 목표 함수 정식화
프로세서의 전체 실행 시간(Wall-clock Time, $T_{\text{exec}}$)은 명령어 수($N_{\text{inst}}$), 클록 주기당 실행 명령어 수(IPC), 그리고 동작 주파수($f_{\text{clk}}$)의 상호작용으로 정의됩니다.

$$T_{\text{exec}} = \frac{N_{\text{inst}}}{\text{IPC} \times f_{\text{clk}}}$$

여기서 명령어 수 $N_{\text{inst}}$가 동일한 바이너리에서 불변이라고 가정할 때, 속도 향상비(Speedup, $S$)는 다음과 같이 정의됩니다.

$$S = \frac{T_{\text{baseline}}}{T_{\text{opt}}} = \left( \frac{\text{IPC}_{\text{opt}}}{\text{IPC}_{\text{base}}} \right) \times \left( \frac{f_{\text{opt}}}{f_{\text{base}}} \right)$$

MiracleGro는 $\text{IPC}$ 향상에 따른 타이밍 패널티($f_{\text{clk}}$ 저하)를 방지하기 위해, 지연 시간 제약 조건 하에서 $S$를 극대화하는 것을 목적으로 합니다. 클록 주파수는 합성 시 보고되는 크리티컬 패스 지연($\tau_{\text{crit}}$)에 의해 역수로 결정됩니다.

$$f_{\text{clk}} = \frac{1}{\tau_{\text{crit}}} = \frac{1}{\max_{p \in \mathcal{P}} \left( \sum_{g \in p} t_{\text{logic}}(g) + t_{\text{wire}}(p) + t_{\text{setup}} + t_{\text{cq}} \right)}$$

- $\mathcal{P}$: 회로 내 모든 타이밍 패스 집합
- $t_{\text{logic}}(g)$: 게이트 $g$의 전파 지연(Propagation Delay)
- $t_{\text{wire}}(p)$: 인터커넥트 배선 지연
- $t_{\text{setup}}$, $t_{\text{cq}}$: 플립플롭의 Setup 타임 및 Clock-to-Q 지연

### 2. Bottleneck Breakdown & Top-Down 분석 수식
에이전트는 하드웨어 성능 모니터링 유닛(HPMU)에서 추출된 실행 사이클 데이터를 Top-Down Microarchitectural Analysis Method(TMAM) 기법으로 분류합니다.

$$C_{\text{total}} = C_{\text{Frontend\_Bound}} + C_{\text{Bad\_Speculation}} + C_{\text{Backend\_Bound}} + C_{\text{Retiring}}$$

- $C_{\text{Backend\_Bound}}$는 다시 메모리 의존 병목($C_{\text{Memory\_Bound}}$)과 연산 파이프라인 병목($C_{\text{Core\_Bound}}$)으로 세분화됩니다.
- 에이전트는 특정 벤치마크 단계에서 $\max(C_{\text{Frontend\_Bound}}, C_{\text{Backend\_Bound}})$를 유발하는 마이크로아키텍처 큐(Queue occupancy), 캐시 미스 레이턴시, 스케줄러 풀(Issue Window) 고갈 비율을 정량화하여 우선 최적화 타깃 파이프라인 스테이지를 결정합니다.

### 3. MiracleGro Closed-Loop 동작 메커니즘
MiracleGro는 4단계의 에이전트 협업 파이프라인으로 구성됩니다.
1. **Profiler Agent**: FPGA 가속 시뮬레이션(FireSim 등) 또는 고속 RTL 시뮬레이터에서 수집된 사이클별 파이프라인 정체(Stall) 및 이벤트 트레이스를 파싱하여 병목 위치를 진단합니다.
2. **Architect Agent**: 진단 결과를 바탕으로 마이크로아키텍처 개선 가설(예: L1 D-Cache MSHR 엔트리 증설, Load/Store 포트 중재 로직 간소화, 파이프라인 레지스터 재배치)을 수립합니다.
3. **RTL Engineer Agent**: Chisel 코드를 분석하여 실제 구문 수준의 수정(AST 조작 및 코드 패치)을 수행합니다. 이때 매개변수화된(Scala/Chisel 제너레이터) 구조의 일관성을 유지하도록 프롬프트 컨텍스트를 제어합니다.
4. **Tooling & Verifier Agent**: 기능적 단위 검증(Unit Test) 및 회귀 테스트(Regression Tests)를 수행하고, OpenROAD 또는 상용 물리 합성 도구를 호출하여 타이밍 슬랙(Slack)과 면적 오버헤드를 측정합니다.

---

## 핵심 구조

```
+-----------------------------------------------------------------------------------------+
|                                MiracleGro Closed-Loop System                            |
+-----------------------------------------------------------------------------------------+
|                                                                                         |
|   +-----------------------+     Execution Logs      +-------------------------------+   |
|   |   RTL Simulation      | ----------------------> |        Profiler Agent         |   |
|   |  (FireSim / BOOM Core)|                         |  (Cycle / Stall Breakdown)    |   |
|   +-----------------------+                         +-------------------------------+   |
|               ^                                                     |                   |
|               | (Compiled Bitstream)                                | Bottleneck Report |
|               |                                                     v                   |
|   +-----------------------+     Patch / Generate    +-------------------------------+   |
|   |   Chisel Build &      | <---------------------- |        Architect Agent        |   |
|   | Functional Validation |                         | (Microarch Hypothesis Engine) |   |
|   +-----------------------+                         +-------------------------------+   |
|               |                                                     |                   |
|               | Synthesizable Chisel                                | Architectural Plan|
|               v                                                     v                   |
|   +-----------------------+     Slack / Area Data   +-------------------------------+   |
|   |   ASIC Synthesis Flow | ----------------------> |      RTL Engineer Agent       |   |
|   |    (SkyWater 130nm)   |                         |  (Direct Chisel Code Editing) |   |
|   +-----------------------+                         +-------------------------------+   |
|                                                                                         |
+-----------------------------------------------------------------------------------------+
```

> **[시각 자료 대체 설명: MiracleGro Closed-Loop Architecture]**  
> 위 다이어그램은 논문의 핵심인 폐루프 자동화 아키텍처를 요약한 구조입니다. 시스템은 (1) RTL Simulation 엔진(BOOM 인스턴스)에서 발생한 사이클 레벨 성능 카운터 및 로그를 **Profiler Agent**로 전달하여 시작됩니다. Profiler Agent는 파이프라인 병목(Frontend/Backend Stalls)을 식별하여 **Architect Agent**에 전달하며, Architect Agent는 IPC와 주파수 트레이드오프를 고려한 아키텍처 개선안을 수립합니다. **RTL Engineer Agent**는 Chisel 코드를 직접 편집하여 수정된 RTL을 생성하고, 이는 **Chisel Build & Verification** 모듈을 거쳐 기능적 무결성을 검증받습니다. 이후 **ASIC Synthesis Flow**를 통해 크리티컬 패스 타이밍(Slack)과 셀 면적을 추출하여 피드백으로 반환함으로써, 단일 루프 내에서 IPC와 클록 주파수($f_{\text{clk}}$)를 동시에 최적화하는 구조를 형성합니다.

---

## 실험 설정과 결과

### 1. 실험 환경
- **타깃 프로세서**: Berkeley Out-of-Order Machine (BOOM) RISC-V RV64GC Core
- **공정 기술**: SkyWater 130nm 오픈소스 PDK
- **평가 벤치마크**: SPEC CPU2017 `intspeed` 전수 세트 (Full Reference Inputs, 약 30조 명령어 구동)
- **비교 기준(Baseline)**: 고도로 수작업 튜닝된 기본 BOOM 대형 구성(Medium/Large Core baseline)

### 2. 주요 성능 지표 비교

| 지표 (Metric) | Baseline (BOOM) | MiracleGro 최적화 코어 (BLOOM) | 개선율 (Improvement) |
| :--- | :--- | :--- | :--- |
| **평균 IPC (SPECint2017)** | 1.00 (상대치) | 1.85 (상대치) | **+85%** |
| **최대 동작 주파수 ($f_{\text{clk}}$)** | Baseline | Baseline $\times 1.27$ | **+27%** |
| **전체 Wall-Clock 실행 시간** | 1.00 (기준치) | 0.427 (기준치) | **2.34x 속도 향상** |
| **평가 명령어 규모** | 30 Trillion Instructions | 30 Trillion Instructions | - |

- 에이전트는 크리티컬 패스 상에 불필요하게 묶여 있던 디코딩/리네이밍 로직의 파이프라인 단계를 분리하고, 스케줄링 윈도우 내의 바이패스 네트워크(Bypass Network) 지연을 완화하는 RTL 수정을 자율적으로 도출했습니다.
- 단순히 큐와 버퍼 크기를 키우는 방식이 아닌, 병목 스테이지의 로직 깊이를 축소시키는 파이프라인 인터리빙 및 인터페이스 리팩토링을 통해 주파수 저하 없이 IPC를 극대화했습니다.

---

## 잘한 점
1. **ASIC 구현 피드백과 아키텍처의 밀결합**: 고수준 시뮬레이션에 머무르지 않고 실제 공정 PDK(SkyWater 130nm)의 정적 타이밍 분석(STA) 결과를 최적화 루프에 포함시킴으로써 실현 가능한 마이크로아키텍처 설계를 이끌어냈습니다.
2. **초대규모 워크로드 검증**: SimPoint 축약본이 아닌 30조 개의 full SPEC2017 명령어를 소화하는 환경에서 검증을 마쳐 벤치마크 오버피팅 가능성을 실질적으로 배제했습니다.
3. **도메인 특화 언어(Chisel)의 성공적 조작**: Verilog 대비 추상화 계층이 높아 LLM이 다루기 까다로운 Scala/Chisel 코드베이스를 안정적으로 파싱하고 수정할 수 있는 프롬프트/도구 체계를 입증했습니다.

---

## 한계와 의문점
1. **성숙 공정(130nm)과 첨단 공정(FinFET/GAA) 간의 간극**:
   SkyWater 130nm 공정은 게이트 지연이 와이어 지연보다 지배적인 특성을 가집니다. 기생 커패시턴스와 RC 인터커넥트 지연이 칩 전체 성능을 좌우하는 첨단 3nm/5nm 공정에서도 동일한 아키텍처 변형이 타이밍 클로저를 달성할 수 있을지는 미지수입니다.
2. **검증의 완전성(Verification Coverage) 문제**:
   SPEC2017을 완주했더라도 비순차 코어 특유의 극단적인 코너 케이스(예: 미세한 메모리 일관성 위반, 비동기 인터럽트와 예외 처리 경합)에서 기능적 버그가 잠재되어 있을 위험이 존재합니다. 정형 검증(Formal Verification)과의 결합 여부가 추가로 검토되어야 합니다.
3. **에이전트 토큰 비용 및 탐색 수렴 시간**:
   복잡한 Chisel 코드베이스를 반복적으로 컨텍스트 윈도우에 주입하고 수백 회의 합성/시뮬레이션을 구동하는 과정에서 소모된 LLM 추론 비용과 전체 소요 시간(Wall-clock exploration cost)에 대한 구체적 비용 대비 효용 분석이 보완될 필요가 있습니다.

---

## 실무 적용 가능성
- **반도체 IP 스타트업 및 연구실**: 고비용의 전문 아키텍트 인력을 확보하기 어려운 환경에서 오픈소스 코어(BOOM, OpenTitan 등)를 특정 도메인 워크로드에 맞추어 커스텀 가속 코어로 신속하게 파생 설계(Derivation)하는 데 즉시 활용 가능합니다.
- **도메인 특화 가속기(DSA) PPA 탐색**: 범용 코어뿐만 아니라 AI NPU, 암호화 가속기 등의 RTL을 특정 응용 프로그램의 HPMU 로그를 기반으로 자율 튜닝하는 파이프라인으로 전용될 수 있습니다.

---

## 관련 연구와 연결점
- **BOOM (Berkeley Out-of-Order Machine)**: Celio et al.이 제안한 Chisel 기반 오픈소스 OoO RISC-V 코어로 본 연구의 베이스라인 아키텍처.
- **FireSim (ISCA 2018)**: Karandikar et al.이 제안한 클라우드 FPGA 기반 사이클 정확도 하드웨어 시뮬레이션 플랫폼으로, 본 논문의 대규모 SPEC 검증 인프라의 토대.
- **Chip-NeMo (NVIDIA, 2023)**: 하드웨어 설계를 지원하는 LLM 응용 연구이나 모듈 생성 및 질의응답에 집중된 반면, MiracleGro는 완전 자동화된 폐루프 진단-수정-합성 프레임워크로 발전함.

---

## 원문 정보
- **Title**: From Seed to BLOOM: Autonomously Growing a Better Out-of-Order Core
- **Authors**: Angela Cui, Ferran Hermida-Rivera, Jack Toubes, Jim Fang, Chengyi Lux Zhang, Borivoje Nikolić, Christopher W. Fletcher, Sagar Karandikar
- **Venue/Repository**: arXiv
- **Published**: 2024 (arXiv preprint) *(Note: 원문의 arXiv ID 2611.26517v1 메타데이터는 프리프린트 등록 식별자 확인 요망)*
- **URL**: [https://arxiv.org/abs/2611.26517v1](https://arxiv.org/abs/2611.26517v1)

> 이 글은 자동 생성된 초안을 바탕으로 작성되며, 공개 전에 저자·수식·수치·출처를 직접 검수합니다.