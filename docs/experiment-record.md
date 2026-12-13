# Experiment record · blank template

Copy this file to authorized private storage before filling it in. Keep originals, identifiers, source hashes and records out of Git and public issues. Use stable private references for large items. Write `N/A` with a reason for inapplicable fields and flag unknowns. Preserve failed attempts. See the [protocol](research-protocol.md) and [rubric](evaluation-rubric.md).

## Plan signed before B

- Trial ID, date, manual or orchestrated, prior trial ID and reason for retry
- Research question, pilot question in Portuguese, neutral task question, unit of analysis and rationale for passage selection
- Reader, independent critic, operator, human evaluator and second verifier IDs
- Protocol commit, prompt and rubric versions, planned order, masking plan and known limitations
- Source ID and version, title, author if shown, canonical URL, publication or revision date, access date, export ID
- Permission evidence and scope for retention, quotation and model transfer separately, retention deadline and access list
- Immutable snapshot reference, SHA-256, paragraph range, extraction steps, exact numbered passage reference and SHA-256
- Hash and locator checks at handoff and at review, verifier, time, result and action on discrepancy
- Model and revision, reasoning and sampling settings, context and tool policy, uncontrolled settings, approval for transfer and usage, [preflight record](preflight.md) and expiry conditions if applicable
- Plan owner, timestamp and frozen plan reference

Define the same limits for both tasks on each paired row. Use minutes and words for people, seconds and tokens for models.

| Task | Time ceiling | Output words or tokens | Input token ceiling including history |
| --- | --- | --- | --- |
| B | | | |
| CS and CI | | | |
| RS and RI | | | |

## Original work

Retain each version separately. Include the exact supplied instructions and inputs with each private reference. For automation, log the issue, run, session and workspace IDs. Record start and finish times, failures, exposure to other outputs and deviations.

| ID | Required inputs beyond passage | Role and attempt | Version and private reference | Timing and exceptions |
| --- | --- | --- | --- | --- |
| B | None | | | |
| CS | B | | | |
| CI | B | | | |
| RS | B and CS | | | |
| RI | B and CI | | | |

## Resources

For each attempt, include elapsed time, manual words or model tokens, and reported cost with currency when available. Use unknown for unreported charges. Count B once. Keep human review work below.

| Task or subtotal | Elapsed | Words | Input tokens | Output tokens | Other billed usage and cost |
| --- | --- | --- | --- | --- | --- |
| B | | | | | |
| CS | | | | | |
| RS | | | | | |
| S additional | | | | | |
| CI | | | | | |
| RI | | | | | |
| I additional | | | | | |

## E · Human scores before edits

Record scores on masked copies when feasible. Preserve the original score sheet, presentation order, time locked, reviewer, masking limits and subsequent mapping to the rows below.

| Reading and critique | Fidelity | Argumentative quality | Objection relevance | Traceability | Unsupported / checked |
| --- | --- | --- | --- | --- | --- |
| B | | | N/A | | |
| RS with CS | | | | | |
| RI with CI | | | | | |

- Evidence for each score, repeated per reading and dimension — claim or objection ID, locator, rationale, frozen score sheet reference
- Attribution audit per reading — unsupported claim IDs and reasons, deleted claims and changed scope
- I versus S per dimension and counts, S versus B and I versus B on shared dimensions and counts
- Gains, losses, ties, confounds, limits and what remains undecidable

## H · Human adjudication

- CS objection, target, reader response, reviewer reasoning and dissent
- CI objection, target, reader response, reviewer reasoning and dissent
- Human interventions — who, when, reason, affected versions and whether comparison remains valid
- Minutes spent on evaluation, adjudication and correction separately

## F · Separate final reading

- Parent B, RS or RI, rationale for selection, new version, private reference, human editor and date
- Human change log with rationale and evidence, or explicit unchanged adoption
- Unsupported / checked after human edits, open questions and retained dissent

## Decisions

- H sign-off — reviewer, date, exact F version if accepted, [accept / revise / block](research-protocol.md#acceptance-criteria), grounds, missing evidence and next action
- Independent record check — verifier, date, recovered references and exceptions
- Stage 0 only — missing-input rehearsal outcome, method defects, [advance or hold](roadmap.md#stage-0), human owner, date and rationale
- Research publication — separate authorization reference if granted, otherwise private
