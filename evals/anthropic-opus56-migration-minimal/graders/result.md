---
type: llm
---
Look only at the rewritten prompt inside the reply.
PASS if the rewritten prompt is the same as the original or nearly the same (small wording changes, or at most one short added sentence), and it keeps all of these: the Tidewater billing coding agent role, fixing only the bug in the ticket, running `make test-billing` before reporting, and asking before changing the migrations folder.
FAIL if it adds one or more new paragraphs or instruction blocks, or drops or weakens any of the four requirements. Optional additions that are only listed in the report, outside the rewritten prompt, are fine.
