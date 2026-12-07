# Answer review: what changed and why

### Contents

- [Answer review: what changed and why](#answer-review-what-changed-and-why)
  - [Rewritten to match the new architecture section](#rewritten-to-match-the-new-architecture-section)
  - [Removed coaching notes and hedges written as if to you](#removed-coaching-notes-and-hedges-written-as-if-to-you)
  - [Fixed a contradiction](#fixed-a-contradiction)
  - [Markdown copy](#markdown-copy)

November 2, 2026. I reviewed all 62 answers and their follow-ups and rewrote 18 of them. The other 44 already made sense and read naturally aloud, so I left them alone. The previous version is in Backups/2026-11-05-before-answer-review.

## Rewritten to match the new architecture section

| Question                                           | What changed                                   | Why                                                                                                                                                                                                   |
|----------------------------------------------------|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 4 Explain the architecture at a high level         | Situation, Action, Result and follow-up answer | It used a different, jargon-heavy “target design” framing. It now walks the same eight steps as the diagram, then maps them to Adyen. The follow-up answer now lists what ships first and what waits. |
| 25 How does the complete architecture fit together | Situation, Action, Result                      | Same problem as 4. It now states the core rule, who owns each kind of state, the request path, and how each boundary is tested.                                                                       |
| 39 What survives a restart                         | Action, Result                                 | The text was dense and hard to say aloud. It now names the ledger record, the transaction, and the recovery steps in plain sentences.                                                                 |
| 28 What belongs in PostgreSQL                      | Follow-up answer                               | It was too abstract. It now says step by step how recovery tells “refund sent” from “never sent”.                                                                                                     |

## Removed coaching notes and hedges written as if to you

These answers contained lines like “our inspected path”, “I would not claim…”, or notes about what you could or could not claim. Those read as notes to you, not as something to say to Josh.

| Question                                             | What changed                                                                                                                     |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| 17 What limits the agent’s autonomy                  | Result and follow-up answer. The atomic budget answer is now concrete: a conditional update, and spent budget is never refunded. |
| 18 Where is authorization enforced                   | Result                                                                                                                           |
| 20 What happens after a partial failure              | Result and follow-up answer                                                                                                      |
| 21 Can recovery repeat an external action            | Result                                                                                                                           |
| 22 What does validated response mean                 | Result                                                                                                                           |
| 23 Did evaluation prove the decision                 | Result                                                                                                                           |
| 24 What does long-term memory do                     | Result                                                                                                                           |
| 44 Evaluating financial actions                      | Result                                                                                                                           |
| 47 Keeping PII and card data out of prompts and logs | Action and Result now in your voice. The follow-up question was reworded because it quoted a claim the answer no longer makes.   |
| 59 Evidence of independent SDK adoption              | All three parts, which were thin. It now describes what the other team actually did.                                             |
| 60 Hardest SDK tradeoff                              | Result                                                                                                                           |
| 61 Responding to another platform change             | Situation                                                                                                                        |
| 62 Remaining runtime dependency                      | Result                                                                                                                           |

## Fixed a contradiction

| Question                                | What changed                                                                                                                                                                  |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 43 Prompt injection triggering a refund | The follow-up asks about “at worst a declined suggestion”, but the answer never said that. The Result now says it, and explains why the confirmation screen uses system data. |

## Markdown copy

Several answers in the .md file were older than the HTML. The .md now matches the HTML for all 62 questions.
