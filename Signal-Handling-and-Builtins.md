# Signal Handling & Builtins

---

## 1. 단일 전역 변수 기반 4-상태 시그널 디스패처 (`src/signals/`)

42 Minishell 서브젝트 시그널 전역 변수 제한(1개) 준수: `volatile sig_atomic_t g_signal_num = 0;` 외 전역 상태·포인터 전무

```mermaid
stateDiagram-v2
    [*] --> SIG_STATE_INTERACTIVE : Shell Start
    SIG_STATE_INTERACTIVE --> SIG_STATE_HEREDOC : Collect Here-docs
    SIG_STATE_HEREDOC --> SIG_STATE_INTERACTIVE : Finished or SIGINT 130
    SIG_STATE_INTERACTIVE --> SIG_STATE_EXECUTION : Fork Parent Wait
    SIG_STATE_EXECUTION --> SIG_STATE_INTERACTIVE : All Children Reaped
    SIG_STATE_EXECUTION --> SIG_STATE_CHILD : Forked Child Reset
```

| 상태 (`t_sig_state`) | `SIGINT` (Ctrl+C) | `SIGQUIT` (Ctrl+\\) | 동작 상세 |
| :--- | :--- | :--- | :--- |
| **`SIG_STATE_INTERACTIVE`** | `g_signal_num = SIGINT`, 새 줄 + `rl_replace_line("", 0)` + `rl_redisplay()` | `SIG_IGN` | `sync_signal_status(ctx)`가 `last_exit_status = 130`으로 소비 |
| **`SIG_STATE_EXECUTION`** | 부모 `SIG_IGN` | 부모 `SIG_IGN` | 자식이 `SIGINT`/`SIGQUIT`로 종료 시 `report_child_signal()`이 `\n` 또는 `Quit (core dumped)\n` 출력 및 `130`/`131` 기록 |
| **`SIG_STATE_CHILD`** | `SIG_DFL` | `SIG_DFL` | `execve` 직전 기본 커널 시그널 핸들러 복원 |
| **`SIG_STATE_HEREDOC`** | 핸들러가 `\n` 출력 후 자식 `130` 종료 | `SIG_IGN` | 부모가 미수집 상태 감지 후 `130` 복귀 |

### 터미널 에코(`ECHOCTL`) 제어 (`signals_term.c`)
대화형 시작 시 `disable_echoctl(&ctx->orig_term)`로 프롬프트 `^C` 에코 억제, 외부 자식 실행(`execve`) 직전 `restore_terminal(&ctx->orig_term)`로 원래 속성 복원

---

## 2. 환경변수 엔진(`t_env_node`) & 7대 빌트인 (`src/env/`, `src/builtins/`)

### 환경변수 연결 리스트 (`t_env_node`)
- **값 없음 vs 빈 값 분리**: `export A` (`value == NULL`: `export` 출력만 표시, `env` 미출력) vs `export A=` (`value == ""`: `env`/`export` 모두 출력)
- **초기화 (`init_env_defaults`)**: `SHLVL` 숫자 파싱(후행 공백 허용, 음수 -> `0`, `>= 999` -> 경고 후 `1`), `PWD` 누락 시 `getcwd()` 등록, `OLDPWD` 부재 시 `value = NULL` 노드 생성
- **직렬화**: `execve()` 호출 직전에만 `env_list_to_array()`로 `KEY=VALUE` 문자열 배열 생성 및 실패 시 즉시 해제

### 7대 내장 유틸리티 및 안전 장치
- **`echo`**: `-n`, `-nnnn` 등 연속 `n` 플래그만 옵션 인식 및 `write()` 에러 검사
- **`cd`**: 무인자(`HOME`), `-`(`OLDPWD` 이동 및 새 경로 출력), 이동 후 `OLDPWD`/`PWD` 원자적 갱신(`getcwd` 실패 시 `ctx->cwd` 폴백 유지)
- **`pwd`**: `getcwd` 우선 조회, 삭제된 디렉터리 등에서 실패 시 `ctx->cwd` 캐시 출력 및 `write()` 에러 검사
- **`export`**: 무인자 `declare -x KEY="VAL"` ASCII 정렬·이스케이프 출력; `NAME=VAL` 및 `NAME+=VAL` 지원; 식별자 오류(`not a valid identifier`) 출력 후 후속 인자 계속 처리
- **`unset`**: 무효 식별자 무시(종료 코드 0), 존재하는 노드만 리스트에서 안전 제거
- **`env`**: 무인자·무옵션 조건에서 `value != NULL` 항목만 출력 및 `write()` 에러 검사
- **`exit`**: `parse_exit_code()` 기반 64비트 정수 범위(`LLONG_MIN` ~ `LLONG_MAX`) 오버플로 UB 없는 검증; 숫자 인자 오류(`2`)와 다중 인자(`1`, 비종료) 분기 및 정상 종료 시 AST·라인·백업 FD·환경변수 일괄 해제

### 단일 빌트인 FD 보존 최적화 (`execute_single_builtin`)
파이프라인 외부 단일 빌트인 실행 시 `cmd->redirs == NULL`이면 `dup(STDIN_FILENO)`/`dup(STDOUT_FILENO)` 생략 후 즉시 `dispatch_builtin()` 호출, 리다이렉션 존재 시에만 백업 FD(`ctx->saved_in`, `ctx->saved_out`) 보관 및 `restore_std_fds()` 원복·해제

---

*상세 설계 원문*: [03_signal_dispatcher_and_state_machine.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/architecture/03_signal_dispatcher_and_state_machine.md) · [04_builtins_and_env_table.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/architecture/04_builtins_and_env_table.md)
