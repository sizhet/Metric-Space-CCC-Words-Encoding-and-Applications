# MSCWEA Research Relay

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Subtitle:** Evidence-Linked Euclidean Encoding, Bidirectional Distillation, and Growing Structural Intelligence  
**Research attribution:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**License:** Apache-2.0  
**Status:** Open research relay; proposed governance; open validation

[Repository Home](../README.md) · [Start Here](../START-HERE.md) · [Contents](../CONTENTS.md) · [Relay Invitation](../RELAY-INVITATION.md)

## 1. Purpose

This directory is the extension and research-relay interface of MSCWEA. It provides a place for independently scoped research contributions, executable experiments, counterexamples, alternative architectures, and subsequent methodological developments without requiring the original research release to be rewritten whenever new intelligence becomes available.

A Relay Piece is not merely an appendix. It is an independently addressable research object with a declared question, scope, dependencies, evidence, qualification status, and unresolved residuals. It may extend, challenge, refine, or supersede a particular claim without accepting the entire MSCWEA framework.

The initial release establishes the interface rather than claiming that a relay runtime or a populated research ecology already exists. No RP identifier below is reserved for an actual completed contribution.

> Grow intelligence locally. Transfer it selectively. Preserve its diversity. Relay its unresolved questions.

## 2. Relay as an Intelligence Ecology

MSCWEA proposes that specialized Brain Units (BUs) may develop independently and cooperate through explicit interfaces. The same organizational idea can be applied, as a research analogy, to scientific collaboration.

An existing release can serve as a Base; an independent Relay Piece can serve as a Guest. The Guest may offer a method, an observation, a competing perspective, a counterexample, or an implementation. The Base evaluates the contribution within its own declared scope and may integrate a qualified delta, preserve it independently, or branch into a new research direction.

The roles are relative rather than hierarchical. A Guest may subsequently become the Base of another investigation. Bidirectional exchange need not imply identical knowledge, common coordinates, or a unified architecture.

This analogy does not establish that a document repository implements computational distillation or assimilation. Those capabilities require separate engineering validation under [SPEC-009](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md).

```mermaid
flowchart TD
    A[Base research snapshot] --> B[Explicit residual or research question]
    B --> C[Independent Guest Relay Piece]
    C --> D[Compatibility and evidence review]
    D --> E[Independent qualification]
    E --> F[Qualified delta proposal]
    E --> G[Independent branch or negative result]
    E --> H[Deferred investigation]
    F --> I[Authorized versioned integration]
    I --> J[Next research relay]
    G --> J
    H --> J
```

## 3. Research Entry Points

The following are suggested entry points, not assigned Relay Pieces. Contributors may select a smaller problem within any entry or propose a different question.

| Track | Smallest useful contribution | Starting point |
|---|---|---|
| Native CCC encoding | A reproducible distance matrix with explicit assumptions | [EX-001](../examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md) |
| Distortion and evidence | A minimax counterexample or evidence-resolution test | [EX-002](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md) |
| Structural evolution | A case where residuals do or do not justify investigation | [EX-003](../examples/EX-003-UTN-Merge-and-Branch-Investigation-Lab.md) |
| Localization | A fair native-index versus vector-assisted comparison | [EX-004](../examples/EX-004-Two-Phases-Localization-and-Recall-Lab.md) |
| Closure intelligence | An overlapping-closure or centroid-collision fixture | [EX-005](../examples/EX-005-Geo-and-Multi-Closure-Visualization-Lab.md) |
| Perspective governance | A selection failure or dependency-aware rollback test | [EX-006](../examples/EX-006-Perspective-Selection-and-Rollback-Lab.md) |
| Cross-BU bridges | An anchor-alignment failure or sparse bridge experiment | [EX-007](../examples/EX-007-Cross-BU-Alignment-and-Bridge-Lab.md) |
| Intelligence ecology | A capacity-matched conditioned global baseline | [EX-008](../examples/EX-008-All-in-One-versus-Professional-BU-Lab.md) |
| Distillation | A guest-disabled assimilation test or negative-transfer case | [EX-009](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md) |
| Incremental growth | A protected-capability regression or batch challenger | [EX-010](../examples/EX-010-Incremental-Encoding-and-Long-Tail-Branching-Lab.md) |

Parallel theoretical tracks include [humanistic method computing](../extensions/EXT-001-Humanistic-Concepts-and-Logic-as-Digital-Computing-Objects.md), [cross-substrate evolution](../extensions/EXT-007-Biological-and-Digital-Constraint-Driven-Convergent-Evolution.md), and [research calling paths as MTE case studies](../extensions/EXT-008-The-Research-Calling-Path-as-an-MTE-Case-Study.md). These tracks are not prerequisites for the first engineering MVP.

## 4. Modular Relay Piece Convention

Use an independent directory for a substantial contribution. The following is a proposed layout, not an inventory of existing files.

```text
relay/
├── README.md
└── RP-NNN-Short-Research-Title/
    ├── README.md
    ├── papers/
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   ├── OPEN-RESIDUALS-AND-RELAY.md
    │   └── FALSIFICATION-AND-NEGATIVE-RESULTS.md
    ├── figures/
    └── implementation/
```

Only create directories and documents that serve the contribution. A minimal RP may consist of a single README with an analytic counterexample and its derivation. A larger RP may have its own implementation, experiment manifests, datasets, and release history. External repositories may be referenced rather than copied, subject to accessibility and licensing.

Assign an RP number when registering a contribution; avoid conflicting identifiers. Keep stable identifiers across revisions. Preserve earlier versions through version control and cite immutable revisions when results depend on them. Use relative links for internal documents and clearly identify external dependencies.

## 5. Minimal Relay Packet

The following YAML is an illustrative metadata template, not an implemented schema or a submitted contribution.

```yaml
relay_id: RP-NNN
revision: 0.1.0
status: CANDIDATE
title: Short research title
contributors: []
base:
  release: v0.1.0
  commit: null
  claim_refs: []
  spec_refs: []
  residual_refs: []
question: null
scope: null
assumptions: []
perspective_refs: []
method: null
baseline_refs: []
evidence_refs: []
counterevidence_refs: []
independent_evidence_roots: []
qualification:
  applicable_gates: []
  results: []
  limitations: []
proposed_delta: null
protected_capabilities: []
rollback_plan: null
reproduction:
  environment: null
  command: null
  seed: null
  artifacts: []
open_residuals: []
next_relay_questions: []
license: Apache-2.0
```

Null and empty fields represent unresolved or unspecified information, not successful checks. A contributor should distinguish missing evidence from evidence of absence. For a theoretical contribution, reproduction may mean checking a proof or reconstructing an explicit counterexample rather than running software.

## 6. Contribution Types and Qualification

| Contribution type | Appropriate qualification |
|---|---|
| Mathematical result | Definitions, assumptions, derivation, counterexamples |
| Engineering specification | Interface consistency, conformance cases, failure behavior |
| Executable fixture | Reproducible environment, expected outputs, actual outputs |
| Comparative experiment | Fair baselines, held-out cases, resource accounting, uncertainty |
| Structural delta | Native evidence, supporting and opposing evidence, preservation gates |
| Method transfer | Independent task qualification and transfer limitations |
| Negative result | Valid experimental scope, failure mechanism, reproducibility |
| Exploratory hypothesis | Explicit nonclaims and discriminating tests |

Follow the evidence categories in [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md). A documented fixture is not automatically an executed experiment; an executed synthetic fixture is not automatically empirical evidence of broad effectiveness. Do not upgrade a claim merely because several documents repeat the same source.

## 7. Base–Guest Relay and Integration Decisions

The receiving research branch should establish compatibility of identity, CCC definitions, perspective, evidence, and intended capability before proposing integration. Geometric alignment alone does not establish semantic compatibility.

Possible dispositions follow the candidate distillation protocol:

| Disposition | Meaning |
|---|---|
| ACCEPT | A scoped, qualified contribution is eligible for authorized integration |
| ADAPT | A modified contribution must be qualified in its receiving context |
| PRESERVE_AS_GUEST | Retain the independent contribution without claiming assimilation |
| BRANCH | Preserve a distinct perspective, method, or architecture |
| REJECT | Record the incompatible or refuted proposal and its reasons |
| DEFER | Retain the question pending evidence, resources, or qualification |

Acceptance into a research archive is distinct from operational authorization. An accepted research hypothesis may remain unvalidated. A qualified delta still requires an explicit integration decision. A rejected operational delta may remain a valuable archived counterexample.

For merge and compatibility contracts, see [SPEC-008](../specs/SPEC-008-Reversible-Merge-and-Compatibility-Gates.md). For distillation and assimilation, see [SPEC-009](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md).

## 8. Intelligence Preservation and Reversible Evolution

A Relay Piece should not silently overwrite the original observation, change a CCC definition, or redefine a perspective in order to obtain a favorable result. Preserve source identifiers, versions, evidence lineage, and relevant negative results.

Where a proposal affects an existing capability, declare protected behavior and compare before and after under the same evaluation conditions. Aggregate improvements cannot waive a failed hard preservation gate. A rollback must identify dependent changes and preserve later independent contributions where feasible.

Use the Constrained Delta Evolution (CDE) principle: propose a delta, evaluate it, qualify it, authorize it, and retain the information needed to reverse or revise it. For research documents, version control is a useful preservation mechanism, but it is not itself a validated runtime rollback protocol.

See [SPEC-005](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md) and [SPEC-010](../specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md).

## 9. Falsification and Strong Opposing Methods

The relay interface welcomes results that contradict MSCWEA hypotheses. Especially useful comparisons include native indexing against Euclidean-assisted localization; conditioned global models against professional BU ecologies; passive or random acquisition against active distillation; and batch reconstruction against incremental encoding.

Match resources and task scope where possible. Report capacity-matched and cost-matched comparisons separately if they cannot both be satisfied. Include build, update, communication, verification, audit, and rollback costs when claiming evolutionary economy. Give competing methods access to equivalent evidence and caching opportunities.

A negative result should identify the affected claim and its scope. An invalid experiment should be corrected rather than interpreted as falsification. An inconclusive result should remain explicitly inconclusive.

Start with [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md) and [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

## 10. Explicit Leftovers and Next-Relay Interfaces

Every substantial Relay Piece should preserve questions that it could not resolve. A useful residual record includes its identifier, affected claim, observation, competing explanations, missing evidence, proposed discriminating test, and estimated resource requirements.

Distinguish an encoding residual from a native structural inconsistency, a perspective disagreement, a localization omission, and an assimilation failure. These may require different methods and different professional research partners. A large numerical residual is a calling signal, not authorization to merge or branch.

The next investigator should be able to recover the research high-water mark without repeating the entire preceding investigation. A clear unresolved question with a small reproducible fixture can be more valuable than a broad unsupported conclusion.

See [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md).

## 11. Suggested Research Workflow

1. Select one claim, specification, fixture, or residual.
2. Declare the base revision, scope, assumptions, and perspective.
3. Establish the smallest useful experiment or analytic argument.
4. Compare against an appropriate opposing method or counterexample.
5. Record actual evidence, limitations, and failed checks.
6. Submit an independently addressable Relay Piece for review.
7. Record the integration disposition and preserve the next research question.

For a single researcher or a small team, prioritize the four MVP entry fixtures EX-001, EX-004, EX-009, and EX-010. Do not make the full BU ecology or an LLM runtime a prerequisite for reproducing the first encoding fixture. See the [Implementation Guide](../implementation/README.md) and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 12. Attribution, Provenance and Licensing

Preserve the attribution of the base research and identify the actual contributors to each Relay Piece. Record AI assistance transparently where relevant, including model or tool information when available and necessary for reproduction. Human contributors remain responsible for the accuracy, permissions, and integrity of their submissions.

Use the repository's Apache-2.0 license for compatible original contributions. Third-party data, code, figures, and quotations may have separate terms; do not assume the repository license overrides them. Cite external work and preserve source provenance. Do not include confidential information or unauthorized datasets.

An independent Relay Piece may be released and cited separately. Do not invent a DOI, publication date, author identity, or qualification result. Record a DOI only after assignment.

## 13. Relay Registry at v0.1.0

| Registry field | Initial status |
|---|---|
| Relay directory interface | Defined by this document |
| Registered Relay Pieces | None declared in the initial plan |
| Automated relay governance | Not implemented by this document |
| Integration decisions | No decisions asserted |
| Next research entries | Open; see the ten tracks above |

This registry describes the intended initial state, not a live inspection of the repository. Future maintainers should update it when actual contributions are registered, reviewed, branched, or integrated. Do not create empty RP directories merely to populate the registry.

## 14. Invitation

MSCWEA begins with a computational question: how can explicit structural relationships be encoded for efficient computation while preserving their native evidence? It extends that question to the growth, transfer, and preservation of intelligence across specialized populations.

The research organization should embody the same discipline it proposes to study: independent growth, selective exchange, explicit compatibility, evidence-based qualification, and preservation of diversity.

Read one paper. Reproduce one fixture. Challenge one assumption. Preserve one residual. Relay one useful method.

**Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity. Validate before promotion.**

[Return to the repository](../README.md) · [Research Relay Invitation](../RELAY-INVITATION.md) · [Future Directions](../FUTURE-DIRECTIONS.md)
