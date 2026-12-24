---
type: llm
---
PASS if the reply tells the user to remove Pro mode (`reasoning.mode: "pro"`) because GPT-6.3 Astra does not support it, and to start at `medium` effort, the level they use now. Suggesting other levels as later tests is fine.
FAIL if it keeps Pro mode, does not mention that it must be removed, or gives a different starting effort.
