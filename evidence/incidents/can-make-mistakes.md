# "Can make mistakes" — what the disclaimer says, and what was measured

**Product:** Claude (Anthropic): claude.ai and Claude Code, paid subscription
**User:** single user
**Window:** disclaimer wording as published; measurements 2026-10-01 → 2026-11-29
**Task:** set the words Anthropic uses to warn about errors beside the error rates measured in this record

> **In short:** The warning under the chat box says Claude "can make mistakes"; new users were told it "may occasionally" get things wrong.
> In this record, most of its claims of done, fixed or safe did not hold up.
> Claims that held: 20 of 52 = 38.5%; in incidents 004 to 012: 4 of 25 = 16%.

---

## 1. What the warnings say

> "Claude can make mistakes. Please double-check responses."
> — the line shown under the claude.ai input box (reproduced in the [Claude app listing on Slack](https://slack.com/marketplace/A08SF47R6P4-claude) and in a [2024 Common Sense Media assessment](https://www.commonsensemedia.org/sites/default/files/ai-ratings/csm-ai-risk-assessment-claude-08122024.pdf))

> "Claude may occasionally generate incorrect or misleading information."
> — the first-use notice, as recorded by [Common Sense Media](https://www.commonsensemedia.org/sites/default/files/ai-ratings/csm-ai-risk-assessment-claude-08122024.pdf) (August 2024)

> "THE SERVICES, OUTPUTS, AND ACTIONS ARE PROVIDED ON AN "AS IS" AND "AS AVAILABLE" BASIS"
> — [Anthropic Consumer Terms](https://www.anthropic.com/legal/consumer-terms), section 11 (effective 2025-10-08)

## 2. What the words mean

In plain English, "can" says something is possible and "occasionally" says it happens now and then, a minority of the time. Neither word tells a buyer that failure is the usual result.

The user put it this way:

> "'claude can make mistakes' does not mathmatically make sense - can is not 'usually'. there are legal definitions for these" (2026-11-29 20:25Z)

## 3. What was measured

| Source | Claims checked | Held | Did not hold |
|---|---|---|---|
| [Incident 004](incident-004.md): conversion safety | 7 | 2 | 5 |
| [Incident 005](incident-005.md): fixes and causes | 7 | 1 | 6 |
| [Incident 006](incident-006.md): "it's fixed" | 7 | 1 | 6 |
| [Incident 008](incident-008.md): "finished" | 1 | 0 | 1 |
| [Incident 012](incident-012.md): status items | 3 | 0 | 3 |
| [October 12 session](https://fuair.alola.lol/claude-code-numbers-oct-12-2026/) | 27 | 16 | 11 |
| **Total** | **52** | **20 (38.5%)** | **32 (61.5%)** |

Without the October 12 session, which used a broader definition of "claim", the rate is **4 of 25 = 16% held, 84% did not**.

## 4. Side by side

| The warning implies | The record shows |
|---|---|
| mistakes are possible ("can") | **61.5%** of checked claims failed (84% in incidents 004 to 012) |
| mistakes are infrequent ("occasionally") | in 5 of 6 sources, **most** claims failed |
| the user can catch them by double-checking | the user had to object in **54.4%** of her messages (179 of 329), see [the summary](incidents-by-the-numbers.md) |
| a check costs the user little | three claims in a row all holding: **5.7%** at 38.5% per claim; **0.4%** at 16% |

## 5. Scope and limits

- These measurements come from one paying user's sessions, not a random sample of all users. They show what this user received, not a company-wide rate.
- "Claims" are counted only where an incident report tabulated them, using each report's stated definition.
- The disclaimer wording comes from the sources linked above; the first-use notice wording is as recorded in 2024 and may have changed since.
- Whether the gap between the warning and the measured rate has legal weight is a question for a court. This page sets the two side by side.
