# 결과 보고서: [TASK-004] v2 셋업 키트·의사결정 로그 검토 및 Codex 도구 설치·인벤토리

> **작성 규칙:** 이 템플릿의 6개 섹션(§1~§6)과 최하단 완료 마커를 모두 유지하세요. 해당 사항이 없어도 삭제하지 말고 `해당 없음`으로 기재합니다.
> **통일 상태 사전:** 전체 결과 상태(`완료` / `부분완료` / `차단됨`), 개별 REQ 상태(`완료` / `부분완료` / `미완료`).

- **작업 ID:** `TASK-004`
- **참조 지시서 버전:** `v1`
- **담당 AI:** `codex`
- **수행 완료 시각:** 2026-12-10 02:30 (KST)
- **전체 결과 상태:** `완료`
- **원본 지시서 경로:** `_ai_hub/codex/tasks/TASK-004.md`
- **보완 대상 이전 보고서:** `해당 없음`

---

## 1. 핵심 요약

- v2 문서에서 전역 설치 예외, 완료 마커 검사, B안 재개 조건, Git 증빙의 보완점을 확인했습니다.
- Superpowers 7.0.1을 사용자 전역에 설치했습니다. CLI가 설치·활성 상태를 반환했고 스킬 파일 15개를 확인했습니다.
- Playwright MCP 0.0.86을 전역 설정에 등록했습니다. 등록 명령으로 서버를 실행해 도구 25개와 헤드리스 탐색을 확인했습니다.
- CLI 설치 플러그인 23개, 사용자·번들 스킬 456개, 전역 MCP 5개와 확인 가능한 번들·관리형 서버를 정리했습니다.

---

## 2. 요구사항별 완료 체크리스트 (누락 검증용)

> 지시서의 모든 `REQ-N` 개수만큼 행을 생성하고, `수행 근거 / 결과 위치`에는 반드시 `§번호` 또는 `파일경로:줄번호`를 포함하세요.

| 요구사항 ID | 요구사항 요약 | 상태 (`완료`/`부분완료`/`미완료`) | 수행 근거 / 결과 위치 (`§번호` 또는 `파일:줄`) |
| :--- | :--- | :--- | :--- |
| `REQ-1` | v2 셋업 키트와 의사결정 로그 검토 | 완료 | §4-1. 문서 일관성, 운영 엣지케이스, 결정 로그 보완점 |
| `REQ-2` | Superpowers 설치 및 인식 검증 | 완료 | §4-2, §5. 전역 설치 경로, CLI 상태와 스킬 파일 15개 |
| `REQ-3` | Playwright MCP 전역 등록 및 실행 | 완료 | §4-3, §5. 전역 등록 확인과 실제 MCP 연결·브라우저 검증 |
| `REQ-4` | 전역 인벤토리와 역할 확장 제안 | 완료 | §4-4. 설치·노출 상태를 포함한 표와 업무 유형 4건 |

- **REQ 개수 자기검증:** `지시서 REQ 수: 4 / 보고 REQ 수: 4`

---

## 3. 변경 파일 목록 및 범위 준수 증빙

| 상태 (`생성`/`수정`/`삭제`) | 상대 경로 | 관련 REQ | 변경 요약 |
| :--- | :--- | :--- | :--- |
| 생성 | `_ai_hub/codex/reports/TASK-004_report.md` | 전체 | 프로젝트 내부 결과 보고서 |
| 생성 | `~/.codex/plugins/cache/openai-curated-remote/superpowers/7.0.1/` | `REQ-2` | 공식 마켓플레이스에서 플러그인 설치. CLI에서 설치·활성 확인 |
| 수정 | `~/.codex/config.toml` | `REQ-3` | 전역 `playwright` MCP 등록 |
| 생성 | `~/.codex/playwright-mcp/npm-cache/` | `REQ-3` | Playwright MCP 패키지 사용자 캐시 |

- **수정 허용 범위 준수 여부:** `준수`
- **범위 준수 확인 근거:** 프로젝트 루트에서 착수 시 `git --no-optional-locks status --short` 출력은 비어 있었으며, 기준 HEAD는 `7b514fad7e501d8d336bc8206e7340e19eb7af25`였습니다. 저장 직후 Git 상태에 `?? _ai_hub/codex/reports/TASK-004_report.md`와 병렬 작업의 `?? _ai_hub/claude/reports/TASK-003_report.md`가 표시됐습니다. 병렬 보고서는 Git 상태 출력의 경로만 확인했습니다. 읽기 전용 문서 8개와 원본 지시서 1개의 SHA-256을 전후 대조했습니다. 사용자 전역 경로는 프로젝트 Git 범위 밖이므로 설치 출력과 설정 항목으로 별도 확인했습니다.

---

## 4. 상세 수행 내용 / 산출물 본문

### 4-1. REQ-1 · v2 셋업 키트 검토

| 영역 | 발견 사항과 실제 영향 | 보완 제안 |
| :--- | :--- | :--- |
| 문서 일관성 · 설치 예외 | `GPT.md` §3.2는 명시된 사용자 홈 설치를 허용하지만 §3.3은 병렬 패키지 설치를 포괄 금지합니다. `GEMINI.md` §1과 `AI_DISPATCH_POLICY.md` §5도 패키지 설치를 단독 배정 대상으로 둡니다. `TASK-004.md` §2의 Codex 전역 설치 예외와 기본 규칙의 관계를 공통 문서에 명시할 필요가 있습니다. | 프로젝트 의존성 변경은 단독 배정하고, 사용자 전역 설치는 지시서에 대상·호스트·경로가 지정됐을 때 허용한다고 명시합니다. 같은 사용자 설정 파일의 동시 쓰기는 직렬화합니다. |
| 문서 일관성 · 업무 배분 | `AI_DISPATCH_POLICY.md` 서두와 `AI_CAPABILITIES.md` §3은 예정 상태인데, 업무 분배 표 §3의 열 제목은 “보유”입니다. 신규 PC에서 준비되지 않은 도구에 업무를 배정할 수 있습니다. | 역량표에 호스트, 버전, 설치·활성·실행 검증, 검증 시각을 기록하고, 배정 표는 역량표의 상태를 참조합니다. |
| B안 · 재개 | `GPT.md` §4와 `GEMINI.md` §§1–2, `task_template.md` §5는 중계 주체와 흐름이 일치합니다. `report_template.md` §6에는 질문 공간이 있지만 질문별 REQ, 답변에 의존하는 후속 작업, 처리 기한은 구조화돼 있지 않습니다. | 질문에 REQ ID, 선택지와 영향, 중단된 후속 단계, 답변 책임자와 재개 조건을 붙입니다. 승인 대기·사용자 결정·환경 차단은 서로 다른 재개 조건으로 기록합니다. |
| 완료 마커 | `GPT.md` §§0·2와 `DECISION_LOG.md` §2 DEC-06은 마커 존재로 설명하고, `GEMINI.md` §2와 `report_template.md` 머리말·말미는 파일 최하단을 요구합니다. 본문에 인용한 마커만 있어도 탐색 단계에서 종료로 처리될 수 있습니다. 마커가 없는 기존 보고서와 동일 ID 동시 실행은 별도 문제가 됩니다. | 작업 ID가 같은 마커를 마지막 비어 있지 않은 줄에서만 인정합니다. 마커는 보고서 저장 완료를 뜻하고 검수 상태는 별도로 둡니다. 이전 형식 전환은 Gemini 소유로 명시하고, 여러 실행자가 있으면 같은 ID의 동시 착수를 막습니다. |
| Git 증빙 | `GPT.md` §5, `report_template.md` §3은 `git status --short`를 요구하며 `GEMINI.md` §2는 `git diff` 대조도 요구합니다. 병렬 실행 때 전체 상태에는 상대 작업도 표시되고, 기본 diff는 새 비추적 파일의 내용을 보여주지 않습니다. 무시 대상 생성물도 기본 상태 목록 밖에 있을 수 있습니다. | 시작 HEAD·시작 상태와 종료 상태를 함께 기록합니다. 허용 경로의 변경 및 비추적 파일을 명시하고, 금지 경로는 필요한 해시를 비교합니다. 공용 저장소 전체 상태를 개별 작업의 변경 주체 증빙으로 단독 사용하지 않습니다. |
| 의사결정 로그 | `DECISION_LOG.md` §2 DEC-08은 Git 초기화 책임, DEC-09는 v2 요소, DEC-10·11은 플러그인 배정과 이식성을 기록합니다. 다만 초기 커밋을 누가 완료 확인하는지, 마커 전환을 누가 승인하는지, 설치와 실행 확인을 어떻게 구분하는지, 버전과 전역 설치 예외를 어떻게 관리하는지는 정해져 있지 않습니다. | Gemini가 해당 정책의 책임자, 적용 대상, 문서 반영 위치와 발효 조건을 새 결정으로 남깁니다. `task_template.md` §2에 프로젝트 쓰기·전역 쓰기의 경계를 별도 필드로 만들고, `report_template.md` §5에 실행 도구 버전과 검증 근거를 지정할 수 있습니다. |

### 4-2. REQ-2 · Superpowers 설치 및 인식

- `codex plugin add superpowers@openai-curated-remote`의 종료 코드는 `0`이며, 출력은 ``Added plugin `superpowers` from marketplace `openai-curated-remote`.``입니다.
- 설치 디렉터리는 `C:/Users/user/.codex/plugins/cache/openai-curated-remote/superpowers/7.0.1`입니다. `codex plugin list --json`의 해당 항목은 `installed: true`, `enabled: true`입니다.
- `Get-ChildItem -Filter SKILL.md -Recurse -File`로 `skills/` 아래 15개를 확인했습니다. `brainstorming`, `diagnosing-superpowers`, `dispatching-parallel-agents`, `executing-plans`, `finishing-a-development-branch`, `receiving-code-review`, `requesting-code-review`, `subagent-driven-development`, `systematic-debugging`, `test-driven-development`, `using-git-worktrees`, `using-superpowers`, `verification-before-completion`, `writing-plans`, `writing-skills`.
- 인식 증빙은 설치 후 CLI 카탈로그와 실제 파일입니다. 설치 전에 열린 이 채팅에서 새 스킬을 호출하는 검증은 수행하지 않았습니다. [Superpowers 공식 Codex 설치 안내](https://github.com/obra/superpowers#codex-app)

### 4-3. REQ-3 · Playwright MCP 전역 등록 및 실행

- 사용자 전역 npm 캐시를 Codex 경로 하위로 지정해 `npx.cmd --cache 'C:\Users\user\.codex\playwright-mcp\npm-cache' --yes '@playwright/mcp@latest' --version`을 실행했습니다. 종료 코드 `0`, 출력 `Version 0.0.86`을 확인했습니다.
- `codex mcp add playwright -- npx.cmd --cache 'C:\Users\user\.codex\playwright-mcp\npm-cache' --yes '@playwright/mcp@0.0.86' --headless --isolated`로 방금 확인한 버전을 고정했습니다. 등록 명령과 `codex mcp list`는 종료 코드 `0`이었고, `Added global MCP server 'playwright'.` 및 `playwright … enabled`를 확인했습니다.
- 사용자 `config.toml`에서 등록된 명령과 인자만 읽어 로컬 표준 입출력 MCP 클라이언트로 그대로 실행했습니다. 초기화 응답의 서버 이름은 `Playwright`, 서버 자체 보고 버전은 `1.66.0-alpha-2026-11-18`이었습니다. `tools/list`에서 25개 도구를 확인했고 `browser_navigate`로 `about:blank`를 열어 결과를 검사했습니다. 단일 탐색 검증 통과, 검증 스크립트 종료 코드 `0`입니다. [Microsoft Playwright MCP 설정 안내](https://github.com/microsoft/playwright-mcp) · [OpenAI Codex MCP 설정](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

### 4-4. REQ-4 · Codex 인벤토리 및 역할 확장

전역 CLI 설치 상태, 사용자 스킬 파일과 설치 캐시, 플러그인 MCP 선언, 이 채팅에 노출된 관리형 기능을 대조했습니다. 스킬 456개는 패키지별 이름 중복을 제거한 확인 건수입니다. ECC는 Codex 스킬 경로와 이관 명령 경로를 집계했습니다. 캐시에 있는 스킬 파일의 확인 상태는 채팅별 로딩·호출 검증 상태와 구분됩니다. 관리형 도구의 노출은 외부 계정 연결과 작업 권한을 보장하지 않습니다.

#### 설치 플러그인 23개

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 플러그인 | `documents@openai-primary-runtime` | `~/.codex/plugins/cache/openai-primary-runtime/documents/26.1123.11515` · CLI 설치·활성 확인 | 문서 작성·편집 |
| 플러그인 | `pdf@openai-primary-runtime` | `~/.codex/plugins/cache/openai-primary-runtime/pdf/26.1123.11515` · CLI 설치·활성 확인 | PDF 제작·검토 |
| 플러그인 | `spreadsheets@openai-primary-runtime` | `~/.codex/plugins/cache/openai-primary-runtime/spreadsheets/26.1123.11515` · CLI 설치·활성 확인 | 스프레드시트 작성·분석 |
| 플러그인 | `presentations@openai-primary-runtime` | `~/.codex/plugins/cache/openai-primary-runtime/presentations/26.1123.11515` · CLI 설치·활성 확인 | 프레젠테이션 작성·편집 |
| 플러그인 | `template-creator@openai-primary-runtime` | `~/.codex/plugins/cache/openai-primary-runtime/template-creator/26.1123.11515` · CLI 설치·활성 확인 | 재사용 템플릿 제작 |
| 플러그인 | `codex-app-tools@openai-bundled` | `~/.codex/plugins/cache/openai-bundled/codex-app-tools/26.1201.41126` · CLI 설치·활성 확인 | Codex 데스크톱 작업 관리 |
| 플러그인 | `browser@openai-bundled` | `~/.codex/plugins/cache/openai-bundled/browser/26.1201.41126` · CLI 설치·활성 확인 | 브라우저 탭 제어 |
| 플러그인 | `unified-computer-use@openai-bundled` | `~/.codex/plugins/cache/openai-bundled/unified-computer-use/26.1201.41126` · CLI 설치·활성 확인 | 브라우저·앱 UI 조작 |
| 플러그인 | `computer-use@openai-bundled` | `~/.codex/plugins/cache/openai-bundled/computer-use/26.1201.41126` · CLI 설치·활성 확인 | 컴퓨터 UI 자동화 |
| 플러그인 | `visualize@openai-bundled` | `~/.codex/plugins/cache/openai-bundled/visualize/1.0.130` · CLI 설치·활성 확인 | 대화형 시각화 |
| 플러그인 | `cli-anything@cli-anything` | CLI 설치·활성 확인 | 응용 프로그램용 CLI 활용 |
| 플러그인 | `ecc@ecc` | `~/.codex/plugins/cache/ecc/ecc/2.2.3` · CLI 설치·활성 확인 | 개발·검증 워크플로와 스킬 |
| 플러그인 | `codex@openai-codex` | CLI 설치·활성 확인 | Codex 런타임·결과 처리 |
| 플러그인 | `gmail@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/gmail/0.1.10` · CLI 설치·활성 확인 | Gmail 조회·허용된 작업 |
| 플러그인 | `google-drive@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/google-drive/0.1.28` · CLI 설치·활성 확인 | Drive 파일·문서 조회와 편집 |
| 플러그인 | `github@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/github/0.1.13-77c10e110b37` · CLI 설치·활성 확인 | 저장소·이슈·PR 협업 |
| 플러그인 | `superpowers@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/superpowers/7.0.1` · CLI 설치·활성 확인 | 계획, TDD, 디버깅과 완료 검증 |
| 플러그인 | `openai-templates@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/openai-templates/0.1.1` · CLI 설치·활성 확인 | 작업별 재사용 템플릿 |
| 플러그인 | `pages@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/pages/0.1.47` · CLI 설치·활성 확인 | 공유 문서·페이지 작성 |
| 플러그인 | `sites@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/sites/1.1.7` · CLI 설치·활성 확인 | 사이트 제작·관리 |
| 플러그인 | `plugin-management@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/plugin-management/0.1.2-proactive.1` · CLI 설치·활성 확인 | ChatGPT 플러그인 검색·관리 |
| 플러그인 | `work-pets@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/work-pets/0.1.6` · CLI 설치·활성 확인 | 채팅 반려동물 관리 |
| 플러그인 | `visualize@openai-curated-remote` | `~/.codex/plugins/cache/openai-curated-remote/visualize/1.0.131` · CLI 설치·활성 확인 | 대화형 시각화 |

#### MCP 서버와 관리형 앱

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| MCP 서버 | `node_repl` | 전역 등록·현재 채팅 제공 | 지속형 Node.js 실행 |
| MCP 서버 | `tinkercad-circuits` | 전역 등록·현재 채팅 제공 | 회로 설계·시뮬레이션 작업 |
| MCP 서버 | `fusion360` | 전역 등록·현재 채팅 제공 | Fusion 도면·모델 작업 |
| MCP 서버 | `headroom` | 전역 등록·현재 채팅 제공 | 대용량 텍스트 압축·복원 |
| MCP 서버 | `playwright` | 전역 등록·정상 실행 검증 · ~/.codex/config.toml | 헤드리스 페이지 탐색·UI 검증 |
| MCP 서버 | `chrome-devtools` | ECC 번들 선언·현재 채팅 제공 | Chrome DOM·콘솔·네트워크 검사 |
| MCP 서버 | `codex_app` | Codex App Tools 번들 선언·현재 채팅 제공 | 채팅과 프로젝트 관리 |
| MCP 서버 | `cua_repl` | Unified Computer Use 번들 선언·현재 채팅 제공 | 브라우저와 앱의 UI 조작 |
| MCP 서버 | `artifact_session` | 현재 채팅 관리형 서버 | 스프레드시트·슬라이드 캔버스 편집 |
| MCP 서버 | `codex_apps` | 현재 채팅 관리형 서버 | 연결 앱·관리 서비스 호출 |
| 관리형 연결 | `automations` | codex_apps · 현재 채팅에 기능 노출 | 예약 작업 관리 |
| 관리형 연결 | `chatgpt_space` | codex_apps · 현재 채팅에 기능 노출 | 공유 공간·문서 작업 |
| 관리형 연결 | `codex_document_control` | codex_apps · 현재 채팅에 기능 노출 | 연결된 문서 세션 조작 |
| 관리형 연결 | `github` | codex_apps · 현재 채팅에 기능 노출 | GitHub 자료 및 협업 |
| 관리형 연결 | `gmail` | codex_apps · 현재 채팅에 기능 노출 | Gmail 조회·승인된 변경 |
| 관리형 연결 | `google_drive` | codex_apps · 현재 채팅에 기능 노출 | Drive 파일 검색·편집 |
| 관리형 연결 | `hotline` | codex_apps · 현재 채팅에 기능 노출 | 지역 상담 연락처 조회 |
| 관리형 연결 | `pets` | codex_apps · 현재 채팅에 기능 노출 | 채팅 반려동물 관리 |
| 관리형 연결 | `plugin_management` | codex_apps · 현재 채팅에 기능 노출 | 연결 플러그인 검색·관리 |
| 관리형 연결 | `safety_settings` | codex_apps · 현재 채팅에 기능 노출 | 계정 안전 설정 |
| 관리형 연결 | `sites` | codex_apps · 현재 채팅에 기능 노출 | 사이트 작성·관리 |

#### 업무 배정과 병렬 실행

| 도구 | 구체적 배정 | 동시 실행 시 주의사항 |
| :--- | :--- | :--- |
| Superpowers `systematic-debugging` | 오류 재현 입력을 고정하고 발생 구간을 좁힌 다음, 수정 전후 로그와 영향 경로를 보고합니다. | 공용 로그·테스트 DB를 직접 초기화하지 않고 재현 데이터를 격리합니다. |
| Superpowers `test-driven-development` | 독립 모듈에 실패를 재현하는 테스트를 추가하고, 수정 후 대상 회귀 검증을 수행합니다. | 테스트 파일과 픽스처의 소유권을 지시서에 지정합니다. 워크트리·위임은 승인된 작업에서만 사용합니다. |
| Playwright MCP `browser_navigate` 및 페이지 스냅샷 | 스테이징에서 정해진 가입·폼 제출 등 사용자 흐름을 확인하고, 실패 단계와 콘솔 오류를 기록합니다. | 실행별 프로필·포트·테스트 계정을 분리합니다. 테스트 데이터 생성이 허용된 환경에서만 상태 변경 흐름을 실행합니다. |
| Chrome DevTools MCP | 화면 렌더링 문제를 재현하고 DOM·콘솔·네트워크 관찰 결과를 Claude Code의 수정 결과와 대조합니다. | 상대 작업의 브라우저 탭·프로필을 공유하지 않고, 네트워크 결과의 인증 정보는 증빙에서 제외합니다. |

#### 스킬 상세 목록

각 그룹 제목은 설치 경로입니다. 행의 파일은 해당 경로 기준입니다. 핵심 기능은 스킬의 이름과 메타데이터를 바탕으로 한국어로 요약했습니다.

#### 1. `~/.agents/skills` (18개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `artifact-emulator` | `.trash/1796461232034-30560-cef8782430c836299e1f2ec61e6ae509-ipqOeQ/artifact-emulator/SKILL.md` · 사용자 스킬 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `built-in-browser` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/built-in-browser/SKILL.md` · 사용자 스킬 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `chrome-browser` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/chrome-browser/SKILL.md` · 사용자 스킬 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `computer-use` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/computer-use/SKILL.md` · 사용자 스킬 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `deep-research` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/deep-research/SKILL.md` · 사용자 스킬 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `doc-coauthoring` | `doc-coauthoring/SKILL.md` · 사용자 스킬 파일 확인 | 문서 작성·검토 |
| 스킬 | `docs` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/docs/SKILL.md` · 사용자 스킬 파일 확인 | 문서 작성·검토 |
| 스킬 | `docx` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/docx/SKILL.md` · 사용자 스킬 파일 확인 | 문서 작성·검토 |
| 스킬 | `embedded-systems` | `embedded-systems/SKILL.md` · 사용자 스킬 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `google-workspace` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/google-workspace/SKILL.md` · 사용자 스킬 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `import-memory` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/import-memory/SKILL.md` · 사용자 스킬 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `morning` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/morning/SKILL.md` · 사용자 스킬 파일 확인 | morning 관련 작업 지침 |
| 스킬 | `pdf` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/pdf/SKILL.md` · 사용자 스킬 파일 확인 | PDF 작성·검토 |
| 스킬 | `pptx` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/pptx/SKILL.md` · 사용자 스킬 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `skill-creator` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/skill-creator/SKILL.md` · 사용자 스킬 파일 확인 | 재사용 스킬 작성·검증 |
| 스킬 | `systematic-debugging` | `systematic-debugging/SKILL.md` · 사용자 스킬 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `tinkercad-circuits` | `tinkercad-circuits/SKILL.md` · 사용자 스킬 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `xlsx` | `synced/d63029aa-852e-4a0b-b08e-82e744494f46_67dea8c8-5407-4dea-ac0e-4837a90d8af4/xlsx/SKILL.md` · 사용자 스킬 파일 확인 | 표 데이터 작성·분석 |

#### 2. `~/.codex/plugins/cache/ecc/ecc/2.2.3` (365개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `accessibility` | `skills/accessibility/SKILL.md` · 번들 파일 확인 | 접근성 기준 점검 |
| 스킬 | `agent-architecture-audit` | `skills/agent-architecture-audit/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `agent-eval` | `skills/agent-eval/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `agent-harness-construction` | `skills/agent-harness-construction/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `agent-introspection-debugging` | `skills/agent-introspection-debugging/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `agent-payment-x402` | `skills/agent-payment-x402/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `agent-runtime-gateway-smoke-test` | `skills/agent-runtime-gateway-smoke-test/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `agent-security-hardening` | `skills/agent-security-hardening/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `agent-self-evaluation` | `skills/agent-self-evaluation/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `agent-sort` | `skills/agent-sort/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `agentic-engineering` | `skills/agentic-engineering/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `agentic-os` | `skills/agentic-os/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `ai-first-engineering` | `skills/ai-first-engineering/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `ai-regression-testing` | `skills/ai-regression-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `android-clean-architecture` | `skills/android-clean-architecture/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `angular-developer` | `skills/angular-developer/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `api-connector-builder` | `skills/api-connector-builder/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `api-design` | `skills/api-design/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `architecture-decision-records` | `skills/architecture-decision-records/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `article-writing` | `skills/article-writing/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `automation-audit-ops` | `skills/automation-audit-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `autonomous-agent-harness` | `skills/autonomous-agent-harness/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `autonomous-loops` | `skills/autonomous-loops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `backend-patterns` | `skills/backend-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `benchmark` | `skills/benchmark/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `benchmark-methodology` | `skills/benchmark-methodology/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `benchmark-optimization-loop` | `skills/benchmark-optimization-loop/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `bengali-nlp` | `skills/bengali-nlp/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `blender-motion-state-inspection` | `skills/blender-motion-state-inspection/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `blueprint` | `skills/blueprint/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `brand-discovery` | `skills/brand-discovery/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `brand-voice` | `skills/brand-voice/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `brownfield-retrospective` | `skills/brownfield-retrospective/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `browser-qa` | `skills/browser-qa/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `bun-runtime` | `skills/bun-runtime/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `canary-watch` | `skills/canary-watch/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `carrier-relationship-management` | `skills/carrier-relationship-management/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `change-impact` | `skills/change-impact/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `cisco-ios-patterns` | `skills/cisco-ios-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `ck` | `skills/ck/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `click-path-audit` | `skills/click-path-audit/SKILL.md` · 번들 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `clickhouse-io` | `skills/clickhouse-io/SKILL.md` · 번들 파일 확인 | 데이터 모델·저장소 작업 |
| 스킬 | `code-tour` | `skills/code-tour/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `codebase-onboarding` | `skills/codebase-onboarding/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `codehealth-mcp` | `skills/codehealth-mcp/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `coding-standards` | `skills/coding-standards/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `competitive-platform-analysis` | `skills/competitive-platform-analysis/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `competitive-report-structure` | `skills/competitive-report-structure/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `compose-multiplatform-patterns` | `skills/compose-multiplatform-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `config-gc` | `skills/config-gc/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `config-health` | `skills/config-health/SKILL.md` · 번들 파일 확인 | 업무 분야별 데이터와 절차 지원 |
| 스킬 | `configure-ecc` | `skills/configure-ecc/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `connections-optimizer` | `skills/connections-optimizer/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `content-engine` | `skills/content-engine/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `content-hash-cache-pattern` | `skills/content-hash-cache-pattern/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `context-and-decisions` | `skills/context-and-decisions/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `context-budget` | `skills/context-budget/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `continuous-agent-loop` | `skills/continuous-agent-loop/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `continuous-learning` | `skills/continuous-learning/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `continuous-learning-v2` | `skills/continuous-learning-v2/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `contract-first` | `skills/contract-first/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `conventional-commit-review` | `skills/conventional-commit-review/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `cost-aware-llm-pipeline` | `skills/cost-aware-llm-pipeline/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `cost-tracking` | `skills/cost-tracking/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `council` | `skills/council/SKILL.md` · 번들 파일 확인 | 업무 분야별 데이터와 절차 지원 |
| 스킬 | `council-multi-model` | `skills/council-multi-model/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `counterparty-channel-discipline` | `skills/counterparty-channel-discipline/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `cpp-coding-standards` | `skills/cpp-coding-standards/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `cpp-testing` | `skills/cpp-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `crosspost` | `skills/crosspost/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `csharp-testing` | `skills/csharp-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `customer-billing-ops` | `skills/customer-billing-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `customs-trade-compliance` | `skills/customs-trade-compliance/SKILL.md` · 번들 파일 확인 | 업무 분야별 데이터와 절차 지원 |
| 스킬 | `dart-flutter-patterns` | `skills/dart-flutter-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `dashboard-builder` | `skills/dashboard-builder/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `data-scraper-agent` | `skills/data-scraper-agent/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `data-throughput-accelerator` | `skills/data-throughput-accelerator/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `database-migrations` | `skills/database-migrations/SKILL.md` · 번들 파일 확인 | 데이터 모델·저장소 작업 |
| 스킬 | `deep-research` | `skills/deep-research/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `deepseek-harness-setup` | `skills/deepseek-harness-setup/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `defi-amm-security` | `skills/defi-amm-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `delivery-gate` | `skills/delivery-gate/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `deployment-patterns` | `skills/deployment-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `design-system` | `skills/design-system/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `dev-team` | `skills/dev-team/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `devfleet` | `skills/devfleet/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `django-celery` | `skills/django-celery/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `django-patterns` | `skills/django-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `django-security` | `skills/django-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `django-tdd` | `skills/django-tdd/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `django-verification` | `skills/django-verification/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `dmux-workflows` | `skills/dmux-workflows/SKILL.md` · 번들 파일 확인 | Git 워크트리 기반 작업 격리 |
| 스킬 | `docker-patterns` | `skills/docker-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `docs-governance` | `skills/docs-governance/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `documentation-lookup` | `skills/documentation-lookup/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `dotnet-patterns` | `skills/dotnet-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `dynamic-workflow-mode` | `skills/dynamic-workflow-mode/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `e2e-testing` | `skills/e2e-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `ecc-contribution-review` | `skills/ecc-contribution-review/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `ecc-guide` | `skills/ecc-guide/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `ecc-recipes` | `skills/ecc-recipes/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `ecc-tools-cost-audit` | `skills/ecc-tools-cost-audit/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `email-ops` | `skills/email-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `energy-procurement` | `skills/energy-procurement/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `enterprise-agent-ops` | `skills/enterprise-agent-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `error-handling` | `skills/error-handling/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `esign-field-placement` | `skills/esign-field-placement/SKILL.md` · 번들 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `eval-harness` | `skills/eval-harness/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `evm-token-decimals` | `skills/evm-token-decimals/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `exa-search` | `skills/exa-search/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `fal-ai-media` | `skills/fal-ai-media/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `fastapi-patterns` | `skills/fastapi-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `finance-billing-ops` | `skills/finance-billing-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `flox-environments` | `skills/flox-environments/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `flutter-dart-code-review` | `skills/flutter-dart-code-review/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `foundation-models-on-device` | `skills/foundation-models-on-device/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `frontend-a11y` | `skills/frontend-a11y/SKILL.md` · 번들 파일 확인 | 접근성 기준 점검 |
| 스킬 | `frontend-design-direction` | `skills/frontend-design-direction/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `frontend-patterns` | `skills/frontend-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `frontend-slides` | `skills/frontend-slides/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `fsharp-testing` | `skills/fsharp-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `gan-style-harness` | `skills/gan-style-harness/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `gateguard` | `skills/gateguard/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `generating-python-installer` | `skills/generating-python-installer/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `git-workflow` | `skills/git-workflow/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `github-ops` | `skills/github-ops/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `godot-patterns` | `skills/godot-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `godot-testing` | `skills/godot-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `golang-patterns` | `skills/golang-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `golang-testing` | `skills/golang-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `google-workspace-ops` | `skills/google-workspace-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `growth-log` | `skills/growth-log/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `healthcare-cdss-patterns` | `skills/healthcare-cdss-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `healthcare-emr-patterns` | `skills/healthcare-emr-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `healthcare-eval-harness` | `skills/healthcare-eval-harness/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `healthcare-phi-compliance` | `skills/healthcare-phi-compliance/SKILL.md` · 번들 파일 확인 | 업무 분야별 데이터와 절차 지원 |
| 스킬 | `hermes-imports` | `skills/hermes-imports/SKILL.md` · 번들 파일 확인 | hermes-imports 관련 작업 지침 |
| 스킬 | `hexagonal-architecture` | `skills/hexagonal-architecture/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `hipaa-compliance` | `skills/hipaa-compliance/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `homelab-network-readiness` | `skills/homelab-network-readiness/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `homelab-network-setup` | `skills/homelab-network-setup/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `homelab-pihole-dns` | `skills/homelab-pihole-dns/SKILL.md` · 번들 파일 확인 | homelab-pihole-dns 관련 작업 지침 |
| 스킬 | `homelab-vlan-segmentation` | `skills/homelab-vlan-segmentation/SKILL.md` · 번들 파일 확인 | homelab-vlan-segmentation 관련 작업 지침 |
| 스킬 | `homelab-wireguard-vpn` | `skills/homelab-wireguard-vpn/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `hookify-rules` | `skills/hookify-rules/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `i18n-sync` | `skills/i18n-sync/SKILL.md` · 번들 파일 확인 | i18n-sync 관련 작업 지침 |
| 스킬 | `inherit-legacy-style` | `skills/inherit-legacy-style/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `intent-driven-development` | `skills/intent-driven-development/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `inventory-demand-planning` | `skills/inventory-demand-planning/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `investor-materials` | `skills/investor-materials/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `investor-outreach` | `skills/investor-outreach/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `ios-icon-gen` | `skills/ios-icon-gen/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `issue-review` | `skills/issue-review/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `iterative-retrieval` | `skills/iterative-retrieval/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `ito-baskets` | `skills/ito-baskets/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `ito-compute` | `skills/ito-compute/SKILL.md` · 번들 파일 확인 | ito-compute 관련 작업 지침 |
| 스킬 | `ito-inference` | `skills/ito-inference/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `ito-training` | `skills/ito-training/SKILL.md` · 번들 파일 확인 | ito-training 관련 작업 지침 |
| 스킬 | `java-coding-standards` | `skills/java-coding-standards/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `jira-integration` | `skills/jira-integration/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `jpa-patterns` | `skills/jpa-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `knowledge-ops` | `skills/knowledge-ops/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `kotlin-coroutines-flows` | `skills/kotlin-coroutines-flows/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `kotlin-exposed-patterns` | `skills/kotlin-exposed-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `kotlin-ktor-patterns` | `skills/kotlin-ktor-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `kotlin-patterns` | `skills/kotlin-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `kotlin-testing` | `skills/kotlin-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `kubernetes-patterns` | `skills/kubernetes-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `laravel-patterns` | `skills/laravel-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `laravel-plugin-discovery` | `skills/laravel-plugin-discovery/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `laravel-security` | `skills/laravel-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `laravel-tdd` | `skills/laravel-tdd/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `laravel-verification` | `skills/laravel-verification/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `latency-critical-systems` | `skills/latency-critical-systems/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `lead-intelligence` | `skills/lead-intelligence/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `leanrea` | `skills/leanrea/SKILL.md` · 번들 파일 확인 | 데이터 모델·저장소 작업 |
| 스킬 | `liquid-glass-design` | `skills/liquid-glass-design/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `living-docs-governance` | `skills/living-docs-governance/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `llm-trading-agent-security` | `skills/llm-trading-agent-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `logistics-exception-management` | `skills/logistics-exception-management/SKILL.md` · 번들 파일 확인 | logistics-exception-management 관련 작업 지침 |
| 스킬 | `loop-design-check` | `skills/loop-design-check/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `mailtrap-email-integration` | `skills/mailtrap-email-integration/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `make-interfaces-feel-better` | `skills/make-interfaces-feel-better/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `manim-video` | `skills/manim-video/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `market-research` | `skills/market-research/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `marketing-campaign` | `skills/marketing-campaign/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `master-agreement-generator` | `skills/master-agreement-generator/SKILL.md` · 번들 파일 확인 | 업무 분야별 데이터와 절차 지원 |
| 스킬 | `mcp-dependency-review` | `skills/mcp-dependency-review/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `mcp-server-patterns` | `skills/mcp-server-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `messages-ops` | `skills/messages-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `ml-adoption-playbook` | `skills/ml-adoption-playbook/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `mle-workflow` | `skills/mle-workflow/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `module-governance` | `skills/module-governance/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `module-regression` | `skills/module-regression/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `motion-advanced` | `skills/motion-advanced/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `motion-foundations` | `skills/motion-foundations/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `motion-patterns` | `skills/motion-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `mybatis-patterns` | `skills/mybatis-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `mysql-patterns` | `skills/mysql-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `nanoclaw-repl` | `skills/nanoclaw-repl/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `nasiko-control-plane` | `skills/nasiko-control-plane/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `nestjs-patterns` | `skills/nestjs-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `netmiko-ssh-automation` | `skills/netmiko-ssh-automation/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `network-bgp-diagnostics` | `skills/network-bgp-diagnostics/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `network-config-validation` | `skills/network-config-validation/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `network-interface-health` | `skills/network-interface-health/SKILL.md` · 번들 파일 확인 | 업무 분야별 데이터와 절차 지원 |
| 스킬 | `nextjs-turbopack` | `skills/nextjs-turbopack/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `nodejs-keccak256` | `skills/nodejs-keccak256/SKILL.md` · 번들 파일 확인 | nodejs-keccak256 관련 작업 지침 |
| 스킬 | `nutrient-document-processing` | `skills/nutrient-document-processing/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `nuxt4-patterns` | `skills/nuxt4-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `openclaw-persona-forge` | `skills/openclaw-persona-forge/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `opensource-pipeline` | `skills/opensource-pipeline/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `operator-approval-loop` | `skills/operator-approval-loop/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `orch-add-feature` | `skills/orch-add-feature/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `orch-build-mvp` | `skills/orch-build-mvp/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `orch-change-feature` | `skills/orch-change-feature/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `orch-fix-defect` | `skills/orch-fix-defect/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `orch-pipeline` | `skills/orch-pipeline/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `orch-refine-code` | `skills/orch-refine-code/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `osint-investigation` | `skills/osint-investigation/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `parallel-execution-optimizer` | `skills/parallel-execution-optimizer/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `perl-patterns` | `skills/perl-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `perl-security` | `skills/perl-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `perl-testing` | `skills/perl-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `plan-canvas` | `skills/plan-canvas/SKILL.md` · 번들 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `plan-orchestrate` | `skills/plan-orchestrate/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `plankton-code-quality` | `skills/plankton-code-quality/SKILL.md` · 번들 파일 확인 | plankton-code-quality 관련 작업 지침 |
| 스킬 | `platform-factory` | `skills/platform-factory/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `postgres-patterns` | `skills/postgres-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `prediction-market-oracle-research` | `skills/prediction-market-oracle-research/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `prediction-market-risk-review` | `skills/prediction-market-risk-review/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `prisma-patterns` | `skills/prisma-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `product-capability` | `skills/product-capability/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `product-lens` | `skills/product-lens/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `production-audit` | `skills/production-audit/SKILL.md` · 번들 파일 확인 | production-audit 관련 작업 지침 |
| 스킬 | `production-scheduling` | `skills/production-scheduling/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `project-flow-ops` | `skills/project-flow-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `prompt-caching-strategy` | `skills/prompt-caching-strategy/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `prompt-optimizer` | `skills/prompt-optimizer/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `python-patterns` | `skills/python-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `python-testing` | `skills/python-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `pytorch-patterns` | `skills/pytorch-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `quality-nonconformance` | `skills/quality-nonconformance/SKILL.md` · 번들 파일 확인 | quality-nonconformance 관련 작업 지침 |
| 스킬 | `quarkus-patterns` | `skills/quarkus-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `quarkus-security` | `skills/quarkus-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `quarkus-tdd` | `skills/quarkus-tdd/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `quarkus-verification` | `skills/quarkus-verification/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `rails-patterns` | `skills/rails-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `rails-security` | `skills/rails-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `ralphinho-rfc-pipeline` | `skills/ralphinho-rfc-pipeline/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `react-native-patterns` | `skills/react-native-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `react-patterns` | `skills/react-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `react-performance` | `skills/react-performance/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `react-testing` | `skills/react-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `recsys-pipeline-architect` | `skills/recsys-pipeline-architect/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `recursive-decision-ledger` | `skills/recursive-decision-ledger/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `redis-patterns` | `skills/redis-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `regex-vs-llm-structured-text` | `skills/regex-vs-llm-structured-text/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `remotion-video-creation` | `skills/remotion-video-creation/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `repo-scan` | `skills/repo-scan/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `research-ops` | `skills/research-ops/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `returns-reverse-logistics` | `skills/returns-reverse-logistics/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `roundhouse-x402` | `skills/roundhouse-x402/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `rules-distill` | `skills/rules-distill/SKILL.md` · 번들 파일 확인 | rules-distill 관련 작업 지침 |
| 스킬 | `rust-patterns` | `skills/rust-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `rust-testing` | `skills/rust-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `safety-guard` | `skills/safety-guard/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `santa-method` | `skills/santa-method/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `scientific-db-openalex-database` | `skills/scientific-db-openalex-database/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `scientific-db-pubmed-database` | `skills/scientific-db-pubmed-database/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `scientific-db-uspto-database` | `skills/scientific-db-uspto-database/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `scientific-pkg-gget` | `skills/scientific-pkg-gget/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `scientific-thinking-literature-review` | `skills/scientific-thinking-literature-review/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `scientific-thinking-scholar-evaluation` | `skills/scientific-thinking-scholar-evaluation/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `search-first` | `skills/search-first/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `security-bounty-hunter` | `skills/security-bounty-hunter/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `security-review` | `skills/security-review/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `security-scan` | `skills/security-scan/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `seo` | `skills/seo/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `short-video-distribution` | `skills/short-video-distribution/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `skill-comply` | `skills/skill-comply/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `skill-host-compat` | `skills/skill-host-compat/SKILL.md` · 번들 파일 확인 | skill-host-compat 관련 작업 지침 |
| 스킬 | `skill-scout` | `skills/skill-scout/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `skill-stocktake` | `skills/skill-stocktake/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `social-graph-ranker` | `skills/social-graph-ranker/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `social-publisher` | `skills/social-publisher/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `source-command-auto-update` | `.codex-plugin/migrated-command-skills/source-command-auto-update/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `source-command-build-fix` | `.codex-plugin/migrated-command-skills/source-command-build-fix/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `source-command-cpp-review` | `.codex-plugin/migrated-command-skills/source-command-cpp-review/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `source-command-ecc-guide` | `.codex-plugin/migrated-command-skills/source-command-ecc-guide/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `source-command-epic-claim` | `.codex-plugin/migrated-command-skills/source-command-epic-claim/SKILL.md` · 번들 파일 확인 | source-command-epic-claim 관련 작업 지침 |
| 스킬 | `source-command-epic-decompose` | `.codex-plugin/migrated-command-skills/source-command-epic-decompose/SKILL.md` · 번들 파일 확인 | source-command-epic-decompose 관련 작업 지침 |
| 스킬 | `source-command-epic-publish` | `.codex-plugin/migrated-command-skills/source-command-epic-publish/SKILL.md` · 번들 파일 확인 | source-command-epic-publish 관련 작업 지침 |
| 스킬 | `source-command-epic-review` | `.codex-plugin/migrated-command-skills/source-command-epic-review/SKILL.md` · 번들 파일 확인 | source-command-epic-review 관련 작업 지침 |
| 스킬 | `source-command-epic-sync` | `.codex-plugin/migrated-command-skills/source-command-epic-sync/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `source-command-epic-unblock` | `.codex-plugin/migrated-command-skills/source-command-epic-unblock/SKILL.md` · 번들 파일 확인 | source-command-epic-unblock 관련 작업 지침 |
| 스킬 | `source-command-epic-validate` | `.codex-plugin/migrated-command-skills/source-command-epic-validate/SKILL.md` · 번들 파일 확인 | source-command-epic-validate 관련 작업 지침 |
| 스킬 | `source-command-fastapi-review` | `.codex-plugin/migrated-command-skills/source-command-fastapi-review/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `source-command-feature-dev` | `.codex-plugin/migrated-command-skills/source-command-feature-dev/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `source-command-go-build` | `.codex-plugin/migrated-command-skills/source-command-go-build/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `source-command-go-review` | `.codex-plugin/migrated-command-skills/source-command-go-review/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `source-command-gradle-build` | `.codex-plugin/migrated-command-skills/source-command-gradle-build/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `source-command-hookify` | `.codex-plugin/migrated-command-skills/source-command-hookify/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `source-command-hookify-configure` | `.codex-plugin/migrated-command-skills/source-command-hookify-configure/SKILL.md` · 번들 파일 확인 | source-command-hookify-configure 관련 작업 지침 |
| 스킬 | `source-command-hookify-help` | `.codex-plugin/migrated-command-skills/source-command-hookify-help/SKILL.md` · 번들 파일 확인 | source-command-hookify-help 관련 작업 지침 |
| 스킬 | `source-command-hookify-list` | `.codex-plugin/migrated-command-skills/source-command-hookify-list/SKILL.md` · 번들 파일 확인 | source-command-hookify-list 관련 작업 지침 |
| 스킬 | `source-command-instinct-export` | `.codex-plugin/migrated-command-skills/source-command-instinct-export/SKILL.md` · 번들 파일 확인 | source-command-instinct-export 관련 작업 지침 |
| 스킬 | `source-command-instinct-import` | `.codex-plugin/migrated-command-skills/source-command-instinct-import/SKILL.md` · 번들 파일 확인 | source-command-instinct-import 관련 작업 지침 |
| 스킬 | `source-command-instinct-status` | `.codex-plugin/migrated-command-skills/source-command-instinct-status/SKILL.md` · 번들 파일 확인 | source-command-instinct-status 관련 작업 지침 |
| 스킬 | `source-command-jira` | `.codex-plugin/migrated-command-skills/source-command-jira/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `source-command-learn` | `.codex-plugin/migrated-command-skills/source-command-learn/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `source-command-plan-canvas` | `.codex-plugin/migrated-command-skills/source-command-plan-canvas/SKILL.md` · 번들 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `source-command-projects` | `.codex-plugin/migrated-command-skills/source-command-projects/SKILL.md` · 번들 파일 확인 | source-command-projects 관련 작업 지침 |
| 스킬 | `source-command-promote` | `.codex-plugin/migrated-command-skills/source-command-promote/SKILL.md` · 번들 파일 확인 | source-command-promote 관련 작업 지침 |
| 스킬 | `source-command-prune` | `.codex-plugin/migrated-command-skills/source-command-prune/SKILL.md` · 번들 파일 확인 | source-command-prune 관련 작업 지침 |
| 스킬 | `source-command-refactor-clean` | `.codex-plugin/migrated-command-skills/source-command-refactor-clean/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `source-command-review-pr` | `.codex-plugin/migrated-command-skills/source-command-review-pr/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `source-command-setup-pm` | `.codex-plugin/migrated-command-skills/source-command-setup-pm/SKILL.md` · 번들 파일 확인 | source-command-setup-pm 관련 작업 지침 |
| 스킬 | `source-command-test-coverage` | `.codex-plugin/migrated-command-skills/source-command-test-coverage/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `source-command-token-card` | `.codex-plugin/migrated-command-skills/source-command-token-card/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `source-command-ui-canvas` | `.codex-plugin/migrated-command-skills/source-command-ui-canvas/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `source-command-update-codemaps` | `.codex-plugin/migrated-command-skills/source-command-update-codemaps/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `source-command-update-docs` | `.codex-plugin/migrated-command-skills/source-command-update-docs/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `springboot-patterns` | `skills/springboot-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `springboot-security` | `skills/springboot-security/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `springboot-tdd` | `skills/springboot-tdd/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `springboot-verification` | `skills/springboot-verification/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `story-lifecycle` | `skills/story-lifecycle/SKILL.md` · 번들 파일 확인 | story-lifecycle 관련 작업 지침 |
| 스킬 | `strategic-compact` | `skills/strategic-compact/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `swift-actor-persistence` | `skills/swift-actor-persistence/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `swift-concurrency-6-2` | `skills/swift-concurrency-6-2/SKILL.md` · 번들 파일 확인 | swift-concurrency-6-2 관련 작업 지침 |
| 스킬 | `swift-protocol-di-testing` | `skills/swift-protocol-di-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `swiftui-patterns` | `skills/swiftui-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `taste` | `skills/taste/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `taste-application` | `skills/taste-application/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `taste-distillation` | `skills/taste-distillation/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `tasteforge-video` | `skills/tasteforge-video/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `tdd-workflow` | `skills/tdd-workflow/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `team-agent-orchestration` | `skills/team-agent-orchestration/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `team-builder` | `skills/team-builder/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `terminal-opener` | `skills/terminal-opener/SKILL.md` · 번들 파일 확인 | terminal-opener 관련 작업 지침 |
| 스킬 | `terminal-ops` | `skills/terminal-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `terraform-patterns` | `skills/terraform-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `test-collaboration` | `skills/test-collaboration/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `tinystruct-patterns` | `skills/tinystruct-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `token-budget-advisor` | `skills/token-budget-advisor/SKILL.md` · 번들 파일 확인 | token-budget-advisor 관련 작업 지침 |
| 스킬 | `token-card` | `skills/token-card/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `typescript-patterns` | `skills/typescript-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `ui-canvas` | `skills/ui-canvas/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `ui-demo` | `skills/ui-demo/SKILL.md` · 번들 파일 확인 | 브라우저·앱 UI 확인과 조작 |
| 스킬 | `ui-to-vue` | `skills/ui-to-vue/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `uncloud` | `skills/uncloud/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `unified-memory` | `skills/unified-memory/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |
| 스킬 | `unified-notifications-ops` | `skills/unified-notifications-ops/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `verification-loop` | `skills/verification-loop/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `video-editing` | `skills/video-editing/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `videodb` | `skills/videodb/SKILL.md` · 번들 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `visa-doc-translate` | `skills/visa-doc-translate/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `vite-patterns` | `skills/vite-patterns/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `vue-patterns` | `skills/vue-patterns/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `web-perimeter-owasp-2025-audit` | `skills/web-perimeter-owasp-2025-audit/SKILL.md` · 번들 파일 확인 | 보안 점검 및 방어적 개선 |
| 스킬 | `windows-desktop-e2e` | `skills/windows-desktop-e2e/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `workspace-surface-audit` | `skills/workspace-surface-audit/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `x-api` | `skills/x-api/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `yoruba-localization-testing` | `skills/yoruba-localization-testing/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |

#### 3. `~/.codex/plugins/cache/openai-bundled/codex-app-tools/26.1201.41126` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `desktop-review` | `skills/desktop-review/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |

#### 4. `~/.codex/plugins/cache/openai-bundled/computer-use/26.1201.41126` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `computer-use` | `skills/computer-use/SKILL.md` · 번들 파일 확인 | 브라우저·앱 UI 확인과 조작 |

#### 5. `~/.codex/plugins/cache/openai-bundled/visualize/1.0.130` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `visualize` | `skills/visualize/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |

#### 6. `~/.codex/plugins/cache/openai-codex/codex/1.0.6` (3개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `codex-cli-runtime` | `skills/codex-cli-runtime/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `codex-result-handling` | `skills/codex-result-handling/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `gpt-5-4-prompting` | `skills/gpt-5-4-prompting/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |

#### 7. `~/.codex/plugins/cache/openai-curated-remote/google-drive/0.1.28` (5개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `google-docs` | `skills/google-docs/SKILL.md` · 번들 파일 확인 | 클라이언트 앱 구현과 검증 |
| 스킬 | `google-drive` | `skills/google-drive/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `google-drive-comments` | `skills/google-drive-comments/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `google-sheets` | `skills/google-sheets/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `google-slides` | `skills/google-slides/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |

#### 8. `~/.codex/plugins/cache/openai-curated-remote/openai-templates/0.1.1` (20개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `artifact-template-analytics-dashboard` | `skills/artifact-template-analytics-dashboard/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `artifact-template-business-review` | `skills/artifact-template-business-review/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `artifact-template-design-report` | `skills/artifact-template-design-report/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `artifact-template-experiment-analysis` | `skills/artifact-template-experiment-analysis/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `artifact-template-financial-budget` | `skills/artifact-template-financial-budget/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `artifact-template-investment-committee-memo` | `skills/artifact-template-investment-committee-memo/SKILL.md` · 번들 파일 확인 | 소스 변경 이력과 협업 절차 |
| 스킬 | `artifact-template-legal-memorandum` | `skills/artifact-template-legal-memorandum/SKILL.md` · 번들 파일 확인 | 업무 분야별 데이터와 절차 지원 |
| 스킬 | `artifact-template-market-trends-report` | `skills/artifact-template-market-trends-report/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `artifact-template-minimal-letterhead` | `skills/artifact-template-minimal-letterhead/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `artifact-template-operating-calendar` | `skills/artifact-template-operating-calendar/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `artifact-template-operating-review` | `skills/artifact-template-operating-review/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `artifact-template-project-kickoff` | `skills/artifact-template-project-kickoff/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `artifact-template-project-tracker` | `skills/artifact-template-project-tracker/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `artifact-template-sales-pipeline` | `skills/artifact-template-sales-pipeline/SKILL.md` · 번들 파일 확인 | 콘텐츠 제작 및 업무 커뮤니케이션 |
| 스킬 | `artifact-template-simple-dark-mode` | `skills/artifact-template-simple-dark-mode/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `artifact-template-simple-light-mode` | `skills/artifact-template-simple-light-mode/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `artifact-template-strategy-memorandum` | `skills/artifact-template-strategy-memorandum/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `artifact-template-system-design` | `skills/artifact-template-system-design/SKILL.md` · 번들 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `artifact-template-team-alignment` | `skills/artifact-template-team-alignment/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `artifact-template-three-statement-forecast` | `skills/artifact-template-three-statement-forecast/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |

#### 9. `~/.codex/plugins/cache/openai-curated-remote/pages/0.1.47` (5개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `maintain-space` | `skills/maintain-space/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `manage-schedules` | `skills/manage-schedules/SKILL.md` · 번들 파일 확인 | 실행 환경 운영과 점검 |
| 스킬 | `organize-space` | `skills/organize-space/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |
| 스킬 | `page-comments` | `skills/page-comments/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |
| 스킬 | `write-page` | `skills/write-page/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |

#### 10. `~/.codex/plugins/cache/openai-curated-remote/plugin-management/0.1.2-proactive.1` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `plugin-management` | `skills/plugin-management/SKILL.md` · 번들 파일 확인 | plugin-management 관련 작업 지침 |

#### 11. `~/.codex/plugins/cache/openai-curated-remote/sites/1.1.7` (2개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `sites` | `skills/sites/SKILL.md` · 번들 파일 확인 | sites 관련 작업 지침 |
| 스킬 | `sites-remix` | `skills/sites-remix/SKILL.md` · 번들 파일 확인 | sites-remix 관련 작업 지침 |

#### 12. `~/.codex/plugins/cache/openai-curated-remote/superpowers/7.0.1` (15개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `brainstorming` | `skills/brainstorming/SKILL.md` · 번들 파일 확인 | 요구사항과 설계 선택지 정리 |
| 스킬 | `diagnosing-superpowers` | `skills/diagnosing-superpowers/SKILL.md` · 번들 파일 확인 | Superpowers 설치와 노출 이상 진단 |
| 스킬 | `dispatching-parallel-agents` | `skills/dispatching-parallel-agents/SKILL.md` · 번들 파일 확인 | 분리 가능한 작업의 병렬 위임과 검수 |
| 스킬 | `executing-plans` | `skills/executing-plans/SKILL.md` · 번들 파일 확인 | 구현 계획 작성 및 단계별 수행 |
| 스킬 | `finishing-a-development-branch` | `skills/finishing-a-development-branch/SKILL.md` · 번들 파일 확인 | 개발 브랜치 통합 절차 점검 |
| 스킬 | `receiving-code-review` | `skills/receiving-code-review/SKILL.md` · 번들 파일 확인 | 코드 리뷰 요청 또는 피드백 반영 |
| 스킬 | `requesting-code-review` | `skills/requesting-code-review/SKILL.md` · 번들 파일 확인 | 코드 리뷰 요청 또는 피드백 반영 |
| 스킬 | `subagent-driven-development` | `skills/subagent-driven-development/SKILL.md` · 번들 파일 확인 | 분리 가능한 작업의 병렬 위임과 검수 |
| 스킬 | `systematic-debugging` | `skills/systematic-debugging/SKILL.md` · 번들 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `test-driven-development` | `skills/test-driven-development/SKILL.md` · 번들 파일 확인 | 테스트·측정과 결과 검증 |
| 스킬 | `using-git-worktrees` | `skills/using-git-worktrees/SKILL.md` · 번들 파일 확인 | Git 워크트리 기반 작업 격리 |
| 스킬 | `using-superpowers` | `skills/using-superpowers/SKILL.md` · 번들 파일 확인 | 작업에 적합한 Superpowers 스킬 선택 |
| 스킬 | `verification-before-completion` | `skills/verification-before-completion/SKILL.md` · 번들 파일 확인 | 완료 주장 전 검증 명령과 결과 확인 |
| 스킬 | `writing-plans` | `skills/writing-plans/SKILL.md` · 번들 파일 확인 | 구현 계획 작성 및 단계별 수행 |
| 스킬 | `writing-skills` | `skills/writing-skills/SKILL.md` · 번들 파일 확인 | 재사용 스킬 작성·검증 |

#### 13. `~/.codex/plugins/cache/openai-curated-remote/visualize/1.0.131` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `visualize` | `skills/visualize/SKILL.md` · 번들 파일 확인 | 자료 조사와 출처 확인 |

#### 14. `~/.codex/plugins/cache/openai-curated-remote/work-pets/0.1.6` (3개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `create-pet` | `skills/create-pet/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `pets` | `skills/pets/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `update-pet` | `skills/update-pet/SKILL.md` · 번들 파일 확인 | 에이전트·모델·도구 설정과 운영 |

#### 15. `~/.codex/plugins/cache/openai-primary-runtime/documents/26.1123.11515` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `documents` | `skills/documents/SKILL.md` · 번들 파일 확인 | 문서 작성·검토 |

#### 16. `~/.codex/plugins/cache/openai-primary-runtime/pdf/26.1123.11515` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `pdf` | `skills/pdf/SKILL.md` · 번들 파일 확인 | PDF 작성·검토 |

#### 17. `~/.codex/plugins/cache/openai-primary-runtime/presentations/26.1123.11515` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `Presentations` | `skills/presentations/SKILL.md` · 번들 파일 확인 | 슬라이드 구성 및 검토 |

#### 18. `~/.codex/plugins/cache/openai-primary-runtime/spreadsheets/26.1123.11515` (2개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `excel-live-control` | `skills/excel-live-control/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |
| 스킬 | `Spreadsheets` | `skills/spreadsheets/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |

#### 19. `~/.codex/plugins/cache/openai-primary-runtime/template-creator/26.1123.11515` (1개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `template-creator` | `skills/template-creator/SKILL.md` · 번들 파일 확인 | 표 데이터 작성·분석 |

#### 20. `~/.codex/skills` (9개)

| 분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 스킬 | `create-statusline` | `.system/create-statusline/SKILL.md` · 사용자 스킬 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `embedded-systems` | `embedded-systems/SKILL.md` · 사용자 스킬 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `imagegen` | `.system/imagegen/SKILL.md` · 사용자 스킬 파일 확인 | 시각 자료 또는 미디어 제작·검토 |
| 스킬 | `openai-docs` | `.system/openai-docs/SKILL.md` · 사용자 스킬 파일 확인 | 설계 원칙과 구현 관행 적용 |
| 스킬 | `review-agent` | `.system/review-agent/SKILL.md` · 사용자 스킬 파일 확인 | 에이전트·모델·도구 설정과 운영 |
| 스킬 | `skill-creator` | `.system/skill-creator/SKILL.md` · 사용자 스킬 파일 확인 | 재사용 스킬 작성·검증 |
| 스킬 | `skill-installer` | `.system/skill-installer/SKILL.md` · 사용자 스킬 파일 확인 | 외부 저장소 스킬 설치 |
| 스킬 | `systematic-debugging` | `systematic-debugging/SKILL.md` · 사용자 스킬 파일 확인 | 오류 재현, 원인 격리와 수정 검증 |
| 스킬 | `tinkercad-circuits` | `tinkercad-circuits/SKILL.md` · 사용자 스킬 파일 확인 | 테스트·측정과 결과 검증 |

---

## 5. 실행·검증 결과, 사용 플러그인/훅 및 오류 로그

- **사용한 플러그인 / 스킬 / ECC / MCP:** `skill-installer` 스킬에서 전역 설치 절차를 확인하고, 공식 플러그인 설치가 가능한 Codex CLI를 사용했습니다. Playwright MCP를 로컬 표준 입출력으로 검증했습니다. 작업 중 ECC 훅 개입은 관찰되지 않았습니다.
- **수행한 검증/테스트:** 전역 경로 `C:/Users/user/.codex` 기준 `codex plugin add superpowers@openai-curated-remote` 및 `codex plugin list --json` 종료 코드 `0`. 설치 경로에서 Superpowers 스킬 15개 확인. `npx.cmd … --version`, `codex mcp add playwright …`, `codex mcp list`의 종료 코드 `0`. 설정에서 명령을 다시 읽어 MCP 초기화·도구 목록·브라우저 탐색을 실행했고 탐색 검증 1건 통과, 0건 실패였습니다. 프로젝트 루트에서 지시서·보고서 템플릿 대조 및 Git과 해시 검증을 수행했습니다.
- **발생한 오류/경고 및 훅 개입 내역:** 기본 샌드박스의 최초 `codex mcp list`에서 `Error: failed to resolve CODEX_HOME` 및 `Could not find home directory`가 반환됐습니다. 사용자 전역 경로를 작업 디렉터리로 지정한 승인 실행에서 설치와 조회가 성공했습니다. 초기 제공 설치 문서 URL은 웹 조회 도구에서 열리지 않아 공식 Superpowers 저장소의 Codex 설치 안내를 확인했습니다.

---

## 6. 미완료 항목 · 모호성 질문 · 범위 외 요청 · 기획자(Gemini) 확인 필요 사항

- **미완료/부분완료 항목 및 재개 조건:** 해당 없음.
- **모호성 질문 (Gemini → 사용자 중계용):** 해당 없음. 후속 키트 반영을 위해 §4-1의 전역 설치 예외와 마커 판정 조건을 Gemini가 검토해 주세요.
- **범위 외 수정 요청:** 해당 없음. `AI_CAPABILITIES.md` 등재에 필요한 자료는 §4-4에 있습니다.
- **주의사항 / 리스크 / 충돌 흔적:** 현재 채팅은 설치 전에 열렸으므로 플러그인·MCP를 호출할 때 새 Codex 채팅에서 노출 여부를 확인할 수 있습니다. Playwright 검증은 로컬 빈 페이지에 대해 수행했습니다. 앱별 로그인과 실제 프로젝트의 테스트 시나리오는 해당 앱의 배정 작업에서 검증할 수 있습니다.

<!-- REPORT-COMPLETE: TASK-004 -->
