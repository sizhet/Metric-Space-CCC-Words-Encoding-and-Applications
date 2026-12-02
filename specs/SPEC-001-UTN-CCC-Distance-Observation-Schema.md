# SPEC-001 — UTN CCC Distance Observation Schema

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed normative specification; implementation and conformance validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines the minimum interoperable native observation contract for evidence-linked CCC words encoding. A distance observation is not merely a number attached to two words. It is a versioned structural object that identifies the compared entities, the comparison context, the calculation, the evidence and the unresolved information from which the number was obtained.

The contract supports Euclidean encoding, evidence drilldown, two-phases localization, residual localization, recursive closure encoding, perspective governance and cross-BU intelligence distillation. It does not prescribe a universal CCC formula, redefine UTN, replace the existing Subject-SOS organization, or require all native relations to be mathematical metrics.

The initial MVP supports finite, nonnegative, symmetric scalar observations under a fixed comparison context. The schema also reserves explicit representation for directional, contextual and non-scalar relations. Such relations are not automatically eligible for the MVP encoder.

The words MUST, MUST NOT, SHOULD and MAY express proposed conformance requirements in this document. They do not imply that an implementation has already passed them.

## 2. Architectural position

```text
UTN registry + Perspective registry + CCC definitions
                         |
          Native comparison and evidence acquisition
                         |
              Distance Observation Record
              /          |             \
      pre-fold data   folded value    evidence/leftovers
              \          |             /
               versioned observation store
                         |
                 eligibility adapter
                         |
             Euclidean Encoding (SPEC-002)
                         |
            localization / residual investigation
                         |
                 proposed native Delta
```

The observation store is the authoritative record of what was observed and how it was computed, not a guarantee that the observation is objectively correct. An encoding artifact MUST reference the observation snapshot from which it was produced. An encoded distance MUST NOT overwrite a native observation.

See [MSCWEA-002](../papers/MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md), [MSCWEA-003](../papers/MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md) and [MSCWEA-004](../papers/MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md).

## 3. Identity and comparison context

A word is a human-readable label for a UTN-resolved object. Identical labels do not establish identity; different labels do not establish difference. Each endpoint MUST carry a stable UTN identifier and a resolvable definition revision. A closure or BU MAY be an endpoint if its type and granularity are declared.

A comparison context $\kappa$ binds the following elements:

| Element | Required meaning |
|---|---|
| CCC definition | Identifier and immutable revision of the comparison contract |
| Perspective | Identifier and immutable revision of the applicable view |
| Subject-SOS | Reference to the applicable existing subject organization, when required by the CCC |
| Alignment | Rules for comparing components, including unmatched components |
| Scoring tree | Versioned calculation structure and parameter references |
| Folding | Versioned transformation into a scalar, if applicable |
| Scale | Units, range if defined, and distance orientation |
| Granularity | Comparison level and endpoint types |
| Time | Effective time or explicit timeless scope |

A change to any context element that can affect the result MUST create a distinguishable context revision. Implementations MUST NOT silently pool values across incompatible contexts.

## 4. Logical observation model

For endpoints $u_i,u_j$, define

$$O_{ij}^{\kappa,r}=(I,u_i,u_j,\kappa,Z,D,Q,E,L,P,S).$$

Here $I$ is the observation identity, $r$ is its immutable revision, $Z$ is the pre-fold structural payload, $D$ is the optional native scalar distance, $Q$ describes uncertainty and quality, $E$ references evidence, $L$ records explicit leftovers, $P$ records provenance, and $S$ is the lifecycle state.

When the CCC contract defines a scalar folding function $F_\kappa$,

$$D_{ij}^{\kappa}=F_\kappa(Z_{ij}^{\kappa}).$$

The encoder may subsequently produce $\widehat D_{ij}=\|x_i-x_j\|_2$. This is a derived computational value, not part of the authoritative native distance field. The signed encoding residual is $R_{ij}=D_{ij}-\widehat D_{ij}$ and belongs to a derived encoding evaluation record.

A scalar pre-fold distance MAY be retained when the native calculation actually defines one. A multidimensional pre-fold payload MUST NOT be falsely represented as a single original distance. A scalar folding residual is meaningful only when the pre-fold and folded values have compatible semantics and scales.

## 5. Candidate serialization contract

The following YAML is an illustrative instance, not a published JSON Schema or an executed validation result. Identifiers and numeric values are synthetic. References identify immutable revisions in an implementation-specific registry.

```yaml
schema_version: '0.1.0'
observation_id: obs:demo:001
revision: 1
supersedes: null
endpoints:
  source:
    utn_id: utn:demo:concept:A
    definition_revision: 1
    label: Concept A
    type_ref: type:demo:concept@1
  target:
    utn_id: utn:demo:concept:B
    definition_revision: 1
    label: Concept B
    type_ref: type:demo:concept@1
context:
  ccc_ref: ccc:demo:comparison@1
  perspective_ref: perspective:demo:functional@1
  subject_sos_ref: null
  alignment_rule_ref: alignment:demo:components@1
  scoring_tree_ref: tree:demo:weighted-mean@1
  folding_rule_ref: fold:demo:weighted-mean@1
  scale_ref: scale:demo:unit-interval-distance@1
  granularity: concept
  effective_time: null
  time_scope: timeless_demo
relation:
  directionality: symmetric
  metric_status: not_assessed
  value_kind: scalar_distance
  availability: observed
pre_fold:
  components:
    - {component_id: c1, value: 0.2, weight: 0.6}
    - {component_id: c2, value: 0.7, weight: 0.4}
  alignment_trace_ref: trace:demo:alignment:001@1
  scoring_trace_ref: trace:demo:score:001@1
  original_scalar: null
native_distance:
  value: 0.4
  unit: dimensionless
  orientation: smaller_means_closer
quality:
  confidence: null
  confidence_policy_ref: null
  uncertainty_interval: null
  encoding_weight: 1.0
  weight_policy_ref: policy:demo:uniform@1
  coverage: {evaluated: 2, expected: 2}
evidence:
  - evidence_ref: evidence:demo:001@1
    role: supporting
    origin_ref: origin:demo:001
  - evidence_ref: evidence:demo:002@1
    role: opposing
    origin_ref: origin:demo:002
leftovers:
  - leftover_id: left:demo:001
    kind: unresolved_context
    description: Transfer to another perspective has not been assessed.
    blocking: false
provenance:
  producer_ref: producer:demo:manual@1
  method_ref: method:demo:weighted-mean@1
  input_snapshot_ref: snapshot:demo:001
  derived_from: []
  created_at: '2026-12-02T00:00:00Z'
  synthetic: true
lifecycle:
  state: candidate
  qualification_ref: null
```

The example uses $0.6(0.2)+0.4(0.7)=0.4$. The equal encoding weight is a policy choice, not an inferred probability of correctness. The unresolved context is nonblocking for the illustrative current perspective, not for an unrestricted transfer claim.

## 6. Required fields and invariants

| Field group | Requirement |
|---|---|
| Identity and revision | MUST uniquely identify an immutable observation revision |
| Endpoints | MUST resolve to UTN identities and definition revisions |
| Context | MUST identify all calculation-relevant definitions and versions |
| Relation | MUST declare directionality, availability and value kind |
| Pre-fold | MUST preserve calculation inputs or resolvable immutable references when available; missing legacy inputs MUST be declared |
| Native distance | MUST be finite and nonnegative for scalar-distance eligibility; otherwise null or ineligible |
| Quality | MUST distinguish confidence, uncertainty, coverage and encoding weight |
| Evidence | MUST preserve roles and origins; an empty collection MUST NOT imply evidence of absence |
| Leftovers | MUST explicitly represent known unresolved information and blocking status |
| Provenance | MUST identify producer, method, input snapshot and derivation lineage |
| Lifecycle | MUST distinguish candidate, qualified and inactive records |

A missing value MUST NOT be encoded as zero. A zero distance MUST NOT automatically merge UTN identities. A distance outside its declared range MUST fail validation. NaN and infinity MUST NOT be accepted as ordinary scalar distances. An absent upper range is permitted for unbounded distance contracts.

The numeric tolerance for reproducibility checks MUST be declared by the calculation contract or test profile. It MUST NOT be silently selected after observing a failure.

## 7. Directionality, missingness and metric qualification

For a symmetric CCC contract, implementations SHOULD canonicalize endpoint order for lookup, while retaining original comparison provenance. A directional contract MUST preserve source and target order. Reverse observations are separate unless an explicit derivation rule authorizes their construction.

Availability states are `observed`, `unknown`, `not_applicable`, `withheld` and `failed`. Only `observed` records with valid scalar values may enter the ordinary MVP distance adapter. Unknown relations are absent from the optimization mask, not zero-weight claims of equality. Withheld evidence MUST remain subject to access control.

Metric qualification is a property of a relation on a declared domain, not of an isolated pair. The `metric_status` field is a referenceable assertion about that domain: `not_assessed`, `nonmetric`, `tested_on_snapshot`, or `certified_on_domain`. A tested finite snapshot MUST NOT be described as a proof for future observations. Qualification reports MUST distinguish nonnegativity, identity of indiscernibles, symmetry and triangle inequality. Euclidean realizability requires additional conditions and is not implied by metric qualification.

For a directional pair with distances 0.2 and 0.8, any single symmetric scalar approximation has maximum absolute error at least 0.3. An adapter MAY construct a declared symmetric surrogate, but MUST retain both original observations and the transformation provenance. It MUST NOT claim to preserve directionality.

## 8. Evidence, uncertainty and explicit leftovers

Evidence roles MAY include `supporting`, `opposing`, `contextual`, and `unresolved`. Roles are relative to a specified comparison claim. An evidence item can support one claim and oppose another. Evidence references SHOULD identify the claim or component to which the role applies.

Confidence measures epistemic qualification under a named policy. Encoding weight determines the influence of an observation on a computational objective. Uncertainty intervals describe a range under a declared interpretation. These three quantities MUST NOT be conflated. A confidence value is not a calibrated probability unless calibration has been established. Missing confidence is null, not zero or one.

Evidence origins MUST be preserved across Relay and distillation. Repeated copies of one source MUST NOT be counted as independent evidence merely because they arrived through different BUs. Distinct origins are not automatically statistically independent either.

Leftovers SHOULD identify unmatched components, contradictory evidence, unavailable observations, context mismatches, uncertain identity resolution, unassessed transfer conditions and information lost during folding. A blocking leftover prevents the affected qualification or adapter operation. Nonblocking leftovers remain visible and queryable. The absence of a recorded leftover does not establish completeness.

## 9. Observation keys, revisions and conflicts

The logical comparison key consists of endpoint identities, endpoint definition revisions, context revision and directionality. Multiple observations MAY share this key when produced by different sources or methods. A logical key is not a unique observation identifier.

Corrections MUST create a new immutable revision with a `supersedes` reference. Independent competing observations MUST NOT be overwritten by a last-write-wins rule. Aggregation, if required, MUST create a new derived observation with references to the inputs, aggregation policy and unresolved disagreement.

An implementation SHOULD use deterministic canonical serialization and content hashes for integrity verification. Hashes establish content identity, not truth. A snapshot manifest MUST identify exact observation revisions and registry dependencies; an encoding job MUST NOT resolve mutable latest-version aliases midway through execution.

## 10. Lifecycle and qualification

```text
candidate -> experimental -> qualified -> operational
    |             |              |            |
    +-------------+--------------+------------+--> suspended
                                                   |
                                                   v
                                                archived
```

This is a proposed observation lifecycle, not a replacement for the Perspective lifecycle or Subject-SOS specification. Qualification MUST identify the scope, criteria, validation evidence and responsible authority. Operational use MUST be permitted by the consumer's policy. An experimental profile MAY use candidate observations explicitly, but its outputs MUST remain experimental.

Suspension prevents new operational use within the affected scope. Historical snapshots remain resolvable. Reactivation requires an explicit qualification decision or a new revision. Rollback restores a previously permitted snapshot and triggers dependency review; it does not erase the intervening history.

## 11. Encoding adapter contract

The adapter receives a snapshot, comparison context, eligibility policy and requested endpoint set. It returns a sparse collection of eligible pairs, distances and weights, plus an exclusion report.

```text
build_encoding_input(snapshot, context, policy):
    resolve immutable dependencies
    validate observation structure and provenance
    group by logical comparison key
    apply declared conflict-resolution policy
    for each selected observation:
        if context incompatible or blocking leftover:
            record exclusion and reason
        else if not eligible scalar relation:
            record exclusion and reason
        else:
            emit pair, native distance, weight, observation revision
    return sparse_pairs, exclusion_report, snapshot_manifest
```

The adapter MUST NOT silently symmetrize, normalize, impute, aggregate or drop observations. Any permitted transformation MUST be versioned and its input references preserved. A zero encoding weight MUST be distinguishable from a missing observation and from an observation excluded by policy.

The output is consumed by [SPEC-002](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md). Evidence resolution is governed by [SPEC-003](SPEC-003-Evidence-Linked-Graph-Operations.md). Derived residuals and proposed native changes are governed by [SPEC-005](SPEC-005-Residual-Localization-and-CDE-Operators.md).

## 12. Minimal operations and failure semantics

| Operation | Expected result |
|---|---|
| `register_observation` | New immutable candidate revision or structured rejection |
| `resolve_observation` | Exact revision and authorized dependencies |
| `query_pair` | Matching observations with context and direction preserved |
| `recompute_observation` | Reproduced value and trace, or explicit failure |
| `propose_revision` | Candidate Delta with dependency impact |
| `qualify_observation` | Scope-bound decision and validation reference |
| `create_snapshot` | Immutable manifest and integrity identifier |
| `build_encoding_input` | Sparse eligible pairs and exclusion report |

Suggested error codes: `UNRESOLVED_UTN`, `CONTEXT_MISMATCH`, `INVALID_DISTANCE`, `MISSING_TRACE`, `CONFLICT_UNRESOLVED`, `BLOCKING_LEFTOVER`, `INELIGIBLE_DIRECTIONAL`, `ACCESS_DENIED`, `REVISION_CONFLICT`, `RECOMPUTATION_MISMATCH`.

Errors MUST NOT be converted into numeric distances. An access-denied trace MUST NOT leak restricted evidence through error details. Failed or partial recomputation MUST NOT silently replace the last qualified observation.

## 13. Bottom-up conformance test matrix

All tests below are proposed, not executed. The initial profile uses synthetic observations and a deterministic weighted-mean CCC calculation.

| Test | Fixture | Required outcome |
|---|---|---|
| T01 Identity | Same label, different UTNs | Remain distinct |
| T02 Symmetry | Reversed endpoints under symmetric context | Same lookup key; provenance retained |
| T03 Direction | A→B 0.2; B→A 0.8 | Distinct observations; ordinary symmetric adapter rejects |
| T04 Missingness | Unknown A–C versus observed zero B–C | Unknown omitted; zero retained |
| T05 Folding | Components 0.2, 0.7 with weights 0.6, 0.4 | Recompute 0.4 within declared tolerance |
| T06 Context | Same pair under two perspectives | No implicit pooling |
| T07 Conflict | Two incompatible observed values | Preserve both; require explicit resolution |
| T08 Evidence | Same origin relayed by two BUs | No automatic independent-evidence increment |
| T09 Leftover | Blocking unresolved alignment | Exclude from affected qualification |
| T10 Revision | Correct an operational observation | New revision; old snapshot reproducible |
| T11 Invalid numeric | Negative, NaN or out-of-range value | Reject scalar eligibility |
| T12 Access | Restricted evidence reference | Enforce access; report limitation |
| T13 Derived data | Encoder attempts to write native distance | Reject unauthorized replacement |
| T14 Metric claim | Triangle distances 1, 1, 3 | Do not qualify as metric on fixture |

Conformance reports SHOULD publish fixture versions, expected and actual outcomes, tolerances, failure reasons and implementation revision. Passing these tests is necessary for the proposed MVP profile, not sufficient to establish scientific validity or production readiness.

## 14. Implementation sequence and open residuals

Start with a local registry, immutable observation records, deterministic calculation traces, sparse pair export and a small synthetic dataset. JSON or YAML serialization is sufficient for the first lab. A graph database, distributed registry, LLM runtime and automatic perspective evolution are not prerequisites.

The next implementation stage should add schema validation, snapshot manifests, evidence access policies, conflict resolution and dependency-aware revision handling. Later stages can explore directional adapters, recursive closure observations, cross-BU registry interoperability and active evidence acquisition.

Open residuals include the exact mapping to existing UTN and Subject-SOS registry formats, confidence calibration, scale compatibility across perspectives, distributed identity resolution, evidence retention policies, and the appropriate qualification authority for each domain. These require explicit conformance review rather than invented universal defaults.

Related labs: [EX-001](../examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md), [EX-002](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md). Related governance: [SPEC-006](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), [SPEC-007](SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md), [SPEC-009](SPEC-009-Base-Guest-Distillation-Protocol.md).

## 15. Closing contract

The essential interface is not simply `word_pair -> distance`. It is `qualified comparison context + UTN pair + native observation + evidence + explicit leftovers + immutable provenance -> eligible computational input`.

**Encode the distance. Preserve the comparison. Resolve the evidence. Govern the revision.**

The native observation remains inspectable even when the computational representation changes. This separation is the foundation for evidence-linked encoding and reversible structural intelligence evolution.

---
MSCWEA v0.1.0 — Specification-first research · Proposed contract · Open validation.
