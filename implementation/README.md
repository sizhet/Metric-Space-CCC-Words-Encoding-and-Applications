# MSCWEA — Implementation Entry Point

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Subtitle:** Evidence-Linked Euclidean Encoding, Bidirectional Distillation, and Growing Structural Intelligence  
**Research attribution:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**License:** Apache-2.0  
**Status:** Proposed implementation roadmap; open validation

[Repository overview](../README.md) · [Start here](../START-HERE.md) · [Contents](../CONTENTS.md) · [Validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

## 1. Purpose and implementation status

This directory is the engineering entry point for MSCWEA. Its purpose is to turn the research specifications into small, reproducible, independently testable computational capabilities. It is not a claim that a production implementation, package, distributed Brain Unit (BU) platform, or validated intelligence ecology already exists.

The initial objective is deliberately modest: preserve native CCC observations, construct an evidence-linked Euclidean representation, measure its distortion, and demonstrate how that representation can assist native localization without silently replacing native judgment.

The longer-term objective is to investigate whether independently evolving professional BUs can exchange qualified intelligence while preserving their local capabilities and diversity.

**Spec-First. Conformance Before Runtime. Bottom-Up MVP. Explicit Leftover.**

## 2. Engineering invariants

The following invariants apply across all implementation stages:

- Native observations, their definitions, evidence references, and versions remain independently addressable. Coordinates cannot overwrite them.
- Missing observations remain unknown; they are not zero distances.
- A distance is interpreted within its declared CCC, perspective, scope, direction, and scale.
- Visualization and computational embeddings are separately qualified artifacts.
- Encoding residuals initiate investigations, not automatic structural modifications.
- Observed maximum distortion is not a certified bound for unseen pairs.
- A qualified proposal is not necessarily authorized for operational commitment.
- Distillation is not assimilation until the recipient demonstrates the required independent capability.
- Preservation failures cannot be compensated by improvements in aggregate loss.
- Every committed structural or computational change must have provenance and a defined recovery procedure.

## 3. Minimal architecture

```mermaid
flowchart TD
    P[Versioned perspective and task policy] --> N[Native CCC observation registry]
    P --> E[Encoding builder]
    N --> E
    E --> V[Versioned vector artifact]
    N --> R[Residual registry]
    V --> R
    V --> L[Phase 1 candidate localization]
    L --> J[Phase 2 native evaluation]
    N --> J
    J --> O[Qualified result and coverage report]
    R --> D[Candidate structural or encoding delta]
    D --> G[Independent qualification and preservation gates]
    G -->|Authorized commit| S[New versioned snapshot]
    G -->|Reject or defer| U[Explicit residual archive]
    S --> N
```

This diagram is a proposed interface organization, not a deployed runtime. The Perspective Control Plane governs the Native Structural Plane and the Euclidean Computational Plane. Phase 0 perspective selection may initially be a manually configured task policy.

The native registry is authoritative for the declared observation and its provenance, not an assertion of universal truth. The computational plane is a replaceable surrogate.

## 4. Specification-to-component map

| Proposed component | Governing specification | Initial responsibility |
|---|---|---|
| Observation registry | [SPEC-001](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md) | Identity, CCC scope, distance, evidence and version |
| Encoding builder | [SPEC-002](../specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md) | Coordinates, objective, distortion and validity |
| Evidence resolver | [SPEC-003](../specs/SPEC-003-Evidence-Linked-Graph-Operations.md) | Drilldown to native alignment and scoring records |
| Localization engine | [SPEC-004](../specs/SPEC-004-Two-Phases-Localization-Contract.md) | Candidate retrieval, native verification and coverage |
| Residual investigator | [SPEC-005](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md) | Residual cases and candidate CDE operators |
| Perspective controller | [SPEC-006](../specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md) | Versioned policies, selection and rollback |
| BU registry and bridge | [SPEC-007](../specs/SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md) | Professional capability discovery and cross-BU calling |
| Merge coordinator | [SPEC-008](../specs/SPEC-008-Reversible-Merge-and-Compatibility-Gates.md) | Compatibility, selective integration and recovery |
| Distillation coordinator | [SPEC-009](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md) | Base–Guest proposals, qualification and assimilation |
| Incremental update manager | [SPEC-010](../specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md) | Local updates, branching and preservation |

Component boundaries are logical. MVP-0 can implement several components as functions in one process. No service decomposition is required.

## 5. Four-stage implementation roadmap

### MVP-0 — Evidence-linked encoding

Start with 20–100 synthetic UTN identities and a version-fixed perspective. Use a small complete symmetric distance matrix, followed by sparse observations. Implement classical multidimensional scaling as a baseline, weighted stress and a minimax challenger. Record random seeds, objective settings, coordinate frame, solver status and residuals.

The first deliverable is a reproducible observation-to-encoding-to-evidence loop. Use [EX-001](../examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md) and [EX-002](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md).

Exit conditions: native records remain unchanged; exact Euclidean fixtures reconstruct within declared tolerance; non-Euclidean and inconsistent inputs are reported honestly; evidence drilldown resolves; missing observations are not fabricated.

### MVP-1 — Euclidean-assisted Two-Phases Localization

Expand to approximately 100–1,000 identities, subject to resource budget. Compare exhaustive native evaluation, native indexing where applicable, exact vector retrieval and approximate vector retrieval. Use [EX-004](../examples/EX-004-Two-Phases-Localization-and-Recall-Lab.md) as the principal entry point.

Measure candidate recall, native calls, end-to-end latency, index construction and maintenance cost, and evidence-resolution success. Add manually defined alternative perspectives using [EX-006](../examples/EX-006-Perspective-Selection-and-Rollback-Lab.md). Investigate residual-driven proposals with [EX-003](../examples/EX-003-UTN-Merge-and-Branch-Investigation-Lab.md) and closure retrieval with [EX-005](../examples/EX-005-Geo-and-Multi-Closure-Visualization-Lab.md).

Exit conditions: coverage status is explicit, certified exclusions are sound in scope, and any comparative benefit is reported against a competent native baseline. Failure to achieve speedup is a valid negative result.

### MVP-2 — Professional BUs and bidirectional distillation

Implement two or three logical BUs within one process. Give each a local native registry, perspective policy, encoding artifact and qualification policy. Introduce sparse bridges and Base–Guest requests. Use [EX-007](../examples/EX-007-Cross-BU-Alignment-and-Bridge-Lab.md), [EX-008](../examples/EX-008-All-in-One-versus-Professional-BU-Lab.md), and [EX-009](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md).

Compare independent specialists, unconditioned global, conditioned global, federated and hybrid organizations under matched resource budgets where feasible. Compare passive transfer, random or uncertainty-based acquisition, and residual-driven active distillation. Include false evidence, incompatible perspectives and duplicate evidence lineages.

Exit conditions: incompatible proposals cannot silently commit; guest-disabled tests distinguish assistance from assimilation; local protected capabilities survive accepted changes; rollback restores the declared scope.

### MVP-3 — Incremental growth and evolutionary economy

Use [EX-010](../examples/EX-010-Incremental-Encoding-and-Long-Tail-Branching-Lab.md) to compare fixed insertion, local re-encoding, professional branching and global reconstruction. Track both immediate and cumulative costs across repeated updates. Retain a periodic batch challenger to detect path dependence.

Exit conditions: preservation gates are enforced; stale candidates cannot commit; rollback and replay preserve independent subsequent observations; comparative results include long-tail tasks and not merely frequently used core tasks.

**Incremental by default; reconstruction by evidence.** This is a proposed engineering policy, not a theorem of universal efficiency.

## 6. Proposed implementation directory structure

Only this README is required for the initial research release. The following is a candidate future layout, not an inventory of existing source files.

```text
implementation/
├── README.md
├── pyproject.toml                 # planned
├── src/mscwea/                    # planned
│   ├── observations.py
│   ├── encoding.py
│   ├── evidence.py
│   ├── residuals.py
│   ├── localization.py
│   ├── perspectives.py
│   ├── brain_units.py
│   ├── bridges.py
│   ├── merge.py
│   ├── distillation.py
│   └── evolution.py
├── fixtures/                      # planned
├── tests/                         # planned
│   ├── conformance/
│   ├── falsification/
│   └── integration/
├── experiments/                   # planned
└── results/                       # planned
```

Do not create empty modules merely to make the tree appear complete. Introduce each module when a fixture and its acceptance criteria justify it.

## 7. Suggested local environment

A CPU-only Python environment is sufficient for the first experiments. Suggested tools are NumPy for numerical operations, SciPy for optimization, scikit-learn for baseline embedding and retrieval, pytest for conformance tests, and Matplotlib for diagnostic plots. JSON or JSON Lines can hold initial immutable observation and experiment records. SQLite may be introduced when indexing and transactional persistence become useful.

These are proposed dependencies, not a tested compatibility matrix. The following commands prepare an exploratory environment; they do not install an MSCWEA package or run an existing test suite.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy scipy scikit-learn pytest matplotlib
python -m pip freeze > environment-lock.txt
```

Record Python version, operating system, numerical library versions and hardware in experiment manifests. Pin tested dependencies before publishing reproducible results. No GPU, external LLM API, vector database or distributed message broker is required for MVP-0.

## 8. Numerical contracts and a minimal executable fixture

For a declared symmetric native observation $D_{ij}$ and coordinates $x_i$, define encoded distance $\widehat D_{ij}=\lVert x_i-x_j\rVert_2$ and signed encoding residual $R_{ij}=D_{ij}-\widehat D_{ij}$.

Weighted stress minimizes $\sum_{(i,j)\in\Omega}q_{ij}R_{ij}^2$, while minimax encoding minimizes $\max_{(i,j)\in\Omega}|R_{ij}|$. The observation set $\Omega$ must be explicit. Optimization weights are not automatically evidence confidence. A solver result is not a certificate of global optimality.

The following dependency-free fixture tests the sign convention, exact reconstruction, preservation of native records and a conditional exclusion rule. It is not an embedding optimizer.

```python
from math import isclose

native = {('A', 'B'): 2.0, ('A', 'X'): 1.0, ('B', 'X'): 1.0}
before = dict(native)
coords = {'A': 0.0, 'B': 2.0, 'X': 1.0}
residual = {pair: d - abs(coords[pair[0]] - coords[pair[1]])
            for pair, d in native.items()}
assert all(isclose(r, 0.0, abs_tol=1e-12) for r in residual.values())
assert native == before
assert ('X', 'Y') not in native
assert isclose(0.8 - 0.3, 0.5)
assert isclose(0.3 - 0.8, -0.5)

# A stipulated certified bound, valid only for this synthetic case.
encoded, epsilon, threshold = 0.8, 0.1, 0.5
lower = max(0.0, encoded - epsilon)
assert lower > threshold
assert all(d > threshold for d in (0.7, 0.8, 0.9))
# Equality is not safe exclusion for an inclusive threshold.
assert not (max(0.0, 0.75 - 0.25) > threshold)
print('Minimal contract fixture passed')
```

For a certified bound $|D-\widehat D|\le\epsilon$, exclusion from an inclusive native threshold $T$ is sound only when $\max(0,\widehat D-\epsilon)>T$. Without a valid bound, vector retrieval is heuristic unless completeness is established by another method. Approximate index omission must be accounted for separately.

## 9. Proposed data and interface boundaries

The following pseudocode illustrates responsibility boundaries rather than a new normative schema. SPEC-001 through SPEC-010 remain authoritative for their respective contracts.

```text
snapshot = registry.read(scope, version)
artifact = encoder.fit(snapshot, perspective, objective)
residuals = evaluator.compare(snapshot, artifact)
candidates = locator.retrieve(query, artifact, budget)
result = native_verifier.evaluate(query, candidates, snapshot)
report = coverage_assessor.assess(result, candidates, bound_scope)
proposal = investigator.propose(residuals, evidence, policy)
qualification = gates.evaluate(proposal, baseline_snapshot)
if qualification.all_required_pass and authorized(proposal):
    commit_if_baseline_current(proposal)
else:
    archive_explicit_residual(proposal, qualification)
```

A candidate record should reference the baseline version, affected identities and observations, perspective, evidence lineage, proposed delta, required tests, expected preservation scope and recovery plan. Use stable UTN identities (Universal Type and Name) rather than coordinate equality for identity resolution.

Persist native and computational artifacts separately. A change to native observations, folding rules or perspective may invalidate dependent artifacts. Mark them stale and requalify them before use.

## 10. Qualification and preservation gates

| Gate | Required evidence |
|---|---|
| G01 Native integrity | No unauthorized native mutation |
| G02 Evidence resolution | Traceable alignment, scoring and provenance references |
| G03 Numerical conformance | Declared tolerances and correct residual semantics |
| G04 Bound safety | No unsupported certified exclusion |
| G05 Coverage disclosure | Explicit complete, probabilistic, heuristic or unassessed status |
| G06 Structural authorization | Independent evidence and authorized CDE commitment |
| G07 Perspective governance | Versioned selection, scope and rollback |
| G08 Bridge compatibility | Identity, semantics and evidence compatibility |
| G09 Distillation qualification | Independent recipient validation and lineage checks |
| G10 Preservation | Protected task, relation and diversity constraints |
| G11 Reversibility | Recovery test and dependency-aware replay |
| G12 Comparative utility | Fair baselines and complete lifecycle accounting |

Use PASS, FAIL, NOT_ASSESSED and justified NOT_APPLICABLE. A required gate that has not been assessed cannot be treated as passed. Comparative utility is a research outcome; a negative outcome can still be archived as a valid experiment, but cannot justify a superiority claim.

## 11. Benchmark and falsification policy

Report distortion (RMSE, maximum absolute residual, protected-pair residual), localization (recall, precision, native calls, false exclusions), and lifecycle cost (build, update, retrieval, verification, communication, audit and rollback). Separate wall-clock time from operation counts. Include repeated runs, seeds, dataset provenance and uncertainty where appropriate.

Compare equal-capacity and equal-cost configurations separately. Allow batch and incremental baselines the same legitimate native observation reuse. A conditioned global representation is an essential challenger to specialist architectures; perspective separation does not by itself establish the necessity of physically separate BUs.

Record counterexamples, inconclusive results and invalid experiments separately. See [Baselines and Related Work](../research/BASELINES-AND-RELATED-WORK.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), and [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

## 12. Minimal experiment manifest

The following candidate YAML template is intentionally small. Null fields mean not yet measured, not zero.

```yaml
experiment_id: EXP-001
status: PLANNED
specification: SPEC-002
fixture: EX-001
code_revision: null
native_snapshot: null
perspective_version: null
seed: 42
baseline: classical_mds
challenger: weighted_stress
metrics:
  rmse: null
  maximum_absolute_residual: null
  candidate_recall: null
  lifecycle_cost: null
qualification:
  numerical_conformance: NOT_ASSESSED
  native_integrity: NOT_ASSESSED
  evidence_resolution: NOT_ASSESSED
explicit_residuals: []
```

Retain raw measurements, scripts, logs and environment information alongside summaries. Do not include private evidence or restricted datasets in public artifacts without authorization.

## 13. Implementation relay and open questions

The smallest useful contribution is a reproducible fixture with a declared contract, a baseline, an acceptance criterion and an explicit record of failure or success. A contributor may implement one component without implementing the entire architecture.

Priority open questions include sparse observation acquisition, out-of-sample distortion qualification, robust perspective selection, cross-BU bridge cost, independent assimilation testing and the long-term economics of local versus global reconstruction. LLM-assisted proposals, humanistic computing and biological analogies remain optional research extensions rather than prerequisites for the initial runtime.

Use the [Relay Invitation](../RELAY-INVITATION.md), [Relay directory](../relay/README.md), and [Open Residuals](../research/OPEN-RESIDUALS-AND-RELAY.md) to preserve work for subsequent investigators. New substantial research modules may be organized as independent `relay/RP-NNN-Short-Title/` packages.

## 14. Closing principle

Build the smallest valid loop before expanding the architecture. Preserve the native intelligence before optimizing its representation. Qualify transferred intelligence before committing it. Measure the cost of evolution before claiming scaling advantages.

> Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity. Validate before promotion.
