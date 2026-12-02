# SPEC-005 — Residual Localization and CDE Operators

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed specification; open validation  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification defines the interface between Encoding Residual-Driven Structural Evolution (ERDSE) and Constrained Delta Evolution (CDE). It converts a discrepancy into a traceable investigation, a qualified candidate Delta, and, where justified, a reversible state transition. It does not authorize automatic changes to native CCC observations merely to improve an embedding objective.

MUST, MUST NOT, SHOULD and MAY express proposed conformance requirements within this release, not claims of implemented functionality. The MVP uses version-fixed perspectives, symmetric nonnegative folded distances and finite observed pair sets. Directional and nonmetric relations remain native objects unless an explicitly qualified adapter is available.

Dependencies: [SPEC-001](SPEC-001-UTN-CCC-Distance-Observation-Schema.md), [SPEC-002](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), [SPEC-003](SPEC-003-Evidence-Linked-Graph-Operations.md), and [SPEC-004](SPEC-004-Two-Phases-Localization-Contract.md). The conceptual foundation is [MSCWEA-007](../papers/MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md).

![Residual-driven structural evolution](../figures/Fig-005-Encoding-Residual-Driven-Structural-Evolution.png)

*Conceptual architecture; not a measured runtime result.*

## 2. Residual observation contract

For a qualified comparison context $\kappa$, let $Z_{ij}$ denote the pre-folding structure, $D_{ij}=F_\kappa(Z_{ij})$ the native folded distance, and $\widehat D_{ij}=\|x_i-x_j\|_2$ the computational distance. Define

$$R_{ij}=D_{ij}-\widehat D_{ij}.$$

Positive residual indicates compression; negative residual indicates stretching. Neither sign establishes a merge or branch decision. Missing native observations MUST NOT be substituted with zero. A predicted distance without a native observation is an acquisition opportunity, not a measured encoding residual.

Each residual MUST identify the observation revision, encoding revision, comparison context, units, signed value, magnitude and qualification status. The system MUST retain the pre-folding reference and evidence resolution path. Folding leftovers, native uncertainty, encoding residuals, localization misses and perspective disagreements MUST remain separately typed. They MUST NOT be added unless a common scalar scale and a justified decomposition exist.

A trigger threshold $\tau$ is a scheduling policy, not an error certificate. A residual below threshold may still be critical to a protected relationship. A residual above threshold may be expected under a low-dimensional display projection. Computational and display residuals MUST be distinguished.

## 3. Residual fields and localization

Let $\Omega$ be the observed pair set. A residual field is a versioned graph with residual-bearing edges over UTN objects. For a node $i$, define $\Omega_i=\{j:(i,j)\in\Omega\}$ and, when nonempty,

$$a_i=\frac{1}{|\Omega_i|}\sum_{j\in\Omega_i}|R_{ij}|,\qquad m_i=\max_{j\in\Omega_i}|R_{ij}|.$$

Report support count, coverage relative to the declared eligible population, positive and negative residual counts, and missingness alongside these summaries. Zero observations imply undefined summaries, not zero error. Weighted summaries MUST identify the weighting policy.

Candidate localization patterns include isolated edges, node-centered stars, coherent subgraphs, cross-closure boundaries, and broadly distributed residuals. These are hypotheses about where to investigate, not causal diagnoses. Sampling density, scale changes and duplicated evidence can create misleading patterns. Compare against matched coverage and an appropriate baseline.

A localization result MUST identify affected objects, observation references, candidate causes, unresolved alternatives, investigation budget and the dependency scope. Graph traversal MUST be bounded and cycle-safe. Recursive closure localization MUST preserve member-level references.

## 4. Source differentiation and investigation

| Source hypothesis | Diagnostic action | Candidate response |
|---|---|---|
| Native observation or evidence defect | Recompute alignment; inspect independent evidence | Refine, relink, acquire evidence |
| UTN identity or granularity mismatch | Compare definitions and collective relation profiles | Merge, branch, redefine |
| Folding or scoring-policy limitation | Inspect pre-folding components and leftovers | Refine, reweight under a new policy revision |
| Perspective incompatibility | Compare qualified contexts and task outcomes | Perspective branch or selection revision |
| Encoding capacity or optimization defect | Test dimensions, initialization and alternative objectives | Re-encode or expand dimension |
| Missing or conflicting observations | Acquire targeted support and opposition | Acquire evidence, defer |
| Search/index defect | Compare against exhaustive search | Repair index or localization method |

Multiple causes MAY coexist. Investigators MUST consider an encoding-only explanation before proposing native changes. Cross-perspective differences MUST NOT be labeled encoding errors without compatible definitions and scales. Evidence acquisition SHOULD prioritize expected decision value relative to cost, including the value of disproving a proposed change.

## 5. Two-Ways CCC and collective evidence

Every native structural proposal MUST include a supporting investigation and an opposing investigation. Both MUST use the applicable CCC definitions and evidence policy. The opposing side SHOULD test the strongest plausible alternative, not merely negate a confidence score. Multiple CCC predicates MAY participate under an explicitly declared Boolean combination; the combination is a research extension and MUST retain its component outcomes.

For comparable native distances to common landmarks $C_1,\ldots,C_m$, a candidate relation-profile distance is

$$d_{profile}(A,B)=\sqrt{\frac1m\sum_{k=1}^m(D_{AC_k}-D_{BC_k})^2}.$$

The common landmark set, coverage and context MUST be recorded. This measure is undefined for an empty landmark set. Profile similarity is weak collective evidence, not identity or equivalence. Shared ancestry of evidence MUST be tracked to avoid counting relayed copies as independent support.

## 6. Candidate CDE operator registry

| Operator | Candidate effect | Required investigation |
|---|---|---|
| MERGE | Create a qualified combined identity or structure | Identity, incompatible properties, dependency preservation |
| BRANCH | Create distinct qualified candidate structures | Separation evidence, membership and routing consequences |
| REFINE | Improve granularity, alignment or scoring structure | Reproducibility and semantic compatibility |
| REWEIGHT | Revise an explicitly versioned scoring or optimization policy | Sensitivity, protected tasks, perspective authority |
| RELINK | Revise a structural relationship | Endpoint identity, supporting and opposing evidence |
| REDEFINE | Revise a concept or CCC definition | Meaning changes, migration and affected consumers |
| ACQUIRE_EVIDENCE | Request targeted observations or counterexamples | Expected value, provenance, budget |
| PLANE_SPLIT | Preserve distinct comparison or computational planes | Context incompatibility, routing and cross-plane contracts |
| DIMENSION_EXPANSION | Increase computational representation capacity | Held-out distortion, resource and preservation gates |
| REENCODE | Revise computational representation or index | Native immutability, distortion and search validation |

The registry is extensible. Each operator MUST declare its target plane, preconditions, read/write sets, expected effect, validation gates, dependency impact and compensation or rollback plan. REWEIGHT MUST distinguish native scoring changes from computational optimization weights. ACQUIRE_EVIDENCE creates an investigation request; returned evidence is not automatically qualified. Native MERGE MUST preserve old identity references and an explicit migration map. BRANCH MUST preserve ambiguous membership rather than force assignment.

## 7. Candidate data contract

The following YAML is an illustrative interface fixture, not an existing runtime record. Reference names are proposed adapters to the authoritative UTN, CCC, Subject-SOS and CDE contracts; they do not redefine those contracts.

```yaml
residual_case:
  id: rc-001
  revision: 1
  context_ref: context-01@3
  native_snapshot_ref: native-01@8
  encoding_ref: encoding-01@4
  residuals:
    - observation_ref: obs-ab@2
      native_distance: 0.8
      encoded_distance: 0.3
      signed_residual: 0.5
      units: normalized_distance
      pre_fold_ref: structure-ab@2
      evidence_refs: [ev-01@1]
  localization:
    object_refs: [utn-A, utn-B]
    pattern: isolated_edge
    source_hypotheses: [encoding_capacity, identity_granularity]
    unresolved: [independent_identity_evidence]
  state: INVESTIGATING
candidate_delta:
  id: delta-001
  case_ref: rc-001@1
  operator: DIMENSION_EXPANSION
  target_plane: computational
  base_revision: encoding-01@4
  read_set: [native-01@8, context-01@3]
  write_set: [encoding_candidate, index_candidate]
  supporting_evidence_refs: []
  opposing_evidence_refs: []
  validation_plan_ref: validation-plan-01@1
  preservation_policy_ref: preservation-01@1
  rollback_snapshot_ref: encoding-01@4
  status: PROPOSED
  commit_authorization: null
```

Empty evidence lists indicate unfinished investigation, not successful validation. The native snapshot MUST remain unchanged by this candidate. Implementations MUST validate reference existence, revision compatibility, finite numerical values, residual arithmetic and operator permissions.

## 8. Lifecycle and CDE transaction

A residual case progresses through DETECTED, LOCALIZED, INVESTIGATING, and RESOLVED or DEFERRED. A candidate Delta has an independent lifecycle: PROPOSED, SANDBOXED, EVALUATED, QUALIFIED, COMMITTED, or REJECTED/DEFERRED. A committed Delta MAY become ROLLED_BACK. Case resolution does not require a structural commit; a justified encoding limitation may close an investigation while preserving its residual.

Qualification MUST be scoped to the tested context, snapshot and task. Commit requires separate authorization, current base revisions, successful gates and an auditable transaction. Stale proposals MUST be re-evaluated. Multiple candidate Deltas MAY compete against the same base snapshot; their effects MUST NOT be assumed composable. Concurrent writes require conflict detection. Atomic publication SHOULD include dependent index and certificate invalidation or explicit suspension of affected services.

## 9. Validation and preservation gates

A proposed Delta MUST be evaluated against a frozen baseline and predeclared criteria. Required gates, as applicable, include native evidence validity, structural invariants, critical relationship preservation, held-out distortion, native localization recall, task quality, resource budget and provenance completeness.

For protected loss metrics $L_k$ (smaller is better), require

$$L_k(S')-L_k(S)\leq\delta_k\quad\forall k\in K_{protected}.$$

The tolerance $\delta_k$ MUST be declared before evaluation. Hard structural invariants have no discretionary tolerance. A decrease in mean distortion MUST NOT compensate for failure of a hard gate. Candidate generation and validation SHOULD use independent evidence or held-out tasks where feasible; dependence MUST be disclosed. If a necessary metric cannot be assessed, qualification is deferred rather than inferred.

An accepted change SHOULD report its gain, cost, remaining residuals and affected consumers. Negative results MUST be retained for method learning. Validation thresholds are task-specific, not universal constants.

## 10. Rollback and dependency governance

CDE MUST retain the base snapshot, applied Delta, validation record and dependency graph. Rollback MUST restore or reconstruct a consistent operational state, including compatible encoding, index and certificate versions. Historical observations and audit records MUST remain accessible. External irreversible effects require a separate compensation policy and MUST NOT be described as automatically reversible.

Distinguish native structural rollback, computational rollback and perspective rollback. A rollback in one plane triggers dependency analysis in the others, not indiscriminate deletion of all later changes. Later independent Deltas MAY be replayed after revalidation. Stale artifacts MUST NOT be used for certified exclusion under SPEC-004.

## 11. Operations and failure semantics

Proposed operations: `detect_residuals`, `localize_field`, `investigate_case`, `propose_delta`, `evaluate_delta`, `qualify_delta`, `commit_delta`, `rollback_delta`, `resolve_case`, `defer_case`.

Query and investigation operations MUST NOT silently mutate native authority. Proposal and commit privileges follow SPEC-003. Suggested failure codes are `CONTEXT_MISMATCH`, `MISSING_OBSERVATION`, `STALE_BASE`, `UNQUALIFIED_EVIDENCE`, `PRESERVATION_GATE_FAILED`, `UNAUTHORIZED_COMMIT`, `DEPENDENCY_CONFLICT`, `BUDGET_EXHAUSTED`, and `ROLLBACK_INCOMPLETE`. Failures MUST return explicit leftovers and MUST NOT be interpreted as successful qualification.

## 12. Reference control algorithm

```text
for residual_case in detect_residuals(pinned_snapshot, policy):
    scope = localize_field(residual_case)
    hypotheses = investigate_both_directions(scope, budget)
    candidates = propose_operators(hypotheses)
    for delta in candidates:
        sandbox = apply_to_isolated_snapshot(delta)
        report = evaluate(sandbox, frozen_baseline, gates)
        record(report, including_failures_and_leftovers)
    qualified = select_candidates_passing_all_required_gates()
    if qualified and explicit_commit_authorization:
        recheck_base_and_dependencies()
        publish_atomically(selected_delta)
        monitor_and_rollback_if_required()
    else:
        preserve_case_and_unresolved_alternatives()
```

Selection MAY use validated gain per lifecycle cost, subject to hard gates. The controller MUST permit a no-change outcome. Repeated calls SHOULD be deduplicated by case, revision and operator signature. Termination requires a budget, stopping condition or explicit deferral; an unresolved residual MUST NOT force an infinite loop.

## 13. Analytical fixtures

**Fixture A — representation limitation.** Native distances for A–B, B–C and A–C are 1, 1 and 3. The triangle inequality implies a maximum absolute Euclidean error of at least 1/3, attained by coordinates 0, 4/3 and 8/3. Adding dimensions cannot remove this lower bound. A native rewrite solely to reduce the error MUST be rejected. The correct investigation considers nonmetric native semantics, folding and alternative representation.

**Fixture B — collective evidence.** A and B have native distances 0.2 and 0.3 to landmark C, and 0.8 and 0.7 to landmark D. Their profile distance is 0.1. If their direct native distance is 0.9 and encoded distance 0.2, the signed residual is +0.7. The combination triggers identity and representation investigations, not automatic merge. A verified incompatible defining property can defeat the merge proposal despite profile similarity.

**Fixture C — preservation.** A candidate reduces held-out mean absolute distortion from 0.20 to 0.12 but reduces protected recall from 0.98 to 0.93. With maximum allowed recall loss 0.02, the candidate fails the gate because the loss is 0.05. A better average map is insufficient authorization.

## 14. Bottom-up conformance tests

These are proposed acceptance tests, not executed results.

| ID | Input or action | Expected result |
|---|---|---|
| CT-01 | Native 0.8, encoded 0.3 | Signed residual +0.5 within numerical tolerance |
| CT-02 | Native 0.2, encoded 0.7 | Signed residual -0.5 |
| CT-03 | Missing native observation | Acquisition opportunity; no measured residual |
| CT-04 | Incompatible perspective revisions | Reject scalar residual comparison |
| CT-05 | Node with no observed incident edges | Undefined summary and explicit zero support |
| CT-06 | Display-only distortion | No native mutation authorization |
| CT-07 | Fixture A with dimension expansion | Lower bound remains; no exact Euclidean fit |
| CT-08 | Fixture B with incompatible identity evidence | Merge not qualified |
| CT-09 | Copied evidence from two BUs | Shared provenance; no independent double count |
| CT-10 | Candidate without opposing investigation | Native qualification deferred |
| CT-11 | Fixture C | Preservation gate fails |
| CT-12 | Computational re-encoding | Native snapshot unchanged |
| CT-13 | Stale base revision | Commit rejected pending revalidation |
| CT-14 | Qualified Delta without commit authority | No publication |
| CT-15 | Conflicting concurrent write sets | Conflict detected; no silent overwrite |
| CT-16 | Rollback of published encoding | Compatible snapshot/index restored or service suspended |
| CT-17 | Budget exhausted during investigation | Explicit deferred case and leftovers |
| CT-18 | All candidates fail | No-change outcome; negative results archived |

## 15. Implementation boundary and relay

The initial MVP SHOULD use a small controlled distance matrix, a residual graph, manually fixed perspectives, a deterministic operator registry and immutable snapshots. Automated source diagnosis, learned operator selection, cross-BU evidence acquisition and recursive perspective evolution are later research stages. A learned controller MUST remain subordinate to qualification and commit gates.

See [SPEC-006](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), [SPEC-010](SPEC-010-Incremental-Encoding-and-Preservation-Gates.md), [EX-003](../examples/EX-003-UTN-Merge-and-Branch-Investigation-Lab.md), and [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md). These are planned repository-relative references. Formal compatibility with existing SI specifications, runtime implementation and conformance execution remain open.

**Detect the residual. Localize its source. Investigate both directions. Validate the Delta. Preserve the unresolved.**
