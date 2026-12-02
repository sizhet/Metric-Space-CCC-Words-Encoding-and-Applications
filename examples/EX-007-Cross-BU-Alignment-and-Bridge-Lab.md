# EX-007 — Cross-BU Alignment and Bridge Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Synthetic reference experiment; open engineering validation  
**License:** Apache-2.0

## 1. Purpose

This lab investigates whether independently developed professional Encoding Brain Units (BUs) can cooperate without reconstructing their native intelligence or forcing their coordinates into a single global space. It separates identity resolution, semantic compatibility, geometric alignment, bridge construction, and task qualification. Each is a distinct operation with its own evidence and failure conditions.

![Cross-BU alignment and reversible merge](../figures/Fig-009-Cross-BU-Alignment-and-Reversible-Merge.png)

The experiment follows [MSCWEA-011](../papers/MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md), [SPEC-007](../specs/SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md), and [SPEC-008](../specs/SPEC-008-Reversible-Merge-and-Compatibility-Gates.md). It builds on [EX-006](EX-006-Perspective-Selection-and-Rollback-Lab.md).

## 2. Research questions

1. Can shared UTN identities provide sufficient anchors for a qualified coordinate transformation under a common CCC definition?
2. Can sparse cross-BU observations localize useful guest objects without coordinate alignment?
3. Can a perfect geometric fit coexist with incompatible native semantics?
4. Can bridge-assisted search reduce native evaluations while retaining candidate recall under explicit bounds?
5. Can a bridge be suspended without deleting either BU's independently qualified intelligence?

The proposed architecture is a hypothesis about engineering organization, not a claim that federated systems universally outperform joint embeddings.

## 3. Experimental organization

Two BUs, A and B, each maintain a native observation registry, perspective version, encoding artifact, and local index. A owns a query object Q. B owns four candidate objects G1–G4. Three shared anchors H1–H3 are used for fitting, and H4 is reserved as a geometric holdout. A common identity registry resolves the anchors; it does not resolve CCC semantics automatically.

The primary fixture uses a synthetic functional distance, defined as Euclidean distance between two declared numerical attributes in a common unit. This deliberately easy native metric isolates interface and control behavior. A second fixture changes B's CCC definition to a different task perspective while retaining its numerical coordinates. All identities, attributes, and evidence are artificial; no empirical semantic discovery is claimed.

The native plane remains authoritative for the declared task. A coordinate transform is an adapter, not a native observation or a merge authorization.

## 4. Fixture A — Independent coordinate frames

The following table gives the common reference attributes. BU A uses this frame directly. BU B stores its local encoding as row vectors transformed by a 90-degree rotation and translation, $y=xR+t$, where $R=[[0,-1],[1,0]]$ and $t=(10,-4)$.

| UTN | Reference attributes | Owner / role |
|---|---|---|
| H1 | (0,0) | shared fitting anchor |
| H2 | (2,0) | shared fitting anchor |
| H3 | (0,2) | shared fitting anchor |
| H4 | (2,2) | shared holdout |
| Q | (1,1) | A query |
| G1 | (1,1.5) | B candidate |
| G2 | (2,1) | B candidate |
| G3 | (5,1) | B candidate |
| G4 | (8,1) | B candidate |

The native query distances are 0.5, 1, 4, and 7 respectively. The threshold task is to retrieve every B candidate whose native distance to Q is at most 1.1. The exhaustive answer is G1 and G2.

The reference attributes are available to the offline test oracle. The bridge-assisted online search must not inspect these query-to-candidate distances until native verification. The code uses a counted native oracle to enforce this distinction at the function interface.

## 5. Identity and compatibility gates

Before fitting, check the anchor UTN identities, versions, scope, and independent identity evidence. Then check the CCC definition, direction, units, folding semantics, perspective, and version compatibility. This fixture declares a common contract `functional-distance:v1`, `functional-perspective:v1`, and common units. In a real deployment these declarations require semantic review and provenance, not just string equality.

For this lab, the relevant SPEC-008 gates are G1 identity, G2 evidence, G3 CCC, G4 perspective, G5 metric, and G6 encoding. G7 capability is assessed separately through the task. Passing the geometric experiment does not qualify all seven gates for a production merge.

Reject duplicate anchors and rank-deficient fitting geometry. Three non-collinear points suffice for this particular two-dimensional rigid alignment; they do not guarantee a valid transformation for arbitrary embeddings. Holdout error is diagnostic evidence, not a universal bound.

## 6. Fixture A — Orthogonal alignment

Let $Y$ be B's fitting anchor matrix and $X$ the corresponding A matrix. Center both matrices and compute

$$Y_c^T X_c=U\Sigma V^T,\qquad W=UV^T.$$

The adapter is $T(y)=(y-\bar y)W+\bar x$. This is an orthogonal Procrustes fit with translation; reflections are permitted in this lab because orientation has no task semantics. A deployment requiring orientation preservation must impose a determinant constraint. No scaling is fitted because the fixture declares identical units.

Report anchor rank, fit RMSE, holdout error, and aligned candidate distances. Compare with the deliberately invalid baseline that directly subtracts coordinates from independent frames. Coordinate differences before alignment are not native distances.

Expected fit and holdout errors are below $10^{-10}$; aligned candidate distances reproduce the native distances within numerical tolerance. These expectations are specific to the exact rigid fixture.

## 7. Fixture B — Geometry succeeds, semantics fail

Clone B's coordinates and anchor identities, but change its contract to `physical-distance:v1` and `physical-perspective:v1`. The numerical Procrustes fit remains perfect. Nevertheless, the functional adapter must be refused: identity and geometric coincidence do not establish semantic compatibility.

A separate cross-perspective bridge may be proposed if it explicitly defines a target task and independent evidence. It must not relabel physical distances as functional distances. Record the incompatibility as an explicit leftover rather than silently coercing the contract.

A second fault uses H1, H2 and an artificial collinear anchor (4,0). The fitting geometry is rank deficient and the adapter must not be qualified by this lab's full-rank rule.

## 8. Fixture C — Sparse native bridge without coordinate alignment

A bridge is an evidence-linked relation across BU boundaries. It need not be a coordinate transform. In this fixture, acquire one cross-BU native observation $d(Q,H2)=\sqrt{2}$. B already owns native distances from H2 to each candidate. The common metric contract permits the reverse triangle inequality:

$$L(g)=|d(Q,H2)-d(H2,g)|\le d(Q,g).$$

For a threshold $\tau=1.1$, exclude only when $L(g)>\tau$; equality must remain eligible. The resulting lower bounds for G1–G4 are approximately 0.389, 0.414, 1.748, and 4.669. Only G1 and G2 require query-to-candidate native verification.

This bridge works even if B's coordinate adapter is unavailable. It depends on a shared true metric, compatible versions, and qualified observations. For directional, nonmetric, uncertain, or cross-perspective relations, the inequality is not automatically available. Use heuristic calling with explicit incomplete coverage or fall back to exhaustive evaluation. With certified interval observations, a conservative bound can instead be derived from the minimum separation between the two distance intervals.

The experiment counts one bridge acquisition plus two native candidate evaluations versus four exhaustive candidate evaluations. B's existing anchor distances are treated as cached native observations; their construction, storage, and maintenance are excluded from this small call-count comparison and must be included in lifecycle economics.

## 9. Bridge record and calling protocol

An illustrative bridge manifest:

```yaml
bridge_id: A-B-Q-H2-v1
source_bu: A@1
target_bu: B@1
source_utn: Q
target_utn: H2
ccc: functional-distance:v1
perspective: functional-perspective:v1
value: 1.4142135623730951
unit: synthetic-unit
qualification: synthetic-exact-metric
observation_ref: obs-Q-H2-v1
evidence_ref: fixture-C-attributes
state: QUALIFIED
allowed_use: threshold-lower-bound
```

The source issues a task-specific Calling request with contract, budget, and coverage requirements. The guest Echo returns candidate identities, native observation references, bounds where qualified, and unresolved candidates. The coordinator groups responses, validates compatibility, performs native verification, and records results. Missing responses are unknown, not negative evidence. A bridge response is not an authorization to change either BU.

## 10. Reference implementation

Save the following block as `ex007.py`. Run `python ex007.py` with Python 3 and NumPy. No network, LLM, or external dataset is required.

```python
import numpy as np
from copy import deepcopy

P = {"H1": (0,0), "H2": (2,0), "H3": (0,2), "H4": (2,2),
     "Q": (1,1), "G1": (1,1.5), "G2": (2,1),
     "G3": (5,1), "G4": (8,1)}
P = {k: np.array(v, dtype=float) for k,v in P.items()}
G = ["G1", "G2", "G3", "G4"]
H = ["H1", "H2", "H3"]
R = np.array([[0.,-1.],[1.,0.]])
t = np.array([10.,-4.])
B = {k: P[k] @ R + t for k in H + ["H4"] + G}
contract = ("functional-distance:v1", "functional-perspective:v1", "unit")
wrong = ("physical-distance:v1", "physical-perspective:v1", "unit")

def compatible(a,b):
    return a == b  # toy gate; semantic qualification is external

def fit(Y,X):
    yc,xc = Y.mean(0),X.mean(0)
    Y0,X0 = Y-yc,X-xc
    if min(np.linalg.matrix_rank(Y0),np.linalg.matrix_rank(X0)) < 2:
        raise ValueError("rank-deficient anchors")
    u,_,vt = np.linalg.svd(Y0.T @ X0)
    W = u @ vt
    return lambda y: (y-yc) @ W + xc

X = np.array([P[h] for h in H])
Y = np.array([B[h] for h in H])
T = fit(Y,X)
fit_rmse = np.sqrt(np.mean(np.sum((T(Y)-X)**2,axis=1)))
holdout = np.linalg.norm(T(B["H4"])-P["H4"])
assert fit_rmse < 1e-10 and holdout < 1e-10
assert compatible(contract,contract) and not compatible(contract,wrong)
try:
    fit(np.array([[0.,0.],[1.,0.],[2.,0.]]), X)
except ValueError:
    pass
else:
    raise AssertionError("degenerate fit accepted")

class Oracle:
    def __init__(self): self.calls = []
    def distance(self,a,b):
        self.calls.append((a,b))
        return float(np.linalg.norm(P[a]-P[b]))

threshold = 1.1
oracle = Oracle()
truth = {g: oracle.distance("Q",g) for g in G}
expected = {g for g in G if truth[g] <= threshold}
assert expected == {"G1","G2"} and len(oracle.calls) == 4
aligned = {g: float(np.linalg.norm(T(B[g])-P["Q"])) for g in G}
assert all(abs(aligned[g]-truth[g]) < 1e-10 for g in G)
raw = {g: float(np.linalg.norm(B[g]-P["Q"])) for g in G}
assert {g for g in G if raw[g] <= threshold} != expected

# Pre-existing guest-native observations; offline construction cost excluded.
cache = {g: float(np.linalg.norm(P["H2"]-P[g])) for g in G}
cache_before = deepcopy(cache)
B_before = deepcopy(B)
bridge_oracle = Oracle()
bridge_distance = bridge_oracle.distance("Q","H2")
bridge = {"state":"QUALIFIED", "version":1, "contract":contract,
          "distance":bridge_distance}

def search(bridge, active_version, active_contract, oracle):
    qualified = (bridge["state"] == "QUALIFIED" and
                 bridge["version"] == active_version and
                 compatible(bridge["contract"],active_contract))
    bounds = {g: abs(bridge["distance"]-cache[g]) if qualified else 0.
              for g in G}
    # Conservative numerical margin for this small floating-point fixture.
    candidates = [g for g in G if bounds[g] <= threshold + 1e-10]
    result = {g for g in candidates if oracle.distance("Q",g) <= threshold}
    return bounds,candidates,result

bounds,candidates,result = search(bridge,1,contract,bridge_oracle)
assert result == expected and set(candidates) == expected
assert len(bridge_oracle.calls) == 3
assert all(bounds[g] <= truth[g]+1e-10 for g in G)
# Suspend the adapter, not the underlying guest intelligence.
bridge["state"] = "SUSPENDED"
fallback = Oracle()
_,_,restored = search(bridge,1,contract,fallback)
assert restored == expected and len(fallback.calls) == 4
bridge["state"] = "QUALIFIED"
stale = Oracle()
_,_,stale_result = search(bridge,2,contract,stale)
assert stale_result == expected and len(stale.calls) == 4
assert cache == cache_before
assert all(np.array_equal(B[k],B_before[k]) for k in B)
print(f"fit RMSE={fit_rmse:.3e}; holdout={holdout:.3e}")
print("aligned:", {g: round(v,6) for g,v in aligned.items()})
print("bounds:", {g: round(v,6) for g,v in bounds.items()})
print("result:", sorted(result), "native calls:", len(bridge_oracle.calls))
print("suspended/stale fallback calls:", len(fallback.calls),len(stale.calls))
print("All embedded assertions passed.")
```

## 11. Expected outputs and interpretation

| Strategy | Candidate native calls | New bridge calls | Recall |
|---|---:|---:|---:|
| Exhaustive | 4 | 0 | 100% |
| Raw coordinate comparison | 0 | 0 | not qualified; misses answers |
| Sparse metric bridge | 2 | 1 | 100% |
| Suspended/stale bridge fallback | 4 | 0 | 100% |

Candidate recall is the fraction of exhaustive true answers included before native verification. The bridge saves 50% of candidate evaluations and 25% of total newly acquired native observations in this fixture. These are call counts, not wall-clock speedups. For repeated queries, account for cache hits, query-specific acquisition, compatibility checks, network latency, and invalidation. A bridge may cost more than exhaustive search in small or rapidly changing populations.

## 12. Reversible integration and preservation

The lab exercises independent operation, calling, identity alignment, sparse bridging, and partial coordinate alignment (M0–M4 in SPEC-008 terminology). These are integration modes, not mandatory stages of a ladder. M5 joint coordination and M6 full structural merge are not required.

A production coordinator should commit bridge manifests separately from native BU snapshots. On a version mismatch, suspend dependent adapters and requalify their evidence; do not erase guest observations. If a later independently qualified delta exists, preserve it or replay it against the restored baseline. This example tests only in-memory suspension and version mismatch, not atomic persistence or dependency replay.

## 13. Acceptance tests

| ID | Requirement | Reference coverage |
|---|---|---|
| T01 | Common UTN anchor resolution with provenance | planned |
| T02 | Compatible contract accepted | assertion |
| T03 | Incompatible CCC/perspective refused | assertion |
| T04 | Rank-deficient fit refused | assertion |
| T05 | Anchor fit within tolerance | assertion |
| T06 | Held-out anchor within tolerance | assertion |
| T07 | Aligned candidate distances match oracle | assertion |
| T08 | Raw frame comparison fails | assertion |
| T09 | Bridge bound never exceeds native distance | assertion |
| T10 | Threshold answer equals exhaustive answer | assertion |
| T11 | Candidate recall preserved | assertion |
| T12 | Acquisition cost counted | assertion |
| T13 | Suspended bridge falls back | assertion |
| T14 | Stale version falls back | assertion |
| T15 | Native guest cache and coordinates unchanged | assertion |
| T16 | Missing evidence and timeout coverage accounting | planned |
| T17 | Nonmetric and uncertain-bound qualification | planned |
| T18 | Persistent rollback and independent delta replay | planned |

The reference assertions test synthetic behavior, not conformance of a deployed BU runtime. A full implementation must additionally test duplicate identities, contradictory bridge evidence, threshold ties, incomplete guest responses, and stale dependencies under concurrent updates.

## 14. Falsification and next experiments

Compare independent search, sparse bridge, coordinate adapter, and joint embedding under equal task and lifecycle budgets. Vary anchor count, overlap, noise, dimension, metric compatibility, bridge density, and update rate. Hold out tasks and anchors independently. Measure candidate recall, native evaluation cost, alignment residual, task utility, critical local relationship preservation, and rollback cost. Report failed bridges and unresolved cases, not only successful alignments.

The engineering hypothesis is weakened if bridge acquisition and maintenance dominate savings, if sparse anchors systematically miss cross-BU opportunities, or if a joint embedding consistently provides superior task performance and preservation at lower lifecycle cost. A small successful rigid fit is not evidence against these alternatives.

A bridge failure may itself call for additional anchor evidence, a new perspective, local re-encoding, or a professional BU branch. It must not automatically trigger a full merge. Record these outcomes in [FALSIFICATION-AND-NEGATIVE-RESULTS](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

## 15. Relay

The next experiment, [EX-008](EX-008-All-in-One-versus-Professional-BU-Lab.md), compares the all-in-one and professional BU alternatives. [EX-009](EX-009-Active-and-Bidirectional-Distillation-Lab.md) then investigates whether a bridge can deliver qualified intelligence deltas rather than only candidate references.

The long-term question is whether bridge selection, anchor acquisition, and adapter qualification can themselves become growing methods. Preserve independent native evidence, make incompatibilities explicit, and allow the residual to guide the next experiment.

**Align identities. Qualify relations. Bridge selectively. Preserve professional intelligence.**
