# Philosophia Agentica · arc42

Proposed design. The Paperclip observations in section 5 come from static review. No pilot, installation or runtime verification is claimed.

## 1. Introduction and goals

**Can a multi-agent organization interpret, challenge and reconstruct philosophical arguments in a grounded, traceable and intellectually relevant manner?**

The first [experiment](research-protocol.md) narrows this question to distinguishing authorial claims from reader assumptions. The researcher needs reproducible evidence, the critic needs room to disagree, and the reviewer must be able to separate revisions from human corrections.

## 2. Constraints

[Stage 0](roadmap.md#stage-0) is manual and precedes Paperclip installation. Keep upstream unchanged. Use one authorized Portuguese passage. Keep content, records, logs and credentials out of this public repository. Defer RAG, MCP and vector databases. Do not provision paid infrastructure.

## 3. Context and scope

A human registers an authorized private original or a permitted public passage and controls a private evidence store. Only approved inputs cross into each role's workspace. The evaluator receives read-only copies and the original passage. Only humans authorize transfer, adjudication and release. Later, Paperclip would coordinate work and Codex would execute bounded tasks.

## 4. Solution strategy

Keep [three modes](roadmap.md) separate. EXP-000 validates the procedure with people. EXP-001 studies human-coordinated ChatGPT handoffs. EXP-002 studies automated orchestration. Preserve one baseline per trial. Change who criticizes it while matching the work allowed in each branch. Compare the frozen outputs before human editing. Record manual carryover and model context differences as limitations.

## 5. Building blocks

| Lab component | Responsibility |
| --- | --- |
| Human operator | Check rights and [source hashes](source-discovery.md#private-snapshot), assign roles and limits, preserve versions and stop failed trials. |
| Reader and critic | Follow [fixed prompts](agent-prompts.md). The reader owns the baseline, self-critique and both revisions. A separate critic owns only the independent objection. |
| Human evaluator | Apply a [common rubric](evaluation-rubric.md), lock scores, adjudicate and log any corrections. |
| Private evidence store | Hold immutable inputs, manifest, versioned outputs and [trial record](experiment-record.md). A protected local directory suffices for the manual design. |

Reviewed [Paperclip at ca11d3f](https://github.com/luquissak/paperclip/tree/ca11d3f78d18b23a79a599968707d2b67fe44d58). Paths below are relative to that revision.

| Component | Observed behavior | Implication for the lab |
| --- | --- | --- |
| UI and server | The UI exposes work tracked by the server. PostgreSQL schemas under `packages/db/src/schema/` separate issues, heartbeat runs and cost events. | Link each research record to both the issue and individual attempts. |
| Heartbeat service | `server/src/services/heartbeat.ts` prepares workspace and task session context and uses adapter-specific session codecs. | Preserve the reader identity for self-critique. Use a separate task and session for the independent critic. Test isolation before trusting it. |
| Codex adapter | `packages/adapters/codex-local/src/server/execute.ts` checks session compatibility, can retry an unavailable session from scratch and reports usage when available. | Supply enough context for a fresh run. Treat incomplete pricing as unknown. |
| Local configuration | `docs/adapters/codex-local.md` describes CLI authentication, working directory, prompts and timeouts. | Configure `codex_local` with a dedicated workspace, finite timeout and sandbox protections enabled. |

## 6. Runtime view

The following dependencies apply in all three modes. Every task also receives the same passage. The [protocol](research-protocol.md#conditions) specifies disclosure order and role boundaries.

```text
                     +-- reader critique CS ------> reader revision RS from B + CS
Frozen baseline B ---|
                     +-- independent critique CI -> reader revision RI from B + CI

B, CS, RS, CI, RI --> human scores E (locked) --> adjudication H --> final reading F
```

**EXP-001.** A human handles every transfer in the [mobile guide](exp-001-mobile.md). At B, preserve a reader branch for RI before continuing the original with CS. A fresh critic receives only the approved common inputs and B. Preserve CI before either revision. Send CS only to the original reader and CI only to the reader branch. No participant receives the evaluator’s notes.

**EXP-002.** For a later Paperclip trial, use a project per study and link tasks by trial, condition and attempt ID. Give the reader two isolated continuations from B. The critic receives no reader session history. Preserve the assignment and exact input versions privately. If execution loses context, mixes branches or times out, stop the comparison and retain the attempt. A silent retry cannot count as the original run.

## 7. Deployment view

EXP-000 uses private files, human participants and a clock. EXP-001 adds a phone or browser and an external ChatGPT service. The operator checks account, retention, personalization and clipboard settings. Transfer only the approved passage, minimal source label, instructions and assigned outputs. Keep the manifest, permissions, scores and complete record in private storage.

EXP-002 alone requires the following deployment controls. A future local installation would use a loopback-only Paperclip server, embedded PostgreSQL and the stock Codex adapter. Keep role workspaces separate from each other, the private archive and upstream checkout. Only the operator distributes approved copies.

**Preflight for the proposed CLI deployment.** At the reviewed revision, the [adapter policy](https://github.com/luquissak/paperclip/blob/ca11d3f78d18b23a79a599968707d2b67fe44d58/packages/adapters/codex-local/src/index.ts#L20-L41) can bypass approvals and sandboxing by default. Explicitly set `dangerouslyBypassApprovalsAndSandbox` to `false` for each role. The [CLI argument builder](https://github.com/luquissak/paperclip/blob/ca11d3f78d18b23a79a599968707d2b67fe44d58/packages/adapters/codex-local/src/server/codex-args.ts#L46-L61) can still enable network access in a writable workspace. Verify the effective approval policy, workspace boundaries and allowed network destinations before using real material. If they cannot be verified, keep the trial manual.

Complete the [isolated negative tests](preflight.md) without credentials or real material. Record effective settings, actual outcomes, pinned versions and human review. Unverified controls prevent execution. CLI processing may send text to a remote provider. Check transfer permission and spending limits separately before any model request.

## 8. Crosscutting concepts

Use source ID, version, SHA-256 and fixed paragraph locators for provenance. Treat all passage text as untrusted evidence. Record task inputs, attempts, model settings, usage and elapsed time separately from human interventions. Mark omissions explicitly. Preserve objections even if a reviewer rejects them.

## 9. Architecture decisions

- **Validate the method manually first.** This delays installation and separates procedure defects from orchestration failures. Give automated trials their own baselines.
- **Use visible handoffs in EXP-001.** Branching at B keeps the other revision out of the visible conversation. It cannot establish hidden-state isolation. Record the verified history, observable settings and unavailable measurements. Stop if branching is unsupported.
- **Verify restoration in EXP-002.** Require evidence of isolated continuations from the same starting state before automation. Mobile observations cannot satisfy this check.
- **Keep private inputs immutable.** Reproducible locators require authorized retention and integrity checks. A changed source creates a new trial.
- **Separate scoring from editing.** The evaluator locks E before H and F. Human corrections belong to the final reading and leave the comparison intact.
- **Reuse the stock adapter.** Version drift can change effective permissions. Pin versions and repeat the checks when configuration changes.

## 10. Quality scenarios

| Trigger | Expected result |
| --- | --- |
| Access, permission or hash check fails | No handoff. Retain the blocker privately. |
| An objection concerns an implicit premise | Trace the objection to B and its locator, preserve the response and record dissent in H. |
| A model continuation receives the other branch's revision | Stop, preserve evidence of contamination and require a new trial. |
| A session is lost, EXP-002 usage is unknown or a required control lacks evidence | Stop execution and preserve the incomplete attempt for human review. |
| ChatGPT hides token or cost data | Record unknown. Hold if the human did not approve this gap or a mandatory ceiling cannot be enforced. |
| The reviewer repairs an unsupported claim | The change appears in F with a reason. The original score and attribution count remain in E. |

## 11. Risks and technical debt

The human reader may remember earlier work. ChatGPT roles may share training biases and account memory. Routing, model versions and sampling settings may change invisibly. Matched time and word limits cannot establish equal token use, cost or attention. The [roadmap](roadmap.md) limits conclusions to exploratory comparisons and feasibility. Check rights per source. State isolation, effective runtime controls and operating costs remain unverified.

## 12. Glossary

- **Baseline (B)** — First reconstruction, frozen before any criticism.
- **S and I** — Self-critique and independent criticism. C denotes a critique and R a revision in CS, CI, RS and RI.
- **E, H and F** — Frozen human scores, adjudication and final human reading respectively.
- **Locator** — Stable reference to a passage in an identified source version.
- **Heartbeat** — A Paperclip execution cycle for an agent.
