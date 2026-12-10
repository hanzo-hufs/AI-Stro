# AI_Connect_TEST — 멀티 AI 3자 협업 초기 셋업 키트 (v3.0)

**Gemini (Antigravity)** · **Claude Code** · **Codex (GPT)** 3개 AI가 하나의 프로젝트 폴더를 공유하며, **프로젝트 주제·구독 요금제·각 AI의 특화 도구**에 따라 **Head(기획·분배·검수)**와 **Body(병렬 실무)**를 능동적으로 편성해 협업하는 표준 프레임워크입니다.

---

## 1. 버전별 선택 지표 (Version Selection Guide)

> **기본 다운로드 정책:** 사용자가 별도로 버전을 지정하거나 *"내 프로젝트에 가장 맞는 버전을 추천해줘"*라고 요청하지 않는 한, `START.md`는 **항상 `START.md`와 같은 메이저 버전의 최신 정식 태그(현재 `v3.0.1`)**를 내려받아 세팅합니다.
>
> **빠른 예/아니오 판정 (사용자가 최적 버전 추천을 요청했을 때):**
> 1. Gemini 외의 AI(예: Claude Code ECC)를 Head로 쓰고 싶은가?
> 2. 같은 AI를 Head 세션과 Body 세션 2개로 분리해 쓰고 싶은가? (예: Gemini를 Body로 써서 `NanoBanana` 이미지 생성 전담)
> 3. 시작 시 80%↑ 집중 기획 인터뷰(6대 영역 상태표)와 Head의 고감도 세부 컨펌이 필요한가?
> → **하나라도 "예"이면 `v3.0`**, 셋 다 "아니오"(단순·고정 체제 우선)이면 **`v2.1`** 추천!

| 버전 (Git 태그) | 아키텍처 유형 | 시작 방식 & 폴더 특징 | 추천 프로젝트 성격 |
| :--- | :--- | :--- | :--- |
| **`v3.0.1` (최신 · 기본)** | **능동적 동적 역할 체제** *(아무 AI나 Head/Body 자유 배정)* | `START.md` 1개로 시작 · `kit/` 포함 · 새 프로젝트 루트에 `kit/routers/router-*.md` 배치 | - 주제별 최적 Head 선출, 동일 AI 2세션 100% 분리, `[ project_name : AI / Role ]` 세션 이름 표준<br>- 초기 6대 영역 80%↑ 인터뷰 + Head 결정 유형 기반 고감도 세부 컨펌 + 요금제 토큰 균등 소비<br>- 보고서 수행 모델 3필드, 배타 점유 표식, 4세션 실전 파일럿 검증 완료 |
| **`v2.1` (경량 고정형)** | **고정 역할 체제** *(Gemini=Head 고정, Claude·Codex=Body 고정)* | **`kit/` 없음 · `START.md` 미사용 · `README_SETUP.md`로 시작** *(루트 3파일 + `_ai_hub/` 복사)* | - 역할 고민 없이 Gemini 기획 + Claude/Codex 병렬 구현 구조로 가장 단순·신속하게 시작하고 싶을 때 |

---

## 2. v3.0 한눈에 보는 전체 흐름

```mermaid
flowchart TD
    A["1. 새 프로젝트 폴더 생성<br/>아무 AI 앱에 START.md 1개 업로드"] --> B["2. 부트스트랩 (START.md)<br/>• 버전 결정 → GitHub v3.* 최신 kit/ 다운로드<br/>• 6대 영역 80%↑ 집중 인터뷰 (규모 3등급)<br/>• 요금제·플러그인 점검 & 동적 Head/Body 배정"]
    B --> C["3. 인수인계 파일 자동 생성<br/>PROJECT_CHARTER.md + ROSTER.md + STATUS.md<br/>+ DECISION_LOG.md + 내비게이션 카드 출력"]
    C --> D["4. Head 세션 시작 ([ project_name : AI / Head ])<br/>선정된 Head AI에 ROLE_HEAD.md 주입<br/>(결정 유형 기반 고감도 세부 컨펌)"]
    D --> E["5. 병렬 지시서 발행<br/>_ai_hub/{gemini,claude,codex}/tasks/TASK-XXX.md<br/>(권장 모델·추론 수준·경로 격리 명시)"]
    E --> F["6. Body 세션 병렬 실행 ([ project_name : AI / Body ], 100% 분리)<br/>모델 확인 게이트 → IN-PROGRESS 점유 → 단계 실행 → 보고서"]
    F --> G["7. Head 전수 검수 ('보고 확인해')<br/>6대 항목·모델 대조 → STATUS.md 갱신 → 작업 단위 커밋"]
    G --> D
```

---

## 3. 초간단 시작 방법 (3단계)

1. **시작:** 새 프로젝트 폴더(가급적 클라우드 동기화 폴더 밖)를 열고 **Gemini, Claude Code, Codex 중 아무 AI에나 [`START.md`](./START.md) 1개만 전달**합니다.
2. **기획 & 편성:** AI의 집중 질문(또는 가정 일괄 제시)에 답해 **6대 영역 이해도 80% 이상**을 확정하고, 추천된 **Head / Body 편성표(`ROSTER.md`)**를 승인합니다.
3. **인수인계:** 부트스트랩 AI가 출력하는 **[다음 행동 내비게이션 카드]** 안내 그대로 Head 앱과 Body 앱을 열어 작업을 진행합니다.

---

## 4. 저장소 구조 (`v3.0` 개발 저장소 기준)

> **개발 저장소 루트 안내:** 이 개발 저장소(`AI_Connect_TEST`) 루트의 `GEMINI.md` · `CLAUDE.md` · `GPT.md`는 본 저장소 자체의 유지보수(v2.1 운영)를 위해 유지되며, **새 프로젝트에 `START.md`로 배포할 때는 `kit/routers/router-*.md`가 새 프로젝트 루트의 `GEMINI.md` · `CLAUDE.md` · `GPT.md`로 배치**됩니다. 또한 `.gitattributes`의 `export-ignore` 설정으로 GitHub 릴리즈 압축 파일에는 이 저장소의 테스트 로그(`_ai_hub/`)가 포함되지 않습니다.

```text
AI_Connect_TEST/
├── README.md                          # 저장소 안내 및 버전 선택 지표 (v2.1 vs v3.0)
├── START.md                           # 아무 AI에나 올리는 단일 부트스트랩 진입점
├── .gitattributes                     # 릴리즈 압축 시 _ai_hub/, README_SETUP.md 제외
├── kit/                               # 새 프로젝트로 GitHub에서 내려받는 순수 배포 키트 (커밋 대상)
│   ├── VERSION                        # 키트 버전 표기 (3.0.0)
│   ├── roles/                         # ROLE_HEAD.md, ROLE_BODY.md (AI 독립적 역할 규칙)
│   ├── adapters/                      # adapter-gemini.md, adapter-claude.md, adapter-codex.md
│   ├── routers/                       # router-GEMINI.md, router-CLAUDE.md, router-GPT.md
│   └── templates/                     # task, report, roster, charter, status, decision_log 템플릿
└── _ai_hub/                           # 본 개발 저장소 자체의 협업·테스트 기록 (릴리즈 압축 제외)
```
