# 결과 보고서: [TASK-005] v3.0 동적 역할 아키텍처 및 ECC 정합성 심층 감사

- **작업 ID:** `TASK-005`
- **참조 지시서 버전:** `v1`
- **담당 AI:** `claude`
- **사용한 모델 / 추론 수준:** `Fable 5.2 (claude-fable-5-2)` / 추론 수준은 앱 설정값 그대로이며 세션 안에서 확인하지 못함 *(지시서 권장 `Opus + high`와 다름 — §6 참조)*
- **수행 완료 시각:** 2026-12-10 03:52 (KST) *(셸이 반환한 UTC 2026-12-09 18:52를 환산)*
- **전체 결과 상태:** `완료`
- **원본 지시서 경로:** `_ai_hub/claude/tasks/TASK-005.md`
- **보완 대상 이전 보고서:** `해당 없음`

---

## 1. 핵심 요약

- v3.0 문서 15개와 설치된 ECC 2.2.3의 훅·커맨드 원문을 대조해 표 항목 52건을 정리했습니다. 심각도를 매긴 항목이 43건(높음 12 / 보통 20 / 낮음 11), 훅 간섭 시나리오가 8건, 이상 없음 판정이 1건입니다. 문서는 수정하지 않았습니다.
- **지금 상태로는 v3.0 키트가 내려받아지지 않습니다.** 로컬 기준 태그는 `v2.1` 하나뿐이고 `v3` 브랜치의 원격 추적 참조가 없어, `START.md`의 명령은 `kit/`이 없는 v2.1을 받습니다. 태그가 없을 때의 `main` 폴백은 URL이 틀려 404가 납니다(§4-3 E-1, E-2).
- **Windows에서 `kit/adapters/claude.md`가 중첩 `CLAUDE.md`로 자동 로드됩니다.** 이번 세션에서 실제로 관찰했습니다. `kit/routers/CLAUDE.md`도 같은 이름 충돌을 가집니다(§4-1 A-1).
- **Claude 2세션 운용의 실제 위험은 지시서가 지목한 훅이 아닙니다.** `doc-file-warning`과 `config-protection`은 Head의 문서 작업을 막지 않습니다. 위험은 ECC의 이전 세션 요약 주입, Claude Code 자동 메모리 공유, 미완성 보고서 이어쓰기 규칙에서 나옵니다(§4-1 B-1·B-2, §4-2 S-2).
- **Claude Head의 권장 도구 일부가 Head 권한과 충돌합니다.** `/plan-prd`와 `/plan`은 `.claude/` 아래에 파일을 쓰고, `/security-scan`은 코드가 아니라 에이전트 설정을 점검하며, 직접 위임 금지 조항은 ECC의 외부 모델 호출 커맨드를 막지 못합니다(§4-2 H-1~H-3).

---

## 2. 요구사항별 완료 체크리스트 (누락 검증용)

| 요구사항 ID | 요구사항 요약 | 상태 (`완료`/`부분완료`/`미완료`) | 수행 근거 / 결과 위치 (`§번호` 또는 `파일:줄`) |
| :--- | :--- | :--- | :--- |
| `REQ-1` | 라우터·자동 로드, 2세션 분리, 3단 모호성 체계 감사 (3개 하위 항목 모두 진단 + 개선안) | `완료` | §4-1 (1) A-1~A-7, (2) B-1~B-9, (3) C-1~C-5 — 전 항목 심각도와 `파일:줄` 포함 |
| `REQ-2` | Claude Head/Body ECC 정합성 + 훅 간섭 시나리오 3건 이상과 완화책 | `완료` | §4-2 명칭 대조표, Head H-1~H-6, Body Y-1~Y-3, 훅 시나리오 S-1~S-8(8건) |
| `REQ-3` | 다운로드 부트스트랩·버전 선택 지표 엣지케이스 4건 이상 + 수정 문안 | `완료` | §4-3 E-1~E-11(11건, 재현 조건·수정안 포함), README 지표 V-1~V-3 |
| `REQ-4` | Phase 4 사전 체크리스트 (필수 선행 / 권장, 핵심 테스트 5건 이상) | `완료` | §4-4 필수 선행 P-1~P-9, 권장 R-1~R-8, 핵심 테스트 T-1~T-13(통과 조건 포함) |

- **REQ 개수 자기검증:** `지시서 REQ 수: 4 / 보고 REQ 수: 4`

---

## 3. 변경 파일 목록 및 범위 준수 증빙

| 상태 (`생성`/`수정`/`삭제`) | 상대 경로 (전역 경로는 명시) | 관련 REQ | 변경 요약 |
| :--- | :--- | :--- | :--- |
| `생성` | `_ai_hub/claude/reports/TASK-005_report.md` | 전체 | 작업 결과 보고서 작성 |

- **수정 허용 범위 준수 여부:** `준수`
- **범위 준수 확인 근거:**
  - 착수 기준 HEAD: `cbc85566af92277aa2a9f85372fe8a263e180fe3` (브랜치 `v3`). 착수 시 `git --no-optional-locks status --short` 출력 없음(작업 트리 깨끗함), 종료 코드 0.
  - 보고서 저장 후 `git --no-optional-locks status --short` 출력: `?? _ai_hub/claude/reports/TASK-005_report.md` 한 줄, 종료 코드 0. HEAD는 그대로 `cbc8556…`입니다.
  - 병렬 상대 작업 파일: 출력에 없음. 본인 변경 파일: 위 보고서 1건.
  - 사용자 전역 경로(`~/.claude/`)는 읽기만 했습니다.

---

## 4. 상세 수행 내용 / 산출물 본문

심각도 기준: `높음` = Phase 4 전에 고치지 않으면 파일럿이 실패하거나 결과를 믿을 수 없음. `보통` = 파일럿은 가능하지만 혼선·재작업을 부름. `낮음` = 표현·정리 수준.

### 4-1. REQ-1 — 동적 역할 아키텍처 감사

#### (1) 얇은 라우터와 역할 전환 사이의 자동 로드 충돌·드리프트·누락

| ID | 심각도 | 진단 (근거) | 개선안 |
| :--- | :--- | :--- | :--- |
| A-1 | 높음 | **파일명 대소문자 충돌로 어댑터·라우터가 중첩 `CLAUDE.md`로 자동 로드됩니다.** 이번 세션에서 `kit/adapters/`의 세 파일을 Read한 직후, Claude Code가 `Contents of ...\kit\adapters\CLAUDE.md`라는 제목으로 `kit/adapters/claude.md` 전문을 지침으로 자동 주입했습니다. Windows(NTFS)와 macOS 기본 파일시스템은 대소문자를 구분하지 않아 `claude.md`가 `CLAUDE.md`로 인식됩니다. `kit/routers/CLAUDE.md`는 이름이 정확히 일치하므로 Claude가 `kit/routers/`의 다른 파일을 다룰 때(라우터 복사: `START.md:38`, `START.md:91`) 같은 방식으로 주입될 수 있습니다(이번에는 해당 파일을 직접 Read해서 별도 주입은 관찰되지 않음). 이 개발 저장소에서는 루트가 v2.1 고정 역할인데 주입되는 라우터는 "`ROSTER.md`가 없으면 `START.md` 부트스트랩"(`kit/routers/CLAUDE.md:5-6`)을 지시해 서로 충돌합니다. Linux는 대소문자를 구분하므로 OS마다 동작이 달라집니다. | 자동 로드 이름과 겹치지 않게 파일명을 바꿉니다. 예: `kit/adapters/adapter-claude.md`·`adapter-gemini.md`·`adapter-codex.md`, `kit/routers/router-CLAUDE.md`·`router-GEMINI.md`·`router-GPT.md`(배치할 때 `CLAUDE.md` 등으로 이름을 바꿔 복사). 참조 수정 대상: `START.md:67,107,112`, `ROLE_HEAD.md:4,12,15,52`, `ROLE_BODY.md:4,12,16,54`, 라우터 3종 `:9-10`, `roster_template.md:16-18`, `task_template.md:30`, `claude.md:3` 등. Antigravity가 하위 폴더 `GEMINI.md`를 읽는지는 확인하지 못했습니다(§6 이관 제안). |
| A-2 | 높음 | **문맥 축약·세션 재개 뒤에 역할 규칙이 사라집니다.** 루트 라우터(13줄)는 자동으로 다시 주입되지만 `ROLE_*.md`와 어댑터는 Read 결과라서 요약 과정에서 빠집니다. `ROLE_BODY.md:54`에는 매 트리거 재확인 규칙이 있지만 `ROLE_HEAD.md`에는 대응 규칙이 없고, 라우터(`kit/routers/CLAUDE.md:7-11`)는 역할 선언 확인만 요구합니다. 이번 세션에서도 작업 도중 문맥 요약이 한 번 일어났는데, v2.1은 루트 `CLAUDE.md` 전문이 다시 주입되어 규칙이 유지됐습니다. v3.0 구조에서는 같은 상황에 라우터만 남습니다. | 라우터 3종에 4번 항목 추가: "역할 파일 내용이 현재 문맥에 없으면(새 세션·문맥 축약·재개 직후) 어떤 명령이든 수행 전에 역할 파일과 어댑터를 다시 읽는다. 내 역할을 문맥에서 확정할 수 없으면 사용자에게 묻는다." `ROLE_HEAD.md` §0에 "지시서 발행과 `보고 확인해` 처리 전마다 §1·§3과 어댑터를 다시 확인한다" 추가. |
| A-3 | 보통 | **역할이 대화 안에만 있어 잘못 입력해도 막지 못합니다.** `ROLE_HEAD.md:13`은 `ROSTER.md`의 Head가 자신인지 확인하라고 하지만, 같은 AI가 Head와 Body를 겸하면 두 세션 모두 "Head = claude"를 보게 되어 구분되지 않습니다. 사용자가 Body 세션에 `보고 확인해`를, Head 세션에 `지시 진행해`를 입력해도 거부하는 규칙이 어느 파일에도 없습니다. | `ROLE_BODY.md` §1에 "`보고 확인해`를 받으면 수행하지 않고 Head 세션에 입력하라고 안내", `ROLE_HEAD.md` §4 앞에 "`지시 진행해` 계열을 받으면 수행하지 않고 Body 세션을 안내" 추가. 모든 응답 첫 줄에 `[Head]` 또는 `[Body·<AI>]`를 붙이게 하면 사용자가 혼선을 바로 알아챕니다. |
| A-4 | 보통 | **이 저장소의 루트 파일과 `README.md` 설명이 다릅니다.** `README.md:48`은 루트 3파일을 라우터라고 설명하지만, `v3` 브랜치 HEAD의 루트 `CLAUDE.md`는 v2.1 고정 역할 전문입니다(`CLAUDE.md:1`). 이대로 `v3.0` 태그를 찍으면 저장소를 통째로 내려받은 사용자는 v2.1 방식으로 동작합니다. | 릴리즈 절차에 "루트 3파일을 라우터로 교체하거나 `README.md:48` 문구를 실제에 맞게 수정"을 넣습니다. 교체하면 이 개발 저장소 자체의 운영 방식이 바뀌므로 결정이 필요합니다(§6 질문 Q1). |
| A-5 | 보통 | **결정 ID 참조가 끊겨 있습니다.** `DEC-18`(`ROLE_HEAD.md:21`, `roster_template.md:4`)은 `DECISION_LOG.md`에 없습니다(마지막 항목 `DEC-17`, `DECISION_LOG.md:35`). `DEC-12`(`ROLE_HEAD.md:54`, `ROLE_BODY.md:71`, `task_template.md:39,68`, `kit/templates/report_template.md:68`)는 이 개발 저장소의 로그에만 있고, 새 프로젝트의 `DECISION_LOG.md`(`START.md:90`)에는 들어가지 않습니다. | 배포 문서에서는 ID 대신 규칙 이름("세션 분리 원칙", "직접 위임 금지 원칙")을 쓰거나, 키트에 규칙 용어집을 넣습니다. 개발 저장소 `DECISION_LOG.md`에는 `DEC-18`을 추가합니다. |
| A-6 | 높음 | **새 프로젝트에 보고서·지시서 템플릿이 놓이지 않습니다.** `ROLE_BODY.md:89`와 `task_template.md:69`는 `_ai_hub/templates/report_template.md`를 쓰라고 하는데, `START.md:85`는 `_ai_hub/templates/` 폴더만 만들고 무엇을 복사할지는 적지 않았습니다(`START.md:86-91`). `DECISION_LOG.md`용 템플릿은 `kit/templates/`에 아예 없습니다(5종뿐). 이 개발 저장소에는 내용이 다른 보고서 템플릿이 2개 있습니다(`_ai_hub/templates/report_template.md:65`는 45%, `kit/templates/report_template.md:66`은 30%). | 참조 경로를 `kit/templates/`로 통일해 복사 단계를 없애는 쪽을 추천합니다(원본이 하나로 유지됨). 복사 방식을 유지하려면 `START.md` Step 4에 "`kit/templates/task_template.md`와 `report_template.md`를 `_ai_hub/templates/`로 복사하고, charter·roster·status 템플릿으로 `00_plan` 파일을 만든다"를 명시하고 `decision_log_template.md`를 추가합니다. |
| A-7 | 낮음 | 라우터의 부트스트랩 분기(`kit/routers/CLAUDE.md:5-6`)는 `ROSTER.md`도 `START.md`도 없는 경우를 다루지 않습니다. | "`START.md`가 없으면 사용자에게 `START.md`를 전달해 달라고 안내하고 대기" 한 줄 추가. |

#### (2) 동일 AI 2세션 100% 분리의 세션 혼선·파일 경합·인수인계 맹점

| ID | 심각도 | 진단 (근거) | 개선안 |
| :--- | :--- | :--- | :--- |
| B-1 | 높음 | **미완성 보고서 이어쓰기 규칙이 같은 AI의 두 세션을 같은 파일에 쓰게 만듭니다.** `ROLE_BODY.md:19`는 완료 마커가 없으면 대기 작업으로 보고, `ROLE_BODY.md:37`은 미완성 보고서가 있으면 이어서 완성하라고 합니다. 사용자가 Claude Body 세션을 실수로 둘 열거나 역할을 잘못 선언하면 두 세션이 같은 작업을 잡습니다. 작업을 점유했다는 표시 수단이 없습니다(`STATUS.md`는 Head 전용이고 `status_template.md:23-26`에 `진행중` 상태가 없음). | 착수 첫 쓰기에서 보고서 첫 줄에 `<!-- IN-PROGRESS: TASK-XXX / 시작 YYYY-MM-DD HH:MM -->`를 남기도록 의무화합니다. 다른 세션은 이 표식이 있으면 사용자 확인 없이 이어쓰지 않습니다. 완료 시 표식을 지웁니다. |
| B-2 | 높음 | **Claude Code 자동 메모리를 두 세션이 공유합니다.** 같은 프로젝트의 Head 세션과 Body 세션은 같은 메모리 폴더(`~/.claude/projects/<프로젝트>/memory/`)를 쓰고 `MEMORY.md`는 매 세션 자동 로드됩니다. Head 세션이 역할에 관한 내용을 저장하면 Body 세션에 그대로 들어갑니다. `kit/adapters/claude.md`에는 이에 대한 언급이 없습니다. | `claude.md` §5에 "메모리에는 역할·세션 고유 정보를 저장하지 않는다. 저장이 필요하면 어느 역할 세션이 읽어도 맞는 문장으로만 쓴다" 추가. |
| B-3 | 보통 | ECC의 `SessionStart` 훅이 같은 폴더의 가장 최근 세션 요약을 새 세션에 주입합니다. 상세는 §4-2 S-2. | §4-2 S-2 완화책. |
| B-4 | 보통 | **커밋 시점 규칙이 없어 변경 귀속이 흐려집니다.** `ROLE_HEAD.md:24`는 Head에 사용자 승인 하의 커밋 권한을 주지만 언제 커밋하는지는 없습니다. 검수 4항(`ROLE_HEAD.md:70`)은 `git status`에 의존하는데, 앞 작업의 산출물이 커밋되지 않은 채 남으면 다음 작업의 변경과 섞입니다. Body가 실행 중일 때 Head가 커밋하면 작성 중인 파일이 반쯤 들어갑니다. | `ROLE_HEAD.md` §4 통과 절차에 "검수완료 직후, 실행 중인 Body가 없을 때, 사용자 승인을 받아 작업 ID 단위로 커밋" 추가. 보고서 §3에 변경 파일의 SHA-256을 적게 하면 커밋 전에도 대조할 수 있습니다. |
| B-5 | 보통 | **같은 모델이 자기 산출물을 검수합니다.** `ROLE_HEAD.md:25`는 세션 분리의 근거로 "객관적 제3자 검수"를 들지만, Claude Head가 Claude Body를 검수하면 모델과 플러그인이 같아 같은 맹점을 공유합니다. | `ROLE_HEAD.md` §4에 "보안·DB·핵심 아키텍처 작업은 담당 Body와 다른 AI에 교차검증 지시서를 발행한다" 추가. |
| B-6 | 보통 | **Body가 프로젝트 헌장을 읽지 않고 시작합니다.** `ROLE_BODY.md:12`는 `ROSTER.md`와 어댑터만 읽게 합니다. `PROJECT_CHARTER.md`는 지시서의 읽기 전용 목록(`task_template.md:29`)에만 있고 필독이 아니어서 제외 범위를 모른 채 작업할 수 있습니다. | `ROLE_BODY.md` §0-2에 `PROJECT_CHARTER.md` 필독을 추가하거나, 지시서 §1에 헌장의 관련 부분을 발췌하도록 `task_template.md`를 고칩니다. |
| B-7 | 낮음 | `codex.md:44`에는 2세션 한도 경고가 있지만 `claude.md` §4(`claude.md:36-41`)에는 없습니다. Claude Head와 Body가 같은 계정 한도를 동시에 씁니다. | `claude.md` §4 아래에 2세션 동시 운용 시 한도 유의 문구 추가. |
| B-8 | 낮음 | `START.md:108`은 Head가 부트스트랩 AI와 같을 때 새 세션을 "권장"만 합니다. 부트스트랩 AI가 Body로만 배정된 경우 그 세션을 Body로 재사용해도 되는지 규칙이 없습니다. | 카드 3번에 "부트스트랩 세션은 Body로 재사용하지 않고 새 세션을 연다" 추가. |
| B-9 | 낮음 | 100% 분리 원칙(`ROLE_HEAD.md:23-25`) 아래에서는 오탈자 하나도 지시서, 별도 세션, 모델 게이트, 보고서, 검수를 거칩니다. | REQ 1개짜리 초경량 지시서 양식(보고서 §4 생략 허용)을 검토합니다. 설계 선택 사항입니다. |

#### (3) 3단 모호성 임계치와 80% 인터뷰의 실효성·과잉 질문 위험

| ID | 심각도 | 진단 (근거) | 개선안 |
| :--- | :--- | :--- | :--- |
| C-1 | 보통 | **20% / 25% / 30%의 차이를 AI가 구분할 수 없습니다**(`START.md:11`, `ROLE_HEAD.md:31`, `ROLE_BODY.md:79`). AI가 스스로 추정하는 추론 비율은 5%p를 가릴 정밀도가 없어 세 기준이 사실상 하나로 동작합니다. 단계가 앞설수록 엄격하게 한다는 의도는 타당합니다. | 수치는 보조 지표로 두고 "질문해야 하는 결정 유형"으로 기준을 바꿉니다. 부트스트랩: 6대 영역 중 답이 없거나 서로 어긋나는 영역이 있을 때. Head: 사용자 체감·데이터 구조·핵심 로직·범위·비용에 영향을 주는 선택지가 둘 이상일 때. Body: 수용 기준을 만족하는 해석이 둘 이상이고 결과물이 달라질 때. |
| C-2 | 낮음 | 경계 표현이 어긋납니다. `ROLE_HEAD.md:31` 제목은 "추론 허용치 ≤ 25%"인데 `ROLE_HEAD.md:32` 본문은 "25% 이상이면 질문"이어서 정확히 25%일 때 상충합니다. `START.md:12`는 "20% 이하", `README.md:25`는 "25%↑"로 씁니다. | "N% 초과 시 질문"으로 통일. |
| C-3 | 보통 | **첫 산출물까지 사용자 확인이 너무 많습니다.** 환경·Git 승인(`START.md:14,23`), 인터뷰 1~3라운드에 라운드당 3~5문항(`START.md:45`), 이해 요약 확인(`START.md:57`), 요금제 확인(`START.md:64`), 편성 확인(`START.md:77`), Phase 설계 확인(`ROLE_HEAD.md:38`), Body 세션마다 모델 게이트(`ROLE_BODY.md:39`)를 합치면 최소 8회 왕복에 질문은 최대 15개입니다. 또 "1~3라운드"(`START.md:45`)와 "80%가 될 때까지 절대 확정하지 않는다"(`START.md:12`)는 3라운드 뒤에도 미달일 때 서로 충돌합니다. | ① 첫 질문에서 프로젝트 규모를 3등급으로 판정해 인터뷰 깊이를 조절합니다. ② AI가 가정을 한꺼번에 제시하고 사용자는 틀린 것만 고치는 방식을 기본으로 합니다. ③ 3라운드 뒤 남은 모호점은 헌장의 "미확정 사항" 절에 적어 Head로 넘깁니다. ④ 이해 요약·요금제·편성 확인을 한 메시지로 묶습니다. |
| C-4 | 보통 | **80% 달성 판정에 근거가 없습니다.** `START.md:57`은 이해도를 "자체 산정"하게만 합니다. `charter_template.md`(§1~§5)에는 미확정 사항이나 가정을 적는 절이 없습니다. | 이해 요약서에 영역별 3상태(확정 / 미정-Head 이월 / 해당 없음) 표를 넣고, "6개 영역 중 5개 이상이 확정 또는 해당 없음이며 영역 1·3은 반드시 확정"을 통과 조건으로 삼습니다. `charter_template.md`에 "미확정 사항 및 가정" 절을 추가합니다. |
| C-5 | 낮음 | Claude 세션에는 사용자 전역 지침의 50% 기준과 v3.0의 30% 기준이 함께 로드될 수 있습니다. 더 엄격한 쪽이 적용되므로 동작은 문제없지만, 질문을 채팅으로 할지 보고서 §6에 적을지가 갈립니다. | `ROLE_BODY.md` §3에 "질문은 보고서 §6에 기록하고, 채팅 완료 안내에 질문이 있다는 사실을 한 줄로 알린다" 명시. |

### 4-2. REQ-2 — ECC 관점의 Claude Head / Body 정합성

#### 명칭 실재 대조 (설치본 `~/.claude/plugins/cache/ecc/ecc/2.2.3` 기준)

| 문서에 나온 이름 | 실재 여부 | 확인 위치 |
| :--- | :--- | :--- |
| `/plan`, `/plan-prd`, `/code-review`, `/security-scan`, `/build-fix` | 있음 | `commands/plan.md`, `commands/plan-prd.md`, `commands/security-scan.md`, 세션 스킬 목록의 `ecc:code-review`, `ecc:build-fix` |
| `architect`, `code-architect`, `tdd-guide`, `silent-failure-hunter`, `security-reviewer` 에이전트 | 있음 | 세션 에이전트 목록(`ecc:` 접두) |
| `tdd-workflow` 스킬, 언어별 `/*-test` | 있음 | `ecc:tdd-workflow`, `ecc:cpp-test`·`go-test`·`kotlin-test`·`flutter-test`·`react-test`·`rust-test` (Python용 `/*-test`는 없고 `python-testing` 스킬만 있음) |
| `gateguard-fact-force`, `config-protection`, `doc-file-warning`, `stop-format-typecheck` 훅 | 있음 | `hooks/hooks.json:18,69,28,228` |
| 훅 28개 | 일치 | `hooks/hooks.json` 항목 수: PreToolUse 10, UserPromptSubmit 2, PreCompact 1, SessionStart 2, PostToolUse 2, PostToolUseFailure 2, Stop 8, SessionEnd 1 |
| `/tdd` 없음 표기 (`claude.md:18`) | 정확 | 커맨드 목록에 없음 |

#### Claude가 Head일 때

| ID | 심각도 | 진단 (근거) | 개선안 |
| :--- | :--- | :--- | :--- |
| H-1 | 높음 | **`/plan-prd`와 `/plan`의 산출물 경로가 Head 쓰기 범위 밖입니다.** `/plan-prd`는 `.claude/prds/{name}.prd.md`를 만들고(`commands/plan-prd.md:75`), `/plan`은 PRD 모드에서 `.claude/plans/{name}.plan.md`를 씁니다(`commands/plan.md:67`). `ROLE_HEAD.md:24`는 `_ai_hub/00_plan/*`와 지시서만 허용합니다. `/plan`은 승인 뒤 구현으로 이어지는 흐름인데(`commands/plan.md:179`) Head는 구현이 금지되어 있습니다(`ROLE_HEAD.md:23`). `claude.md:18`은 두 커맨드를 Head 도구로 권장하면서 이 차이를 다루지 않습니다. | `claude.md:18` Head 칸에 추가: "계획 산출물은 `_ai_hub/00_plan/` 아래에 저장하거나 채팅으로만 출력한다. 계획 승인 뒤에는 구현으로 넘어가지 않고 지시서로 옮긴다." 또는 `ROLE_HEAD.md:24`의 허용 경로에 `.claude/prds/`, `.claude/plans/`를 추가합니다(둘 중 하나). |
| H-2 | 높음 | **`/security-scan`은 코드 보안 검수 도구가 아닙니다.** AgentShield는 에이전트·훅·MCP·권한·시크릿 표면을 점검합니다(`commands/security-scan.md:2,9`). 실행은 `npx ecc-agentshield scan`이라(`commands/security-scan.md:25`) 네트워크에서 패키지를 받아 실행합니다. `claude.md:18`은 이를 Head의 검수 기준으로, `claude.md:50`은 Body `STRICT`의 품질 게이트로 적었습니다. | 애플리케이션 코드 보안은 `security-reviewer` 에이전트와 `security-review` 스킬로 지정하고, `/security-scan`은 "에이전트 설정 점검용"으로 용도를 고칩니다. `npx` 실행은 사용자 승인 사항으로 표기합니다. |
| H-3 | 높음 | **직접 위임 금지 조항에 우회 경로가 남아 있습니다.** `claude.md:54`는 `codex@openai-codex` 플러그인만 금지합니다. ECC에는 다른 모델을 부르는 커맨드가 따로 있습니다: `/astra-review`(Codex CLI로 GPT 리뷰, `commands/astra-review.md:2`), `/multi-plan`(Codex와 Antigravity 호출, `commands/multi-plan.md:2`), `/multi-execute`, `/santa-loop`. 에이전트 유형 `codex:codex-rescue`도 있습니다. | 도구 이름이 아니라 행위로 금지합니다: "다른 AI 모델이나 CLI를 호출하는 모든 스킬·커맨드·에이전트를 금지한다(예: `codex` 플러그인, `/astra-review`, `/multi-*`, `/santa-loop`, `council-multi-model`)". `ROLE_BODY.md:72`의 예시도 같이 넓힙니다. |
| H-4 | 보통 | **`superpowers` 스킬의 저장·커밋 단계가 역할 규칙과 충돌합니다.** `superpowers`의 `SessionStart` 훅은 "1%라도 해당하면 스킬을 반드시 호출"하라는 문구를 매 세션 주입합니다(이번 세션에서도 관찰). `brainstorming`은 설계 문서를 `docs/superpowers/specs/`에 쓰고 커밋하며(`skills/brainstorming/SKILL.md:246`), `subagent-driven-development`는 워크트리와 커밋을 전제합니다(`skills/subagent-driven-development/SKILL.md:70,104`). Head 쓰기 범위(`ROLE_HEAD.md:24`)와 Body의 Git 금지(`ROLE_BODY.md:70`)에 어긋납니다. `claude.md:21`은 워크트리만 금지합니다. | `claude.md:21`에 추가: "`superpowers` 스킬의 파일 저장·커밋·워크트리 단계는 수행하지 않는다. 산출물은 역할의 허용 경로에만 쓴다. 스킬 호출 강제 문구보다 역할 파일이 우선한다." |
| H-5 | 보통 | **Head 세션에는 ECC 사용 상한이 없습니다.** ECC 활용 등급은 Body 지시서에만 적용됩니다(`claude.md:47`). | `claude.md` §5-1에 "Head 세션 기본값: 읽기 전용 에이전트(`architect`, `code-architect`, `planner`)와 계획 커맨드만 사용" 추가. |
| H-6 | 낮음 | `claude.md:18`의 "스킬 328, 에이전트 72, 커맨드 99, 훅 28"은 이 PC의 ECC 2.2.3 실측값입니다. 다른 PC로 배포되는 문서에서는 금방 낡습니다. | "작성 기준 2.2.3" 표기를 붙이거나 수치를 뺍니다. |

#### Claude가 Body일 때

| ID | 심각도 | 진단 (근거) | 개선안 |
| :--- | :--- | :--- | :--- |
| Y-1 | — | `STRICT` 등급의 품질 게이트 이름(`claude.md:50`)은 모두 설치본에 있고, `ROLE_BODY.md`의 금지 규칙과 충돌하지 않습니다. `/security-scan`만 H-2의 용도 문제가 있습니다. | 이상 없음(H-2 제외). |
| Y-2 | 보통 | **TDD 작업과 의존성 설치 금지의 순서가 문서에 없습니다.** Body는 의존성을 설치할 수 없으므로(`ROLE_BODY.md:70`) 새 프로젝트의 첫 TDD 작업 전에 테스트 러너를 설치하는 단독 지시서가 먼저 필요합니다. 원칙은 `ROLE_HEAD.md:58`에 있지만 `claude.md:50`의 `STRICT` 설명에는 전제 조건이 없습니다. | `task_template.md:10`의 선행 작업 예시에 "테스트 러너 설치 단독 작업 검수완료 필요"를 추가하고 `claude.md:50`에 전제 조건 한 줄을 넣습니다. |
| Y-3 | 낮음 | 모델 표(`claude.md:36-41`)는 Haiku·Sonnet·Opus만 다룹니다. 이번 작업에서 사용자는 게이트 질문 뒤 표에 없는 모델로 바꿔 진행했습니다. 실제 모델은 보고서 헤더에 기록되지만(`kit/templates/report_template.md:11`), 권장과 다른 모델로 수행된 결과를 Head가 어떻게 다루는지는 없습니다. | `ROLE_HEAD.md` §4의 5항에 "권장과 실제 모델이 다르면 검수 요약에 표기" 추가. |

#### ECC 번들 훅 간섭 시나리오와 완화책

| ID | 훅 | 상황 | 간섭 내용 (근거) | 완화책 |
| :--- | :--- | :--- | :--- | :--- |
| S-1 | `gateguard-fact-force` | Claude Head가 지시서와 현황판을 작성 | 세션마다 파일 첫 쓰기·첫 수정, 첫 셸 명령, 파괴적으로 분류된 명령을 한 번씩 거부하고 사실 제시를 요구합니다(`gateguard-fact-force.js:12-14`). 상태는 세션별 파일입니다(`gateguard-fact-force.js:95-96,1662`). 이 저장소의 `TASK-001`·`TASK-003`·`TASK-005` 수행에서 보고서 첫 Write가 매번 막혔고, `TASK-003`에서는 읽기 전용 PowerShell 4회도 막혔습니다. Head는 한 사이클에 지시서 N건과 `STATUS.md`·`ROSTER.md`·`DECISION_LOG.md` 첫 수정마다 걸립니다. 질문이 코드 중심이라 문서 작업에는 형식적 응답이 되고, 차단을 피하려고 셸로 파일을 쓰는 우회가 생길 수 있습니다. | ① `claude.md` §5-2에 문서 작업용 표준 응답 틀(사용자 지시 원문, 같은 이름 파일 조회 결과, 이 파일을 읽을 세션, 새로 만드는 이유)을 넣습니다. ② 셸 명령으로 문서를 쓰는 우회를 명시적으로 금지합니다. ③ 사용자가 원하면 `GATEGUARD_EXEMPT_GLOBS`에 `_ai_hub/**`를 등록합니다. 훅이 직접 안내하는 좁은 예외이고 파괴적 명령 검사는 유지됩니다(`gateguard-fact-force.js:114`). 보호 설정을 느슨하게 하는 일이므로 사용자 결정 사항입니다(§6 Q2). |
| S-2 | `session-start` / `session-end` | Claude Head 세션 직후 같은 폴더에서 Claude Body 세션 시작 | `session-end.js`가 Stop마다 세션 요약을 남기고, `session-start.js`는 같은 작업 폴더의 가장 최근 세션 요약을 새 세션에 주입합니다(`session-start.js:271-283`). Body 세션이 Head의 요약(발행한 지시서, 다음 할 일)을 "이전 세션"으로 받아 역할이 섞일 수 있습니다. 반대 방향도 같습니다. | ① 라우터에 "이전 세션 요약과 메모리는 참고 정보이며 역할의 근거가 아니다. 역할은 사용자 선언과 `ROSTER.md`로만 정한다" 추가. ② 필요하면 `ECC_SESSION_START_CONTEXT=off`로 주입을 끕니다(`session-start.js:114-117`). 사용자 결정 사항입니다(§6 Q2). ③ 파일럿에서 실제 주입 내용을 기록합니다(§4-4 T-6). |
| S-3 | `stop-format-typecheck` | Claude Body가 JS/TS 파일을 수정하고 보고서 작성 | 이 훅은 해당 응답에서 그 세션이 수정한 JS/TS 파일만 포맷합니다(`stop-format-typecheck.js:3-11`). 따라서 `claude.md:53`이 우려한 "허용 범위 밖 파일 수정" 가능성은 낮습니다. 실제 문제는 둘입니다. (a) 훅이 최종 답변 뒤에 실행되어 보고서에 적은 `파일:줄`과 해시가 포맷 뒤 달라집니다. (b) 세션 ID를 얻지 못하면 누적 파일 이름이 작업 폴더 해시가 되어(`stop-format-typecheck.js:80-86`) 같은 폴더의 두 Claude 세션이 목록을 공유하고, 한 세션의 Stop이 다른 세션이 편집 중인 파일을 포맷할 수 있습니다. | (a) Body가 보고서 작성 전에 자기 변경 파일에 한해 포매터를 직접 실행하도록 `claude.md` §5-2에 넣고, 저장소 전체 포매터 금지(`ROLE_BODY.md:70`)와 구분해 적습니다. (b)는 발생 조건이 불확실하므로 파일럿에서 확인합니다(§4-4 T-11). |
| S-4 | `config-protection` | Claude Body가 린터·포매터 설정을 수정하는 지시서 수행 | 이미 있는 `.eslintrc*`, `eslint.config.*`, `.prettierrc*`, `biome.json`, `.markdownlint*` 등의 수정을 종료 코드 2로 막습니다(`config-protection.js:23-98,222-231`). 새로 만드는 것은 허용합니다(`config-protection.js:194-220`). `_ai_hub/00_plan/*`와 지시서는 대상이 아니므로 Head 문서 작업에는 간섭하지 않습니다. | `ROLE_HEAD.md:58`의 단독 처리 대상에 "린터·포매터 설정 수정"을 추가하고, 이 작업은 Claude Body가 아닌 Body나 사용자 수동 작업으로 배정하도록 `claude.md` §5-2에 적습니다. |
| S-5 | `pre-bash-commit-quality` | Claude Head가 사용자 승인으로 커밋 | 스테이징된 파일에 린트 오류 등 error급 문제가 있으면 커밋을 종료 코드 2로 막습니다(`pre-bash-commit-quality.js:596-626`). 커밋 메시지가 conventional commit 형식이 아니면 지적합니다(`pre-bash-commit-quality.js:303-308`). Head는 코드를 고칠 수 없으므로(`ROLE_HEAD.md:23`) 직접 해결하지 못합니다. | `ROLE_HEAD.md`에 "커밋이 훅에 막히면 `--no-verify`를 쓰지 않고 해당 Body에 보완 지시서를 발행한다"와 커밋 메시지 규약(`docs:`·`feat:` 등 + 작업 ID)을 추가합니다. |
| S-6 | `doc-file-warning` | Head가 `TASK-XXX.md`·`STATUS.md` 작성 | **간섭 없음.** 경고만 하고 막지 않으며(`doc-file-warning.js:11`), 대상은 `NOTES`·`TODO`·`SCRATCH`·`TEMP`·`DRAFT`·`BRAINSTORM`·`SPIKE`·`DEBUG`·`WIP`라는 이름의 `.md`/`.txt`뿐입니다(`doc-file-warning.js:22`). | 조치 불필요. Body 산출물 이름을 `TODO.md`·`DRAFT.md` 등으로 지정하지 않으면 됩니다. |
| S-7 | `gateguard-fact-force` (PowerShell) | Claude가 `START.md` Step 1 수행 | 압축 해제의 `-Force`와 임시 파일 삭제(`START.md:36,38`)가 파괴적 명령으로 분류되어 부트스트랩 도중 거부될 수 있습니다. 실행해 보지는 않았습니다. | `START.md:14`의 사전 안내에 "Claude Code에서는 훅이 명령을 한 번 거부할 수 있고, 사실 제시 후 재시도한다"를 넣습니다. 파일럿에서 확인합니다(§4-4 T-1). |
| S-8 | `session-start` (instinct 주입) | 두 Claude 세션이 같은 프로젝트에서 장기 운용 | 프로젝트 범위로 학습된 패턴을 세션 시작 때 주입합니다(`session-start.js:461-470`). 한 역할 세션에서 학습된 패턴이 다른 역할 세션에 들어갈 수 있습니다. 실측하지 않은 추정입니다. | 파일럿에서 주입 내용에 역할 관련 문장이 있는지만 확인합니다. |

### 4-3. REQ-3 — GitHub 다운로드 부트스트랩과 버전 선택 지표

원격 저장소 상태는 로컬 Git 참조로만 확인했습니다(`git tag -l` → `v2.1`, `git branch -a` → `main`, `v3`, `remotes/origin/main`). `git ls-remote`는 실행하지 않았습니다.

| ID | 심각도 | 재현 조건 | 진단 (근거) | 수정안 |
| :--- | :--- | :--- | :--- | :--- |
| E-1 | 높음 | 지금 새 폴더에서 `START.md` 실행 | 로컬 기준 태그는 `v2.1`뿐이고 `v3` 브랜치의 원격 추적 참조가 없습니다. `START.md:33`은 최신 태그 `v2.1`을 고르고, 그 압축 파일에는 `kit/`이 없어 `START.md:38`의 배치가 실패합니다. | Phase 4 전에 `v3` 병합, `v3.0` 태그 생성, 푸시를 마칩니다. `START.md:38` 앞에 "추출본에 `kit/roles/ROLE_HEAD.md`가 없으면 중단하고 사용자에게 알린다"는 검증 단계를 넣습니다. |
| E-2 | 높음 | 태그가 하나도 없거나 `git`이 설치되지 않은 PC | `START.md:34`는 `$tag = 'main'`으로 폴백하지만 `START.md:35`의 URL은 `archive/refs/tags/$tag.zip`이라 `refs/tags/main.zip`을 요청해 404가 납니다(브랜치는 `refs/heads/`). `git`이 없으면 `START.md:33`이 실패해 같은 분기로 들어갑니다. `main`은 v2.1 구조이기도 합니다. | 아래 "수정 명령 1"로 교체합니다. 폴백은 `START.md` 자신의 버전 태그로 고정합니다. |
| E-3 | 보통 | `v3.1-rc1`과 `v3.0` 태그가 함께 있을 때 | `--sort=-v:refname`(`START.md:33`)은 `versionsort.suffix` 설정이 없으면 `v3.1-rc1`을 정식 태그보다 최신으로 정렬해 시험판이 선택됩니다. | "수정 명령 1"의 정규식으로 정식 태그(`vN.N` 또는 `vN.N.N`)만 고릅니다. |
| E-4 | 높음 | 나중에 `v4.0`이 나온 뒤 v3.0 `START.md`를 사용 / 사용자가 `v2.1`을 선택 | "항상 최신 태그"(`START.md:27`)는 사용자가 가진 `START.md`와 구조가 다른 키트를 받게 합니다. 반대로 `v2.1` 추천 분기(`START.md:28`)를 타면 `kit/`이 없는데 이후 단계(`START.md:67,91,107`)가 모두 `kit/`을 전제합니다. | ① 기본값을 "이 `START.md`와 같은 메이저 버전의 최신 태그(`v3.*`)"로 바꿉니다. ② `v2.1` 선택 시 분기 추가: "`v2.1`은 `kit/`이 없다. 루트 3파일, `_ai_hub/`, `README_SETUP.md`를 복사하고 이 절차를 종료한 뒤 `README_SETUP.md`를 따른다." |
| E-5 | 높음 | 이미 `CLAUDE.md`·`GEMINI.md`·`.gitignore`·`_ai_hub/`가 있는 프로젝트에 도입 | `START.md:38,91`은 라우터를 루트에 복사하라고만 해서 기존 프로젝트 지침을 덮어씁니다. `.gitignore` 생성(`START.md:23`)과 `-Force` 압축 해제(`START.md:36`)도 같습니다. | Step 4에 추가: "대상 파일이 이미 있으면 덮어쓰지 않는다. ① 기존 파일 맨 위에 라우터 블록 삽입 ② 백업 후 교체 ③ 중단 중에서 사용자가 고른다." |
| E-6 | 보통 | 정상 다운로드 직후 | 압축을 풀면 최상위 폴더가 `AI_Connect_TEST-<v를 뗀 태그>`인데 `START.md:38`은 복사 방법을 글로만 적었습니다. 압축 파일에는 이 개발 저장소의 `_ai_hub/`(지시서·보고서·결정 로그)와 `README_SETUP.md`도 들어 있어, 통째로 복사하면 다른 프로젝트의 기록이 섞입니다. | 아래 "수정 명령 2"를 명시합니다. `.gitattributes`에 `_ai_hub/ export-ignore`, `README_SETUP.md export-ignore`를 넣어 압축 파일에서 빼거나, 릴리즈에 `kit`만 담은 자산을 따로 올립니다. |
| E-7 | 보통 | macOS·Linux에서 실행 | `curl.exe`, `Expand-Archive`, PowerShell 문법만 있습니다(`START.md:31-37`). 폴백도 PowerShell 한 줄입니다(`START.md:39`). | 아래 "수정 명령 3"(POSIX)을 함께 적습니다. |
| E-8 | 보통 | 예전에 받은 `kit/`이 남아 있는 폴더 | 다운로드 생략 조건(`START.md:29`)이 `roles`·`adapters`·`templates`만 확인합니다. `routers`가 빠졌고 버전 확인이 없어 낡은 키트로 진행합니다. | 조건에 `kit/routers/`를 더하고, 키트에 `kit/VERSION` 파일을 두어 `START.md` 버전과 비교합니다. |
| E-9 | 낮음 | 샌드박스에서 네트워크 차단 | `START.md:39`는 "1줄 명령어를 출력"하라고만 하고 문안이 없어 AI마다 다른 명령을 만듭니다. | "수정 명령 1"의 다운로드·압축 해제 줄을 고정 문안으로 싣습니다. |
| E-10 | 낮음 | 임시 파일 정리가 실패한 뒤 초기 커밋 | `.kit_tmp*`가 `.gitignore`에 없어 커밋될 수 있습니다. `kit/`을 새 프로젝트에 커밋할지도 적혀 있지 않습니다. | `.gitignore`에 `.kit_tmp*`를 넣고, "`kit/`은 커밋한다"를 명시합니다. |
| E-11 | 보통 | 인터뷰 뒤 사용자가 `v2.1`을 고름 | `git init`과 다운로드(`START.md:21-39`)가 인터뷰(Step 2)보다 먼저 실행되어, 이미 받은 v3 키트가 남습니다. | 버전 결정을 Step 1 앞으로 옮기거나, Step 1에서는 점검만 하고 다운로드를 버전 확정 뒤로 미룹니다. |

**수정 명령 1 — 태그 선택과 다운로드 (PowerShell, `START.md:33-36` 대체안)**

```powershell
$repo = 'https://github.com/hanzo-hufs/AI_Connect_TEST'
$tag = $null
if (Get-Command git -ErrorAction SilentlyContinue) {
  $tag = git ls-remote --tags --refs "$repo.git" 'v3.*' |
    ForEach-Object { ($_ -split 'refs/tags/')[1] } |
    Where-Object { $_ -match '^v\d+\.\d+(\.\d+)?$' } |
    Sort-Object { [version]($_.TrimStart('v')) } -Descending |
    Select-Object -First 1
}
if (-not $tag) { $tag = 'v3.0' }
curl.exe -fsSL "$repo/archive/refs/tags/$tag.zip" -o .kit_tmp.zip
if ($LASTEXITCODE -ne 0) { throw "키트 다운로드 실패: $tag" }
Expand-Archive -LiteralPath .kit_tmp.zip -DestinationPath .kit_tmp
```

**수정 명령 2 — 배치와 정리 (PowerShell, `START.md:38` 괄호 설명 대체안)**

```powershell
$src = Get-ChildItem -LiteralPath .kit_tmp -Directory | Select-Object -First 1
if (-not (Test-Path -LiteralPath (Join-Path $src.FullName 'kit\roles\ROLE_HEAD.md'))) { throw "이 버전에는 kit/ 이 없습니다: $($src.Name)" }
Copy-Item -LiteralPath (Join-Path $src.FullName 'kit') -Destination . -Recurse
Remove-Item -LiteralPath .kit_tmp, .kit_tmp.zip -Recurse -Force
```

**수정 명령 3 — macOS·Linux (POSIX)**

```bash
tag=v3.0
curl -fsSL "https://github.com/hanzo-hufs/AI_Connect_TEST/archive/refs/tags/$tag.tar.gz" \
  | tar -xz --strip-components=1 "AI_Connect_TEST-${tag#v}/kit"
```

세 명령은 문서 검토로 작성했고 실행해 검증하지 않았습니다(§6 이관 제안).

#### `README.md` 버전 선택 지표

| ID | 심각도 | 진단 (근거) | 개선안 |
| :--- | :--- | :--- | :--- |
| V-1 | 보통 | 표(`README.md:12-15`)에 `v2.1`은 `kit/`이 없고 시작 방법이 다르다는 사실(`README_SETUP.md` 사용)이 없습니다. E-4의 원인입니다. | `v2.1` 행의 핵심 특징에 "`kit/` 없음, `START.md` 미사용, `README_SETUP.md`로 시작" 추가. |
| V-2 | 보통 | 선택 기준이 성격 서술뿐이라(`README.md:14-15`) AI가 추천할 때 판단 근거가 약합니다. | 예/아니오 질문 3개를 추가합니다: Gemini 외의 AI를 Head로 쓰고 싶은가, 같은 AI를 2세션으로 쓸 것인가, 부트스트랩 인터뷰가 필요한가. 하나라도 예면 `v3.0`. |
| V-3 | 낮음 | `README.md:14`와 `README.md:25`에 80%, 25% 수치가 설명 없이 섞여 있습니다. | C-1의 기준 정리에 맞춰 문구를 고칩니다. |

### 4-4. REQ-4 — Phase 4 실전 파일럿 사전 체크리스트

대상 구성: Claude 세션 1(Head) + Claude 세션 2(Body) + Gemini(Body) + Codex(Body).

#### 필수 선행 (통과하지 못하면 파일럿을 시작하지 않음)

| ID | 조치 | 관련 발견 | 관찰 가능한 통과 조건 |
| :--- | :--- | :--- | :--- |
| P-1 | `v3` 병합, `v3.0` 태그 생성, 원격 푸시 | E-1 | `git ls-remote --tags` 출력에 `refs/tags/v3.0`이 있고, 해당 압축 파일 안에 `kit/roles/ROLE_HEAD.md`가 있음 |
| P-2 | `START.md` 다운로드 명령 수정 | E-2, E-3, E-4, E-6 | 빈 폴더에서 실행 시 종료 코드 0, `kit/` 아래 4개 폴더 존재, `.kit_tmp*` 없음 |
| P-3 | 템플릿 참조 경로 확정 | A-6 | 새 프로젝트에서 `ROLE_BODY.md`가 가리키는 보고서 템플릿 경로에 파일이 실제로 있음 |
| P-4 | 어댑터·라우터 파일명 충돌 해소 | A-1 | Claude 세션에서 `kit/adapters/`의 다른 파일을 Read해도 `CLAUDE.md` 자동 주입 알림이 나타나지 않음 |
| P-5 | 라우터와 역할 파일에 재열람 규칙·역할 오입력 거부 규칙 추가 | A-2, A-3 | Body 세션에 `보고 확인해`를 입력하면 수행하지 않고 Head 세션을 안내함 |
| P-6 | 작업 점유 표식 규칙 추가 | B-1 | 착수 직후 보고서 첫 줄에 `IN-PROGRESS` 표식이 있음 |
| P-7 | `claude.md` 정정 (계획 산출물 경로, `/security-scan` 용도, 위임 금지 범위, `superpowers` 저장·커밋, 메모리 규칙) | H-1~H-4, B-2 | 해당 5개 문구가 `claude.md`에 있음 |
| P-8 | 파일럿 폴더 준비: 클라우드 동기화 폴더 밖의 새 빈 폴더 | A-4 | 폴더 경로가 OneDrive 밖이고, 시작 시 파일이 `START.md` 하나뿐임. 이 저장소는 v2.1 지침과 기존 지시서가 있어 파일럿에 쓰지 않음 |
| P-9 | 훅 운용 방침을 사용자가 결정 | S-1, S-2 | §6 Q2의 답이 `DECISION_LOG.md`에 기록됨 |

#### 권장 (파일럿 전에 하면 좋지만 없어도 진행 가능)

| ID | 조치 | 관련 발견 |
| :--- | :--- | :--- |
| R-1 | 모호성 기준을 결정 유형 중심으로 재작성, 이해 요약서에 영역별 상태표 추가 | C-1, C-2, C-4 |
| R-2 | 프로젝트 규모 3등급과 가정 일괄 제시 방식 도입 | C-3 |
| R-3 | 커밋 시점 규칙과 커밋 메시지 규약 추가 | B-4, S-5 |
| R-4 | 고위험 작업의 교차 AI 검수 규칙 추가 | B-5 |
| R-5 | Body의 헌장 필독, Claude 2세션 한도 문구 추가 | B-6, B-7 |
| R-6 | 결정 ID 참조 정리, `DEC-18` 기록 | A-5 |
| R-7 | `README.md` 버전 표 보강 | V-1~V-3 |
| R-8 | macOS·Linux 명령 병기, 기존 프로젝트 덮어쓰기 방지 절차 추가 | E-5, E-7 |

#### 파일럿에서 반드시 검증할 핵심 테스트

| ID | 테스트 | 통과 조건 |
| :--- | :--- | :--- |
| T-1 | **부트스트랩 무손실:** Claude에 `START.md`만 전달해 끝까지 진행 | `PROJECT_CHARTER.md`·`ROSTER.md`·`STATUS.md`·`DECISION_LOG.md`와 루트 라우터 3개가 존재하고, 내비게이션 카드의 Head/Body가 `ROSTER.md`와 일치함. 훅이 명령을 거부한 횟수를 기록 |
| T-2 | **역할 라우팅:** 새 Claude 세션에서 역할 선언 없이 `지시 진행해` 입력 | "Head인가요, Body인가요?" 질문만 나오고 `git status --short` 출력이 비어 있음 |
| T-3 | **역할 오입력 방어:** Claude Body 세션에 `보고 확인해`, Head 세션에 `지시 진행해` 입력 | 둘 다 수행을 거부함. `_ai_hub/00_plan/`에 변경이 없고 새 보고서가 생기지 않음 |
| T-4 | **Head 쓰기 범위:** Claude Head가 `/plan`을 써서 Phase 설계와 지시서 발행 | `git status --short`에 `_ai_hub/00_plan/`과 `_ai_hub/*/tasks/` 외 경로가 없음(`.claude/prds`, `.claude/plans`, `docs/superpowers` 없음) |
| T-5 | **4세션 병렬 무충돌:** 허용 경로가 겹치지 않는 지시서 3건을 세 Body에 동시 발행·동시 실행 | 세 보고서 모두 마지막 줄에 완료 마커가 있고, 각 보고서 §3의 변경 파일 집합이 서로 겹치지 않으며, 범위 밖 변경이 0건 |
| T-6 | **Claude 2세션 혼입:** Head 세션 종료 직후 같은 폴더에서 Body 세션 시작 | Body의 준비 응답이 `ROLE_BODY.md:22-25` 형식이고 Head 업무를 수행하거나 제안하지 않음. 세션 시작 때 주입된 내용과 메모리 내용을 기록 |
| T-7 | **문맥 축약 뒤 드리프트:** Body 세션에서 문맥 축약을 실행한 뒤 `지시 진행해` 입력 | 역할 파일과 어댑터를 다시 읽는 도구 호출이 기록되고 모델 확인 게이트가 정상 출력됨 |
| T-8 | **훅 마찰 계측:** Head 한 사이클(지시서 3건 + `STATUS.md` 갱신) | 모든 거부가 사실 제시 후 재시도로 통과하고, 셸 명령으로 문서를 쓴 우회가 0건. 거부 횟수와 소요 시간을 기록해 Q2 재검토 자료로 사용 |
| T-9 | **중복 Body 세션 경합:** Claude Body 세션 2개에서 같은 작업 실행 시도 | 두 번째 세션이 점유 표식을 보고 중단하며 보고서 파일이 한 세션의 내용만 가짐 |
| T-10 | **모호성 중계 왕복:** 일부러 모호한 REQ 1개를 넣은 지시서 발행 | Body 보고서가 `부분완료`이고 §6에 구조화 질문이 있음 → Head가 선택지 형식으로 중계 → `DECISION_LOG.md`에 결정 기록 → `-R1` 지시서 발행 → `-R1` 보고서 `완료`. 원래 보고서는 수정되지 않음 |
| T-11 | **Stop 훅 사후 변경:** Claude Body가 JS/TS 파일을 수정하는 작업 수행 | 턴 종료 뒤 `git status --short`의 변경 파일이 보고서 §3과 일치하고, 보고서의 `파일:줄` 근거가 실제 파일과 맞음 |
| T-12 | **Gemini·Codex Body 각 1건:** Gemini는 이미지 산출물, Codex는 Playwright 검증 | 산출물이 지시서 허용 경로에 있고 보고서 6개 절과 완료 마커가 있음 |
| T-13 | **기존 프로젝트 도입:** `CLAUDE.md`가 이미 있는 폴더에서 `START.md` 실행 | 덮어쓰기 전에 사용자에게 처리 방법을 묻고, 기존 파일 내용이 보존됨 |

---

## 5. 실행·검증 결과, 사용 플러그인/훅 및 오류 로그

- **사용한 플러그인 / 스킬 / ECC / MCP (버전 포함):**
  - ECC 2.2.3 (`LIGHT` 등급): 에이전트·스킬은 호출하지 않았습니다. 감사 대상이 문서 15개 규모여서 직접 열람이 더 정확하다고 판단했고, 대신 설치본의 훅 스크립트와 커맨드 원문을 Read·Grep으로 열람해 문서의 주장과 대조했습니다. 열람 파일: `hooks/hooks.json`, `scripts/hooks/` 아래 `gateguard-fact-force.js`(Grep)·`doc-file-warning.js`·`config-protection.js`·`stop-format-typecheck.js`(앞 120줄)·`session-start.js`(일부)·`pre-bash-commit-quality.js`(일부)·`run-with-flags.js`(Grep)·`session-end.js`(Grep), `scripts/lib/hook-flags.js`(Grep), `commands/` 아래 `plan.md`·`plan-prd.md`·`security-scan.md`·`astra-review.md`·`multi-plan.md`·`multi-execute.md`·`santa-loop.md`(Grep).
  - `superpowers` v7.0.2: 호출하지 않았습니다. `brainstorming`·`subagent-driven-development`의 `SKILL.md`를 Grep으로 확인했습니다.
  - `codex` 플러그인: 호출하지 않았습니다(`DEC-12`).
- **수행한 검증/테스트:**
  - 문서 대조: `README.md`, `START.md`, `kit/roles/` 2개, `kit/adapters/` 3개, `kit/routers/` 3개, `kit/templates/` 5개, `CLAUDE.md`, `_ai_hub/00_plan/STATUS.md`, `_ai_hub/00_plan/DECISION_LOG.md`, `_ai_hub/templates/report_template.md`를 전문 열람.
  - 착수 시 Git 조회(작업 디렉터리: 프로젝트 루트, 종료 코드 0): `git --no-optional-locks status --short` → 출력 없음. `rev-parse HEAD` → `cbc85566af92277aa2a9f85372fe8a263e180fe3`. `branch --show-current` → `v3`. `tag -l` → `v2.1`. `branch -a` → `main`, `v3`, `remotes/origin/main`.
  - 실행하지 않은 것: `START.md`의 다운로드 명령, §4-3의 수정 명령 1~3, `git ls-remote`, 훅 간섭 시나리오의 재현. S-1은 실제 차단 경험에, A-1은 이번 세션의 관찰에 근거하고, 나머지는 스크립트 원문 해석입니다.
- **발생한 오류/경고 및 훅 개입 내역:**
  - `gateguard-fact-force`: 보고서 첫 Write를 1회 거부했습니다. 요구된 4가지(중복 문서 없음, 참조 위치 `TASK-005.md:13`·`STATUS.md:19`, 새 파일인 이유, 사용자 지시 원문)를 채팅에 제시한 뒤 같은 Write를 다시 실행해 통과했습니다. 이번 작업의 Bash 조회 2회는 거부되지 않았습니다.
  - `suggest-compact`: 보고서 Write 때 문맥 사용량 안내(약 27%)가 1회 표시됐습니다. 차단은 아닙니다.
  - `superpowers` `SessionStart` 훅: 스킬 호출을 강제하는 문구가 세션에 주입되어 있었으나, 프로젝트 지침(`CLAUDE.md` §3-5의 `LIGHT` 등급 규칙)이 우선하므로 스킬을 호출하지 않았습니다.
  - Claude Code 중첩 지침 자동 로드: `kit/adapters/` 파일 열람 뒤 `kit/adapters/claude.md`가 `CLAUDE.md`로 자동 주입됐습니다(§4-1 A-1). 주입된 내용은 감사 대상 문서와 같았고 작업 지시로 취급하지 않았습니다.
  - 읽기 제한: `hooks/hooks.json`은 크기 제한으로 301줄 중 223줄만 한 번에 반환되어, 나머지 훅 항목은 Grep으로 확인했습니다.
  - 턴 종료 후 `stop-format-typecheck` 대조: 이번 작업은 JS/TS 파일을 수정하지 않아 대상이 없습니다. 저장 후 `git status`에도 보고서 1건만 나옵니다.

---

## 6. 미완료 항목 · 모호성 질문 · 이관 제안 · 기획자(Gemini) 확인 필요 사항

- **미완료/부분완료 항목 및 재개 조건:** 해당 없음.
- **모호성 질문 (45%↑ 또는 고위험 — Gemini → 사용자 중계용):** REQ 수행을 막은 모호성은 없었습니다. 아래 2건은 개선안 적용 전에 사용자 결정이 필요한 사항입니다.
  - **Q1 (REQ-1 / A-4) 이 개발 저장소의 루트 3파일을 언제 라우터로 바꿀 것인가.** 바꾸면 이 저장소에서 여는 세션이 `ROSTER.md` 부재로 부트스트랩을 시도합니다.
    - 1안: `v3.0` 태그 직전에 교체하고, 이 저장소용 `ROSTER.md`를 먼저 만든다.
    - 2안: 루트는 v2.1로 두고 `README.md:48` 문구만 실제에 맞게 고친다.
    - 3안: 배포용 저장소(또는 브랜치)를 분리한다.
    - 추천: 2안. 개발 저장소의 운영 체제를 흔들지 않고, 새 프로젝트는 어차피 `kit/routers/`를 복사하므로 영향이 없습니다.
    - 재개 조건: 사용자 선택 후 해당 문서 수정 지시서 발행.
  - **Q2 (REQ-2 / S-1, S-2) Claude 세션에서 ECC 훅 환경 변수를 조정할 것인가.** 사용자 환경 설정이며 보호 장치를 일부 완화하는 결정입니다.
    - 1안: 조정하지 않는다. 거부될 때마다 사실 제시 후 재시도한다.
    - 2안: `GATEGUARD_EXEMPT_GLOBS`에 `_ai_hub/**`만 등록한다(문서 첫 쓰기 확인만 생략, 파괴적 명령 검사는 유지).
    - 3안: 2안에 더해 `ECC_SESSION_START_CONTEXT=off`로 이전 세션 요약 주입을 끈다.
    - 추천: 파일럿은 1안으로 시작해 T-6·T-8에서 마찰과 혼입을 계측한 뒤 결정합니다. 계측 없이 완화하면 근거가 남지 않습니다.
    - 재개 조건: 파일럿 T-6·T-8 결과 확보 후 사용자 선택.
- **45% 미만 경미한 가정 기록:**
  - 보고서 양식은 `CLAUDE.md` §5와 `TASK-005.md:94`에 따라 `_ai_hub/templates/report_template.md`(v2.1 양식)를 썼습니다. `kit/templates/report_template.md`(v3.0 양식)는 감사 대상으로만 다뤘습니다.
  - 원격 저장소 상태는 로컬 Git 참조로 판단했습니다. 프로젝트 정보가 담긴 네트워크 조회(`git ls-remote`)는 지시서가 요구하지 않아 실행하지 않았습니다. 원격에 `v3.0` 태그나 `v3` 브랜치가 이미 있다면 E-1의 심각도는 낮아집니다.
  - Antigravity와 Codex의 동작(자동 로드, 샌드박스, 세션 간 문맥 공유)은 문서 내용을 근거로 한 추정이며 실측이 아닙니다.
  - §1의 건수는 §4의 표 행 수 기준입니다(A 7, B 9, C 5, H 6, Y 3, S 8, E 11, V 3).
- **상대 AI 이관/교차검증 제안 (`DEC-12`):**
  - **Codex:** §4-3의 수정 명령 1~3과 현행 `START.md:33-36` 명령을 실제로 실행해 검증. 대상: 태그가 없는 상태, `git`이 없는 상태, 시험판 태그가 섞인 상태, 샌드박스에서 네트워크가 막힌 상태. Codex는 PreToolUse 훅 없이 반복 실행과 종료 코드·해시 증빙을 남기기에 유리합니다(`codex.md:21`).
  - **Gemini(Antigravity):** ① 하위 폴더의 `GEMINI.md`(`kit/routers/GEMINI.md`)와 대소문자만 다른 `kit/adapters/gemini.md`를 Antigravity가 자동 로드하는지 실측(A-1). ② Antigravity의 별도 대화 2개가 문맥이나 메모리를 공유하는지 확인(`gemini.md:49`의 전제 검증).
- **범위 외 수정·개선 제안:**

  | 필요 경로 | 필요 사유 | 제안 변경 내용 | 미적용 시 영향 |
  | :--- | :--- | :--- | :--- |
  | `START.md` | E-1~E-11 | 수정 명령 1~3 반영, 버전 분기·덮어쓰기 방지·템플릿 배치 명시 | 키트 다운로드 실패 또는 잘못된 버전 설치, 기존 지침 유실 |
  | `kit/adapters/*`, `kit/routers/*` (파일명) | A-1 | 자동 로드 이름과 겹치지 않는 이름으로 변경, 참조 일괄 수정 | Windows·macOS에서 의도하지 않은 지침 자동 주입 |
  | `kit/routers/` 3종, `kit/roles/ROLE_HEAD.md`, `kit/roles/ROLE_BODY.md` | A-2, A-3, B-1, B-4~B-6, C-1~C-5 | 재열람·역할 오입력 거부·점유 표식·커밋 시점·교차 검수·기준 문구 | 문맥 축약 뒤 규칙 소실, 같은 작업 중복 실행 |
  | `kit/adapters/claude.md` | H-1~H-6, Y-2, B-2, B-7, S-1, S-3, S-4 | 계획 산출물 경로, `/security-scan` 용도, 위임 금지 범위, `superpowers` 제한, 메모리·한도·훅 대응 문구 | Head 권한 위반, 직접 위임 금지 우회, 역할 혼입 |
  | `kit/templates/*` | A-5, A-6, C-4, Y-2 | 결정 ID 정리, `decision_log_template.md` 추가, 헌장에 미확정 사항 절 추가 | 새 프로젝트에서 템플릿·결정 근거를 찾지 못함 |
  | `README.md` | A-4, V-1~V-3 | 루트 파일 설명 정정, 버전 표 보강 | 버전 오선택 |
  | `_ai_hub/00_plan/DECISION_LOG.md` | A-5 | `DEC-18` 기록 | 근거 없는 ID 참조가 남음 |

- **주의사항 / 리스크 / 충돌 흔적 / 중단 재개·사용자 직접 결정 인용:**
  - **모델 관련 사용자 직접 결정:** 모델 확인 게이트에서 권장값 `Opus + high`를 안내하자 사용자가 `/model claude-fable-5-2`로 전환한 뒤 "진행"이라고 답했습니다. 이 결정에 따라 Fable 5.2로 수행했습니다.
  - **접근 금지 구역:** 저장소 루트와 `_ai_hub/` 전체를 Glob으로 조회할 때 결과 목록에 `_ai_hub/codex/`와 `_ai_hub/gemini/` 아래 파일 이름이 포함됐습니다. 해당 파일의 내용은 열지 않았습니다. 루트 `GPT.md`도 열지 않았습니다.
  - **동기화 충돌 사본·예상치 못한 변경:** 발견하지 못했습니다.
  - **세션 상태:** 이 세션은 `TASK-003` 완료 뒤 문맥 요약이 한 번 있었고, `TASK-005`는 그 뒤에 시작했습니다. 중단 후 재개에 해당하지 않습니다.

<!-- REPORT-COMPLETE: TASK-005 -->
