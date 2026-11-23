# Signal Handling & Builtins

---

## 1. 단일 전역 변수 기반 4-상태 시그널 디스패처 (`src/signals/`)

42 Minishell 서브젝트는 시그널 번호 전달을 위한 **단 1개의 전역 변수**만 허용합니다. `minishell`은 `volatile sig_atomic_t g_signal_num = 0;` 외의 어떤 상태나 포인터도 전역에 두지 않습니다.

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
| **`SIG_STATE_EXECUTION`** | 부모 `SIG_IGN` | 부모 `SIG_IGN` | 자식이 `SIGINT`/`SIGQUIT`로 종료되면 `report_child_signal()`이 `\n` 또는 `Quit (core dumped)\n` 출력 및 `130`/`131` 기록 |
| **`SIG_STATE_CHILD`** | `SIG_DFL` | `SIG_DFL` | `execve` 직전 기본 커널 시그널 핸들러 복원 |
| **`SIG_STATE_HEREDOC`** | 핸들러가 `\n` 출력 후 자식 `130` 종료 | `SIG_IGN` | 부모가 미수집 상태 감지 후 `130` 복귀 |

### 터미널 에코(`ECHOCTL`) 제어 (`signals_term.c`)
대화형 시작 시 `disable_echoctl(&ctx->orig_term)`로 `^C` 문자가 프롬프트에 그대로 찍히지 않게 감추고, 외부 자식 실행(`execve`) 직전에는 `restore_terminal(&ctx->orig_term)`로 원래 속성을 복원해 `cat` 등에서 Ctrl+C 에코가 정상 표시되도록 맞춥니다.

---

## 2. 환경변수 엔진(`t_env_node`) & 7대 빌트인 (`src/env/`, `src/builtins/`)

### 환경변수 연결 리스트 (`t_env_node`)
- **값 없음 vs 빈 값 분리**: `export A`는 `value == NULL`(`export` 출력에만 표시, `env` 미출력), `export A=`는 `value == ""`(`env`와 `export` 모두 출력)로 엄격히 구분합니다.
- **초기화 (`init_env_defaults`)**: `SHLVL` 숫자 파싱(후행 공백 허용, 음수 -> `0`, `>= 999` -> 경고 후 `1`), `PWD` 누락 시 `getcwd()` 등록, `OLDPWD` 부재 시 `value = NULL` 노드로 생성합니다.
- **직렬화**: `execve()` 호출 직전에만 `env_list_to_array()`로 `KEY=VALUE` 문자열 배열을 생성하고 실패 시 즉시 해제합니다.

### 7대 내장 유틸리티 및 안전 장치
- **`echo`**: `-n`, `-nnnn` 등 연속된 `n` 플래그만 옵션으로 인식하며 `write()` 에러를 검사합니다.
- **`cd`**: 인자가 없으면 `HOME`으로 이동하고, `-`이면 `OLDPWD`로 이동한 뒤 새 경로를 출력합니다. 이동 후에는 `OLDPWD`/`PWD`를 원자적으로 갱신하며 `getcwd` 실패 시 `ctx->cwd` 폴백을 유지합니다.
- **`pwd`**: `getcwd`를 우선 조회하고 삭제된 디렉터리 등에서 실패하면 `ctx->cwd` 캐시를 출력하며, `write()` 에러를 검사합니다.
- **`export`**: 인자가 없으면 `declare -x KEY="VAL"` 형식으로 ASCII 정렬·이스케이프 출력합니다. `NAME=VAL` 및 `NAME+=VAL` 추가를 지원하며, 식별자 오류가 나도 `not a valid identifier`를 출력한 뒤 나머지 인자를 계속 처리합니다.
- **`unset`**: 유효하지 않은 식별자는 오류 없이 무시하고(종료 코드 0), 존재하는 노드만 리스트에서 안전하게 제거합니다.
- **`env`**: 인자/옵션 없이 `value != NULL` 항목만 출력하며 `write()` 에러를 검사합니다.
- **`exit`**: `parse_exit_code()`로 부호 있는 64비트 정수 범위(`LLONG_MIN` ~ `LLONG_MAX`)를 오버플로 UB 없이 검증합니다. 숫자 인자 오류(`2`)와 다중 인자(`1`, 비종료)를 구분해 처리하며, 정상 종료 시 AST·라인·백업 FD·환경변수를 모두 정리하고 종료합니다.

### 단일 빌트인 FD 보존 최적화 (`execute_single_builtin`)
파이프라인 외부 단일 빌트인은 부모 상태를 변경해야 하므로 부모 프로세스에서 직접 실행합니다. 이때 `cmd->redirs == NULL`이면 불필요한 `dup(STDIN_FILENO)`/`dup(STDOUT_FILENO)`를 생략해 즉시 `dispatch_builtin()`을 호출하고, 리다이렉션이 있을 때만 백업 FD(`ctx->saved_in`, `ctx->saved_out`)를 보관한 뒤 `restore_std_fds()`로 원복하고 닫습니다.

---

*상세 설계 원문*: [03_signal_dispatcher_and_state_machine.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/architecture/03_signal_dispatcher_and_state_machine.md) · [04_builtins_and_env_table.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/architecture/04_builtins_and_env_table.md)
