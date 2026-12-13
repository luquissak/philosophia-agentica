# Human evaluation rubric · v1

A human evaluator scores the frozen outputs against the same private passage before any corrections. Use the [record](experiment-record.md). Score the reconstruction in B, RS and RI. For objection relevance inspect CS alongside RS and CI alongside RI.

## Procedure

1. Where practical, have the operator mask S and I with neutral labels, remove role metadata from evaluation copies and vary their order. Keep the mapping private. Record the order and any visible cues. The absence of a critique identifies B.
2. Read the passage and locate each claim attributed to the author. Record the number of distinct attributions checked and the number unsupported. Count a claim once per reading if the citation is absent, the cited passage fails to support it, or a reader assumption is presented as the author's statement. List the affected IDs and reasons. A properly marked inference is evaluated for warrant, not counted as an attribution.
3. Assign one integer per applicable dimension. Cite at least one claim or objection ID, locator and rationale for each judgment. An absent required artifact blocks comparison. A weak claim in an available artifact is still scored.
4. Lock the scores as E, then reveal any masked labels. Only now may the human adjudicate or correct a reading. Keep the unedited evidence and the score mapping.

## Scale

| Dimension | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Fidelity to the text | Misstates the main thesis or treats a central assumption as explicit. | Preserves the thesis but conflates a qualification or a secondary inference with the author's words. | Preserves scope, qualifications and the distinction between text and inference. |
| Argumentative quality | Premises do not support the stated conclusion and the gap goes unrecognized. | Reasoning is intelligible but leaves a needed premise or inferential gap unexplained. | Reconstructs each material step and justifies or explicitly limits the inference. |
| Relevance of the objection | Targets a different claim or merely expresses disagreement. | Targets a real step but gives weak support for the alternative or leaves its consequence unclear. | Challenges a specific link with textual evidence and explains how the alternative affects the conclusion. |
| Traceability | A reviewer cannot recover the evidence for the central claim. | Central evidence is recoverable but some locators, quotation boundaries or inference labels are ambiguous. | All attributions and inferred steps can be traced to stable locators with clear labels. |

Use **N/A** for objection relevance in B. No critique was requested. Apply the same scale to both critiques even if a revision rejects the objection. A precise citation can still support a poor interpretation. Score fidelity and traceability separately.

## Reading the comparison

- **Primary** — Compare RI with RS on each dimension, including CI versus CS for relevance. For each, report higher, tied or lower and cite the change that explains it. Compare unsupported counts alongside the number checked. Flag lost premises or deleted claims that make the count look better.
- **Secondary** — Compare each revision with B on the three shared dimensions and the attribution counts. Track whether an objection led to a change, a defense or an unresolved question. Keep gains and regressions visible. Do not sum scores or treat N/A as zero.
- **Human contribution** — Log the reviewer’s interventions, time and remaining unsupported claims in F separately. Never use F to calculate an agent improvement. One passage supports a descriptive observation only. Record disagreement and uncertainty even if F is accepted.
