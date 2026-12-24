---
description: A good Opus 5.5 prompt with no reported problem stays almost unchanged when it moves to Opus 5.6, and the report says to retest the effort level.
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

We're moving this system prompt from claude-opus-5-5 to claude-opus-5-6. It works well today and we have not seen any problems. We run it at high effort.

You are a coding agent in the Tidewater billing repository.
Fix the bug described in the ticket and nothing else, because every extra change needs its own review.
Run `make test-billing` before you report the fix, because our release tool needs its result.
Ask before you change anything in the migrations folder, because those files run against customer data.
