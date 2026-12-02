# MSCWEA-011 — Cross-BU Alignment, Bridging and Reversible Merge

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Specification-first research; proposed architecture and algorithms, open validation  
**License:** Apache-2.0

## Abstract

Professional Encoding Brain Units (BUs) can independently develop native CCC observations, perspectives, evidence structures and Euclidean computational representations. Their integration creates opportunities for cross-domain localization and intelligence transfer, but also introduces semantic incompatibility, coordinate ambiguity, negative transfer and loss of professional intelligence. This paper proposes a layered approach to Cross-BU Alignment, sparse CCC Bridging and Reversible Merge. Structural compatibility is distinguished from geometric alignment and operational integration. Shared UTN anchors provide candidate correspondence, not automatic equivalence. Cross-BU observations are acquired selectively and retained with their original evidence and perspective. Merge proposals are evaluated against local preservation, cross-domain utility, distortion, uncertainty and lifecycle cost. CDE governs the preparation, validation, commitment and rollback of integration deltas. The central hypothesis is that selective, reversible integration can capture useful cross-domain intelligence without requiring universal coordinate unification. The architecture is proposed rather than empirically established.

**Keywords:** Structural Intelligence, CCC, UTN, Brain Unit, Procrustes alignment, cross-domain bridging, reversible merge, CDE, preservation, residual localization.

## 1. From professional autonomy to selective integration

[MSCWEA-010](MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md) establishes three candidate organizational forms: All-in-One encoding, federated professional encoding, and hybrid coordination. This paper investigates the operations that allow the latter two to evolve without prematurely sacrificing their local intelligence.

An independently developed BU may possess a valuable local vocabulary, a well-calibrated CCC scoring procedure, a mature evidence collection, and an efficient Euclidean index. Another BU may possess complementary concepts or alternative methods. Their usefulness to each other does not imply that their respective distances have the same meaning.

Consider a materials engineering BU and a manufacturing BU. Both may recognize the UTN of a particular alloy. The first may organize alloys by mechanical properties; the second by production feasibility. Their common objects provide opportunities for coordination, but neither geometry should automatically replace the other.

The engineering problem is therefore not simply how to concatenate two datasets. It is how to discover the appropriate depth of integration, validate its benefits, and preserve the ability to reverse a harmful integration.

![Cross-BU alignment and reversible merge](../figures/Fig-009-Cross-BU-Alignment-and-Reversible-Merge.png)

*Figure 009. Proposed architecture: independent native and computational spaces, qualified anchors, evidence-linked bridges, compatibility gates, candidate integration and reversible commitment. Conceptual architecture, not a measured result.*

## 2. The BU integration object

For this paper, represent a versioned BU by

$$B_a=(U_a,O_a,P_a,F_a,E_a,I_a,G_a,V_a),$$

where $U_a$ is its UTN registry, $O_a$ its native observations and evidence references, $P_a$ its perspective registry, $F_a$ its folding contracts, $E_a$ its encodings, $I_a$ its indexes, $G_a$ its governance and dependency information, and $V_a$ its version manifest. This is an integration-facing abstraction, not a replacement for the existing Subject-SOS organization or the BU's internal specification.

For a qualified comparison context $p$, a native distance and its computational approximation are

$$D^{a,p}_{ij}=F_{a,p}(Z^{a,p}_{ij}),\qquad \widehat D^{a,p}_{ij}=\|x^{a,p}_i-x^{a,p}_j\|_2.$$

$Z$ retains pre-folding structural observations. Missing observations remain unknown. Directed or nonmetric observations may require a different representation and are not silently symmetrized.

A Cross-BU Integration Object records the source snapshots, target scope, intended task, compatibility findings, proposed operators, validation policy and dependencies. It has its own identity and lifecycle. A BU may participate in several integration objects simultaneously without surrendering its native authority.

## 3. Seven layers of integration

Integration is decomposed into layers because success at one layer does not establish compatibility at another.

| Layer | Integration object | Required question |
|---|---|---|
| L1 | UTN identity | Are the referenced entities actually the same, related or distinct? |
| L2 | Evidence | Are provenance, independence, validity and access compatible? |
| L3 | CCC definition | Do comparison operators measure compatible properties? |
| L4 | Perspective | Are purposes, scope, alignment and folding policies compatible? |
| L5 | Native metric or relational space | Can observations be compared or combined without changing their meaning? |
| L6 | Euclidean encoding | Can a transformation preserve the required computational relations? |
| L7 | Functional BU | Can capabilities cooperate under explicit authority and operational contracts? |

These layers are not a mandatory sequential pipeline. Functional cooperation may be useful with no shared coordinate system. Conversely, a geometrically successful alignment can have little operational value. Evidence can be shared while competing CCC definitions remain separate.

A compatibility result should be scoped and versioned: compatible, conditionally compatible, incompatible, or unresolved. A conditional result must state its conversion, assumptions and excluded cases. An unresolved result must not be converted into compatibility merely because a downstream optimization can produce coordinates.

## 4. UTN anchors and structural qualification

Let $A_{ab}$ be a set of proposed anchor correspondences between BU $a$ and BU $b$. Each correspondence records source UTNs, versions, identity relation, scope, evidence and qualification status. Exact identity, synonymy, specialization, analogy and functional substitution are different relations. Only qualified correspondences appropriate to the alignment task enter its anchor set.

A shared name is weak evidence. Even shared entity identity is insufficient for shared geometry: two BUs may observe the same entity under different perspectives. Anchor qualification must examine CCC semantics, units, scale, context and temporal validity. Two-Ways CCC supplies supporting and opposing investigation paths. Unresolved mappings remain visible as explicit leftovers.

Anchor selection should cover the intended domain rather than merely maximize the number of easy correspondences. A large set concentrated in one small neighborhood may provide poor information about the remaining dimensions. Hold out independent anchors or relations for validation. Record rank, conditioning, coverage and sensitivity to removal of individual anchors.

The MVP can begin with manually qualified anchors and fixed perspectives. Later versions may use LLMs to propose correspondences or MES-style calling to acquire evidence. Neither proposal mechanism is itself an authorization to merge identities.

## 5. Computational alignment and its limits

Suppose qualified anchors have coordinates $X,Y\in\mathbb R^{m\times k}$ in two spaces of the same dimension and compatible distance semantics. For positive weights $w_i$, a weighted similarity alignment is

$$\min_{s>0,Q^TQ=I,t}\sum_{i=1}^m w_i\|s x_i Q+t-y_i\|_2^2.$$

Here coordinates are row vectors. Translation is obtained from weighted centroids; orthogonal alignment can be solved using an SVD of the centered weighted cross-covariance. Scale is fixed to one when the distance units must remain unchanged. Reflections are permitted only when the application permits them; otherwise impose the appropriate orientation constraint.

An orthogonal transform preserves all within-space Euclidean distances. A similarity transform multiplies them by $s$. Neither operation repairs incompatible native semantics or changes the intrinsic geometry. A general affine or nonlinear mapping may reduce anchor error while damaging neighborhoods, so its use requires separate preservation tests.

For a full-dimensional rigid alignment, anchors must span the relevant affine space; $k+1$ affinely independent anchors are a sufficient geometric configuration in the exact compatible case. Noise, near-degeneracy and extrapolation require additional validation. Different dimensions may motivate a shared subspace or a learned mapping, but information loss must be measured and retained as an explicit residual. No full alignment should be inferred from a low anchor training error alone.

**Analytic example.** Three anchors in BU A are $(0,0),(2,0),(0,1)$. In BU B they are $(5,3),(5,5),(4,3)$. A 90-degree rotation and translation $(5,3)$ map A exactly to B. This demonstrates coordinate ambiguity, not semantic equivalence. If a fourth independently qualified anchor is predicted at $(4,5)$ but observed at $(7,5)$, its alignment error is 3 units. The discrepancy triggers investigation of correspondence, perspective, local encoding and evidence; it does not establish which BU is wrong.

## 6. Cross-BU CCC bridges

A Cross-BU CCC Bridge is an evidence-linked relation between objects or closures in different BUs. It may be useful even when no common Euclidean space exists. A proposed bridge observation has the form

$$b=\langle u_a,u_b,c,p,z,d,q,e,v\rangle,$$

where $c$ identifies the CCC contract, $p$ its perspective, $z$ the pre-folding observation, $d$ an optional folded distance, $q$ declared confidence or weight, $e$ evidence references, and $v$ source versions. Confidence and optimization weight must be distinguished in the actual contract. Direction, units, validity interval, observation status and access constraints are explicit fields.

A bridge can represent similarity, contrast, functional substitution, dependency or a method-transfer opportunity. A directed dependency is not a symmetric Euclidean distance. A bridge may instead be traversed by a typed graph operation or evaluated natively.

Bridge acquisition is selective. Candidate cross-relations may arise from UTN anchors, local neighborhoods, unresolved residuals, task demands or LLM proposals. Native comparison establishes whether a proposed relation has evidence. The original local records are preserved, and conflicting observations may coexist under distinct contexts.

For $n_a$ and $n_b$ objects, exhaustive cross-pair acquisition requires $n_an_b$ comparisons. A sparse bridge set of size $m$ reduces the number of explicitly acquired cross-observations to $m$, but discovery, validation and maintenance still incur costs. Sparsity is beneficial only when relevant cross-domain relationships are adequately recalled. Missing bridges are not evidence of absence.

## 7. Integration modes and selection

The M0–M6 modes introduced in MSCWEA-010 are operational choices, not a compulsory maturity ladder.

| Mode | Operation | Preservation strategy |
|---|---|---|
| M0 | Independent operation | No shared state required |
| M1 | Cross-BU calling | Exchange requests and responses |
| M2 | UTN and evidence alignment | Preserve local CCC contracts |
| M3 | Sparse CCC bridging | Maintain typed cross-relations |
| M4 | Partial computational alignment | Retain unaligned local subspaces |
| M5 | Joint coordination encoding | Keep local encodings authoritative for their tasks |
| M6 | Full structural merge within declared scope | Preserve source snapshots and rollback capability |

A task may use M3 for one relation family and M5 for another. M6 is justified only when the proposed merged scope has compatible native semantics and demonstrable operational benefit. Integration may retreat to a shallower mode when evidence changes.

A global coordination encoding can represent shared anchors, bridge neighborhoods or BUs as higher-granularity objects. It should not be mistaken for an exhaustive representation of the internal intelligence of every participating BU. Its role may be to select which BU to call, after which native local computation resumes.

## 8. Joint encoding and preservation objectives

When comparable distance observations have been qualified, a candidate joint encoding $X$ may minimize

$$L(X)=\alpha L_a(X)+\beta L_b(X)+\gamma L_{ab}(X),$$

where each term measures declared distortion on its own qualified observation set. Terms should be normalized to comparable scales before weighting, and the weights must be versioned. $L_{ab}$ measures cross-bridge fit; $L_a,L_b$ measure local fit. This objective is a candidate design, not a universal measure of intelligence.

Preservation is not adequately represented by a single weighted average. Introduce independent gates such as

$$\max_{(i,j)\in C_a}|\widehat D^{new}_{ij}-D^a_{ij}|\le\epsilon_a,$$

$$R^{new}_{a,K}\ge R^{base}_{a,K}-\delta_a,$$

where $C_a$ is a declared critical relation set and $R_{a,K}$ is native-target candidate recall on a fixed validation workload. Analogous gates apply to BU B. Task quality, evidence traceability, operational latency and update cost may impose further constraints. Absolute tolerances and baseline-relative tolerances should both be considered.

**Analytic incompatibility example.** Suppose the same qualified entity pair has distance 1 in one perspective and 5 in another, on an otherwise comparable numerical scale. If a joint representation insists on one distance $r$, then

$$\max(|r-1|,|r-5|)\ge 2.$$

The lower bound is attained at $r=3$. If both perspectives require error below 2, no such single-distance representation can pass both gates. The appropriate response may be separate planes or a typed bridge rather than averaging away a meaningful distinction. The example assumes the numerical scales are comparable; without that assumption even this subtraction is not meaningful.

## 9. Cross-encoding residual localization

Several residuals must be kept distinct:

- Native disagreement: differences between comparable source observations, or a structured record of incompatible definitions.
- Anchor alignment residual: coordinate mismatch after a declared transformation.
- Bridge encoding residual: native bridge distance minus its computational approximation, where such a distance exists.
- Preservation residual: change in local distortion, recall or task quality relative to a source baseline.
- Integration utility residual: expected cross-domain benefit not realized in independent tests.

A residual field can be localized by anchor, neighborhood, closure, perspective, BU and version. A concentrated mismatch near one anchor may suggest identity or evidence investigation. A broad pattern may suggest scale mismatch, incompatible perspectives, insufficient dimension or an unsuitable integration objective. These are diagnostic hypotheses, not automatic causal conclusions.

Following [MSCWEA-007](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md), residual localization may propose anchor refinement, bridge acquisition, perspective branching, local re-encoding, a shallower integration mode or abandonment of the merge. Reducing geometric residual alone cannot justify changing a correct native observation.

## 10. CDE-governed reversible merge

A merge is a proposed constrained Delta, not a destructive union of databases. The following transaction lifecycle is proposed:

1. Freeze source manifests and identify the intended integration scope.
2. Qualify identity, evidence, CCC and perspective compatibility.
3. Construct candidate bridges, transformations and derived indexes in an isolated workspace.
4. Record affected native and computational dependencies, including external consumers.
5. Run local preservation, cross-task utility, adversarial and rollback tests.
6. Accept, adapt, branch, defer or reject the candidate under declared authority.
7. Commit an immutable version manifest and activate it through a controlled pointer change.
8. Monitor residuals and trigger revalidation or rollback when required.

The Delta includes additions, replacements, deactivations and provenance links. Source evidence is not deleted merely because a merged representation is activated. A rollback can restore a prior computational view without undoing independently validated native discoveries. Structural rollback and perspective rollback require their own dependency-aware decisions.

A rollback contract must specify what can actually be reversed. External actions, exported results and downstream decisions may not be retractable. Such effects require compensation, notification or revalidation rather than a false promise of perfect reversibility. Concurrent changes require snapshot checks and conflict handling before activation. Rollback tests must include indexes and caches, not only the source records.

## 11. Cross-BU calling and incremental maintenance

A hybrid system can route a task through a coordination index, identify relevant BUs, retrieve local candidates and perform native verification under each applicable CCC contract. Cross-BU bridge traversal expands the candidate set when justified. A result includes source BU, perspective, evidence, bridge path and version.

This extends Two-Phases Localization without replacing it. Optional Phase 0 selects the relevant perspectives and BUs. Phase 1 uses local or coordination encodings for candidate retrieval. Phase 2 performs native verification. Distances from incompatible local spaces must not be pooled into a single ranking without a qualified comparison rule. Rank fusion or task-specific decision logic may be tested as alternatives, with provenance retained.

An updated BU may invalidate only some bridges or alignment assumptions. Dependency manifests support selective revalidation. However, a change in native observations can affect a globally optimized embedding; locality of a native Delta does not guarantee locality of coordinate changes. Fixed insertion, local adjustment and global reconstruction must therefore be selected by evidence and preservation tests.

Cross-BU coordination also creates a new method-learning opportunity: learn which anchor qualification procedure, bridge acquisition policy and integration mode is useful for a particular task. Such policies should be evaluated on independent tasks rather than rewarded solely for fitting existing bridges.

## 12. Candidate integration contract

The following illustrative YAML is an interface sketch, not an implemented schema. Identifiers and thresholds are synthetic.

```yaml
integration_id: integration-A-B-001
status: candidate
sources:
  - bu: A
    snapshot: A-v1
  - bu: B
    snapshot: B-v3
scope:
  task: cross-domain candidate localization
  perspective_refs: [A-p1-v1, B-p2-v3]
mode: M3
compatibility:
  identity: conditional
  evidence: conditional
  ccc: unresolved
  geometry: not_requested
anchor_refs: [anchor-001, anchor-002]
bridge_refs: [bridge-001]
validation:
  independent_workload_ref: workload-001
  local_recall_max_drop: 0.01
  critical_relation_policy_ref: preservation-001
  cross_task_policy_ref: utility-001
rollback:
  source_manifest_refs: [A-v1, B-v3]
  dependency_manifest_ref: dependencies-001
  test_status: pending
commit_authority_ref: governance-001
```

The example permits investigation of typed bridges while joint distance semantics remain unresolved. It does not authorize numerical fusion. Before commitment, required compatibility and validation gates must pass for the selected mode. Unresolved gates that are irrelevant to that mode remain recorded rather than being falsely marked as passed.

A proposed orchestration procedure is:

```text
prepare_integration(A, B, task):
    snapshots = freeze_manifests(A, B)
    compatibility = qualify_layers(snapshots, task)
    modes = propose_modes(compatibility, task)
    for mode in modes:
        candidate = stage_delta(snapshots, mode)
        acquire_required_bridge_evidence(candidate)
        if not required_compatibility_passes(candidate):
            archive_leftovers(candidate); continue
        report = validate_independently(candidate)
        if preservation_passes(report) and utility_passes(report):
            if rollback_test_passes(candidate):
                submit_for_authorized_commit(candidate, report)
        else:
            archive_negative_result(candidate, report)
```

Submission is not commitment. Access control, authority, concurrent-version checks and operational side effects must be enforced by the implementation.

## 13. Bottom-Up validation and falsification

Start with two or three synthetic professional BUs of 50–200 objects each, known shared identities, distinct perspectives and a controlled set of cross-relations. Use exact native evaluation as the reference for declared tasks. Compare independent BUs, exhaustive cross-native search, monolithic encoding, sparse bridges and hybrid coordination under matched workloads. Report construction, query, update, validation and rollback costs separately. Repeat across seeds and anchor selections; keep test relations separate from alignment training.

| Experiment | Test | Failure or falsification signal |
|---|---|---|
| E1 | Recover a known rigid transform | Large held-out error under exact compatible inputs |
| E2 | Inject false or ambiguous anchors | Incorrect identities accepted without evidence |
| E3 | Vary anchor rank and coverage | Unstable alignment reported as qualified |
| E4 | Vary bridge density | Relevant cross-domain relations systematically missed |
| E5 | Introduce incompatible perspectives | Joint representation passes despite violated local gates |
| E6 | Compare integration modes | Added coordination cost outweighs validated benefit |
| E7 | Update one source BU | Stale bridges or indexes used without revalidation |
| E8 | Commit and roll back a candidate | Prior behavior cannot be restored within declared scope |

Metrics include held-out anchor error, local and bridge distortion, worst critical-pair error, candidate recall, final task quality, evidence traceability, false merge rate, total lifecycle cost and rollback recovery. Report per-BU and per-perspective results, not only aggregate averages. For approximate retrieval, distinguish bridge coverage failures from index omissions and native verification failures.

The selective-integration hypothesis is weakened if monolithic encoding consistently achieves better cross-domain utility, local preservation and lifecycle economy under comparable resources. It is also weakened if bridge maintenance costs grow too rapidly or sparse acquisition cannot recover essential cross-domain relations. Negative results should guide mode selection rather than be excluded from the record.

## 14. Research boundaries and Relay opportunities

Orthogonal Procrustes analysis, multidimensional scaling, graph alignment and federated retrieval provide established mathematical and engineering baselines. This paper does not claim invention of these techniques. Its proposed contribution is their organization within evidence-linked CCC spaces, explicit perspective governance, selective integration and CDE-based reversible evolution.

Open questions include how to qualify anchors across evolving definitions, how to estimate bridge coverage without exhaustive comparison, how to select integration depth under limited resources, how to validate nonlinear mappings, and how to govern multi-party merges with competing authorities. Privacy and evidence access may constrain cross-BU sharing; federation alone does not guarantee confidentiality.

The next paper, [MSCWEA-012](MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md), develops an asymmetric alternative: one BU serves as Base, another as Guest, and useful intelligence is selectively assimilated through validated Deltas. Such distillation can operate at shallow integration modes without requiring coordinate unification.

**Related repository contracts and labs:** [SPEC-007](../specs/SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md), [SPEC-008](../specs/SPEC-008-Reversible-Merge-and-Compatibility-Gates.md), [EX-007](../examples/EX-007-Cross-BU-Alignment-and-Bridge-Lab.md), [EX-008](../examples/EX-008-All-in-One-versus-Professional-BU-Lab.md), [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md). These are planned companion artifacts for this release.

**Preliminary mathematical references:** P. H. Schönemann, “A generalized solution of the orthogonal Procrustes problem,” *Psychometrika*, 31, 1–10 (1966); J. C. Gower, “Generalized Procrustes analysis,” *Psychometrika*, 40, 33–51 (1975); I. Borg and P. J. F. Groenen, *Modern Multidimensional Scaling*, 2nd ed., Springer (2005). A comprehensive related-work review remains open.

## 15. Conclusion

Cross-BU integration should be treated as a growing intelligence capability in its own right. It requires semantic qualification, selective evidence acquisition, computational alignment where justified, preservation of local expertise and reversible operational governance. The appropriate outcome may be a shared coordinate system, a partial bridge, a functional calling relationship, or continued independence.

The architecture is deliberately compatible with multiple coexisting perspectives and multiple evolutionary paths. It seeks useful cooperation rather than uniformity. Its benefits, costs and failure boundaries must be established through controlled validation before operational claims are made.

> Align what is compatible.  
> Bridge what is complementary.  
> Preserve what is professionally valuable.  
> Merge only through validated and reversible Deltas.

---

*MSCWEA v0.1.0 — Specification-first research. Analytic examples and proposed contracts; no runtime benchmark or empirical validation is claimed.*
