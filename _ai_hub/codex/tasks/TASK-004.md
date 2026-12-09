# 지시서: [TASK-004] v2 셋업 키트·의사결정 로그 검토 및 Codex 플러그인(superpowers·Playwright) 자가 설치·인벤토리 보고

- **작업 ID:** `TASK-004`
- **지시서 버전:** `v1`
- **담당 AI:** `codex`
- **발행일:** 2026-12-10
- **우선순위:** `높음`
- **병렬 실행 여부:** `동시 진행 가능` (Claude Code의 `TASK-003`과 동시 실행, 워크스페이스 수정 범위 완전 분리됨)
- **선행 작업 / 의존성:** `TASK-001`, `TASK-002` 검수완료 (충족됨)
- **ECC 활용 등급:** `해당 없음(Codex)`
- **보완 대상 이전 보고서:** `해당 없음`
- **보고서 저장 경로:** `_ai_hub/codex/reports/TASK-004_report.md`

---

## 1. 작업 배경 및 목표

- **배경 / 이유:** `TASK-001`·`TASK-002` 피드백을 반영해 초기 셋업 키트를 **v2**로 업그레이드했고, Git 초기화(`git init`) 및 Gemini 플러그인(`Context7`, `EGM`, `CodeRabbit`, `multi-ai-pm`) 세팅을 마쳤습니다. 이제 **v2 프로토콜 실전 검증**과 함께, 사용자 승인을 받은 Codex 추천 툴킷(**`obra/superpowers`** + **Playwright CLI/MCP**)을 Codex가 스스로 설치·검증하고, 전체 인벤토리를 `_ai_hub/00_plan/AI_CAPABILITIES.md`에 등재할 수 있도록 보고받으려 합니다.
- **목표:**
  1. v2 초기 셋업 키트와 `DECISION_LOG.md`에 남은 모순·누락·실무 리스크를 최종 점검한다.
  2. Codex 환경에 **`obra/superpowers`** 스킬 팩과 **Playwright CLI / MCP**를 자가 설치(또는 연동 설정)하고 실제 설치·동작 여부를 검증한다.
  3. 설치 완료 후 Codex 환경의 전체 플러그인·스킬·MCP 인벤토리와 이를 활용한 추가 역할 분담 제안을 보고한다.
- **제외 범위 (Non-Goals):**
  - 프로젝트 워크스페이스(`AI_Connect_TEST`) 내에 `package.json`, `node_modules` 등 프로젝트 파일을 생성하지 않는다 (모든 플러그인/스킬/MCP 설치는 **Codex 사용자 전역 경로**에만 수행).
  - 보고서 외 워크스페이스 파일 수정 금지.

---

## 2. 경로 권한 및 금지 명령 (병렬 충돌 방지)

- **읽기 전용 경로 (열람만 허용, 절대 수정 금지):**
  - `GEMINI.md`, `GPT.md`
  - `_ai_hub/00_plan/STATUS.md`
  - `_ai_hub/00_plan/DECISION_LOG.md`
  - `_ai_hub/00_plan/AI_DISPATCH_POLICY.md`
  - `_ai_hub/00_plan/AI_CAPABILITIES.md`
  - `_ai_hub/templates/task_template.md`, `_ai_hub/templates/report_template.md`
- **생성/수정 허용 경로:**
  - **워크스페이스 내부 (이 외 워크스페이스 쓰기 절대 금지):**
    - `_ai_hub/codex/reports/TASK-004_report.md`
  - **사용자 전역 Codex 설정 경로 (`REQ-2`, `REQ-3` 설치 목적에 한해 허용):**
    - Codex 사용자 설정/스킬/플러그인/MCP 디렉터리 (예: `~/.codex/`, `~/.agents/skills/` 등 공식 설치 경로)
- **접근 금지 경로 (열람·수정 모두 금지):**
  - `_ai_hub/claude/` 전체
  - `CLAUDE.md`
- **금지 명령:**
  - 프로젝트 워크스페이스 루트에서의 `npm init` / `npm install` (워크스페이스에 `package.json`/`node_modules` 생성 금지)
  - `git commit`, `git checkout`, `git stash`, `git reset`, 워크트리 생성 등 프로젝트 Git 상태 변경 명령 (`git --no-optional-locks status --short` 등 읽기 조회만 허용)

---

## 3. 세부 요구사항 및 수용 기준 (누락 검증 기준)

> 보고서 작성 시 아래 `REQ-1` ~ `REQ-4` 항목을 §2 체크리스트에 1:1로 매핑하고, 각 수용 기준을 충족하는 근거(`§번호` 또는 `파일경로:줄번호`)를 기재하세요.

- **`REQ-1` (v2 셋업 키트 및 `DECISION_LOG.md` 최종 검토):**
  - `GEMINI.md`, `GPT.md`, `task_template.md`, `report_template.md`, `AI_DISPATCH_POLICY.md`, `AI_CAPABILITIES.md`, `DECISION_LOG.md`를 검토해 ① 문서 간 모순/불일치 잔존 여부, ② B안(보고서 §6 기반 모호성 중계) 및 완료 마커·Git 증빙 규칙의 실무 엣지케이스, ③ `DECISION_LOG.md`의 누락/보완할 결정 사항을 점검하세요.
  - **수용 기준(Acceptance Criteria):** 최소 3개 영역(문서 일관성 / B안·완료마커·Git 증빙 실무성 / 의사결정 로그 타당성)에 대해 구체적 검토 결과(발견된 이슈 또는 이상 없음 근거)를 보고서 §4-1에 기재.
  - **확인 방법:** 각 검토 항목에 대상 파일명 및 섹션 번호 인용.

- **`REQ-2` (`obra/superpowers` Codex 스킬 팩 자가 설치 및 검증):**
  - Codex 공식/권장 방식에 따라 `obra/superpowers`를 사용자 전역 Codex 스킬/플러그인 경로에 설치하세요.
    - 참고 공식 설치 지침 URL: `https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.codex/INSTALL.md` (또는 Codex CLI/앱 표준 플러그인·스킬 설치 경로 활용)
  - 설치 후 실제 스킬 파일/디렉터리 존재 여부와 인식 상태를 확인하세요.
  - *(예외 처리 — B안/샌드박스 규칙)* 만약 네트워크 차단·샌드박스 제한·대화형 UI(`/plugins`) 필요 등으로 자동 설치가 막히면 **우회하지 말고** `부분완료` 또는 `미완료`로 표시한 뒤, 정확한 오류 내용과 사용자가 실행할 1줄 설치 명령을 §5·§6에 기록하세요.
  - **수용 기준(Acceptance Criteria):** 설치 경로, 설치된 스킬 목록, 실행 명령 및 종료 코드(또는 차단 시 정확한 오류 로그 및 재개/수동 설치 명령)를 §4-2 및 §5에 증빙.
  - **확인 방법:** 설치 디렉터리 목록 조회 출력(또는 오류 로그) 기재.

- **`REQ-3` (Playwright CLI / MCP 자가 설치 또는 연동 설정 및 검증):**
  - Codex가 향후 E2E 브라우저 테스트·UI 검증을 수행할 수 있도록 **Playwright MCP** (`codex mcp add playwright ...` 등 Codex 공식 MCP 등록 방식) 또는 전역 Playwright CLI 환경 구성을 수행하고 연결/실행 가능 여부를 점검하세요.
  - *(주의)* 프로젝트 워크스페이스에 `node_modules`/`package.json`을 만들지 마세요. 네트워크·권한·브라우저 바이너리 다운로드 제한으로 막히면 우회하지 말고 정확한 오류와 사용자 실행 명령을 §5·§6에 기록하세요.
  - **수용 기준(Acceptance Criteria):** 등록된 MCP 설정(민감 정보 제외) 또는 CLI 버전/상태 확인 명령·종료 코드(또는 차단 시 정확한 원인과 수동 실행 명령)를 §4-3 및 §5에 증빙.
  - **확인 방법:** `codex mcp list` 또는 설정 파일 조회·버전 확인 출력 기재.

- **`REQ-4` (Codex 최종 플러그인·스킬·MCP 인벤토리 표 및 역할 확장 제안):**
  - `REQ-2`, `REQ-3` 수행 후 현재 Codex 환경에 존재하는 **모든 플러그인·스킬·MCP 서버**를 `AI_CAPABILITIES.md`에 그대로 등재할 수 있는 구조화된 표(`[분류 | 이름 | 설치 위치/상태 | 핵심 기능 요약]`)로 정리하고, 이를 바탕으로 향후 프로젝트에서 Codex에 추가 배정하면 시너지가 큰 **구체적 업무 유형·워크플로우 최소 3건**과 **병렬 실행 시 주의사항**을 제안하세요. *(API 키·토큰 등 민감 정보는 절대 노출 금지)*
  - **수용 기준(Acceptance Criteria):** 실제 확인된 인벤토리 표 + 도구명과 1:1 매핑된 역할 제안 3건 이상 + 병렬 충돌 주의사항을 보고서 §4-4에 기재.
  - **확인 방법:** 표의 상태(`설치완료`/`수동설치필요` 등)가 `REQ-2`·`REQ-3` 실측 결과와 정확히 일치하는지 대조.

---

## 4. 기대 산출물 목록 (Deliverables)

| 산출물 경로 | 형식 | 대응 REQ | 비고 |
| :--- | :--- | :--- | :--- |
| `_ai_hub/codex/reports/TASK-004_report.md` | Markdown | `REQ-1` ~ `REQ-4` | v2 템플릿 준수 + 완료 마커 필수 |
| 사용자 전역 Codex 스킬/MCP 설정 | Config / Skills | `REQ-2`, `REQ-3` | 프로젝트 워크스페이스 외부 전역 경로만 허용 |

---

## 5. 완료 조건 및 모호성·예외 처리 규칙

- 모든 내용은 **한국어**로 작성합니다.
- **모호성/차단 발생 시 (B안):** 판단이 갈리는 모호한 사항이나 네트워크·샌드박스 제한이 있으면 임의로 우회·추정하지 말고, 수행 가능한 REQ를 모두 완료한 뒤 제한된 REQ를 `부분완료`/`미완료`로 표기하고 보고서 §6에 정확한 원인과 재개 조건(또는 사용자 실행 명령)을 기록합니다.
- 보고서는 `_ai_hub/templates/report_template.md`의 6개 섹션(§1~§6)을 모두 유지해 UTF-8로 저장하고, 최하단에 반드시 `<!-- REPORT-COMPLETE: TASK-004 -->` 완료 마커와 §2의 `지시서 REQ 수: 4 / 보고 REQ 수: 4`를 기재합니다.
- §3에 `git --no-optional-locks status --short` 기반의 프로젝트 워크스페이스 범위 준수 증빙을 포함하고, 저장 직후 보고서를 다시 읽어 자가 점검한 뒤 채팅창에 짧은 완료 안내를 출력합니다.
