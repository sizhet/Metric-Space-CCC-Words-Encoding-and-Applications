# SPEC-003 — Evidence-Linked Graph Operations

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed specification; open conformance and runtime validation  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification defines a graph-oriented calling interface over native UTN–CCC observations, Euclidean encoding artifacts, and display projections. It operationalizes the architecture proposed in [MSCWEA-005](../papers/MSCWEA-005-Visualization-and-Evidence-Linked-Graph-Operations.md).

The interface SHALL support discovery, evidence resolution, structural investigation and reversible evolution proposals without confusing visual proximity with native structural equivalence. MUST and SHALL denote requirements of this proposed contract, not claims of existing implementation conformance. SHOULD denotes a recommended default; MAY denotes an optional capability.

SPEC-001 governs native observations; SPEC-002 governs encoding and distortion. Their identifiers and qualified comparison contexts SHALL remain authoritative. The field names below describe a logical adapter contract rather than a replacement for existing UTN or Subject-SOS schemas.

## 2. Three graph planes

| Plane | Contents | Authority |
|---|---|---|
| Native Structural Graph | UTN objects, CCC observations, alignments, evidence, closures | Qualified native structural records |
| Computational Graph | Encoded points, derived distances, search indexes, residuals | Versioned encoding artifacts |
| Display Graph | Projected points, visual edges, labels, filters, selections | Presentation only |

The three planes MAY have different dimensions, edge sets and update frequencies. A display point SHALL resolve to a stable native identity or an explicitly identified aggregate. Display geometry SHALL NOT silently become computational geometry. Neither computational nor display operations SHALL overwrite native observations.

![Folding, distortion and evidence drilldown](../figures/Fig-003-Folding-Distortion-and-Evidence-Drilldown.png)

*Conceptual architecture; not a runtime screenshot or empirical result.*

## 3. Graph snapshot and identity contract

Every graph query SHALL pin a coherent snapshot or explicitly report that no coherent snapshot is available. A snapshot identifies the native revision, perspective revision, encoding revision, index revision and display projection revision when applicable.

```yaml
graph_snapshot:
  id: gs-001
  native_revision: native-r7
  comparison_context_ref: context-01
  perspective_ref: perspective-01@v2
  encoding_ref: encoding-01@v4
  index_ref: index-01@v4
  display_projection_ref: projection-01@v1
  nodes:
    - node_id: n-A
      kind: native_object
      utn_ref: utn:A
      computational_point_ref: point-A@v4
      display_point: [0.0, 0.0]
    - node_id: n-B
      kind: native_object
      utn_ref: utn:B
      computational_point_ref: point-B@v4
      display_point: [0.2, 0.0]
  edges:
    - edge_id: e-AB
      source: n-A
      target: n-B
      kind: native_observation
      directionality: symmetric
      observation_ref: obs-AB@v3
    - edge_id: e-AB-derived
      source: n-A
      target: n-B
      kind: encoded_distance
      encoding_ref: encoding-01@v4
      residual_ref: residual-AB@v4
```

This is an illustrative logical fixture. Implementations SHALL resolve the references through SPEC-001 and SPEC-002 adapters rather than assume that these example identifiers exist. Labels, array positions and coordinates are not identities. Parallel edges with different CCC definitions, directions or perspectives SHALL remain distinguishable.

## 4. Node and edge semantics

Supported node kinds SHOULD include native object, closure, aggregate, BU and unresolved candidate. Aggregates SHALL identify their membership definition and revision; they SHALL NOT be mistaken for a newly qualified native object.

Edge kinds SHALL distinguish at least native observation, encoded distance, display-only adjacency, inferred candidate relation, closure membership and cross-BU bridge. Each edge SHALL expose its semantic kind, provenance and qualification state. A missing native observation SHALL remain unknown, not zero, negative evidence or an inferred native edge.

Directional CCC edges SHALL preserve source and target. Symmetric display layouts do not authorize symmetrization of native relations. A path through multiple edges does not establish transitivity, implication or causal dependence unless the corresponding native relation explicitly supports that operation.

## 5. Evidence resolution and granularity relay

For a selected pair, the resolver SHALL return the applicable native observation references, comparison context, pre-folding structure, alignment references, scoring-tree references, supporting and opposing evidence, uncertainty, provenance and explicit leftovers where available and authorized.

The drilldown path is:

```text
Display selection
  -> stable graph identity and pinned snapshot
  -> computational pair and encoding revision
  -> native observation and comparison context
  -> pre-folding structure and alignments
  -> scoring-tree nodes and evidence references
  -> explicit leftovers and unresolved questions
```

Resolution is reference traversal, not mathematical inversion of a vector. A missing or inaccessible source SHALL be reported explicitly. Evidence access controls SHALL apply at every granularity; derived summaries SHALL NOT bypass those controls. Supporting and opposing evidence SHALL be presented separately without manufacturing symmetry between their evidential strengths. Shared provenance SHALL be retained to prevent circular evidence amplification.

## 6. Operation classes and authority

| Class | Examples | Permitted effect |
|---|---|---|
| Q — Query | select, inspect, neighbors, filter, expand | Read-only graph result |
| I — Investigation | compare profiles, inspect residuals, call evidence | Investigation record; no native mutation |
| P — Proposal | propose merge, branch, refine, reweight | Candidate Delta only |
| C — Commit | apply approved Delta, rollback | Authorized versioned structural transition |

A query MAY change transient presentation state. An investigation MAY schedule an explicitly authorized evidence acquisition operation, but new evidence must enter through native ingestion and qualification. A proposal SHALL NOT be interpreted as approval. A commit SHALL require the CDE validation and authorization path specified by SPEC-005 and the applicable native governance rules.

## 7. Query operation contract

The logical request envelope SHALL include an operation identifier, snapshot reference, caller context, selected object or edge identifiers, comparison scope and requested granularity. Query results SHALL identify the snapshot actually used, completeness status, result provenance and unresolved references.

| Operation | Required input | Output |
|---|---|---|
| resolve_node | node ID | Native identity or aggregate definition |
| inspect_pair | two node IDs, CCC context | Native and derived observations, separately labeled |
| neighbors | node ID, metric plane, radius or K | Ranked candidates and coverage status |
| expand_closure | closure ID, depth limit | Members, nested closures, boundary references |
| compare_profiles | pair, qualified common landmarks | Profile differential and coverage |
| inspect_residual | pair or region, encoding revision | Signed residuals and observation coverage |
| trace_bridge | bridge ID | Endpoint contexts, evidence and qualification |

Neighborhood queries SHALL identify whether they use native distance, computational distance or display geometry. Display neighbors are exploratory only. Computational neighbors SHALL identify exact versus approximate retrieval. Native ranking SHALL use qualified native observations or explicitly report missing comparisons. Ties SHALL have a documented deterministic policy where reproducibility is required.

## 8. Distortion-aware graph operations

For an observed pair in a compatible comparison context, let

$$
D_{ij}=d_{CCC}(i,j),\qquad \widehat D_{ij}=\|x_i-x_j\|_2,
$$

$$
R_{ij}=D_{ij}-\widehat D_{ij}.
$$

Positive residual indicates compression; negative residual indicates stretching. Residual magnitude MAY prioritize investigation but SHALL NOT directly authorize merge, split or reweighting. Residuals SHALL be computed from computational coordinates, not arbitrary display projections.

A regional residual summary SHALL expose observed pair count, eligible pair count when known, coverage, maximum absolute residual and the aggregation rule. An empty observed set SHALL yield an unavailable residual summary rather than zero distortion. Cross-perspective residual comparisons require compatible definitions and scales; otherwise the result SHALL be labeled as a qualitative or rank-based differential.

Only a valid, scoped certified bound from SPEC-002 may authorize deterministic distance-based exclusion. Empirical error summaries MAY guide candidate acquisition but SHALL NOT be represented as guarantees.

## 9. Investigation and candidate evolution

Investigation records SHOULD capture the triggering selection, residual pattern, native comparison scope, alternative explanations, supporting evidence, opposing evidence, missing evidence and recommended next calls.

Candidate operators MAY include Merge, Branch, Refine, Reweight, Relink, Redefine, Acquire Evidence, Plane Split and Dimension Expansion. The last two may affect computational organization without modifying native structure. The proposed operator SHALL identify its target plane and expected impact.

```yaml
investigation:
  id: inv-AB-01
  snapshot_ref: gs-001
  trigger: high_compression_residual
  target_refs: [utn:A, utn:B]
  observation_refs: [obs-AB@v3]
  hypotheses:
    - insufficient_embedding_dimension
    - native_definition_conflict
    - incompatible_perspective
  supporting_evidence_refs: []
  opposing_evidence_refs: []
  unresolved:
    - resolve_native_alignment
  candidate_delta:
    operator: investigate_merge
    target_plane: native_structural
    state: candidate
    commit_authorized: false
```

The example is deliberately incomplete: empty evidence lists are not evidence of absence. Two-Ways CCC SHALL be applied according to the qualified native contract, including relevant counterevidence and alternative explanations. No automatic structural mutation follows from this fixture.

## 10. Closure and perspective operations

A closure expansion SHALL retain membership criteria, membership revision, boundary conditions and perspective context. Multiple memberships SHALL remain visible or explicitly summarized. Overlapping closures SHALL NOT be forced into disjoint clusters merely to simplify display.

Recursive expansion SHALL use depth and resource limits and detect repeated references. Cyclic reference structures MAY be represented, but traversal SHALL terminate and report truncated branches. Aggregate distances SHALL identify their aggregation method; a centroid distance is not a substitute for every member-to-member comparison.

Perspective switching SHALL select a qualified snapshot for the requested perspective or report unavailability. It SHALL NOT reuse incompatible native distances, coordinates or indexes. Cross-perspective inspection SHALL preserve the two contexts and distinguish meaningful structural disagreement from encoding error. Perspective lifecycle and rollback are governed by SPEC-006.

## 11. Visualization and interaction requirements

The display SHOULD distinguish native observations, derived edges, inferred candidates and unresolved relations using labels or redundant visual cues. Color alone SHOULD NOT encode essential semantics. Directional edges SHOULD show direction explicitly. Filters SHALL expose their scope and omitted counts when available; hiding an edge SHALL NOT delete it.

Dragging a node, zooming, changing layout or selecting a cluster SHALL be a presentation operation by default. A deliberate request to change computational coordinates SHALL create a candidate encoding revision. A deliberate native structural change SHALL enter the proposal and validation workflow.

Coordinate movement between versions SHALL NOT be presented as native structural evolution without checking frame alignment and native revisions. Any animation SHOULD distinguish layout movement, encoding movement and actual native change.

## 12. Commit, rollback and failure semantics

A structural commit SHALL reference an approved Delta, validation evidence, authorization, expected base revision and affected dependencies. A stale expected revision SHALL cause rejection or explicit revalidation, not silent overwrite. Native changes SHALL invalidate or requalify affected encodings, residual registries, indexes and projections according to SPEC-002.

Rollback SHALL preserve audit history and restore or reconstruct a coherent qualified state. Restoring a native revision does not automatically qualify an old index if other dependencies have changed. Partial publication SHALL NOT be advertised as a coherent operational snapshot.

| Error code | Meaning |
|---|---|
| SNAPSHOT_STALE | Requested revision is no longer valid for the operation |
| CONTEXT_MISMATCH | CCC or perspective contexts are incompatible |
| OBSERVATION_MISSING | Native comparison is unavailable |
| EVIDENCE_UNRESOLVED | Required evidence cannot be resolved |
| ACCESS_DENIED | Caller lacks required access |
| BOUND_UNQUALIFIED | Requested deterministic exclusion lacks a valid bound |
| VALIDATION_REQUIRED | Candidate Delta lacks required qualification |
| REVISION_CONFLICT | Commit base revision has changed |
| TRAVERSAL_LIMIT | Expansion stopped at a declared limit |

Read-only partial results MAY be returned with explicit completeness metadata. Mutation failures SHALL NOT leave a partially committed native revision visible as a successful transaction.

## 13. Reference workflow and numerical fixture

```text
inspect(selection, snapshot, caller):
    verify_snapshot_and_access(snapshot, caller)
    identity = resolve_selection(selection, snapshot)
    native = resolve_native_observations(identity, snapshot.context)
    derived = resolve_encoding_values(identity, snapshot.encoding)
    residual = compare_if_compatible(native, derived)
    return evidence_linked_result(native, derived, residual,
                                  missingness, provenance, snapshot)

investigate(result):
    enumerate_alternative_explanations(result)
    call_supporting_and_opposing_evidence()
    return candidate_delta_or_explicit_leftover()
```

Illustrative fixture: A, B and C have computational coordinates 0, 0.2 and 1.0 on a line. Qualified native distances are D(A,B)=0.8 and D(A,C)=1.0. D(B,C) is missing. The residual for A,B is +0.6; A,C has residual zero. B,C has computational distance 0.8 but no native residual. A radius-0.3 computational query from A returns B, excluding the query object itself. Native threshold verification at 0.3 rejects B. This is a successful candidate investigation, not a merge decision. The missing B,C observation may motivate a new evidence call. All values are synthetic and no runtime result is asserted.

## 14. Bottom-up conformance tests

| ID | Fixture or action | Required result |
|---|---|---|
| G01 | Two nodes share a label | Distinct UTN identities retained |
| G02 | Select a display point | Resolve pinned native identity |
| G03 | Drag a display point | Native and computational revisions unchanged |
| G04 | Inspect fixture A,B | Native 0.8, encoded 0.2, residual +0.6 |
| G05 | Inspect fixture B,C | Native and residual unavailable, encoded 0.8 |
| G06 | Query fixture radius 0.3 | B returned as candidate, not native match |
| G07 | Reverse directional edge | Direction preserved; no invented reverse observation |
| G08 | Drill down inaccessible evidence | Access restriction reported without leakage |
| G09 | Filter a native edge | Edge remains in native snapshot |
| G10 | Expand overlapping closures | Multiple memberships preserved |
| G11 | Expand cyclic references | Traversal terminates with explicit truncation |
| G12 | Switch incompatible perspective | No silent reuse of prior distances |
| G13 | Exclude using observed maximum only | Deterministic exclusion refused |
| G14 | Propose merge from proximity | Candidate only; native revision unchanged |
| G15 | Commit with stale base revision | Revision conflict; no partial commit |
| G16 | Roll back with incompatible index | Index requalification required |

These tests are proposed acceptance fixtures, not executed results. A conforming implementation SHALL publish test outcomes, versions, numerical tolerances, access assumptions and explicit failures. Optional operations SHALL be identified in a capability manifest; unsupported operations SHALL fail explicitly.

## 15. Implementation sequence and related contracts

The initial MVP SHOULD implement immutable snapshots, stable identities, pair inspection, evidence references, computational neighborhood queries and residual summaries using a small synthetic dataset. Closure traversal and perspective switching may follow. Candidate Delta generation should precede any commit capability; commit support requires independently tested governance and rollback. No LLM is necessary for the first conformance stage.

Related documents:

- [SPEC-001 — UTN–CCC Distance Observation Schema](SPEC-001-UTN-CCC-Distance-Observation-Schema.md)
- [SPEC-002 — Euclidean Encoding and Distortion Contract](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md)
- [SPEC-004 — Two-Phases Localization Contract](SPEC-004-Two-Phases-Localization-Contract.md)
- [SPEC-005 — Residual Localization and CDE Operators](SPEC-005-Residual-Localization-and-CDE-Operators.md)
- [SPEC-006 — Perspective View Lifecycle and Rollback](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md)
- [EX-002 — Minimax Distortion and Evidence Drilldown Lab](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md)
- [EX-003 — UTN Merge and Branch Investigation Lab](../examples/EX-003-UTN-Merge-and-Branch-Investigation-Lab.md)

The proposed interfaces remain subject to formal UTN, Subject-SOS and cross-specification conformance review. Relative links refer to the planned release repository layout.

> Query without mutation. Resolve without fabrication. Investigate without premature commitment. Evolve through validated and reversible Deltas.
