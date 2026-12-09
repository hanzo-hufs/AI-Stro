# 지시서: [TASK-006] v3.0 GitHub 다운로드 스크립트 실측 검증 및 Codex 관점 교차 감사

- **작업 ID:** `TASK-006`
- **지시서 버전:** `v1`
- **담당 AI:** `codex`
- **발행일:** 2026-12-10
- **우선순위:** `높음`
- **병렬 실행 여부:** `동시 진행 가능` (워크스페이스 쓰기 범위는 본 보고서 1건으로 격리됨)
- **선행 작업 / 의존성:** `TASK-005` 검수완료 및 v3.0 1차 보완 반영 완료 (충족됨)
- **권장 모델 / 추론 수준:** `GPT-6.2 Sol + high` *(사유: PowerShell 다운로드 스크립트 실측 테스트, 태그/폴백 엣지케이스 검증 및 v3.0 Codex 어댑터 교차 감사에 Plus 한도 효율 최적)*
- **ECC 활용 등급:** `해당 없음(Codex)`
- **보완 대상 이전 보고서:** `해당 없음`
- **보고서 저장 경로:** `_ai_hub/codex/reports/TASK-006_report.md`

---

## 1. 작업 배경 및 목표

- **배경 / 이유:** `TASK-005`(Claude Code 감사)에서 적발된 핵심 결함(파일명 충돌, `START.md` 다운로드 404/버전 분기/덮어쓰기 위험, 2세션 점유 표식, 템플릿 단일화, 보고서 실행 모델 3필드 등)을 `v3` 브랜치에 모두 반영했습니다. Claude가 §6에서 **"새로 작성한 `START.md` 다운로드 명령(PowerShell/POSIX)과 엣지케이스는 실행 검증하지 않았으므로 Codex에 실측 검증 이관"**을 제안(`DEC-12`)하여 공식 지시서로 발행합니다.
- **목표:**
  1. `START.md` Step 1의 다운로드·태그 선택·배치·정리 PowerShell 명령(및 POSIX 명령 구문)을 프로젝트 외부 임시 폴더(`$env:TEMP`)에서 실제 실행·시뮬레이션해 오류·샌드박스 제약·엣지케이스를 실측 검증한다.
  2. v3.0 보완본 전체를 **Codex 관점**(Windows PowerShell, 샌드박스, 수동 주입 드리프트, Plus 한도, `Playwright`/`superpowers`, `IN-PROGRESS` 점유 표식, 보고서 모델 3필드)에서 교차 감사한다.
  3. Phase 4 4세션 파일럿(`Claude 세션1=Head + Claude 세션2=Body + Gemini=Body + Codex=Body`)에서 Codex Body가 수행할 검증 조건과 주의사항을 정리한다.
- **제외 범위 (Non-Goals):**
  - 프로젝트 워크스페이스 내 `START.md`, `README.md`, `kit/*` 파일을 직접 수정하지 않는다(검증·감사 및 수정 제안만 보고).
  - 프로젝트 워크스페이스 내부에 `.kit_tmp*` 등 임시 파일을 남기지 않는다(실행 테스트는 반드시 `$env:TEMP` 하위 격리 폴더에서 수행 후 정리).

---

## 2. 경로 권한 및 금지 명령 (병렬 충돌 방지)

- **읽기 전용 경로 (열람만 허용, 절대 수정 금지):**
  - `README.md`, `START.md`, `.gitattributes`, `.gitignore`, `kit/VERSION`
  - `kit/roles/ROLE_HEAD.md`, `kit/roles/ROLE_BODY.md`
  - `kit/adapters/adapter-codex.md`, `kit/adapters/adapter-gemini.md`, `kit/adapters/adapter-claude.md`
  - `kit/routers/router-GPT.md`, `kit/routers/router-GEMINI.md`, `kit/routers/router-CLAUDE.md`
  - `kit/templates/*` (6개 템플릿 전체)
  - `GPT.md`, `_ai_hub/00_plan/STATUS.md`, `_ai_hub/00_plan/DECISION_LOG.md`, `_ai_hub/templates/report_template.md`
- **프로젝트 워크스페이스 생성/수정 허용 경로 (이 외 워크스페이스 쓰기 절대 금지):**
  - `_ai_hub/codex/reports/TASK-006_report.md`
- **사용자 전역/임시 테스트 허용 경로 (`REQ-1` 실행 검증 목적 한정):**
  - `$env:TEMP\ai_connect_v3_test_*` (테스트 완료 후 삭제 정리 필수)
- **접근 금지 경로 (열람·수정 모두 금지):**
  - `_ai_hub/claude/`, `_ai_hub/gemini/`, `CLAUDE.md`
- **금지 명령:**
  - 프로젝트 워크스페이스에서의 `npm install` / `pip install` 등 의존성 설치
  - `git commit`, `git checkout`, `git stash`, `git reset`, 워크트리 생성 등 Git 상태 변경 명령 (`git --no-optional-locks status --short`, `git rev-parse HEAD`, `git ls-remote` 등 읽기 조회만 허용)
  - 다른 AI 모델이나 외부 AI CLI로의 직접 위임 호출 (`DEC-12`)

---

## 3. 세부 요구사항 및 수용 기준 (누락 검증 기준)

> 착수 전 **모델 확인 게이트(`GPT-6.2 Sol + high`)**를 거친 뒤 내부 실행 단계를 세워 수행하고, 아래 `REQ-1` ~ `REQ-3`을 보고서 §2 체크리스트에 1:1로 매핑해 근거(`§번호` 또는 `파일경로:줄번호`)를 기재하세요.

- **`REQ-1` (`START.md` Step 1 GitHub 다운로드·태그 선택 명령 실측 검증):**
  - `START.md` Step 1의 PowerShell 태그 선택·정규식·버전 정렬·다운로드·압축해제·`kit/` 검증·정리 로직을 `$env:TEMP` 격리 폴더에서 실측 검증하세요:
    1. **태그 정렬/필터링 단위 검증:** 로컬 모의 태그 배열(`v2.1`, `v3.0`, `v3.1-rc1`, `v3.2`, `v3.10`, `v4.0`)에 대해 `START.md`의 정규식·정렬 코드가 정확히 `v3.10`을 고르고 `v3.1-rc1`·`v4.0`을 제외하는지 실측
    2. **원격 저장소 조회 및 현재 상태 확인:** `git ls-remote --tags --refs https://github.com/hanzo-hufs/AI_Connect_TEST.git` 실행(또는 샌드박스 네트워크 차단 시 차단 오류·폴백 동작 실측) 및 현재 `v3.0` 태그 부재 상태에서 `v3.0` 폴백이 어떻게 동작하는지 확인
    3. **로컬 `v3` 브랜치 기준 압축/배치 시뮬레이션:** 현재 로컬 `v3` HEAD의 `git archive` 또는 로컬 복사본으로 `.gitattributes`의 `export-ignore`(`_ai_hub/`, `README_SETUP.md` 제외 여부)와 `Expand-Archive` → `kit/roles/ROLE_HEAD.md` 검증 → `Copy-Item` → `Remove-Item` 전 과정이 종료 코드 0으로 통과하는지 실측
    4. **POSIX (`macOS/Linux`) 명령 구문 점검:** `tar -xz --strip-components=1 "AI_Connect_TEST-${tag#v}/kit"`의 엣지케이스(예: `v3.0` → `AI_Connect_TEST-3.0/kit` 경로 일치 여부, 기존 폴더 존재 시 동작) 검토
  - **수용 기준(Acceptance Criteria):** 4개 하위 검증 각각의 실행 명령, 작업 디렉터리, 종료 코드, 실제 출력 요약 및 발견된 버그/개선 문안을 보고서 §4-1 및 §5에 증빙. (테스트 후 `$env:TEMP` 임시 폴더 삭제 확인 포함)
  - **확인 방법:** 모든 실측 항목에 종료 코드 및 실제 출력 근거 포함 여부 대조.

- **`REQ-2` (v3.0 보완본 Codex 관점 교차 감사):**
  - 보완된 `README.md`, `START.md`, `kit/roles/ROLE_HEAD.md`, `kit/roles/ROLE_BODY.md`, `kit/routers/router-GPT.md`, `kit/adapters/adapter-codex.md`, `kit/templates/*`(6종)를 Codex 실무진 관점에서 교차 감사하세요.
  - 중점 점검 항목: ① Windows PowerShell 및 Codex 샌드박스(네트워크·`CODEX_HOME`·`-LiteralPath`) 엣지케이스, ② `GPT.md` 수동 주입·문맥 축약 드리프트 방어, ③ `IN-PROGRESS` 점유 표식과 완료 마커의 파일 쓰기 원자성·중단 복구, ④ 새로 도입된 **보고서 실행 모델 정보 3필드**가 Codex 앱 환경에서 실제 기입 가능한지(세션 내 모델명·추론 수준 확인 가능 여부), ⑤ `adapter-codex.md`의 `Playwright`/`superpowers`/Plus 한도 규칙 정합성.
  - **수용 기준(Acceptance Criteria):** 위 5개 중점 항목 모두에 대해 구체적 진단(`파일:줄` 인용, 심각도 `높음`/`보통`/`낮음`)과 실행 가능한 수정안(또는 이상 없음 근거)을 보고서 §4-2에 기재.
  - **확인 방법:** 각 발견 항목에 심각도 및 `파일:줄` 인용 여부 대조.

- **`REQ-3` (Phase 4 4세션 파일럿 — Codex Body 실전 검증 가이드 정리):**
  - Phase 4(`Claude 세션1=Head + Claude 세션2=Body + Gemini=Body + Codex=Body`)에서 Codex Body가 안정적으로 수행할 **표준 검증 절차**(예: `Playwright MCP` 헤드리스 검증, 병렬 실행 중 `git status`에 타 AI 파일이 섞일 때의 증빙 표기, `IN-PROGRESS` 표식 → 최종 완료 마커 전환 체크리스트)를 1페이지 분량으로 간결히 정리하세요.
  - **수용 기준(Acceptance Criteria):** Phase 4 Codex Body 실행 체크리스트 최소 5개 항목(각 항목에 관찰 가능한 통과 기준 포함)을 보고서 §4-3에 기재.
  - **확인 방법:** 모든 체크리스트 항목이 재현 가능한 통과 조건을 가지는지 대조.

---

## 4. 기대 산출물 목록 (Deliverables)

| 산출물 경로 | 형식 | 대응 REQ | 비고 |
| :--- | :--- | :--- | :--- |
| `_ai_hub/codex/reports/TASK-006_report.md` | Markdown | `REQ-1` ~ `REQ-3` | v2.1 보완 템플릿(실행 모델 3필드 포함) + 마지막 줄 완료 마커 필수 |

---

## 5. 완료 조건 및 모호성·예외 처리 규칙

- 모든 내용은 **한국어**로 작성합니다(코드 식별자·경로·명령어·고유 기술 용어만 원문 유지).
- **모호성(45% 임계치 — 현재 실행 중인 v2.1 `GPT.md` 기준) · 샌드박스 차단 발생 시:** 임의로 추정·우회하지 말고 독립 수행 가능한 항목을 모두 완료한 뒤 제한된 항목을 `부분완료`/`미완료`로 두고 보고서 §6에 정확한 오류·선택지·수동 명령을 기록합니다.
- 보고서는 `_ai_hub/templates/report_template.md`의 6개 섹션(§1~§6)과 **실행 모델 정보 3필드(지시서 권장 모델 / 실제 수행 모델·추론 수준 / 권장 대비 일치 여부)**를 모두 유지해 UTF-8로 저장하고, 템플릿 자리표시자 줄을 삭제한 뒤 **모든 작성 완료 후 마지막 쓰기에서 파일의 마지막 비어 있지 않은 줄에 `<!-- REPORT-COMPLETE: TASK-006 -->`를 기재**합니다.
- §3에 착수 HEAD와 저장 후 `git --no-optional-locks status --short` 기반 범위 준수 증빙을 포함하고, 저장 직후 보고서를 다시 읽어 자가 점검한 뒤 채팅창에 짧은 완료 안내를 출력합니다.
