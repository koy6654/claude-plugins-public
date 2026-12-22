---
name: bugfix
description: 버그 수정. debug → build → review → verify를 차례로 실행한다.
argument-hint: "<증상, 재현 방법, 기대한 동작 | 이어할 scratch 폴더 경로>"
disable-model-invocation: true
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/skills/**)
---

# bugfix

## 원칙

- `${CLAUDE_PLUGIN_ROOT}/skills/RULES.md`를 읽고 따른다. 같은 대화에서 이미 읽었으면 건너뛴다.

## step 순서

1. debug
2. build → review → verify (아래 `수정 진행`)

## 수정 진행

debug는 메인에서 실행하고, 나머지는 `subagent 규칙`대로 맡긴다.

1. **새 컨텍스트로 시작하는 subagent**에 debug.tmp.md를 넘겨 build의 `규칙 읽기`와 `준비`를 실행하고 변경 계획을 세우게 한다. `준비`에서 만든 ticket 파일에 `기준 상태`를 적고, 코드는 고치지 않는다. 물을 것이 있으면 계획, ticket 파일 경로와 함께 돌려받는다.
2. 계획과 물을 것을 사용자에게 보여주고 승인받는다. 승인된 계획은 ticket 파일에 `변경 계획`으로 적는다.
3. **새 컨텍스트로 시작하는 subagent**에 ticket 파일과 debug.tmp.md를 넘겨 build의 `규칙 읽기`를 다시 하고, `준비`와 `계획과 승인`은 건너뛰고 `구현`부터 끝까지 실행하게 한다.
4. build가 끝나면 **또 다른 새 컨텍스트로 시작하는 subagent**에 ticket 파일과 debug.tmp.md를 넘겨 review, verify를 차례로 실행하게 한다.
5. 결과와 ⚠️ 경고를 보여준다. ❌면 멈춘다.

## 종료

review와 verify가 모두 ✅면 커밋 메시지 초안을 보여주고, 커밋한 뒤 `/koy-dev:close`를 실행하라고 안내한다.
