# Parser & AST

구문 해석 계층은 문자열 분할(`split`) 방식의 한계를 피하기 위해 **DFA 기반 Lexer**와 **재귀 하향(Recursive Descent) AST Parser**로 엄격히 분리되어 있습니다.

---

## 1. DFA Lexer (`include/lexer.h`, `src/lexer/`)

`tokenize_input(const char *input, int *err_code)`는 입력 문자열을 3가지 따옴표 상태(`STATE_GENERAL`, `STATE_SQUOTE`, `STATE_DQUOTE`)를 가진 결정적 유한 오토마타로 스캔합니다.

- **상태 전이 통합 (`step_quote`)**: 단일 문자 전이 헬퍼 `step_quote(char c, t_quote_state *st)`를 통해 일반/작은따옴표/큰따옴표 경계를 일관되게 처리하고, 입력 종료 시 따옴표가 닫히지 않았으면 구문 오류(`err_code = 2`)와 함께 모든 토큰을 해제합니다.
- **토큰 종류 (`t_token_type`, 12종)**:
  - 단어: `TOK_WORD` (`quoted` 플래그에 `QUOTE_NONE`, `QUOTE_SINGLE`, `QUOTE_DOUBLE` 기록 — Here-doc 구분자 따옴표 판별에 활용)
  - 연산자: `TOK_PIPE` (`|`), `TOK_AND_IF` (`&&`), `TOK_OR_IF` (`||`), `TOK_AMP` (`&` — 미지원 단일 앰퍼샌드/3중 `&&&` 조기 검출용)
  - 리다이렉션: `TOK_REDIR_IN` (`<`), `TOK_REDIR_OUT` (`>`), `TOK_REDIR_APPEND` (`>>`), `TOK_HEREDOC` (`<<`)
  - 서브셸 & 종료: `TOK_LPAREN` (`(`), `TOK_RPAREN` (`)`), `TOK_EOF`

---

## 2. EBNF 문법 & 우선순위

재귀 하향 파서(`include/parser.h`, `src/parser/`)는 아래 EBNF 문법을 위에서 아래로 호출하여 낮은 우선순위 연산자가 트리 상단, 높은 우선순위 연산자가 하위 노드에 위치하도록 조립합니다.

```ebnf
complete_command ::= and_or_list TOK_EOF
and_or_list      ::= pipeline ( ( "&&" | "||" ) pipeline )*
pipeline         ::= command ( "|" command )*
command          ::= subshell_command | simple_command
subshell_command ::= "(" and_or_list ")" redirection*
simple_command   ::= ( TOK_WORD | redirection )+
redirection      ::= ( "<" | ">" | ">>" | "<<" ) TOK_WORD
```

| 우선순위 | 연산자 | AST 노드 (`t_node_type`) | 결합성 |
| :---: | :--- | :--- | :--- |
| **1 (최상위)** | `( ... )` | `NODE_SUBSHELL` | 괄호 내부 `and_or_list` 우선 평가 + 서브셸 외부 리다이렉션 첨부 |
| **2** | `<`, `>`, `>>`, `<<` | `t_redir` 연결 리스트 | 명령/서브셸 노드에 좌->우 순서로 연결 |
| **3** | `&#124;` | `NODE_PIPE` | 왼쪽에서 오른쪽으로 결합 |
| **4 (최하위)** | `&&`, `&#124;&#124;` | `NODE_AND`, `NODE_OR` | 동등 우선순위, 왼쪽에서 오른쪽으로 평가 (`parse_and_or`) |

---

## 3. 구문 오류 및 메모리 안전성

- **구문 오류 전파**: 파이프 양쪽 누락(`| a`, `a |`), 빈 괄호 `()`, 리다이렉션 대상 누락, 단일 `&` 또는 `&&&` 입력 시 `parser_syntax_error()`가 부분 생성된 AST와 함께 `err_code = 2`를 반환하고 즉시 메모리를 정리합니다.
- **DRY 통합 (`parse_single_redir`)**: `simple_command`와 `subshell_command` 후행 리다이렉션 파싱을 `parse_single_redir()` 하나로 통합해 중복과 누수 경로를 제거했습니다.

---

*상세 설계 원문*: [01_parser_and_ast.md](https://github.com/42GS/minishell-wiki/blob/main/wiki/architecture/01_parser_and_ast.md) · [Compiler Theory & CFG Deep Dive](https://github.com/42GS/minishell-wiki/blob/main/wiki/concepts/deep_dive_lexer_parser_ast.md)
