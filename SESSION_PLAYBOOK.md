# Session Playbook

이 문서는 `Claude Code`나 `Codex`와 실제 세션을 시작할 때 그대로 참고하는 운영 절차다.

## 1. 세션 시작 프롬프트

매 세션 시작 시 최소한 아래를 명시한다.

1. 이번 세션의 질문
2. 이번 세션의 산출물 형태
3. 금지할 과장
4. 가장 먼저 깨봐야 할 positive assumption

예시:

```text
이번 세션 목표는 quant 전략을 하나 더 만드는 것이 아니라,
현재 가설 공간을 구조화하고 false positive 가능성을 줄이는 것이다.
산출물은 finding / failed approach / next action 메모다.
"prove", "validate", "works" 같은 표현은 금지한다.
가장 먼저 볼 것은 leakage와 regime dependence다.
```

## 2. 세션 중 역할 분담

에이전트가 한 명이든 여러 명이든, 아래 역할을 의식적으로 분리한다.

- `proposer`
  - 다음 가설, 전략, 정책 후보를 낸다
- `critic`
  - confound와 반례를 공격한다
- `auditor`
  - claim 수준을 줄인다
- `planner`
  - 다음 실행 1-3개를 고른다

한 모델이 이 네 역할을 순차적으로 해도 된다.
중요한 것은 역할이 섞여서 positive story만 강화되지 않는 것이다.

## 2.5 시간 감각

에이전트에게 일을 시킬 때 `인간 일정 감각`으로 말하지 않는다.

잘못된 감각:

- "이건 하루 이틀 걸릴 것 같다"
- "며칠은 봐야 한다"
- "일단 오래 돌려보자"

좋은 감각:

- `active agent time`이 얼마인가
- `background compute time`이 얼마인가
- 둘을 병렬화하면 지금 세션에서 어디까지 볼 수 있는가

기본 규칙:

- 모든 실험은 먼저 `10% quick check`로 간다
- quick check는 보통 `2~5분` 또는 `30분 이내 설계 + 짧은 실행`을 목표로 한다
- 느린 학습, 대규모 백필, 대규모 분석은 `background`로 돌리고 그동안 다음 가설의 quick check를 진행한다
- 단일 실험이 세션 전체의 `30%` 이상을 먹기 시작하면, 계속 돌리기보다 설계 자체를 다시 본다

즉 시간 추정은 `인간이 기다리는 달력 시간`이 아니라
`agent가 지금 당장 소화할 active work 단위`로 쪼개서 써야 한다.

## 3. 모든 세션의 기본 루프

1. `Question`
   - 지금 무엇을 결정하려는가
2. `Hypothesis / Action Space`
   - 후보들을 최대한 저렴하게 펼친다
3. `Evidence Scan`
   - 기존 데이터, 문헌, 이전 실패를 읽는다
4. `Adversarial Audit`
   - leakage, confound, instability, fake-positive를 점검한다
5. `Scope Decision`
   - 지금 negative가 headline claim / current implementation / current setting / whole idea 중 무엇을 깨는지 정한다
6. `Claim Shrinkage`
   - 현재 방어 가능한 문장으로 줄인다
7. `Next Actions`
   - 정보가치 높은 다음 실행 1-3개를 고른다
8. `Memory Update`
   - finding / failed approach / open question을 기록한다

## 4. 세션 산출물 포맷

세션이 끝나면 최소한 아래 다섯 섹션이 남아야 한다.

### Findings

- 현재 데이터와 테스트에서 살아남은 관찰

### Failed Approaches

- 시도했지만 무너진 가설/실험/전략
- 왜 무너졌는지
- 어느 범위까지 무너졌는지
- `축소 / 보류 / 폐기` 중 무엇인지

### Claim Language

- 지금 방어 가능한 문장
- 아직 방어 불가능한 과장 문장

### Next Actions

- 정보가치 대비 비용이 좋은 다음 실행 1-3개

### Open Questions

- 아직 모르는 것
- 다음 falsification이 들어올 자리

## 5. 금지 패턴

아래 패턴이 보이면 세션을 중단하고 claim을 줄인다.

- single run 결과에 과도한 의미 부여
- single positive를 proof처럼 취급
- single negative를 whole idea burial처럼 취급
- 인간 기준의 뭉뚱그린 일정 추정 (`하루 이틀`, `며칠`)으로 active work를 숨김
- baseline보다 낫지 않은데 story만 풍부해짐
- negative control 없이 positive result를 해석
- canonical recall을 novel reasoning처럼 말함
- 문서와 실제 코드/실행이 다름
- "general" claim을 하면서 evidence는 local case 뿐임

## 6. 세션 종료 체크리스트

- `무엇이 계산 결과이고 무엇이 경험적 해석인지` 분리했는가
- `무엇이 살아남았고 무엇이 무너졌는지` 둘 다 적었는가
- `무너진 것의 범위`를 적었는가
- `축소 / 보류 / 폐기`를 구분했는가
- `active agent time`과 `background compute time`을 구분했는가
- `다음 실험`보다 `다음 audit`가 먼저 적혀 있는가
- `과장된 문장`을 더 약한 문장으로 바꿨는가
- `다음 세션이 바로 이어받을 메모`가 남았는가

## 7. 도메인별 첫 질문

### Quant

- 이 전략은 out-of-sample에서 살아남는가
- leakage 없이도 성과가 남는가
- turnover, slippage, regime split을 넣고도 이야기가 유지되는가

### Industrial Engineering

- 이 정책은 특정 시나리오에서만 좋아 보이는가
- robustness를 cost 뒤로 숨기고 있지 않은가
- simulator assumption이 결과를 과도하게 결정하고 있지 않은가

### Bio

- 이 claim은 canonical recall인가
- 서로 다른 oracle에서 같은 방향을 보나
- assay mismatch나 confound가 먼저 설명하지는 않는가

## 8. 이 문서의 목적

이 playbook의 목적은 agent에게 더 많은 자유를 주는 것이 아니라,
좋은 세션이 매번 비슷한 규율을 따르게 만드는 것이다.

한 줄 규칙:

`우리는 너무 빨리 입증하지도, 너무 빨리 매장하지도 않는다.`
