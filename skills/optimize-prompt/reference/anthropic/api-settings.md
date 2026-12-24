# API settings for Claude models

Checked against the docs on 2026-11-10; Opus 5.6 and Sonnet 5.6 entries on 2026-12-24. Sources: [Effort](https://platform.claude.com/docs/en/build-with-claude/effort), [Thinking support by model](https://platform.claude.com/docs/en/build-with-claude/thinking-troubleshooting#thinking-support-defaults-and-rejected-configurations-by-model), [Steering thinking](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost), [Models overview](https://platform.claude.com/docs/en/models/overview), and each model's prompting page.

Many problems are fixed by settings, not wording. Always report recommended settings next to the rewritten prompt. Only recommend settings the target model accepts.

Contents
1. The controls
2. Per-model table
3. Starting effort by kind of work
4. Settings that now return errors
5. Rules that affect how the prompt may change

## 1. The controls

- **Effort** (`output_config.effort`): `low`, `medium`, `high`, `xhigh`, `max`. How much the model thinks and works on the whole reply. It is the first control to change for quality, speed, and cost; wording comes second. Level names do not mean the same amount of thinking across models, so never copy a level from another model without testing.
- **Thinking** (`thinking.type`): `adaptive` (the model decides how much to think), `disabled`, and on Sonnet 5.5 only `between_tools` (no thinking before the first tool call). Manual `enabled` with `budget_tokens` is the old mode.
- **Thinking display** (`thinking.display`): `omitted` (default on the newest models: thinking text comes back empty), `summarized` (a summary of the reasoning), `updates` (beta: summaries of the short user-facing notes the model writes between tool calls).
- **`max_tokens`**: a hard cap on thinking plus the reply, per request. Thinking counts toward it even when its text is not returned.

## 2. Per-model table

| Model | API ID | Default effort | Effort levels | Thinking when the field is omitted | Thinking can be turned off? |
|---|---|---|---|---|---|
| Fable 5.2 / Mythos 5.2 | `claude-fable-5-2` / `claude-mythos-5-2` | high | all five | adaptive, always on | No (`disabled` returns 400) |
| Fable 5.1 / Mythos 5.1 | `claude-fable-5-1` / `claude-mythos-5-1` | high | all five | adaptive, always on | No (`disabled` returns 400) |
| Fable 5 / Mythos 5 | `claude-fable-5` / `claude-mythos-5` | high | all five | adaptive, always on | No |
| Opus 5.6 | `claude-opus-5-6` | **medium** | all five | adaptive, always on | No (`disabled` returns 400) |
| Opus 5.5 | `claude-opus-5-5` | **medium** | all five | adaptive, always on | No |
| Opus 5 | `claude-opus-5` | high | all five | adaptive, on | `disabled` only at effort `high` or below |
| Opus 4.8 | `claude-opus-4-8` | high | all five | **off** (send `adaptive` to turn on) | Yes |
| Sonnet 5.6 | `claude-sonnet-5-6` | **medium** | all five | adaptive, always on | No (`disabled` and `between_tools` return 400) |
| Sonnet 5.5 | `claude-sonnet-5-5` | high | all five | adaptive, on | Use `between_tools` (not `disabled`), only at effort `high` or below |
| Sonnet 5 | `claude-sonnet-5` | high | all five | adaptive, on | Yes (`disabled`) |
| Haiku 5.5 | `claude-haiku-5-5` | **medium** | all five | adaptive, on | `disabled` only at effort `high` or below |
| Opus 4.7 | `claude-opus-4-7` | high | all five | off | Yes |
| Opus 4.6 | `claude-opus-4-6` | high | low, medium, high, max | off | Yes; manual budgets deprecated |
| Sonnet 4.6 | `claude-sonnet-4-6` | high | low, medium, high, max | off | Yes; manual budgets deprecated |
| Opus 4.5 | `claude-opus-4-5` | high | low, medium, high | off; manual `budget_tokens` only | Yes |
| Haiku 4.5 | `claude-haiku-4-5` | no effort setting | none | off; manual `budget_tokens` only | Yes |

All current models: 1M-token context window, 128K max output (synchronous API).

## 3. Starting effort by kind of work

Always say: start here, then compare two or three levels on real traffic.

| Model | Chat, latency-sensitive | Agentic coding, multistep tools | Knowledge work, hard reasoning |
|---|---|---|---|
| Fable 5.2 | `low` for quick, well-specified, high-volume work; `medium` for chat and interactive coding | `high`; `xhigh` only with a measured gain | `medium` for everyday knowledge work; `high` for research and hard reasoning |
| Fable 5.1 | `medium` or `low` (at `low` it searches less) | `high`; `xhigh`/`max` only with a measured gain | `high` |
| Fable 5 | `medium` or `low` | `high`; `xhigh` for the most demanding | `high` |
| Opus 5.6 | `medium`; test `low` | `medium`; retest even if tuned on Opus 5.5 | `medium`; test `high` |
| Opus 5.5 | `low` or `medium` | `medium` (matched Opus 5 at `high` in Anthropic's tests) | `medium`; test `high` |
| Opus 5 | `low` or `medium` | `high`; `xhigh` for demanding work | `high` |
| Opus 4.8 / 4.7 | `low` for short, scoped replies; `medium` otherwise | `xhigh` | at least `high` |
| Sonnet 5.6 | `medium`; `low` for speed or cost | `medium`; then `high`, `xhigh`; `max` last | `medium`; test `high` |
| Sonnet 5.5 | `medium` or `low` | `medium` for well-specified tasks, `high` for harder or longer ones | `high` |
| Sonnet 5 | `low` | `high`; `xhigh` for the hardest | `high` |
| Haiku 5.5 | `low` | `medium` | `high` (also for strict instruction following) |
| Sonnet 4.6 | `low` | `medium` (recommended default) | `high` |

`max_tokens`: leave room for thinking. Opus 5.6, Opus 5.5 and Sonnet 5.5 agentic coding: 128,000 (the maximum) with streaming. Opus 5.6 for other work at `xhigh`/`max`: start at 64,000 with streaming. Sonnet 5.6: raise it, up to 128,000 with streaming, if replies are cut off or empty, most likely at `max`; when moving from thinking off, use the increases in `models/sonnet-5-6.md`. Opus 5, Opus 4.8, Opus 4.7 at `xhigh`/`max`: start at 64,000. Fable 5.1 long deliverables at `xhigh`/`max`: size for thinking plus the reply. Fable 5.2 at `high` and above: a large `max_tokens`.

## 4. Settings that now return errors

Report any of these found in the user's code or described setup:

- `thinking: {type: "enabled", budget_tokens: N}`: 400 error on Claude 4.7 and later models (deprecated on 4.6). Replace with `adaptive` plus an effort level.
- `thinking: {type: "disabled"}` on Fable 5.2, Fable 5.1, Fable 5, Opus 5.6, Opus 5.5, Sonnet 5.6, Sonnet 5.5 (use `between_tools`), and on Opus 5 / Haiku 5.5 at `xhigh` or `max`.
- `between_tools` on any model other than Sonnet 5.5, or on Sonnet 5.5 at `xhigh`/`max`. `between_tools` also rejects `display`, `budget_tokens`, and per-message effort changes.
- A prefilled last assistant message: 400 error on Claude 4.6 models and later.
- `temperature`, `top_p`, `top_k` on Opus 5.6, Sonnet 5.6, and Sonnet 5: 400 error. (On Sonnet 5.6, API versions before `2026-10-21` return it only for a non-default value, or for `temperature` and `top_p` together; remove them anyway.) For Sonnet 5 the docs call this "new for Sonnet-class models"; check the target model's migration guide for other models. Use prompt instructions for tone and variety instead.
- Forced tool use (`tool_choice` type `any` or `tool`) on Opus 5.6, Opus 5.5, and Sonnet 5.6: 400 error. Use `auto`, say in the prompt when the tool applies, and handle a reply with no tool call.
- New on Sonnet 5.6 compared with Sonnet 5.5 ([What's new](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6#breaking-changes)): `between_tools`; most schema keywords that are not part of JSON Schema; the `computer_20251124` tool; some MCP server names; Sonnet 5.5 as the advisor in the advisor tool; and batch requests with `max_tokens` above 128,000.
- New on Opus 5.6 compared with Opus 5.5 ([What's new](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6#breaking-changes)): most schema keywords that are not part of JSON Schema, such as `nullable`; the `computer_20251124` tool on Amazon Bedrock (use `computer_toolset_20260801`); some MCP server names, such as `localhost:8080`; `speed: "fast"` where fast mode is not available; and batch requests with `max_tokens` above 128,000, because the 300k-output beta header has no effect.

## 5. Rules that affect how the prompt may change

- **Keep the system prompt fixed within a conversation** on Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Sonnet 5.6, Sonnet 5.5, and Haiku 5.5. Changing `system`, `tools`, or an earlier message mid-conversation invalidates the thinking blocks after the change and can return a 400 error (on Fable 5.2 and Opus 5.6 the API enforces this for every account; on Sonnet 5.6 it is the default, except in batches). Put new instructions in a mid-conversation system message or the newest user turn instead. Tell the user to apply the optimized prompt to new conversations only.
- **Changing top-level effort between requests breaks the prompt cache.** For per-turn changes, recommend the per-message effort change (beta) on the models that support it: Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, and Haiku 5.5 (not Fable 5). It needs the beta header `mid-conversation-output-config-2026-07-01`; without it the request returns a 400 error. The model list above is for the Claude API, Google Cloud (Google managed and Anthropic managed), and Microsoft Foundry hosted on Anthropic. Other platforms support fewer models: Claude Platform on AWS has no Mythos models; Amazon Bedrock has only Fable 5.1, Mythos 5.1, and Opus 5.5; Amazon Bedrock (`bedrock-runtime`) has Fable 5.2, Mythos 5.2, Fable 5.1, Opus 5.6, Opus 5.5, and Sonnet 5.6, and there the value goes in the request body's `anthropic_beta` array instead of a header; Microsoft Foundry hosted on Azure has Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, and Haiku 5.5; Managed Agents does not have it. Source: [Per-message effort](https://platform.claude.com/docs/en/build-with-claude/effort-per-message#availability). On Sonnet 5.5 with `between_tools` and on Haiku 5.5 with `thinking: {type: "disabled"}`, a per-message effort that differs from the level in effect also returns a 400 error; to vary effort per turn on those two models, use adaptive thinking.
- **Read responses by block type.** On models where thinking is on, a reply may start with a `thinking` block; code that reads `content[0].text` breaks.
- **Progress updates on Opus 5.6, Opus 5.5, Sonnet 5.6, Sonnet 5.5, Fable 5.2, Fable 5.1** arrive as thinking blocks that are empty at the default display. If the user says the agent "looks silent", recommend `display: "updates"` (beta header `thinking-display-updates-2026-08-18`) before changing the prompt. On Opus 5.6 only the longer updates are thinking blocks; the plan and most short updates are `text` blocks. On Sonnet 5.6 longer updates are thinking blocks too. On both, the client must show `text` blocks and non-empty `thinking` blocks in the order they arrive. Only with adaptive thinking: on Sonnet 5.5 with `between_tools` the notes already come back with their summary text, and sending `display` returns a 400 error.
