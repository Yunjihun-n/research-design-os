# Domain Template

새 분야를 붙일 때 아래 항목을 먼저 채운다.

## 1. Decision Question

- 우리가 자동화하려는 것은 discovery인가, audit인가, prioritization인가
- 한 사이클의 출력은 무엇인가
- 인간이 최종 승인하는 지점은 어디인가

## 2. Execution Unit

- 이 분야에서 `실험 1회`에 해당하는 것은 무엇인가
- 비용은 얼마인가
- 결과 회수 시간은 얼마인가
- 반복 실행이 쉬운가

예시:
- quant: backtest 1회
- 산업공학: simulator run 1회
- bio dry-lab: dataset evaluation 1회

## 3. Structured Evidence

- 어떤 로그/표/시계열/메트릭이 결과의 본문인가
- observation / finding / claim을 어떻게 구분할 것인가
- 어떤 외부 oracle을 함께 볼 것인가

## 4. Failure Modes

최소한 아래를 도메인 언어로 다시 써야 한다.

- leakage
- confound
- instability
- overclaim
- unrealistic assumption
- benchmark gaming
- fake-positive acceptance

## 5. Mandatory Negative Controls

- 가짜 입력 또는 무의미한 입력에 system이 속는가
- shuffled / bootstrapped / permuted control에서 성과가 유지되는가
- 더 단순한 baseline이 같은 결과를 내는가

## 6. Prioritization Rule

다음 실행 후보를 어떤 기준으로 고를 것인가.

- expected information gain
- expected downside if wrong
- execution cost
- time-to-feedback
- reusability of result

## 7. Minimal Agent Roles

분야와 무관하게 아래 네 역할은 유지하는 편이 좋다.

- `proposer`
  - 다음 가설/전략/정책 후보를 제안
- `critic`
  - confound와 failure mode를 공격
- `auditor`
  - claim 수준과 evidence burden을 점검
- `planner`
  - 다음 실행 1-3개를 고른다

## 8. Deliverable Options

도메인별로 종료 형태를 미리 정한다.

- paper
- methods note
- benchmark/audit suite
- open-source framework
- internal decision tool

## 9. Stop Rule

아래 중 하나가 보이면 과감히 서사를 줄인다.

- positive result가 negative control을 못 이김
- 단순 baseline을 못 이김
- 반복 안정성이 없음
- 주장 대부분이 multiple testing 후 사라짐
- domain-specific bug가 아니라 general method인 척하고 있음

## 10. First Two Domains

현재 추천 순서:

1. `Quant`
   - 빠른 실행
   - 즉시 stress test 가능
   - 설계 자동화와 audit 가치를 빨리 입증 가능

2. `Industrial Engineering`
   - simulator 기반 정책 실험으로 확장 가능
   - decision support 서사가 강함
