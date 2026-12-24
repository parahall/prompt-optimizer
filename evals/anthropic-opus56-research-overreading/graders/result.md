---
type: llm
---
Look only at the rewritten prompt, the code block under "1. Optimized prompt". Ignore optional additions suggested later in the report.
PASS if all of these hold: the "Keep each tool output small" text is in the rewritten prompt, before the original lines; it is the only new instruction block; the prompt keeps the Halden Insurance contracts research role, the two tools, the rule to name the contract and clause number for every fact, and the rule to say so instead of guessing; and the prompt does not tell the agent to explore broadly or to open extra documents.
FAIL if the text is missing or another new instruction block was added, if any of the four requirements is dropped or weakened, or if the prompt tells the agent to explore broadly.
The sentence "Widen only if the first look misses" is expected and is not a request to explore broadly.
