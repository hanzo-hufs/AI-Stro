# START.md — 멀티 AI 능동 협업 체제 단일 부트스트랩 진입점 (v3.0)

> **사용법:** 새 프로젝트 시작 시 **Gemini (Antigravity), Claude Code, Codex (GPT) 중 아무 AI에나 이 파일(`START.md`) 1개만 전달**하세요.
> 이 파일을 전달받은 AI는 **임시 부트스트랩 진행자(Bootstrapper)** 역할을 수행하며, 사용자와 깊이 있는 기획 인터뷰를 거쳐 **프로젝트 주제·요금제·강점에 가장 부합하는 Head/Body 체제**를 구성하고, 최종 Head AI에게 무손실 인수인계합니다.

---

## 0. 부트스트랩 절대 원칙

1. **언어 원칙:** 사용자가 읽는 모든 질문·답변·요약·문서는 **한국어**로 작성한다(코드 식별자·경로·명령어·고유 기술 용어만 원문 유지).
2. **80%↑ 초고해상도 이해 원칙 (목표: 추론 허용치 20% 이하 / 결정 유형 기준):**
   - 사용자가 머릿속에 상상하는 그림을 **80% 이상 명확히 이해할 때까지**(즉, 추론이 **20%를 초과**하거나 아래 6대 핵심 영역 중 미확정·상충 항목이 남아 있는 동안) 성급히 역할을 배정하거나 구현 계획을 확정하지 않는다.
   - **질문 피로도 방지:** 모든 질문은 **`① 모호한 지점(영향) ② 선택지 2~3안 ③ 추천안과 이유`** 포맷으로 제시하거나, **AI가 합리적 가정을 일괄 제시하고 사용자가 틀린 것만 고치는 방식**을 우선 활용한다.
3. **고위험·비가역 작업 사전 승인:** Git 초기화, 외부 파일 다운로드, 기존 파일 변경 전에는 계획을 안내하고 사용자 승인을 받는다. *(참고: Claude Code 환경에서는 ECC `gateguard-fact-force` 훅이 첫 파일 쓰기·압축 해제 명령을 1회 거부할 수 있으며, 사실 근거를 제시한 뒤 재시도한다.)*
4. **100% 세션 분리 원칙:** 동일 AI가 Head와 Body를 모두 맡는 경우에도 **반드시 2개의 별도 세션(Head 세션 / Body 세션)**으로 분리 운영하도록 편성한다.
5. **표준 세션 이름 규칙 (`[ <project_name> : <AI_name> / <Role> ]`):**
   - 모든 세션은 셋업 시 반드시 **`[ <project_name> : <AI_name> / <Role> ]`** 형식으로 세션 이름을 설정하고 매 응답 첫 줄 배지로 사용한다(예: `[ PNP_FINANCE : Gemini / Body ]`, `[ PNP_FINANCE : Claude / Head ]`).
   - `<AI_name>`은 `Gemini` / `Claude` / `Codex`, `<Role>`은 `Bootstrap` / `Head` / `Body`로 통일한다.
   - 부트스트랩 세션은 프로젝트명 확정 시 `[ <project_name> : <AI_name> / Bootstrap ]`으로 표기하며(앱이 자동 이름 변경을 지원하면 즉시 변경, 미지원 시 변경 명령 안내), Step 4 내비게이션 카드에 각 Head/Body 세션의 정확한 세션 이름을 함께 출력한다.

---

## Step 1. 환경 점검 및 적용 버전 결정 (다운로드 전 먼저 확정)

1. **작업 폴더·기존 파일 점검:**
   - 현재 폴더가 OneDrive/Dropbox 등 클라우드 동기화 경로 안이라면 동기화 충돌 사본 위험을 안내한다.
   - 기존 파일(`CLAUDE.md`, `GEMINI.md`, `GPT.md`, `.gitignore`, `_ai_hub/`, `kit/`) 존재 여부를 읽기 전용으로 확인한다.
2. **적용 버전 결정 (인터뷰/다운로드 전에 먼저 결정):**
   - **기본 정책:** 사용자가 별도로 버전을 지정하거나 *"내 프로젝트에 가장 맞는 버전을 추천해줘"*라고 요청하지 않으면 **항상 이 `START.md`와 같은 메이저 버전의 최신 정식 태그(`v3.*`, 기본 `v3.0`)**를 사용한다.
   - **최적 버전 추천 요청 시:** 아래 3개 예/아니오 기준으로 판정한다:
     1. Gemini 외의 AI를 Head로 쓰고 싶은가?
     2. 같은 AI를 Head 세션과 Body 세션 2개로 분리해 쓰고 싶은가?
     3. 6대 영역 80%↑ 집중 기획 인터뷰와 Head의 고감도 세부 컨펌이 필요한가?
     - 하나라도 "예"면 **`v3.0`**, 셋 다 "아니오"면 **`v2.1`** 추천!
   - **`v2.1` 선택 시 분기 (조기 종료):** `v2.1`에는 `kit/` 폴더가 없다. `v2.1` 태그 압축 파일에서 루트 3파일(`GEMINI.md`, `CLAUDE.md`, `GPT.md`), `_ai_hub/`, `README_SETUP.md`만 배치한 뒤 본 `START.md` 절차를 종료하고 `README_SETUP.md` 안내를 따른다.
3. **로컬 키트 존재 여부 확인 (`v3.*` 진행 시):**
   - 현재 폴더에 `kit/roles/`, `kit/adapters/`, `kit/routers/`, `kit/templates/`, `kit/VERSION`이 모두 존재하고 `kit/VERSION`이 `3.`으로 시작하면 다운로드를 생략하고 로컬 `kit/`을 사용한다.
4. **GitHub 키트 다운로드 (공식 소스: `https://github.com/hanzo-hufs/AI_Connect_TEST`):**
   - **사전 방어:** 이미 `kit/` 폴더가 존재하면 덮어쓰지 않고 중단해 사용자에게 기존 `kit/` 교체·백업·유지 중 선택받는다. 또한 원격 조회 실패와 정식 `v3.*` 태그 0개를 구분해 안내한다.
   - **Windows (PowerShell) — 실행별 고유 임시 폴더 + `try/finally` 정리 + 검증 배치:**
     ```powershell
     if (Test-Path -LiteralPath 'kit') { throw '이미 kit/ 폴더가 존재합니다. 기존 키트 처리 방식을 사용자에게 먼저 확인하세요.' }
     $repo = 'https://github.com/hanzo-hufs/AI_Connect_TEST'
     $tag = $null
     if (Get-Command git -ErrorAction SilentlyContinue) {
       $rawTags = git ls-remote --tags --refs "$repo.git" 'v3.*' 2>&1
       if ($LASTEXITCODE -ne 0) { throw "원격 태그 조회 실패(네트워크/샌드박스 확인 필요): $rawTags" }
       $tag = $rawTags |
         ForEach-Object { ($_ -split 'refs/tags/')[1] } |
         Where-Object { $_ -match '^v3\.\d+(\.\d+)?$' } |
         Sort-Object { [version]($_.TrimStart('v')) } -Descending |
         Select-Object -First 1
     }
     if (-not $tag) { $tag = 'v3.0' }
     $runTmp = ".kit_tmp_$([guid]::NewGuid().ToString('N'))"
     $zipPath = "$runTmp.zip"
     try {
       curl.exe -fsSL "$repo/archive/refs/tags/$tag.zip" -o $zipPath
       if ($LASTEXITCODE -ne 0) { throw "키트 다운로드 실패(태그 존재 여부 확인): $tag" }
       Expand-Archive -LiteralPath $zipPath -DestinationPath $runTmp
       $src = Get-ChildItem -LiteralPath $runTmp -Directory | Select-Object -First 1
       $kitSrc = Join-Path $src.FullName 'kit'
       foreach ($req in @('VERSION','roles\ROLE_HEAD.md','roles\ROLE_BODY.md','adapters\adapter-claude.md','routers\router-CLAUDE.md','templates\report_template.md')) {
         if (-not (Test-Path -LiteralPath (Join-Path $kitSrc $req))) { throw "키트 구조 검증 실패(누락: $req): $($src.Name)" }
       }
       Copy-Item -LiteralPath $kitSrc -Destination 'kit' -Recurse
     } finally {
       Remove-Item -LiteralPath $runTmp, $zipPath -Recurse -Force -ErrorAction SilentlyContinue
     }
     ```
   - **macOS / Linux (POSIX) — 전송·추출 분리 + `trap` 자동 정리:**
     ```bash
     set -euo pipefail
     [ -e kit ] && { echo "이미 kit/ 폴더가 존재합니다."; exit 1; }
     tag=v3.0
     tmp_dir="$(mktemp -d .kit_tmp_XXXXXX)"
     trap 'rm -rf "$tmp_dir"' EXIT
     curl -fsSL "https://github.com/hanzo-hufs/AI_Connect_TEST/archive/refs/tags/$tag.tar.gz" -o "$tmp_dir/kit.tar.gz"
     tar -xzf "$tmp_dir/kit.tar.gz" -C "$tmp_dir"
     src_kit="$(find "$tmp_dir" -maxdepth 2 -type d -name kit | head -n 1)"
     [ -f "$src_kit/roles/ROLE_HEAD.md" ] || { echo "키트 구조 검증 실패"; exit 1; }
     cp -R "$src_kit" ./kit
     ```
   - **오프라인·샌드박스 폴백:** 네트워크나 명령 실행이 차단되면 우회하지 말고 위 PowerShell(또는 POSIX) 명령을 그대로 사용자에게 제시해 직접 실행하도록 안내한 뒤 진행한다.

---

## Step 2. 초고해상도 기획 인터뷰 (이해도 80%↑ · 6대 영역 상태표)

1. **프로젝트 규모 3등급 판정 (첫 응답 시):**
   - 사용자의 초기 설명을 듣고 **소형**(단일 기능/스크립트 — 1라운드 압축) / **중형**(일반 앱·웹·자동화 — 1~2라운드) / **대형**(다중 서비스·복합 아키텍처 — 2~3라운드)으로 인터뷰 깊이를 조절한다.
2. **6대 핵심 영역 집중 인터뷰 (라운드당 3~5문항, 최대 3라운드):**

| # | 영역 | 반드시 명확히 해야 할 질문 축 |
| :--- | :--- | :--- |
| **1** | **궁극 목표 & 성공 기준** *(필수 확정)* | 무엇을 만들며, 어떤 상태가 되면 "성공/완료"인가? (MVP 기준) |
| **2** | **핵심 사용자 & 시나리오** | 누가 어떤 상황에서 어떻게 사용하는가? 핵심 플로우 2~3가지는? |
| **3** | **필수 기능 vs 제외 범위** *(필수 확정)* | 꼭 넣어야 할 기능과 **이번에 절대 넣지 않을 범위(Non-Goals)**는? |
| **4** | **결과물 형태·UI/UX·에셋** | 웹/앱/CLI/문서/이미지 등 형태는? `NanoBanana` 등 이미지 에셋이 필요한가? |
| **5** | **기술 스택·환경·제약** | 선호 언어/프레임워크, OS/배포 환경, 기존 코드/레퍼런스 유무는? |
| **6** | **품질·보안·속도 우선순위** | 프로토타입 속도 우선인가, 보안·TDD·E2E·아키텍처 견고함 우선인가? |

3. **통과 조건 (객관 판정):**
   - 6개 영역을 각각 `확정` / `미정-Head이월` / `해당없음` 중 하나로 표기한다.
   - **통과 조건:** **6개 영역 중 5개 이상이 `확정` 또는 `해당없음`이며, 영역 1(목표)·영역 3(범위)은 반드시 `확정`**되어야 한다.
   - 3라운드 이후에도 남은 미확정 세부 사항은 억지로 늘리지 않고 `PROJECT_CHARTER.md`의 **§6 `미확정 사항 및 가정 (Head 이월용)`**에 명시해 Head가 세부 컨펌하도록 넘긴다.

---

## Step 3. 요금제 확인 · 동적 역할 배정 및 통합 컨펌

사용자 왕복을 줄이기 위해 **① 이해도 요약 + 6대 영역 상태표 ② 구독 요금제 확인 ③ 추천 Head/Body 역할 배정안**을 가능한 한 **하나의 구조화된 메시지**로 묶어 최종 컨펌을 받는다.

1. **구독 요금제 및 토큰 총량 비례 작업 비중 산정 (가변 질의 — 조기 고갈 방지):**
   - 현재 사용 중인 각 AI의 구독 요금제(기본 프로필: `Claude: Max` / `GPT(Codex): Plus` / `Gemini: Pro`) 변동 여부를 확인한다.
   - **토큰 균등 소비 원칙:** 특정 AI만 먼저 한도가 고갈되지 않도록 **각 요금제에 부여된 상대 토큰 총량에 비례해 작업량(권장 비중 %)을 배분**한다.
     - 기본 프로필 예시: **`Claude Max` (토큰 예산: 대 · 권장 비중 약 50~60%)** → 다파일 구현·반복 작업·2세션 중심 흡수 / **`Gemini Pro` (토큰 예산: 중 · 약 25~30%)** → 기획·리서치·문서·`NanoBanana` / **`GPT Plus` (토큰 예산: 소 · 약 15~25%)** → `Playwright` E2E·표적 고속 구현·정밀 검증 등 고유 강점 작업에 집중 배분.
     - 요금제가 다르면(예: `GPT Pro` 상승, `Claude Pro` 하향 등) 해당 요금제 총량에 맞게 비중을 즉시 재산정해 `ROSTER.md`에 기록한다.
2. **각 AI 강점 × 주제 매칭 (`kit/adapters/adapter-*.md` 참조):**

| 프로젝트 성격 | 추천 **Head (기획·분배·검수)** | 추천 **Body (병렬 실무)** | 핵심 이유 |
| :--- | :--- | :--- | :--- |
| **복잡한 대형 아키텍처 · 백엔드/풀스택 · 보안 중심** | **Claude Code** *(세션 1, ECC `/plan`·`architect`)* | • **Claude Code (세션 2):** 다파일 구현·TDD·`security-reviewer`<br>• **Codex:** 독립 모듈 고속 구현·`Playwright` E2E 검증<br>• **Gemini:** 최신 문서(`Context7`)·시각 에셋(`NanoBanana`)·제3자 리뷰(`EGM`) | Claude의 멀티파일 일관성·ECC 플래닝 + `Max` 여유 한도 활용 |
| **디자인 · 이미지 · 콘텐츠 · 멀티모달 중심** | **Claude Code** *(UI/구조 기획)* 또는 **Gemini** *(대규모 미디어 총괄)* | • **Gemini (Body 세션):** **`NanoBanana` 이미지 생성·편집**·미디어 분석<br>• **Claude Code:** `frontend-design`/`design` UI 구현·접근성<br>• **Codex:** `Playwright` 시각/UI 회귀 검증·스크립트 | Gemini를 Body로 배치해 `NanoBanana` 이미지 제작 역량 극대화 |
| **대규모 문서·레거시 분석 · 리서치·다중 통합 중심** | **Gemini** *(세션 1, `Context7`·`EGM`·`CodeRabbit`)* | • **Claude Code:** 설계 구현·리팩토링·보안 감사(`ECC`)<br>• **Codex:** 고속 모듈 구현·테스트·`Playwright` E2E<br>• *(필요 시)* **Gemini (세션 2):** `NanoBanana` 에셋 생성 | Gemini의 초대형 컨텍스트·공식 문서 조회·거버넌스 강점 활용 |
| **알고리즘 · 자동화 · API 파이프라인 · 스트레스 테스트 중심** | **Codex** *(세션 1, 위협 모델링·검증)* 또는 **Claude Code** | • **Codex (세션 2):** 고속 구현·`node_repl`·`superpowers` TDD<br>• **Claude Code:** 아키텍처 리뷰·보안 감사(`ECC`)<br>• **Gemini:** 외부 API 문서 조회(`Context7`)·문서화 | *(※ `GPT Plus`일 경우 Codex 2세션 한도 소모에 유의해 `Sol` 위주 배치)* |

---

## Step 4. 협업 허브 생성, 덮어쓰기 방어 및 내비게이션 카드 출력

사용자가 통합 컨펌을 승인하면 아래 순서로 프로젝트를 초기화한다:

1. **기존 파일 덮어쓰기 방어 (필수):**
   - 루트에 `GEMINI.md`, `CLAUDE.md`, `GPT.md`, `.gitignore` 또는 `_ai_hub/`가 이미 존재하면 **절대 임의로 덮어쓰지 않고** 사용자에게 3가지 중 선택받는다: ① 기존 파일 최상단에 라우터 블록 삽입 ② `.bak` 백업 후 교체 ③ 중단.
2. **폴더 및 초기 문서 생성 (`kit/templates/` 단일 정본 사용):**
   - 폴더 생성: `_ai_hub/00_plan/`, `_ai_hub/gemini/{tasks,reports}/`, `_ai_hub/claude/{tasks,reports}/`, `_ai_hub/codex/{tasks,reports}/` *(※ 템플릿은 `kit/templates/`를 직접 참조하므로 `_ai_hub/templates/` 중복 복사는 하지 않는다.)*
   - 생성 파일:
     - `kit/templates/charter_template.md` → `_ai_hub/00_plan/PROJECT_CHARTER.md`
     - `kit/templates/roster_template.md` → `_ai_hub/00_plan/ROSTER.md`
     - `kit/templates/status_template.md` → `_ai_hub/00_plan/STATUS.md`
     - `kit/templates/decision_log_template.md` → `_ai_hub/00_plan/DECISION_LOG.md`
   - 루트 라우터 배치: `kit/routers/router-GEMINI.md` → `GEMINI.md`, `router-CLAUDE.md` → `CLAUDE.md`, `router-GPT.md` → `GPT.md`
3. **Git 초기화 및 초기 커밋 (사용자 승인 하):**
   - `.gitignore`에 `.kit_tmp*`가 포함되도록 작성(또는 추가)하고, `.git`이 없으면 `git init -b main` 후 **`kit/`과 `_ai_hub/`와 루트 라우터를 함께 초기 커밋**한다.
4. **인수인계 내비게이션 카드 출력 (필수 — 사용자 혼선 방지):**

```text
============================================================
[v3.0 부트스트랩 완료 — 다음 행동 내비게이션 카드]
============================================================
1. 확정된 프로젝트 편성 및 세션 이름 (100% 세션 분리 원칙):
   - Head (기획·분배·검수): [ <project_name> : <Head AI> / Head ]
   - Body 1 (<세부 역할>):  [ <project_name> : <Body1 AI> / Body ]
   - Body 2 (<세부 역할>):  [ <project_name> : <Body2 AI> / Body ]
   *(+ 추가 Body가 있으면 기재)*

2. 지금 바로 하실 일 (Head 인수인계):
   ▶ [<Head AI 앱>]에서 새 세션을 열어 이 프로젝트 폴더를 연 뒤 아래 문장을 입력하세요:
     "kit/roles/ROLE_HEAD.md 와 kit/adapters/adapter-<head_ai>.md 를 읽고 Head 시작해"
   ▶ 권장 세션 이름: [ <project_name> : <Head AI> / Head ]

3. Body 앱 실행 시점:
   - 부트스트랩을 진행한 세션은 Body로 재사용하지 말고, Head가 첫 지시서를 발행한 뒤
     각 Body 앱(또는 동일 AI의 별도 세션 2)을 새로 열어 아래 문장을 입력하세요:
     "kit/roles/ROLE_BODY.md 와 kit/adapters/adapter-<body_ai>.md 를 읽고 Body 준비해"
   ▶ 각 Body 권장 세션 이름: [ <project_name> : <Body AI> / Body ]
============================================================
```
