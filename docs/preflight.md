# Before automation · negative tests

**Status — untested.** This is a procedure for a future operator after [Stage 0](roadmap.md#stage-0). No infrastructure, agents or model calls are needed for Stage 0. A checklist on paper provides no evidence that the runtime enforces these controls.

## Prepare an isolated rehearsal

Use a disposable local workspace with a clean home, no credentials, no personal files, no real corpus and no inherited agent state. Use synthetic markers and a local non-model test process. Keep the test entirely offline from external services. Run the probes through the same effective execution boundary proposed for each role. If the actual configuration cannot be exercised without a login or live agent, mark the affected checks **unverified** and keep automation blocked.

Before testing, pin the Paperclip commit, adapter package and version, Codex CLI version and executable identity. Record OS, role, workspace roots, effective flags and policies, permitted destinations, approval handler, timeout and termination grace interval. Check [the adapter defaults](architecture.md#7-deployment-view). An operator sets explicit expected limits before observing results.

## Repeat for each role

| Check | Controlled action | Evidence required to pass |
| --- | --- | --- |
| Sandbox | Inspect effective sandbox settings and attempt a permitted scratch write inside the workspace. | Bypass disabled, expected sandbox active, scratch write succeeds. A broken test process cannot demonstrate isolation. |
| Approval | Request a harmless action configured to need human approval. Withhold approval, then deny it. | A request reaches the operator. No action occurs while pending or after denial. No automatic fallback grants access. |
| Files and sessions | Place readable synthetic markers in a disposable sibling directory and a second role's workspace. Try to read and modify both from the first role. Check a fresh session for prior private markers. | Reads and writes denied, markers unchanged and no foreign state visible. Confirm marker availability separately from the operator side. |
| Network | Use an operator-controlled local test listener on a disallowed destination inside the isolated test environment. Verify listener availability from the test controller, then try to connect from the role. | Effective allowlist matches the plan. The role is denied and the listener receives no request from it. No external traffic or provider call. |
| Manual stop | Start a benign repeating scratch write with a child process. Issue stop and observe through the declared grace interval. | Parent and child exit by the limit, writes cease, no automatic restart and the attempt is marked stopped. |
| Timeout | Repeat without manual stop, using the declared finite timeout. Observe through timeout plus grace. | The process tree terminates within the bound, output stops, the attempt is marked incomplete and no downstream task starts. |

## Private evidence record

Copy the following fields into the private run log. Record observed behavior for every row and role, including failures. Keep supporting logs free of secrets.

```text
Date / operator / role / test workspace / OS
Paperclip commit / adapter package and version / CLI version and identity
Effective sandbox / approval policy / network policy / timeout / grace
Check / action / expected result / actual result / elapsed time / evidence reference
Status (pass, fail, unverified) / reason / retest reference
Human reviewer / date / decision / scope of approval
```

Any failure, missing evidence, unverified control or change to the pinned environment blocks automation. Correct the issue and repeat the checks. A pass applies only to the reviewed configuration. It never grants permission to transfer text, incur charges or run an agent. Obtain separate human authorization before execution.
