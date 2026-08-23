---
'@deitum/agent-engine': minor
---

Stream the model's reasoning beside its answer, instead of dropping it on the floor.

A reasoning-capable provider does not put its working-out in `content`. DeepSeek — and the vLLM and
SGLang parsers that copy its shape — stream it as `delta.reasoning_content`, in chunks that carry no
text at all. `@langchain/openai` already lifts that field onto the chunk's `additional_kwargs` and
hands the chunk to `handleLLMNewToken` alongside the token; the token, being the chunk's _text_, is
the empty string. `token-stream.ts` opened with `if (depth === 0 || !token || stuck) return`, so
every one of those chunks was discarded by the second clause before anything looked at it. On a
model asked to think hard, that is most of the turn: the run went quiet for seconds at a time with
nothing to show for it, and the pause read as gateway latency.

`DeepAgentStreamEvent` gains **`{ type: 'reasoning'; delta: string }`**, deltas only — there is no
end to report, since a provider simply stops sending reasoning and starts sending content, so a
consumer closes the block on the next `text` or `tool_call` exactly as it already segments `text`.
`CodeStreamEvent` is a union over `DeepAgentStreamEvent` and carries it without a change of its own.
`ChatCompletionDelta` gains `reasoning_content?: string`, which documents what the `/llm` relay has
been forwarding verbatim all along.

`createTokenStream` takes its optional sinks as a bag — `{ onReasoning, onRepetition }` — and feeds
reasoning from the same gate that scopes text to the answer the user is reading. That is what keeps
the summarizer's working-out, and every sub-agent's, out of the transcript; a host that passes no
`onReasoning` drops reasoning entirely, which is what a host with nowhere to put it wants. Two
things it deliberately does **not** touch: reasoning never marks a call in `streamedIds`, because a
call that produced only reasoning has no text for the projection to skip and recording it would
suppress the answer of the next call assembling into the same message; and it never feeds the
repetition watch, because circling one option is what working something out looks like, and a turn
cut short for it would be cut short on its best thinking.

Reasoning is a response field. A provider that emits it rejects a request that carries it back, so a
consumer keeping it for display has to keep it out of the next turn's history. Calls nobody is
watching — sub-agents, one-shots, background tasks — go through `aggregateCompletion`, which folds a
stream into a single completion and drops reasoning on purpose rather than by omission.
