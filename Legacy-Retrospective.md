# Legacy Retrospective: `minishell-old` vs `minishell`

프로젝트 규칙상 과거 구현 저장소([`42GS/minishell-old`](https://github.com/42GS/minishell-old))는 설계 및 구현이 100% 완료될 때까지 완전히 봉인했습니다. 모든 Mandatory·안정화(`#41`~`#45`)·Bonus(`#31`, `#32`)·Valgrind QA(`#33`)가 CI를 통과한 이후 봉인을 해제하여 동일 머신(`LC_ALL=C`, `nm -g`/`nm -u`, 42evalhub 5대 스위트)에서 직접 계측·비교한 결과입니다.

---

## 1. 정량 지표 대조

| 지표 (Metric) | `minishell-old` (Legacy) | `minishell` (Current) | 변화 / 개선 |
| :--- | :--- | :--- | :--- |
| **전체 프로덕션 코드 (`libft` 포함)** | `110 .c` / `13 .h` (`9,283` LOC) | `51 .c` / `7 .h` (`4,476` LOC) | **-51.8% LOC** |
| **코어 코드 (`libft` 제외)** | `66 .c` / `12 .h` (`7,883` LOC) | `39 .c` / `6 .h` (`3,896` LOC) | **-50.6% LOC** |
| **전체 함수 수 / 42 Norm** | `263`개 (`0` 초과) | `189`개 (`0` 초과) | **-28.1% 함수 수**, 42 Norm 100% |
| **전역 상태 관리 (`nm -g`)** | 숨겨진 `static` 싱글턴 2개 (`shell_data`, `shell_input`) | 단일 `g_signal_num` 1개 | **서브젝트 단일 전역변수 제약 준수** |
| **외부 심볼 준수 (`nm -u`)** | 금지 심볼 링크 (`_getpid`, `_strcmp`) | 허용 심볼 `33`종 (금지 **0건**) | **평가 실격 요인 제거** |
| **와일드카드 `*` 지원** | 미구현 | 인용 마스크 기반 CWD `*` Globbing | **보너스 스펙 완전 달성** |
| **자동화 테스트 / CI** | 테스트 **0개** / CI 없음 | 테스트 파일 **18개** / 2개 CI Job | **회귀·Valgrind QA 자동화** |
| **42evalhub 5대 E2E (`01~05`)** | **20 / 37 (54.1%)**, 3건 타임아웃 | **37 / 37 (100.0%)**, 0 크래시/타임아웃 | **+45.9%p 향상** |

### 스위트별 통과율 상세

| 스위트 | `minishell-old` | `minishell` | 핵심 해결 사항 |
| :--- | :---: | :---: | :--- |
| `01_mandatory_basic.json` | 5 / 7 | **7 / 7** | 빈 `PATH` 세그먼트, `126`/`127` 종료 코드 정합성 |
| `02_quotes_and_expansions.json` | 7 / 7 | **7 / 7** | 인용/비인용 상태 보존 및 `$?` 확장 |
| `03_redirections_and_pipes.json` | 3 / 6 | **6 / 6** | 구버전 Pipe/Here-doc 64KB 교착 및 FD 누수 해소 |
| `04_builtins.json` | 2 / 8 | **8 / 8** | `cd -`, `export` 정렬/이스케이프, 64비트 `exit` 파서 |
| `05_bonus.json` | 3 / 9 | **9 / 9** | `&&`/`&#124;&#124;` `SIGINT` 단락, 서브셸 격리, `*` Globbing |

---

## 2. 5대 핵심 구조 개선 요약

1. **Async-Signal-Safe 시그널 격리**: 구버전의 시그널 핸들러 내 `free()`·`rl_replace_line()` 호출(Self-Deadlock 위험)과 `static` 싱글턴 2개 의존성을 제거하고 `sigaction()` + `g_signal_num` + `ctx->interrupted`로 분리했습니다.
2. **Here-doc 파이프 교착 및 `Ctrl+D` NULL 역참조 제거**: 파이프 버퍼 초과 데드락과 `readline()` `NULL` 반환 크래시를 없애고, `O_CREAT | O_EXCL` + 즉시 `unlink()`와 `close_ast_heredocs()`로 대체했습니다.
3. **$O(N)$ `t_strbuf` & 인용 마스크 `*` Globbing**: `ft_strjoin` 반복 결합을 `t_strbuf`로 대체하고 `t_exp_buf.mask`로 따옴표 보존 와일드카드 확장을 통합했습니다.
4. **금지 외부 심볼 및 오류 경로 전수 방어**: `_getpid`/`_strcmp` 링크를 완전히 없애고 `&&&` 구문 오류, `dup2`/`write` 실패 전파, 64비트 `exit` 오버플로를 코드 리뷰 배치(`#41`~`#45`)에서 보강했습니다.
5. **설계 선행 + 다층 자동화 검증**: 구현 전 `42GS/minishell-wiki`에 명세를 고정해 코드량을 절반으로 줄이면서도 18개 테스트와 CI 게이트로 품질을 검증했습니다.

---

*원문 회고 보고서*: [legacy_retrospective.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/eval/legacy_retrospective.md)
