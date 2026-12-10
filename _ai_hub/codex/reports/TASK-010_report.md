# 결과 보고서: [TASK-010] v4.0 키트 Codex 실측 검증

> **작성 규칙:** 이 템플릿의 6개 섹션(§1~§6)과 헤더의 실행 모델 정보 3필드를 모두 유지하세요. 해당 사항이 없어도 삭제하지 말고 `해당 없음`으로 기재합니다.
> **통일 상태 사전:** 전체 결과 상태(`완료` / `부분완료` / `차단됨`), 개별 REQ 상태(`완료` / `부분완료` / `미완료`).
> **완료 마커 주의:** 아래 최하단의 자리표시자 줄은 모든 섹션 작성이 끝난 **마지막 쓰기 시** 삭제하고, 파일의 마지막 비어 있지 않은 줄에 `<!-- REPORT-COMPLETE: <실제작업ID> -->`를 정확히 기재하세요.

- **작업 ID:** `TASK-010`
- **참조 지시서 버전:** `v1`
- **담당 AI:** `codex`
- **지시서 권장 모델 / 추론 수준:** `GPT-6.2 Sol + high`
- **실제 수행 모델 / 추론 수준:** `GPT-6.2 Sol (gpt-6.2-sol)` / `high` (사용자가 확인한 앱 설정값, 실행 시 추론 수준은 세션 내 독립 확인 불가)
- **권장 대비 모델 일치 여부:** `일치` (세션에 표시된 모델과 사용자 확인 앱 설정 기준)
- **수행 완료 시각:** 2026-12-10 20:31 (KST)
- **전체 결과 상태:** `완료`
- **원본 지시서 경로:** `_ai_hub/codex/tasks/TASK-010.md`
- **보완 대상 이전 보고서:** `해당 없음`

---

## 1. 핵심 요약

- Codex 네이티브 협업 도구 6개의 노출과 부모 모델 상속 인터페이스를 확인했습니다. 이번 감사에서 하위 에이전트는 실행하지 않았습니다.
- 동일 계약의 LF와 CRLF 해시가 달랐습니다. Git의 `eol=lf`는 필터를 거친 재생성에 적용됐으며, 직접 CRLF로 저장하면 작업 트리 diff가 없어도 원시 바이트 해시가 바뀌었습니다.
- 시뮬레이션 4,800회에서 `Cap=2`는 `Cap=1` 대비 유휴율을 낮췄고, 빠른 발행 조건에서는 `Cap=3`의 추가 이득이 작았습니다.
- 다운로드 구조 검증, Pre-Flight 계약 상태 대조, 부분완료 마커 이후 재개 및 검수 큐 계산에 필요한 수정안을 정리했습니다.

---

## 2. 요구사항별 완료 체크리스트 (누락 검증용)

> 지시서의 모든 `REQ-N` 개수만큼 행을 생성하고, `수행 근거 / 결과 위치`에는 반드시 `§번호` 또는 `파일경로:줄번호`를 포함하세요.

| 요구사항 ID | 요구사항 요약 | 상태 (`완료`/`부분완료`/`미완료`) | 수행 근거 / 결과 위치 (`§번호` 또는 `파일:줄`) |
| :--- | :--- | :--- | :--- |
| `REQ-1` | Codex 서브에이전트·Plus 인벤토리 | 완료 | §4-1 도구·권한·모델 확인 범위 및 어댑터 §6 교체 문안 |
| `REQ-2` | CRLF/LF 계약 SHA-256 실측 | 완료 | §4-2 PowerShell/Python 실측값·Git 필터 대조·직접 저장 재현 |
| `REQ-3` | 큐 상한과 무효화 손실 시뮬레이션 | 완료 | §4-3 시드·24조건·4,800회 수치 및 재현 코드 |
| `REQ-4` | v4.0 파일·프로토콜 교차 감사 | 완료 | §4-4 대상 및 심각도별 근거·최소 수정안, §5 파서·경로 검사 |

- **REQ 개수 자기검증:** `지시서 REQ 수: 4 / 보고 REQ 수: 4`

---

## 3. 변경 파일 목록 및 범위 준수 증빙

| 상태 (`생성`/`수정`/`삭제`) | 상대 경로 (전역 경로는 명시) | 관련 REQ | 변경 요약 (필요 시 SHA-256) |
| :--- | :--- | :--- | :--- |
| 생성 | `_ai_hub/codex/reports/TASK-010_report.md` | 전체 | 검증 결과 보고서 |
| 생성 후 삭제 | `$env:TEMP\ai_connect_v4_hash_*`, `$env:TEMP\ai_connect_v4_queue_*` | `REQ-2`, `REQ-3` | 임시 Git 저장소, 테스트 및 시뮬레이션 파일. 정확한 경로와 삭제 확인은 §5 |

- **수정 허용 범위 준수 여부:** `준수`
- **범위 준수 확인 근거:** 착수 HEAD와 `refs/heads/v4`가 모두 `d99d531ee87abb1a3bc35b88c469f97dd028cbd3`였고 `git --no-optional-locks status --short`의 착수 출력은 비어 있었습니다. 저장 후 전체 Git 상태 출력은 `?? _ai_hub/codex/reports/TASK-010_report.md` 1건이었고 병렬 작업 경로 표시는 없었습니다. 종료 HEAD가 같았고 검토 파일·원본 지시서 24개의 SHA-256이 보고서 작성 전후 모두 일치했습니다.

---

## 4. 상세 수행 내용 / 산출물 본문

### 4-1. REQ-1 · 현재 Codex 세션 인벤토리

| 노출 도구 | 권한과 제약 | 확인 근거 |
| :--- | :--- | :--- |
| `collaboration.spawn_agent` | 자식 채팅 생성. 현재 세션의 동시 활성 슬롯은 루트 포함 4개이며, 이번 지시서는 위임을 금지합니다. `fork_turns="all"`은 대화 이력·부모 모델·추론 수준을 상속하고 개별 모델·추론 수준을 지정할 수 없습니다. `fork_turns="none"`은 이력 없이 시작하며 허용된 모델·추론 수준을 명시할 수 있습니다. 읽기 전용·쓰기 경로를 따로 강제하는 인자는 없습니다. | 현재 세션 도구 스키마 확인 |
| `collaboration.send_message` | 기존 에이전트에 메시지를 전달합니다. 새 작업 턴을 시작하지 않습니다. | 도구 스키마 확인 |
| `collaboration.followup_task` | 유휴 상태의 자식에게 작업을 전달하고 턴을 시작할 수 있습니다. 실행 중이면 메시지를 전달합니다. | 도구 스키마 확인 |
| `collaboration.interrupt_agent` | 자식의 실행 중 턴을 중단하며 이후 후속 작업이 가능합니다. | 도구 스키마 확인 |
| `collaboration.list_agents` | 현재 작업 트리의 에이전트를 읽기 전용으로 조회합니다. | 실제 실행 결과 `/root` 1개, `running` |
| `collaboration.wait_agent` | 에이전트 메시지·상태 갱신이나 사용자 입력을 기다립니다. 타임아웃이 있으며 대기 자체는 검증이 아닙니다. | 도구 스키마 확인 |

- `gpt-6.2-sol`은 이 채팅에서 확인한 모델입니다. `high`는 사용자가 확인한 앱 설정값입니다. `gpt-6.2-astra`는 자식 모델 선택 목록에 표시됐고 공식 문서상 Plus 대상이지만, 이 계정의 데스크톱 모델 선택기·잔여 한도·실제 실행은 세션 내 미확인입니다. 로컬 `codex --version`은 `codex-cli 0.172.0`을 반환했습니다. 자식 실행을 통한 손자·권한·상속 실증은 수행하지 않았습니다. [OpenAI 모델 출시 안내](https://openai.com/index/introducing-gpt-6-2-astra-sol/) · [Codex 모델 가이드](https://learn.chatgpt.com/docs/models?surface=app) · [Codex 서브에이전트 문서](https://learn.chatgpt.com/docs/agent-configuration/subagents)

**`kit/adapters/adapter-codex.md` §6 교체용 문안**

> ## 6. 네이티브 서브에이전트 팬아웃 규격 (`DEC-23` ② · `DEC-24` ④)
>
> - **세션별 확인.** 현재 세션의 네이티브 협업 도구 노출과 프로젝트·호스트의 위임 허용을 먼저 확인한다. 확인된 도구는 `collaboration.spawn_agent`, `send_message`, `followup_task`, `interrupt_agent`, `list_agents`, `wait_agent`다. 동시 자식 수는 도구의 현재 가용 슬롯과 프로젝트 상한 3개 중 작은 값으로 제한한다. 이번 실측 세션은 루트 포함 총 4슬롯이었다.
> - **Head와 Body.** Head는 읽기 전용 검토만, Body는 지시서 헤더가 명시적으로 허용하고 2건 이상이 독립적이며 읽기·쓰기 경계가 서로 충돌하지 않을 때만 하위 1단계로 분배한다. 더 엄격한 호스트·지시서의 금지가 우선한다.
> - **모델.** 쓰기 하위 작업은 전체 이력 상속(`fork_turns="all"`, 기본값)으로 부모 모델·추론 수준을 상속하며 `model`·`reasoning_effort`를 덮어쓰지 않는다. 읽기 전용 하위 작업에서만 호스트가 허용하는 하위 모델을 `fork_turns="none"`과 명시적 모델·추론 수준으로 선택할 수 있다. 독립 이력에는 역할·금지사항·경로·검증 기준을 전달한다. 모델 접근과 한도는 사용자 계정·클라이언트별로 확인한다.
> - **권한과 증빙.** 읽기 전용 경계와 쓰기 허용 경로를 지시서·하위 프롬프트에 명시한다. 도구 스키마만으로 하위 에이전트의 파일 권한을 제한할 수 없으므로 호스트 격리가 요구되거나 외부 쓰기 위험을 제어할 수 없는 작업은 부모가 직접 수행한다. 타 AI 호출, 추가 위임, Git 상태 변경, `_ai_hub/` 쓰기를 금지한다. 부모가 결과를 검증해 §4-0에 기록한다.
> - **폴백.** 도구 미노출, 권한 금지, 읽기·쓰기 범위 충돌 또는 가용 한도 부족이면 단일 세션에서 실행하고 §4-0에 사유를 쓴다. `TASK-010`에서는 위임 금지에 따라 조회만 검증했다.

### 4-2. REQ-2 · Windows SHA-256과 Git 줄바꿈

PowerShell 7.6.9, Python 3.12.6, Git 2.46.0.windows.1을 사용했습니다. 동일 UTF-8 무 BOM 텍스트 `# contract v1`, `size=4` 두 줄에 끝 줄바꿈을 포함했습니다. 프로젝트가 OneDrive 아래에 있고 실측 파일은 사용자가 지정한 로컬 `$env:TEMP`에 두었습니다. OneDrive 동기화 자체는 시험하지 않았습니다.

| 파일·단계 | 바이트 / CRLF 개수 | PowerShell SHA-256 = Python SHA-256 |
| :--- | :--- | :--- |
| 원본 LF / 보호 파일 인덱스 / 보호 파일 재생성 / 대조 파일 인덱스 | 21 / 0 | `cbcfc0c8a61abe1867d5dfbd49035550701bc809998270901769600276d7e26a` |
| 원본 CRLF / 보호 파일의 최초 CRLF 작업 트리 / 규칙 밖 파일 재생성 / 보호 파일 `Set-Content` 직후 | 23 / 2 | `71e996f12a63391a3370c330fbcb15e822596ed9503582047efc6c118c89d674` |

- `$env:TEMP\ai_connect_v4_hash_23a1b6ca89e34b7da677db654a351f95`의 임시 저장소에서 `git init -q`, `git config --local core.autocrlf true`, `git check-attr text eol -- contracts/api.md unprotected.md`, `git add -- .gitattributes contracts/api.md unprotected.md`를 실행했습니다. 각각 종료 `0`입니다. 보호 경로의 속성은 `text: set`, `eol: lf`, 대조 경로는 두 값 모두 `unspecified`였습니다.
- 두 파일에서 `git show :<경로>`와 `git rev-parse :<경로>`를 호출하고 `git cat-file --filters --path=<경로> <인덱스 OID>`로 체크아웃 필터의 바이트를 생성했습니다. 각각 종료 `0`입니다. PowerShell 파이프를 피하고 Python `subprocess.run(..., capture_output=True)`의 바이트 출력을 저장했습니다. 보호 경로는 LF, 규칙 밖은 CRLF로 재생성됐습니다. 프로젝트 체크아웃 상태는 변경하지 않았습니다. [Git 속성과 줄바꿈](https://git-scm.com/docs/gitattributes)
- `(Get-FileHash -Algorithm SHA256 -LiteralPath <경로>).Hash.ToLowerInvariant()`와 `hashlib.sha256(raw).hexdigest()`가 파일 8개에서 일치했습니다. 보호 파일에 LF 재생성 결과를 복사한 뒤 `Set-Content -LiteralPath <경로> -Value @('# contract v1','size=4') -Encoding utf8NoBOM`를 실행하면 CRLF 해시로 바뀌었습니다. Git은 신규 스테이징 상태 `A  contracts/api.md`만 표시했고 작업 트리 diff는 0건이었습니다. 최종 하네스와 Git 상태·diff 조회 종료 코드는 모두 `0`입니다.
- **제안** · `kit/templates/contracts_template.md:5,23–29`, `kit/roles/ROLE_BODY.md:55`에 “정본은 `contracts/**` 내 UTF-8 무 BOM·LF·정해진 마지막 줄 규칙의 실제 바이트다. Head는 `고정` 등록 전에 원시 바이트의 BOM·CR 검사와 SHA-256을 기록한다. Body는 Pre-Flight에서 정본 형식과 실제 바이트·등록 버전·고정 상태를 검증한다. 불일치 때는 소비 Body가 계약을 쓰거나 정규화해 통과시키지 않고 Head에 형식 불일치를 보고한다.”를 추가합니다. 바이트 정규화 방식으로 전환할 경우 정책 버전을 정하고 등록부와 활성 소비 지시서를 함께 교체합니다.

### 4-3. REQ-3 · 큐 상한 시뮬레이션

- **설정** · Body 3개에 각각 18건, 총 54건. S 65%(4~8틱), M 35%(10~16틱), D1 40%(나머지 D0), D2는 제외했습니다. 공유 계약은 10틱마다 각각 10% 또는 25% 확률로 변경됩니다. Head는 10틱 또는 4틱마다 빈 슬롯을 채웁니다. `Cap`은 진행과 대기의 합입니다.
- **무효화 모형** · 발행 때 계약 리비전을 기록하고 실행 시작 때 버전이 낡은 대기 작업만 셉니다. Pre-Flight 사용 시 실행 전 반려하고 다음 발행 시 재시도합니다. 미사용 시 기존 작업 전체를 실행한 뒤 재시도하며 실패 작업의 실행 1틱을 100 모의 토큰으로 셉니다. 실제 계정 토큰이 아니며, 실행 도중 계약 변경, Head 검수 비용, `Q-3`·`Q-5`, D2는 모델에 포함하지 않았습니다.
- **실행** · `$env:TEMP\ai_connect_v4_queue_062a3f8899fd4fcc9585b6aacbd95a4b`에서 `python queue_sim.py`를 실행했습니다. 시드 `42~241`을 모든 조건에 공통 적용했습니다. 24조건 × 200회, 종료 `0`, 미완료 0회. 유휴율은 전체 완료 시각까지의 3개 Body 슬롯 중 유휴 비율입니다. 무효 건수는 실행 시점에 낡은 발행 건의 평균입니다.

#### 발행 주기 10틱

| 변경 확률 | Pre-Flight | Cap | 완료 시각(틱) | 평균 유휴율 | 무효 건수 | 낭비 모의 토큰 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| 10% | 미사용 | 1 | 247.11 | 38.13% | 0.00 | 0.00 |
| 10% | 미사용 | 2 | 174.16 | 11.52% | 0.39 | 321.50 |
| 10% | 미사용 | 3 | 173.40 | 8.99% | 1.62 | 1364.00 |
| 10% | 사용 | 1 | 247.11 | 38.13% | 0.00 | 0.00 |
| 10% | 사용 | 2 | 173.34 | 11.71% | 0.38 | 0.00 |
| 10% | 사용 | 3 | 167.45 | 8.56% | 1.54 | 0.00 |
| 25% | 미사용 | 1 | 247.11 | 38.13% | 0.00 | 0.00 |
| 25% | 미사용 | 2 | 176.41 | 11.87% | 0.83 | 716.00 |
| 25% | 미사용 | 3 | 186.06 | 10.60% | 4.39 | 3789.00 |
| 25% | 사용 | 1 | 247.11 | 38.13% | 0.00 | 0.00 |
| 25% | 사용 | 2 | 174.44 | 12.25% | 0.81 | 0.00 |
| 25% | 사용 | 3 | 168.94 | 9.35% | 3.68 | 0.00 |

#### 민감도 · 발행 주기 4틱

| 변경 확률 | Pre-Flight | Cap | 완료 시각(틱) | 평균 유휴율 | 무효 건수 | 낭비 모의 토큰 |
| :--- | :--- | ---: | ---: | ---: | ---: |
| 10% | 미사용 | 1 | 188.11 | 18.71% | 0.00 | 0.00 |
| 10% | 미사용 | 2 | 171.62 | 8.70% | 1.30 | 1047.00 |
| 10% | 미사용 | 3 | 178.09 | 9.31% | 2.96 | 2467.50 |
| 10% | 사용 | 1 | 188.11 | 18.71% | 0.00 | 0.00 |
| 10% | 사용 | 2 | 167.21 | 8.44% | 1.23 | 0.00 |
| 10% | 사용 | 3 | 167.02 | 8.33% | 2.69 | 0.00 |
| 25% | 미사용 | 1 | 188.11 | 18.71% | 0.00 | 0.00 |
| 25% | 미사용 | 2 | 182.40 | 10.08% | 3.69 | 3130.50 |
| 25% | 미사용 | 3 | 203.62 | 11.67% | 8.95 | 7684.50 |
| 25% | 사용 | 1 | 188.11 | 18.71% | 0.00 | 0.00 |
| 25% | 사용 | 2 | 168.53 | 9.15% | 3.17 | 0.00 |
| 25% | 사용 | 3 | 167.89 | 8.80% | 7.05 | 0.00 |

**판정** · Pre-Flight를 적용한 10틱·25% 조건에서 Cap 1→2는 완료 시각을 **247.11→174.44틱(29.4% 감소)**, 유휴율을 **38.13%→12.25%**로 낮췄습니다. Cap 2→3은 **174.44→168.94틱(3.2% 감소)**이었으며 무효 건수는 **0.81→3.68**이었습니다. 4틱 조건의 같은 비교에서는 Cap 2→3의 차이가 **0.64틱**이었습니다. Pre-Flight가 없으면 10틱·25% 조건의 Cap=3은 Cap=2보다 **9.65틱 느렸고**, 모의 낭비는 **716→3,789**로 늘었습니다. 해당 조건은 **Cap=2, D0·고정 D1만 대기칸, 짧은 Pre-Flight 필수**를 기본값으로 지지합니다. 실제 파일럿에서는 Body 유휴, 대기 무효 건, 검수 지연을 재서 조건이 달라진 경우에만 상한을 다시 판단합니다.

<details>
<summary>재현용 Python 스크립트</summary>

```python
from collections import deque
from itertools import product
from random import Random
from statistics import fmean

TRIALS = 200
SEED = 42
N = 18
BODIES = 3
LIMIT = 1500

def simulate(seed, cap, probability, preflight, cadence):
    jobs = Random(seed)
    contract_events = Random(seed + 10000)
    changes = [contract_events.random() < probability for _ in range(LIMIT // 10)]
    backlog = []
    for _ in range(BODIES):
        tasks = deque()
        for _ in range(N):
            short = jobs.random() < 0.65
            duration = jobs.randint(4, 8) if short else jobs.randint(10, 16)
            tasks.append((duration, jobs.random() < 0.40))
        backlog.append(tasks)
    queues = [deque() for _ in range(BODIES)]
    active = [None] * BODIES
    revision = finished = busy = invalidated = lost = 0

    for tick in range(LIMIT):
        if tick and tick % 10 == 0:
            revision += changes[tick // 10 - 1]
        for body, attempt in enumerate(active):
            if attempt and attempt[0] == tick:
                _, job, stale = attempt
                if stale:
                    lost += job[0] * 100
                    backlog[body].appendleft(job)
                else:
                    finished += 1
                active[body] = None
        if finished == N * BODIES:
            assert busy <= BODIES * tick
            assert not preflight or lost == 0
            return tick, 100*(1 - busy/(BODIES*tick)), invalidated, lost

        for body, queue in enumerate(queues):
            if tick % cadence == 0:
                while backlog[body] and len(queue) + bool(active[body]) < cap:
                    queue.append((revision, backlog[body].popleft()))
            assert len(queue) + bool(active[body]) <= cap
            while queue and active[body] is None:
                snapshot, job = queue.popleft()
                duration, d1 = job
                stale = d1 and snapshot != revision
                invalidated += stale
                if stale and preflight:
                    backlog[body].appendleft(job)
                    continue
                active[body] = tick + duration, job, stale
            busy += active[body] is not None
    raise RuntimeError("simulation did not finish")

def mean_case(cap, probability, preflight, cadence):
    cases = [simulate(SEED + trial, cap, probability, preflight, cadence) for trial in range(TRIALS)]
    return tuple(fmean(x) for x in zip(*cases))

rows = {}
print("cadence,p,preflight,cap,makespan,idle_pct,stale,wasted_tokens")
for cadence, p, preflight, cap in product((10, 4), (0.10, 0.25), (False, True), (1, 2, 3)):
    row = mean_case(cap, p, preflight, cadence)
    rows[cadence, p, preflight, cap] = row
    print(f"{cadence},{p:.2f},{int(preflight)},{cap}," + ",".join(f"{value:.2f}" for value in row))

for cadence, p, preflight in product((10, 4), (0.10, 0.25), (False, True)):
    assert rows[cadence, p, preflight, 1][2] == 0
    if preflight:
        assert all(rows[cadence, p, True, cap][3] == 0 for cap in (1, 2, 3))
print(f"SIM_OK seed={SEED} rows={len(rows)} replications={len(rows)*TRIALS}")
```

</details>

### 4-4. REQ-4 · v4.0 교차 감사

대상은 `START.md`, `README.md`, `.gitattributes`, `kit/VERSION`, 역할 2개, 라우터 3개, 어댑터 3개, 템플릿 7개입니다. 아래는 문서 프로토콜 감사이며 실제 4세션 동시 운영을 수행하지 않았습니다.

| 심각도 | 정확한 근거 | 재현·영향 | 최소 수정안 |
| :--- | :--- | :--- | :--- |
| High | `START.md:29,34,36,45–53,62–65,74–81,170–175`, `README.md:9,18–19` | Windows와 Bash 문법은 통과했습니다. Windows는 최신 태그를 조회하지만 Bash는 `v4.0` 고정입니다. Windows는 조회 성공 후 후보가 없어도 `v4.0`으로 다운로드를 시도하며, 두 스니펫 모두 사용자가 선택한 이전 버전을 입력으로 받는 절차가 없습니다. 현재 16개 파일 중 Windows는 8개, Bash는 2개만 구조 검증합니다. 예를 들어 `router-GPT.md`가 없는 압축도 설치 단계를 통과할 수 있습니다. | 버전 선택과 다운로드를 공통 정책으로 연결하고 명시 태그·태그 없음·조회 실패를 구별합니다. 버전별 파일 목록과 `VERSION`을 동일하게 검증합니다. 완성된 디렉터리를 기존 대상 없음 조건으로 승격하고 PowerShell 오류를 종료형으로 처리합니다. |
| High | `kit/roles/ROLE_BODY.md:52–60`, `kit/roles/ROLE_HEAD.md:73–78`, `kit/templates/contracts_template.md:15,27–29`, `kit/templates/task_template.md:14–15` | P-4는 SHA-256 3자 값만 명시합니다. 파일이 아직 그대로이고 `CONTRACTS.md`가 이미 `변경중`이면, OneDrive에서 `STATUS.md`의 `보류`가 늦게 보이는 세션은 해시만으로 통과할 수 있습니다. X-1의 “같은 편집”은 서로 다른 두 파일의 동시 관측을 보장하지 않습니다. | 계약 ID·경로·버전·`고정` 상태와 세 해시를 검사합니다. 읽기 전후 상태 파일의 버전 스탬프를 대조하고 엇갈리면 보류합니다. Head는 영향 작업을 보류한 뒤 작업자 체크포인트 회신을 받고 계약을 쓰는 순서를 명시합니다. |
| High | `kit/roles/ROLE_HEAD.md:79–81`, `kit/roles/ROLE_BODY.md:22–25,39–43,60,151`, `kit/templates/report_template.md:5` | X-5에 따라 실행 중 보류를 `부분완료`와 완료 마커로 마감한 경우, X-6대로 같은 ID를 `발행됨`으로 돌려도 Body 대기열이 완료 마커 때문에 영구 제외합니다. | 마커가 찍힌 작업은 계약 변경 여부에 관계없이 새 보완 ID로 이어갑니다. 같은 ID의 `발행됨` 복귀는 최종 마커가 없는 보류 건에만 적용합니다. |
| High | `kit/roles/ROLE_HEAD.md:67–69,92–105`, `kit/templates/status_template.md:4,24–25` | Q-3는 `보고수신` 텍스트만 카운트합니다. 완료 마커가 생겼는데 Head가 아직 상태를 옮기지 않으면 `발행됨` 상태인 완성 보고서는 집계에서 빠집니다. 여러 완료가 겹치면 “미검수 최대 3건”도 사후 검증만으로 강제할 수 없습니다. | 완성 보고서 중 검수 미확정 ID를 파일 마커에서 집계해 발행을 제어합니다. 3건을 하드 상한으로 유지하려면 진행 작업에 검수 슬롯을 예약합니다. 예약 없이 운용할 경우에는 3건을 발행 정지 기준으로 정의하고 Q-5 예외 슬롯을 전역 1개로 계측합니다. |
| High | `kit/roles/ROLE_HEAD.md:77–81`, `kit/roles/ROLE_BODY.md:24–26,53,60,102–107` | P-2가 자기 `tasks/`만 검사하므로 다른 AI로 이관된 X-2 대체 신호를 원래 담당자가 직접 확인할 수 없습니다. 실행 중에는 P-1/P-4만 재검사합니다. 상태 신호가 늦게 보이면 자식과 부모가 계속 쓸 수 있고, G-2는 재시도 시 기존 작업자의 종료·권한 재확인을 요구하지 않습니다. | Head가 공용 읽기 경로에 원 ID·새 ID·담당·상태를 기록합니다. 착수 직전과 REQ 경계에서 P-1/P-2/P-4와 영향 의존 작업을 확인합니다. 중단·재시도 전에 부모가 진행 하위 작업 종료를 확인하고 바뀐 권한 및 경로를 재검증합니다. |
| Medium | `kit/roles/ROLE_HEAD.md:78`, `kit/roles/ROLE_BODY.md:54,60`, `kit/templates/task_template.md:14` | A→B→C 의존 사슬에서 A 변경 시 문구상 B만 보류해도 되는지 불명확합니다. C가 이미 실행 중이라면 P-3는 최초 착수 때만 검사됩니다. | 등록 소비자와 선행 그래프를 순회해 영향받는 모든 후손을 직접 보류합니다. 재개 전 선행 상태를 재확인하고 순환 의존은 발행 전에 거부합니다. |
| Medium | `kit/roles/ROLE_BODY.md:63–66,89–93,103–109`, `kit/templates/report_template.md:59`, `kit/adapters/adapter-codex.md:70–74` | 동일 Body의 여러 세션이 사용할 때 소유자 값이 AI 이름뿐입니다. G-4는 경로 변경 후에야 검출하며, 읽기 하위 작업에 대한 쓰기 차단은 Codex 스키마에서 확인되지 않습니다. G-6/G-7은 재검증된 재시도와 실패 원본 중 어떤 행이 최종 판정에 들어가는지 정하지 않습니다. | 배타 생성 성공에만 착수하고 세션 식별자를 기록합니다. 하위 작업별 허용 경로가 실제로 격리돼야 읽기 전용을 보장할 수 있습니다. 최종 대체 행과 이력 행을 분리하고 부모가 검증한 최종 채택 행을 G-6/G-7에 연결합니다. |
| Medium | `kit/templates/report_template.md:12–15`, `kit/roles/ROLE_BODY.md:47–59,68–69`, `kit/roles/ROLE_HEAD.md:96–98` | P-4 차단 보고는 모델 확인 전에 작성하지만 모델 필드와 일치 여부는 계속 필수입니다. 보고서에는 `미확인`이 있으나 검수에서 차단 증빙 모델과 실제 작업 모델을 어떻게 해석하는지 정의가 없습니다. | 모델 필드는 “착수 전 차단 · 수행 모델 해당 없음” 또는 확인된 환경 정보와 함께 `미확인`을 허용하고, Head 검수에 같은 예외를 명시합니다. |
| Medium | `kit/templates/roster_template.md:18,55–65`, `kit/roles/ROLE_BODY.md:14,88–89`, `kit/routers/router-GPT.md:8–12`, `kit/routers/router-CLAUDE.md:8–12`, `kit/routers/router-GEMINI.md:8–12` | “경영/PM (= Head 직책)”은 직책×부서 직교와 충돌합니다. 같은 AI로 Body를 여러 명 배정하면 폴더와 세션 제목이 겹칩니다. | 경영/PM을 부서명으로만 표기합니다. v4.0에서는 AI별 활성 Body 1개를 명시하거나, 여러 Body가 필요하면 발령 ID별 작업 큐와 고유 소유자 필드를 도입합니다. |
| Low | `START.md:115,117,161,169–174`, `kit/templates/roster_template.md:27–39`, `kit/templates/charter_template.md:13–22,71–74`, `kit/templates/decision_log_template.md:12–17` | 계약·헌장·역량·결정 로그의 부트스트랩 경로는 연결됩니다. 포지셔닝 스냅샷이 “19개 URL 검증”으로만 표시돼 다음 재채점 때 점수의 출처를 다시 대조하기 어렵습니다. | 루브릭 항목마다 실제 링크, 조회일, 가용 요금제와 상태를 기록하고 결과를 ROSTER에 연결합니다. |
| Low | `kit/adapters/adapter-claude.md:69–71,75–84`, `kit/adapters/adapter-gemini.md:58,62–71`, `kit/adapters/adapter-codex.md:61,66–74`, `kit/templates/task_template.md:44–48` | 타 AI 직접 위임 금지와 같은 제품 하위 팬아웃 구분은 일치합니다. 세 어댑터에 설치된 도구와 실제 세션에서의 호출 가능 상태를 구분하는 증빙 기준이 다릅니다. | `ROSTER.md`에 호스트별 노출·버전·실행 확인일·권한을 같은 형식으로 기록합니다. 소유자·도구 정책이 확인되지 않은 상태에서는 순차 실행합니다. |

**이상 없음** · 현재 트리에 스크립트가 검사 대상으로 적은 파일은 모두 존재합니다. `START.md:47–51`의 정규식은 모의 태그에서 `v4.10.1, v4.10, v4.2, v4.0` 순으로 선택했고 메이저 불일치, 사전 릴리즈, 빌드 접미사 태그를 제외했습니다. `README.md:49`, `kit/VERSION:1`, `START.md:168–175`는 키트 버전과 개발 루트·배포 라우터 구분을 지원합니다. 현재 브랜치의 Markdown 17개에서 찾은 `./` 상대 링크 1개도 유효했습니다. 이번 감사는 실제 GitHub 태그 발행 상태를 검증하지 않았습니다.

---

## 5. 실행·검증 결과, 사용 플러그인/훅 및 오류 로그

- **사용한 플러그인 / 스킬 / ECC / MCP (버전 포함):** Superpowers 7.0.1의 완료 전 실측 검증을 적용했습니다. Codex CLI 0.172.0 버전 조회, 네이티브 협업 도구의 스키마와 `list_agents`의 실행 결과만 사용했습니다. 외부 AI/CLI에 위임하지 않았습니다.
- **수행한 검증/테스트:** 프로젝트 루트 `git rev-parse HEAD`·`--verify refs/heads/v4`·`git --no-optional-locks status --short` 종료 `0`. §4-2에서 `python test_hash.py <임시폴더>`, 두 SHA-256 도구 교차 확인 8건, 필터 대조·직접 저장 재현, 최종 하네스 종료 `0`. §4-3에서 `python queue_sim.py` 4,800회 종료 `0`. 프로젝트 루트에서 `System.Management.Automation.Language.Parser::ParseInput` 오류 0개, Git Bash `bash --noprofile --norc -n -s` 종료 `0`, 태그 정렬 및 검사 대상 경로 대조 통과. `rg --files kit`와 `Test-Path -LiteralPath`로 검토한 구조는 §4-4에 기재했습니다.
- **임시 폴더 정리:** 부모 `$env:TEMP`는 `C:\Users\user\AppData\Local\Temp`였습니다. `ai_connect_v4_hash_1f037d5e95c34b7c8383baac93fb9534`, `ai_connect_v4_hash_23a1b6ca89e34b7da677db654a351f95`, `ai_connect_v4_queue_062a3f8899fd4fcc9585b6aacbd95a4b`는 각각 절대 경로와 부모·이름·재분석 지점 여부를 확인한 뒤 PowerShell로 삭제했습니다. 세 경로 모두 `Test-Path=False`입니다.
- **발생한 오류/경고 및 훅 개입 내역:** 첫 해시 하네스가 신규 스테이징된 `A `까지 작업 트리 변경으로 분류해 종료 `1`이었습니다. 상태 열을 분리하고 작업 트리 diff를 직접 확인한 두 번째 실행은 종료 `0`입니다. Git이 LF/CRLF 변환 경고를 표시했습니다. `codex --version`은 홈 별칭 경고와 함께 버전을 반환했습니다. 실제 할당량·별도 모델 실행은 시도하지 않았으며 훅 개입은 관찰되지 않았습니다.

---

## 6. 미완료 항목 · 모호성 질문 · 이관 제안 · 기획자(Gemini) 확인 필요 사항

- **미완료/부분완료 항목 및 재개 조건:** 지시된 인벤토리, 로컬 실측, 시뮬레이션, 감사는 완료했습니다. Astra 선택기와 실제 계정 사용량, 하위 에이전트 실행, OneDrive 동기화 중 동시 관측, 실제 GitHub 배포는 이번 검증 범위에서 확인하지 않았습니다.
- **모호성 질문 (45%↑ 또는 고위험 — Gemini → 사용자 중계용):** 해당 없음.
- **45% 미만 경미한 가정 기록:** 시뮬레이션 발행 주기, D1 비중, 시간과 모의 토큰 환산은 §4-3의 민감도 가정입니다. 실제 사용량 예측에 직접 적용하지 않습니다.
- **상대 AI 이관/교차검증 제안 (`DEC-12`):** Head가 운영 파일럿에서 동일 ID의 두 세션 착수, 보류 후 새 보완 ID 재개, 변경중 계약의 상태·파일 관측 순서 세 건을 독립 Body에 공식 배정하면 문서 감사 결과를 현장에서 재현할 수 있습니다.
- **범위 외 수정·개선 제안:** `START.md` 공통 태그·검증 목록, `ROLE_HEAD.md`의 X-6·검수 상한, `ROLE_BODY.md`와 계약 템플릿의 P-4를 우선 수정 대상으로 제안합니다. 미적용 시 불완전 배포, 완료 마커로 인한 재개 불능, 계약 전이 중 잘못된 착수가 남습니다. Codex 어댑터 교체 문안은 §4-1에 있습니다.
- **주의사항 / 리스크 / 충돌 흔적 / 중단 재개·모델 변경·사용자 직접 결정 인용:** 사용자가 모델 확인 요청에 “진행!”이라고 답했습니다. 추론 강도는 확인된 앱 설정값으로 기록했습니다. 감사 대상 v4 키트와 현 개발 저장소 v2.1 지시서·보고서 템플릿을 구분하여 지시된 v2.1 보고서 서식을 사용했습니다.

<!-- REPORT-COMPLETE: TASK-010 -->
