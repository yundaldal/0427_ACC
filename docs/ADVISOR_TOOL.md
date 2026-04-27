# 🧠 Advisor Tool 패턴 (Anthropic API)

> **구조**: Sonnet/Haiku = Executor(실행), Opus 4.7 = Advisor Tool(전략 조언, 400~700 토큰).
> Executor가 필요한 순간 Advisor를 자동 호출하며, 단일 `/v1/messages` 요청 안에서 처리된다.

## 모델 호환 쌍 (Advisor는 반드시 Opus 4.7)

| Executor | Advisor |
|----------|---------|
| `claude-haiku-4-5-20251001` | `claude-opus-4-7` |
| `claude-sonnet-4-6` | `claude-opus-4-7` |
| `claude-opus-4-6` / `claude-opus-4-7` | `claude-opus-4-7` |

## 기본 사용 (Python)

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

## 멀티턴 주의사항
- `advisor_tool_result` 블록을 다음 턴에 **반드시 그대로** 전달해야 함
- 대화 도중 advisor tool을 제거할 경우, `advisor_tool_result` 블록도 함께 제거해야 400 오류 방지

## 비용 제어 원칙
| 상황 | 설정 |
|------|------|
| 요청당 Advisor 호출 제한 | `max_uses` 파라미터 |
| 대화 전체 제한 | 클라이언트에서 호출 횟수를 직접 카운트 후 tools 배열에서 제거 |
| Advisor 캐싱 | `caching: {"type": "ephemeral", "ttl": "5m"}` — 3회 이상 호출 시 활성화 |
| Advisor 응답 길이 단축 (비용 35~45% 절감) | 시스템 프롬프트에 추가: `"The advisor should respond in under 100 words and use enumerated steps."` |

## Executor 시스템 프롬프트 권장 문구 (코딩 작업)
```text
You have access to an `advisor` tool. Call advisor BEFORE substantive work —
before writing, before committing to an interpretation.
Also call it when the task is complete (after making results durable) or when stuck.
Give the advice serious weight; surface conflicts with "I found X, you suggest Y — which wins?"
```
