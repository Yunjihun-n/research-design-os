# Claude Code / Codex Guide

이 문서는 앞으로 이 저장소를 `웹서비스`처럼 다루지 않고,
`에이전트와 함께 연구 설계 세션을 수행하는 작업공간`으로 쓰기 위한 안내서다.

## 1. 기본 사용 방식

이 저장소는 우선 아래 방식으로 쓴다.

- 새 도메인 아이디어가 생기면 새 하위 디렉토리를 만든다
- 세션마다 메모 문서를 남긴다
- 에이전트에게 코드 구현보다 먼저 audit과 claim shrinkage를 시킨다
- 제품 기능보다 운영 규율 문서를 먼저 고친다

즉, 기본 단위는 `프로덕트 기능 개발`이 아니라 `연구 세션`이다.

## 2. 권장 디렉토리 구조

새 도메인 시작 시 아래처럼 두는 것을 권장한다.

```text
projects/
  research-design-os/
    MANIFESTO.md
    SESSION_PLAYBOOK.md
    DOMAIN_TEMPLATE.md
    ASSET_INVENTORY.md
    CLAUDE_CODE_CODEX_GUIDE.md
    quant/
      README.md
      SESSION_0001.md
      AUDIT_CHECKLIST.md
    industrial-engineering/
      README.md
      SESSION_0001.md
      AUDIT_CHECKLIST.md
```

## 3. 세션 파일 규칙

각 세션은 한 파일로 남긴다.

권장 파일명:

- `SESSION_0001.md`
- `SESSION_0002.md`

각 파일은 최소한 아래를 포함한다.

- question
- evidence checked
- findings
- failed approaches
- claim language
- scope of falsification
- shrink / defer / kill decision
- next actions

## 4. 에이전트에게 먼저 시킬 일

에이전트에게 바로 “좋은 결과를 내라”고 시키지 않는다.
먼저 아래를 시킨다.

1. 현재 claim을 strongest form으로 적기
2. 그 claim을 깨는 가장 싼 테스트 적기
3. 다음 negative control 적기
4. baseline과 비교할 최소 기준 적기
5. negative가 나올 경우 무엇이 죽고 무엇이 안 죽는지 범위를 적기
6. 지금 결과를 가장 정직하게 줄인 문장 적기

## 4.5 시간 추정 규칙

에이전트가 자꾸 `하루 이틀`, `며칠` 같은 인간 중심 일정을 잡으면 바로 고친다.

이 프로젝트에서 좋은 일정 표현은 아래다.

- `30분`: 설계 + quick check
- `2~5분`: 방향성 확인용 최소 실행
- `1~2시간`: 작게 쪼갠 본 실행
- `몇 시간 background`: 백필, 학습, 대규모 분석

좋은 계획은 항상 아래 형식으로 쓴다.

1. 지금 당장 foreground에서 할 active work
2. 동시에 background로 돌릴 느린 작업
3. background가 도는 동안 다음에 검증할 가설

즉 `달력 시간`이 아니라 `작업 단위 + 병렬화 구조`로 써야 한다.

금지:

- "이건 며칠 걸린다"
- "일단 오래 돌려보자"
- "다음 주에 보면 된다"

권장:

- "30분 안에 quick check로 Go/No-Go를 본다"
- "백필은 몇 시간 background로 돌리고, 그동안 sign test를 먼저 한다"
- "단일 실험이 세션 시간 30%를 넘기면 설계를 다시 본다"

## 5. 코드보다 문서가 먼저인 이유

이 프로젝트의 실패 모드는 보통 구현 부족보다
`과장된 framing`, `약한 audit`, `뒤늦은 반례 점검`에서 나온다.

그래서 아래 순서를 지킨다.

1. 철학과 claim language 정리
2. audit checklist 정리
3. 세션 산출물 구조 정리
4. 그 다음 코드/스크립트 추가

여기서 핵심은 두 극단을 동시에 피하는 것이다.

- `이번에 됐으니 입증`
- `이번에 안 됐으니 전체 아이디어 매장`

좋은 문서는 둘 다 하지 않는다.

좋은 문서는 일정도 과장하지 않는다.
에이전트는 인간처럼 손으로 작업하지 않으므로,
일정을 `인간 노동일` 단위로 잡는 순간 설계 감각이 흐려진다.

## 6. 현재 저장소에서 재사용할 것

- `experiments/RESEARCH_STANCE.md`
  - claim discipline의 원천
- `projects/research-design-os/README.md`
  - domain-agnostic loop
- `projects/research-design-os/ASSET_INVENTORY.md`
  - 무엇이 진짜 자산인지
- `auto_research/shared_schema.py`
  - finding / claim / failed approach를 구조화하는 참조

## 7. 현재 저장소에서 덜 중요한 것

적어도 지금 단계에선 아래는 2차적이다.

- 대시보드 polish
- 웹 API 증설
- viewer tab 확장
- 제품형 라우팅 구조

이런 것들은 나중 문제다.
초기 본체는 운영 규율과 domain adapter다.

## 8. 다음 행동

가장 자연스러운 다음 단계는 둘 중 하나다.

1. `quant/` 디렉토리를 만들고 첫 세션 템플릿과 audit checklist를 만든다
2. 기존 레포의 web-service 흔적을 줄이고, core asset만 남기는 방향으로 정리한다

한 줄 규칙:

`single positive는 proof가 아니고, single negative도 보통 whole idea의 사형선고가 아니다.`
