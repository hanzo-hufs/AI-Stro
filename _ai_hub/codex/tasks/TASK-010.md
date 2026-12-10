# 지시서: [TASK-010] v4.0 키트 Codex 실측 검증 (서브에이전트 인벤토리 · 계약 SHA-256 CRLF 실측 · 큐 상한 시뮬레이션 · 교차 감사)

- **작업 ID:** `TASK-010`
- **지시서 버전:** `v1`
- **담당 AI:** `codex`
- **발행일:** 2026-12-10
- **우선순위:** `높음`
- **병렬 실행 여부:** `동시 진행 가능` (워크스페이스 쓰기 범위는 본 보고서 1건으로 격리됨)
- **선행 작업 / 의존성:** `v4` 브랜치 v4.0 키트 MVP 반영 완료 (충족됨)
- **권장 모델 / 추론 수준:** `GPT-6.2 Sol + high` *(사유: 실측 스크립트 실행·해시 비교·문서 정합성 교차 감사에 `Plus` 한도 대비 효율이 높음; 필요 시 `Astra + low/medium` 선택 가능)*
- **보완 대상 이전 보고서:** `해당 없음`
- **보고서 저장 경로:** `_ai_hub/codex/reports/TASK-010_report.md`

---

## 1. 작업 배경 및 목표

- **배경 / 이유:** `v4` 브랜치에 v4.0 키트 MVP(회사 조직도 2축 직교 `직책 × 부서`, 3단계 포지셔닝 스냅샷+루브릭, 기획 하청 5단계, 부서장 하위 에이전트 팬아웃 투명 보고, 비동기 개별 검수·미니 큐 상한 2건, `CONTRACTS.md` + Pre-Flight Check `P-1`~`P-5` + 무효화 `X-1`~`X-6`)를 모두 작성 완료했습니다. 릴리즈 전 Codex의 강점인 **무마찰 고속 실측 검증·수치 시뮬레이션·교차 감사**로 현장 결함을 선제 제거합니다.
- **목표:**
  1. `kit/adapters/adapter-codex.md` §6에 실측 반영할 **Codex 네이티브 서브에이전트 인벤토리** 및 `ChatGPT Plus` 모델 실가용 현황 확인
  2. Windows·OneDrive 환경에서 **계약 파일 SHA-256의 CRLF/LF 거짓 불일치 여부** 실측 검증
  3. **큐 상한 1·2·3별 유휴 시간·무효화 토큰 손실** 경량 시뮬레이션 수치 비교
  4. **v4.0 키트 전 파일 교차 감사**(내부 모순, 깨진 참조, 다운로드 스크립트·Pre-Flight·`X-1`~`X-6` 엣지케이스)
- **제외 범위 (Non-Goals):**
  - `START.md`, `README.md`, `.gitattributes`, `kit/*` 등 기존 워크스페이스 파일을 직접 수정하지 않습니다(감사 및 제안 문안 보고만 수행).
  - 워크스페이스에 임시 스크립트·테스트 파일·`package.json` 등을 남기지 않습니다(임시 실행은 `$env:TEMP` 사용 후 즉시 삭제).

---

## 2. 경로 권한 및 금지 명령 (병렬 충돌 방지)

- **읽기 전용 경로 (열람만 허용, 절대 수정 금지):**
  - `START.md`, `README.md`, `.gitattributes`, `kit/VERSION`
  - `kit/roles/ROLE_HEAD.md`, `kit/roles/ROLE_BODY.md`
  - `kit/adapters/adapter-gemini.md`, `kit/adapters/adapter-claude.md`, `kit/adapters/adapter-codex.md`
  - `kit/routers/router-GEMINI.md`, `kit/routers/router-CLAUDE.md`, `kit/routers/router-GPT.md`
  - `kit/templates/task_template.md`, `kit/templates/report_template.md`, `kit/templates/status_template.md`, `kit/templates/roster_template.md`, `kit/templates/contracts_template.md`, `kit/templates/charter_template.md`, `kit/templates/decision_log_template.md`
  - `GPT.md`, `_ai_hub/00_plan/DECISION_LOG.md`, `_ai_hub/00_plan/STATUS.md`, `_ai_hub/templates/report_template.md`
- **프로젝트 워크스페이스 생성/수정 허용 경로 (이 외 워크스페이스 쓰기 절대 금지):**
  - `_ai_hub/codex/reports/TASK-010_report.md`
- **사용자 전역 설정 허용 경로:**
  - `해당 없음` *(임시 실측 스크립트는 OS 임시 폴더 `$env:TEMP`에서만 실행 후 즉시 삭제)*
- **접근 금지 경로 (열람·수정 모두 금지):**
  - `_ai_hub/claude/`, `_ai_hub/gemini/`, `CLAUDE.md`, `GEMINI.md`
- **금지 명령:**
  - `npm install` / `pip install` 등 의존성 설치, `git commit` / `checkout` / `stash` / `reset` / 워크트리 생성, 저장소 전체 포매터 실행
  - *(예외 없는 절대 금지)* **다른 AI 모델이나 외부 AI CLI를 호출하는 모든 위임 실행 (`DEC-12`)**

---

## 3. 세부 요구사항 및 수용 기준 (누락 검증 기준)

> 착수 전 **모델 확인 게이트(`GPT-6.2 Sol + high`)**를 거친 뒤 단계를 세워 수행하고, 아래 `REQ-1` ~ `REQ-4`를 보고서 §2 체크리스트에 1:1로 매핑해 근거(`§번호` 또는 `파일경로:줄번호`)를 기재하세요.

- **`REQ-1` (Codex 네이티브 서브에이전트 인벤토리 실측 & `Plus` 모델 가용 확인):**
  - 현재 Codex 앱/세션 환경에서 실제로 사용 가능한 **네이티브 서브에이전트 / 병렬 에이전트 도구 유무·도구명·모델 상속 지원 여부·제약 사항**을 사실 그대로 확인합니다 *(미지원 또는 현재 세션 미노출이면 추측하지 말고 `미지원/미노출`로 투명 기록)*.
  - 아울러 현재 `ChatGPT Plus` Codex 환경에서 `GPT-6.2 Sol` / `Astra` 등 모델 가용 현황(세션 내 확인 가능한 범위; 확인 불가 시 `앱 설정값, 세션 내 미확인`)을 기록합니다.
  - 이를 바탕으로 `kit/adapters/adapter-codex.md` §6에 바로 복사해 넣을 수 있는 **실측 기반 완성 문안**을 보고서 §4-1에 작성합니다.
  - **수용 기준:** ① 실측 인벤토리 표(도구명/권한/제약 또는 미노출 확인 근거) + ② `adapter-codex.md` §6 교체용 완성 문안.
  - **확인 방법:** 추정 문구 없이 실제 세션 도구·CLI 확인 결과와 일치하는지 대조.

- **`REQ-2` (Windows·OneDrive 환경 계약 파일 SHA-256 CRLF/LF 실측 검증):**
  - `$env:TEMP`에 일회성 임시 폴더를 만들어 동일한 계약 텍스트를 `LF(\n)` 파일과 `CRLF(\r\n)` 파일로 저장하고, PowerShell `(Get-FileHash -Algorithm SHA256 -LiteralPath ...).Hash.ToLowerInvariant()`와 `sha256sum`(또는 Python `hashlib.sha256`, `git hash-object` 등) 출력을 **실제 실행해 비교**합니다.
  - 또한 임시 Git 저장소에서 `.gitattributes`의 `contracts/** text eol=lf` 규칙과 `core.autocrlf=true` 환경 조합이 체크아웃/재생성 시 해시 일치를 보장하는지(또는 로컬 도구로 직접 LF 아닌 CRLF로 저장했을 때 어떤 주의가 필요한지) 실측 검증한 뒤 임시 폴더를 완전히 삭제합니다.
  - **수용 기준:** 실제 실행 명령, 종료 코드, LF vs CRLF 해시 실측값, `contracts/** text eol=lf`의 실제 방어 범위와 남은 엣지케이스(예: 에디터/PowerShell `Set-Content`가 CRLF로 저장하는 경우) 및 `CONTRACTS.md`/`ROLE_BODY.md` 보완 권고를 §4-2에 기재.
  - **확인 방법:** 실행 로그·종료코드·임시 폴더 삭제 확인(`Test-Path` = `False`).

- **`REQ-3` (대기열 상한 1·2·3별 유휴 시간 · 무효화 손실 경량 시뮬레이션):**
  - `$env:TEMP`에서 결정론적 시드(예: `seed=42`)를 사용한 경량 시뮬레이션 스크립트(Python 또는 PowerShell)를 실행해 **Body당 대기열 상한 `Cap=1`(순수 A안) vs `Cap=2`(v4.0 기본: 진행 1 + 대기 1) vs `Cap=3`**을 비교합니다.
  - 시나리오 변수 예: S/M 작업 분포, 계약 변동(무효화) 확률(예: 10%·25%), Pre-Flight 방어 유무에 따른 ① 총 완료 시간(makespan) ② Body 평균 유휴율 ③ 무효화된 대기 작업 수 및 낭비 토큰(작업 단위) 비교. 실행 후 임시 스크립트 삭제.
  - **수용 기준:** 시뮬레이션 조건·시드·실행 종료코드·`Cap=1/2/3` 비교 표 및 v4.0 기본값(`Cap=2`, `D0`/`D1` 한정) 타당성/조정 제안을 §4-3에 기재.
  - **확인 방법:** 재현 가능한 파라미터·실측 출력·임시 파일 잔여 0건 확인.

- **`REQ-4` (v4.0 키트 전 파일 교차 감사):**
  - `START.md`, `README.md`, `.gitattributes`, `kit/VERSION`, `kit/roles/*`, `kit/routers/*`, `kit/adapters/*`, `kit/templates/*` 전체를 교차 점검하여 아래 항목을 감사합니다:
    1. 파일 간 용어·필드·상태 사전·경로 참조 불일치(예: `START.md` 다운로드 검증 목록 vs 실제 `kit/` 파일, `ROLE_HEAD.md` vs `ROLE_BODY.md` vs `task_template.md`/`report_template.md`/`status_template.md`/`contracts_template.md` 헤더·규칙 일치)
    2. `START.md` PowerShell / POSIX 다운로드 스크립트 구문·정규식(`^v4\.\d+(\.\d+)?$`)·예외 처리 오류 여부(PowerShell 파서 검사 가능 시 실행)
    3. Pre-Flight Check(`P-1`~`P-5`), 무효화 전파(`X-1`~`X-6`), 팬아웃 규칙(`G-1`~`G-7`) 간 사각지대나 교착(deadlock) 가능성
  - **수용 기준:** 심각도(`Critical`/`High`/`Medium`/`Low`)별 감사 결과표(정확한 `파일:줄` 근거 + 최소 수정안)를 §4-4에 기재(결함 없으면 항목별 `이상 없음` + 대조 근거 기재).
  - **확인 방법:** 모든 지적 사항에 실제 파일명과 줄번호 근거 존재 여부 대조.

---

## 4. 기대 산출물 목록 (Deliverables)

| 산출물 경로 | 형식 | 대응 REQ | 비고 |
| :--- | :--- | :--- | :--- |
| `_ai_hub/codex/reports/TASK-010_report.md` | Markdown | `REQ-1` ~ `REQ-4` | 실행 모델 3필드 + 마지막 줄 완료 마커 필수 |

---

## 5. 완료 조건 및 모호성·예외 처리 규칙

- 모든 내용은 **한국어**로 작성합니다(코드 식별자·경로·명령어·고유 기술 용어만 원문 유지).
- 샌드박스/네트워크/명령 실행 제한으로 특정 실측이 막히면 우회하지 말고 정확한 오류·원인을 §5·§6에 기록합니다.
- 보고서는 `_ai_hub/templates/report_template.md`의 6개 섹션(§1~§6)과 **실행 모델 정보 3필드(지시서 권장 모델 / 실제 수행 모델·추론 수준 / 권장 대비 일치 여부)**를 모두 유지해 UTF-8로 저장하고, 템플릿 자리표시자 줄을 삭제한 뒤 **모든 작성 완료 후 마지막 쓰기에서 파일의 마지막 비어 있지 않은 줄에 `<!-- REPORT-COMPLETE: TASK-010 -->`를 기재**합니다.
- §3에 착수 HEAD와 저장 후 `git --no-optional-locks status --short` 기반 범위 준수 증빙을 포함하고, 저장 직후 보고서를 다시 읽어 자가 점검한 뒤 채팅창에 짧은 완료 안내를 출력합니다.
