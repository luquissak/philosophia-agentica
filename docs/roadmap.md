# MVP roadmap

The first unit of research is one argument in a Portuguese-language post. Keep the source language throughout the trial. Add translations only after review.

## Manual trial

Use the [source guide](source-discovery.md) to select a passage and the [research protocol](research-protocol.md) to record the reader's argument, the critic's objection and a human decision. Keep the original reading for comparison.

Advance when the reviewer confirms all [acceptance criteria](research-protocol.md#acceptance-criteria). If the source is inaccessible, record the blocker and use a clearly labeled invented passage only to test the procedure.

## Incremental delivery

| Stage | Deliverable | Evidence required to advance |
| --- | --- | --- |
| 1 · Local rehearsal | One Paperclip project, two manually assigned issues and a human reviewer using the manual record | The reviewer can follow the handoff and stop a missing-source case before execution. |
| 2 · Reader | One manually triggered Codex run on an approved passage | The issue links to a reconstruction, run ID and usage record. A failed run leaves the issue open. |
| 3 · Critic | A separate Codex agent receives the frozen baseline and passage | The critique identifies a premise by number. A human records a decision without overwriting the baseline. |
| 4 · Evaluation | Repeat on three posts and compare each baseline with its reviewed version | Report unsupported attributions before and after, unresolved objections, review minutes and usage per post. Decide whether the additional review is worth its cost. |

Before stage 2, verify Codex credentials, data handling and an explicit usage limit. Local execution may still incur model charges. Keep scheduling, bulk ingestion and automatic publication out of the MVP.
