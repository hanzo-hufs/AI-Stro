# AI-Stro — 멀티 AI 3자 협업 지휘 프레임워크 (v4.0)

> **AI-Stro** *(AI + Maestro)*: **Gemini (Antigravity)** · **Claude Code** · **Codex (GPT)** 3개 AI가 하나의 프로젝트 폴더를 공유하며, 지휘자(`Head`)와 오케스트라 부서(`Body` + 하위 에이전트)처럼 유기적으로 협업하는 표준 셋업 키트입니다. *(구 저장소명 `AI_Connect_TEST`에서 리브랜딩 — 기존 URL은 GitHub 자동 리다이렉트 지원)*

**벤치마크·커뮤니티 기반 3단계 모델 포지셔닝(소통·중간·실행)**, **회사 조직도 2축 직교 편성(`지휘 직책 × 소속 부서`)**, **부서장 하위 에이전트 팬아웃**, **비동기 개별 검수·계약 선행 무효화 방어**를 내장합니다.

---

## 1. 버전별 선택 지표 (Version Selection Guide)

> **기본 다운로드 정책:** 사용자가 별도로 버전을 지정하거나 *"내 프로젝트에 가장 맞는 버전을 추천해줘"*라고 요청하지 않는 한, `START.md`는 **항상 `START.md`와 같은 메이저 버전의 최신 정식 태그(현재 `v4.0`)**를 내려받아 세팅합니다.
>
> **빠른 예/아니오 판정 (사용자가 최적 버전 추천을 요청했을 때):**
> 1. 회사 조직도(`직책 × 부서`, 프리셋 A/B/C), 소통 1순위 Head + 기획 하청, 부서장 하위 에이전트 팬아웃, 비동기 개별 검수·대기열 상한·계약 해시 무효화 방어가 필요한가? → **`v4.0`**
> 2. 위 기능까지는 과하지만 동적 Head/Body 배정·2세션 분리·80%↑ 집중 인터뷰가 필요한가? → **`v3.0.1`**
> 3. Gemini Head 고정 + Claude/Codex Body 고정으로 가장 단순·신속하게 시작하고 싶은가? → **`v2.1`**

| 버전 (Git 태그) | 아키텍처 유형 | 시작 방식 & 폴더 특징 | 추천 프로젝트 성격 |
| :--- | :--- | :--- | :--- |
| **`v4.0` (최신 · 기본)** | **조직도 2축 직교 · 소통 1순위 Head · 비동기 미니 큐 체제** | `START.md` 1개로 시작 · `kit/` 포함(`contracts_template.md` 추가) · `.gitattributes` 계약 LF 고정 | - 소통 최강 Head 선출(검증 스냅샷 + 90일/세대교체 자동 갱신) + 심층 설계는 실행 최강 Body에 공식 `기획·설계 하청`<br>- `직책(Head/Body) × 부서(프리셋 A/B/C)` 2축 직교 + Mermaid 조직도 + 부서장 하위 에이전트 팬아웃 투명 보고(§4-0)<br>- 비동기 개별 검수 + `S/M` 사이징(`L` 분할) + Body 대기열 상한 2건(`D0`/`D1`) + `CONTRACTS.md` SHA-256 Pre-Flight 무효화 방어 |
| **`v3.0.1` (동적 기본형)** | **능동적 동적 역할 체제** *(아무 AI나 Head/Body 자유 배정)* | `START.md` 1개로 시작 · `kit/` 포함 · 루트 `router-*.md` 배치 | - 조직도·대기열·계약 등록부 없이 주제별 동적 Head/Body 배정, 2세션 100% 분리, 80%↑ 인터뷰, 요금제 토큰 균등 소비만 가볍게 쓰고 싶을 때 |
| **`v2.1` (경량 고정형)** | **고정 역할 체제** *(Gemini=Head 고정, Claude·Codex=Body 고정)* | **`kit/` 없음 · `START.md` 미사용 · `README_SETUP.md`로 시작** *(루트 3파일 + `_ai_hub/` 복사)* | - 역할 고민 없이 Gemini 기획 + Claude/Codex 병렬 구현 구조로 가장 단순·신속하게 시작하고 싶을 때 |

---

## 2. v4.0 한눈에 보는 전체 흐름

```mermaid
flowchart TD
    A["1. 새 프로젝트 폴더 생성 · 아무 AI 앱에 START.md 1개 전달"] --> B["2. 부트스트랩 (START.md v4.0) · v4.* kit 다운로드 · 6대 영역 80%↑ 인터뷰 · 3단계 포지셔닝 · 조직도 프리셋 A/B/C"]
    B --> C["3. 협업 허브 자동 생성 · PROJECT_CHARTER + ROSTER(인사표/Mermaid) + STATUS + CONTRACTS + DECISION_LOG"]
    C --> D["4. Head 세션 시작 ([ project_name : AI / Head ]) · 소통 중심 의도 조율 · 필요 시 기획·설계 하청(S/M)"]
    D --> E["5. 계약 선행 + 미니 큐 지시서 발행 · Body당 최대 2건(D0/D1) · L 작업 분할 · 경로 격리"]
    E --> F["6. Body 세션 병렬 실행 ([ project_name : AI / Body ]) · Pre-Flight 해시 대조 → 모델 게이트 → 필요 시 하위 팬아웃(≤3) → 보고서(§4-0)"]
    F --> G["7. 비동기 개별 검수 ('TASK-XXX 보고 확인해') · 6대 항목 + §4-0 검증 · 계약 해시 고정 · 무충돌 시 작업 단위 커밋"]
    G --> D
```

---

## 3. 초간단 시작 방법 (3단계)

1. **시작:** 새 프로젝트 폴더(가급적 클라우드 동기화 폴더 밖)를 열고 **Gemini, Claude Code, Codex 중 아무 AI에나 [`START.md`](./START.md) 1개만 전달**합니다.
2. **기획 & 조직 편성:** AI의 집중 질문(또는 가정 일괄 제시)에 답해 **6대 영역 이해도 80% 이상**을 확정하고, **3단계 포지셔닝(Head 후보)** · **조직도 프리셋(A/B/C)** · **2축 편성표(`ROSTER.md`)**를 승인합니다.
3. **인수인계:** 부트스트랩 AI가 출력하는 **[다음 행동 내비게이션 카드]** 안내 그대로 Head 앱과 Body 앱을 열어 비동기 병렬 협업을 진행합니다.

---

## 4. 저장소 구조 (`v4.0` 개발 저장소 기준)

> **개발 저장소 루트 안내:** 이 개발 저장소(`AI-Stro`) 루트의 `GEMINI.md` · `CLAUDE.md` · `GPT.md`는 본 저장소 자체의 유지보수(v2.1 운영)를 위해 유지되며, **새 프로젝트에 `START.md`로 배포할 때는 `kit/routers/router-*.md`가 새 프로젝트 루트의 `GEMINI.md` · `CLAUDE.md` · `GPT.md`로 배치**됩니다. 또한 `.gitattributes`의 `export-ignore` 설정으로 GitHub 릴리즈 압축 파일에는 이 저장소의 테스트 로그(`_ai_hub/`)가 포함되지 않습니다.

```text
AI-Stro/
├── README.md                          # 저장소 안내 및 버전 선택 지표 (v2.1 vs v3.0.1 vs v4.0)
├── START.md                           # 아무 AI에나 올리는 단일 부트스트랩 진입점 (v4.0)
├── .gitattributes                     # 릴리즈 압축 시 _ai_hub/, README_SETUP.md 제외 + contracts/** LF 고정
├── kit/                               # 새 프로젝트로 GitHub에서 내려받는 순수 배포 키트 (커밋 대상, 16개 파일)
│   ├── VERSION                        # 키트 버전 표기 (4.0.0)
│   ├── roles/                         # ROLE_HEAD.md, ROLE_BODY.md (AI 독립적 v4.0 역할 규칙)
│   ├── adapters/                      # adapter-gemini.md, adapter-claude.md, adapter-codex.md (서브에이전트 규격 포함)
│   ├── routers/                       # router-GEMINI.md, router-CLAUDE.md, router-GPT.md
│   └── templates/                     # task, report, roster, charter, status, contracts, decision_log 템플릿
└── _ai_hub/                           # 본 개발 저장소 자체의 협업·테스트 기록 (릴리즈 압축 제외)
```
