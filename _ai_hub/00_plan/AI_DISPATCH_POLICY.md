# AI 업무 분배 및 플러그인·ECC·모델 활용 방침서 (AI_DISPATCH_POLICY v2.1)

> **역량 원천 문서:** [AI_CAPABILITIES.md](./AI_CAPABILITIES.md) *(각 AI의 최신 요금제·실측 플러그인·모델 티어 참조)*
> **관리 주체:** Gemini(기획자/PM) 단독 관리 (실무진은 읽기 전용)

---

## 1. 핵심 원칙: 기획 권한 통제 · 허브-앤-스포크 · 플러그인 동적 활용

1. **상위 기획·의사결정은 Gemini + 사용자 단독 영역:**
   - Claude Code와 Codex 양쪽 모두에 설치된 ECC `/plan`, `superpowers:brainstorming`/`writing-plans`는 전체 프로젝트 기획 변경이나 요구사항 확장에 사용하지 않는다.
   - 각 도구의 계획 기능은 오직 **발행된 지시서(`TASK-XXX.md`)의 허용 범위 내부에서 세부 실행 단계를 쪼개는 용도**로만 허용한다.
2. **허브-앤-스포크 원칙 — 실무진 간 직접 위임 전면 금지 (`DEC-12`):**
   - Claude Code의 `codex@openai-codex` 플러그인 호출 등 **실무진 간 직접 위임은 전면 금지**한다(병렬 이중 실행 충돌 및 컨텍스트 분산 차단).
   - 작업 중 **상대 AI가 처리하거나 교차 검증하는 편이 유리하다고 판단되는 항목**이 있으면, 실무진이 직접 호출하지 않고 **보고서 §6 `상대 AI 이관/교차검증 제안`**에 피드백한다 → Gemini가 검토해 공식 지시서(`TASK-XXX`)로 배정한다.
3. **병렬 실행 시 훅·포매터·워크트리 격리:**
   - Claude Code의 ECC 번들 훅(`gateguard-fact-force`, `config-protection`, `stop-format-typecheck` 등)과 포매터는 허용 범위 내부에만 적용되도록 관리하며, 턴 종료 후 `git --no-optional-locks status --short`로 범위 밖 변경 여부를 반드시 대조한다.
   - 양쪽 모두 `superpowers:using-git-worktrees` 등 Git 상태를 바꾸는 기능은 일반 병렬 작업에서 금지하며, 단독(비병렬) 지시서에서 명시 허용된 경우에만 사용한다.

---

## 2. Claude Code 전용 `ECC 활용 등급` 지정 기준 (`DEC-15`)

Gemini는 `_ai_hub/claude/tasks/TASK-XXX.md` 작성 시 아래 3단계 중 하나를 반드시 지정한다. *(※ 설치된 ECC 2.2.3 실측 기준으로 실제 존재하는 도구명만 사용 — `/tdd` 슬래시 커맨드는 미존재)*

| 등급 | 적용 대상 작업 | Claude Code 행동 규칙 |
| :--- | :--- | :--- |
| **`NONE` (경량/미사용)** | 단순 문서 작성, 의견 수렴, 인벤토리 조사, 현황 분석 | ECC 서브에이전트·무거운 스킬 호출 생략, 빠르고 간결하게 수행 |
| **`LIGHT` (선택 활용)** | 일반 기능 구현, UI/디자인, 특정 프레임워크/패턴 작업, 리팩토링 | 작업에 직접 필요한 ECC 스킬·리뷰어(`*-patterns`, `*-build-resolver` 등)만 최소 로드 |
| **`STRICT` (품질 게이트)** | 핵심 비즈니스 로직, TDD 개발, 보안 민감 코드, 복합 버그 수정, 최종 코드 감사 | 실재 ECC 품질 게이트 적극 수행: **`tdd-workflow` 스킬 / `tdd-guide` 에이전트 / 언어별 `/*-test`**, **`/code-review`**, **`/security-scan`(AgentShield 기반)**, **`/build-fix`**, `security-reviewer` / `silent-failure-hunter` 등 → 실행 증빙을 보고서 §5에 필수 기재 |

---

## 3. 실측 역량 기반 3자 업무 배분 가이드

양쪽 실무진 모두 ECC와 `superpowers`를 보유한 실측 결과를 반영해, **고유 강점과 요금제 한도(`Claude Max` vs `GPT Plus`)**를 중심으로 유연하게 배정한다.

| 역할 / AI | 고유 강점·핵심 도구 ([AI_CAPABILITIES.md](./AI_CAPABILITIES.md) 참조) | 우선 배정 영역 |
| :--- | :--- | :--- |
| **Gemini (기획자/PM/검수자)** | `Context7`, `EGM`, `CodeRabbit`, `multi-ai-pm`, `doc-coauthoring` | - 45% 모호성 해소·거시 단계(Phase) 설계·`DECISION_LOG.md` 관리<br>- `Context7` 기반 최신 공식 문서 반영 지시서 작성<br>- `EGM` 기반 기획서·설계·보고서 제3자 심층 리뷰<br>- `CodeRabbit` 기반 실무진 코드 최종 거버넌스 검수<br>- 실무진 §6 모호성 질문·이관 제안(`DEC-12`) 중계 및 `-R1` 발행 |
| **Claude Code (실무진 · `Max`)** | ECC 에이전트 72·커맨드 99·훅 28, `frontend-design`/`design`/`data`, `chrome-devtools` MCP, `Claude Max` 여유 한도 | - 다파일 아키텍처 설계 및 일관된 대규모 리팩토링 (`Opus + high/xhigh`)<br>- `ECC: STRICT` 기반 TDD 핵심 모듈·언어별 정밀 코드/보안 감사(`/security-scan`, `security-reviewer`, `silent-failure-hunter`)<br>- 빌드/타입 오류 최소 diff 복구(`/build-fix`, `*-build-resolver`)<br>- UI/UX 디자인 구현·접근성 비평·Lighthouse 성능 점검(`frontend-design` + `chrome-devtools`)<br>- 복잡한 규칙·명세 문서화 및 빈틈 분석 |
| **Codex / GPT (실무진 · `Plus`)** | **`Playwright` MCP(도구 25개, 실증 완료)**, `node_repl` MCP, `superpowers` 7.0.1, `github` 플러그인, 훅 오탐 없는 고속 실행 | - 입출력·수용 기준이 명확한 독립 모듈 고속 병렬 구현 (`Sol + medium/high`)<br>- `Playwright` MCP 기반 헤드리스 브라우저 E2E 사용자 흐름·콘솔 오류 자동 회귀 검증<br>- `superpowers` 기반 체계적 디버깅(`systematic-debugging`)·TDD 단위 회귀 검증<br>- `node_repl`·스크립트·유틸리티·데이터 변환·기계적 증빙(해시/diff) 점검 |

*(※ `fusion360`, `tinkercad-circuits`, `embedded-systems`, `cli-anything`은 양쪽 모두 보유하므로 작업 부하·모델 한도·병렬 범위를 보고 Gemini가 유연 배정한다.)*

---

## 4. 고신뢰 3자 교차 검증(Cross-Review) 패턴

1. **Codex 구현 → Claude Code(+ECC `STRICT`) 감사:** 설계 일관성·보안 취약점(`/security-scan`, `security-reviewer`)·숨은 실패(`silent-failure-hunter`) 정적 감사.
2. **Claude Code(+ECC) 구현 → Codex(+`superpowers`/`Playwright`) 역검증:** 호출 경로 회귀, 단위/브라우저 E2E 실행 증빙, 과잉 설계 단순화 검토.
3. **최종 게이트 (Gemini + `CodeRabbit` / `EGM`):** 6대 항목 전수 검수 및 필요 시 `CodeRabbit`·`EGM` 최종 확인.
4. **편향 방지 원칙:** 교차 검증 지시서에는 구현자의 "자기 결론"을 주지 않고 **원본 요구사항 + 대상 파일 경로 + 검증 기준**만 전달한다.
5. **브라우저 포트 분리:** Claude(`chrome-devtools`)와 Codex(`Playwright`)가 동시에 UI를 검증할 때는 지시서에 실무진별 개발 서버 포트·프로필을 분리 지정한다.

---

## 5. 요금제 기반 모델·추론 수준 배정 및 확인 게이트 (`DEC-14`)

- Gemini는 모든 지시서 헤더에 **[AI_CAPABILITIES.md](./AI_CAPABILITIES.md) §0 티어표**를 기준으로 **`권장 모델 / 추론 수준`**과 1줄 사유를 기재한다.
- 실무진은 실행 명령 수신 직후 **모델 확인 게이트(A안)**로 사용자에게 1회 확인을 거친 뒤 착수한다.
- **`ChatGPT Plus` 한도 방어 팁:** Codex 일상 구현·테스트는 `GPT-6.2 Sol + medium/high`를 기본으로 사용하고, 중상 난이도에서는 `Astra + low/medium`을 활용해 `Astra + extra high` 남용을 피한다.

---

## 6. 공유 자원(단독 배정) vs 사용자 전역 설치 예외

1. **프로젝트 공유 자원 — 절대 병렬 금지 (단독 비병렬 지시서로 순차 처리):**
   - 프로젝트 의존성 설치 및 매니페스트/lock 파일 수정 (`package.json`, `package-lock.json`, `pyproject.toml`, `requirements.txt` 등)
   - 루트 공통 설정 파일 수정 (`tsconfig.json`, `.env.example`, 전역 린터/포매터 설정 등)
   - Git 브랜치 전환·커밋·병합·리셋·스태시·워크트리 생성
   - DB 마이그레이션 번호 생성 및 전역 코드젠
2. **사용자 전역 플러그인/MCP 설치 예외 (`DEC-17`):**
   - 프로젝트 워크스페이스 외부의 사용자 전역 설정(`~/.codex/`, `~/.claude/` 등)에 플러그인·MCP를 설치하는 작업은, 지시서 §2의 `사용자 전역 설정 허용 경로`에 **대상·호스트·경로가 명시된 경우**에 한해 병렬 라운드에서도 허용한다(단, 동일한 사용자 설정 파일에 대한 동시 쓰기는 직렬화한다).
