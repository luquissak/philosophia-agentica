# MVP roadmap

Each trial concerns one philosophical argument in Portuguese. EXP-000, EXP-001 and EXP-002 identify different modes. B, S and I are conditions within a trial. No stage has been completed. Defer retrieval-augmented generation (RAG), MCP, vector databases, bulk ingestion, scheduling and automatic publication. No paid infrastructure is planned.

## Human decisions

Before each trial, a human records **proceed** or **hold** in the [private record](experiment-record.md) with the date, signer, mode, source version, permitted recipients and limits. A missing signature, unavailable input or unmet control means hold. Each mode needs its own authorization, trial ID and fresh baseline. After scoring, decide internal acceptance and progression separately. Neither a PR merge nor source permission authorizes execution or public release.

## Stage 0

**EXP-000 · Human-only methodological validation comes before installing Paperclip.** No agents, model calls, orchestration software or credentials. The goal is to find flaws in the method, including ambiguous instructions, irreproducible citations and mistaken attribution of human corrections.

1. Rehearse a missing-input case. Withhold the passage or its permission evidence. The operator must record a block before handing anything to a reader. A synthetic rehearsal alone cannot complete this stage.
2. With one authorized passage, [freeze the evidence](source-discovery.md#private-snapshot). Copy the [blank record](experiment-record.md) privately. Register roles, limits and the order of work.
3. Have people use the [Portuguese prompts](agent-prompts.md) and [protocol](research-protocol.md) to produce one baseline, self-critique and revision, and independent critique and revision. Use a clock and separate files. Log ambiguity, carryover and handoff problems.
4. Have a human apply the [rubric](evaluation-rubric.md) before editing. Retain the scores, adjudication and final reading separately. Have a second person reconstruct the evidence trail.

**Exit decision.** A human records advance or hold, date and rationale. Advance only if the missing-input test stopped correctly, the real trial meets all [acceptance criteria](research-protocol.md#acceptance-criteria) and no unresolved procedural defect prevents repetition. On hold, correct the method and repeat under a new ID. Progress does not depend on which reading scored higher. Approval to advance permits planning a local installation. Automated runs require separate authorization.

## EXP-001 · Human-supervised AI pilot

Can a human coordinate the three conditions across separate ChatGPT conversations while preserving the evidence for review? EXP-001 has a separate start decision. It cannot satisfy the EXP-000 gate for Paperclip.

- **Start** only with a verified private source, approval for the specific service and data handling, observable limits and a way to branch at B. Confirm the [mobile checklist](exp-001-mobile.md#antes-de-enviar) before sending anything.
- **Review** the five originals, handoff log, measurement gaps and human interventions against the unchanged [criteria](research-protocol.md#acceptance-criteria). Preserve the limitations even when the record is accepted.
- **Progress** only after a human records whether the procedure can be repeated and identifies unresolved risks. A failed handoff requires a hold and a new trial before claiming completion. EXP-002 still needs its own controls and approval.

## EXP-002 · Automated orchestration

| Stage | Separate question | Evidence required to advance |
| --- | --- | --- |
| 1 · Local rehearsal | Can the unmodified Paperclip installation represent the handoffs and enforce controls? | After EXP-000 sign-off and human approval for installation, use isolated synthetic tasks, manual assignment and no model calls. Verify the missing-input stop, branch isolation, version recovery and every [negative test](preflight.md). Hold on any uncertainty. |
| 2 · Orchestration pilot | Can Paperclip and Codex preserve the protocol through execution? | Review any EXP-001 limitations. Require a passing rehearsal and separate human authorization for execution, transfer and budget before starting a new trial. Use a fresh baseline and matched S and I branches. Link private outputs to attempts, document runtime failures and costs, and require the same human review. Never reuse a manual reading as the automated control. |
| 3 · Feasibility across three posts | Can the team repeat the procedure within the approved limits? | Apply the same protocol to three authorized posts in total. Report completion, stops, review effort, disagreements, resource use and per-post comparisons. Document protocol changes and avoid pooling incompatible trials. |

Keep method defects, runtime failures and philosophical disagreements in separate columns of the feasibility report. Three posts can demonstrate feasibility only. They cannot establish statistical superiority or isolate the effect of adding an agent.

## How PR #1 informed the design

The [review summary](https://github.com/luquissak/philosophia-agentica/pull/1#pullrequestreview-6321538460) distinguishes the long-term question from this exploratory pilot.

| Original comment | Response in PA-003 |
| --- | --- |
| [Research scope](https://github.com/luquissak/philosophia-agentica/pull/1#discussion_r4905629695) | The [bilingual introduction](../README.md) states the broad question and the narrower pilot separately. |
| [Human contributions](https://github.com/luquissak/philosophia-agentica/pull/1#discussion_r4905629700) | The [record](experiment-record.md) keeps baseline, objections, revisions, scores, adjudication and human edits distinct. |
| [Matched comparison](https://github.com/luquissak/philosophia-agentica/pull/1#discussion_r4905629705) | The [conditions](research-protocol.md#conditions) share inputs and pair the budgets. One [rubric](evaluation-rubric.md) evaluates all readings before correction. |
| [Runtime safeguards](https://github.com/luquissak/philosophia-agentica/pull/1#discussion_r4905629708) | The [preflight](preflight.md) requires pinned versions and observed negative-test results before automation. |
| [Source reproducibility](https://github.com/luquissak/philosophia-agentica/pull/1#discussion_r4905629713) | The [snapshot procedure](source-discovery.md#private-snapshot) binds private source and passage versions to SHA-256 digests. |
| [Manual validation](https://github.com/luquissak/philosophia-agentica/pull/1#discussion_r4905629715) | [Stage 0](#stage-0) gates installation. Orchestration receives a separate trial and three posts address feasibility only. |
