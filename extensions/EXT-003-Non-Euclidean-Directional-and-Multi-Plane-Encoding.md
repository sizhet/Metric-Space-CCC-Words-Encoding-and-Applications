# EXT-003 — Non-Euclidean, Directional, and Multi-Plane Encoding

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Research extension; proposed architecture and synthetic mathematical fixtures; open validation  
**License:** Apache-2.0

## Abstract

Euclidean encoding provides a useful computational plane for structural comparison and localization, but it does not provide a universal representation of native CCC relationships. Even a valid metric may fail to admit an exact Euclidean embedding. Directional dependencies, logical relations, hierarchy, context-dependent comparisons, and conflicting perspectives introduce additional limitations. This extension proposes a multi-plane encoding ecology in which representation families are selected according to native relationship contracts, task requirements, preservation constraints, and lifecycle economics. Native observations remain authoritative for their declared scope; computational representations are qualified surrogates rather than replacements. Encoding failure becomes a potential source of method learning, evidence acquisition, and structural evolution. Three synthetic mathematical fixtures establish concrete representation boundaries and motivate a specification-first MVP.

## 1. From Euclidean encoding to representation ecology

The original MSCWEA proposition is not that every structural relationship is Euclidean. It is that a useful subset of expensive native comparisons may be transferred into a computational plane where localization is cheaper, while preserving access to native evidence.

![Native CCC to Euclidean Encoding](../figures/Fig-002-Native-CCC-to-Euclidean-Encoding.png)

This extension generalizes the computational plane. A BU may maintain a Euclidean index, a directional graph, a hierarchical representation, and one or more non-Euclidean metric indices simultaneously. Each representation has a contract, a task scope, a version, and explicit limitations. The native plane is not obliged to adopt the geometry of any of them.

The research question changes from “How can every CCC be embedded?” to “Which representation, or combination of representations, supports this task with acceptable loss and cost?” A successful answer may be a decision not to embed a relationship at all.

## 2. Relationship qualification before encoding

Let an observation be indexed by `(source UTN, target UTN, CCC contract, perspective, context, version)`. A scalar distance is only one possible result of comparison. A comparison may instead produce a vector of attributes, a directed score, a Boolean constraint, an interval, or an unresolved evidence record.

| Native relationship | Candidate representation | Required caution |
|---|---|---|
| Symmetric Euclidean distance | Euclidean points | Check dimension and distortion |
| General metric | Metric index, graph metric, approximate embedding | Metric does not imply Euclidean |
| Directional dependency | Directed graph or source/target factors | Preserve ordered endpoints |
| Hierarchical relation | Tree, DAG, hyperbolic candidate | Hierarchy need not be a tree |
| Signed or logical relation | Typed edges, rules, constraint graph | Negation is not negative distance |
| Multi-attribute comparison | Product space or separate planes | Folding requires explicit policy |
| Context-dependent relation | Conditional or versioned planes | Do not mix incompatible contexts |

Missing observations remain unknown. Zero distance, no edge, false proposition, and missing evidence are distinct states. A directed score must not be interpreted as a metric merely because it is numeric. Symmetrization, normalization, and scalarization are explicit transformations, not silent preprocessing.

## 3. Fixture A: a metric that is not Euclidean

Consider the four vertices of a unit square, labeled A, B, C, D in cyclic order, with shortest-path distance along its edges:

```text
      A B C D
A     0 1 2 1
B     1 0 1 2
C     2 1 0 1
D     1 2 1 0
```

This is a valid metric: nonnegative, symmetric, separating distinct vertices, and satisfying the triangle inequality. Yet it is not exactly embeddable in any Euclidean dimension. If A and C are two units apart, and B is one unit from each, equality in the Euclidean triangle inequality forces B to be their midpoint. The same reasoning forces D to be that midpoint. This contradicts the required distance d(B,D)=2.

For a finite symmetric distance matrix D, classical multidimensional scaling uses

$$B=-\tfrac12 JD^{\circ 2}J,\qquad J=I-\tfrac1n\mathbf1\mathbf1^T.$$

Exact Euclidean realizability requires B to be positive semidefinite; its rank determines the minimum embedding dimension. The fixture has eigenvalues -1, 0, 2, 2. Increasing Euclidean dimension cannot eliminate its negative eigenvalue. A two-dimensional positive-eigenvalue approximation produces side distances $\sqrt{2}$ and diagonal distances 2, with maximum absolute error $\sqrt{2}-1$.

The native graph metric, by contrast, represents every distance exactly. This does not prove that graph search is always faster than vector search. It establishes that representation selection has a mathematical, not merely computational, dimension.

## 4. Fixture B: directional relationships and unavoidable folding loss

Suppose A depends on B with score 0.8, whereas B depends on A with score 0.1. These are directional dependency scores on a declared common scale, not metric distances.

Any symmetric scalar surrogate s must satisfy

$$\max(|0.8-s|,|0.1-s|)\geq\tfrac{0.8-0.1}{2}=0.35.$$

The midpoint s=0.45 attains this minimax bound. No increase in the dimension of a single symmetric Euclidean distance can remove the directional information loss. The two signed residuals, defined as native minus surrogate, are +0.35 and -0.35.

A directional graph can retain both observations exactly. A source/target factor model may also represent ordered scores, for example $\widehat a_{ij}=u_i^Tv_j$, where the source and target vectors have different roles. Such a model does not automatically satisfy boundedness, calibration, or metric axioms. Its link function and training objective require qualification.

For the two-object fixture, choose source vectors (0.8,0) and (0,0.1), and target vectors (0,1) and (1,0), respectively. Their cross-products recover the two directed scores. This is a demonstration of representational capacity, not a scalable learning algorithm or evidence of generalization.

The symmetric approximation may still be useful for candidate discovery if its loss is declared. Native directional evidence must remain separately addressable.

## 5. Fixture C: hierarchy and alternative geometry

A rooted tree has a root R, children A and B, and two leaves under each child. Every edge has unit length. Tree distance between siblings is 2; distance between leaves in different branches is 4. The hierarchy is represented exactly by its weighted tree and can be queried through lowest-common-ancestor methods.

Hyperbolic geometry is a candidate for compact approximate representation of branching hierarchies because available volume grows exponentially with radius in constant negative curvature. This motivation is not a guarantee of low distortion for arbitrary CCC graphs. Curvature, dimension, training cost, numerical stability, and retrieval infrastructure must be compared with Euclidean, tree, and graph baselines.

A tree metric need not be an exact Euclidean metric. Nor should a real ontology be forced into a tree: multiple inheritance, cycles in non-taxonomic relations, exceptions, and disputed classification require explicit representation. The original hierarchy and evidence must remain available even if a hyperbolic index is qualified.

## 6. Multi-plane encoding contract

![Perspective Control and Lifecycle](../figures/Fig-007-Perspective-Control-and-Lifecycle.png)

A proposed plane descriptor contains:

```yaml
plane_id: example-directed-dependency-v1
native_snapshot: synthetic-v1
perspective_ref: dependency-perspective-v1
ccc_contract_ref: ordered-dependency-v1
representation_family: directed_graph
relationship_domain: ordered_pairs
score_semantics: dependency_strength
coordinate_frame: null
qualification_scope: synthetic_fixture_only
error_bound_type: NOT_ASSESSED
evidence_resolution: native_observation_ids
status: EXPERIMENTAL
```

The descriptor supplements, rather than replaces, the existing Subject-SOS and Perspective View organization. A plane is a computational artifact with declared dependencies. Multiple planes may share one perspective, and multiple perspectives may use the same representation family without sharing a coordinate frame.

A product space is permissible when component distances and their scales are compatible. For metrics $d_l$ on the same object domain and positive weights $w_l$, the weighted sum $d=\sum_l w_l d_l$ is a metric. This mathematical property does not establish semantic appropriateness. If components are pseudometrics, the combined result separates objects only if the components jointly separate them. Directed scores cannot be inserted into this formula and assumed to yield a metric.

## 7. Plane selection as method learning

The proposed Phase 0 is extended to select both a perspective and a representation family. A task may require a set of planes rather than a single winner. A candidate policy evaluates expected task utility, recall, preservation, uncertainty, and lifecycle cost.

$$\pi^*=\arg\max_{\pi\in\mathcal P_{qualified}}\left[\widehat U_t(\pi)-\lambda\widehat C_t(\pi)\right].$$

Utility and cost must be normalized or otherwise made commensurate before using this illustrative scalar objective. Hard preservation gates are evaluated independently. Unknown costs and utilities must be recorded, not replaced with optimistic defaults.

A selection record should contain task identity, candidate planes, reasons for selection or exclusion, budget, coverage claim, and observed outcome. The candidate set may include native exhaustive search. An LLM may propose a representation or calling path; it does not confer mathematical or empirical qualification.

This is a method-learning opportunity: learn when Euclidean search is sufficient, when directional traversal is necessary, when a hierarchy index is economical, and when multiple planes should be called. Selection failure can become a learning signal even if every individual plane has low distortion.

## 8. Multi-plane Two-Phases Localization

Phase 1 obtains candidates from qualified computational planes. Phase 2 evaluates the relevant native CCC and logical constraints. A union of candidate sets may improve recall, but it increases verification cost. An intersection can reduce cost but may silently remove valid candidates; it is safe only under a justified coverage contract for the task.

For a metric plane, a qualified anchor H yields the lower bound $|d(q,H)-d(H,g)|\le d(q,g)$. For a Euclidean surrogate, a certified absolute error bound yields $\max(0,\widehat d-\epsilon)$. Neither inequality can be transferred without proof to arbitrary directed scores.

If multiple lower bounds are certified for the same native distance, their maximum remains a valid lower bound. Bounds on different native relations must not be combined in this way. ANN omissions, unqueried planes, unknown observations, and incompatible perspectives remain explicit leftovers.

The output should distinguish deterministic completeness, qualified probabilistic coverage, heuristic partial results, and unassessed coverage. A small observed error on training pairs is not a certificate for unseen pairs.

## 9. Residual localization across representations

At least four residual classes should remain distinct:

- Representation residual: native scalar observation minus compatible surrogate.
- Folding residual: information lost through scalarization or symmetrization.
- Perspective differential: disagreement between independently declared views.
- Selection residual: task performance lost by choosing an unsuitable plane or calling policy.

For logical or typed graph relationships, residuals may be missing edges, violated constraints, wrong direction, or unresolved evidence rather than numerical differences. A residual registry should record the relevant type and unit; incompatible residuals must not be summed without an explicit aggregation contract.

A localized residual may trigger additional evidence acquisition, local re-encoding, dimension expansion, a new plane, perspective branching, or a native structural investigation. It does not authorize a native merge or branch by itself. CDE must preserve the distinction between repairing the map and changing the territory.

## 10. Plane evolution, federation, and rollback

A Professional BU may introduce a new representation without reconstructing its existing qualified planes. Another BU may expose a directional bridge or a hierarchy query interface without sharing coordinates. Common UTN anchors and compatible CCC contracts can support selective collaboration; geometric alignment alone cannot establish semantic equivalence.

A candidate plane should pass task, evidence, preservation, and rollback gates before operational promotion. The existing operational manifest remains unchanged during evaluation. Promotion switches to a qualified version; rollback restores a consistent manifest and revalidates dependent deltas. Independently qualified native observations should not be discarded merely because a computational plane is retired.

Incremental growth is preferred when it meets the gates, not as an unconditional requirement. A periodic batch challenger can detect path dependence or accumulated representation loss. Base–Guest distillation may transfer representation-selection methods as well as observations, but imported methods require local validation.

## 11. Reproducible synthetic reference checks

The following Python 3 code requires NumPy. It checks the mathematical fixtures, not a complete multi-plane runtime. All distances and dependency scores are synthetic.

```python
import numpy as np
from itertools import product

D = np.array([[0,1,2,1],[1,0,1,2],
              [2,1,0,1],[1,2,1,0]], dtype=float)
assert np.allclose(D, D.T)
assert np.allclose(np.diag(D), 0)
assert np.all(D[np.triu_indices(4, 1)] > 0)
assert all(D[i,k] <= D[i,j]+D[j,k]
           for i,j,k in product(range(4), repeat=3))
J = np.eye(4) - np.ones((4,4))/4
B = -0.5 * J @ (D**2) @ J
vals, vecs = np.linalg.eigh(B)
assert np.allclose(vals, [-1,0,2,2])
keep = vals > 1e-10
X = vecs[:,keep] * np.sqrt(vals[keep])
Dh = np.linalg.norm(X[:,None,:]-X[None,:,:], axis=2)
err = np.max(np.abs(D-Dh))
assert np.isclose(err, np.sqrt(2)-1)

scores = np.array([0.8, 0.1])
s = scores.mean()
assert np.isclose(s, 0.45)
assert np.isclose(np.max(np.abs(scores-s)), 0.35)
U = np.array([[0.8,0],[0,0.1]])
V = np.array([[0,1],[1,0]])
A = U @ V.T
assert np.allclose([A[0,1], A[1,0]], scores)

paths = {'A1':('R','A','A1'), 'A2':('R','A','A2'),
         'B1':('R','B','B1'), 'B2':('R','B','B2')}
def tree_distance(a,b):
    p,q = paths[a], paths[b]
    common = 0
    for u,v in zip(p,q):
        if u != v:
            break
        common += 1
    return len(p)+len(q)-2*common
assert tree_distance('A1','A2') == 2
assert tree_distance('A1','B1') == 4
print('Gram eigenvalues:', np.round(vals, 8))
print('Euclidean max distortion:', round(err, 6))
print('Symmetric directional loss:', round(max(abs(scores-s)), 6))
print('All fixture assertions passed.')
```

## 12. Bottom-up implementation roadmap

MVP-0 implements a native observation registry and three representation adapters: Euclidean MDS, exact directed graph lookup, and weighted tree distance. It uses fixed manually defined contracts and immutable fixture versions. No LLM is necessary.

MVP-1 adds task-specific candidate selection, native verification, coverage accounting, and representation residual records. Compare single-plane and multi-plane strategies using identical native observations and held-out tasks. Include all build, query, verification, and update costs.

MVP-2 adds graph metrics and a hyperbolic challenger, qualified independently. Introduce versioned plane selection and rollback, then compare incremental updates against batch reconstruction. Use equal resource budgets where possible and disclose differences where not possible.

MVP-3 investigates active plane discovery, cross-BU bridges, and method distillation. Reserve exploratory calls for unknown residuals and evaluate selection on unseen tasks rather than only the tasks used to tune the policy.

## 13. Acceptance criteria and falsification

| ID | Acceptance criterion | Validation status |
|---|---|---|
| A01 | Validate finite metric fixture axioms | Reference check |
| A02 | Detect negative centered Gram eigenvalue | Reference check |
| A03 | Measure Euclidean approximation error | Reference check |
| A04 | Preserve directional minimax loss | Reference check |
| A05 | Recover ordered scores using separate roles | Reference check |
| A06 | Recover exact tree distances | Reference check |
| A07 | Distinguish unknown from zero and false | Planned |
| A08 | Reject incompatible plane contracts | Planned |
| A09 | Resolve native evidence from every result | Planned |
| A10 | Account for candidate coverage and omissions | Planned |
| A11 | Reject unqualified bound-based exclusion | Planned |
| A12 | Preserve protected tasks during plane promotion | Planned |
| A13 | Restore consistent versions during rollback | Planned |
| A14 | Compare lifecycle costs at declared budgets | Planned |

The following hypotheses are open: (H1) representation selection improves qualified task coverage at comparable cost; (H2) directional planes reduce dependency reconstruction error relative to symmetric surrogates; (H3) residual-driven plane branching preserves core intelligence better than unconditional global folding; (H4) learned calling policies improve lifecycle utility relative to fixed policies on held-out tasks.

Falsifying outcomes include no improvement after accounting for routing overhead, a conditioned global challenger matching or exceeding the proposed ecology, excessive maintenance cost, or systematic selection failure on new tasks. The mathematical impossibility fixtures establish representation limits; they do not establish any of these empirical hypotheses.

## 14. Related methods and relay opportunities

Classical MDS, metric indexing, graph shortest paths, asymmetric factorization, and hyperbolic embeddings are established method families. Relevant starting points include Torgerson, *Theory and Methods of Scaling* (1958); Gower, “Some Distance Properties of Latent Root and Vector Methods Used in Multivariate Analysis” (1966); and Nickel and Kiela, “Poincaré Embeddings for Learning Hierarchical Representations” (2017). These are background pointers, not an exhaustive literature review or a claim of novelty for those methods.

The proposed contribution is their evidence-linked, perspective-governed coordination within a growing SI architecture. MES-SI motivates selective calling across organizational planes; DGML-IFL motivates iterative falsification and localization; MET motivates learning the representation-selection method; LMSI motivates language-mediated expression of contracts and candidate methods. These connections are research directions rather than demonstrated equivalences.

Internal reading: [Native CCC Spaces](../papers/MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md), [Encoding Contract](../specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), [Perspective Lifecycle](../specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), [Small Matrix Lab](../examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md), [Cross-BU Lab](../examples/EX-007-Cross-BU-Alignment-and-Bridge-Lab.md), and [Geopolitical Extension](EXT-002-Geopolitical-and-Multi-Closure-Structural-Intelligence.md).

## 15. Conclusion

Euclidean encoding is a powerful computational instrument, not a universal ontology. The ability to identify its limits, select alternative representations, and coordinate their outputs may itself constitute a valuable form of structural method intelligence. A growing encoding ecology should preserve native relationships, make transformation losses explicit, qualify each computational plane for its intended tasks, and evolve through reversible evidence-governed deltas.

**Choose geometry for the relationship. Preserve direction for understanding. Call planes selectively. Verify natively. Evolve without forcing uniformity.**
