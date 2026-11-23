# Architecture Overview

`minishell`은 입력 문자열을 즉시 실행하지 않고 **어휘 분석 -> 구문 분석(AST) -> Here-doc 사전 수집 -> 확장/와일드카드 -> IPC 실행** 단계로 분리해 처리합니다. 모든 셸 상태는 전역 싱글턴 대신 `t_shell` 컨텍스트 구조체로 명시적으로 전달됩니다.

```mermaid
flowchart LR
    Line["readline / stdin"] --> Lexer["Lexer DFA"]
    Lexer --> Tokens["t_token stream"]
    Tokens --> Parser["Recursive Descent Parser"]
    Parser --> AST["t_ast_node Binary Tree"]
    AST --> Heredoc["collect_heredocs"]
    Heredoc --> Exp["Expander and Globbing"]
    Exp --> Exec["execute_ast"]
    Sig["signals.c and termios"] -.-> Exec
    Env["t_env_node and builtins"] <--> Exec
```

---

## `t_shell` 컨텍스트와 소유권

`include/minishell.h`의 `t_shell`은 셸 인스턴스 전체 생명주기의 루트 소유자입니다. 자식 프로세스나 오류 종료 경로에서는 `free_child_resources(t_shell *ctx)` 및 `exit_child_clean()`을 호출해 AST·토큰·라인 버퍼·백업 FD·환경변수 리스트를 모두 해제하고 종료합니다.

| 필드 | 타입 | 역할 |
| :--- | :--- | :--- |
| `env_list` | `t_env_node *` | `NULL` 값(`export A`)과 빈 값(`export A=`)을 구분하는 환경변수 연결 리스트 |
| `last_exit_status` | `int` | 최근 실행 완료 명령 또는 시그널(`130`/`131`) 종료 코드 (`$?`) |
| `cwd` | `char *` | `getcwd` 실패 시에도 유지되는 현재 작업 디렉터리 캐시 |
| `line` | `char *` | 현재 입력 라인 (자식 에러 종료 시까지 추적·해제하여 `still reachable` 0 유지) |
| `is_interactive` / `in_subshell` | `bool` | 대화형 프롬프트·`ECHOCTL`·시그널 출력 여부 판단 플래그 |
| `interrupted` | `bool` | 파이프라인·외부 명령 실행 중 `SIGINT` 중단 여부를 `&&`/`||` 리스트로 전파 |
| `has_backup_fds`, `saved_in`, `saved_out` | `bool`, `int` | 단일 빌트인 리다이렉션 실행 전 백업한 표준 입출력 FD (조기 `exit` 시에도 닫힘) |
| `current_ast`, `current_tokens` | `t_ast_node *`, `t_token *` | Here-doc 자식·외부 자식이 `free_child_resources()`에서 즉시 정리할 수 있도록 보관 |
| `orig_term` | `struct termios` | 셸 시작 시 저장한 원본 터미널 속성 (`ECHOCTL` 복원용) |

---

## 7대 모듈 책임 분리

1. **Lexer (`src/lexer/`)**: `tokenize_input()`이 따옴표 상태(`STATE_GENERAL`, `STATE_SQUOTE`, `STATE_DQUOTE`)를 추적해 토큰 스트림을 생성합니다.
2. **Parser (`src/parser/`)**: `parse_tokens()`가 연산자 우선순위(`(...)` > `<, >, >>, <<` > `|` > `&&, ||`)에 따라 AST를 구축합니다.
3. **Expander (`src/expander/`)**: `expand_cmd_args()`, `expand_word_fields()`, `expand_glob_field()`로 변수 확장·IFS 분할·와일드카드 확장·따옴표 제거를 순서대로 수행합니다.
4. **Executor (`src/executor/`)**: `execute_ast()`가 `NODE_AND`, `NODE_OR`, `NODE_PIPE`, `NODE_SUBSHELL`, `NODE_CMD`를 디스패치하고 `O_EXCL` Here-doc, Strict Pipe-Close, `$PATH` 탐색을 담당합니다.
5. **Env (`src/env/`)**: `init_env_list()`, `env_set()`, `env_unset()`, `env_list_to_array()`로 `SHLVL`/`OLDPWD` 및 `execve` 직렬화를 관리합니다.
6. **Builtins (`src/builtins/`)**: `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit` 7종을 Bash 호환 에러·종료 코드 규칙으로 구현합니다.
7. **Signals (`src/signals/`)**: 단일 `g_signal_num`만 사용하는 `sigaction` 4-상태 머신 및 `termios` 제어를 담당합니다.

---

*원문 상세 명세*: [`42GS/minishell-wiki` Architecture Specs](https://github.com/42GS/minishell-wiki/tree/main/wiki/architecture)
