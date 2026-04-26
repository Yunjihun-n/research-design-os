# Research Design OS Manifesto

이 문서는 웹서비스 기획서가 아니다.
이 문서는 앞으로 `Claude Code`, `Codex`, 그리고 인간 연구자가 같이 작업할 때 따라야 하는 운영 헌장이다.

## 1. 우리가 진짜 바꾸고 싶은 것

우리는 단순히 더 많은 결과를 내고 싶은 것이 아니다.
우리는 연구의 병목을 바꾸고 싶다.

특히 다음 구조를 바꾸고 싶다.

- 사람은 반복 실행과 정리에 묶인다
- 설계, 반례 탐색, 우선순위화는 충분히 못 한다
- 데이터는 많이 만들지만 claim discipline은 약하다
- negative result는 자산이 아니라 폐기물처럼 취급된다

우리가 원하는 구조는 이쪽이다.

- 인간은 질문, 판단, 책임을 진다
- 기계는 가설 공간 탐색, critique, audit, prioritization을 맡는다
- 결과보다 설계 품질이 먼저 개선된다
- 실패도 structured memory로 남는다

## 2. 우리가 만들지 않을 것

우리는 우선 웹서비스 회사를 만들지 않는다.
우리는 대시보드 중심 제품을 먼저 만들지 않는다.
우리는 멋진 UI가 본질인 시스템을 만들지 않는다.

초기 본체는 아래다.

- 운영 원칙
- 세션 루프
- 문서 템플릿
- audit taxonomy
- domain adapter

즉, 먼저 필요한 것은 product shell이 아니라 `research operating discipline`이다.

## 3. 우리의 기본 입장

### 3.1 과학적 주장은 잠정적이다

우리는 경험적 세계에 대해 `입증했다`고 말하지 않는다.
우리는 아래처럼 말한다.

- 무엇을 계산했는가
- 어떤 가정 하에 그런 결과가 나왔는가
- 어떤 반례 시도를 통과했는가
- 무엇이 아직 무너질 수 있는가

### 3.2 positive result보다 falsification이 중요하다

좋은 시스템은 positive signal을 크게 말하는 시스템이 아니라,
허상을 빨리 죽이는 시스템이다.

하지만 이것이 곧 single negative result로 모든 경로를 영구 폐기하라는 뜻은 아니다.

- single positive는 입증이 아니다
- single negative도 보통은 whole idea의 사형선고가 아니다

우리는 negative의 **범위(scope)** 를 구분한다.

- 어떤 강한 headline claim이 죽었는가
- 어떤 구현이 죽었는가
- 어떤 평가 셋업에서만 죽었는가
- 아이디어 전체가 죽은 것인가

대부분의 경우, 죽는 것은 `강한 주장` 또는 `현재 구현`이지 `문제 전체`가 아니다.

### 3.3 실패한 시도도 자산이다

failed approach는 낭비가 아니다.
다음 세션의 search space를 줄여주는 구조화된 정보다.

### 3.4 domain보다 method가 먼저다

처음부터 바이오에 매달릴 필요는 없다.
우리의 본체는 특정 도메인 모델이 아니라
`연구 설계와 감사의 운영체제`다.

### 3.5 기계는 설계 초안을 만들고, 인간이 최종 책임을 진다

우리가 지향하는 것은 완전한 autonomous scientist가 아니다.
우리는 아래 구조를 지향한다.

- machine proposes
- machine critiques
- machine prioritizes
- human chooses
- human executes or commissions execution
- human bears responsibility

## 4. 우리가 실제로 잘하는 것

이번 바이오 시도에서 드러난 진짜 강점은 이쪽이었다.

- 다중 근거를 엮어 하나의 claim space를 만든다
- positive result를 adversarial하게 깬다
- canonical / emerging / speculative를 구분한다
- architecture 문서와 실제 작동의 불일치를 잡아낸다
- 다음 실험보다 먼저 다음 audit를 생각한다

즉, 우리의 강점은 predictor 자체보다 `epistemic control`에 있다.

## 5. 초기 전장 선택 원칙

첫 도메인은 아래 조건이 좋아야 한다.

- 실행이 빠르다
- 결과가 구조화되어 있다
- negative control을 만들기 쉽다
- false positive가 흔하다
- 설계 품질이 성과를 크게 좌우한다

그래서 초기 순서는 다음이 맞다.

1. `Quant`
2. `Industrial Engineering`
3. 그 다음 다른 dry-heavy domains

Bio wet-lab full stack은 나중 일이다.

## 6. 운영 원칙

모든 세션은 아래 목표 중 최소 하나를 분명히 해야 한다.

- 새로운 가설 후보 제안
- 기존 positive result 감사
- 다음 실행 우선순위화
- 실패 원인 구조화
- claim language 축소

세션이 끝날 때 남아야 하는 것은 아래다.

- 살아남은 finding
- 축소된 claim
- 실패한 접근
- 다음 실행 1-3개
- 아직 모르는 것

그리고 모든 세션은 아래 두 오류를 동시에 피해야 한다.

- `이번에 됐으니 입증됐다`
- `이번에 안 됐으니 다 끝났다`

좋은 세션은 아래처럼 끝난다.

- 무엇이 잠정적으로 살아남았는가
- 무엇이 어느 범위에서 깨졌는가
- 무엇을 축소, 보류, 폐기해야 하는가

또한 좋은 세션은 `인간 중심 일정 감각`을 버린다.

- agent가 할 수 있는 active work는 분 단위, 시간 단위로 쪼갠다
- 느린 학습과 백필은 background로 돌린다
- quick check 없이 "며칠 걸릴 작업"을 먼저 약속하지 않는다

우리는 연구를 더 빨리만 하려는 것이 아니라,
연구 설계를 더 작은 검증 단위로 자주 갱신하려는 것이다.

## 7. 성공의 정의

성공은 “논문 한 편 생성”이 아니다.
성공은 아래 중 둘 이상을 만족하는 것이다.

- 인간이 덜 허무한 실험을 하게 된다
- 허위 양성을 더 빨리 죽인다
- 다음 실행 선택이 더 정보가치 중심이 된다
- 같은 철학이 다른 도메인에도 유지된다
- 이전 실패가 다음 세션 자산으로 남는다

## 8. 한 줄 정의

`Research Design OS는 연구 결과 자동생성기가 아니라, 연구 설계와 자기비판을 기계와 함께 수행하기 위한 운영체제다.`
