# Execution Engine & IPC

실행 엔진(`src/executor/`, `src/expander/`, `libft/src/ft_strbuf.c`)은 AST 순회, 프로세스 포크/파이프라인 IPC, 리다이렉션/Here-doc, 확장과 와일드카드 Globbing을 담당합니다.

---

## 1. AST 순회 및 `SIGINT` 단락 제어

`execute_ast()`는 노드 타입에 따라 아래와 같이 동작합니다.

- **`NODE_AND` / `NODE_OR`**: 왼쪽 서브트리를 먼저 실행한 뒤 종료 상태(`0` vs non-zero)에 따라 오른쪽 서브트리 실행 여부를 결정합니다. 이때 `ctx->interrupted`가 참이면(예: `cat || echo AFTER` 실행 중 자식이 `SIGINT`로 중단된 경우), `(exit 130) || true`와 같은 정상 `exit`와 구분하여 후속 리스트 실행을 중단합니다.
- **`NODE_SUBSHELL`**: `fork()`로 격리된 자식 프로세스를 생성하고 `ctx->in_subshell = true`를 설정한 뒤, 다른 형제 Here-doc FD를 닫고(`close_ast_heredocs`), 서브셸 노드 자체의 리다이렉션을 적용한 후 내부 `left` 트리를 실행합니다.

---

## 2. 다중 파이프라인 Strict Pipe-Close 프로토콜

`a | b | c`처럼 N개의 명령이 연결되면 부모는 `(N - 1)`개의 파이프 FD를 미리 생성하고 모든 자식을 동시에 `fork()`합니다.

1. **자식 프로세스**: 자신의 입력(`pipes[(i - 1) * 2]`)과 출력(`pipes[i * 2 + 1]`)을 `dup2()`로 연결하고 반환값을 검사합니다. 직후 `close_all_pipes()`로 상속받은 모든 파이프 FD를 닫고, `close_ast_heredocs(ctx->current_ast, cmd)`로 자신의 서브트리 밖 Here-doc FD까지 정리합니다.
2. **부모 프로세스**: 모든 자식 포크 직후 부모 측 파이프 FD를 전부 닫아야 첫 번째 자식이 종료될 때 다음 자식이 `EOF(0)`를 수신할 수 있습니다. 이후 `wait_pipeline()`이 `EINTR`을 재시도하며 모든 자식을 수거하고 **마지막 명령의 종료 코드**를 반환합니다.

---

## 3. 익명 Here-doc (`O_CREAT | O_EXCL`) & 형제 FD 격리

- **파이프 64KB 데드락 회피**: 파이프로 Here-doc을 전달하면 64KB 버퍼를 넘길 때 `waitpid()`와 데드락에 빠집니다. `collect_heredocs()`는 명령 실행 전 AST를 순회하며 `/tmp/.minishell_hd_*` 파일을 `O_CREAT | O_EXCL` (`0600`)로 안전하게 생성하고 즉시 `unlink()`하여 파일명 잔여물과 버퍼 제한을 모두 제거합니다.
- **격리된 입력 수집**: `run_heredoc_child()`는 `SIG_STATE_HEREDOC` 상태에서 입력을 수집합니다. 구분자에 따옴표가 없으면(`!redir->quoted_delim`) `expand_heredoc_line()`으로 `$VAR` 확장을 적용하고, `Ctrl+C` 시 부모가 임시 FD를 닫고 `last_exit_status = 130`으로 복귀합니다.

---

## 4. `t_strbuf` $O(N)$ 확장기 & 인용 마스크 `*` Globbing

1. **`t_strbuf` (`libft/src/ft_strbuf.c`)**: `realloc`이 허용되지 않는 제약 하에 capacity-doubling 버퍼를 직접 구현해, 비대화형 `read_stdin_line()` 및 확장기 결합을 $O(N)$으로 처리합니다.
2. **확장 파이프라인 (`src/expander/`)**:
   - `expand_word_fields()`는 문자 버퍼와 동일한 길이의 **`mask` 배열**을 유지하며 `$VAR`, `$?`, `$0`..`$9`, `$"..."`/`$'...'`를 처리합니다.
   - 비인용 IFS 공백 기준 단어 분할(단, `export K=$V` 대입문 인자는 Bash처럼 분할하지 않음)을 수행합니다.
   - `expand_glob_field()` (`expander_glob.c`)가 `opendir`/`readdir`/`closedir`로 CWD 엔트리를 읽고, `mask`상 비인용 `*`만 매칭(`globskipdots` 준수, ASCII 정렬, 미매칭 시 원문 폴백)한 뒤 마지막으로 따옴표를 제거합니다.
   - 리다이렉션 파일명이 공백 또는 복수 필드로 확장되면 `ambiguous redirect` 오류를 반환하고 실행을 중단합니다.

---

## 5. `$PATH` 탐색 및 POSIX 오류 코드 (`126` / `127`)

- `/`가 포함된 경로는 `stat()`으로 디렉터리 여부(`Is a directory` -> `126`)와 `access(..., X_OK)`를 직접 검사합니다.
- `PATH` 탐색 시 `::`, 선두 `:`, 후행 `:` 같은 빈 `PATH` 세그먼트는 POSIX 규칙에 따라 현재 디렉터리(`.`)로 해석합니다.
- `PATH` 내 첫 후보가 정규 파일이지만 실행 권한이 없으면(`EACCES`) 탐색을 계속하면서도 해당 경로를 기억해 두었다가, 끝내 실행 가능한 파일을 찾지 못하면 `126 Permission denied`를 반환하고, 후보가 전혀 없으면 `127 command not found`를 반환합니다.

---

*상세 설계 원문*: [02_execution_engine_and_ipc.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/architecture/02_execution_engine_and_ipc.md) · [Process & IPC Deep Dive](https://github.com/42GS/minishell-wiki/blob/main/wiki/concepts/deep_dive_process_ipc_and_fd.md)
