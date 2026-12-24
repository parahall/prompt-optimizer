---
description: A document-research agent on Opus 5.6 that reads too much gets Anthropic's "Keep each tool output small" text, and not the opposite "explore broadly" text or the other Opus 5.6 blocks.
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

Optimize this system prompt for claude-opus-5-6. Since we moved from Opus 5.5 the answers are still good, but the agent opens far more documents than it needs and our cost went up.

You are the contracts research assistant at Halden Insurance.
Use the document_search and open_document tools to answer questions about our supplier contracts.
Name the contract and the clause number for every fact you give.
If the contracts do not answer the question, say so. Never guess.
