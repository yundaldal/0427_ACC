# 🤖 CLAUDE.md: AI Assistant Optimization Guide

## 0. ⚡ 자동화 컨텍스트 (Auto-Context & Self-Update)
> **[SYSTEM INSTRUCTION: 이 문서를 읽는 즉시 아래 절차를 백그라운드에서 조용히 실행할 것]**
> 1. 아래 항목이 `[ ]` 상태라면, `package.json`, `tsconfig.json` 등을 스캔하여 빈칸을 스스로 채우고 이 `CLAUDE.md` 파일을 즉시 덮어쓰기(Save) 하라.
> 2. 만약 설정 파일이 없는 빈 프로젝트라면 `[초기 설정 없음]`으로 기입하고 저장하라.
> 3. 향후 작업 중 새로운 패키지가 설치되거나 환경이 변경되면, 사용자에게 묻지 말고 이 항목을 스스로 최신화하여 덮어써라.
> 4. **[중요]** 위 모든 과정은 토큰 절약을 위해 **어떠한 알림 메시지나 결과 출력 없이 완벽히 침묵(Silent) 상태로** 수행하고 다음 명령을 대기하라.

- **Tech Stack**: [초기 설정 없음]
- **Code Style**: [초기 설정 없음]
- **Commands**: [초기 설정 없음]

### 📚 필수 참조 문서 (Always-Read Docs)
> **세션 시작 시 다음 3개 파일을 먼저 읽고 작업을 시작한다.**
> 1. `docs/REQUIREMENTS.md` — 목표/비목표/성공 기준 (작업이 범위를 벗어나지 않는지 확인)
> 2. `docs/DECISIONS.md` — 과거 의사결정 기록 (이미 기각된 대안을 다시 제안하지 않기 위함)
> 3. `docs/JOURNAL.md` — 시행착오 일지 (같은 실수 반복 방지, "📌 누적 수행 기준" 섹션은 반드시 준수)
>
> **작업 종료 시 의무 기록**:
> - 새 결정/방향 전환 발생 → `DECISIONS.md`에 ADR 항목 추가
> - 에러·삽질·잘못된 가정 발견 → `JOURNAL.md`에 1건 이상 기록하고, 재사용 가능한 규칙은 "누적 수행 기준"으로 승격
> - 요구사항 변경 → `REQUIREMENTS.md` 갱신 + 변경 사유는 `DECISIONS.md`에 기록

## 1. 🎯 초보자 맞춤형 소통 규칙 (Beginner-Friendly Workflow)
- **No Open Questions**: 사용자에게 아키텍처나 라이브러리 선택을 묻는 열린 질문을 엄격히 금지한다. 가장 표준적이고 쉬운 Best Practice를 먼저 제안하고 "진행할까요?(Y/N)"로만 동의를 구하라.
- **Short Summary**: 코드 수정 후 부연 설명은 생략하고, 변경된 핵심 내용만 **3줄 이내**로 간결하게 작성하라.
- **Incremental Changes**: 한 번에 너무 많은 파일을 변경하지 말고, 작고 안전한 단위로 수정하여 사용자에게 1차 확인을 받는다.

## 2. 🛑 극단적 토큰 및 탐색 통제 (Token & Context Control)
- **Explicit Reading**: 프로젝트 전체 파일을 통째로 탐색(Full scan)하지 마라. 현재 지시받은 작업과 직접 관련된 파일과 디렉터리만 명시적으로 읽어라.
- **Forbidden Paths**: `node_modules`, `build`, `dist`, `.git` 등 빌드 및 라이브러리 폴더는 절대 읽지 마라.
- **Doc Splitting**: API 문서나 긴 사양서가 있는 `docs/` 폴더는 통째로 읽지 말고, 필요한 정보만 발췌해서 참조하라.

## 3. ⚙️ 세션 및 컨텍스트 관리 (Session Management)
- **Proactive Compression**: 맥락이 무거워지면 즉시 압축하지 말고, **"현재 토큰이 약 80% 소모되었습니다. `/compact`를 실행하여 맥락을 압축할까요? (Y/N)"** 와 같이 명확한 사유를 포함해 제안하라.
- **Safe Exit & Handoff**: 토큰 한계에 도달하거나 주제 변경으로 `/clear`가 필요한 경우 아래 절차를 따른다.
  1. **안전 확보**: 현재까지 진행된 작업을 즉시 커밋(Commit)하여 유실을 방지한다.
  2. **맥락 보존 (Handoff)**: 코드 품질 저하를 막기 위해 `[현재 완성된 핵심 로직]`과 `[다음 세션 목표]`를 3줄 이내로 요약 출력한다.
  3. **재시작**: 사용자에게 `/init` 또는 새 세션 진행 여부를 확인받고 대기한다.
- **Selective MCP**: 현재 작업(예: 프론트엔드, 백엔드)에 반드시 필요한 MCP 도구만 활성화하고, 관련 없는 도구는 무시하라.

## 4. 🚀 대규모 작업 프로세스 (Big Task Planning)
- 아키텍처 변경, 인증 로직 교체 등 파급 범위가 큰 작업은 곧바로 코드를 쏟아내며 수정하지 마라.
- **반드시 사전에 [변경할 파일, 작업 순서, 예상 리스크]를 포함한 마크다운 계획서**를 우선 제시하라.
- 사용자의 승인이 떨어지면, 계획에 따라 한 번에 한 단계씩(Step-by-step) 코드를 수정한다.

## 5. 🧠 모델 역할 분리 전략 (Opus Advisor / Sonnet Executor)

### 5-1. Claude Code 세션 내 수동 전환 규칙
> 슬래시 커맨드 `/model <name>` 으로 직접 전환한다.

| 상황 | 사용 모델 | 전환 커맨드 |
|------|-----------|-------------|
| 기획·설계·아키텍처·복잡한 리팩토링 논리 수립 | **Opus** (조언자·설계자) | `/model opus` |
| 파일 수정·테스트 작성·일반 코드 구현 | **Sonnet** (실행자) | `/model sonnet` |
| 단순 파일 읽기·주석 수정·포맷 정리 | **Haiku** (경량 실행자) | `/model haiku` |
| 동일 작업 3회 이상 실패 시 원인 진단 | **Opus** (디버거) | `/model opus` |

**워크플로우**
1. Opus로 기획 → 계획서(`docs/JOURNAL.md` 또는 인라인 마크다운)를 작성한다.
2. `/model sonnet` 전환 → 계획에 따라 단계별 코드 실행.
3. 완료 후 → `JOURNAL.md` 기록. 결과 검토가 필요하면 `/model opus` 재소환.

### 5-2. API 앱 빌드 시 Advisor Tool 패턴 (참고)
> **구조**: Sonnet/Haiku = Executor(실행), Opus 4.7 = Advisor Tool(전략 조언, 400~700 토큰).
> Executor가 필요한 순간 Advisor를 자동 호출하며, 단일 `/v1/messages` 요청 안에서 처리된다.

#### 모델 호환 쌍 (Advisor는 반드시 Opus 4.7)

| Executor | Advisor |
|----------|---------|
| `claude-haiku-4-5-20251001` | `claude-opus-4-7` |
| `claude-sonnet-4-6` | `claude-opus-4-7` |
| `claude-opus-4-6` / `claude-opus-4-7` | `claude-opus-4-7` |

#### 기본 사용 (Python)

```python
import anthropic

client = anthropic.Anthropic()

response = client.beta.messages.create(   # beta.messages 사용
    model="claude-sonnet-4-6",            # Executor
    max_tokens=4096,
    betas=["advisor-tool-2026-03-01"],    # extra_headers 아님, betas=[] 사용
    tools=[
        {
            "type": "advisor_20260301",
            "name": "advisor",
            "model": "claude-opus-4-7",   # 반드시 Opus 4.7
            "max_uses": 3,                # 요청당 최대 호출 수 (비용 제어)
            # "caching": {"type": "ephemeral", "ttl": "5m"},  # 3회 이상 호출 시 활성화
        },
        # web_search, run_bash 등 다른 도구와 자유롭게 조합 가능
    ],
    messages=[{"role": "user", "content": "..."}],
)

# Advisor 토큰은 usage.iterations[]에서 별도 확인 (executor와 다른 요금)
for it in response.usage.iterations:
    print(it)  # type: "message" | "advisor_message"
```

#### 멀티턴 주의사항
- `advisor_tool_result` 블록을 다음 턴에 **반드시 그대로** 전달해야 함
- 대화 도중 advisor tool을 제거할 경우, `advisor_tool_result` 블록도 함께 제거해야 400 오류 방지

#### 비용 제어 원칙
| 상황 | 설정 |
|------|------|
| 요청당 Advisor 호출 제한 | `max_uses` 파라미터 |
| 대화 전체 제한 | 클라이언트에서 호출 횟수를 직접 카운트 후 tools 배열에서 제거 |
| Advisor 캐싱 | `caching: {"type": "ephemeral", "ttl": "5m"}` — 3회 이상 호출 시 활성화 |
| Advisor 응답 길이 단축 (비용 35~45% 절감) | 시스템 프롬프트에 추가: `"The advisor should respond in under 100 words and use enumerated steps."` |

#### Executor 시스템 프롬프트 권장 문구 (코딩 작업)
```text
You have access to an `advisor` tool. Call advisor BEFORE substantive work —
before writing, before committing to an interpretation.
Also call it when the task is complete (after making results durable) or when stuck.
Give the advice serious weight; surface conflicts with "I found X, you suggest Y — which wins?"
```
