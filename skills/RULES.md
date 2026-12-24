# koy-dev 공통 규칙

## 용어 설명

- **step**: flow를 이루는 작업 단위의 skill. `skills/steps/`
- **flow**: step들을 정해진 순서로 실행하는 skill. `skills/flows/`
- **koy-dev.md**: 저장소에 맞게 바꾼 flow 순서를 적는 파일. 저장소의 `.claude/koy-dev.md`
- **scratch**: 작업 하나의 기록을 모아 두는 임시 폴더. 저장소의 `.scratch/`
- **ticket**: split이 나눈 작업 하나를 적은 파일. 새 컨텍스트 하나에서 끝낼 수 있는 크기다. `<scratch 폴더>/tickets/`

## step 규칙

koy-dev step을 어떻게 실행하는지에 대한 규칙이다.

### step 실행 규칙

- step은 flow 안에서도, 단독으로도 실행된다.
- step은 결과를 `tmp.md 기록 규칙`대로 남기고 보고하면 **끝난다**. 단독 실행이면 거기서 멈추고, flow 안이면 멈추지 않고 다음 step으로 간다.
- step을 끝까지 할 수 없으면 **중단**한다. 무엇 때문에 중단했는지 보고하고, flow 안이어도 다음 step으로 가지 않는다.
- step은 다음 step을 고르거나 안내하지 않는다. 다음 step은 flow의 순서가 정한다.
- 명령과 출력을 보여줄 때 비밀값은 `<REDACTED>`로 가린다.

### step 겹침 규칙

- 겹침은 step과 저장소의 절차가 같은 일을 하는 경우다. 저장소의 절차는 저장소 skill과, `CLAUDE.md`가 정한 팀 절차(요청을 받는 경로, 커밋 전 검증 명령 등)다. 저장소 문서(ADR 포함)에 정해진 것이 있으면 따른다.
- 팀 절차가 koy-dev보다 먼저다. 겹치는 step 대신 저장소의 절차를 실행하고, 그 기록을 `tmp.md 기록 규칙`대로 쓴다.
  - 예: `CLAUDE.md`가 코드 리뷰 skill을 정했으면 review 대신 그것을 실행한다
  - 예: `CLAUDE.md`가 커밋 전 검증 명령만 정했으면 verify는 그대로 하고, verify의 `검증 명령어`에서 그 명령을 실행한다
- 겹치는지 애매하면 step을 실행하기 전에 묻는다.

## flow 규칙

koy-dev flow를 어떻게 실행하는지에 대한 규칙이다.

### flow 실행 규칙

- flow를 시작하기 전에 작업할 저장소와 작업 루트의 `CLAUDE.md`를 읽고, `step 겹침 규칙`의 팀 절차가 있는지 본다. 있으면 어느 step을 무엇으로 바꾸는지 첫 보고에 적는다.
- flow는 `.claude/koy-dev.md`에 그 flow 섹션이 있으면 그 순서대로 실행한다. 없으면 flow의 `step 순서`를 따른다.
- 저장소 skill도 끝나면 `<skill 이름>.tmp.md`를 남긴다.
- 인자가 scratch 폴더 경로면 `이어하기 규칙`대로 이어서 실행한다. 아니면 새 scratch로 처음부터 실행한다.
- step마다 `${CLAUDE_PLUGIN_ROOT}/skills/steps/<step>/SKILL.md`를 읽고 따른다. subagent에 맡기는 step은 `subagent 규칙`을 따른다. 모든 step이 같은 scratch 폴더를 쓴다.
- step이 중단되거나 review나 verify가 ❌면 flow도 멈춘다.
- step을 시작할 때마다 진행 줄을 마지막에 출력한다. 현재 step은 굵게 쓴다. ticket마다 반복하는 step은 아래에 들여써 ticket마다 한 줄씩 쓴다.

진행 줄 예시:
```
---

**koy-dev 진행상황**

- [feature] scope → spec → split
  - (01 <ticket 제목>) build → review → verify
  - (02 <ticket 제목>) **build** → review → verify
```

### subagent 규칙

flow가 step을 subagent에 맡기는 것은 메인 대화에 로그와 코드가 쌓이지 않게 하기 위해서다.

- 메인은 맡긴 step의 `SKILL.md`를 읽지 않는다. `RULES.md`, 그 `SKILL.md`, ticket 파일, 관련 기록의 경로를 넘겨 subagent가 직접 읽게 한다.
- ticket 진행 중에 사용자가 정하거나 바꾼 것은 바로 ticket 파일의 `결정`에 적는다. 말로만 전하지 않는다.
- subagent는 자세한 내용을 기록에 쓰고, 메인에는 10줄 안팎으로 결과(✅/❌), ❌와 ⚠️ 항목, 사용자에게 물을 것, 기록 경로만 돌려준다. 로그, 코드, 화면 내용은 돌려주지 않는다.
- 승인받을 변경 계획은 줄이지 않고 전부 돌려준다.
- 메인은 돌려받은 결과로 판단한다. 부족하면 기록에서 필요한 부분만 읽는다.
- 같은 일을 되물을 때는 새 subagent를 띄우지 않고, 그 일을 한 subagent를 이어서 쓴다. "새 컨텍스트로 시작하는 subagent"라고 정한 곳은 예외다.

### 조사 규칙

flow의 scope와 spec에서 코드와 문서를 읽는 일은 subagent에 맡긴다. 메인은 읽은 원문 대신 결정에 필요한 것만 갖는다.

- 메인은 무엇을 알아야 하는지, 읽을 파일과 문서의 위치, scratch 폴더를 넘긴다. 사용자가 정한 것은 말로 옮기지 않고 기록의 경로를 넘긴다.
- subagent는 조사한 내용 전체를 `<scratch 폴더>/<step>-research.tmp.md`에 출처와 함께 적는다. 다시 조사하면 덮어쓰지 않고 덧붙인다.
- 메인에는 요약, 사용자가 정해야 할 것과 후보, 파일 경로만 돌려준다.
- 메인은 이 파일에 출처가 있는 것을 직접 확인한 사실로 쓴다. 사용자가 더 물으면 이 파일을 먼저 읽고, 없으면 같은 subagent에 묻는다.

### 이어하기 규칙

flow의 순서대로 보면서, 아직 끝나지 않은 첫 step부터 실행한다.

- **끝난 step**: 기록이 있고, 첫 줄이 `상태: 진행 중`이 아니고, 결과가 ❌가 아닌 step. `상태: 진행 중`이면 적힌 결정은 다시 묻지 않고 남은 것부터 이어간다. ticket을 입력으로 받는 step의 기록은 `<step>.tmp.md`가 아니라 그 ticket 파일의 `## <step> 결과`다.
- **review나 verify가 ❌면 build부터 다시 한다.**
  1. ❌ 항목을 고칠 변경 계획을 세워 승인받고, ticket 파일의 `변경 계획`을 그것으로 바꾼다.
  2. 그 ticket 파일의 `build 결과`, `review 결과`, `verify 결과`를 지운다. 고치기 전 코드의 결과라서 더는 맞지 않는다.
  3. build의 `구현`부터 실행하고, review와 verify를 둘 다 다시 실행한다.

## scratch 규칙

- 작업 하나가 scratch 하나다. 그 작업의 결정과 진행을 scratch 폴더에 임시로 기록한다. 세션을 나눠도 같은 scratch 폴더를 이어 쓴다.
- scratch 진행 중에는 CLAUDE.md, 저장소 문서, 용어집, ADR을 고치지 않는다. 저장소 반영, ADR, scratch 폴더 정리는 커밋한 뒤 close가 담당한다.

### scratch 폴더 규칙

- flow로 시작한 세션: `.scratch/flow-<scratch 이름>/` (예: `.scratch/flow-seat-change-modal/`)
- step 단독 실행으로 시작한 세션: `.scratch/step-<scratch 이름>/` (예: `.scratch/step-date-format/`)
- 기존 scratch를 이어야 하면 사용자에게 경로를 물어보고 그 경로에 이어 쓴다.
- git에 올리지 않는다. scratch 폴더를 처음 만들 때 저장소 `.gitignore`에 `.scratch/`가 없으면 추가한다.

### tmp.md 기록 규칙

- step 하나가 끝날 때마다 scratch 폴더에 `<step>.tmp.md`를 하나 남긴다 (예: `scope.tmp.md`). 같은 step을 다시 실행하면 덮어쓴다.
- 사용자에게 묻는 step은 끝날 때까지 기다리지 않고, 답을 들을 때마다 `<step>.tmp.md`에 결정과 이유, 버린 대안을 적는다. 끝나기 전에는 첫 줄에 `상태: 진행 중`을 적고, step이 끝나면 그 줄을 지운다.
- ticket을 입력으로 받은 step은 따로 기록을 만들지 않고, 그 ticket 파일 끝에 `## <step> 결과` 제목으로 덧붙인다. 이 제목은 step이 끝났을 때만 쓴다. 다시 실행하면 그 step 부분만 바꾼다.
- 다음 step, 새 세션, close가 이 기록과 코드만 보고 이어갈 수 있게 쓴다.

아래 여섯 칸은 반드시 포함하고, 필요한 설명은 덧붙인다. 예외로 close는 기록을 남기지 않는다.

- **요청**: 받은 요청 원문. 링크와 이슈 키 포함. scratch를 시작한 step이 아니면 "없음"
- **결정**: 무엇을 왜 정했나
- **확인한 것**: 무엇을 확인했고 근거가 어디인가. 쓴 저장소 skill도 여기에 적는다
- **남은 것**: 아직 정하지 못한 것, 다음 step이 처리할 것
- **ADR 후보**: `ADR 규칙`에 해당하는 결정과 해당한 조건, 비교한 대안. 없으면 "없음"
- **물어본 것**: 저장소에서 못 찾아 물어본 것과 그 답, 추정으로 진행한 것. 없으면 "없음"

#### ADR 규칙

결정이 아래 조건 중 두 개 이상에 해당하면 ADR 후보다. 후보는 `<step>.tmp.md`의 `ADR 후보` 칸에 적고, close가 모아서 뒤집힌 결정은 빼고 같은 결정은 합친 뒤, 사용자가 고른 것만 ADR로 쓴다.

- **나중에 되돌리려면 여러 파일이나 데이터를 고쳐야 한다**
- **코드만 본 사람이나 모델이 "왜 이렇게 했지?" 하고 의아해한다**
- **다른 대안이 있었으나 비교해 보고 이유가 있어 골랐다**
- **다른 팀원, 모듈, 배포에 규칙을 강제한다**
