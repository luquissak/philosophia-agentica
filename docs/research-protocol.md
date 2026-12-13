# First experiment · Reading an argument

**Research question** — Can a multi-agent organization interpret, challenge and reconstruct philosophical arguments in a grounded, traceable and intellectually relevant manner?

**Pilot question** — Does a separate critic help a reader distinguish what the author says from what the reader assumes? Compare independent criticism with self-critique on one Portuguese argument. The baseline shows what either revision changed. A single passage cannot establish a causal effect or rank architectures.

## Before reading

1. Choose the mode in the [roadmap](roadmap.md). **Stage 0** uses people, paper or private files and a clock. The later orchestrated study requires a new trial ID, fresh authorization and the [safety checks](preflight.md). Never pool the two studies.
2. A human verifies [permissions and exact source bytes](source-discovery.md#private-snapshot). Fix one contiguous passage with enough context, one neutral task question and one locator scheme. If rights, context or the digest cannot be verified, record **block** and stop.
3. Copy the [record template](experiment-record.md) outside Git. Before seeing outputs, register the roles, order, source and passage digests, protocol commit, [prompt](agent-prompts.md) and [rubric](evaluation-rubric.md) versions and limits. Use a reader, a different critic and a human evaluator who produced none of the readings or critiques. The evaluator withholds feedback until scoring is complete.

## Conditions

Make one baseline and freeze it. Keep each critique and revision as a separate versioned file. Every task receives the same approved passage, question and citation rules.

| Condition | Who does what | What the evaluator scores |
| --- | --- | --- |
| B · Baseline | The reader reconstructs the argument once, without critique or revision. | Original **B** |
| S · Single-agent self-critique | The original reader challenges B (**CS**) and revises B using only CS (**RS**). | **RS** with **CS** |
| I · Independent multi-agent criticism | A separate critic challenges B (**CI**). The original reader revises B using only CI (**RI**). | **RI** with **CI** |

**Manual sequence.** Keep B unchanged. Have the reader write CS and the independent critic write CI separately, with no discussion. Seal both before either revision. Have the reader produce RS before disclosing CI, then remove CS and RS from view and supply B and CI for RI. Log possible memory and order effects. A person cannot reset their memory. Stage 0 tests the instructions and handoffs only.

**Later model sequence.** Preserve the original reader's post-B state for two isolated continuations. In S the reader critiques and revises its own work. In I start a new critic identity and session with the passage and B, without the reader's history. Give CI to the other post-B reader continuation. Neither continuation can see the other branch, evaluator notes or later versions. Verify that the runtime can isolate and restore the same starting context before using it. If it cannot, mark the comparison blocked. Session resumption alone does not demonstrate this property.

## Controls and costs

- Use the same Portuguese task text and output format for both criticisms and the same revision instructions. The intended difference is who generated the objection. Freeze the input and instructions across branches. No outside retrieval, coaching or extra round.
- Set numeric ceilings in advance. For people use minutes and output words per task. For models pin the same model revision, reasoning and sampling settings, tool policy and context limits for every role. Use identical input and output token caps and wall time for CS and CI, and another matched set for RS and RI. Include retained history in accounting. Log any setting the operator cannot control.
- **I versus S** is the primary comparison. Each gets one critique and one revision. **S versus B** and **I versus B** describe change after additional work. B has its own recorded budget and is generated once. Charge its usage once, then report CS + RS and CI + RI separately. Record actuals even when below the ceilings. Keep human review minutes and interventions separate from model usage.
- Stop on a missing artifact, leaked input, premature correction, timeout, budget overrun or unknown model usage. Retain failed attempts and reasons. A corrected retry needs a new linked trial ID and a fresh decision. Never select the best attempt.

## Citations and custody

Number the passage paragraphs once and cite the source version and original location, for example `[S1 v1, §2, ¶3]`. Keep headings and paragraph numbers stable. Label literal quotations, paraphrases and inferred premises. Give the textual basis for an inference without attributing it directly to the author. Record unsupported claims even when they later disappear.

Save B, CS, RS, CI and RI separately, with ID, version, author or role, time, input references and output reference. Preserve scores **E** before any edits. Store human adjudication **H** separately from a human-corrected final reading **F**. Link F to the chosen parent and record every human change or explicit adoption without edits. Never substitute F for a condition output.

## Acceptance criteria

All boxes are required for an internally accepted trial. A human records **accept**, **revise** or **block** for the specific version. A method failure calls for revision. Missing authorization, inputs or controls block the trial. Keep incomplete records and reasons.

- [ ] An authorized reviewer can recover the exact passage and reproduce both SHA-256 digests and the paragraph locators.
- [ ] The plan predates B. All five original artifacts are recoverable. Each critique targets a numbered premise or inference and offers a textual alternative. Each revision answers its assigned objection or records an open question.
- [ ] The human evaluator records all applicable scores, evidence and unsupported attribution counts for B, RS and RI before correcting anything. Usage, deviations and interventions are separate.
- [ ] H records a reasoned response to each objection, dissent, reviewer ID, date, version and decision. F has a parent, change log and zero unsupported attributions. Human repairs never alter E.
- [ ] The report compares I with S and both with B, including losses, unchanged readings and limitations. No improvement is required. An authorized second person can trace the decisions from the record.

Acceptance concerns this internal record. A separate human decision governs [Stage 0 progression](roadmap.md#stage-0). Publication always needs separate authorization.
