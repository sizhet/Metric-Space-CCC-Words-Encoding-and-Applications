# MSCWEA — Glossary

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Subtitle:** Evidence-Linked Euclidean Encoding, Bidirectional Distillation, and Growing Structural Intelligence  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Working terminology; specification-first research and open validation  
**License:** Apache-2.0

## 1. Purpose and terminology governance

This glossary provides a common vocabulary for the MSCWEA research program. It is a navigation aid and a candidate semantic contract, not a replacement for the detailed specifications. Established mathematical terminology is distinguished from project-specific architectural proposals and research hypotheses. The existence of a named concept does not establish its feasibility, novelty, or empirical superiority.

Use [START-HERE](START-HERE.md) for reading paths, [CONTENTS](CONTENTS.md) for asset localization, and the [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) for qualification of research assertions. Where a simplified illustration conflicts with a mathematical or engineering contract, consult the applicable specification and record the discrepancy before release.

UTN identifiers should remain stable across revisions. Definitions, scope, aliases, and provenance may evolve. This glossary does not redefine the inherited SI CCC or Subject-SOS conventions. CCC is retained as the established SI term rather than assigned a new acronym expansion.

![MSCWEA research grand map](figures/Fig-001-MSCWEA-Research-Grand-Map.png)

## 2. Foundational structural vocabulary

| Term | Working definition |
|---|---|
| Structural Intelligence (SI) | Research approach in which explicit structures, relations, evidence, constraints, methods and their evolution are treated as intelligence-bearing objects. |
| Structural Intelligence Framework (SIF) | Broader SI framework for organizing and integrating structural intelligence and functional capabilities. |
| Universal Type and Name (UTN) | Identity and naming organization used to resolve objects and concepts across structures and contexts. A shared label alone does not establish shared identity. |
| UTN Object | A concept, entity, method or other addressable object with a stable identity and versioned structural description. |
| CCC | An inherited SI comparison and relational evaluation construct. Its specific semantics, direction, scope, alignment and scoring contract must be declared. Not every CCC produces a mathematical metric. |
| CCC Observation | A recorded evaluation of an object pair under a specified CCC contract, perspective, version and evidence context. |
| CCC Group | A collection of related CCC definitions or observations organized for a declared purpose. |
| CCC Alignment | Correspondence between relevant components of compared objects; unmatched components and uncertainty remain explicit. |
| Scoring Tree | Structured organization of evaluation components and aggregation rules, with traceable evidence and intermediate scores. |
| Two-Ways CCC | SI evaluation involving supporting and opposing comparisons or evidence. It is not simply reversing the order of a directed distance. |
| Subject-SOS | Inherited SI subject-oriented structural organization. Its established role structure is preserved rather than replaced by an ad hoc perspective taxonomy. |
| World Entity (WE) | An addressable entity representing an object or phenomenon in a modeled world. |
| Brain Unit (BU) | A proposed functional intelligence unit with declared capabilities, interfaces, scope and governance. It is not necessarily a biological brain region or a separately deployed model. |
| Calling | Requesting an object, method, evidence source or intelligence unit to respond to a specified need. |
| Calling Path | An ordered or branching sequence of calls, decisions and responses used in solving a problem. |
| Relay | Transfer of a qualified result, method, counterexample or unresolved research object to another investigator or intelligence unit. |
| Collective Learning | Distributed accumulation and qualification of intelligence through multiple contributors and successive relays. |

## 3. Mathematical and encoding vocabulary

| Term | Working definition |
|---|---|
| Metric Space | A set equipped with a nonnegative, symmetric distance satisfying identity of indiscernibles and the triangle inequality. |
| Dissimilarity | A numerical relation expressing difference; it need not satisfy every metric axiom. |
| Relational Space | A more general collection of objects and declared relations, including directional, contextual or nonmetric observations. |
| Native Distance | Distance or dissimilarity evaluated under the authoritative native CCC contract for a declared scope. Authority here is procedural, not a guarantee of truth. |
| Native Structural Plane | The plane containing UTN identities, CCC observations, evidence, scoring structures and constraints. |
| Euclidean Space | A finite-dimensional real vector space equipped here with the ordinary Euclidean distance. |
| Euclidean Computational Plane | Derived computational representation supporting numerical search, visualization and residual analysis without replacing native evidence. |
| Word-to-Vector Encoding | Assignment of a vector to an addressable word or concept. MSCWEA explores encoding from explicit CCC observations rather than assuming the training mechanism of an LLM embedding. |
| Evidence-Linked Euclidean Encoding | Proposed encoding architecture that retains resolvable links from derived coordinates and pair relations to native observations and their provenance. |
| Encoding Artifact | Versioned coordinates, objective, input snapshot, perspective, coordinate frame, parameters and residual information. |
| Encoded Distance | Distance computed from the derived coordinates, ordinarily the Euclidean norm of their difference. |
| Isometric Embedding | An embedding preserving all specified distances exactly. A finite metric need not admit an isometric Euclidean embedding. |
| Multidimensional Scaling (MDS) | Established family of methods for representing pairwise dissimilarities as spatial configurations. |
| Classical MDS | Spectral construction based on double-centering squared distances; exact Euclidean recovery requires the relevant Gram matrix to be positive semidefinite and sufficient dimensions. |
| Weighted Stress | Fitting objective that aggregates squared distance discrepancies with declared nonnegative optimization weights. |
| Minimax Distortion | Optimization of the largest absolute discrepancy over a specified observation set. An observed maximum is not automatically a bound for unseen pairs. |
| RMSE | Root mean square error over a declared evaluation set; aggregate improvement may conceal critical local regression. |
| Coordinate Frame | Reference convention for coordinates, including dimension, scale and alignment. Equivalent distance configurations may differ by rigid transformations. |
| Anchor | An identified reference object used for alignment or localization. Common identity alone does not establish compatible geometry. |
| Procrustes Alignment | Established geometric fitting technique for aligning corresponding configurations under specified transformation constraints. Semantic compatibility must be checked separately. |
| Sparse Observations | A partially observed pair relation set. Missing observations remain unknown rather than becoming zero distances. |
| Approximate Nearest Neighbor (ANN) | Search method returning approximate neighbors efficiently; candidate coverage requires separate assessment. |
| Visualization Encoding | Low-dimensional representation intended for human inspection; not automatically suitable for computational pruning. |
| Computational Encoding | Representation qualified for a declared numerical task, which may require more dimensions than visualization. |

See [SPEC-001](specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md) and [SPEC-002](specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md).

## 4. Folding, evidence and residuals

Let $D_{raw}$ denote a pre-folding scalar distance where such a scalar is defined, $D_{fold}$ the native folded distance, and $D_{embed}$ the encoded distance. For compatible scales and the same observation:

$$R_{fold}=D_{raw}-D_{fold},\qquad R_{embed}=D_{fold}-D_{embed}.$$

$$D_{raw}-D_{embed}=R_{fold}+R_{embed}.$$

A multidimensional raw structure cannot generally be substituted into this scalar identity. Preserve its original components and alignment references.

| Term | Working definition |
|---|---|
| Folding | Reduction or aggregation of a richer evaluation structure into a simpler representation. It may be many-to-one. |
| Pre-Folding Structure | Original evaluation components, alignments, evidence and applicable aggregation context. |
| Folding Residual | Discrepancy attributable to folding, measured only where a compatible comparison is defined. |
| Encoding Residual | Signed native-minus-encoded distance discrepancy for a specified pair and version. |
| Absolute Distortion | Absolute magnitude of an encoding residual. |
| Compression Residual | Positive signed encoding residual: the encoded pair is closer than its native distance indicates. |
| Stretching Residual | Negative signed encoding residual: the encoded pair is farther apart than its native distance indicates. |
| Residual Field | Organized pattern of residuals across pairs, objects, closures or perspectives. |
| Native Residual | Unresolved issue in native evidence, definition, relation or alignment. |
| Structural Residual | Unresolved structural organization issue, such as a possible branch, merge or missing relation. |
| Intelligence Residual Source | An unresolved discrepancy or limitation that may motivate new intelligence discovery; not itself a qualified discovery. |
| Explicit Leftover | Deliberately retained information, uncertainty or unresolved work that was not absorbed into a current representation or decision. |
| Evidence Lineage | Traceable origin and derivation history of evidence, including shared roots and transformations. |
| Evidence Echo | Repetition or relay of evidence from an existing root; not an independent corroboration merely because another BU repeats it. |
| Evidence Drilldown | Traversal from a derived relation to its native observation, alignment, scoring tree and evidence. It is not mathematical inversion of coordinates. |
| Vect-to-Word | Resolution of a vector or neighborhood to associated UTN objects; not guaranteed reconstruction of original semantics or pre-folding structure. |

A large residual may indicate inadequate dimension, incompatible perspectives, insufficient evidence, a non-Euclidean relation or a candidate structural issue. Its sign and magnitude guide investigation, not automatic correction.

## 5. Localization and computational qualification

| Term | Working definition |
|---|---|
| Localization | Reduction of a search or investigation space to relevant candidates, objects, methods or causes. |
| Phase 0 — Perspective Localization | Optional selection or proposal of relevant perspectives before object search. It does not replace either phase of the original two-phase contract. |
| Phase 1 — Euclidean Localization | Fast candidate generation using a qualified computational representation. |
| Phase 2 — Native Verification | Evaluation of candidates under the native CCC contract and relevant evidence. |
| Two-Phases Localization | Cooperation between fast candidate generation and native verification. |
| Candidate Recall | Fraction of relevant native candidates retained by candidate generation, under a declared truth set and task. Empty truth sets require an explicit convention. |
| Observed Maximum | Largest discrepancy measured on a specified observed set. |
| Empirical Estimate | Data-derived estimate of error or performance without an automatic deterministic guarantee. |
| Statistical Bound | Bound with stated probabilistic assumptions, confidence or coverage conditions. |
| Certified Bound | Deterministically justified error bound for the declared domain and versions. |
| Safe Pruning | Exclusion justified by a valid lower bound and compatible query threshold. |
| Coverage Disclosure | Statement of whether retrieval is complete, probabilistically qualified, heuristic/partial, or not assessed. |
| Localization Residual | Missed candidates, unnecessary evaluations or unresolved search inefficiency. |
| Native Evaluation Cost | Cost of executing the authoritative comparison, including relevant evidence access and computation. |

If $|D_{native}-D_{embed}|\leq\epsilon$ is certified for a candidate, a valid lower bound is $L=\max(0,D_{embed}-\epsilon)$. For inclusive threshold $T$, exclude only when $L>T$. Equality is not sufficient for exclusion. Global completeness additionally requires coverage of the relevant search universe.

See [SPEC-004](specs/SPEC-004-Two-Phases-Localization-Contract.md) and [EX-004](examples/EX-004-Two-Phases-Localization-and-Recall-Lab.md).

## 6. Structural evolution and closures

| Term | Working definition |
|---|---|
| CDE — Constrained Delta Evolution | SI approach to proposing, qualifying, applying and potentially reversing constrained structural changes. |
| Delta | Explicit candidate change relative to a pinned baseline; not an authorized update by default. |
| ERDSE | Encoding Residual-Driven Structural Evolution: proposed use of encoding residuals to initiate structural investigations and qualified deltas. |
| Merge | Candidate integration of compatible identities, structures or capabilities at a declared layer. |
| Branch | Creation of a distinct structure, perspective or professional unit to preserve meaningful differences or explore alternatives. |
| Refine | Increase precision or granularity of a definition, alignment or structural representation. |
| Reweight | Change evaluation or optimization weights under explicit governance. |
| Relink | Revise declared structural relations or evidence links. |
| Redefine | Revise a concept or relation definition while retaining version history. |
| Re-encoding | Recompute a derived representation without necessarily changing native structure. |
| Plane Split | Separate incompatible relation families or perspectives into distinct computational planes. |
| Dimension Expansion | Increase representation capacity by adding dimensions, subject to qualification. |
| Collective CCC | Evaluation of an object or pair through a declared collection of relations or comparison context. |
| Relation Profile | Pattern of native relations to reference objects; similar profiles are weak evidence, not identity proof. |
| Closure | A declared structural grouping with membership criteria, constraints, boundaries and evolution rules. It need not be disjoint, static or fully internally consistent. |
| Intra-Closure Relation | Relation among members or components within a closure. |
| Inter-Closure Relation | Relation between closures, potentially directional and multi-perspective. |
| Multi-Closure Membership | Membership of an object in multiple potentially overlapping or nested closures. |
| Recursive Closure Encoding | Representation of a closure as a higher-granularity object while retaining access to its internal structure. |
| Closure Descriptor | Versioned description of membership, relations, constraints, boundary and provenance. A centroid alone is insufficient. |
| Geopolitical Structural Map | Proposed representation of entities under declared geographic, economic, institutional or other relational perspectives; not a substitute for physical geography or political judgment. |

See [SPEC-005](specs/SPEC-005-Residual-Localization-and-CDE-Operators.md) and [MSCWEA-008](papers/MSCWEA-008-Recursive-Multi-Closure-Structural-Intelligence.md).

## 7. Perspective governance

| Term | Working definition |
|---|---|
| Perspective View | Declared viewpoint governing which objects, relations, alignments, scoring and constraints are relevant to a task. |
| Perspective View Object (PVO) | Proposed first-class versioned object describing a perspective, its scope, dependencies, policies and evidence. |
| Perspective Control Plane | Governance plane for perspective selection, qualification, authorization, versioning and evolution. |
| Multi-Plane Encoding | Separate or coordinated computational representations for different declared relations or perspectives. |
| Perspective Differential | Difference between perspective-dependent results. Numerical subtraction requires compatible semantics and scales. |
| Perspective Selection Residual | Unresolved loss or omission attributable to choosing or excluding perspectives. |
| Candidate Perspective | Proposed viewpoint not yet qualified for operational use. |
| Qualified Perspective | Perspective satisfying declared evaluation gates for a specific scope. |
| Operational Perspective | Qualified perspective separately authorized for use under current conditions. |
| Perspective Rollback | Restoration of a prior effective perspective version, with downstream dependency revalidation. |
| Perspective Learning | Proposed process of discovering, evaluating, adapting and retaining useful perspectives. |

Lifecycle vocabulary: `CANDIDATE`, `EXPERIMENTAL`, `QUALIFIED`, `OPERATIONAL`, `SUSPENDED`, `ARCHIVED`. Reactivation requires applicable checks. Qualification does not automatically grant authorization. See [SPEC-006](specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md).

## 8. Professional BU ecology and integration

| Term | Working definition |
|---|---|
| Professional BU | Intelligence unit specialized for a declared domain, method, task or perspective. |
| All-in-One Architecture | Unified system organizing multiple capabilities within a common architecture. |
| Unconditioned Global Architecture | Global baseline that does not explicitly distinguish relevant perspectives in its representation. |
| Conditioned Global Architecture | Strong global baseline with perspective-dependent representations or behavior. |
| Federated Professional BU Ecology | Proposed organization of autonomous or semi-autonomous specialist BUs with selective coordination and intelligence exchange. It does not imply federated parameter learning. |
| Hybrid Architecture | Global coordination combined with local specialized capabilities and representations. |
| Cross-BU CCC Bridge | Declared, evidence-linked cross-unit relations supporting selective localization and transfer. |
| Cross-BU Alignment | Establishment of compatible correspondences across identities, relations, evidence, perspectives or representations. |
| Compatibility Gate | Explicit test of whether a proposed integration is valid at its intended layer. |
| Reversible Merge | Versioned integration with preserved source states, dependency records and a qualified restoration path. |
| Meta-Level Localization | Search for suitable BUs, methods or compositions before searching objects within them. |
| Recursive BU Encoding | Representation of BUs themselves as higher-level addressable objects for localization and comparison. |

Merge levels M0–M6 describe independent operation, calling, identity/evidence alignment, bridging, partial alignment, joint coordination and full structural merge. They are options, not a compulsory maturity ladder. Compatibility gates cover identity, evidence, CCC, perspective, metric, encoding and capability. See [SPEC-007](specs/SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md) and [SPEC-008](specs/SPEC-008-Reversible-Merge-and-Compatibility-Gates.md).

## 9. Distillation and assimilation

| Term | Working definition |
|---|---|
| Base | Receiving BU that owns the candidate update and its preservation and commit policies in a particular transfer transaction. |
| Guest | External contributor providing candidate knowledge, methods, evidence, alternatives or counterexamples. |
| Base–Guest Intelligence Distillation (BGID) | Proposed asymmetric transfer in which the receiving base selectively qualifies guest contributions. |
| Distillation | Extraction and transfer of selected intelligence-bearing content; broader here than conventional neural-network knowledge distillation. |
| Distillation Payload | Versioned candidate contribution with declared type, source, scope, evidence and dependencies. |
| Assimilation | Conversion of a transferred contribution into a qualified capability or structure of the receiving BU. |
| Assimilation Intelligence | Proposed capability to select, adapt, verify and retain useful external intelligence. |
| Residual-Driven Active Distillation (RDAD) | Targeted guest calling initiated by a localized learning demand or residual. |
| Passive Distillation | Transfer not explicitly selected by a current localized learning demand. |
| Bidirectional Distillation | Two separately governed transfers in opposite directions, potentially with role reversal. |
| Guest-Assisted Capability | Capability achieved with guest support; not proof of independent base capability. |
| Independent Assimilation Qualification | Evaluation of retained capability without the guest, under declared conditions and held-out tasks where applicable. |
| Negative Transfer | Degradation attributable to an imported contribution or adaptation. |

For a qualified guest-to-base update, $B'=B\oplus\Delta_{G\to B}$. For the reverse direction, $G'=G\oplus\Delta_{B\to G}$. The operator denotes a governed update, not numerical addition. Each receiver must qualify its own delta independently.

Payload families include UTN, CCC, evidence, neighborhood, closure, perspective, residual and method. Candidate decisions include `ACCEPT`, `ADAPT`, `PRESERVE_AS_GUEST`, `BRANCH`, `REJECT`, `DEFER`. See [SPEC-009](specs/SPEC-009-Base-Guest-Distillation-Protocol.md).

## 10. Incremental growth and evolutionary economy

| Term | Working definition |
|---|---|
| Incremental Encoding | Updating an existing representation using retained observations and state where compatible. |
| Fixed-Base Insertion (L1) | Insert new objects while holding the protected base coordinates fixed. |
| Local Adjustment (L2) | Modify a bounded part of the representation subject to preservation gates. |
| Professional Branching (L3) | Preserve incompatible or specialized intelligence in a separate unit or plane. |
| Global Re-encoding (L4) | Recompute the wider representation when evidence justifies reconstruction. |
| Protected Core | Declared critical relations, tasks, capabilities or evidence that must satisfy preservation conditions. |
| Intelligence Preservation | Maintaining qualified capabilities and structural integrity across updates, measured against explicit baselines. |
| Long Tail | Low-frequency or specialized observations relative to a declared population and workload; not necessarily low-value intelligence. |
| Long-Tail-Induced Core Degradation | Hypothesis that incompatible or resource-intensive tail observations may degrade protected capabilities under certain shared objectives. |
| Long-Tail Branching | Proposed separation of specialized intelligence when local integration fails or branching offers qualified value. |
| Evolutionary Economy | Comparative value of qualified intelligence gains relative to full lifecycle costs and preservation constraints. |
| Multi-Population Intelligence Scaling | Hypothesis that specialized populations with selective bidirectional distillation may scale effectively under heterogeneous tasks and resource constraints. |
| Path Dependence | Dependence of an evolving representation or capability on its update history. |
| Preservation Gate | Mandatory acceptance condition for an update, independent of aggregate improvement. |
| Rollback | Controlled restoration of an effective version, retaining history and revalidating dependent changes. |

**Incremental by Default, Reconstruction by Evidence** is a proposed engineering policy, not a theorem that incremental updates always outperform batch reconstruction. See [SPEC-010](specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md).

## 11. Cross-domain and method-learning vocabulary

| Term | Working definition |
|---|---|
| Language Scaling | LMSI research direction exploring expansion and engineering of language as an intelligence medium. |
| LMSI | Language-Mediated Structural Intelligence; related SI research on language as a bridge and intermediate representation. |
| Humanistic Relational Computation | Proposed digital computation of declared relations among humanistic concepts without claiming complete numerical representation of their meaning or values. |
| Method Learning | Discovery, qualification, adaptation and retention of reusable methods rather than only task outputs or learned parameters. |
| MET | Method Evolution and Transfer, the related SI research program. |
| MTE | Method transfer and evolution as a process description in this release; not a renaming of the MET repository. |
| MTU | Method Transfer Unit: candidate reusable method-bearing artifact with scope, interfaces, evidence and constraints. |
| DGML-IFL | Dynamic and Growing Method Learning through Iterative Falsification and Localization. |
| MES-SI | Mountain Echo Search and Structural Intelligence; related research on active calling and multi-plane organization. |
| IBMT | Imitation-Based Method Transfer. |
| GRMI | Growing Rule and Method Intelligence. |
| CDCIE | Constraint-Driven Convergent Intelligence Evolution hypothesis: different substrates may exhibit analogous organization under shared constraints. It does not establish biological implementation equivalence. |
| Complementary Learning Systems (CLS) | Established cognitive neuroscience research framework concerning complementary learning mechanisms; a related research source, not proof of CDCIE. |
| Research Calling Path | Reconstructed sequence of research questions, transformations, challenges and candidate method discoveries. |
| Research Method Transfer | Testing whether extracted research operators improve investigation of independent problems. |

See [EXT-007](extensions/EXT-007-Biological-and-Digital-Constraint-Driven-Convergent-Evolution.md), [EXT-008](extensions/EXT-008-The-Research-Calling-Path-as-an-MTE-Case-Study.md) and [EXT-009](extensions/EXT-009-Endogenous-Gap-Governance-and-Intelligence-Evolution.md).

## 12. Research qualification vocabulary

| Term | Working definition |
|---|---|
| Structural Claim | Addressable, versioned research assertion with scope, assumptions, dependencies and evidence. |
| RC | Research contribution-family identifier, RC-01 through RC-20 in this release. Not a priority or originality certificate. |
| H | Testable hypothesis identifier. |
| OR | Open residual identifier for unresolved research work. |
| FT | Falsification test identifier. |
| Mathematical Evidence (M) | Derivation or proof under explicit assumptions. |
| Specification Evidence (S) | Explicit contract or design; not proof of implementation performance. |
| Fixture Evidence (F) | Constructed example or test fixture, with execution status recorded separately. |
| Research Rationale (R) | Motivation, analogy or conceptual reasoning. |
| Empirical Evidence (E) | Observed experimental result with declared protocol and provenance. |
| External Replication (X) | Independently reproduced result within a declared scope. |
| Competitive Baseline | Alternative method or architecture evaluated under fair, declared conditions. |
| Conformance | Satisfaction of applicable specification requirements. |
| Qualification | Evidence-based determination that a claim, method or artifact satisfies declared conditions within a scope. |
| Falsification | Valid challenge to a claim under its stated assumptions or test protocol. |
| Negative Result | Valid result that fails to support a prediction or shows a disadvantage; distinct from an invalid experiment. |
| Not Assessed | Required evaluation has not been performed or adequately documented. |
| Inconclusive | Available valid evidence does not resolve the question. |
| Relay Packet | Transferable research object containing scope, evidence, residual, proposed test and acceptance criteria. |
| MVP | Minimum viable prototype or validation loop; not a claim of production readiness. |
| Spec-First | Establish interfaces, assumptions and acceptance criteria before expanding implementation. |
| Conformance Before Runtime | Require applicable foundational conformance before promoting operational capabilities. |

Evidence classes are not an ordinal confidence scale. Claim, perspective, gate and execution statuses belong to separate namespaces. Consult [CLAIMS-AND-EVIDENCE](research/CLAIMS-AND-EVIDENCE.md), [TESTABLE-HYPOTHESES](research/TESTABLE-HYPOTHESES.md) and [FALSIFICATION-AND-NEGATIVE-RESULTS](research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

## 13. Critical distinctions

| Do not conflate | Reason |
|---|---|
| Native distance / encoded distance | A computational surrogate is not the authoritative native evaluation. |
| Metric / Euclidean metric | Metric axioms do not guarantee Euclidean embeddability. |
| Folding / inversion | Aggregation may destroy uniqueness; evidence links preserve access. |
| Residual / authorization | A discrepancy initiates investigation, not an automatic structural commit. |
| Observed maximum / certified bound | Finite observed error does not establish unseen-pair safety. |
| Candidate recall / final precision | Native verification cannot recover omitted candidates without further search. |
| Geometric alignment / semantic alignment | Coordinate fit does not establish identity or CCC compatibility. |
| Closure / cluster | Closure includes declared structural membership and constraints. |
| Perspective difference / encoding error | Legitimate viewpoints can differ without either representation being defective. |
| Qualification / authorization | Scoped evidence does not alone grant operational permission. |
| Distillation / assimilation | Transfer does not prove independent retained capability. |
| Evidence echo / independent corroboration | Multiple holders may share one evidence root. |
| Low usage / low value | A specialized tail can be another BU's core. |
| Aggregate improvement / preservation | A critical gate failure cannot be offset by average gains. |
| Functional analogy / biological equivalence | Cross-substrate resemblance is not evidence of identical mechanisms. |

## 14. Candidate terminology record and evolution

The following is an illustrative record, not an implemented registry or a replacement for the inherited UTN schema.

```yaml
term_id: MSCWEA-TERM-ENCODING-RESIDUAL
revision: 1
canonical_name: Encoding Residual
aliases: [Signed Encoding Residual]
kind: project_definition
scope: compatible native and encoded pair distances
formula: D_fold - D_embed
related_terms:
  - Native Distance
  - Encoded Distance
  - Absolute Distortion
  - Intelligence Residual Source
source: specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md
nonclaims:
  - A large residual proves a native structural defect.
  - An observed maximum certifies unseen-pair error.
status: working_definition
supersedes: null
```

Proposed terminology changes should preserve stable identity, identify affected claims and specifications, distinguish clarification from semantic change, and retain prior definitions for reproducibility. Incompatible meanings may require separate UTN identities or perspective-qualified definitions. Record unresolved inherited acronym expansions rather than inventing them. Review figure labels and release metadata against the final terminology contract.

**Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity. Validate before promotion.**
