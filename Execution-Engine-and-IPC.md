# Execution Engine & IPC

실행 엔진(`src/executor/`, `src/expander/`, `libft/src/ft_strbuf.c`): AST 순회, 프로세스 포크/파이프라인 IPC, 리다이렉션/Here-doc, 확장 및 와일드카드 Globbing 담당

---

## 1. AST 순회 및 `SIGINT` 단락 제어

`execute_ast()` 노드 타입별 동작:

- **`NODE_AND` / `NODE_OR`**: 좌측 서브트리 선행 실행 후 종료 상태(`0` vs non-zero) 기준 우측 서브트리 실행 여부 결정. `ctx->interrupted` 활성화 시(`cat || echo AFTER` 실행 중 자식 `SIGINT` 중단 등) `(exit 130) || true` 정상 종료와 구분해 후속 리스트 즉시 중단
- **`NODE_SUBSHELL`**: `fork()` 격리 자식 생성 + `ctx->in_subshell = true` 설정 -> `close_ast_heredocs` 형제 FD 닫기 -> 서브셸 리다이렉션 적용 -> 내부 `left` 트리 실행

---

## 2. 다중 파이프라인 Strict Pipe-Close 프로토콜

`a | b | c` N개 명령어 연결 시 부모 측 `(N - 1)`개 파이프 FD 사전 생성 후 전 자식 동시 `fork()`

1. **자식 프로세스**: 입출력(`pipes[(i - 1) * 2]`, `pipes[i * 2 + 1]`) `dup2()` 연결 및 반환값 검사 -> `close_all_pipes()`로 상속 파이프 FD 일괄 닫기 -> `close_ast_heredocs(ctx->current_ast, cmd)`로 타 서브트리 Here-doc FD 정리
2. **부모 프로세스**: 포크 완료 직후 부모 측 파이프 FD 전부 닫기 (선행 자식 종료 시 후속 자식 `EOF(0)` 수신 보장) -> `wait_pipeline()` 기반 `EINTR` 재시도 수거 및 **마지막 명령 종료 코드 반환**

---

## 3. 익명 Here-doc (`O_CREAT | O_EXCL`) & 형제 FD 격리

- **파이프 64KB 데드락 회피**: 64KB 커널 파이프 버퍼 초과 시 발생하는 `waitpid()` 교착 방지를 위해 `collect_heredocs()`가 `/tmp/.minishell_hd_*` 파일을 `O_CREAT | O_EXCL` (`0600`)로 생성 후 즉시 `unlink()` 처리 (잔여 파일·크기 제약 동시 제거)
- **격리된 입력 수집**: `run_heredoc_child()`가 `SIG_STATE_HEREDOC` 상태에서 입력 수집. 비인용 구분자(`!redir->quoted_delim`) 시 `expand_heredoc_line()` 기반 `$VAR` 확장 적용, `Ctrl+C` 시 부모 측 임시 FD 닫기 및 `last_exit_status = 130` 복귀

---

## 4. `t_strbuf` `O(N)` 확장기 & 인용 마스크 `*` Globbing

1. **`t_strbuf` (`libft/src/ft_strbuf.c`)**: `realloc` 부재 제약 환경에서 capacity-doubling 버퍼 자체 구현 -> 비대화형 `read_stdin_line()` 및 확장기 문자열 누적 `O(N)` 처리
2. **확장 파이프라인 (`src/expander/`)**:
   - `expand_word_fields()`: 문자 버퍼와 동일 길이의 **`mask` 배열** 유지 및 `$VAR`, `$?`, `$0`..`$9`, `$"..."`/`$'...'` 확장 처리
   - 비인용 IFS 공백 기준 단어 분할 (Bash 규칙상 `export K=$V` 대입문 인자 비분할 예외 적용)
   - `expand_glob_field()` (`expander_glob.c`): `opendir`/`readdir`/`closedir` 기반 CWD 엔트리 수집, `mask`상 비인용 `*`만 매칭(`globskipdots`, ASCII 정렬, 미매칭 원문 폴백) 후 따옴표 최종 제거
   - 리다이렉션 파일명의 공백/복수 필드 확장 시 `ambiguous redirect` 오류 반환 및 실행 중단

---

## 5. `$PATH` 탐색 및 POSIX 오류 코드 (`126` / `127`)

- `/` 포함 경로: `stat()` 기반 디렉터리 판별(`Is a directory` -> `126`) 및 `access(..., X_OK)` 검사
- `PATH` 탐색 시 `::`, 선두 `:`, 후행 `:` 등 빈 세그먼트를 POSIX 규격상 현재 디렉터리(`.`)로 해석
- `PATH` 내 첫 후보가 실행 권한 없는 정규 파일(`EACCES`)일 경우 후속 탐색 지속 + 최초 경로 보존 -> 끝내 실행 가능 파일 미발견 시 `126 Permission denied`, 후보 전무 시 `127 command not found` 반환

---

*상세 설계 원문*: [02_execution_engine_and_ipc.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/architecture/02_execution_engine_and_ipc.md) · [Process & IPC Deep Dive](https://github.com/42GS/minishell-wiki/blob/main/wiki/concepts/deep_dive_process_ipc_and_fd.md)
