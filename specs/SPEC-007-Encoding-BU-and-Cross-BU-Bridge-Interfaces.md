# SPEC-007 — Encoding BU and Cross-BU Bridge Interfaces

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed specification; open conformance and runtime validation  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification defines the minimum interfaces through which independently governed Encoding Brain Units (BUs) publish capabilities, receive calls, exchange structural observations, and establish sparse cross-BU bridges. It operationalizes [MSCWEA-010](../papers/MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md) and prepares the integration mechanisms of [MSCWEA-011](../papers/MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md).

The objective is interoperability without mandatory representational unification. A BU may retain its own native CCC definitions, qualified perspectives, coordinate frames, indexes, evidence policies, and evolution schedule. Shared identity does not imply shared comparison semantics.

Within this proposed contract, MUST denotes a required conformance condition, SHOULD a recommended default, and MAY an optional capability. These requirements are not claims of existing implementation or compatibility with every upstream SI specification. Existing UTN and Subject-SOS contracts retain their authority; the fields below are adapter-level proposals.

![Federated professional encoding BU ecology](../figures/Fig-008-All-in-One-versus-Professional-BU-Ecology.png)

*Conceptual architecture: local intelligence autonomy with selective global coordination; not an empirical performance result.*

## 2. Encoding BU abstraction

A versioned Encoding BU snapshot is represented by

$$B^{(v)}=(I,U,P,N,E,J,K,G),$$

where $I$ is BU identity, $U$ the UTN identity scope, $P$ the perspective registry, $N$ the native observation store or authorized resolver, $E$ the encoding artifacts, $J$ the search indexes, $K$ the capability declarations, and $G$ the governance and dependency references.

A BU MUST expose stable identity independently of its current coordinates. It MUST identify the exact snapshot supporting a response. It MAY delegate native verification to an authorized service, but MUST identify that authority and distinguish verified from unresolved results.

An encoding-only BU MUST NOT claim native verification merely because it returns a numerical distance. A BU can participate without exporting coordinates or private evidence, provided its declared capabilities and response restrictions accurately describe what it can deliver.

## 3. Capability declaration and discovery

The registry MUST support discovery by task, comparison context, UTN scope, perspective, granularity, and operation class. A capability declaration is a scoped claim, not proof of task competence.

```yaml
bu_id: bu:materials
snapshot_id: bu:materials@7
schema_version: mscwea-bu/0.1
status: OPERATIONAL
subject_sos_ref: sos:materials@3
utn_scope_ref: scope:materials@2
perspectives:
  - perspective_ref: perspective:thermal@4
    qualification_ref: qualification:thermal@2
native_resolver_ref: resolver:materials@7
encodings:
  - encoding_ref: encoding:thermal@6
    frame_ref: frame:thermal@6
    dimension: 16
    purpose: COMPUTATIONAL
    index_ref: index:thermal@6
capabilities:
  - operation: LOCALIZE
    context_ref: context:thermal-distance@2
    result_qualification: HEURISTIC_PARTIAL
  - operation: VERIFY_NATIVE
    context_ref: context:thermal-distance@2
    qualification_ref: qualification:native@3
  - operation: RESOLVE_EVIDENCE
    access_policy_ref: policy:evidence@2
resource_policy_ref: policy:budget@1
governance_ref: governance:materials@3
```

All identifiers are synthetic. Capability discovery MUST distinguish unsupported operations from temporarily unavailable operations. A coordinator SHOULD retain multiple candidate BUs when qualification, cost, or coverage is uncertain. It MUST NOT infer that an unregistered capability is absent from the underlying intelligence.

## 4. Identity anchors and compatibility

A UTN anchor links local object references to a qualified common identity or explicitly scoped correspondence. It is not automatically a distance observation.

```yaml
anchor_id: anchor:017
version: 2
left: {bu_snapshot: 'bu:A@3', object_ref: 'utn:A:017@1'}
right: {bu_snapshot: 'bu:B@5', object_ref: 'utn:B:044@2'}
relation: SAME_IDENTITY
scope_ref: scope:shared-objects@1
evidence_refs: ['evidence:identity@2']
qualification_ref: qualification:anchor017@2
status: QUALIFIED
```

Allowed correspondence categories SHOULD include SAME_IDENTITY, SCOPED_EQUIVALENCE, RELATED, DISPUTED, and UNKNOWN. Only qualified identity mappings MAY support identity deduplication. Scoped equivalence MUST NOT be promoted to global identity. Related or disputed anchors MAY trigger investigation but MUST NOT authorize coordinate alignment or object merge by themselves.

Before numerical comparison, the caller MUST establish compatibility of CCC definitions, perspective, directionality, scale, folding, granularity, and relevant versions. The outcome is COMPATIBLE, TRANSFORMABLE, INCOMPATIBLE, or UNRESOLVED. TRANSFORMABLE requires an explicit qualified transformation and its applicable error contract. Coordinate-frame compatibility is a separate assessment.

## 5. Cross-BU CCC Bridge contract

A bridge is a versioned structural relationship between objects or closures governed by different BUs. Its purpose is selective connectivity, not the forced construction of a complete global distance matrix.

```yaml
bridge_id: bridge:AB:001
version: 1
source: {bu_snapshot: 'bu:A@3', object_ref: 'utn:A:017@1'}
target: {bu_snapshot: 'bu:B@5', object_ref: 'utn:B:052@1'}
context_ref: context:shared-function@1
perspective_ref: perspective:functional@2
relation_kind: NATIVE_CCC_OBSERVATION
directionality: DIRECTED
observation_ref: observation:AB:001@1
compatibility_ref: compatibility:AB@1
support_refs: ['evidence:AB:s1@1']
opposition_refs: []
leftover_refs: ['leftover:AB:coverage@1']
provenance_ref: provenance:AB@1
qualification_ref: qualification:AB:001@1
status: QUALIFIED
```

Native observations MUST conform to [SPEC-001](SPEC-001-UTN-CCC-Distance-Observation-Schema.md). Derived estimates MUST be labeled as derived, and unresolved bridges MUST NOT be represented as zero distance. A bridge may be directed, contextual, qualitative, or numerical. A reverse bridge requires its own evidence unless symmetry has been qualified.

An anchor answers which objects correspond; a bridge answers how objects relate under a declared comparison. Neither alone authorizes structural integration.

## 6. Calling and Echoing interface

Cross-BU Calling follows a request-response contract inspired by selective organizational search. A caller MAY ask for candidates, native verification, evidence, bridge proposals, or method proposals. Each request MUST declare scope, budget, and expected response type.

```yaml
call_id: call:1001
caller_snapshot: bu:A@3
operation: LOCALIZE
query_ref: utn:A:017@1
context_ref: context:shared-function@1
perspective_ref: perspective:functional@2
candidate_limit: 20
budget: {max_native_evaluations: 50, max_hops: 2}
required_qualification: HEURISTIC_PARTIAL
visited_bu_ids: ['bu:A']
```

```yaml
echo_id: echo:1001:B
call_id: call:1001
responder_snapshot: bu:B@5
status: PARTIAL
qualification: HEURISTIC_PARTIAL
candidate_refs: ['utn:B:052@1']
bridge_refs: ['bridge:AB:001@1']
coverage_ref: coverage:1001:B@1
leftover_refs: ['leftover:1001:unsearched@1']
provenance_ref: provenance:1001:B@1
resource_usage: {native_evaluations: 12}
```

Echoes MUST distinguish native verified results, computational candidates, proposals, and unavailable evidence. A timeout, denied access, empty response, or exhausted budget MUST NOT be interpreted as evidence of nonexistence. Forwarded calls MUST preserve origin, correlation ID, remaining budget, and visited path. Cycles MUST be bounded; duplicate responses MUST be deduplicated by provenance rather than by numerical agreement.

## 7. Coordinate autonomy and computational adapters

A vector is meaningful only in its declared coordinate frame. Direct subtraction between vectors from different frames is prohibited unless a qualified adapter explicitly establishes the operation.

For a qualified same-dimensional rigid alignment, an adapter MAY use

$$T(x)=Rx+t,\qquad R^TR=I.$$

Such a transformation preserves within-frame Euclidean distances but does not establish semantic equivalence or cross-BU native CCC accuracy. Alignment residuals MUST be recorded separately from native-to-encoding residuals. Different dimensions, scale conventions, or incompatible perspectives require an alternative adapter or native bridge; they MUST NOT be silently normalized into apparent agreement.

An adapter MUST identify source and target frames, anchor set, transformation version, qualification scope, and residual evidence. A held-out anchor evaluation SHOULD accompany fitted-anchor evaluation. A fitted maximum error is not a certified bound on unobserved pairs.

## 8. Federated localization and response aggregation

A coordinator MAY perform Phase 0 perspective and BU selection, Phase 1 distributed computational localization, and Phase 2 native verification under [SPEC-004](SPEC-004-Two-Phases-Localization-Contract.md).

```text
resolve task and comparison context
select candidate BUs and record unselected scope
for each selected BU within budget:
    issue scoped call and collect versioned echo
    validate response context and provenance
    retain unresolved or incompatible responses separately
resolve qualified identity anchors
aggregate candidates without merging incompatible scores
request native verification for eligible candidates
return verified results, coverage, costs, and explicit leftovers
```

Scores from incompatible contexts MUST remain separate. Rank fusion MAY be used as a heuristic candidate-ordering mechanism, but MUST NOT be represented as a native CCC ranking. Deterministic completeness requires qualified coverage of the declared search universe, including excluded BUs and candidates. A complete local result does not imply complete federated coverage.

## 9. Bridge acquisition and active learning

Bridge acquisition MAY be triggered by unresolved calls, cross-BU residuals, missing anchors, repeated task failures, or potential complementary capabilities. The coordinator SHOULD prioritize requests by expected task value, uncertainty reduction, acquisition cost, and preservation risk.

A proposed bridge MUST undergo context qualification, evidence resolution, Two-Ways CCC investigation where applicable, and independent validation before operational use. The absence of a bridge is an explicit leftover, not proof that the two BUs are unrelated.

Bridge selection and BU calling policies MAY become Method Learning objects. Their performance MUST be assessed against independent task outcomes, including missed relevant BUs and negative transfer. Repeated successful calls do not by themselves establish universal applicability.

## 10. Lifecycle and dependency governance

BU snapshots, anchors, bridges, adapters, and capabilities MUST have independently versioned lifecycles. A proposed common lifecycle is CANDIDATE → EXPERIMENTAL → QUALIFIED → OPERATIONAL, with SUSPENDED and ARCHIVED states. Qualification MUST declare scope; operational publication additionally requires authorization.

A change to a source object, perspective, CCC definition, folding rule, or frame MUST trigger dependency assessment. A frame-only change need not invalidate a native bridge whose dependencies remain valid, but it MUST invalidate affected computational adapters until requalified. An identity change MAY invalidate both native and computational links.

Historical snapshots MUST remain resolvable subject to retention and access policy. Rollback MUST restore a coherent dependency set or explicitly suspend unresolved dependent artifacts. It MUST NOT silently revert independently validated changes in another BU.

## 11. Integration and mutation boundary

This specification authorizes communication and qualified bridge publication, not arbitrary remote mutation. Graph operation permissions from [SPEC-003](SPEC-003-Evidence-Linked-Graph-Operations.md) apply to cross-BU requests.

A Guest MAY propose a Delta; the Base retains commit authority for its own governed structure. A shared bridge publication requires authorization under the applicable bridge governance policy. A cross-BU commit MUST identify affected authorities and use a transaction or compensating-action protocol with explicit partial-failure semantics.

Full structural merge, joint encoding, and reversible integration gates are deferred to [SPEC-008](SPEC-008-Reversible-Merge-and-Compatibility-Gates.md). Base–Guest assimilation is governed by [SPEC-009](SPEC-009-Base-Guest-Distillation-Protocol.md). No communication success automatically grants either permission.

## 12. Operations and failure semantics

| Operation | Required result |
|---|---|
| discover_bu | Scoped capability declarations and discovery coverage |
| resolve_snapshot | Immutable snapshot or explicit unavailable status |
| qualify_anchor | Correspondence assessment with evidence |
| assess_compatibility | Semantic and computational compatibility separately |
| propose_bridge | Candidate bridge, not operational relationship |
| qualify_bridge | Scoped validation record |
| call_bu | Correlated echo or explicit failure |
| resolve_evidence | Authorized evidence or explicit access/missing status |
| suspend_bridge | Versioned status change and dependency assessment |

Suggested failure codes: `CONTEXT_MISMATCH`, `FRAME_MISMATCH`, `STALE_SNAPSHOT`, `UNQUALIFIED_ANCHOR`, `UNQUALIFIED_BRIDGE`, `EVIDENCE_UNAVAILABLE`, `ACCESS_DENIED`, `BUDGET_EXHAUSTED`, `CALL_CYCLE`, `UNSUPPORTED_OPERATION`, `PARTIAL_COMMIT`.

Retries MUST be bounded. Mutating requests MUST carry idempotency keys and expected versions. A failure MUST preserve diagnostic information without disclosing restricted evidence. Responses MUST distinguish retryable failures from semantic incompatibility.

## 13. Analytical fixtures and coordination economics

**Fixture A — identity is not metric compatibility.** Suppose two BUs share qualified identities $u,v$. BU A reports native distance 0.2 under functional similarity, while BU B reports 0.8 under material similarity. Both are valid in their respective contexts. Averaging to 0.5 is not authorized. Expected result: shared identity accepted; numerical aggregation rejected unless a separately defined composite CCC is qualified.

**Fixture B — sparse bridge economy.** Two BUs contain 100 and 200 objects. Exhaustive cross-BU observation would require 20,000 pair evaluations for one direction and one context. A policy acquiring 300 targeted bridges evaluates 1.5% of that cross-product. This arithmetic does not establish equivalent recall, accuracy, or total cost. Discovery, validation, maintenance, and missed relationships must be measured.

A lifecycle comparison SHOULD include

$$C_{total}=C_{discovery}+C_{bridge}+C_{validation}+C_{query}+C_{maintenance}+C_{rollback}.$$

Sparse coordination is advantageous only if required task coverage and preservation gates are met at acceptable total cost. Dense integration remains a legitimate challenger.

## 14. Bottom-up conformance tests

The following tests are proposed acceptance fixtures, not executed results.

| ID | Input or condition | Expected result |
|---|---|---|
| T01 | Two snapshots of one BU | Stable BU identity, distinct snapshot IDs |
| T02 | Capability outside declared scope | Unsupported or unresolved, not qualified |
| T03 | Same label, different UTN identities | No automatic deduplication |
| T04 | Scoped equivalence anchor | No global identity promotion |
| T05 | Shared identity, incompatible CCC | Separate numerical results |
| T06 | Unknown bridge distance | Missingness preserved, never zero |
| T07 | Directed bridge A→B | No inferred B→A observation |
| T08 | Candidate bridge without validation | Not operational |
| T09 | Cross-frame vector subtraction | FRAME_MISMATCH |
| T10 | Fitted alignment error only | No certified unseen-pair bound |
| T11 | Repeated evidence via two BUs | Shared provenance counted once |
| T12 | Timeout or denied evidence | Explicit unresolved scope |
| T13 | Call path A→B→A | Cycle bounded or rejected |
| T14 | Local complete, remote unsearched | Federated completeness not asserted |
| T15 | Frame-only update | Affected adapter suspended; independent native bridge retained |
| T16 | Stale native observation dependency | Bridge requalification required |
| T17 | Guest attempts remote commit | Rejected without authority |
| T18 | Retry of same bridge publication | Idempotent outcome |
| T19 | Rollback with independent remote Delta | Remote Delta retained pending dependency assessment |
| T20 | Sparse bridges miss relevant objects | Recall loss reported; acquisition policy challenged |

MVP acceptance SHOULD use two or three manually configured BUs, fixed qualified contexts, synthetic observations, deterministic local search, and an in-process message adapter. Distributed networking, autonomous perspective generation, and learned routing are subsequent experiments, not prerequisites.

## 15. Open validation and related specifications

The main open questions concern anchor sufficiency, sparse bridge selection, distributed recall, qualification portability, cross-BU evidence independence, and the lifecycle cost of interoperability. Compare independent BUs, sparse federated coordination, and a unified encoding under matched task and resource conditions. Report negative results, including cases where federation introduces unnecessary overhead or incompatible comparisons.

Related documents: [SPEC-001](SPEC-001-UTN-CCC-Distance-Observation-Schema.md), [SPEC-002](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), [SPEC-006](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), [SPEC-008](SPEC-008-Reversible-Merge-and-Compatibility-Gates.md), [EX-007](../examples/EX-007-Cross-BU-Alignment-and-Bridge-Lab.md), and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md).

The YAML examples and interface names are proposed contracts, not a machine-validated schema or deployed API. Formal conformance with upstream UTN, Subject-SOS, and CDE specifications remains open. The fixtures are analytical demonstrations; no runtime or performance validation is claimed.

> Preserve local intelligence.  
> Declare capabilities explicitly.  
> Bridge selectively through evidence.  
> Coordinate without forcing uniformity.
