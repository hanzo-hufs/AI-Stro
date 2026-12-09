# 지시서: [TASK-005] v3.0 동적 역할 아키텍처 및 ECC 정합성 심층 감사

- **작업 ID:** `TASK-005`
- **지시서 버전:** `v1`
- **담당 AI:** `claude`
- **발행일:** 2026-12-10
- **우선순위:** `높음`
- **병렬 실행 여부:** `동시 진행 가능` (워크스페이스 쓰기 범위는 본 보고서 1건으로 격리됨)
- **선행 작업 / 의존성:** `v3` 브랜치 Phase 2 초안 구축 완료 (충족됨)
- **권장 모델 / 추론 수준:** `Opus + high` *(사유: v3.0 동적 역할 아키텍처·자동 로드 충돌·2세션 분리·ECC 훅 간섭을 거시적으로 감사하는 고난도 설계 리뷰, Claude Max 한도 적합)*
- **ECC 활용 등급:** `LIGHT` *(설계·하네스·문서 거버넌스 감사 목적 — 설치된 ECC 2.2.3의 `architect` 에이전트, `agent-architecture-audit` / `agent-harness-construction` / `docs-governance` 스킬 등 실재하는 감사 도구를 선택적으로 활용해 분석 품질을 높이되, 불필요한 코드 빌드/포맷 훅 실행은 지양)*
- **보완 대상 이전 보고서:** `해당 없음`
- **보고서 저장 경로:** `_ai_hub/claude/reports/TASK-005_report.md`

---

## 1. 작업 배경 및 목표

- **배경 / 이유:** `v2.1`(고정 역할 체제: Gemini=Head / Claude·Codex=Body)을 `main`에 릴리즈한 뒤, `v3` 브랜치에서 **능동적 동적 역할 체제(`v3.0`)** 초안을 구축했습니다. v3.0은 어느 AI에나 `START.md` 1개만 올려 GitHub에서 최신 `kit/`을 내려받고, 이해도 80%↑ 집중 인터뷰를 거쳐 프로젝트 주제·요금제·강점에 맞게 Head/Body를 유동 편성하며, 동일 AI가 Head와 Body를 겸임할 때 **100% 2세션 분리**를 강제하는 구조입니다.
- **목표:** 실전 파일럿 테스트(Phase 4)와 `v3.0` 배포 전에 **Claude Code + ECC의 설계 감사 역량**으로 v3.0 구조의 모순·누락·자동 로드 충돌·ECC 훅 간섭·다운로드 엣지케이스를 빠짐없이 찾아 개선안을 확보합니다.
- **제외 범위 (Non-Goals):**
  - `README.md`, `START.md`, `kit/*` 등 v3.0 문서를 직접 수정하지 않습니다(감사 보고 및 구체적 수정안 제안만 수행).
  - 보고서 외 워크스페이스 파일 생성·수정 금지.

---

## 2. 경로 권한 및 금지 명령 (병렬 충돌 방지)

- **읽기 전용 경로 (열람만 허용, 절대 수정 금지):**
  - `README.md`, `START.md`
  - `kit/roles/ROLE_HEAD.md`, `kit/roles/ROLE_BODY.md`
  - `kit/adapters/gemini.md`, `kit/adapters/claude.md`, `kit/adapters/codex.md`
  - `kit/routers/GEMINI.md`, `kit/routers/CLAUDE.md`, `kit/routers/GPT.md`
  - `kit/templates/charter_template.md`, `kit/templates/roster_template.md`, `kit/templates/status_template.md`, `kit/templates/task_template.md`, `kit/templates/report_template.md`
  - `CLAUDE.md`, `_ai_hub/00_plan/STATUS.md`, `_ai_hub/00_plan/DECISION_LOG.md`
- **프로젝트 워크스페이스 생성/수정 허용 경로 (이 외 워크스페이스 쓰기 절대 금지):**
  - `_ai_hub/claude/reports/TASK-005_report.md`
- **사용자 전역 설정 허용 경로:**
  - `해당 없음`
- **접근 금지 경로 (열람·수정 모두 금지):**
  - `_ai_hub/codex/`, `_ai_hub/gemini/`, `GPT.md`
- **금지 명령:**
  - `npm install` / `pip install` 등 의존성 설치
  - `git commit`, `git checkout`, `git stash`, `git reset`, 워크트리 생성 등 Git 상태 변경 명령 (`git --no-optional-locks status --short` 등 읽기 조회만 허용)
  - 저장소 전체 포매터 실행
  - **상대 AI(Codex CLI 등)로의 직접 위임 호출 (`DEC-12` — `codex` 플러그인 호출 금지)**

---

## 3. 세부 요구사항 및 수용 기준 (누락 검증 기준)

> 착수 전 **모델 확인 게이트(`Opus + high`)**를 거친 뒤 내부 감사 단계를 세워 수행하고, 아래 `REQ-1` ~ `REQ-4`를 보고서 §2 체크리스트에 1:1로 매핑해 근거(`§번호` 또는 `파일경로:줄번호`)를 기재하세요.

- **`REQ-1` (v3.0 동적 역할 아키텍처 · 자동 로드 · 2세션 분리 · 3단 모호성 체계 감사):**
  - `README.md`, `START.md`, `kit/roles/*`, `kit/routers/*`, `kit/templates/*`를 검토해 다음 3가지를 정밀 감사하세요:
    1. 루트 얇은 라우터(`kit/routers/CLAUDE.md`, `GEMINI.md`, `GPT.md`)와 동적 역할 전환(`ROLE_HEAD` ↔ `ROLE_BODY`) 간 자동 로드 충돌·드리프트·누락 여부
    2. 동일 AI 2세션 100% 분리(`Head 세션 1` + `Body 세션 2`) 시 실무에서 발생할 수 있는 세션 혼선·파일 경합·인수인계 맹점
    3. 3단 모호성 임계치(`START.md` ≤20% / `ROLE_HEAD.md` ≤25% / `ROLE_BODY.md` ≤30%) 및 80%↑ 이해도 집중 인터뷰의 실효성·과잉 질문 위험·보완안
  - **수용 기준(Acceptance Criteria):** 위 3개 하위 항목 모두에 대해 구체적 진단(`파일:줄` 인용)과 실행 가능한 개선안(또는 이상 없음 근거)을 보고서 §4-1에 기재.
  - **확인 방법:** 각 발견 사항에 심각도(`높음`/`보통`/`낮음`)와 대상 `파일:줄` 포함 여부 대조.

- **`REQ-2` (ECC 관점의 `kit/adapters/claude.md` 및 Claude Head/Body 실무 정합성 감사):**
  - Claude Code가 **Head**로 선출되어 ECC(`/plan`, `/plan-prd`, `architect` 등)로 기획·분배·검수를 수행할 때와, **Body**로 구현·검증을 수행할 때 `kit/adapters/claude.md` · `ROLE_HEAD.md` · `ROLE_BODY.md` 간 충돌·누락을 점검하세요.
  - 특히 **28개 ECC 번들 훅**(`gateguard-fact-force`, `config-protection`, `doc-file-warning`, `stop-format-typecheck` 등)이 **Claude Head 세션**의 `_ai_hub/00_plan/*` 및 `tasks/TASK-XXX.md` 작성, 그리고 **Claude 2세션 동시 운용** 시 어떤 간섭/부작용을 일으킬 수 있는지 구체적으로 진단하고 완화책을 제시하세요.
  - **수용 기준(Acceptance Criteria):** Claude Head / Claude Body 양쪽 관점의 ECC 정합성 점검 결과 + 실제 ECC 훅 간섭 시나리오 최소 3건과 완화책을 보고서 §4-2에 기재.
  - **확인 방법:** 언급된 ECC 커맨드·에이전트·훅 명칭이 실제 설치된 ECC 2.2.3과 일치하는지 확인.

- **`REQ-3` (GitHub 다운로드 부트스트랩(`START.md` Step 1) 및 버전 선택 지표(`README.md`) 감사):**
  - `START.md` Step 1의 GitHub 다운로드 절차(`git ls-remote` + `curl.exe` + `Expand-Archive` + 임시파일 정리)와 `README.md`의 `v2.1` vs `v3.0` 버전 선택 지표의 엣지케이스를 점검하세요.
  - 점검 대상 예: `git` 미설치 환경, Windows/macOS 크로스 OS 호환, 태그 부재/프리릴리즈 태그 정렬, `v2.1` 선택 시 폴더 구조 차이(`kit/` 부재!), 기존 파일이 있는 프로젝트에 도입 시 루트 `CLAUDE.md`/`GEMINI.md` 덮어쓰기 위험, 샌드박스 폴백 명령의 정확성 등.
  - **수용 기준(Acceptance Criteria):** 발견된 엣지케이스 최소 4건과 각각의 구체적 수정 문안/대안을 보고서 §4-3에 기재.
  - **확인 방법:** 각 엣지케이스에 재현 조건과 수정 제안 포함 여부 대조.

- **`REQ-4` (Phase 4 실전 파일럿 테스트 사전 체크리스트 작성):**
  - Phase 4에서 **`Claude 세션1(Head) + Claude 세션2(Body) + Gemini(Body) + Codex(Body)`** 4세션 동시 실전 파일럿을 수행하기 전에 반드시 보완·준비해야 할 항목을 우선순위별(`필수 선행` / `권장`) 체크리스트로 정리하세요.
  - **수용 기준(Acceptance Criteria):** Phase 4 진입 전 필수 선행 조치와 파일럿에서 반드시 검증해야 할 핵심 테스트 항목(최소 5건)을 보고서 §4-4에 기재.
  - **확인 방법:** 체크리스트 각 항목이 관찰 가능한 통과 조건을 포함하는지 확인.

---

## 4. 기대 산출물 목록 (Deliverables)

| 산출물 경로 | 형식 | 대응 REQ | 비고 |
| :--- | :--- | :--- | :--- |
| `_ai_hub/claude/reports/TASK-005_report.md` | Markdown | `REQ-1` ~ `REQ-4` | v2.1 템플릿 준수 + 마지막 줄 완료 마커 필수 |

---

## 5. 완료 조건 및 모호성·예외 처리 규칙

- 모든 내용은 **한국어**로 작성합니다(코드 식별자·경로·명령어·고유 기술 용어만 원문 유지).
- **모호성(45% 임계치 — 현재 실행 중인 v2.1 `CLAUDE.md` 기준) 및 고위험 작업 발생 시:** 임의로 추정하지 말고 보고서 §6에 구조화 질문을 기록합니다.
- **상대 AI 이관 제안(`DEC-12`):** Codex(GPT)가 교차 감사하거나 검증하는 편이 유리한 항목(예: Codex 샌드박스 다운로드 실측 등)이 있으면 직접 호출하지 말고 보고서 §6 `상대 AI 이관/교차검증 제안`에 구체적으로 기록하세요.
- 보고서는 `_ai_hub/templates/report_template.md`의 6개 섹션(§1~§6)을 모두 유지해 UTF-8로 저장하고, 템플릿의 자리표시자 줄을 삭제한 뒤 **모든 작성 완료 후 마지막 쓰기에서 파일의 마지막 비어 있지 않은 줄에 `<!-- REPORT-COMPLETE: TASK-005 -->`를 기재**합니다.
- §3에 착수 HEAD와 저장 후 `git --no-optional-locks status --short` 기반 범위 준수 증빙을 포함하고, §5에 실제로 활용한 ECC 에이전트·스킬·훅 개입 내역을 기록한 뒤 저장 직후 보고서를 재열람해 자가 점검하고 채팅창에 짧은 완료 안내를 출력합니다.
