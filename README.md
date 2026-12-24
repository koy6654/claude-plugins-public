# koy-dev

Koy의 개발 방법론을 담은 Claude Code plugin.

## 설치

```bash
claude plugin marketplace add koy6654/claude-plugins-public
claude plugin install koy-dev@koy-public
```

새 버전은 `claude plugin update koy-dev@koy-public`로 받는다.

## 필요 조건

- Node 20+: verify의 브라우저 QA에 필요하다.

## skill

주로 flow 단위로 실행한다. 개별 step 사용도 가능하다.

| 구분 | 명령어             | 하는 일                                                                |
| ---- | ------------------ | ---------------------------------------------------------------------- |
| flow | `/koy-dev:feature` | 기능 개발과 초기 구축: scope → spec → split, ticket마다 build → review → verify |
| flow | `/koy-dev:bugfix`  | 버그 수정: debug → build → review → verify                             |
| step | `/koy-dev:scope`   | 요구사항 정리                                                          |
| step | `/koy-dev:spec`    | 구현 명세                                                              |
| step | `/koy-dev:split`   | 새 컨텍스트 하나에 끝나는 ticket으로 나누기                            |
| step | `/koy-dev:build`   | 승인된 계획대로 구현                                                   |
| step | `/koy-dev:review`  | 코드를 읽어 규칙·요구사항 검토                                         |
| step | `/koy-dev:verify`  | 실행해서 검증 (테스트, 브라우저 QA)                                    |
| step | `/koy-dev:debug`   | 버그 원인 분석                                                         |
| step | `/koy-dev:close`   | 커밋한 뒤 저장소 반영, ADR, scratch 정리                               |

### feature

scope → spec → split → (ticket마다 build → review → verify → 커밋) → 전체 review → verify

ticket이 통과할 때마다 자동으로 커밋한다. push는 하지 않는다. 커밋되지 않은 변경이 있으면 시작하지 않는다.

메인 세션 하나를 끝까지 유지한다. 질문과 결정은 메인이 하고, 조사, build, review, verify는 subagent가 실행한다. 세션이 끊기면 `/koy-dev:feature <scratch 폴더 경로>`로 이어간다.

### bugfix

debug → build → review → verify

## 무엇을 쓸까

```

기능 개발: /koy-dev:feature <요청>
버그 수정: /koy-dev:bugfix <증상>
커밋한 뒤: /koy-dev:close

```

## 저장소에 생기는 파일

```

.scratch/ 작업 중 결정과 진행을 남기는 임시 기록

```
