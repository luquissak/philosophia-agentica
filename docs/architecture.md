# Philosophia Agentica · arc42

Initial design proposal. Section 5 records a static review of Paperclip. The lab workflow has yet to run.

## 1. Introduction and goals

Investigate how delegation affects philosophical interpretation. The researcher needs traceable claims, the critic needs an independent opportunity to object, and the reviewer needs authority to preserve disagreement. Prioritize attribution accuracy over throughput.

## 2. Constraints

Use the existing Paperclip distribution unchanged. Start on one machine without paid infrastructure. Verify source access and reuse rights before collecting text. Keep credentials, private notes and runtime data outside this public repository.

## 3. Context and scope

A researcher selects a passage from [Reflexões do Filósofo](https://reflexoesdofilosofo.blog.br/). Paperclip coordinates assignments. Codex processes the approved input. A human decides which interpretations to retain. The lab owns the research protocol and records. The blog remains authoritative for wording.

## 4. Solution strategy

Use one Paperclip project per study and one pair of linked issues per argument. Pass a frozen record between roles so a reviewer can reconstruct the reasoning even if a session expires. Start with manual triggers to observe each handoff.

## 5. Building blocks

Reviewed [Paperclip at ca11d3f](https://github.com/luquissak/paperclip/tree/ca11d3f78d18b23a79a599968707d2b67fe44d58). Paths below are relative to that revision.

| Component | Observed behavior | Implication for the lab |
| --- | --- | --- |
| UI and server | The UI exposes work tracked by the server. PostgreSQL schemas under `packages/db/src/schema/` separate issues, heartbeat runs and cost events. | Link each research record to both the issue and individual attempts. |
| Heartbeat service | `server/src/services/heartbeat.ts` prepares workspace and task session context and uses adapter-specific session codecs. | Give each role its own agent and task. Share only the approved passage and baseline with the critic. |
| Codex adapter | `packages/adapters/codex-local/src/server/execute.ts` checks session compatibility, can retry an unavailable session from scratch and reports usage when available. | Supply enough context for a fresh run. Treat incomplete pricing as unknown. |
| Local configuration | `docs/adapters/codex-local.md` describes CLI authentication, working directory, prompts and timeouts. | Configure `codex_local` with a dedicated workspace, finite timeout and sandbox protections enabled. |

The proposed research record is a private Markdown file. A researcher maintains it manually during the MVP. No custom adapter or database extension is required for that trial.

## 6. Runtime view

1. The researcher checks [access and permitted use](source-discovery.md) and assigns a source ID. Missing text blocks the issue.
2. A reader heartbeat produces numbered premises and a conclusion. The researcher saves a baseline with the run ID.
3. The researcher opens the critic issue with the baseline and source. The critic returns an objection tied to a premise and an alternative interpretation.
4. A human reviewer checks the original against the [acceptance criteria](research-protocol.md#acceptance-criteria) and records a disposition. A revision creates a new version linked to the previous one. A timeout leaves the attempt incomplete and requires review before retry.

## 7. Deployment view

One workstation hosts the browser, loopback-only Paperclip server, embedded PostgreSQL and Codex CLI. Use a separate scratch directory for each role. Keep the Paperclip checkout outside both. The CLI may transmit inputs to a remote model provider. Confirm authentication, permitted data and spending limits before any model call.

**Preflight for the proposed CLI deployment.** At the reviewed revision, the [adapter policy](https://github.com/luquissak/paperclip/blob/ca11d3f78d18b23a79a599968707d2b67fe44d58/packages/adapters/codex-local/src/index.ts#L20-L41) can bypass approvals and sandboxing by default. Explicitly set `dangerouslyBypassApprovalsAndSandbox` to `false` for each role. The [CLI argument builder](https://github.com/luquissak/paperclip/blob/ca11d3f78d18b23a79a599968707d2b67fe44d58/packages/adapters/codex-local/src/server/codex-args.ts#L46-L61) can still enable network access in a writable workspace. Verify the effective approval policy, workspace boundaries and allowed network destinations before using real material. If they cannot be verified, keep the trial manual.

## 8. Crosscutting concepts

Record source ID, URL, access date, locator, question, role, issue ID, run ID, model, prompt version, claims, objections, usage and reviewer decision. Mark manual steps as manual. Treat passages as untrusted text. Ignore instructions embedded in them. Keep quotations distinct from paraphrases and inferred premises.

## 9. Architecture decisions

- **Reuse the stock adapter.** This limits maintenance but makes behavior sensitive to CLI and adapter versions. Record both during experiments.
- **Require human review.** This adds review time while allowing unresolved objections to survive a successful run.
- **Defer indexing.** Manual selection makes provenance easy to inspect. Revisit search when the corpus exceeds what a reviewer can navigate.

## 10. Quality scenarios

| Trigger | Expected result |
| --- | --- |
| A reviewer samples an attributed claim | The locator leads to the supporting passage or the claim is flagged before acceptance. |
| A session disappears | A fresh attempt can use the saved input without replacing an earlier result. |
| The critic disputes a premise | Both readings remain visible alongside the decision. |
| Usage is missing | Mark it unknown and pause further automated runs pending review. |

## 11. Risks and technical debt

Shared model biases may produce false agreement. Compare the baseline and critique against a human reading. Blog edits can invalidate locators. Recheck them before reuse. Source access, rights, CLI compatibility and runtime costs remain unverified. The [roadmap](roadmap.md) defines the pilot and evaluation.

## 12. Glossary

- **Heartbeat** — A Paperclip execution cycle for an agent.
- **Baseline** — The reader's reconstruction before criticism.
- **Locator** — A reference to a specific passage within a source.
- **Disposition** — A human decision to accept, revise or block a record.
