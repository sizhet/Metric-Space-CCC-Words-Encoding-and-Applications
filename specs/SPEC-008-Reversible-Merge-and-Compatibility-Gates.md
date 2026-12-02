# SPEC-008 — Reversible Merge and Compatibility Gates

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed engineering specification; open conformance and runtime validation  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines a controlled integration protocol for independently evolving Encoding Brain Units (BUs). It operationalizes the distinction between structural alignment, computational alignment and intelligence integration developed in [MSCWEA-011](../papers/MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md).

A merge MUST be treated as a versioned candidate Delta rather than an unconditional union of objects, observations or coordinates. A successful coordinate alignment MUST NOT authorize an identity merge, a change of CCC semantics or the replacement of a qualified professional capability.

The terms MUST, MUST NOT, SHOULD and MAY express requirements of this proposed contract, not claims of existing implementation conformance. The MVP assumes two or three local BUs, immutable snapshots, manually configured perspectives and a single transaction coordinator. Distributed atomic commitment is outside the initial scope.

![Cross-BU alignment and reversible merge](../figures/Fig-009-Cross-BU-Alignment-and-Reversible-Merge.png)

*Conceptual architecture; the illustration is not evidence of runtime validation.*

## 2. Integration objects and authority

A Merge Proposal identifies source BU snapshots, intended destination, integration purpose, affected objects, requested depth, compatibility assessments, preservation requirements and a rollback plan. The destination MAY be a new composite BU rather than either original BU.

Each BU retains authority over its native observations and operational capabilities unless a separately authorized transfer explicitly changes that authority. A coordinator can propose a Delta but cannot grant itself write permission.

The following objects are distinct:

- UTN Anchor: identity or explicitly qualified correspondence.
- CCC Bridge: a cross-BU relationship with context and evidence.
- Computational Adapter: a qualified transformation between coordinate frames.
- Merge Proposal: a candidate change with an explicit read/write set.
- Merge Receipt: an immutable record of validation, authorization and publication.

The first three objects follow [SPEC-007](SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md). Their qualification is not interchangeable.

## 3. Integration depth selection

| Level | Integration mode | Minimum intended effect |
|---|---|---|
| M0 | Independent operation | No cross-BU dependency |
| M1 | Calling and echoing | Exchange capability requests and responses |
| M2 | UTN/evidence alignment | Resolve qualified correspondences and provenance |
| M3 | Sparse CCC bridging | Establish contextual cross-BU observations |
| M4 | Partial computational alignment | Enable a qualified shared computational operation |
| M5 | Joint coordination | Integrate selected capabilities while retaining local spaces |
| M6 | Full structural merge | Publish a unified structure within an explicitly declared scope |

These levels are integration options, not a mandatory maturity ladder. M5 MAY coordinate independent coordinate spaces without implementing M4. M6 does not require one universal Euclidean frame unless the proposal explicitly requests it.

Every proposal MUST declare its actual dependencies and required gates. An inapplicable gate MUST carry a justification; it cannot be silently marked passed. Failure at one depth MAY motivate a new proposal at a lower or alternative depth, but MUST NOT silently downgrade the current proposal.

## 4. Seven compatibility domains

| Gate | Required assessment | Example blocking condition |
|---|---|---|
| G1 Identity | UTN identity, type, granularity, alias semantics | Homonyms incorrectly treated as identical |
| G2 Evidence | Provenance, access rights, independence, conflict | Duplicated evidence counted as independent |
| G3 CCC | Definitions, alignment rules, scoring and folding | Same CCC name with incompatible meaning |
| G4 Perspective | Purpose, scope, Subject-SOS references and version | Contextual disagreement erased by averaging |
| G5 Metric | Units, directionality, normalization and qualification | Incompatible distances pooled as one scale |
| G6 Encoding | Frame, dimensions, anchors, transformation and error | Unqualified adapter used for cross-space distance |
| G7 Capability | Task semantics, authority, preservation and dependencies | Critical local capability lost after integration |

Each gate returns PASS, FAIL, UNKNOWN or NOT_APPLICABLE with evidence references, assessor, policy version and scope. UNKNOWN MUST block an operation that requires the corresponding gate. A qualified partial integration MAY retain unresolved conflicts explicitly if they are outside its write set and do not invalidate its declared purpose.

Existing UTN and Subject-SOS specifications remain authoritative. This document introduces no replacement role tree.

## 5. Computational alignment contract

For matched anchors with compatible semantics and equal coordinate dimension, a candidate rigid alignment MAY solve weighted orthogonal Procrustes:

$$
\min_{Q,t}\sum_{a\in A}w_a\|x_aQ+t-y_a\|^2,\qquad Q^TQ=I.
$$

Weights are nonnegative, and at least one must be positive. Translation is determined from weighted centroids. Reflection MAY be allowed only when declared by policy. Scale changes require a separate compatibility decision; they are not part of this rigid contract.

The adapter MUST record anchor identities, source and target frame versions, fitted parameters, anchor rank, fit error, held-out error where available, and the qualified application scope. Insufficient anchor rank MUST prevent a claim of uniquely determined full-frame alignment. A small training-anchor error is not a certified bound on unseen cross-BU pairs.

Incompatible dimensions or semantics require a separately specified adapter or a non-coordinate bridge. Native CCC comparisons MUST remain accessible independently of any adapter.

## 6. Joint encoding and preservation gates

A candidate joint encoding MAY minimize a normalized multi-objective loss:

$$
L(X)=\alpha L_A(X)+\beta L_B(X)+\gamma L_{AB}(X),
\qquad \alpha,\beta,\gamma\geq0.
$$

Here local losses refer to qualified observations of each BU and cross loss refers to qualified bridges. Normalization, coverage and weights MUST be declared. An improved aggregate objective is not sufficient for publication.

For each protected capability $c$ with a higher-is-better score $s_c$, require

$$
s_c^{new}\geq s_c^{base}-\tau_c.
$$

For each protected distance error metric $e_j$, require

$$
e_j^{new}\leq e_j^{base}+\eta_j.
$$

Thresholds MUST be fixed before candidate evaluation. Evaluation datasets, uncertainty handling, tie policy and minimum coverage MUST be recorded. Unknown critical outcomes block commitment. A capability without a numerical metric MAY use an explicit deterministic conformance test.

Preservation covers native evidence, critical relationships, candidate recall, task capability, access authority and operational availability. Coordinate stability is required only where downstream consumers explicitly depend on it.

## 7. Cross-encoding residuals and conflict handling

A residual between two native observations is meaningful as a numerical difference only after G1–G5 establish compatible comparison semantics. Otherwise the conflict MUST remain a typed structural discrepancy, not a fabricated scalar residual.

A candidate joint encoding may introduce local residual changes

$$
\Delta R_{ij}=R_{ij}^{new}-R_{ij}^{base},\qquad R_{ij}=D_{ij}-\widehat D_{ij}.
$$

Residual localization SHOULD identify affected objects, neighborhoods, closures, perspectives and dependencies. Candidate causes include incompatible definitions, missing bridges, weak evidence, insufficient dimensions and optimization tradeoffs. Residual magnitude alone MUST NOT authorize a native structural change.

Unresolved conflicts MAY be preserved as alternative perspectives, independent observations, explicit leftovers or a new branch. Evidence lineage MUST survive integration; repeated propagation of one evidence item does not create independent confirmation.

## 8. Proposal and transaction schema

The following YAML is an illustrative logical contract, not a machine-validated schema. Identifiers and values are synthetic.

```yaml
merge_proposal:
  id: merge-001
  version: 1
  status: PROPOSED
  sources:
    - {bu: A, snapshot: A-v3}
    - {bu: B, snapshot: B-v5}
  destination: composite-C
  requested_depth: M5
  purpose: cross-domain localization
  perspective_refs: [P-A-v1, P-B-v2]
  anchor_refs: [anchor-01]
  bridge_refs: [bridge-01]
  adapter_refs: []
  read_set: [A-v3, B-v5, bridge-01]
  write_set: [C-candidate-v1]
  gate_policy_ref: gates-v1
  gate_results: []
  preservation_policy_ref: preserve-v1
  baseline_refs: [eval-A-v3, eval-B-v5]
  validation_report_ref: null
  authorization_refs: []
  explicit_leftover_refs: []
  rollback:
    previous_manifest_ref: federation-v8
    candidate_manifest_ref: federation-v9
    dependency_plan_ref: dep-plan-01
    compensation_plan_ref: null
  idempotency_key: merge-001-v1
```

A Merge Receipt MUST additionally record the committed manifest, source versions, validation report, authorizations, transaction outcome, timestamp and dependency invalidation report. Receipts are append-only. A repeated idempotency key with a different payload MUST be rejected.

## 9. Lifecycle and commit protocol

The proposed lifecycle is:

`PROPOSED → ASSESSED → STAGED → VALIDATED → AUTHORIZED → COMMITTED`

Alternative outcomes include `REJECTED`, `DEFERRED`, `ABORTED` and, after commitment, `ROLLED_BACK`. A failed or revised proposal creates a new candidate version rather than rewriting its history.

The coordinator MUST stage changes in an isolated candidate snapshot. Validation MUST use the exact candidate version intended for publication. Commit MUST recheck source versions, authorization, required gates and preservation reports. A stale source invalidates the affected assessment until revalidated.

For the single-coordinator MVP, publish the candidate by an atomic manifest switch or equivalent transactional mechanism. Readers MUST see a consistent old or new manifest, never a partially published mixture. If the storage implementation cannot provide that guarantee, commitment MUST be refused or explicitly moved to a separately qualified protocol.

## 10. Rollback and dependency governance

Rollback restores a coherent operational configuration, not merely old coordinate files. Before commitment, the coordinator MUST identify affected native observations, perspectives, bridges, adapters, encoding artifacts, distortion certificates, indexes and dependent capabilities.

Rollback MUST preserve historical evidence and receipts. If subsequent independent Deltas depend on the merged state, the coordinator MUST assess them before restoration. It MAY replay compatible Deltas, revalidate them against the restored state, or isolate them in a branch. It MUST NOT silently discard independently qualified intelligence.

External side effects may not be reversible. A proposal with such effects requires an explicit compensation or containment plan and separate authorization; otherwise it is outside the MVP reversible-merge contract.

Rollback completion requires dependency consistency, restored protected capabilities, and a new audit receipt. A failed rollback MUST enter a suspended recovery state rather than claim success.

## 11. Control algorithm

```text
prepare_merge(proposal):
    pin_source_snapshots(proposal)
    check_read_write_authority(proposal)
    required = derive_required_gates(proposal)
    assessments = assess(required, proposal)
    if any_required_gate_not_passed(assessments):
        return defer_or_reject_with_leftovers(assessments)
    candidate = stage_isolated_delta(proposal)
    report = validate(candidate, frozen_baselines, preservation_policy)
    if not report.passed:
        return reject_and_preserve_report(candidate, report)
    return validated_candidate(candidate, report)

commit_merge(candidate, authorization):
    begin_transaction()
    recheck_versions_gates_authority_and_report(candidate, authorization)
    publish_manifest_atomically(candidate)
    record_receipt_and_dependency_updates()
    commit_transaction()

rollback_merge(receipt):
    plan = assess_current_dependencies(receipt)
    if not plan.safe: return suspend_for_recovery(plan)
    restore_or_reconstruct_consistent_manifest(plan)
    verify_preservation_and_dependencies()
    publish_rollback_receipt()
```

Exceptions before atomic publication MUST abort without modifying the active manifest. Receipt persistence and publication MUST share the transaction or an equivalent recoverable journal protocol.

## 12. API and failure semantics

| Operation | Contract |
|---|---|
| `propose_merge` | Create candidate, no operational mutation |
| `assess_compatibility` | Return scoped gate results and unresolved issues |
| `stage_merge` | Build isolated candidate |
| `validate_merge` | Return version-bound preservation report |
| `authorize_merge` | Record permitted scope and authority |
| `commit_merge` | Publish validated and authorized candidate |
| `rollback_merge` | Restore or reconstruct consistent configuration |
| `inspect_merge` | Resolve history, evidence and dependencies |

Candidate failure codes include `IDENTITY_CONFLICT`, `EVIDENCE_LINEAGE_UNKNOWN`, `CCC_INCOMPATIBLE`, `PERSPECTIVE_MISMATCH`, `METRIC_UNQUALIFIED`, `ADAPTER_UNQUALIFIED`, `PRESERVATION_FAILED`, `STALE_SNAPSHOT`, `UNAUTHORIZED_WRITE`, `IDEMPOTENCY_CONFLICT`, `DEPENDENCY_CONFLICT` and `ROLLBACK_INCOMPLETE`.

Failures MUST identify the affected gate, scope, evidence and possible recovery action. A failure code is not itself evidence that either BU is incorrect.

## 13. Analytical fixtures

**Fixture A — aggregate improvement with local degradation.** Let baseline normalized local losses be 0.10 and 0.20, with cross loss 0.80. A candidate produces 0.12, 0.35 and 0.10. With equal weights, the aggregate decreases from 1.10 to 0.57. If B's allowed degradation is 0.05, its maximum permitted loss is 0.25. The candidate MUST fail preservation despite its improved aggregate score. A bridge-only alternative may be investigated.

**Fixture B — incompatible perspectives.** Two BUs share UTN identities A and B. Their distances are 0.2 and 0.8 under distinct, non-equivalent CCC definitions. Averaging to 0.5 is not a qualified native observation. M2 identity alignment may pass while a proposed pooled metric fails G3–G5. Retaining both perspectives and using M1 or qualified M3 operations remains possible.

**Fixture C — exact anchor fit without global qualification.** Two anchors in two-dimensional spaces are (0,0) and (1,0) in both frames. Identity and reflection across the horizontal axis both fit exactly. The off-axis point (0,1) maps differently under the two transformations. If reflections are allowed, the anchors do not determine a unique orthogonal adapter. The contract MUST record this ambiguity rather than infer universal cross-space compatibility.

These fixtures are analytical examples, not measured results.

## 14. Bottom-up conformance tests

| ID | Input or scenario | Required outcome |
|---|---|---|
| CT-01 | Same label, distinct UTN identities | Block identity merge |
| CT-02 | Qualified alias correspondence | Preserve identity mapping and provenance |
| CT-03 | Repeated evidence lineage | No artificial independent confidence gain |
| CT-04 | CCC definition mismatch | Block pooled native observations |
| CT-05 | Different perspective purposes | Retain scoped alternatives |
| CT-06 | Incompatible units | Reject unqualified numerical pooling |
| CT-07 | Directed versus symmetric distance | Require explicit qualified adapter |
| CT-08 | Rank-deficient anchors | No unsupported full-frame uniqueness claim |
| CT-09 | Zero training error, poor held-out error | Restrict or reject adapter qualification |
| CT-10 | M5 coordination without shared frame | Permit if applicable gates pass |
| CT-11 | Aggregate improvement, protected loss | Reject candidate per Fixture A |
| CT-12 | Unknown critical capability result | Block commitment |
| CT-13 | Unauthorized native write | Reject without mutation |
| CT-14 | Source version changes after validation | Require reassessment |
| CT-15 | Failure during staging | Active manifest unchanged |
| CT-16 | Duplicate commit request | Idempotent outcome, no duplicate Delta |
| CT-17 | Same key, different payload | Reject conflict |
| CT-18 | Reader during publication | Observe coherent old or new manifest |
| CT-19 | Rollback with independent later Delta | Revalidate/replay or branch, no silent loss |
| CT-20 | Irreversible effect without compensation | Reject under MVP contract |
| CT-21 | Stale index or distortion certificate | Invalidate or requalify before use |
| CT-22 | Rollback dependency check fails | Suspend and report incomplete recovery |

All tests are proposed and unexecuted. The initial implementation SHOULD compare independent operation, bridge-only integration and joint integration on the same frozen task sets. Measure local preservation, cross-BU recall, validation cost, rollback cost and unresolved coverage. Include negative results and cases where independent operation is preferable.

## 15. Research boundaries and dependencies

The protocol does not establish that merging is always beneficial, that compatible anchors imply global semantic equivalence, or that all distributed effects can be undone. Compatibility assessment itself is a potential Method Learning object: anchor selection, bridge acquisition, integration depth and rollback strategy may improve through validated experience. Such learning MUST remain subject to independent evaluation.

Dependencies and follow-up:

- [SPEC-001 — UTN CCC Distance Observation Schema](SPEC-001-UTN-CCC-Distance-Observation-Schema.md)
- [SPEC-002 — Euclidean Encoding and Distortion Contract](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md)
- [SPEC-005 — Residual Localization and CDE Operators](SPEC-005-Residual-Localization-and-CDE-Operators.md)
- [SPEC-006 — Perspective View Lifecycle and Rollback](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md)
- [SPEC-007 — Encoding BU and Cross-BU Bridge Interfaces](SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md)
- [SPEC-009 — Base-Guest Distillation Protocol](SPEC-009-Base-Guest-Distillation-Protocol.md)
- [EX-007 — Cross-BU Alignment and Bridge Lab](../examples/EX-007-Cross-BU-Alignment-and-Bridge-Lab.md)
- [EX-008 — All-in-One versus Professional BU Lab](../examples/EX-008-All-in-One-versus-Professional-BU-Lab.md)
- [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md)

Formal compatibility with existing SI, UTN, Subject-SOS and CDE interfaces remains an open conformance task. The field names, gate taxonomy, state machine and transaction mechanism are candidate engineering decisions for v0.1.0.

> Align what is compatible. Bridge what is complementary. Preserve qualified intelligence. Commit only through validated and reversible Deltas.

---

*MSCWEA · Specification-First Research · Conformance Before Runtime · Explicit Leftover · Collective Learning*
