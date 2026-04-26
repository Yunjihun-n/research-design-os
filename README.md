# Research Design OS

분야에 상관없이 재사용 가능한 `연구 설계 자동화` 프레임의 초안.

이 디렉토리는 `bio world model` 시도에서 남은 자산을 더 일반적인 형태로 재정의한다.
핵심 질문은 예측 자체가 아니라 다음과 같다.

- 어떤 가설/전략/실험이 정보가치가 큰가
- 어떤 positive result가 artifact일 가능성이 큰가
- 어떤 negative control이 필수인가
- 어떤 주장 수준이 현재 증거로 방어 가능한가

## 핵심 입장

우리가 실제로 잘한 것은 아래에 더 가까웠다.

- 다중 근거를 연결해 claim을 만들기
- positive result를 adversarial하게 깨기
- canonical / emerging / speculative를 구분하기
- 실패한 접근을 기록하고 누적하기
- 다음 실험 우선순위를 정하는 회의 구조를 만들기

즉, 이 프로젝트의 범용 본체는 `world model`이 아니라 `Research Design OS`다.

## 분야 불문 공통 루프

1. `Question`
   - 지금 풀고 싶은 의사결정 문제를 한 문장으로 고정
2. `Action Space`
   - 가능한 가설, 실험, 전략, 정책, split, stress test를 열거
3. `Evidence`
   - 기존 데이터, 문헌, 시뮬레이션, 백테스트, 외부 oracle을 연결
4. `Adversarial Audit`
   - confound, leakage, instability, fake-positive, claim inflation을 점검
5. `Prioritization`
   - 다음 실행 1-3개를 정보가치와 비용 기준으로 선정
6. `Memory`
   - finding / claim / failed approach를 구조화해 누적

## 최소 공통 객체

- `ResearchUnit`
  - observation / finding / claim의 원자 단위
- `MethodContext`
  - 어떤 시스템, 어떤 개입, 어떤 측정이었는가
- `ProjectKnowledgeState`
  - 지금까지 무엇이 살아남았고 무엇이 무너졌는가
- `Audit`
  - 현재 주장에 대한 반례/리스크/약점 목록
- `NextAction`
  - 다음 실행 후보와 우선순위

## 도메인별 매핑

### Quant

- Question: 어떤 전략/가설이 out-of-sample에서 살아남는가
- Action Space: factor hypothesis, portfolio rule, regime split, stress test
- Evidence: historical data, alternative data, microstructure features, prior literature
- Audit: leakage, multiple testing, regime dependence, turnover/slippage illusion
- Deliverable: audit-first research loop for strategy design

### Industrial Engineering

- Question: 어떤 정책/운영 규칙이 비용-서비스-robustness tradeoff를 개선하는가
- Action Space: scheduling rule, inventory policy, routing, simulation scenario
- Evidence: operations logs, simulator outputs, queueing approximations, domain constraints
- Audit: unrealistic assumptions, simulator bias, narrow objective optimization, brittleness
- Deliverable: policy design and experiment prioritization loop

### Bio

- Question: 어떤 perturbation / follow-up assay / mechanism claim이 가장 정보가치가 큰가
- Action Space: experiment prioritization, negative control design, assay selection, cross-oracle checks
- Evidence: omics, imaging, viability, literature, knowledge graph
- Audit: canonical recall, confound, fake plausibility, assay mismatch, instability
- Deliverable: experimental planning and claim-audit layer

## 무엇을 만들 것인가

이 디렉토리의 목표는 아래 세 층을 명확히 분리하는 것이다.

1. `Domain-Agnostic Core`
   - 공통 스키마
   - audit taxonomy
   - decision loop
   - reporting template

2. `Domain Adapter`
   - quant / IE / bio 별 데이터 로더, metric, risk check

3. `Execution Surface`
   - notebook, CLI, dashboard, agent workflow

## 성공 기준

이 프레임이 성공하려면 아래 중 최소 2개를 만족해야 한다.

- 인간 연구자가 덜 허무한 실험/백테스트를 하게 만든다
- false positive를 더 빨리 죽인다
- 다음 실행 우선순위를 더 잘 정한다
- 실패한 접근도 누적 자산으로 남긴다
- 분야를 바꿔도 audit 구조가 유지된다

## 다음 문서

- `ASSET_INVENTORY.md`
  - 현재 저장소에서 무엇이 범용 자산인지
- `DOMAIN_TEMPLATE.md`
  - 새 분야를 붙일 때 채워야 하는 최소 체크리스트
