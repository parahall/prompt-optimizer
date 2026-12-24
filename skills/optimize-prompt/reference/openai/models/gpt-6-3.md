# GPT-6.3 Astra

Checked against the docs on 2026-12-24.
Sources: [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra) (section names below refer to this page) and [Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning).
API ID `gpt-6.3-astra`. Default effort `medium`. Settings: `api-settings.md`. There is no other GPT-6.3 model; GPT-6.2 Sol, GPT-6.1 Terra, and GPT-6 Luna are still the current smaller models.

The page says to start with the existing prompt, and gives its blocks as excerpts from the Codex system prompt to use as a starting point. It does not say the GPT-6.2 advice still applies, so this file does not copy it; do not load `gpt-6-2.md` to fill in this model.

Contents: How it differs · Remove from prompts · Add when you see this symptom · API settings · Known traps
Symptoms covered:
- The model gives up a correct answer when the user pushes back, or defends a wrong one
- An unattended task stops at an obstacle the model could work around
- An unattended task delivers a different result without asking, or stops completely when only one part is blocked
- Progress updates are too rare, too repetitive, or not useful
- A message for other people contains internal details
- Animations made with code look flat or move unnaturally

## How it differs from GPT-6.2 Astra

- OpenAI's flagship model for coding, visual design, and professional work; described as solving harder problems with less back-and-forth.
- New: persistent reasoning (up to 24 hours on one task, beta), audio input, and a tool for inspecting video. All three are used through the Responses API.
- Does not support Pro mode or Ultrafast mode.

## Remove from prompts

- **Broad instructions about formatting, coding style, and frontend design.** The page says to try removing them one at a time and compare each change on the same tasks, with the same reasoning settings. Example from the page: an app that needs a one-line status update should not also say to always include a summary and next steps. Keep the conventions, design requirements, and output formats the application relies on. When it is unclear whether a rule is a real requirement, keep it and list it under "What to test". ("Prompting best practices")

## Add when you see this symptom

### The model gives up a correct answer when the user pushes back, or defends a wrong one

> Quoted from OpenAI · "Using GPT-6.3" · "Independent judgment"
```text
When the user challenges your work, evaluate the feedback on its merits. If your reasoning still holds, defend it. If you’re unsure, investigate further. If you were wrong, acknowledge the specific mistake and correct it.
```

### An unattended task stops at an obstacle the model could work around
Also have the prompt say how to verify the result. Keep the product's approval rules.

> Quoted from OpenAI · "Using GPT-6.3" · "Task completion"
```text
If your chosen approach creates an obstacle causing you to stop or pause work, change your approach within the task scope and continue unless the user's instructions, an applicable policy, or a genuine technical dependency independently requires that condition.
```

### An unattended task delivers a different result without asking, or stops completely when only one part is blocked
The page gives advice here but no text, so write one short sentence for the problem that was reported: ask the user before replacing the requested result with a different one; or finish the parts that are not blocked, and say what could not be completed and why. ("Task completion")

### Progress updates are too rare, too repetitive, or not useful
Only when the application shows updates. Say how often to send them and what to report: the plan first, then key findings or changes of direction. When nothing changes while the model waits, it can skip routine updates; for repetitive updates, say that instead of adding the text below. Adapt the interval to the product.

> Quoted from OpenAI · "Using GPT-6.3" · "Progress updates"
```text
During ongoing work, aim to send a brief commentary update roughly every 60 seconds. Send the update at a natural time after the step you are working on. Then carry on with the task.
```

### A message for other people contains internal details
Also state the audience and the purpose of the message in the request.

> Quoted from OpenAI · "Using GPT-6.3" · "Writing for others"
```text
Distinguish between context that helps you write and information that belongs in the communication. Leave out irrelevant background, internal deliberations, and information the user would not reasonably intend to share with this audience.
```

### Animations made with code look flat or move unnaturally
Also describe how the animation should move, and say that WebGL and Blender are examples, not requirements. If the model can see the rendered frames, ask it to check the motion between them.

> Quoted from OpenAI · "Using GPT-6.3" · "Code-driven animation"
```text
For code-driven 2D and 3D animations in WebGL, Blender, and similar software, high quality generations combine realistic physics, accurate anatomy, and compositional scenes, avoiding flat 2D warping or morphing of ImageGen-generated images.
```

For long agentic tasks, OpenAI's general guide also advises asking GPT-6.3 Astra to plan the work from start to finish, explain major tool calls before making them, and track progress with a task list tool, or with a short completion checklist if the application has no such tool. ([Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering))

For coding prompts, the same guide advises naming the tests to run and any required frontend libraries, giving examples of tool calls, and checking that an edit really worked, because tools like `apply_patch` can return "Done" even on failure. Suggest these under "Optional additions" unless the user reports a matching problem; they are not the broad style rules above.

## API settings

- Effort: from GPT-6.2 Astra keep the current level. Responses API: `low`, `medium`, `high`, `xhigh`, `max`. Chat Completions, for text requests without tools: up to `xhigh`; `max` can be rejected.
- From GPT-6.2 Astra most settings stay the same. Remove `reasoning.mode: "pro"`. Replace `service_tier: "ultrafast"`:
  - Responses API: `"fast"`, or omit it.
  - Agents API, saved agent: `"fast"` or `"auto"`, in the same request as `model`. It applies to new sessions only.
  - Agents API, existing session: `agent.service_tier` `"fast"` or `null`, in the same request as `agent.model`.
  - In the Agents API, leaving the tier out keeps `"ultrafast"` and the update fails.
- **Persistent reasoning** (beta, Responses API): for tasks where the model can check its own progress over many attempts. Set `reasoning.experimental.persistent.deadline: "24h"`, add the `clock` tool, and leave effort unset; the two cannot be combined. Repeat the same `reasoning` settings and `tools` on every follow-up request. Time spent waiting for tools counts; a tool result sent after the deadline returns a 400 error, and sending `"24h"` again does not renew it: append a `configuration_update` item after the tool result ([steps](https://developers.openai.com/api/docs/guides/persistent-reasoning#handle-an-expired-deadline)). It can raise token use and cost. Not available with the Conversations API, `truncation`, or multi-agent.
- Put reusable instructions in the first `developer` message in `input`. As on every model starting with GPT-6.2, top-level `instructions` is appended after `input` and not cached. ([Keep the prefix unchanged](https://developers.openai.com/api/docs/guides/keep-prefix-unchanged))

## Known traps

- Changing earlier history makes the API drop later reasoning items. Apply an optimized prompt to new conversations, or append a new `developer` message.
- The task-completion text makes the model act more; keep explicit confirmation rules for external, destructive, or costly actions.
