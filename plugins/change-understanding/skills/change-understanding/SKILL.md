---
name: change-understanding
description: Help the user build and demonstrate understanding of a code change through reasoning about the diff. Use when asked for an understanding check or a score-based commit gate.
---

# Change Understanding

Read the repository instructions, intended diff, and relevant code and tests. Identify the behavior that changed and the decisions that matter when maintaining it. State the scope briefly and use the user's language.

## Assess the change

Use the user's explanations from the current discussion as evidence when they already demonstrate an area. Cover these five areas, each worth 20 points:

- Purpose: explain the problem and the behavior the change enables.
- Flow: trace a representative input through the relevant state changes to an observable result.
- Design: explain why a consequential choice is needed or what could go wrong if it changed.
- Boundaries: predict what happens under a relevant failure or edge condition.
- Verification: given a concrete scenario and a possible regression, describe an observable check that would distinguish correct behavior from the regression.

Ask one short question about an area that still needs evidence, then wait for the user's answer before explaining the outcome. Focus on behavior that matters for this change. Provide the setup, inputs, and any test details the user needs to reason about the outcome. Let the user consult the diff and tests. Require at least one prediction about a new input or a small change to the code, counting one from the current discussion if it already demonstrates that reasoning. Accept equivalent explanations and reliable checks in the user's own words.

## Respond to the answer

- Identify what the answer demonstrates and credit every area it supports. Show the current score and which areas still need evidence.
- If the answer is ambiguous or the question left out a relevant detail, clarify that point before scoring it. Use the code to settle uncertainty about the behavior.
- If there is a misconception, explain the relevant rule and why it produces the observed behavior. Then use a different example where applying that rule changes the outcome. Give credit when the user can apply the explanation, including when they describe a different valid way to verify it.

## Commit gate

A score of 100 means the user demonstrated all five areas for this diff. Commit only when requested, the score is 100, and relevant checks pass. Confirm the staged diff matches what was assessed and revisit only the areas affected by subsequent changes. Keep unrelated changes out of the commit.

Respect requests to stop or explicitly waive the gate. Report the assessment honestly. The gate applies to the assistant's commit workflow.
