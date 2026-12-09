# 결과 보고서: [TASK-003] v2 셋업 키트·의사결정 로그 검토 및 Claude Code 설치 플러그인 인벤토리 보고

> **작성 규칙:** 이 템플릿의 6개 섹션(§1~§6)과 최하단 완료 마커를 모두 유지하세요. 해당 사항이 없어도 삭제하지 말고 `해당 없음`으로 기재합니다.
> **통일 상태 사전:** 전체 결과 상태(`완료` / `부분완료` / `차단됨`), 개별 REQ 상태(`완료` / `부분완료` / `미완료`).

- **작업 ID:** `TASK-003`
- **참조 지시서 버전:** `v1`
- **담당 AI:** `claude`
- **수행 완료 시각:** 2026-12-10 02:25 (KST)
- **전체 결과 상태:** `완료`
- **원본 지시서 경로:** `_ai_hub/claude/tasks/TASK-003.md`
- **보완 대상 이전 보고서:** `해당 없음`

---

## 1. 핵심 요약

- v2 키트 7개 문서를 검토해 **이슈 12건**(문서 불일치 5 / B안·완료 마커 엣지케이스 4 / 의사결정 로그 보완 3)을 정리했습니다(§4-1).
- 가장 중요한 발견 두 가지:
  - **`/tdd` 명령이 설치된 ECC 2.2.3에 없습니다.** `CLAUDE.md` §3-4와 `AI_DISPATCH_POLICY.md` §2의 `STRICT` 등급이 이 명령을 전제로 합니다.
  - **Claude Code에도 `superpowers`(v7.0.2)와 `codex` 플러그인이 이미 설치되어 있습니다.** `DEC-10`은 "Claude=ECC, Codex=superpowers"라는 이종 툴킷 구도를 전제로 하는데, 실제 환경과 맞지 않습니다.
- 인벤토리(§4-2)는 실제 로컬 설정·플러그인 디렉터리를 조회해 확인한 것만 적었습니다. 사용자 설치 플러그인 4개, 계정 동기화 플러그인 9개, ECC 구성(스킬 328 / 에이전트 72 / 커맨드 99 / 훅 28), 사용자 MCP 3개, ECC 번들 MCP 1개, 사용자 스킬 4개, 동기화 스킬 13개입니다. 민감 정보는 열람·기재하지 않았습니다.
- 실제 설치 도구와 1:1로 대응하는 역할 제안 7건과 병렬 충돌 주의사항 7건을 정리했습니다(§4-3).
- 쓴 파일은 보고서 1개뿐이며, 수정 허용 범위를 준수했습니다.

---

## 2. 요구사항별 완료 체크리스트 (누락 검증용)

> 지시서의 모든 `REQ-N` 개수만큼 행을 생성하고, `수행 근거 / 결과 위치`에는 반드시 `§번호` 또는 `파일경로:줄번호`를 포함하세요.

| 요구사항 ID | 요구사항 요약 | 상태 (`완료`/`부분완료`/`미완료`) | 수행 근거 / 결과 위치 (`§번호` 또는 `파일:줄`) |
| :--- | :--- | :--- | :--- |
| `REQ-1` | v2 셋업 키트 7개 문서 및 `DECISION_LOG.md` 최종 검토(문서 일관성 / B안·완료마커 실무성 / 의사결정 로그 타당성) | `완료` | §4-1 (A) 문서 일관성 5건, (B) B안·완료 마커 4건, (C) 의사결정 로그 3건. 각 항목에 `파일:줄` 인용 |
| `REQ-2` | Claude Code 기설치 플러그인·ECC·스킬·훅·MCP 전체 인벤토리 표 + 조회 경로 기록 | `완료` | §4-2 표 A~F(`[분류 \| 이름 \| 설치 위치/출처 \| 핵심 기능 요약]` 형식). 조회 경로와 방법은 §5 |
| `REQ-3` | 설치 플러그인 기반 역할 제안 3건 이상 + 병렬 충돌 주의사항 | `완료` | §4-3 (A) 역할 제안 7건, (B) 병렬 주의사항 7건, (C) 도구명과 §4-2 표 대조 결과 |

- **REQ 개수 자기검증:** `지시서 REQ 수: 3 / 보고 REQ 수: 3`

---

## 3. 변경 파일 목록 및 범위 준수 증빙

| 상태 (`생성`/`수정`/`삭제`) | 상대 경로 | 관련 REQ | 변경 요약 |
| :--- | :--- | :--- | :--- |
| `생성` | `_ai_hub/claude/reports/TASK-003_report.md` | 전체 | 작업 결과 보고서 작성 |

- **수정 허용 범위 준수 여부:** `준수`
- **범위 준수 확인 근거:**
  - **작업 전:** 프로젝트 루트에서 `git --no-optional-locks status --short`를 실행했습니다. 출력은 없고 종료 코드는 0이었습니다(작업 트리 깨끗함, HEAD=`7b514fa`).
  - **저장 후:** 같은 명령을 다시 실행해 `?? _ai_hub/claude/reports/TASK-003_report.md` 1건만 나오는지 확인했습니다(결과는 §5 자가 점검 참조).
  - `~/.claude/` 하위는 읽기만 했고 쓰기는 하지 않았습니다.

---

## 4. 상세 수행 내용 / 산출물 본문

### 4-1. [REQ-1] v2 셋업 키트 및 `DECISION_LOG.md` 최종 검토

#### (A) 문서 간 일관성

| # | 이슈 | 근거(파일:줄) | 권고 |
| :--- | :--- | :--- | :--- |
| A1 | **`/tdd` 명령 부재.** `STRICT` 등급이 `/tdd`를 전제로 하지만, 설치된 ECC 2.2.3의 `commands/`에는 `tdd.md`가 없습니다. TDD 기능은 스킬 `ecc:tdd-workflow`, 에이전트 `ecc:tdd-guide`, 언어별 커맨드(`/go-test`, `/cpp-test`, `/kotlin-test`, `/rust-test`, `/flutter-test`, `/react-test`)로 제공됩니다. `/code-review`, `/build-fix`, `/security-scan`은 존재합니다. | `CLAUDE.md:65`, `_ai_hub/00_plan/AI_DISPATCH_POLICY.md:31`, `AI_DISPATCH_POLICY.md:40` | `/tdd`를 "ECC `tdd-workflow` 스킬 / `tdd-guide` 에이전트(또는 언어별 `/*-test`)"로 바꿀 것 |
| A2 | **`AgentShield` 호출 방법 미기재.** 실제로는 ECC `/security-scan` 커맨드 안에서 쓰입니다(`commands/security-scan.md`에서 확인). | `AI_DISPATCH_POLICY.md:31` | `보안 점검(/security-scan, AgentShield 기반)`으로 표기 |
| A3 | **범위 증빙 명령 표기 불일치.** `CLAUDE.md`는 `git status --short`, 템플릿과 TASK-003은 `git --no-optional-locks status --short`를 씁니다. `--no-optional-locks`가 있어야 병렬 중 `index.lock` 경합이 줄어듭니다. | `CLAUDE.md:88`, `_ai_hub/templates/report_template.md:42`, `_ai_hub/templates/task_template.md:64` | `CLAUDE.md`와 `task_template.md`를 `git --no-optional-locks status --short`로 통일 |
| A4 | **PreToolUse 훅의 출처 오기.** 사용자 `settings.json`에는 `hooks` 키가 없습니다. Fact-Forcing Gate는 **ECC 플러그인 번들 훅**(`gateguard-fact-force.js`)입니다. 그 밖에도 ECC는 `config-protection`, `doc-file-warning`, `stop:format-typecheck` 등 28개 훅 항목을 함께 활성화합니다(§4-2 표 C). | `AI_CAPABILITIES.md:29`, `AI_DISPATCH_POLICY.md:40` | "환경 훅" 행을 "ECC 번들 훅(gateguard 외)"으로 수정 |
| A5 | **"Codex=superpowers" 구분이 실제와 다름.** Claude Code에도 `superpowers` v7.0.2가 계정 동기화 플러그인으로 설치되어 있습니다. 이번 세션 시작 시 SessionStart 훅이 `using-superpowers` 스킬을 주입한 것으로 실측했습니다. | `AI_DISPATCH_POLICY.md:3`, `AI_DISPATCH_POLICY.md:12`, `AI_CAPABILITIES.md:28-30` | `AI_DISPATCH_POLICY.md` §1-1의 "계획 기능 제한" 규칙을 Claude의 `superpowers:brainstorming`/`writing-plans`에도 적용하도록 문구 확장 |

#### (B) B안 및 완료 마커 규칙의 실무 엣지케이스

| # | 엣지케이스 | 근거(파일:줄) | 권고 |
| :--- | :--- | :--- | :--- |
| B1 | **템플릿에 마커가 미리 들어 있음.** 템플릿 마지막 줄에 이미 `<!-- REPORT-COMPLETE: TASK-XXX -->`가 있습니다. 템플릿을 통째로 복사해 초안을 먼저 저장하고 ID를 일괄 치환하면, **작성 중인 보고서가 완료로 판정**됩니다. | `report_template.md:67`, `CLAUDE.md:17`, `CLAUDE.md:89` | 템플릿 마커를 `<!-- REPORT-COMPLETE: (모든 섹션 작성 후 마지막에 기재) -->` 같은 비매칭 자리표시자로 바꾸고, `CLAUDE.md` §5에 "마커는 맨 마지막 쓰기에서만 기재" 명시 |
| B2 | **마커 없는 보고서가 이미 있을 때의 처리가 없음.** 미완료로 판정은 되지만, 기존 파일에 이어서 쓸지 새로 덮어쓸지 정해져 있지 않습니다. | `CLAUDE.md:43`, `CLAUDE.md:48` | "마커 없는 기존 보고서는 내용을 확인한 뒤 이어서 완성하고, §6에 '중단 후 재개' 사실을 기록" 규칙 추가 |
| B3 | **보완 차수 정렬.** "보완 차수 오름차순"을 문자열로 정렬하면 `-R10`이 `-R2`보다 앞에 옵니다. | `CLAUDE.md:42` | "차수는 숫자로 정렬"이라고 명시 |
| B4 | **B안과 사용자 직접 지시의 충돌.** B안은 채팅에서 기획 결정을 하지 말라고 합니다. 그러나 사용자가 실무진 채팅에 직접 답을 주는 경우(예: 이번 세션처럼 사용자가 직접 트리거)의 처리가 없습니다. 사용자 전역 지침(`~/.claude/CLAUDE.md`)은 "모호하면 사용자에게 질의"를 요구하므로 우선순위도 모호합니다. | `CLAUDE.md:73-76`, `_ai_hub/00_plan/DECISION_LOG.md:25` | "사용자가 실무진 채팅에서 직접 결정을 준 경우 그 결정을 따르되, 보고서 §6에 원문을 인용해 Gemini가 `DECISION_LOG`에 반영하게 한다" 규칙 추가 |

#### (C) `DECISION_LOG.md` 타당성 및 누락

| # | 이슈 | 근거(파일:줄) | 권고 |
| :--- | :--- | :--- | :--- |
| C1 | **`DEC-04`(GPT.md 채택)의 대가가 기록되지 않음.** Codex는 `AGENTS.md`만 자동 로드합니다. `GPT.md`는 세션마다 수동 주입해야 하고, 컨텍스트 압축 뒤 지침이 사라질 위험이 있습니다. 이 위험과 완화책(예: 트리거마다 `GPT.md` 재열람 규칙, 또는 `GPT.md`를 가리키는 1줄짜리 `AGENTS.md`)이 기록되어 있지 않습니다. | `DECISION_LOG.md:22` | `DEC-04`에 리스크와 완화책을 추가 기록 |
| C2 | **`DEC-10`의 전제 보정 필요.** Claude Code에도 `superpowers`가 있고, **`codex` 플러그인(v1.0.6)이 있어 Claude가 Codex CLI에 작업을 위임할 수 있습니다.** 브라우저 도구(`chrome-devtools` MCP, 앱 내장 브라우저)도 있습니다. "이종 툴킷" 구분은 부분적으로만 맞습니다. Claude가 Codex에 직접 위임하면 허브 프로토콜(Gemini 단일 창구)을 우회하게 되므로, 허용 여부를 결정해야 합니다. | `DECISION_LOG.md:28` | `DEC-12` 후보: "실무진 간 직접 위임(Claude→Codex CLI 등) 금지 또는 지시서 명시 시에만 허용" |
| C3 | **결정 기록 누락.** ① `ECC 활용 등급`(NONE/LIGHT/STRICT) 도입은 `AI_DISPATCH_POLICY`에만 있고 DEC 항목이 없습니다. ② "훅 개입 시 근거 제시 후 통과" 운영 원칙(`CLAUDE.md:67`)에 대응하는 DEC가 없습니다. ③ `DEC-08`은 동기화 폴더 밖 사용을 권장하지만, 테스트 폴더는 여전히 OneDrive 안에 있습니다. 이를 수용한 예외라는 기록이 없습니다. | `DECISION_LOG.md:26-29`, `AI_DISPATCH_POLICY.md:23-31` | DEC 3건(ECC 등급 / 훅 운영 / 테스트 폴더 OneDrive 예외 수용) 추가 |

- **이상 없음으로 확인한 항목:**
  - 통일 상태 사전이 `GEMINI.md:68-72`, `CLAUDE.md:86`, `report_template.md:4`에서 일치합니다.
  - 경로 권한 3단 구조가 `task_template.md:24-34`와 `GEMINI.md:36`에서 일치합니다.
  - ECC 설치 안내(`CLAUDE.md:15`)가 실제 마켓플레이스 등록값(`affaan-m/ECC.git`, `ecc@ecc`)과 일치합니다.
  - Git 초기화(`DEC-08`)가 실제로 적용되어 있습니다(HEAD `7b514fa`).

---

### 4-2. [REQ-2] Claude Code 기설치 인벤토리 (`AI_CAPABILITIES.md` 이관용)

> 모든 항목은 로컬 설정·디렉터리 조회로 확인한 것입니다(조회 경로는 §5). 비밀값이 들어 있는 `~/.claude/.credentials.json`은 열람하지 않았고, MCP는 이름·실행 형태만 기재했습니다.

#### A. 사용자 설치 플러그인 (`~/.claude/settings.json` `enabledPlugins` + `plugins/installed_plugins.json`)

| 분류 | 이름 | 설치 위치/출처 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 핵심 툴킷 | **ecc** (Everything Claude Code) v2.2.3 | `~/.claude/plugins/cache/ecc/ecc/2.2.3` / 마켓플레이스 `ecc` (git: `github.com/affaan-m/ECC`) | 스킬 328, 에이전트 72, 커맨드 99, 훅 28, 번들 MCP 1(세부는 표 B·C) |
| 교차 AI 연동 | **codex** (`codex@openai-codex`) v1.0.6 | `plugins/cache/openai-codex/codex/1.0.6` / GitHub `openai/codex-plugin-cc` | Claude에서 Codex CLI로 리뷰·위임. 커맨드 `review`, `adversarial-review`, `rescue`, `transfer`, `status`, `result`, `cancel`, `setup` / 에이전트 `codex-rescue` / 스킬 3 / 훅(SessionStart·SessionEnd·Stop 리뷰 게이트) |
| GUI→CLI 도구 | **cli-anything** (rev `34f519533bc1`) | `plugins/cache/cli-anything/...` / GitHub `HKUDS/CLI-Anything` | GUI 앱용 상태 유지형 CLI 하네스 생성. 커맨드 `cli-anything`, `list`, `refine`, `test`, `validate` |
| 로컬 플러그인(비활성 추정) | **codex2claude** v0.1.0 | `~/.claude/plugins/codex2claude` (GitHub `MisterBrookT/codex2claude`) | Codex 세션을 Claude Code로 가져와 재개(`import-codex`). `enabledPlugins`에는 없음 |

#### B. ECC 구성요소 요약 (`plugins/cache/ecc/ecc/2.2.3`)

| 분류 | 이름 | 설치 위치/출처 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| ECC 커맨드(99) | 품질 게이트: `/code-review`, `/build-fix`, `/security-scan`(AgentShield), `/quality-gate`, `/test-coverage`, `/refactor-clean` | `ecc/commands/` | 코드 리뷰, 빌드 복구, 보안 스캔, 커버리지 점검 |
| ECC 커맨드 | 언어별 빌드·리뷰·테스트: `/go-*`, `/cpp-*`, `/kotlin-*`, `/rust-*`, `/flutter-*`, `/react-*`, `/python-review`, `/vue-review`, `/fastapi-review`, `/gradle-build` | 〃 | 언어별 TDD·리뷰·빌드 수정 |
| ECC 커맨드 | 계획·오케스트레이션: `/plan`, `/plan-prd`, `/prp-*`, `/multi-*`, `/orch-*`, `/gan-build`, `/gan-design`, `/santa-loop`, `/loop-start`, `/loop-status` | 〃 | 세부 구현 계획, PRD, 다중 모델 워크플로우 |
| ECC 커맨드 | 세션·학습·운영: `/save-session`, `/resume-session`, `/checkpoint`, `/learn`, `/evolve`, `/instinct-*`, `/hookify*`, `/harness-audit`, `/cost-report`, `/epic-*`, `/pr`, `/jira` | 〃 | 세션 저장·복원, 패턴 학습, 훅 규칙 생성, 비용 보고, 이슈·PR 운영 |
| ECC 에이전트(72) | 리뷰어 약 25종: `code-reviewer`, `security-reviewer`, `typescript/python/go/rust/java/kotlin/cpp/csharp/react/vue/django/fastapi/flutter…-reviewer`, `database-reviewer` 등 | `ecc/agents/` | 언어·프레임워크별 정밀 리뷰 |
| ECC 에이전트 | 빌드 리졸버 약 12종: `build-error-resolver`, `go/rust/java/kotlin/cpp/react/django/pytorch/swift/dart-build-resolver` 등 | 〃 | 빌드·타입 오류를 최소 diff로 복구 |
| ECC 에이전트 | 설계·분석: `architect`, `code-architect`, `planner`, `code-explorer`, `spec-miner`, `type-design-analyzer`, `silent-failure-hunter`, `performance-optimizer` | 〃 | 아키텍처, 실행 경로 분석, 숨은 실패 탐지 |
| ECC 에이전트 | 테스트·품질: `tdd-guide`, `e2e-runner`, `pr-test-analyzer`, `refactor-cleaner`, `code-simplifier`, `doc-updater`, `gan-planner/generator/evaluator`, `agent-evaluator` | 〃 | TDD 강제, E2E, 테스트 커버리지 분석, 반복 개선 루프 |
| ECC 에이전트 | 기타 도메인: `healthcare-reviewer`, `network-*`, `homelab-architect`, `opensource-*`, `seo-specialist`, `marketing-agent`, `chief-of-staff`, `a11y-architect` 등 | 〃 | 특수 도메인 |
| ECC 스킬(328) | 언어·프레임워크 패턴(약 100+): `*-patterns`, `*-testing`, `*-security`, `*-verification`(Django, Spring Boot, Laravel, Quarkus, Go, Rust, Kotlin, Swift, React, Vue, Nuxt, Next.js 등) | `ecc/skills/` | 프레임워크별 모범 사례 |
| ECC 스킬 | 품질·검증: `tdd-workflow`, `verification-loop`, `e2e-testing`, `browser-qa`, `security-review`, `production-audit`, `delivery-gate`, `santa-method`, `council` | 〃 | 검증 루프, 다중 검토, 출시 게이트 |
| ECC 스킬 | 에이전트 운영: `autonomous-loops`, `team-agent-orchestration`, `dmux-workflows`, `parallel-execution-optimizer`, `context-budget`, `strategic-compact`, `gateguard`, `safety-guard` | 〃 | 병렬 에이전트·컨텍스트 관리, 안전장치 |
| ECC 스킬 | 문서·리서치·콘텐츠: `deep-research`, `documentation-lookup`, `article-writing`, `frontend-slides`, `market-research`, `seo`, `brand-voice` 등 | 〃 | 리서치·문서·마케팅 산출물 |
| ECC 스킬 | 도메인 특화: healthcare(HIPAA, EMR), 물류·공급망, 네트워크, 금융·DeFi, ML(PyTorch, MLE), 과학 DB(PubMed, OpenAlex) 등 | 〃 | 특수 도메인 지식 |

#### C. 훅 (활성 훅 출처: ECC 번들 + 플러그인 번들. 사용자 `settings.json`에는 `hooks` 키 없음)

| 분류 | 이름 | 설치 위치/출처 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| PreToolUse 훅 | `gateguard-fact-force` (Bash·PowerShell / Edit·Write) | ECC `hooks/hooks.json` → `scripts/hooks/gateguard-fact-force.js` | 첫 셸 실행, 위험 판정 명령, 새 파일 생성 전에 사실 확인(목적·롤백·사용자 지시 인용)을 요구하는 **Fact-Forcing Gate** |
| PreToolUse 훅 | `pre-bash-dispatcher`, `doc-file-warning`, `suggest-compact`, `observe`, `governance-capture`, `config-protection`, `mcp-health-check`, `hookify-runtime` | 〃 | 셸 명령 검사, 문서 파일 생성 경고, 컴팩트 제안, 관찰 로그, 거버넌스 기록, **설정 파일 보호**, MCP 상태 점검, hookify 규칙 실행 |
| UserPromptSubmit 훅 | `hookify-runtime`, `context-gate` | 〃 | 프롬프트 단계 규칙·컨텍스트 게이트 |
| PreCompact / SessionStart 훅 | `pre-compact`, `session-start-bootstrap`, `plan-canvas-sessions` | 〃 | 압축 전 상태 보존, 세션 시작 컨텍스트 로드 |
| PostToolUse(Failure) 훅 | `posttooluse-dispatcher`, `mcp-health-check`, `skill-run-tracker` | 〃 | 도구 실행 후 처리, MCP·스킬 실패 추적 |
| Stop / SessionEnd 훅 | `hookify-runtime`, `plan-canvas-pending`, **`stop-format-typecheck`**, `check-console-log`, `session-end`, `evaluate-session`, `cost-tracker`, `desktop-notify`, `session-end-marker` | 〃 | **턴 종료 시 포맷·타입체크**, console.log 점검, 세션 평가, 비용 기록(`~/.claude/cost-tracker.log`), 데스크톱 알림 |
| 플러그인 훅 | `superpowers` SessionStart | 동기화 플러그인 `superpowers` `hooks/hooks.json` | 세션 시작 시 `using-superpowers` 스킬 주입(이번 세션 실측) |
| 플러그인 훅 | `codex` SessionStart·SessionEnd·Stop(`stop-review-gate-hook`) | `codex` 플러그인 `hooks/hooks.json` | Codex 세션 수명주기, 선택형 종료 시 리뷰 게이트 |
| 플러그인 훅 | `trans` UserPromptSubmit·SessionEnd | 동기화 플러그인 `trans` | 세션 전사본 색인·재개 |

#### D. 계정 동기화 플러그인 (`~/.claude/plugins/synced/<계정ID>/`, claude.ai 계정/조직 동기화)

| 분류 | 이름 | 설치 위치/출처 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 개발 방법론 | **superpowers** v7.0.2 | synced (작성자 Jesse Vincent) | brainstorming, TDD, systematic-debugging, writing/executing-plans, git-worktrees, subagent-driven-development, verification-before-completion 등 |
| UI | **frontend-design** v1.1.1 | synced (Anthropic) | UI/UX 구현 디자인 스킬 |
| 디자인 | **design** v1.2.0 / **design-skills** v1.0.0 | synced (Anthropic / Carlos Cuellar) | 디자인 비평, 디자인 시스템, UX 카피, 접근성 감사, 사용자 리서치 등 |
| 데이터 | **data** v1.1.0 | synced (Anthropic) | SQL 작성, 데이터 탐색, 시각화·대시보드, 통계 분석 (일부 커넥터는 인증 필요) |
| 마케팅 | **marketing** v1.2.0 | synced (Anthropic) | 콘텐츠 작성, 캠페인 계획, SEO 감사, 성과 보고 |
| 설정 추천 | **claude-code-setup** v1.0.1 | synced (Anthropic) | 코드베이스를 분석해 훅·스킬·MCP 자동화 추천 |
| 세션 관리 | **codeman** v1.47.0 | synced (Ark0N) | 자체 호스팅 에이전트 세션 매니저 제어 |
| 세션 검색 | **trans** v1.0.0 | synced (Scotlight) | 과거 세션 전사본 재개, 세션 간 의미 검색 (MCP 도구 `trans_*`) |

#### E. 사용자·동기화 스킬

| 분류 | 이름 | 설치 위치/출처 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 사용자 스킬 | `doc-coauthoring`, `embedded-systems`, `tinkercad-circuits`, `systematic-debugging`(※ `skillOverrides`로 `off`) | `~/.claude/skills/` | 문서 공저, 임베디드 펌웨어(STM32·FreeRTOS), Tinkercad 회로 구축·시뮬레이션 |
| 동기화 스킬(13) | `pdf`, `docx`, `xlsx`, `pptx`, `deep-research`, `docs`, `google-workspace`, `skill-creator`, `built-in-browser`, `chrome-browser`, `computer-use`, `import-memory`, `morning` | `~/.claude/skills/synced/<계정ID>/` | 오피스 문서 생성·편집, 심층 리서치, Google Workspace, 브라우저·컴퓨터 제어 |

#### F. MCP 서버

| 분류 | 이름 | 설치 위치/출처 | 핵심 기능 요약 |
| :--- | :--- | :--- | :--- |
| 사용자 MCP(stdio) | **headroom** | `~/.claude.json` `mcpServers` (Python 실행 파일) | 컨텍스트 압축·조회·통계(`headroom_compress/retrieve/stats`) |
| 사용자 MCP(stdio) | **fusion360** | `~/.claude.json` (Node) | Autodesk Fusion 360 설계 조회·파라미터 수정·컷아웃 생성·간극 측정 |
| 사용자 MCP(stdio) | **tinkercad-circuits** | `~/.claude.json` (Node) | Tinkercad 회로 구성·코드 주입·시뮬레이션 |
| 플러그인 번들 MCP | **chrome-devtools** | ECC `.mcp.json` | Chrome DevTools 자동화(스크린샷, 콘솔·네트워크, Lighthouse, 성능 트레이스) |
| 참고(앱·계정 제공, 로컬 설정 파일 아님) | 앱 내장 브라우저, Claude in Chrome, computer-use, claude-artifacts, Google(Gmail·Drive·Calendar·Sheets·Docs) 커넥터, scheduled-tasks 등 | Claude 데스크톱 앱/claude.ai 계정 커넥터 (현재 세션 도구 목록에서 확인) | 앱 환경 의존 기능. 다른 PC나 CLI 환경에서는 없을 수 있으므로 `AI_CAPABILITIES.md`에 "앱 의존"으로 분리 표기 권장 |

- 프로젝트 전용 설정: 프로젝트 루트에 `.claude/` 폴더가 없고, `~/.claude.json`에 이 프로젝트 전용 `mcpServers`도 없습니다.

---

### 4-3. [REQ-3] 설치 플러그인 기반 역할·업무 배분 제안

#### (A) 역할 제안 (도구 1:1 매핑)

| # | 배정 업무 유형 | 사용 도구(§4-2 표) | 권장 ECC 등급 | 워크플로우 |
| :--- | :--- | :--- | :--- | :--- |
| P1 | **언어별 정밀 코드 감사**(Codex 구현물 교차검증) | ECC 에이전트 `security-reviewer`, `<언어>-reviewer`, `silent-failure-hunter` + `/security-scan` (표 B) | `STRICT` | 지시서에 대상 경로와 언어 명시 → 언어 리뷰어와 보안 스캔 실행 → 발견 사항을 심각도 순으로 §4에 표로 기록 |
| P2 | **TDD 기반 핵심 모듈 구현** | ECC `tdd-workflow` 스킬 / `tdd-guide` 에이전트 / 언어별 `/*-test` (표 B), `superpowers:test-driven-development` (표 D) | `STRICT` | 실패 테스트 → 구현 → 통과 증빙(명령·종료코드·건수)을 §5에 기록. `/tdd` 대신 실재하는 도구명으로 지시 |
| P3 | **빌드·타입 오류 복구** | ECC `/build-fix`, `*-build-resolver` 에이전트 (표 B) | `LIGHT`~`STRICT` | 최소 diff 원칙. lock 파일·의존성 변경이 필요하면 §6에 요청(단독 지시서로 전환) |
| P4 | **Codex에 2차 의견 요청(적대적 리뷰)** | `codex` 플러그인 `/codex:adversarial-review`, `/codex:review` (표 A) | `LIGHT` | **지시서에서 명시 허용할 때만** 사용. 같은 폴더에서 Codex 앱이 작업 중이면 금지(아래 W1) |
| P5 | **UI·디자인 산출물 및 브라우저 검증** | `frontend-design`, `design`(접근성·비평) (표 D), `chrome-devtools` MCP (표 F) | `LIGHT` | 화면 구현 → 콘솔·Lighthouse 점검 → 스크린샷 증빙. Codex Playwright E2E와 역할을 나눔(Claude=정적·접근성·성능, Codex=E2E 회귀) |
| P6 | **문서형 산출물·셋업 키트 문서화** | `docx`, `pdf`, `xlsx`, `pptx`, `doc-coauthoring` (표 E), ECC `doc-updater` (표 B) | `NONE`~`LIGHT` | `README_SETUP.md` 등 키트 최종 문서, 보고용 문서 생성 |
| P7 | **하드웨어·CAD 연계 작업** (해당 프로젝트에 한함) | `fusion360`, `tinkercad-circuits` MCP, `embedded-systems`/`tinkercad-circuits` 스킬 (표 E·F) | `LIGHT` | Claude 전용 고유 역량. Codex에는 없는 영역이므로 Claude 단독 배정 |

#### (B) 병렬 실행 시 주의사항

| # | 주의 포인트 | 관련 도구 | 방지 규칙 |
| :--- | :--- | :--- | :--- |
| W1 | **Claude→Codex CLI 위임 시 이중 실행.** Codex 앱이 같은 폴더에서 작업하는 동안 `codex` 플러그인으로 Codex CLI를 돌리면 같은 저장소에 두 Codex가 동시에 씁니다. | `codex` 플러그인 | 병렬 라운드에서는 `codex:rescue`·`transfer` 등 쓰기 가능한 위임 금지. 리뷰(읽기 전용)도 지시서에서 명시 허용할 때만 사용 |
| W2 | **Stop 훅의 자동 포맷·타입체크.** `stop-format-typecheck`가 턴 종료 시 편집한 파일을 포맷하거나 검사합니다. 실행 범위가 허용 경로 밖으로 번지면 범위 위반이 됩니다. | ECC 훅 | STRICT 구현 작업 전에 이 훅의 대상 범위를 확인하는 단독 점검 작업을 한 번 수행하도록 권장. 보고서 §3의 `git status`로 범위 밖 변경 여부를 반드시 대조 |
| W3 | **`config-protection` 훅이 설정 파일 수정을 막음.** 단독 지시서로 루트 설정을 고치려 해도 차단될 수 있습니다. | ECC 훅 | 차단되면 우회하지 말고 §5에 기록하고 §6에 요청(사용자 판단) |
| W4 | **Fact-Forcing Gate로 인한 왕복 증가.** 이번 작업에서도 읽기 전용 PowerShell 명령이 "Destructive command"로 오탐되어 4회 차단되었습니다. 병렬 속도가 떨어지고 사용자 확인 부담이 생깁니다. | `gateguard-fact-force` | 읽기 조회는 Glob·Grep·Read 도구를 우선 사용. 오탐 패턴(`-replace` 등)을 보고해 Gemini가 훅 조정 단독 작업을 검토 |
| W5 | **git worktree 기능 사용 금지.** `superpowers:using-git-worktrees`, Claude Code 워크트리 기능은 Git 상태를 바꿉니다. | `superpowers` | `AI_DISPATCH_POLICY.md` §1-3의 Codex용 규칙을 Claude에도 동일하게 적용 |
| W6 | **세션 기록·비용 로그 파일은 사용자 영역에만 씀.** `cost-tracker`, `session-end`, `trans` 훅은 `~/.claude/` 아래에만 써서 프로젝트 충돌은 없습니다. 다만 이 파일들은 범위 증빙 대상이 아니라는 점을 명시해 두는 것이 좋습니다. | ECC·trans 훅 | 범위 증빙은 프로젝트 `git status`로만 판단 |
| W7 | **브라우저 도구의 포트 충돌.** Claude(`chrome-devtools`)와 Codex(Playwright)가 같은 dev 서버 포트나 디버깅 포트를 쓰면 충돌할 수 있습니다. | `chrome-devtools` MCP | 지시서에 실무진별 포트 지정 |

#### (C) 도구명 대조 결과

- P1~P7과 W1~W7에 나오는 도구명 전부를 §4-2의 표 A~F와 대조했고, 모두 존재합니다.
- 예외: `/tdd`는 존재하지 않음을 명시하기 위해서만 언급했습니다(§4-1 A1).

---

## 5. 실행·검증 결과, 사용 플러그인/훅 및 오류 로그

- **사용한 플러그인 / 스킬 / ECC / MCP:**
  - 해당 없음. `ECC 활용 등급: NONE`에 따라 ECC 서브에이전트와 스킬을 호출하지 않았고, 설치 목록 조회만 했습니다.
- **수행한 검증/테스트 (조회 경로·방법):**
  1. 지시서와 읽기 전용 문서 8개(`CLAUDE.md`, `GEMINI.md`, `STATUS.md`, `DECISION_LOG.md`, `AI_DISPATCH_POLICY.md`, `AI_CAPABILITIES.md`, 템플릿 2개)를 Read 도구로 전부 열람했습니다.
  2. `~/.claude/` 디렉터리 목록과 `~/.claude/plugins/` 하위(`installed_plugins.json`, `known_marketplaces.json`, `synced/`, `store/`, `data/`, `codex2claude/`)를 조회했습니다.
  3. `~/.claude/settings.json`은 PowerShell `ConvertFrom-Json`으로 키·`enabledPlugins`·`extraKnownMarketplaces`·`skillOverrides`만 출력했습니다. `env` 값은 출력하지 않았고, `env` 키 자체가 없었습니다.
  4. `~/.claude.json`에서 `mcpServers`의 이름·type·실행 파일 경로만 출력했습니다(인자·env는 출력 안 함). 프로젝트별 `mcpServers`는 없었습니다.
  5. ECC(`plugins/cache/ecc/ecc/2.2.3`):
     - `skills/` 디렉터리 수 328, `agents/*.md` 72, `commands/*.md` 99를 집계했습니다.
     - `hooks/hooks.json`을 파싱해 28개 항목을 이벤트·매처·스크립트명으로 정리했습니다(Grep).
     - `.mcp.json`의 서버명을 확인했고, `commands/`에서 `tdd.md`가 없고 `security-scan.md`에 AgentShield가 언급됨을 확인했습니다(Glob·Grep).
  6. 동기화 플러그인 9개의 `.claude-plugin/plugin.json`(name·version·description)과 `hooks/hooks.json`을 조회했습니다. `codex`·`cli-anything`의 `plugin.json`과 하위 폴더도 확인했습니다.
  7. 사용자 스킬 `~/.claude/skills/`와 동기화 스킬 목록을 조회했습니다.
  8. 범위 증빙: 작업 전 `git --no-optional-locks status --short`를 실행했고(작업 디렉터리 프로젝트 루트, 종료 코드 0, 출력 없음), 저장 후 같은 명령으로 재확인했습니다.
  9. 체크리스트 대조: 지시서 REQ 수 3, 보고 REQ 수 3.
- **발생한 오류/경고 및 훅 개입 내역:**
  - ECC `gateguard-fact-force`(PreToolUse:PowerShell)가 **읽기 전용** PowerShell 조회 명령 4회를 "Destructive command detected"로 차단했습니다. 출력 문자열을 가공하는 `-replace` 등에 반응한 오탐으로 추정됩니다.
  - 각 차단마다 수정·삭제 대상 없음, 롤백 불필요, 사용자 지시 원문("지시 진행해")을 채팅에 제시한 뒤 같은 명령을 재실행해 통과했습니다.
  - 같은 훅(PreToolUse:Write)이 보고서 최초 저장도 1회 차단했습니다. 중복 문서 없음, 참조 위치, 신규 생성 사유, 사용자 지시 원문을 제시한 뒤 재시도해 저장했습니다.
  - 오류로 인한 작업 영향은 없습니다.

---

## 6. 미완료 항목 · 모호성 질문 · 범위 외 요청 · 기획자(Gemini) 확인 필요 사항

- **미완료/부분완료 항목 및 재개 조건:** 해당 없음
- **모호성 질문 (Gemini → 사용자 중계용):**
  1. **실무진 간 직접 위임 허용 여부** (§4-1 C2, §4-3 W1)
     - (a) 전면 금지
     - (b) 읽기 전용 리뷰(`/codex:review`, `adversarial-review`)만 지시서에 명시할 때 허용
     - (c) 단독 라운드에서만 쓰기 위임까지 허용
     - 권장은 (b)입니다.
  2. **`AI_CAPABILITIES.md`에 앱·계정 의존 기능(내장 브라우저, Google 커넥터 등)을 등재할지 여부** (§4-2 F 참고 행)
     - (a) 별도 "앱 의존" 구획으로 등재
     - (b) 로컬 설치 항목만 등재
  3. **`codex2claude`(로컬에 있으나 `enabledPlugins`에 없음) 처리**
     - 등재 대상에서 제외할지, "비활성" 상태로 기록할지 결정이 필요합니다.
- **범위 외 수정 요청:** (모두 이번 작업의 수정 금지 경로라 반영하지 않음)
  - `CLAUDE.md:65`, `AI_DISPATCH_POLICY.md:31,40`
    - 필요 사유: 실재하지 않는 `/tdd` 명령 참조
    - 제안 변경: ECC `tdd-workflow` 스킬 / `tdd-guide` 에이전트 / 언어별 `/*-test`로 교체
    - 미적용 시 영향: `STRICT` 지시 수행 시 명령을 찾지 못해 혼선
  - `CLAUDE.md:88`, `task_template.md:64`
    - 제안 변경: `git --no-optional-locks status --short`로 통일(§4-1 A3)
  - `_ai_hub/templates/report_template.md:67`
    - 제안 변경: 완료 마커 자리표시자를 비매칭 문구로 교체하고, `CLAUDE.md` §5에 "마커는 마지막 쓰기에서만" 명시(§4-1 B1)
    - 미적용 시 영향: 작성 중인 보고서가 완료로 오판될 수 있음
  - `AI_CAPABILITIES.md` §2
    - 제안 변경: §4-2 표 A~F 반영, "환경 훅" 출처를 ECC 번들로 정정(§4-1 A4·A5)
  - `DECISION_LOG.md`
    - 제안 변경: `DEC-04` 리스크 보강, `DEC-10` 전제 보정, 신규 DEC 후보 4건 추가(직접 위임 정책, ECC 등급, 훅 운영, OneDrive 예외 수용)(§4-1 C1~C3)
- **주의사항 / 리스크 / 충돌 흔적:**
  - 충돌 흔적(예상치 못한 변경, 동기화 충돌 사본)은 발견되지 않았습니다.
  - 프로젝트가 여전히 OneDrive 동기화 폴더 안에 있습니다(`DEC-08` 권장과 다름).
  - ECC 훅의 오탐 차단(§5)은 병렬 실행 속도와 사용자 확인 부담에 영향을 줍니다.

<!-- REPORT-COMPLETE: TASK-003 -->
