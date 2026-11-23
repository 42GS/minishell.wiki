# Testing & CI Verification

`minishell`은 18개의 테스트 파일과 `.github/workflows/ci.yml`의 2개 병렬 Job(**Norminette Check** · **Strict Build & Leak Verification**)을 통해 PR과 `main` 푸시마다 5계층 회귀 검증을 자동 수행합니다.

---

## 1. 5계층 자동화 검증 아키텍처

| 계층 | 실행 커맨드 | 검증 범위 및 기준 |
| :---: | :--- | :--- |
| **1. Norm & Build Gate** | `norminette src/ include/ libft/`<br/>`make -j"$(nproc)" all && make -j"$(nproc)" bonus && make fclean && make re` | 42 코딩 컨벤션 0 에러, `-Wall -Wextra -Werror` 경고 0건, No-Relink(`Nothing to be done`), 잔여 아티팩트 없음 |
| **2. C Unit Suites (7종)** | `bash tests/unit/run_unit.sh` | `make -j` 후 `obj/**/*.o` (`main.o` 제외) 정적 아카이브 링크로 7개 단위 바이너리 빌드 및 Linux Valgrind 자동 래핑 |
| **3. Bash Differential Smoke** | `python3 tests/e2e/run_e2e.py --ci` | 47종 핵심 Mandatory + Bonus + Syntax/Path/Globbing 시나리오 GNU Bash 1:1 대조 (`stdout`, `stderr`, exit status) |
| **4. 42evalhub 5대 스위트** | `python3 tests/e2e/run_e2e.py --all` | `01_mandatory_basic.json` ~ `05_bonus.json` 총 37개 케이스 `LC_ALL=C` 환경 Bash 1:1 대조 (**37/37 통과**) |
| **5. PTY & Valgrind QA** | `python3 tests/e2e/test_signals_pty.py`<br/>`bash tests/e2e/run_valgrind_qa.sh` | 실제 PTY 기반 8종 시그널 테스트 + 13종 Valgrind 힙 릭(`--errors-for-leak-kinds=all`) & FD 누수(`--track-fds=yes`) 코어 수 병렬 QA |

---

## 2. GHCR 커스텀 CI 이미지 및 성능 최적화 (`77~80s -> 29~36s`)

GitHub Actions API 스텝별 타임스탬프를 계측해 지연 원인(`needs` 직렬 대기 `+20s`, `apt-get` `22~25s`, 유닛 테스트 38개 소스 4회 중복 컴파일 `10~11s`, Valgrind 26회 직렬 실행 `15s`)을 특정하고 아래 구조로 최적화했습니다.

- **경량 GHCR 커스텀 이미지 (`ghcr.io/42gs/minishell-ci:latest`)**: [.github/docker/Dockerfile](https://github.com/42GS/minishell/blob/main/.github/docker/Dockerfile) (`debian:bookworm-slim` + `gcc`, `libc6-dev`, `libc6-dbg`, `make`, `libreadline-dev`, `valgrind`, `python3`, `norminette`)에서 `Dockerfile` 변경 시에만 이미지를 빌드·발행하고, 이미지 빌드 단계에서 `valgrind --error-exitcode=42 /bin/true` 자가 검증을 통과하도록 구성했습니다.
- **Job·컴파일·Valgrind 병렬화**:
  - Branch Protection 필수 체크 이름을 유지한 채 `needs: norminette`를 제거해 2개 Job을 동시 실행하고 `concurrency` 취소 그룹을 적용했습니다.
  - `tests/unit/run_unit.sh`가 이미 빌드된 `obj/**/*.o`(`main.o` 제외)를 정적 아카이브(`libms_core.a`)로 재사용하도록 개선해 150회 이상의 중복 컴파일을 제거했습니다.
  - `tests/e2e/run_valgrind_qa.sh`는 13종 2-Pass 시나리오를 CPU 코어 수(`$JOBS`) 워커로 병렬 실행하고 결정적 순서로 결과를 출력합니다.

| 구간 | 적용 전 (`ubuntu-latest` 직렬) | 적용 후 (`GHCR` + 병렬화) | 개선 결과 |
| :--- | :---: | :---: | :---: |
| **전체 워크플로우 총 시간** | `77.0 ~ 80.0s` | **`29.0s`** (`main`) / **`36.0s`** (PR) | **최대 -62.3%** |
| **의존성 준비 (`apt-get`+Python vs 컨테이너)** | `22~25s` + `6s` + 2차 대기 `+20s` | `Initialize containers` `8~9s` (동시 시작 `+2s`) | **직렬 대기·`apt-get` 제거** |
| **단위 테스트 7종 (`run_unit.sh`)** | `10 ~ 11s` | **`4s`** | **-6 ~ 7s** |
| **Valgrind QA 13종 (`run_valgrind_qa.sh`)** | `15s` | **`4 ~ 7s`** | **-8 ~ 11s** |

### 로컬 1줄 Linux Valgrind QA 재현

```bash
docker run --rm -v "$PWD:/work" -w /work ghcr.io/42gs/minishell-ci:latest \
    bash -c "make -j && bash tests/unit/run_unit.sh && bash tests/e2e/run_valgrind_qa.sh"
```

---

## 3. QA 및 환경 호환성 트러블슈팅

1. **Valgrind 3.19(Debian) vs 3.26(Ubuntu) `--track-fds=yes` 동작 차이**:
   - **Valgrind 3.26 (`ubuntu-latest`)**: `restore_std_fds()`가 백업 FD를 `dup2()`로 `0`/`1`에 복원한 뒤 닫을 때 표준 FD 0/1 이력을 에러로 카운트하는 현상이 있어, 무리다이렉션 단일 빌트인의 `dup()`를 생략(`execute_single_builtin`)하고 Pass 1(힙 누수 `--error-exitcode=42`)과 Pass 2(`--track-fds=yes`)로 분리했습니다.
   - **Valgrind 3.19 (`debian:bookworm-slim`)**: `libc6-dbg` 미설치 시 Valgrind가 시작 실패하므로 이미지에 명시적으로 포함했고, `--log-file`을 FD 3으로 열어 `--track-fds=yes`에 출력하는 특성에 맞춰 `$fd_log` 자체 경로 줄을 제외(`grep -vF "$fd_log"`)하면서도 그 외 FD 누수는 100% 검출하도록 보완했습니다.
2. **GNU Make `-j` 병렬 빌드 시 `re: fclean all` 레이스**:
   - 루트 `Makefile`의 `re: fclean all`에 `-j`를 직접 주면 `fclean`의 `rm -rf obj`와 `all`의 컴파일이 병렬 경합할 수 있으므로, `make -j"$(nproc)" all`/`bonus`로 병렬 빌드하고 클린 리빌드 검증 단계에서는 순차 `make re`를 분리 호출합니다.
3. **macOS 로케일 정렬(`en_US.UTF-8`) vs ASCII 정렬 차이**:
   - `*` 와일드카드 확장 결과 비교 시 플랫폼 간 결정성을 유지하기 위해 `run_e2e.py`의 `run_shell()`에 `LC_ALL=C`를 고정했습니다.

---

*워크플로우 원본*: [.github/workflows/ci.yml](https://github.com/42GS/minishell/blob/main/.github/workflows/ci.yml) · [.github/workflows/ci-image.yml](https://github.com/42GS/minishell/blob/main/.github/workflows/ci-image.yml) · [tests/e2e/run_valgrind_qa.sh](https://github.com/42GS/minishell/blob/main/tests/e2e/run_valgrind_qa.sh)
