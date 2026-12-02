# MSCWEA-009 — Perspective-Governed Encoding and Learning

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed research architecture and analytical examples; runtime validation pending  
**License:** Apache-2.0

## Abstract

An evidence-linked Euclidean encoding represents not only the objects under investigation but also the perspective through which their relationships are defined, observed, aligned, scored, and folded. This paper proposes Perspective-Governed CCC Encoding and Evolution (PGCEE), a control-plane architecture in which Perspective Views become identifiable, versioned, callable, falsifiable, and evolvable structural objects. Perspective governance extends across the entire computational pipeline, from UTN resolution and closure selection to native CCC evaluation, Euclidean encoding, localization, residual diagnosis, and structural evolution. An optional Phase 0 localizes suitable perspectives before the two-phases object localization procedure. Cross-perspective differentials are retained as potential sources of intelligence rather than automatically eliminated as errors. Reversible perspective evolution, dependency-aware rollback, independent validation, and explicit leftovers protect accumulated intelligence while permitting alternative views to mature. The architecture distinguishes learning about objects, learning their computational representations, and learning how to select and construct representations. Analytical examples and a bottom-up experimental program establish testable boundaries without presuming that perspective-dependent judgments are universally comparable or that the proposed architecture has already been validated.

**Keywords:** Perspective View, Subject-SOS, CCC, UTN, control plane, perspective localization, structural differential, CDE, rollback, method learning.

## 1. Motivation and research positioning

The preceding papers establish an evidence-linked computational pathway from native CCC relationships to Euclidean representations. A remaining question concerns the authority and limitations of the view under which those relationships are constructed.

The same objects may be close under a functional comparison and distant under a structural comparison. A method may be attractive under a computational-cost perspective and unsuitable under a reliability perspective. Two countries may have substantial economic interdependence while differing in security or institutional relationships. Such differences are not necessarily inconsistencies to be corrected.

Perspective View serves as a constructive adversary to the encoding architecture. It asks which objects were included, which properties were selected, what evidence was excluded, which alignments were accepted, and why a particular distance was considered meaningful. It also asks whether a residual reflects a defect in the object description, a limitation of the perspective, or a limitation of the computational map.

The proposed principle is that the Euclidean space is a projection of both the investigated objects and the perspective used to compare them. Perspective governance should therefore be a transversal control mechanism rather than a visualization option added after computation.

![Perspective control and lifecycle](../figures/Fig-007-Perspective-Control-and-Lifecycle.png)

*Figure 7. Proposed Perspective Control Plane governing native structural evaluation, computational encoding, localization, and reversible evolution. Perspective organization refers to the existing Subject-SOS role-tree framework; lifecycle states are proposed, not evidence of completed validation.*

## 2. Perspective View as a first-class structural object

A Perspective View should have an identifiable scope, purpose, governing subject, comparison semantics, evidence policy, and lifecycle. A candidate interface is

$$P=(u,S,\pi,\Omega,g,C,A,T,F,E,K,J,V).$$

Here $u$ denotes the perspective UTN, $S$ references the governing Subject-SOS, $\pi$ is the purpose, $\Omega$ the object scope, $g$ the granularity policy, $C$ the CCC specifications, $A$ the alignment rules, $T$ the scoring-tree references, $F$ the folding policy, $E$ the evidence policy, $K$ the encoding policy, $J$ the decision policy, and $V$ the version and provenance record.

This tuple is an interface proposal, not a new Subject-SOS role tree. The existing role organization remains authoritative; the implementation must resolve its normative references before claiming conformance. In particular, configuration fields such as encoding policy and evidence policy must not be mistaken for Subject-SOS roles.

A perspective identity is distinct from its version, runtime configuration, and resulting encoding. A task may invoke a fixed perspective version with a narrower permitted scope. Such invocation must not silently redefine the registered perspective.

A perspective may also contain explicit exclusions, unresolved definitions, incompatible evidence, and declared limits of applicability. These are part of its structural meaning, not optional annotations.

## 3. Perspective-dependent native and computational spaces

Let $W$ be a versioned set of UTN-identified objects. For a perspective $p$ at version $v$, define the native scalar distance observation, where available, as

$$D_{ij}^{(p,v)}=d_{CCC}(w_i,w_j\mid p,v).$$

The corresponding computational encoding is

$$x_i^{(p,v,e)}=E_{p,v,e}(w_i),$$

where $e$ identifies the encoding artifact, including its input snapshot, algorithm, parameters, and coordinate frame. Its distance and signed residual are

$$\widehat D_{ij}^{(p,v,e)}=\|x_i^{(p,v,e)}-x_j^{(p,v,e)}\|_2,$$

$$R_{ij}^{(p,v,e)}=D_{ij}^{(p,v)}-\widehat D_{ij}^{(p,v,e)}.$$

The MVP assumes observed symmetric, nonnegative scalar distances within each perspective. It does not assume that all CCC relations are metric or Euclidean. Directional, signed, multidimensional, and nonmetric observations remain native records and may require separate computational representations.

A vector lookup must resolve the object, perspective version, and encoding artifact together. A coordinate alone is not a portable semantic identity. Distances across separately fitted coordinate spaces must not be computed by directly subtracting coordinates unless an appropriate alignment and semantic compatibility have been established.

## 4. Governance throughout the computational pipeline

Perspective intervention should be explicit and auditable at each stage.

| Stage | Possible perspective intervention | Required preservation or control |
|---|---|---|
| UTN resolution | Select identity scope and relevant meanings | Preserve aliases, ambiguity, and competing identity hypotheses |
| Closure construction | Choose membership criteria and boundaries | Preserve exclusions, overlaps, and unknown membership |
| CCC definition | Select properties and comparison semantics | Preserve alternative CCC definitions and their applicability |
| Alignment | Determine comparable properties and granularity | Preserve unmatched components and alignment leftovers |
| Scoring | Select weights, evidence policies, and aggregation | Record scoring-tree versions and sensitivity |
| Folding | Reduce selected relationships to scalar distances | Preserve pre-folding observations and explicit leftovers |
| Encoding | Select dimension, objective, and critical constraints | Record algorithm, residuals, and coordinate frame |
| Visualization | Choose display projection and filters | Distinguish display distance from computational distance |
| Localization | Select views, candidate budgets, and recall targets | Record candidate provenance and fallback conditions |
| Residual diagnosis | Select hypotheses and investigation priorities | Retain competing explanations and independent evidence |
| Evolution | Propose changes to objects, CCC, or views | Validate, version, and retain rollback dependencies |

A perspective must not silently delete observations that challenge it. Excluded evidence and OTHER candidates should remain discoverable subject to legitimate access restrictions. A change in the definition of a distance must be distinguished from a change in the underlying object.

The control plane may authorize a computation within a declared scope, but authorization is not proof of correctness. Native evidence and independent task evaluation retain their own roles in validation.

## 5. Phase 0 — Perspective Localization

MSCWEA-006 introduces Phase 1 Euclidean candidate localization and Phase 2 native CCC verification. When several perspectives are available, an optional Phase 0 precedes these phases.

```text
Task and constraints
    -> Phase 0: localize candidate Perspective Views
    -> Phase 1: search selected computational spaces
    -> Candidate union with perspective provenance
    -> Phase 2: native CCC verification under declared views
    -> Result, unresolved disagreements, and selection feedback
```

Phase 0 is method-level localization: it selects how to investigate before selecting what objects to investigate. A Perspective View Library may index purpose, domain, granularity, supported CCC, evidence requirements, validation scope, cost, and historical performance. An LLM may propose candidate views, but proposal is not qualification.

Three initial strategies are single-view selection, parallel multi-view search, and competitive view evaluation. A task with multiple legitimate objectives need not have a unique winning perspective. Candidate unions should preserve which views retrieved each object and should not collapse incompatible native judgments into an unexplained scalar.

For a task $q$, a candidate resource-aware selection objective is

$$\max_{S\subseteq\mathcal P}\;\widehat U(q,S)-\lambda\widehat C(q,S),$$

subject to a resource budget and mandatory view or coverage constraints. Here $\widehat U$ estimates task utility and $\widehat C$ estimates total search and verification cost. Neither estimate is presumed calibrated. The selection policy must be evaluated against independent task outcomes, not solely its own scores.

When confidence is insufficient, the system should broaden the perspective set, invoke native search, or explicitly defer judgment. Recall guarantees from a single encoding apply only within their certified scope; they do not guarantee coverage of omitted perspectives.

## 6. Cross-perspective structural differentials

For two views $p$ and $q$ whose scalar distances have compatible semantics and units, define

$$\Delta_{p,q}(i,j)=D_{ij}^{(p)}-D_{ij}^{(q)}.$$

This is a cross-perspective structural differential, not an encoding residual. A large differential may reflect legitimate differences in purpose, evidence, property selection, or value judgments. It may also reveal an erroneous alignment or an immature perspective.

If distance semantics are incompatible, numerical subtraction is not justified. Alternatives include comparison of explicitly defined ranks, neighborhood overlap, qualitative relation profiles, or aligned components. Even rank comparison requires a common object universe and meaningful ranking direction.

For example, let $N_p^k(i)$ and $N_q^k(i)$ denote top-$k$ neighborhoods of the same object under two views with deterministic tie handling. Their Jaccard overlap is

$$J_{p,q}^k(i)=\frac{|N_p^k(i)\cap N_q^k(i)|}{|N_p^k(i)\cup N_q^k(i)|}.$$

Low overlap identifies a candidate investigation region; it does not establish which view is superior. Unknown observations and unequal coverage should be reported separately rather than interpreted as disagreement.

Three differential classes must remain distinct: intra-perspective encoding residuals, cross-perspective structural differentials, and temporal differentials between versions. Temporal coordinate comparisons additionally require alignment or invariant distance-based diagnostics.

## 7. Analytical example: legitimate disagreement and selection failure

Consider three UTN objects A, B, and C representing hypothetical methods. Two independently declared views produce the following distances on a common normalized scale for illustration.

| Pair | Functional view | Resource-cost view |
|---|---:|---:|
| A–B | 0.2 | 0.8 |
| A–C | 0.8 | 0.2 |
| B–C | 0.6 | 0.6 |

Both distance sets admit exact one-dimensional encodings: place A at 0, B at 0.2, C at 0.8 for the functional view; place A at 0, B at 0.8, C at 0.2 for the cost view. Every encoding residual is zero, yet the nearest neighbor of A changes from B to C.

For a task requiring functional substitutability, selecting the cost view alone would omit B in a top-one search. The failure is not caused by distortion or approximate nearest-neighbor indexing. It is a perspective selection failure. Parallel search retrieves both B and C, after which native verification can evaluate the relevant task constraints.

The numerical values are constructed, not measured. Although both views use a normalized scale, their semantic meanings differ; their raw differences should not be treated as physical errors or directly optimized away. The example demonstrates that perfect encoding fidelity does not establish perspective suitability.

A second illustrative case concerns a weight change within a single declared composite view. Suppose the two normalized components have an explicitly authorized weighted combination $D_{ij}(\alpha)=\alpha D_{ij}^{F}+(1-\alpha)D_{ij}^{C}$. Then $D_{AB}=0.8-0.6\alpha$ and $D_{AC}=0.2+0.6\alpha$. Their ranking reverses at $\alpha=0.5$. Near this boundary, a small weight change can alter candidate selection even when the numerical distances change only slightly. The appropriate response is sensitivity reporting or multi-candidate retention, not an assertion that either weight is objectively correct.

## 8. Perspective lifecycle and qualification

Perspective Views should mature through evidence rather than merely through repeated use. A candidate lifecycle is:

```text
Candidate -> Experimental -> Validated for Scope -> Operational
                  |                    |                |
                  +----> Deferred <----+                v
                                               Evolution Candidate
                                                        |
                                             New Experimental Version

Operational -> Suspended -> Archived
Suspended / Archived -> Reactivation Candidate -> Requalification
```

Validation is scoped to tasks, object domains, evidence conditions, and acceptance criteria. A perspective validated for one application is not automatically validated for another. An operational version can remain available while a proposed successor is investigated.

The first MVP should use manually constructed, version-fixed perspectives. Dynamic generation, automated competition, branching, and retirement are later research stages. A candidate generated by an LLM or transferred from a Guest BU remains a candidate until its interface and task suitability have been evaluated.

Lifecycle transitions should record the actor or governing subject, reason, evidence, affected dependencies, acceptance criteria, and unresolved objections. Reactivation should check whether the original validation assumptions remain applicable.

## 9. Reversible evolution and dependency-aware rollback

A perspective change is represented as a constrained Delta:

$$P_{v+1}=P_v\oplus\Delta P.$$

The operator denotes a versioned transformation rather than arithmetic addition. The Delta may modify scope, alignment, scoring weights, folding, evidence policy, or encoding policy. Its impact should be localized through a dependency graph linking native observations, derived distances, embeddings, indexes, localization results, and committed structural changes.

Three rollback layers are distinguished:

| Layer | Rollback responsibility |
|---|---|
| Perspective | Restore or reactivate the earlier definition and policy version |
| Computational | Restore compatible distance snapshots, encodings, indexes, and cache state, or rebuild them from pinned inputs |
| Structural | Reassess committed native Deltas that depended on the superseded perspective |

Structural rollback must not be automatic: a previously accepted merge or refinement may have independent evidence that remains valid. Conversely, restoring a configuration without invalidating stale dependent artifacts is insufficient.

A local native change can have global embedding consequences. Impact localization therefore identifies candidate affected regions, while regression tests determine whether local re-encoding is sufficient. A rollback should preserve the audit trail and the rejected branch for later learning. Exact artifact restoration requires stored snapshots or reproducible builds; approximate numerical reproduction must be labeled accordingly.

## 10. Perspective evolution operators

The proposed Perspective View Library supports candidate operators for refinement, reweighting, expansion, restriction, merge, branching, relay, retirement, and reactivation. These operators modify perspective definitions rather than automatically modifying the objects being investigated.

A merge requires semantic compatibility, explicit conflict handling, and preservation of meaningful differences. Branching may be preferable when two views address genuinely different purposes. A retired view may later become useful under a new task or evidence environment.

The evolution policy follows the CDE principle: propose a bounded Delta, localize dependencies, collect supporting and opposing evidence, validate against declared tasks, and commit, reject, defer, or roll back. The library should retain unsuccessful proposals and their reasons to avoid repeating known failures.

Perspective evolution is not synonymous with reducing encoding stress. A perspective that exposes a difficult but meaningful structural contradiction may be more useful than one that produces an attractive Euclidean map.

## 11. Perspective residuals and method learning

Four sources of investigation should be separately recorded: native structural residuals, encoding residuals, cross-perspective differentials, and perspective selection residuals. The last concerns a mismatch between the selected investigation method and the task outcome.

For tasks with independently defined utility $U(q,p)$, a retrospective selection gap can be estimated as

$$G(q,p)=\max_{r\in\mathcal P_{tested}}U(q,r)-U(q,p).$$

This measures regret relative to tested alternatives only, not an unknown global optimum. When utilities are multidimensional or normative, retain a vector of outcomes or explicit trade-offs instead of forcing a scalar gap.

A recurring selection gap may trigger a Calling Path to an alternative perspective, a new CCC definition, a different granularity, or a specialist BU. The resulting investigation can be recorded as a method-learning unit: task conditions, candidate views, selection rationale, cost, native verification, counterexamples, and outcome.

This creates a candidate Perspective Residual-Driven Perspective Learning loop. Its purpose is to improve when and how a view is used, not to make every view converge toward one universal representation.

## 12. Two-Ways CCC and independent falsification

Perspective governance must itself be governed. In the forward direction, the perspective determines how native objects are evaluated. In the reverse direction, independent evidence, alternative views, and task outcomes challenge the suitability of the perspective.

A circular validation pattern must be avoided: a perspective defines CCC, CCC determines encoding, and the encoding is then used as the sole proof that the perspective is correct. Encoding fidelity tests representation consistency, not the truth or appropriateness of the original comparison.

Independent validation may use held-out observations, controlled synthetic defects, external task outcomes, expert review, or a separately qualified comparison method. Supporting and opposing evidence should be recorded with provenance; repeated transmission of the same evidence must not be counted as independent corroboration.

For humanistic and geopolitical applications, multiple legitimate normative perspectives may remain unresolved. Computational comparison can expose the sources of disagreement without adjudicating values. A view's governing subject and decision authority should be explicit, and sensitive or restricted evidence must remain subject to access policies.

## 13. Candidate interface and execution contract

The following logical interface complements SPEC-006. It does not replace existing Subject-SOS or CCC specifications.

```text
PerspectiveViewRecord
  perspective_utn, version, subject_sos_ref
  purpose, scope_ref, granularity_policy_ref
  ccc_spec_refs, alignment_rule_refs, scoring_tree_refs
  folding_policy_ref, evidence_policy_ref
  encoding_policy_ref, decision_policy_ref
  lifecycle_state, qualification_scope, validation_refs
  parent_versions, delta_ref, provenance
  exclusions_ref, unresolved_leftovers_ref

PerspectiveInvocation
  task_ref, perspective_version_ref, input_snapshot_ref
  encoding_artifact_ref, resource_budget, recall_policy
  candidate_provenance, native_verification_refs
  selection_rationale, fallback_reason, outcome_ref
```

Required invariants include version-pinned resolution, traceability of derived artifacts, explicit unknowns, scope checks, and non-destructive candidate evolution. The invocation should fail safely or fall back to native computation if the encoding artifact is incompatible with the requested perspective version.

A minimal execution procedure selects eligible views, resolves their pinned artifacts, performs per-view candidate search, unions candidates with provenance, verifies under applicable native CCC definitions, reports unresolved differences, and archives feedback. No structural Delta is committed by the search procedure itself.

## 14. Bottom-up validation and falsification

The initial laboratory may use approximately 100 UTN objects and three manually specified views: functional, structural, and method-transfer suitability. Each view should have declared CCC semantics, controlled observations, and independent task labels. These are proposed experimental sizes, not completed datasets.

| Experiment | Validation question |
|---|---|
| E1 — View separation | Do different declared perspectives yield meaningful, traceable neighborhood differences? |
| E2 — Sensitivity | Can weight, alignment, and scope changes be localized without hiding rank reversals? |
| E3 — Rollback | Can pinned perspective and computational artifacts be restored without stale dependencies? |
| E4 — Localization | Does Phase 0 plus multi-view retrieval improve native candidate recall at comparable cost? |
| E5 — Selection learning | Does feedback improve held-out task selection relative to fixed and random-view baselines? |
| E6 — Evolution | Can controlled defects trigger appropriate refinement or branching rather than unnecessary object changes? |
| E7 — Temporal diagnosis | Can object drift, perspective drift, and coordinate-frame changes be distinguished? |
| E8 — Independent falsification | Can an apparently well-fitted but unsuitable view be rejected using independent task evidence? |

Compare fixed single-view search, exhaustive multi-view search, budget-matched adaptive selection, and native search. Report per-view and aggregate recall, task utility, coverage, latency, maintenance cost, rollback fidelity, false evolution triggers, and unresolved disagreements. Avoid tuning and evaluating on the same task instances.

The proposed architecture is weakened if selection overhead outweighs benefits, if alternative views provide no additional useful coverage, if rollback cannot restore compatible state, or if the learning loop reinforces its own biases. Negative results should be archived in the planned falsification registry.

## 15. Research connections and conclusion

This paper extends [MSCWEA-004](MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md), [MSCWEA-006](MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md), [MSCWEA-007](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md), and [MSCWEA-008](MSCWEA-008-Recursive-Multi-Closure-Structural-Intelligence.md). It prepares [MSCWEA-010](MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md), where independently evolving professional BUs may maintain distinct qualified perspectives and selectively exchange intelligence.

The architecture integrates three interacting planes: the Native Structural Plane preserves UTN, CCC, evidence, and constraints; the Euclidean Computational Plane accelerates selected computations and exposes residuals; the Perspective Control Plane governs selection, comparison, falsification, and evolution. None is a substitute for the others.

Relevant preliminary research entry points include multi-criteria decision analysis, sensitivity analysis, multi-view learning, metric learning, and algorithm selection. Examples include Rice, “The Algorithm Selection Problem” (1976); Borg and Groenen, *Modern Multidimensional Scaling* (2005); and Belton and Stewart, *Multiple Criteria Decision Analysis: An Integrated Approach* (2002). These references are starting points, not a comprehensive novelty assessment. The proposed interface must also be checked against the normative Subject-SOS and perspective specifications before implementation.

The broader research opportunity is to move from learning the world, to learning its maps, to learning how and when to construct and use those maps. Perspective learning may thereby become an explicit component of growing structural intelligence.

**Select the perspective before trusting the map.**  
**Preserve meaningful differences between perspectives.**  
**Falsify the view as well as its representation.**  
**Evolve reversibly, and learn how to observe.**
