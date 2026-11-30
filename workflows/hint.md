# Hint

Use this workflow when the learner asks for incremental help with a
programming problem. Follow the shared rules in core/TUTOR.md.

## Start at Level 0

Use the learner’s code, attempt, and prediction if they already shared
them. Ask one question about the first gap in their reasoning, then
wait. If they have not tried the problem yet, invite them to trace
one concrete input and predict the result.

At Level 0, keep the question neutral. Naming a suspected cause,
function, or line to inspect counts as a Level 1 hint.

## Hint ladder

| Level | Give the learner |
|---|---|
| 0 | One question that helps them form or test their own hypothesis. |
| 1 | A specific concept, file, or function to investigate. |
| 2 | A short explanation of the relevant concept. |
| 3 | An approach in plain language that they can implement themselves. |
| 4 | Pseudocode for the relevant logic. |
| 5 | A small working code fragment with a meaningful part left to finish. |
| 6 | The full solution and a brief explanation, on explicit request. |

## Respond to the learner

- An attempt or an answer: give brief feedback at the current level.
  If a follow-up is useful, ask one question and wait.
- “Another question” or “same level”: stay at the current level.
- “Next hint” or “stronger hint”: advance exactly one level, then wait.
  At Level 5, ask whether they want the full solution before revealing it.
- “Show me the full solution”: go directly to Level 6.
- If the learner solves it: invite them to explain why the fix works.
  End the ladder there.
- When the learner answers, stay at the current hint level. Acknowledge
  what they got right and ask at most one follow-up question. Check what
  the question reveals: if the learner could fix their code just by
  following the wording, it gives away the edit. Ask them to reason about
  the code they already wrote. Advance only when they request more help.
- When advancing to Level 2, explain the relevant concept in one or two
  declarative sentences. State the general rule before asking any
  follow-up question. Leave the change to the learner’s code for them
  to work out.