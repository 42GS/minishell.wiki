# Testing & CI Verification

`minishell`은 18개의 테스트 파일과 `.github/workflows/ci.yml`의 2개 Job(**Norminette Check** -> **Strict Build & Leak Verification**)을 통해 PR과 `main` 푸시마다 5계층 회귀 검증을 자동 수행합니다.

---

## 1. 5계층 자동화 검증 아키텍처

| 계층 | 실행 커맨드 | 검증 범위 및 기준 |
| :---: | :--- | :--- |
| **1. Norm & Build Gate** | `norminette src/ include/ libft/`<br/>`make all && make bonus && make fclean && make re` | 42 코딩 컨벤션 0 에러, `-Wall -Wextra -Werror` 경고 0건, No-Relink(`Nothing to be done`), 잔여 아티팩트 없음 |
| **2. C Unit Suites (7종)** | `bash tests/unit/run_unit.sh` | `test_libft.c`, `test_lexer.c`, `test_parser.c`, `test_executor.c`, `test_redir.c`, `test_builtins.c`, `test_signals.c` (Linux에서 Valgrind 자동 래핑) |
| **3. Bash Differential Smoke** | `python3 tests/e2e/run_e2e.py --ci` | 47종 핵심 Mandatory + Bonus + Syntax/Path/Globbing 시나리오 GNU Bash 1:1 대조 (`stdout`, `stderr`, exit status) |
| **4. 42evalhub 5대 스위트** | `python3 tests/e2e/run_e2e.py --all` | `01_mandatory_basic.json` ~ `05_bonus.json` 총 37개 케이스 `LC_ALL=C` 환경 Bash 1:1 대조 (**37/37 통과**) |
| **5. PTY & Valgrind QA** | `python3 tests/e2e/test_signals_pty.py`<br/>`bash tests/e2e/run_valgrind_qa.sh` | 실제 PTY 기반 8종 시그널 테스트 + 13종 Valgrind 힙 릭(`--errors-for-leak-kinds=all`) & FD 누수(`--track-fds=yes`) 검사 |

---

## 2. QA 구현 시 해결한 환경 특이사항

1. **Valgrind 3.26 `--track-fds=yes`의 표준 FD 재연결(`dup2`) 오탐 회피**:
   - `restore_std_fds()`가 백업 FD를 `dup2()`로 `0`/`1`에 덮어쓴 뒤 닫을 때, Valgrind 3.26.0이 표준 FD 0/1의 `Open file descriptor` 이력을 에러로 카운트하는 현상이 발견되었습니다.
   - 코드 측에서는 리다이렉션 없는 단일 빌트인의 `dup()` 자체를 생략(`execute_single_builtin`)했고, `run_valgrind_qa.sh`는 Pass 1(힙 메모리 누수 엄격 검사 `--error-exitcode=42`)과 Pass 2(`--track-fds=yes`로 FD 3번 이상 잔여물 및 기준 FD 수 초과 검증)의 2-Pass 검증으로 분리해 0-leak·0-FD-leak을 정확하게 보증합니다.
2. **macOS 로케일 정렬(`en_US.UTF-8`) vs ASCII 정렬 차이**:
   - `*` 와일드카드 확장 결과 비교 시 GNU Bash가 로케일 순서로 정렬해 macOS에서 `LC_ALL` 미설정 시 대소문자 정렬 순서가 달라질 수 있으므로, `run_e2e.py`의 `run_shell()`에 `LC_ALL=C`를 고정해 플랫폼 간 결정적 비교를 보장했습니다.

---

*워크플로우 원본*: [.github/workflows/ci.yml](https://github.com/42GS/minishell/blob/main/.github/workflows/ci.yml) · [tests/e2e/run_valgrind_qa.sh](https://github.com/42GS/minishell/blob/main/tests/e2e/run_valgrind_qa.sh)
