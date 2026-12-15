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
2. build
3. review
4. verify

review와 verify에는 build가 만든 ticket 파일을 넘긴다.

## 종료

커밋한 뒤 `/koy-dev:close`를 실행하라고 안내한다.
