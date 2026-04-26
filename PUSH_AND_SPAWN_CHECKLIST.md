# Push And Spawn Checklist

이 문서는 두 상황에서 쓴다.

1. `research-design-os`를 푸시하기 직전
2. 메인 에이전트가 서브에이전트를 생성하기 직전

핵심 목적은 하나다.

`로컬 실험 산출물과 core docs를 섞지 않고, 잘못된 원격/잘못된 범위로 오염시키지 않는 것`

---

## A. Push 전 체크리스트

### A1. Push 대상 확인

- 지금 내가 푸시하려는 저장소가 정말 `research-design-os` 자체인가
- 현재 `remote`가 의도한 곳인가
- `branch`가 맞는가
- 지금 푸시가 다른 상위 repo에 섞여 들어가지 않는가

반드시 확인:

```bash
git remote -v
git branch --show-current
git status --short
```

### A2. 포함되면 안 되는 것 제거

아래가 포함되면 보통 잘못이다.

- `harness/` 안의 scratch
- 임시 로그
- 실험 중간 산출물
- 특정 프로젝트 raw notes
- 사용자 승인 전 proposal 초안이 아닌 임시 메모
- 다른 repo에서 떼어낸 흔적

원칙:

- `harness/`는 절대 push 대상 아님
- raw experiment result는 보통 이 repo push 대상 아님
- 이 repo에는 `운영 원칙`, `proposal`, `template` 중심만 올라가야 함

### A3. core docs 오염 확인

push 전에 아래 질문을 본다.

- `MANIFESTO.md`가 정말 사용자 승인 후 수정된 것인가
- `SESSION_PLAYBOOK.md` 수정이 로컬 사례에 과잉 반응한 것 아닌가
- `DOMAIN_TEMPLATE.md` 수정이 특정 도메인 팁에 불과한 것 아닌가
- `quant/AUDIT_CHECKLIST.md` 수정이 단일 프로젝트 lesson 하나에 과도하게 끌린 것 아닌가

의심되면:

- core doc 수정 대신 `proposals/`로 내린다

### A4. proposal 품질 확인

`proposals/`에 새 문서가 있다면 확인:

- 출처 프로젝트/노트가 적혀 있는가
- 왜 general일 수 있는지 적혀 있는가
- 왜 아직 local일 수 있는지 적혀 있는가
- 추천 상태가 `hold / review / promote` 중 하나로 명시돼 있는가

### A5. Push decision

최종 질문:

- 지금 push하는 것이 `OS를 더 명확하게 만드는가`
- 아니면 `로컬 작업 흔적`을 그냥 올리는 것인가

후자면 push하지 않는다.

---

## B. 메인 에이전트의 서브에이전트 생성 체크리스트

메인 에이전트는 서브에이전트를 만들 때 단순히 "일을 나눈다"가 아니라
`오염 범위를 제한한다`는 관점으로 생성해야 한다.

### B1. 먼저 결정할 것

서브에이전트를 만들기 전에 메인 에이전트가 먼저 정한다.

- 이 서브에이전트의 질문은 무엇인가
- 결과물이 어디에 써질 것인가
- write scope는 어디까지인가
- core docs에 직접 손대면 안 된다는 규칙을 명시했는가

서브에이전트에게 넘기면 안 되는 즉시 판단:

- 어떤 lesson을 승격할지
- 어떤 문장을 manifesto에 박을지
- 어떤 로컬 사례가 범용 원칙인지

그건 메인도 자동 결정하면 안 되고, 최종적으로는 사용자 몫이다.

### B2. write scope 명시

서브에이전트 생성 시 반드시 작업 범위를 적는다.

좋은 예:

- `harness/runs/2026-04-27-quant-fee/` 안에서만 작업
- 결과는 `FINDINGS.md`, `FAILED_IDEAS.md`, `LESSON_CANDIDATES.md`로 정리
- core docs 수정 금지

나쁜 예:

- "quant lesson 정리해"
- "manifesto 업데이트해"
- "체크리스트에 반영해"

### B3. 결과물 형식 강제

서브에이전트에게 자유 서술만 맡기지 않는다.
최소 결과물 형식을 강제한다.

- `question`
- `what was tested`
- `what failed`
- `what survived`
- `candidate lesson`
- `why this may still be local`

### B4. 범용화 금지

서브에이전트는 아래를 하면 안 된다.

- 단일 사례를 일반 원칙처럼 말하기
- local lesson을 checklist 문장으로 확정하기
- proposal 없이 core doc 문장 초안만 강하게 쓰기

허용:

- `candidate lesson`
- `possible checklist item`
- `needs curator review`

### B5. 시간 감각 명시

서브에이전트 생성 시 일정도 인간식으로 주지 않는다.

나쁜 예:

- "며칠 동안 검토해"
- "하루 이틀 걸릴 거야"

좋은 예:

- "30분 내 quick check"
- "background 2시간 백필"
- "그동안 sign test 정리"

### B6. kill scope 강제

서브에이전트가 negative를 적을 때 아래를 같이 적게 한다.

- 무엇이 깨졌는가
- 어디까지 깨졌는가
- whole idea가 아니라 current implementation/current setting만 죽은 것인가

이게 없으면 서브에이전트는 보통 너무 쉽게 과잉 매장한다.

### B7. 메인 에이전트의 마지막 질문

서브에이전트를 만들기 전에 메인 에이전트는 스스로 묻는다.

- 이 작업은 정말 병렬화 가치가 있는가
- 이 서브에이전트가 `판단`까지 가져가려 하진 않는가
- 이 서브에이전트의 출력이 proposal 이전 단계에 머무르게 설계됐는가

---

## C. 메인 에이전트용 한 줄 규칙

- `서브에이전트는 work를 한다`
- `메인 에이전트는 work를 organize한다`
- `사용자가 core docs를 바꾼다`

---

## D. 가장 짧은 버전

Push 전:

1. remote/branch 확인
2. `harness/`와 raw 결과 제외
3. core doc 수정은 정말 승인된 것만 포함
4. 애매하면 `proposals/`로 내림

Spawn 전:

1. 질문과 write scope를 먼저 적기
2. core docs 수정 금지 명시
3. 결과물 형식 강제
4. 범용화/승격 판단은 맡기지 않기
