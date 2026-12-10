# 프로젝트 역할 편성표 (ROSTER)

> **관리 규칙:** 부트스트랩 시 최초 생성하며, 이후 **Head 세션만 수정**합니다.
> **절대 원칙 (세션 분리 원칙):** Head 세션과 Body 세션은 **100% 엄격 분리**합니다. 동일 AI가 Head와 Body를 함께 맡는 경우 반드시 **별도 세션(대화창 2개)**으로 분리 운영합니다.

- **적용 키트 버전:** `v3.0`
- **최종 업데이트:** YYYY-MM-DD
- **부트스트랩 AI:** `gemini` | `claude` | `codex`

---

## 1. 구독 요금제 · 토큰 예산 비중 · 모델 티어 프로필

> **토큰 균등 소비 원칙:** 특정 AI만 먼저 한도가 고갈되지 않도록 요금제별 상대 토큰 총량에 비례해 작업량을 배분합니다. 요금제나 잔여 한도가 바뀌면 Head가 이 표를 즉시 갱신합니다.

| AI | 현재 구독 요금제 | 상대 토큰 예산 | 권장 작업 비중 | 참조 어댑터 | 비고 (한도·운영 유의사항) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Claude Code** | `Claude Max` | **대 (High)** | **약 50~60%** | `kit/adapters/adapter-claude.md` | 여유 한도 최대 → 다파일 구현·반복 작업·2세션 주력 흡수 |
| **Gemini (Antigravity)** | `Gemini Pro` | **중 (Medium)** | **약 25~30%** | `kit/adapters/adapter-gemini.md` | 기획·리서치(`Context7`)·리뷰(`EGM`)·`NanoBanana` 에셋 |
| **Codex (GPT)** | `ChatGPT Plus` | **소 (Low)** | **약 15~25%** | `kit/adapters/adapter-codex.md` | 한도 절약 최우선 → `Playwright` E2E·정밀 증빙 등 고유 강점 집중 (`Sol` 기본) |

---

## 2. 확정 Head / Body 역할 배정표

> **표준 세션 이름 형식:** `[ <project_name> : <AI_name> / <Role> ]` (예: `[ PNP_FINANCE : Gemini / Body ]`)

| 역할 슬롯 | 배정 AI | 표준 세션 이름 | 세션 구분 | 세부 담당 영역 및 활용 핵심 무기 | 작업/보고 폴더 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Head (PM · 기획 · 검수)** | `<AI명>` | `[ <project_name> : <AI_name> / Head ]` | **세션 1 (Head 전용)** | 거시 기획(고감도 세부 컨펌), 지시서 발행, 6대 항목 전수 검수 | `_ai_hub/00_plan/` 단독 관리 |
| **Body 1** | `<AI명>` | `[ <project_name> : <AI_name> / Body ]` | **별도 세션 (Body 전용)** | `<세부 역할 및 활용 도구>` | `_ai_hub/<ai>/tasks/`, `reports/` |
| **Body 2** | `<AI명>` | `[ <project_name> : <AI_name> / Body ]` | **별도 세션 (Body 전용)** | `<세부 역할 및 활용 도구>` | `_ai_hub/<ai>/tasks/`, `reports/` |
| **Body 3** *(선택)* | `<AI명>` | `[ <project_name> : <AI_name> / Body ]` | **별도 세션 (Body 전용)** | `<세부 역할 및 활용 도구>` | `_ai_hub/<ai>/tasks/`, `reports/` |

---

## 3. 현재 PC 설치 플러그인 확인 상태 (타 PC 이식 시 갱신)

- **Gemini:** `Context7` / `EGM` / `CodeRabbit` / `multi-ai-pm` / `NanoBanana` *(확인 상태 기재)*
- **Claude Code:** `ECC` / `superpowers` / `frontend-design` / `chrome-devtools` MCP *(확인 상태 기재)*
- **Codex (GPT):** `superpowers` / `Playwright` MCP / `ECC` / `node_repl` *(확인 상태 기재)*
