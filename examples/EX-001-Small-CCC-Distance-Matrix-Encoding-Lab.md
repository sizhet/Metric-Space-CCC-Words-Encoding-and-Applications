# EX-001 — Small CCC Distance Matrix Encoding Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed reproducible laboratory protocol; synthetic fixtures; open validation  
**License:** Apache-2.0

## 1. Purpose

This laboratory establishes the smallest useful bottom-up implementation of evidence-linked CCC words encoding. It starts with explicit pairwise native observations rather than pretrained language embeddings. Its objective is to determine whether a computational representation can be constructed, evaluated and traced back to its source without changing native structural knowledge.

The lab separates three questions: whether the observed distances admit an exact Euclidean representation, whether a selected dimension and optimization objective provide a useful approximation, and whether the resulting computational artifact retains evidence resolution. Success on one question does not imply success on the others.

Related documents: [MSCWEA-003](../papers/MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md), [MSCWEA-004](../papers/MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md), [SPEC-001](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md), and [SPEC-002](../specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md).

![Native CCC to Euclidean encoding](../figures/Fig-002-Native-CCC-to-Euclidean-Encoding.png)

*Conceptual architecture; not an experimental result.*

## 2. Scope and experimental controls

Use one manually configured Perspective, one version-fixed CCC definition, symmetric nonnegative scalar dissimilarities and unit observation weights. The labels below are synthetic UTN aliases, not canonical UTN identifiers or measured semantic distances. A real implementation must resolve them through the existing UTN and Subject-SOS contracts.

Run on a CPU with Python 3 and NumPy. SciPy is optional for numerical minimax optimization. No LLM, external service, ANN index or distributed infrastructure is required. Use float64, a numerical tolerance of $10^{-8}$ for the exact fixture, and a fixed random seed for any randomized extension. Record software versions, solver configuration, input digest and elapsed time. Do not interpret timing from these tiny fixtures as evidence of production speedup.

## 3. Native observation fixtures

### Fixture A: exact two-dimensional geometry

| UTN alias | Illustrative name | Hidden construction coordinate |
|---|---|---|
| A | Concept Alpha | (0, 0) |
| B | Concept Beta | (3, 0) |
| C | Concept Gamma | (0, 4) |
| D | Concept Delta | (3, 4) |

The construction coordinates generate the fixture; the encoder receives only the distance matrix.

| Native CCC distance | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 3 | 4 | 5 |
| B | 3 | 0 | 5 | 4 |
| C | 4 | 5 | 0 | 3 |
| D | 5 | 4 | 3 | 0 |

All six unordered observations have unit weight. The diagonal is a declared self-distance convention, not six additional evidence records. The matrix is symmetric by fixture construction; symmetry is not assumed for arbitrary CCC definitions.

### Fixture B: incompatible relational observations

| Native CCC dissimilarity | A | B | C |
|---|---:|---:|---:|
| A | 0 | 1 | 3 |
| B | 1 | 0 | 1 |
| C | 3 | 1 | 0 |

The triangle inequality fails because $3>1+1$. This fixture is a valid synthetic relational dissimilarity input, but is not a qualified metric. An adapter that requires metric qualification must reject it; an approximation adapter that explicitly accepts nonmetric dissimilarities may process it while preserving the qualification failure.

### Fixture C: a metric that is not Euclidean

Use four vertices of a unit cycle with adjacent distances 1 and opposite distances 2. The distance matrix is

$$D_C=\begin{pmatrix}0&1&2&1\\1&0&1&2\\2&1&0&1\\1&2&1&0\end{pmatrix}.$$

This is a shortest-path metric. It cannot be embedded isometrically in any Euclidean dimension: equality in the triangle inequality for A–B–C and A–D–C would require B and D to occupy the same midpoint, contradicting their distance 2. This distinguishes metric qualification from Euclidean qualification.

## 4. Evidence-linked input contract

Every off-diagonal observed pair has a stable observation identifier, comparison context and evidence reference. The following illustrative record for Fixture A is an adapter-level example, not a replacement for SPEC-001.

```yaml
observation_id: fixture-A-AB-v1
object_refs: [fixture:A, fixture:B]
comparison_context_ref: fixture:context-v1
perspective_ref: fixture:perspective-v1
ccc_definition_ref: fixture:ccc-v1
native_distance: 3.0
observation_weight: 1.0
pre_folding_structure_ref: fixture:A-AB-components-v1
alignment_ref: fixture:A-AB-alignment-v1
scoring_tree_ref: fixture:A-AB-tree-v1
evidence_refs: [fixture:A-AB-construction-v1]
qualification: synthetic_fixture
```

The referenced component record contains horizontal and vertical differences `(3, 0)`; the fixture scoring tree uses the square root of their squared sum. For all other Fixture A pairs, generate analogous records from the hidden construction coordinates. For B and C, record the explicitly assigned relational values and their synthetic construction provenance; do not fabricate geometric component records.

The input adapter MUST reject unresolved mandatory references, inconsistent duplicate observations, nonfinite values and mixed comparison contexts. Unknown pairs MUST remain unknown rather than being converted to zero. Confidence, uncertainty and optimization weight remain distinct.

## 5. Encoding objectives

For observed unordered pairs $\Omega$, define

$$\widehat D_{ij}=\|x_i-x_j\|_2,\qquad R_{ij}=D_{ij}-\widehat D_{ij}.$$

Positive residual indicates compression; negative residual indicates stretching. Neither sign establishes semantic equivalence or structural error.

The weighted stress objective is

$$S(X)=\sum_{(i,j)\in\Omega}q_{ij}R_{ij}^2.$$

The minimax objective is

$$E_\infty(X)=\max_{(i,j)\in\Omega}|R_{ij}|.$$

Report both objectives even if only one is optimized. For unit weights, RMSE is $\sqrt{S/|\Omega|}$. Classical multidimensional scaling (MDS) is a spectral baseline that minimizes a Gram-matrix approximation criterion, not necessarily distance stress or minimax distortion. Do not mislabel its output as a minimax solution.

## 6. Classical MDS baseline

For a complete symmetric matrix, form

$$J=I-\frac{1}{n}\mathbf{1}\mathbf{1}^{T},\qquad G=-\frac12 JD^{\circ 2}J.$$

Here $D^{\circ 2}$ denotes elementwise squaring. A complete distance matrix is Euclidean if and only if the centered Gram matrix is positive semidefinite, under the declared symmetric, hollow, nonnegative input conditions. Its rank gives the minimum exact embedding dimension. Retain the largest positive eigenvalues and corresponding eigenvectors for a dimension-limited approximation.

Negative eigenvalues are diagnostics, not native observations to be deleted. Truncation creates a computational approximation. Coordinate translation, rotation and reflection do not alter Euclidean pair distances; compare distances rather than raw coordinate values.

## 7. Minimal executable reference

Save the following as a local Python script if implementing the lab. It is an illustrative computational kernel, not a full SPEC-001/002 conformant runtime. Evidence storage and versioned publication are separate integration tasks.

```python
import numpy as np

A = np.array([[0,3,4,5],[3,0,5,4],[4,5,0,3],[5,4,3,0]], dtype=float)
B = np.array([[0,1,3],[1,0,1],[3,1,0]], dtype=float)
C = np.array([[0,1,2,1],[1,0,1,2],[2,1,0,1],[1,2,1,0]], dtype=float)

def classical_mds(D, k, tol=1e-10):
    D = np.asarray(D, dtype=float)
    assert D.ndim == 2 and D.shape[0] == D.shape[1]
    assert np.isfinite(D).all() and (D >= 0).all()
    assert np.allclose(D, D.T, atol=tol, rtol=0)
    assert np.allclose(np.diag(D), 0, atol=tol, rtol=0)
    assert 1 <= k <= len(D)
    n = len(D)
    J = np.eye(n) - np.ones((n,n))/n
    G = -0.5 * J @ (D**2) @ J
    vals, vecs = np.linalg.eigh(G)
    order = np.argsort(vals)[::-1]
    vals, vecs = vals[order], vecs[:, order]
    keep = np.flatnonzero(vals > tol)[:k]
    X = vecs[:, keep] * np.sqrt(vals[keep])
    X = np.pad(X, ((0,0),(0,k-X.shape[1])))
    return X, vals

def evaluate(D, X):
    H = np.linalg.norm(X[:,None,:] - X[None,:,:], axis=2)
    i,j = np.triu_indices(len(D), 1)
    r = (D-H)[i,j]
    return H, r, float(r@r), float(np.sqrt(np.mean(r*r))), float(np.max(np.abs(r)))

for name, D, k in [('A2',A,2),('A1',A,1),('B1',B,1),('C2',C,2)]:
    X, eigenvalues = classical_mds(D,k)
    H,r,stress,rmse,maxerr = evaluate(D,X)
    print(name, eigenvalues, 'stress',stress,'RMSE',rmse,'max',maxerr)
    if name == 'A2':
        assert maxerr < 1e-8
    if name in ('B1','C2'):
        assert eigenvalues.min() < -1e-8

# Analytically certified minimax solution for Fixture B.
X_star = np.array([[0.0],[4/3],[8/3]])
_,r,stress,rmse,maxerr = evaluate(B,X_star)
assert np.isclose(maxerr,1/3)
assert np.isclose(stress,1/3)
print('B minimax',r,stress,rmse,maxerr)
```

## 8. Analytic expectations and minimax certificate

Fixture A has centered Gram eigenvalues 16, 9, 0, 0. Two dimensions recover all distances; one dimension cannot recover the rectangle exactly. The one-dimensional spectral baseline retains the vertical coordinate, yielding distances AB=0, AC=4, AD=4, BC=4, BD=4, CD=0. Its stress is 20, RMSE is $\sqrt{20/6}$ and maximum distortion is 3.

Fixture B has centered Gram eigenvalues $4.5,0,-5/6$. For any Euclidean representation with maximum absolute error $e$, the triangle inequality requires

$$3-e\leq\widehat D_{AC}\leq\widehat D_{AB}+\widehat D_{BC}\leq2+2e.$$

Therefore $e\geq1/3$. Coordinates $(0,4/3,8/3)$ attain this lower bound. The residuals in pair order AB, AC, BC are $(-1/3,+1/3,-1/3)$. Stress is $1/3$ and RMSE is $1/3$. This is a global minimax certificate for this fixture, not a general guarantee for arbitrary numerical solvers.

Fixture C has centered Gram eigenvalues 2, 2, 0, -1. Its two-dimensional spectral approximation is a square with side $\sqrt2$ and diagonals 2. Its maximum distortion is $\sqrt2-1$, and its stress is $4(\sqrt2-1)^2$. No dimension can yield zero distortion for this fixture.

## 9. Residual registry and evidence drilldown

For every observed pair, emit a derived record containing the observation reference, encoding version, predicted distance, signed residual, absolute residual and coordinate frame. Example for Fixture B under the certified minimax solution:

```yaml
residual_id: fixture-B-AC-minimax-v1
observation_ref: fixture-B-AC-v1
encoding_ref: fixture-B-minimax-v1
native_distance: 3.0
encoded_distance: 2.6666666666666665
signed_residual: 0.3333333333333335
bound_scope: observed_fixture_B_pairs_only
investigation_status: open
```

A pair selection MUST resolve the native observation and its evidence, not reconstruct the original evidence from the vector. Preserve any unavailable or restricted evidence as an explicit leftover. The fixture's triangle inconsistency is a diagnostic; it is not authorization to modify the native value 3.

## 10. Sparse observation challenge

Remove A–D from Fixture A and mark it unknown. The dense classical MDS adapter MUST refuse the incomplete matrix. An optional masked-stress adapter may optimize over the remaining five observations only. The held-out distance 5 may be used for evaluation, but must not enter the training objective or anchor selection.

The five observed distances admit more than one geometric realization: with B and C fixed, A and D can lie on the same or opposite sides of their connecting line. Therefore an exact observed fit does not guarantee the missing distance. Report the held-out prediction, initialization, and any ambiguity. Do not label the predicted distance as native evidence or extend the observed maximum distortion to the missing pair.

## 11. Dimension and objective experiment

Run A at dimensions 1, 2 and 3; B and C at dimensions 1 and 2. Compare spectral MDS, optional weighted stress optimization and optional minimax optimization. For numerical optimizers record termination status, initializations, objective and best feasible solution. A local solver success flag is not a global certificate.

A visualization projection may use two dimensions even when a computational encoding uses more. Report their residuals separately. If a plot is produced, label the perspective, encoding version and whether displayed edges are observed or predicted. Never infer native distance from screen pixels.

## 12. Acceptance tests

| ID | Test | Required result |
|---|---|---|
| T01 | A, dimension 2 | Maximum error below $10^{-8}$ |
| T02 | A, dimension 1 | Nonzero distortion; stress 20 for spectral baseline |
| T03 | A, dimension 3 | Exact distances; redundant dimension allowed |
| T04 | B metric qualification | Triangle violation recorded |
| T05 | B minimax certificate | Maximum error $1/3$ within tolerance |
| T06 | C metric qualification | Metric passes; Euclidean qualification fails |
| T07 | C spectral approximation | Negative Gram eigenvalue retained in diagnostics |
| T08 | Missing A–D | Dense adapter refuses; no zero imputation |
| T09 | Mixed perspective versions | Input rejected or explicitly separated |
| T10 | Evidence drilldown | Pair resolves to original observation and evidence |
| T11 | Native immutability | Input digest unchanged after encoding |
| T12 | Bound qualification | Observed maximum not applied to unknown pairs |
| T13 | Coordinate transformation | Rigid transformation preserves pair distances |
| T14 | Stale encoding | Changed native version invalidates dependent qualification |

These are proposed acceptance tests. The reference kernel covers only a subset; a full conformance harness must implement the remaining structural and lifecycle checks.

## 13. Output artifacts and reproducibility

Suggested local run directory:

```text
runs/EX-001/<run-id>/
  manifest.json
  native-observations.jsonl
  evidence-registry.jsonl
  coordinates.csv
  residuals.csv
  metrics.json
  qualification-report.json
  test-report.json
  explicit-leftovers.jsonl
```

Keep the source snapshot immutable. Each result must identify its input digest, solver and dimension, objective, observation mask, tolerance and evidence references. Record expected values separately from measured values. A failed run remains useful evidence and must not be silently replaced by a successful run.

## 14. Falsification and limitations

Reject an implementation that claims exact recovery for B or C, conflates spectral MDS with minimax optimization, loses evidence links, silently fills unknown distances, or overwrites native observations. A failed exact test for A indicates a computational or data-contract defect rather than an interesting structural residual.

This experiment does not establish semantic validity of CCC distances, large-scale efficiency, superiority over language embeddings, or generalization to unobserved relationships. The fixtures are deliberately small and synthetic. Their purpose is mathematical and structural conformance. Real-world CCC construction, perspective qualification, sparse active observation acquisition and lifecycle economics require separate experiments.

## 15. Relay and next laboratory

The next experiment, [EX-002](EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md), extends this baseline to competing optimization objectives, weighted observations and evidence-linked investigation of high-distortion pairs. [EX-004](EX-004-Two-Phases-Localization-and-Recall-Lab.md) will test whether qualified computational representations preserve candidate recall while reducing native computation.

The first engineering milestone is not a visually attractive map. It is a reproducible, evidence-linked computational artifact whose successes, failures and unresolved relationships can all be inspected.

> Encode the observations. Measure the distortion. Preserve the evidence. Make the residual explicit.
