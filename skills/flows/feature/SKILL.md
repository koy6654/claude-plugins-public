---
name: feature
description: 기능 개발과 초기 구축. scope → spec → split을 실행하고, ticket마다 build → review → verify를 차례로 실행하고 통과하면 커밋한다.
argument-hint: "<요청 | 이어할 scratch 폴더 경로>"
disable-model-invocation: true
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/skills/**)
---

# feature

## 원칙

- `${CLAUDE_PLUGIN_ROOT}/skills/RULES.md`를 읽고 따른다. 같은 대화에서 이미 읽었으면 건너뛴다.

## 시작 전 확인

새 scratch로 시작할 때, scratch 폴더를 만들기 전에 확인한다. ticket마다 자동으로 커밋하므로 다른 변경이 섞이지 않게 하기 위해서다.

- `git status`에 커밋되지 않은 변경이 있으면 멈추고, 먼저 정리해 달라고 한다.
- 현재 브랜치가 기본 브랜치(main, master 등)면 그대로 커밋할지, 새 브랜치를 만들지 묻는다.

## step 순서

메인 세션 하나를 끝까지 유지한다. 사용자에게 묻고 결정하는 일은 메인이 하고, 조사, 구현, 검증은 subagent에 맡긴다.

1. scope (코드와 문서 조사는 `조사 규칙`대로 subagent에 맡긴다)
2. spec (코드와 문서 조사는 `조사 규칙`대로 subagent에 맡긴다)
3. split. 끝나면 ticket 목록을 보여주고, 새 세션으로 넘기지 않고 이어서 진행한다
4. ticket마다 build → review → verify (아래 `ticket 진행`)
5. **새 컨텍스트로 시작하는 subagent**에 scratch 폴더를 넘겨 review → verify를 한 번 더 실행하고 기능 전체를 확인한다

## ticket 진행

첫 ticket을 시작하기 전에 `git rev-parse HEAD` 값을 split.tmp.md에 `시작 커밋`으로 적는다. 커밋이 하나도 없는 저장소면 `git hash-object -t tree /dev/null` 값을 적는다. 이미 적혀 있으면 바꾸지 않는다.

선행 ticket이 모두 "완료"인 ticket부터 하나씩 진행한다. `subagent 규칙`대로 맡기고, subagent마다 ticket 파일과 spec.tmp.md 경로를 넘긴다.

1. **새 컨텍스트로 시작하는 subagent**에 build의 `규칙 읽기`와 `준비`를 실행하고 변경 계획을 세우게 한다. `기준 상태`는 ticket 파일에 적고, 코드는 고치지 않는다. 물을 것이 있으면 계획과 함께 돌려받는다.
2. 계획과 물을 것을 사용자에게 보여주고 승인받는다. 승인된 계획은 ticket 파일에 `변경 계획`으로 적는다.
3. **새 컨텍스트로 시작하는 subagent**에 build의 `규칙 읽기`를 다시 하고, `준비`와 `계획과 승인`은 건너뛰고 `구현`부터 끝까지 실행하게 한다.
4. build가 끝나면 **또 다른 새 컨텍스트로 시작하는 subagent**에 review, verify를 차례로 실행하게 한다.
5. review와 verify가 모두 ✅면 `ticket 커밋`을 하고, split.tmp.md 목록에서 그 ticket의 상태를 "완료"로 바꾼 뒤 다음 ticket으로 간다. ❌면 커밋하지 않고 멈춘다. ⚠️ 경고는 `경고 처리`대로 한다.

### 경고 처리

아래 경고가 있으면 커밋하기 전에 멈추고, 경고 내용을 보여주며 그대로 커밋할지 고칠지 묻는다. 그 밖의 경고는 보여주고 계속한다.

- 요구사항과 설계에서 빠진 것
- 실제 동작 확인이나 브라우저 QA를 하지 못한 것

답은 ticket 파일의 `물어본 것`에 적는다. 고치기로 하면 그 경고를 ❌로 보고 `이어하기 규칙`대로 build부터 다시 한다.

### ticket 커밋

- 이 ticket에서 바뀐 파일만 스테이징해, verify 기록의 `커밋 메시지 초안`으로 커밋한다. 커밋할 변경이 없으면 건너뛴다.
- `CLAUDE.md`에 커밋 절차가 있으면 그것을 따른다.
- 커밋 훅이 실패하면 멈추고 보고한다. `--no-verify`로 건너뛰지 않는다.
- push하지 않는다.

## 기능 전체 확인이 ❌일 때

이어서 실행하면 ❌ 항목을 고치는 ticket을 split의 ticket 양식으로 만들어 split.tmp.md 목록에 추가하고, review.tmp.md와 verify.tmp.md를 지운다. 그 ticket을 `ticket 진행`대로 끝낸 뒤 기능 전체 review → verify를 다시 실행한다.

## 종료

모든 ticket이 "완료"되고 기능 전체 review와 verify가 ✅면, ticket별 커밋 목록과 남은 ⚠️ 경고를 모아 보여주고 `/koy-dev:close`를 실행하라고 안내한다. ❌면 멈춘다.
