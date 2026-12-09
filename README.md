# AI_Connect_TEST — 멀티 AI 3자 협업 초기 셋업 키트 (v3.0)

**Gemini (Antigravity)** · **Claude Code** · **Codex (GPT)** 3개 AI가 하나의 프로젝트 폴더를 공유하며, **프로젝트 주제·구독 요금제·각 AI의 특화 도구**에 따라 **Head(기획·분배·검수)**와 **Body(병렬 실무)**를 능동적으로 편성해 협업하는 표준 프레임워크입니다.

---

## 1. 버전별 선택 지표 (Version Selection Guide)

> **기본 다운로드 정책:** 사용자가 별도로 버전을 지정하거나 *"내 프로젝트에 가장 맞는 버전을 추천해줘"*라고 요청하지 않는 한, `START.md`는 **항상 최신 버전(현재 `v3.0`)**을 기준으로 세팅합니다.
> 사용자가 명시적으로 최적 버전 추천을 요청한 경우에만 아래 지표를 기준으로 버전을 선택합니다.

| 버전 (Git 태그) | 아키텍처 유형 | 추천 프로젝트 성격 | 핵심 특징 |
| :--- | :--- | :--- | :--- |
| **`v3.0` (최신 · 기본)** | **능동적 동적 역할 체제** *(아무 AI나 Head/Body 자유 배정)* | - 주제에 따라 **Claude(ECC `/plan`)를 Head**로 쓰거나 **Gemini(`NanoBanana`)를 Body**로 쓰고 싶을 때<br>- 초기 기획에서 **80%↑ 초고해상도 인터뷰**와 Head의 **고감도 세부 컨펌**이 필요할 때<br>- 동일 AI를 **Head 세션 / Body 세션으로 100% 분리**해 동시에 활용하고 싶을 때<br>- `START.md` 1개만으로 GitHub에서 최신 키트를 자동 세팅하고 싶을 때 | - 단일 진입점 `START.md`<br>- 역할(`ROLE_HEAD`/`ROLE_BODY`) × AI 어댑터(`gemini`/`claude`/`codex`) 분리<br>- GitHub 태그 기반 자동 다운로드 + 폴백<br>- 인수인계 내비게이션 카드 |
| **`v2.1` (경량 고정형)** | **고정 역할 체제** *(Gemini=Head 고정, Claude & Codex=Body 고정)* | - 역할 고민 없이 **Gemini 기획 + Claude/Codex 구현** 구조가 이미 확실할 때<br>- 부트스트랩/인수인계 단계를 생략하고 가장 단순하게 바로 시작하고 싶을 때 | - `GEMINI.md` / `CLAUDE.md` / `GPT.md` 직관적 3파일 구조<br>- 45% 모호성 기준 + 모델 확인 게이트 + 6대 항목 검수 |

---

## 2. v3.0 한눈에 보는 전체 흐름

```mermaid
flowchart TD
    A["1. 새 프로젝트 폴더 생성<br/>아무 AI 앱에 START.md 1개 업로드"] --> B["2. 부트스트랩 (START.md)<br/>• GitHub 최신 kit/ 다운로드 (기본 v3.0)<br/>• 80%↑ 이해도 집중 기획 인터뷰<br/>• AI 요금제·플러그인 점검<br/>• 최적 Head/Body 로스터 확정"]
    B --> C["3. 인수인계 파일 자동 생성<br/>PROJECT_CHARTER.md + ROSTER.md<br/>+ 내비게이션 카드 출력"]
    C --> D["4. Head 세션 시작<br/>선정된 Head AI에 ROLE_HEAD.md 주입<br/>(25%↑ 모호성 고감도 세부 컨펌)"]
    D --> E["5. 병렬 지시서 발행<br/>_ai_hub/{gemini,claude,codex}/tasks/TASK-XXX.md<br/>(권장 모델·추론 수준·경로 격리 명시)"]
    E --> F["6. Body 세션 병렬 실행 (100% 세션 분리)<br/>모델 확인 게이트 → 단계별 실행 → 보고서 저장"]
    F --> G["7. Head 전수 검수 ('보고 확인해')<br/>6대 항목 검증 → STATUS.md 갱신 → 다음 단계"]
    G --> D
```

---

## 3. 초간단 시작 방법 (3단계)

1. **시작:** 새 프로젝트 폴더를 열고 **Gemini, Claude Code, Codex 중 아무 AI에나 [`START.md`](./START.md) 1개만 전달**합니다.
2. **기획 & 편성:** AI의 집중 질문에 답해 **이해도 80% 이상**을 맞추고, 추천된 **Head / Body 역할 배정표(`ROSTER.md`)**를 승인합니다.
3. **인수인계:** 부트스트랩 AI가 마지막에 출력하는 **[다음 행동 내비게이션 카드]** 안내 그대로 Head 앱과 Body 앱을 열어 작업을 진행합니다.

---

## 4. 저장소 구조 (`v3.0`)

```text
AI_Connect_TEST/
├── README.md                  # 저장소 안내 및 버전 선택 지표 (v2.1 vs v3.0)
├── START.md                   # 아무 AI에나 올리는 단일 부트스트랩 진입점
├── GEMINI.md / CLAUDE.md / GPT.md  # 앱 자동로드 충돌 방지용 라우터 (배포 시 kit/routers/ 적용)
├── kit/                       # 새 프로젝트로 GitHub에서 내려받는 순수 배포 키트
│   ├── roles/                 # ROLE_HEAD.md, ROLE_BODY.md (AI 독립적 역할 규칙)
│   ├── adapters/              # gemini.md, claude.md, codex.md (AI별 강점·도구·모델 티어)
│   ├── routers/               # 새 프로젝트 루트에 배치할 얇은 자동로드 라우터 3종
│   └── templates/             # task, report, roster, charter, status 템플릿
└── _ai_hub/                   # 고정 협업 허브 (00_plan/, gemini/, claude/, codex/, templates/)
```
