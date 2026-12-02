# Start Here — MSCWEA

## Metric Space CCC Words Encoding and Applications

*Evidence-Linked Euclidean Encoding, Bidirectional Distillation, and Growing Structural Intelligence*

**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Specification-first research; proposed algorithms; open validation  
**License:** Apache-2.0

[README](README.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [Figure Index](FIGURE-INDEX.md) · [Relay Invitation](RELAY-INVITATION.md)

## 1. What is this repository about?

Modern language models demonstrate the computational usefulness of representing language units as vectors. MSCWEA investigates a related but distinct transfer of method: can explicitly governed CCC relationships among UTN-identified concepts and objects be encoded into Euclidean spaces to support efficient computation, while preserving their native structural meaning, evidence and constraints?

Unlike an ordinary embedding pipeline, the proposed system retains a connection between each encoded relationship and its native observations, alignment decisions, Scoring Trees and provenance. The vector representation is a computational partner, not the authority that determines native structural truth.

The research begins with encoding and localization, then asks whether encoding residuals can help discover structural weaknesses, whether professional intelligence units can exchange qualified knowledge and methods, and whether incremental evolution can preserve existing capabilities while supporting new ones.

![MSCWEA research grand map](figures/Fig-001-MSCWEA-Research-Grand-Map.png)

*Figure 1. Conceptual overview. The papers and specifications govern precise definitions, mathematical conditions and qualification requirements; illustrations are not evidence of measured performance.*

## 2. The five-minute orientation

Consider three UTN-identified concepts A, B and C. Suppose a declared native CCC comparison produces symmetric distances of 1 between A and B, 1 between B and C, and 2 between A and C. These observations can be represented exactly on a line at coordinates 0, 1 and 2.

This simple example illustrates the opportunity: a numerical search can use coordinates rather than repeatedly evaluating the full native comparison. However, the coordinates do not reveal the evidence, scoring components or perspective that produced those distances. Those records must remain independently accessible.

Now suppose the three native distances are 1, 1 and 3. No Euclidean representation can reproduce all three exactly, because the triangle inequality would be violated. An encoding residual is unavoidable. The residual may indicate an unsuitable representation, a heterogeneous perspective, inconsistent observations or a genuine structural question. It does not by itself establish which explanation is correct.

This distinction motivates three principles:

- Encode relationships for computational utility, not as a substitute for their meaning.
- Use fast localization to propose candidates; use native comparison to qualify them.
- Treat residuals as investigation signals, not automatic structural modification commands.

For the mathematical foundations, read [Paper 002](papers/MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md) and [Paper 003](papers/MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md).

## 3. A common starting path

Readers who are new to the research program should follow this short sequence before selecting a specialist path:

| Step | Reading | Purpose |
|---|---|---|
| 1 | [README](README.md) | Understand the research question and architecture. |
| 2 | [Paper 001](papers/MSCWEA-001-Introduction-and-Research-Framework.md) | Understand the contribution boundaries. |
| 3 | [Paper 003](papers/MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md) | Understand evidence-linked encoding. |
| 4 | [Example 001](examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md) | Examine a small numerical fixture. |
| 5 | [Paper 006](papers/MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md) | Connect encoding to computational work. |
| 6 | [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) | Distinguish proposals, conditional results and open hypotheses. |

Use the [Glossary](GLOSSARY.md) when encountering project-specific terminology. Familiarity with the entire SI research program is not a prerequisite for the initial experiments.

## 4. Choose your research entry point

### Path A — Mathematics, embedding and search

For readers interested in metric geometry, multidimensional scaling, optimization and information retrieval.

Read [Paper 002](papers/MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md), [Paper 004](papers/MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md), [SPEC-002](specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), [EX-002](examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md) and [EXT-003](extensions/EXT-003-Non-Euclidean-Directional-and-Multi-Plane-Encoding.md).

First question: which native relationships admit a useful Euclidean approximation, and which require a different representation? Compare weighted stress, minimax distortion and task-sensitive preservation. Do not infer metric properties merely from a matrix of CCC scores. Distinguish observed errors from certified bounds.

Suggested relay: construct a reproducible counterexample or benchmark that compares representation choices under identical native observations.

### Path B — SI engineering and localization

For software engineers and researchers who want a minimal working implementation.

Read [SPEC-001](specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md), [SPEC-003](specs/SPEC-003-Evidence-Linked-Graph-Operations.md), [SPEC-004](specs/SPEC-004-Two-Phases-Localization-Contract.md), [EX-001](examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md) and [EX-004](examples/EX-004-Two-Phases-Localization-and-Recall-Lab.md). Continue with the [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md).

First question: can a small evidence-linked index reduce native evaluations without unacceptable candidate omissions? Establish an exhaustive native baseline before optimizing. Record actual end-to-end cost as well as native evaluation counts.

Suggested relay: implement a CPU-only reference pipeline with deterministic fixtures, versioned records and executable conformance tests.

### Path C — Method learning and structural evolution

For researchers interested in discovering, qualifying and evolving intelligence structures rather than merely fitting vectors.

Read [Paper 007](papers/MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md), [Paper 009](papers/MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md), [SPEC-005](specs/SPEC-005-Residual-Localization-and-CDE-Operators.md), [SPEC-006](specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), [EX-003](examples/EX-003-UTN-Merge-and-Branch-Investigation-Lab.md) and [EX-006](examples/EX-006-Perspective-Selection-and-Rollback-Lab.md).

First question: can residual-guided investigation discover useful structural changes more economically than random or uncertainty-guided exploration? A correct native structure must not be changed merely to make an embedding fit better.

Suggested relay: compare residual localization strategies using known structural faults and cases in which the native structure is correct but the encoding is inadequate.

### Path D — Professional BU ecology and intelligence distillation

For researchers interested in modular intelligence, continual learning and selective transfer.

Read [Papers 010](papers/MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md), [011](papers/MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md), [012](papers/MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md), [013](papers/MSCWEA-013-Incremental-Encoding-Long-Tail-and-Intelligence-Preservation.md) and [014](papers/MSCWEA-014-Multi-Population-Intelligence-Scaling-and-Evolution.md). Begin experiments with [EX-008](examples/EX-008-All-in-One-versus-Professional-BU-Lab.md), [EX-009](examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md) and [EX-010](examples/EX-010-Incremental-Encoding-and-Long-Tail-Branching-Lab.md).

First question: under matched resources and preservation requirements, when is selective transfer between professional Brain Units preferable to a conditioned global architecture? A Base is the receiving authority for a particular transaction, not an infallible source of knowledge. Roles can reverse. Guest assistance is not proof of independent assimilation.

Suggested relay: compare local assimilation, external calling, symmetric merge and incremental updates against strong global and batch-reconstruction baselines.

### Path E — Humanistic concepts, closures and cross-substrate research

For readers interested in social science, conceptual analysis, geography and biological intelligence.

Read [Paper 008](papers/MSCWEA-008-Recursive-Multi-Closure-Structural-Intelligence.md), [EXT-001](extensions/EXT-001-Humanistic-Concepts-and-Logic-as-Digital-Computing-Objects.md), [EXT-002](extensions/EXT-002-Geopolitical-and-Multi-Closure-Structural-Intelligence.md), [EX-005](examples/EX-005-Geo-and-Multi-Closure-Visualization-Lab.md) and [EXT-007](extensions/EXT-007-Biological-and-Digital-Constraint-Driven-Convergent-Evolution.md).

First question: can relational computation clarify conceptual or institutional differences without reducing normative judgment to a single score? Closures may overlap, change and contain other closures. Their membership rules and internal relations must remain accessible. Physical proximity and structural proximity are different quantities.

The constraint-driven convergence hypothesis concerns possible organizational similarities across substrates. It is not a demonstrated biological mechanism or a claim that brains implement CCC encoding.

Suggested relay: define a transparent, perspective-specific dataset with competing interpretations and independent domain review.

### Path F — Falsification, research governance and Collective Learning

For reviewers, independent investigators and contributors who want to challenge the research.

Start with [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md), [Falsification and Negative Results](research/FALSIFICATION-AND-NEGATIVE-RESULTS.md) and [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md). [EXT-008](extensions/EXT-008-The-Research-Calling-Path-as-an-MTE-Case-Study.md) discusses the research process itself as a candidate method-learning object.

First question: which claim has the weakest evidence, strongest competing explanation or most economical falsification test? A negative result is a legitimate contribution. A retrospective research narrative is not independent evidence of generalizable method learning.

Suggested relay: submit a scoped counterexample, replication, competing implementation or improved experimental protocol.

## 5. Understand the three cooperating planes

| Plane | Responsibility |
|---|---|
| Native Structural Plane | UTN identities, CCC observations, alignment, scoring, evidence and constraints. |
| Euclidean Computational Plane | Versioned vector representations, numerical search, visualization and residual analysis. |
| Perspective Control Plane | Selection, scope, compatibility, qualification and evolution of perspectives. |

The Perspective Control Plane governs both native comparisons and computational representations. It does not replace the existing Subject-SOS organization. Different perspectives may legitimately produce different neighborhoods. A cross-perspective difference is not automatically an encoding error.

A computational representation must carry the identity and revision of the native contract it approximates. A change in that contract can invalidate an index or its error bounds.

## 6. The first computational closed loop

![Euclidean-assisted two-phases localization](figures/Fig-004-Euclidean-Assisted-Two-Phases-Localization.png)

```mermaid
flowchart TD
    Q[Query and task scope] --> P[Phase 0: select perspective when needed]
    P --> E[Phase 1: Euclidean candidate localization]
    E --> N[Phase 2: native CCC evaluation]
    N --> R[Qualified results and coverage status]
    N --> D[Residual and evidence registry]
    D --> I[Candidate investigation or re-encoding]
    I --> G{Independent qualification}
    G -->|Pass| V[Versioned commit]
    G -->|Fail or unknown| O[Reject or defer; preserve evidence]
    V --> E
```

For a native threshold T, an encoded distance d_hat and a valid certified error bound epsilon for the same pair and contract, the lower bound is `max(0, d_hat - epsilon)`. Exclude a candidate only when this lower bound is strictly greater than T. Equality is not sufficient for exclusion. A deterministic completeness claim also requires coverage of the relevant search universe; a bound for a retrieved subset does not certify omitted objects.

Without such a guarantee, approximate retrieval remains useful, but its coverage must be reported as heuristic or otherwise appropriately qualified. See SPEC-004 for the governing contract.

## 7. Start building: four MVP stages

| Stage | Minimum deliverable | First lab |
|---|---|---|
| MVP-0 | Observation registry, encoding, residuals, evidence drilldown | EX-001 |
| MVP-1 | Candidate retrieval, native verification, coverage and perspective versioning | EX-004 |
| MVP-2 | Two or three local BUs, bridges and qualified bidirectional distillation | EX-009 |
| MVP-3 | Sequential updates, preservation gates, branching and batch challengers | EX-010 |

Start with approximately 20–100 objects, deterministic synthetic observations and Python on a CPU. NumPy and a suitable numerical optimizer are reasonable candidate dependencies; freeze actual versions when implementing. No LLM service, GPU cluster or distributed runtime is required for the initial loop.

For MVP-0, keep a native observation registry separate from the derived coordinate artifact. Test exact Euclidean data, inconsistent dissimilarities, missing observations and a valid non-Euclidean metric. Record objective values, signed residuals and evidence references. Verify that encoding never overwrites native observations.

For MVP-1, compare exhaustive native search with heuristic retrieval and, where justified, certified pruning. Report candidate recall, verification calls, latency and index maintenance cost separately. A correct result for one query is not a general recall guarantee.

For MVP-2, preserve independent BU identities, perspective versions and evidence lineage. Compare selective distillation with external guest calling and direct transfer. Require independent receiving-unit tests before promoting an assimilated capability.

For MVP-3, compare fixed insertion, local adjustment, professional branching and global reconstruction. Both incremental and batch methods should be allowed to reuse existing native observations. Evaluate protected core performance as well as aggregate error.

Consult [implementation/README.md](implementation/README.md) for the implementation entry point and the [MVP validation roadmap](research/MVP-VALIDATION-ROADMAP.md) for acceptance gates. These are planned implementation paths, not claims that a complete runtime is available.

## 8. Read results with the correct qualification

The repository distinguishes mathematical results under stated assumptions, proposed engineering contracts, synthetic fixtures, research rationale and empirical evidence. These categories are not interchangeable.

A small fixture can establish a counterexample or illustrate a mechanism. It cannot establish a general performance advantage. An observed maximum residual cannot automatically certify unobserved pairs. A lower average distortion cannot excuse degradation of a protected core capability. A successful coordinate alignment cannot establish semantic compatibility. Multiple copies of one evidence source do not constitute independent corroboration.

The strong competing architectures and methods in the baselines document must remain available even when they outperform a proposed MSCWEA mechanism. Numerical targets in the research documents are candidate pilot gates, to be frozen before the corresponding experiments. No universal superiority, production readiness or biological validation is claimed by this release.

## 9. Contribute a small, independent relay

A useful contribution need not implement the entire architecture. Select one claim or residual, identify its revision and scope, state the competing explanation, and propose the smallest meaningful test. Include data or generation instructions, environment, baseline, metrics, raw results, limitations and remaining questions. Preserve negative results and distinguish missing evidence from contradictory evidence.

A candidate structural change should be reversible, evidence-linked and independently qualified. A rollback must preserve the history of failed changes and later independent evidence. Avoid forcing every specialist into one coordinate space or every contribution into a full merge.

See [relay/README.md](relay/README.md), [RELAY-INVITATION.md](RELAY-INVITATION.md) and [OPEN-RESIDUALS-AND-RELAY.md](research/OPEN-RESIDUALS-AND-RELAY.md).

## 10. Where to go next

Use [CONTENTS.md](CONTENTS.md) for the full inventory, [GLOSSARY.md](GLOSSARY.md) for terminology, [FIGURE-INDEX.md](FIGURE-INDEX.md) for conceptual illustrations, and [FUTURE-DIRECTIONS.md](FUTURE-DIRECTIONS.md) for research beyond the initial MVP. Use [CITATION.cff](CITATION.cff) for citation metadata and the released repository record for the DOI when assigned. Do not infer a DOI from the repository name.

The shortest useful path is to read one paper, reproduce one fixture, challenge one assumption and preserve one residual for the next investigator.

> **Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity. Validate before promotion.**
