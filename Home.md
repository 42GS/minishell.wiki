# Minishell Engineering Wiki

[`42GS/minishell`](https://github.com/42GS/minishell): POSIX.1-2017 및 GNU Bash (`bash --posix`) 호환 C 구현 유닉스 셸.  
**핵심 아키텍처, 주요 자료구조, OS/시그널 설계 결정, 5계층 검증 체계, 구버전 비교 회고** 요약 가이드.

> **전체 설계 원문 · CS 이론 심화 · 42evalhub 1:1 평가 매트릭스**: [`42GS/minishell-wiki`](https://github.com/42GS/minishell-wiki)

---

## 핵심 정량 지표

| 항목 | 측정치 | 검증 근거 |
| :--- | :--- | :--- |
| **코어 코드 규모 (`libft` 제외)** | `39 .c` / `6 .h` (`3,896` LOC, `189` 함수) | 전체(`libft` 포함) `4,476` LOC (`51 .c` / `7 .h`), 42 Norminette `0 errors` |
| **코드 문서화 (`Doxygen`)** | **58개 전 파일** 영문 `/** ... */` 적용 | 실행 코드·42 헤더 변경 0건, GlobalScope·78자 Norminette 통과 |
| **전역 상태 격리 (`nm -g`)** | **단일 전역 변수 1개** (`volatile sig_atomic_t g_signal_num`) | 셸 상태는 `t_shell *ctx` 포인터 인자로만 전달 |
| **허용 외부 심볼 (`nm -u`)** | 허용 심볼 **33종** (금지 심볼 **0건**) | 53종 허용 목록 준수 (`realloc` 미사용) |
| **42evalhub 5대 E2E 벤치마크** | **37 / 37 (100.0%)**, 크래시·타임아웃 0건 | `LC_ALL=C` 환경 GNU Bash 1:1 차등 비교 |
| **메모리 · FD 안전성** | Heap leak `0 bytes` / 잔여 FD `0건` | 7종 Valgrind 단위 테스트 + 13종 Valgrind/FD QA |
| **CI 파이프라인 속도** | **`29 ~ 36s`** (`main` / PR) | `77 ~ 80s` 대비 최대 **-62.3%** (`ghcr.io/42gs/minishell-ci` + 병렬화) |

---

## 위키 목차

1. **[Architecture Overview](Architecture-Overview)** — 전체 데이터플로우, 7대 모듈 책임 분리, `t_shell` 컨텍스트 설계
2. **[Parser & AST](Parser-and-AST)** — DFA Lexer 상태 머신(`lexer.h`), 12종 토큰, EBNF 문법 및 재귀 하향 AST(`parser.h`)
3. **[Execution Engine & IPC](Execution-Engine-and-IPC)** — `(N-1)` 파이프 Strict Pipe-Close, `O_EXCL` 익명 Here-doc, `t_strbuf`와 인용 마스크 `*` Globbing
4. **[Signal Handling & Builtins](Signal-Handling-and-Builtins)** — `g_signal_num` 기반 4-상태 시그널 머신, `termios` `ECHOCTL`, `t_env_node`와 7대 빌트인
5. **[Testing & CI Verification](Testing-and-CI-Verification)** — GitHub Actions CI 파이프라인 및 5계층(Norm/Unit/E2E/PTY/Valgrind) 검증 상세
6. **[Legacy Retrospective](Legacy-Retrospective)** — `42GS/minishell-old` 대비 정량(`-50.6%` LOC)·정성 개선 요약 및 핵심 교훈
