# AI별 구독 요금제 · 설치 플러그인 · 역량 레지스트리 (AI_CAPABILITIES v2.1)

> **관리 규칙:** 이 파일은 **Gemini(기획자/PM)만 단독으로 수정**합니다.
> **운영 원칙:** 각 AI의 요금제나 설치 플러그인·스킬·MCP가 바뀔 때마다 이 문서를 갱신하고, [AI_DISPATCH_POLICY.md](./AI_DISPATCH_POLICY.md)의 업무 배분과 지시서 모델 추천에 즉시 반영합니다.
> **등재 정책 (`DEC-16`):** **로컬 설치 도구**와 **앱·계정 의존 기능(인증·환경 필요)**을 별도 구획으로 분리 등재하며, 비활성 플러그인(`codex2claude` 등)은 제외합니다.

- **최종 업데이트:** 2026-12-10
- **기준 호스트:** 현재 Windows PC (`TASK-003`·`TASK-004` 실측 검증 완료)

---

## 0. 구독 요금제 및 가변 모델·추론 수준 티어표 (`DEC-14`)

> 새 프로젝트 또는 타 PC 초기화 시 Gemini가 요금제 변동 여부를 질의하고, 아래 표를 현재 요금제에 맞게 조정합니다.

- **현재 적용 요금제:** `Claude: Max` | `GPT(Codex): Plus` | `Gemini: Pro`

| 작업 난이도 | **Claude Code (`Max` — 한도 여유)**<br>*(전환: `/model`, `/effort`)* | **Codex (`Plus` — 한도 절약 중요)**<br>*(전환: `/model`)* |
| :--- | :--- | :--- |
| **경량** *(문서 검토·인벤토리·단순 수정)* | `Haiku + medium` 또는 `Sonnet + low` | `GPT-6.2 Luna + low/medium` 또는 `Sol + low` |
| **표준** *(일반 기능 구현·단위/Playwright 테스트)* | `Sonnet + medium/high` 또는 `Opus + medium` | `GPT-6.2 Sol + medium` |
| **고난도** *(복합 구현·심층 디버깅·ECC `STRICT` 리뷰)* | `Opus + high` | `GPT-6.2 Sol + high` 또는 `Astra + low/medium` *(Plus 한도 대비 고효율)* |
| **초고난도** *(대규모 설계 개편·극난도 멀티파일)* | `Opus + xhigh` *(필요 시 `max`)* | `GPT-6.2 Astra + high` *(예외적 초난제에만 `Astra + extra high`)* |

*(요금제 변경 시 예시: `GPT Pro`로 변경 시 `Astra + high/xhigh` 적극 배정 / `Claude Pro`로 변경 시 `Sonnet` 중심으로 보수 배정)*

---

## 1. Gemini (Antigravity) — 기획자 · PM · 아키텍트 · 검수자

### 1-A. 로컬 설치 도구 (검증 완료: 2026-12-10)

| 분류 | 이름 | 상태 | 강화되는 역할 / 활용처 |
| :--- | :--- | :--- | :--- |
| **파트너 플러그인** | **Context7** (`context7`) | 설치·활성 확인 | 기획서·지시서 작성 시 최신 라이브러리·프레임워크 버전별 공식 문서 및 코드 예제 실시간 조회 (구버전 API 환각 차단) |
| **공식 플러그인** | **Elephant-Goldfish Model (`egm`)** | 설치·활성 확인 | 제3자 시각(fresh eyes) 기반 기획서·설계안·보고서 심층 리뷰 (아키텍처·이해성·구현 준비도·구조·문체 검증) |
| **파트너 플러그인** | **CodeRabbit** (`coderabbit`) | 설치·활성 확인 | 실무진(Claude/Codex)이 작성한 코드의 최종 거버넌스·보안·품질 리뷰 레이어 |
| **로컬 커스텀 플러그인** | **Multi-AI PM Orchestrator (`multi-ai-pm`)** | 설치·활성 확인 (`~/.gemini/config/plugins/multi-ai-pm`) | 3자 협업 허브 초기 세팅, Git 초기화, 병렬 지시서 발행, 보고서 6대 항목 전수 검증 오케스트레이션 |
| **공식 플러그인** | `gemini-api`, `android-cli-plugin`, `robotics` | 설치·활성 확인 | 도메인 특화 프로젝트(Gemini API, Android, 로보틱스/MuJoCo) 기획·검수 |
| **로컬 스킬 / 커맨드** | `doc-coauthoring`, `systematic-debugging`, `/plan`, `/grill-me`, `/boost` | 설치·활성 확인 | 구조화 기획 인터뷰, 기술 명세 공저, 체계적 원인 분석 |

---

## 2. Claude Code — 실무진 (`claude`, `TASK-003` 실측 완료: 2026-12-10)

### 2-A. 로컬 설치 도구 (플러그인 · ECC · 훅 · MCP · 스킬)

| 분류 | 이름 | 설치 위치 / 검증 상태 | 강화되는 역할 / 활용처 |
| :--- | :--- | :--- | :--- |
| **핵심 툴킷** | **ECC (Everything Claude Code)** v2.2.3 | `~/.claude/plugins/cache/ecc/ecc/2.2.3` · 설치·활성 확인 | 스킬 328, 에이전트 72(`security-reviewer`, 언어별 `*-reviewer`, `tdd-guide`, `*-build-resolver`, `architect`, `silent-failure-hunter` 등), 커맨드 99(`/code-review`, `/security-scan`(AgentShield 기반), `/build-fix`, `/quality-gate`, 언어별 `/*-test` 등 — *※ `/tdd` 명령은 미존재*), 훅 28 |
| **ECC 번들 훅** | `gateguard-fact-force`, `config-protection`, `stop-format-typecheck`, `doc-file-warning` 외 총 28개 | ECC `hooks/hooks.json` · 활성 실측 | 셸/쓰기 Fact-Forcing Gate, 설정 파일 보호, 턴 종료 포맷·타입체크 *(※ 오탐/범위 외 포맷 주의 — §5 기록 및 `git status` 대조 필수)* |
| **개발 방법론** | **superpowers** v7.0.2 | `~/.claude/plugins/synced/` · 활성 실측 | brainstorming, TDD, systematic-debugging, writing/executing-plans, verification-before-completion *(※ 상위 기획 변경·임의 git worktree 금지)* |
| **UI · 디자인 · 데이터 · 마케팅** | `frontend-design` v1.1.1, `design` v1.2.0, `design-skills` v1.0.0, `data` v1.1.0, `marketing` v1.2.0, `claude-code-setup` v1.0.1, `codeman` v1.47.0, `trans` v1.0.0 | `~/.claude/plugins/synced/` · 설치 확인 | UI/UX 구현, 디자인 비평·접근성 감사, SQL/데이터 시각화, 문서·세션 검색 |
| **GUI→CLI 도구** | **cli-anything** (`HKUDS/CLI-Anything`) | `~/.claude/plugins/cache/cli-anything/` · 설치·활성 확인 | GUI 앱용 상태 유지형 CLI 하네스 생성 |
| **교차 AI 플러그인** | **codex** (`codex@openai-codex`) v1.0.6 | 설치 확인 · **운영 정책상 직접 호출 금지 (`DEC-12`)** | 실무진 간 직접 위임 금지. Codex가 유리한 작업은 보고서 §6 이관 제안으로 Gemini에 피드백 |
| **사용자 스킬** | `doc-coauthoring`, `embedded-systems`, `tinkercad-circuits` *(※ `systematic-debugging`은 `off`)* | `~/.claude/skills/` · 파일 확인 | 문서 공저, 임베디드(STM32·FreeRTOS), Tinkercad 회로 |
| **MCP 서버 (로컬)** | `headroom`, `fusion360`, `tinkercad-circuits`, `chrome-devtools`(ECC 번들) | `~/.claude.json` & ECC `.mcp.json` · 설정 확인 | 컨텍스트 압축, Fusion 360 CAD, Tinkercad 시뮬레이션, Chrome DevTools(스크린샷·콘솔·네트워크·Lighthouse) |

### 2-B. 앱·계정 의존 기능 (타 PC/CLI 환경에서는 로그인·앱 환경에 따라 미제공 가능)

| 분류 | 이름 | 비고 |
| :--- | :--- | :--- |
| **동기화 스킬(13)** | `pdf`, `docx`, `xlsx`, `pptx`, `deep-research`, `docs`, `google-workspace`, `skill-creator`, `built-in-browser`, `chrome-browser`, `computer-use`, `import-memory`, `morning` | 오피스 문서 생성·리서치·브라우저/컴퓨터 제어 (계정 동기화 의존) |
| **앱 커넥터** | 앱 내장 브라우저, Claude in Chrome, `computer-use`, `claude-artifacts`, Google(Gmail·Drive·Calendar·Sheets·Docs), `scheduled-tasks` | Claude 데스크톱 앱 / 계정 인증 의존 |

---

## 3. Codex (GPT) — 실무진 (`codex`, `TASK-004` 실측·설치 검증 완료: 2026-12-10)

### 3-A. 로컬 설치 도구 (플러그인 · MCP · 스킬)

| 분류 | 이름 | 설치 위치 / 검증 상태 | 강화되는 역할 / 활용처 |
| :--- | :--- | :--- | :--- |
| **개발 방법론 (신규 설치)** | **superpowers** v7.0.1 (`superpowers@openai-curated-remote`) | `~/.codex/plugins/cache/openai-curated-remote/superpowers/7.0.1` · **CLI 설치·활성 + 스킬 15개 확인** | TDD, systematic-debugging, writing/executing-plans, verification-before-completion *(※ 상위 기획 변경·임의 git worktree 금지)* |
| **E2E 브라우저 MCP (신규 설치)** | **playwright** MCP v0.0.86 (서버 `1.66.0-alpha`) | `~/.codex/config.toml` 전역 등록 · **도구 25개 & 헤드리스 탐색 실행 검증 통과** | 헤드리스 브라우저 E2E 사용자 흐름 검증, 스냅샷·콘솔 에러 자동 점검 |
| **핵심 툴킷** | **ecc** v2.2.3 (`ecc@ecc`) | `~/.codex/plugins/cache/ecc/ecc/2.2.3` · CLI 설치·활성 (스킬 365개, `chrome-devtools` MCP 번들) | 다중 언어 패턴·검증·테스트 스킬 활용 *(※ Claude와 달리 ECC PreToolUse 훅 오탐 없이 고속 실행)* |
| **로컬/번들 플러그인** | `github`, `cli-anything`, `documents`, `pdf`, `spreadsheets`, `presentations`, `template-creator`, `visualize`, `browser`, `unified-computer-use`, `computer-use`, `codex-app-tools` 외 총 23개 | `~/.codex/plugins/cache/` · CLI 설치·활성 확인 | GitHub 협업, 오피스 산출물, 시각화, CLI 하네스, 데스크톱 자동화 |
| **MCP 서버 (전역/번들)** | `playwright`(검증 완료), `node_repl`, `tinkercad-circuits`, `fusion360`, `headroom`, `chrome-devtools`(ECC 번들), `codex_app`, `cua_repl` | `~/.codex/config.toml` & 번들 선언 | 지속형 Node.js 실행(`node_repl`), E2E/DOM 검증, CAD·회로·컨텍스트 압축 |
| **사용자 스킬** | `~/.codex/skills`(9개: `openai-docs`, `review-agent`, `skill-installer`, `embedded-systems`, `systematic-debugging`, `tinkercad-circuits` 등) + `~/.agents/skills`(18개) | 파일 확인 | 공식 OpenAI 문서 참조, 스킬 설치, 체계적 디버깅, 문서·임베디드 |

### 3-B. 앱·계정 의존 기능 (타 PC/CLI 환경에서는 로그인·권한에 따라 미제공 가능)

| 분류 | 이름 | 비고 |
| :--- | :--- | :--- |
| **관리형 서버·연결** | `artifact_session`, `codex_apps` (`github`, `gmail`, `google_drive`, `automations`, `chatgpt_space`, `codex_document_control`, `sites`, `plugin_management`, `safety_settings`, `pets`, `hotline`) | Codex 앱 계정 연결 및 승인 필요 (외부 계정 권한 별도 확인) |
