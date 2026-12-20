---
name: change-understanding
description: Build and assess understanding of a code change when requested or required before committing.
---

# Change Understanding

Read the intended diff, relevant code and tests, and repository instructions. State the scope in the user's language. Credit understanding already demonstrated in the discussion.

Score five areas at 20 points each:

- Purpose: what problem the change solves.
- Flow: how an input leads to an observable result.
- Design: why a consequential choice matters.
- Boundaries: what happens in a relevant failure or edge case.
- Verification: what observable check would catch a concrete regression.

Ask one question at a time where evidence is missing. Supply the setup and let the user consult the code. Require at least one prediction about a new input or code change. Accept equivalent reasoning and checks.

Clarify ambiguous answers or incomplete questions before scoring. Explain misconceptions and ask the user to apply the rule to a different case. After assessment, report the score and remaining gaps.

Commit only when requested, the staged diff matches the assessed change, and relevant checks pass. Require 100 points unless the user explicitly waives the gate. Reassess areas affected by later edits.
