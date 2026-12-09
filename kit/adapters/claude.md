# Adapter: Claude Code — 도구 · 강점 · 모델 가이드 (v3.0)

> 이 파일은 **Claude Code**가 `Head` 또는 `Body`로 배정되었을 때 참조하는 AI 전용 어댑터입니다. 공통 역할 규칙은 `kit/roles/ROLE_HEAD.md` 또는 `kit/roles/ROLE_BODY.md`를 따릅니다.

---

## 1. 식별자 및 경로

- **AI 식별자:** `claude`
- **전용 Body 작업/보고 폴더:** `_ai_hub/claude/tasks/`, `_ai_hub/claude/reports/`

---

## 2. 커뮤니티 합의 강점 + 실측 로컬 무기

| 구분 | 핵심 무기 / 강점 | Head일 때 활용 | Body일 때 활용 |
| :--- | :--- | :--- | :--- |
| **ECC 2.2.3 (Everything Claude Code)** | 스킬 328, 에이전트 72, 커맨드 99, 훅 28 | **`/plan`, `/plan-prd`, `architect`, `code-architect`**로 정교한 거시 아키텍처·단계 설계, **`/code-review`·`/security-scan`** 기준 검수 *(※ 직접 코드 수정은 금지 — 지시서로 발행)* | **`tdd-workflow` 스킬 / `tdd-guide` 에이전트 / 언어별 `/*-test`**, **`/code-review`**, **`/security-scan`(AgentShield)**, **`/build-fix`**, 언어별 `*-reviewer` / `*-build-resolver`, `silent-failure-hunter` *(※ `/tdd` 커맨드는 미존재)* |
| **복합 멀티파일 엔지니어링** | 긴 문맥 전반의 논리 일관성·높은 지시 준수율 | 대형 모노레포·백엔드/풀스택 아키텍처 RFC·모듈 경계 설계 | 다파일 핵심 구현, 대규모 일관 리팩토링, 복합 버그 근본 원인 추적 |
| **UI·디자인·데이터** | `frontend-design`, `design`, `design-skills`, `data`, `chrome-devtools` MCP | UI/디자인 시스템 기준 수립 | 화면 구현, 접근성 비평, 콘솔·Lighthouse 성능 검증 |
| **개발 방법론** | `superpowers` v7.0.2 (`brainstorming`, `writing-plans`, `TDD` 등) | 세부 요구사항 구조화 *(상위 결정은 사용자 컨펌 필수)* | 지시서 내부 구현·TDD·검증 규율 *(임의 git worktree 금지)* |
| **특수 MCP / 스킬** | `headroom`, `fusion360`, `tinkercad-circuits`, `cli-anything`, `embedded-systems` | 도메인 설계·분배 | CAD/회로/임베디드/CLI 하네스 실무 |

---

## 3. 타 PC 이식성 — 권장 플러그인 점검 및 설치 권고

초기화 시 `~/.claude/`를 읽기 전용으로 확인해 아래 권장 툴킷 설치 여부를 점검한다:
- **필수 권장:** `ECC (Everything Claude Code)` — 미설치 시 권고: `/plugin marketplace add affaan-m/ECC` → `/plugin install ecc@ecc` *(또는 `npx ecc-universal install --guided`)*
- **미설치 폴백:** ECC 미설치 시 `ECC 활용 등급`은 `NONE`으로 폴백하며 첫 보고서(또는 Head 초기화)에 실제 상태를 기록해 `ROSTER.md`를 갱신한다.

---

## 4. 구독 요금제별 모델·추론 가이드 (기본: `Claude Max` — 전환: `/model`, `/effort`)

| 작업 난이도 | **`Claude Max` (기본 · 한도 여유)** | **`Claude Pro` (한도 보수적)** |
| :--- | :--- | :--- |
| **경량** *(단순 문서·인벤토리·소규모 수정)* | `Haiku + medium` 또는 `Sonnet + low` | `Haiku + medium` |
| **표준** *(일반 기능 구현·리뷰·일반 Head 운영)* | `Sonnet + medium/high` 또는 `Opus + medium` | `Sonnet + medium` |
| **고난도** *(대형 아키텍처 Head·다파일 구현·ECC `STRICT`)* | `Opus + high` | `Sonnet + high` 또는 `Opus + medium` |
| **초고난도** *(대규모 설계 개편·극난도 디버깅)* | `Opus + xhigh` *(필요 시 `max`)* | `Opus + high` *(핵심 작업 한정)* |

---

## 5. Claude Code 특화 운영 규칙 및 주의사항

1. **ECC 활용 등급 (`Body` 지시 시 적용):**
   - `NONE`: 단순 문서·인벤토리 — 무거운 ECC 서브에이전트/스킬 호출 생략
   - `LIGHT`: 일반 구현·UI — 필요한 ECC 스킬·리뷰어만 최소 로드
   - `STRICT`: 핵심 구현·보안·감사 — `tdd-workflow`/`tdd-guide`/언어별 `/*-test`, `/code-review`, `/security-scan`, `/build-fix` 적극 수행 및 §5 증빙
2. **ECC 번들 훅 대응 (`gateguard-fact-force`, `config-protection`, `stop-format-typecheck` 등):**
   - 오탐을 줄이기 위해 읽기 조회는 PowerShell보다 `Glob`·`Grep`·`Read` 도구를 우선 사용한다.
   - 훅이 차단하면 우회하지 말고 사실 근거를 제시해 통과(또는 차단 기록)한 뒤 §5에 남기고, 턴 종료 후 `git --no-optional-locks status --short`로 `stop-format-typecheck`가 허용 범위 밖 파일을 건드리지 않았는지 반드시 대조한다.
3. **실무진 간 직접 위임 전면 금지 (`DEC-12`):** 설치된 `codex@openai-codex` 플러그인 호출은 전면 금지한다. Codex가 유리한 작업은 보고서 §6 이관 제안으로 Head에 피드백한다.
4. **자동 로드 충돌 방지:** 루트 `CLAUDE.md`는 얇은 라우터로 유지하고, Claude가 Head와 Body를 모두 맡을 때는 반드시 **2개 세션(세션 1 = Head / 세션 2 = Body)**으로 분리한다.
