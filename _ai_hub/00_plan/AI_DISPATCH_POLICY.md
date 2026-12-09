# AI 업무 분배 및 플러그인·ECC 활용 방침서 (AI_DISPATCH_POLICY v2)

> **적용 환경:** Gemini(Antigravity, 기획자/PM) — Claude Code(실무진, **ECC 설치**) & Codex/GPT(실무진, **`superpowers` + `Playwright` 확장 예정**)
> **역량 원천 문서:** [AI_CAPABILITIES.md](./AI_CAPABILITIES.md) *(각 AI의 최신 설치 플러그인·스킬·MCP 목록 참조)*
> **관리 주체:** Gemini(기획자/PM) 단독 관리 (실무진은 읽기 전용)

---

## 1. 핵심 원칙: 기획 권한 통제와 플러그인 역량의 동적 활용

1. **상위 기획·의사결정은 Gemini + 사용자 단독 영역:**
   - Claude Code의 ECC `/plan`이나 Codex의 `superpowers` 내 `writing-plans`/`brainstorming` 기능은 전체 프로젝트 기획 변경이나 요구사항 확장에 사용하지 않는다.
   - 각 도구의 계획 기능은 오직 **발행된 지시서(`TASK-XXX.md`)의 허용 범위 내부에서 세부 구현 단계를 쪼개는 용도**로만 허용한다.
2. **플러그인 기반 동적 강점 분배:**
   - Gemini는 작업을 분배할 때 고정된 선입견이 아니라 **[AI_CAPABILITIES.md](./AI_CAPABILITIES.md)에 등재된 각 AI의 실제 설치 플러그인·스킬·MCP**를 확인해 가장 유리한 AI에 유연하게 배정한다.
   - 새 플러그인이 설치되면 해당 플러그인이 제공하는 고유 기능을 즉시 역할 분담표에 반영한다.
3. **병렬 실행 시 훅(Hook)·포매터·워크트리 격리:**
   - Claude Code의 ECC 훅(`PreToolUse` / `PostToolUse`)과 포매터는 **지시서의 `생성/수정 허용 경로` 내부 파일에만** 적용한다.
   - Codex의 `superpowers` 내 Git Worktree 기능(`using-git-worktrees`) 등 Git 상태를 바꾸는 기능은 **지시서에서 명시적으로 허용한 단독/격리 작업**에서만 사용하며, 일반 병렬 작업 중에는 금지 명령 규칙을 따른다.

---

## 2. Claude Code 전용 `ECC 활용 등급` 지정 기준

Gemini는 `_ai_hub/claude/tasks/TASK-XXX.md` 작성 시 작업 성격에 맞춰 아래 3단계 중 하나를 반드시 지정한다.

| 등급 | 적용 대상 작업 | Claude Code 행동 규칙 |
| :--- | :--- | :--- |
| **`NONE` (경량/미사용)** | 단순 문서 작성, 의견 수렴, 인벤토리 조사, 현황 분석 | ECC 서브에이전트·무거운 스킬 호출 생략, 빠르고 간결하게 수행 |
| **`LIGHT` (선택 활용)** | 일반 기능 구현, 특정 프레임워크/패턴 작업, 리팩토링 | 작업에 직접 필요한 ECC 스킬·서브에이전트만 선택적으로 최소 로드 |
| **`STRICT` (품질 게이트)** | 핵심 비즈니스 로직, TDD 개발, 보안 민감 코드, 복합 버그 수정, 최종 코드 감사 | `/tdd`, `/code-review`, 보안 점검(`AgentShield`), `/build-fix` 등 ECC 품질 게이트 적극 수행 후 실행·검증 증빙을 보고서 §5에 필수 기재 |

---

## 3. 3자 역량별 업무 배분 가이드 (플러그인 반영)

| 역할 / AI | 보유 핵심 플러그인·도구 | 우선 배정 영역 |
| :--- | :--- | :--- |
| **Gemini (기획자/PM/검수자)** | `Context7`, `EGM`, `CodeRabbit`, `multi-ai-pm`, `doc-coauthoring` | - 사용자 인터뷰·기획 확정·`DECISION_LOG.md` 관리<br>- `Context7` 기반 최신 공식 문서 반영 지시서 작성<br>- `EGM` 기반 기획서·설계·보고서 제3자 심층 리뷰<br>- `CodeRabbit` 기반 실무진 코드 최종 거버넌스 검수<br>- 실무진 §6 모호성 질문 중계 및 `-R1` 보완 지시 발행 |
| **Claude Code (실무진)** | `ECC`, `PreToolUse` 훅 *(+ `TASK-003` 보고 추가 플러그인)* | - 다파일 아키텍처 설계 및 일관된 대규모 리팩토링<br>- `ECC: STRICT` 기반 TDD 핵심 모듈 개발(`/tdd`)<br>- 보안 취약점 감사·정밀 코드 리뷰(`/code-review`)<br>- 복합 디버깅·근본 원인 분석 및 빌드 복구<br>- 규칙·명세·문서 빈틈 분석 및 구조화 |
| **Codex / GPT (실무진)** | `obra/superpowers`, `Playwright` *(+ `TASK-004` 보고 추가 플러그인)* | - 입출력·수용 기준이 명확한 독립 모듈 고속 병렬 구현<br>- `superpowers` 기반 체계적 단위 테스트·디버깅·검증 루프<br>- `Playwright` 기반 E2E 브라우저 테스트·UI 회귀·콘솔 오류 검증<br>- 유틸리티·스크립트·자동화·정형 스펙·기계적 증빙 점검 |

---

## 4. 고신뢰 3자 교차 검증(Cross-Review) 패턴

1. **Codex 구현 → Claude Code(+ECC `STRICT`) 감사:** 설계 일관성·보안 취약점·엣지케이스 정적 감사.
2. **Claude Code(+ECC) 구현 → Codex(+`superpowers`/`Playwright`) 역검증:** 호출 경로 회귀, 실제 테스트/브라우저 E2E 실행 증빙, 과잉 설계 단순화 검토.
3. **최종 게이트 (Gemini + `CodeRabbit` / `EGM`):** 두 실무진 보고서의 6대 항목 전수 검수 및 필요 시 `CodeRabbit`·`EGM`으로 최종 품질 확인.
4. **편향 방지 원칙:** 교차 검증 지시서에는 구현자의 "자기 결론"을 주지 않고 **원본 요구사항 + 대상 파일 경로 + 검증 기준**만 전달한다.

---

## 5. 공유 자원·비병렬 작업 배정 원칙

아래 작업은 절대 병렬로 동시 배정하지 않고 Gemini가 **단독(비병렬) 지시서**로 한쪽에만 순차 발행한다.
- 패키지 설치 및 의존성 매니페스트/lock 파일 수정 (`package.json`, `package-lock.json`, `pyproject.toml`, `requirements.txt` 등)
- 루트 공통 설정 파일 수정 (`tsconfig.json`, `.env.example`, 전역 린터/포매터 설정 등)
- Git 브랜치 전환·커밋·병합·리셋·스태시·워크트리 관리
- DB 마이그레이션 번호 생성 및 전역 코드젠
