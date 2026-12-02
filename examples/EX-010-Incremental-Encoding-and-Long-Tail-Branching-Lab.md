# EX-010 — Incremental Encoding and Long-Tail Branching Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Synthetic computational example; open validation  
**License:** Apache-2.0

## 1. Purpose

This concluding Bottom-Up Example investigates whether an encoding population can grow without repeatedly reconstructing its entire computational space or sacrificing previously qualified intelligence. It operationalizes the four evolution strategies in [SPEC-010](../specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md) and the preservation principles of [MSCWEA-013](../papers/MSCWEA-013-Incremental-Encoding-Long-Tail-and-Intelligence-Preservation.md).

The experiment distinguishes native observation acquisition, computational insertion, local adjustment, professional branching, and global reconstruction. Its central hypothesis is that selective incremental growth may improve lifecycle economy under suitable conditions. It does not assume that incremental optimization always wins, that long-tail knowledge is intrinsically inferior, or that every word embedding algorithm supports incremental insertion.

![Incremental growth and long-tail branching](../figures/Fig-011-Incremental-Growth-and-Long-Tail-Branching.png)

## 2. Research questions

1. When can a new UTN object be inserted without changing qualified coordinates?
2. When does fixed insertion become infeasible under a distortion contract?
3. Can a local adjustment resolve the conflict while preserving critical relationships?
4. When should a distinct perspective or professional BU be retained rather than forced into the base space?
5. Can a global challenger improve a pooled objective while degrading core localization?
6. How should independent native observations survive computational rollback?

The lab uses synthetic scalar distances and declared task contracts. No real semantic inference or biological mechanism is claimed.

## 3. Experimental contracts

For each observation retain its UTN pair, CCC definition, perspective, version, native distance, evidence reference, and qualification status. The numerical fixture uses a simplified scalar observation registry; it is not the complete SPEC-001 schema.

For a compatible pair, define signed residual and maximum absolute distortion:

$$r_{ij}=D_{ij}-|x_i-x_j|,\qquad E_\infty=\max_{(i,j)\in\Omega}|r_{ij}|.$$

A candidate must satisfy both the declared distortion threshold and protected task gates. Unknown observations remain unknown. Distances from distinct perspectives must not be silently pooled as though they represented one native metric.

The toy lab uses tolerance $10^{-9}$ for numerical comparisons. All thresholds are illustrative engineering choices, not calibrated universal constants.

## 4. Fixture A — exact fixed-base insertion

The base contains A=0 and B=2 with qualified distance 2. A new object X has independently supplied native distances $D_{AX}=D_{BX}=1$. Inserting X=1 produces zero residual and preserves both old coordinates. This is L1.

A second fixture supplies $D_{AX}=D_{BX}=0.5$ while retaining $D_{AB}=2$. No Euclidean embedding can reproduce these three distances exactly because the native observations violate the triangle inequality. With fixed anchors, $|x|+|x-2|\ge2$, so the maximum error on the two new relations is at least 0.5. X=1 attains that bound. Under a new-relation tolerance of 0.4, L1 fails.

Failure does not authorize alteration of the native observations. Their evidence and unresolved incompatibility must remain accessible.

## 5. Fixture B — controlled local adjustment

Use a separate, consistent native metric: A=0, B=2, C=4 in the old computational frame. A newly qualified observation snapshot declares AB=2, BC=1.6, AC=3.6, CX=0.4, BX=2, AX=4. These distances correspond to A=0, B=2, C=3.6, X=4.

Only AB is a protected immutable anchor relationship. The old C coordinate is not protected against movement; its old distance observations remain archived under their original version. The current snapshot supersedes them explicitly, not through a computational overwrite.

L1 keeps C=4 and inserts X=4, giving maximum distortion 0.4. L2 moves C to 3.6 while preserving A and B, giving zero distortion. With a current-snapshot tolerance of 0.1, L2 passes and L1 fails. The example illustrates that local adjustment is justified by new qualified native evidence, not merely by a desire to improve an embedding objective.

## 6. Fixture C — long-tail perspective interference

The base perspective P has Q=0, A=1, B=3. A separate specialist perspective T has Q=0, A=3, B=1. The same UTN identities are used, but the two CCC contracts differ. P selects A and T selects B.

Construct a deliberately restricted global challenger with one perspective-independent scalar frame. Minimize weighted squared error over the two query-to-candidate distances, using one P observation per pair and four T observations per pair. The four observations are an illustrative workload weight, not four independent evidence sources.

$$L(a,b)=(a-1)^2+(b-3)^2+4(a-3)^2+4(b-1)^2.$$

Here $a,b\ge0$ are distances from Q. The unconstrained optimum is $a=2.6,b=1.4$. Both can be realized by positive coordinates on a line. The weighted objective falls from 32 at the original base coordinates to 6.4. However, the core P nearest neighbor changes from A to B and its maximum query-pair distortion rises from zero to 1.6.

This is a negative control for indiscriminate pooling, not an authorized merge of incompatible CCCs. A conditioned global architecture that preserves both perspectives can avoid this conflict, as can two specialist BUs. Physical separation is not a mathematical necessity.

## 7. L3 branching and L4 reconstruction

For Fixture C, L3 preserves P and establishes T as a candidate specialist branch with an independent encoding contract. The branch becomes operational only after its own qualification. Shared UTN identities permit calling and evidence exchange; they do not imply shared distances.

A conditioned L4 challenger maintains two perspective-indexed coordinate sets inside a single system. It also achieves both correct nearest neighbors. This establishes an architectural comparison, not a universal preference for branching.

| Strategy | Core P nearest | Specialist T nearest | Core preservation |
|---|---|---|---|
| Base only | A | Not served | Pass |
| Unconditioned global challenger | B | B | Fail |
| Professional branch | A | B | Pass |
| Conditioned global challenger | A | B | Pass |

The specialist knowledge is long-tail only relative to the base workload. It may be central to another population. A branch decision should consider demand, maintenance cost, compatibility, and future relay value rather than frequency alone.

## 8. Pair acquisition and evolutionary economy

For $n$ existing objects and $m$ new objects, a complete symmetric pair registry contains $n(n-1)/2$ old pairs and requires at most

$$nm+\frac{m(m-1)}2$$

additional distinct pairs if all new relations are required and all old observations remain valid. For n=100 and m=10, 4,950 old pairs can be reused and 1,045 new pairs are required, compared with 5,995 total pairs. This is an 82.57% reduction in fresh pair evaluations relative to recomputing every pair from scratch. It is not a measured runtime speedup. A competent batch reconstruction may also reuse the same native observations.

Sparse active acquisition may reduce new calls further, but missing pairs must be recorded explicitly and cannot be treated as zero distance. Reuse is conditional on unchanged observation contracts and valid evidence.

Compare lifecycle cost including acquisition, optimization, validation, indexing, routing, branch maintenance, auditing, and rollback. Report cost components separately before aggregating them into a declared budget model.

## 9. Preservation gates and strategy selection

Apply SPEC-010 gates P1–P8: native integrity, critical CCC, localization, task performance, evidence resolution, perspective/diversity, computational validity, and reversibility. The lab exercises only simplified numerical and state-preservation checks. A production candidate with an unassessed mandatory gate cannot be called qualified.

The selection policy is to try fixed insertion, then consider local adjustment, branching, and global reconstruction as competing alternatives. The ordering is a default investigation policy, not an obligation to exhaust every option. Compare all feasible candidates against a frozen baseline and independent task suite. Select by declared cost and utility only after mandatory gates pass.

## 10. Executable reference experiment

Save the following block as `ex010.py` and run `python3 ex010.py`. It requires only the Python standard library. Coordinates are analytic fixtures rather than results of a general-purpose embedding solver.

```python
from math import isclose
from copy import deepcopy

TOL = 1e-9

def close(a, b):
    return isclose(a, b, abs_tol=TOL, rel_tol=TOL)

def max_error(coords, observations):
    return max(abs(d - abs(coords[a] - coords[b]))
               for (a, b), d in observations.items())

def nearest(coords):
    return min(('A', 'B'), key=lambda k: (abs(coords[k]-coords['Q']), k))

# A: fixed insertion and incompatible native distances
base = {'A': 0., 'B': 2.}
exact = {('A','B'): 2., ('A','X'): 1., ('B','X'): 1.}
conflict = {**exact, ('A','X'): .5, ('B','X'): .5}
inserted = {**base, 'X': 1.}
e_exact = max_error(inserted, exact)
e_conflict = max_error(inserted, conflict)
assert close(e_exact, 0)
assert all(inserted[k] == v for k,v in base.items())
assert close(e_conflict, .5) and e_conflict > .4
assert conflict[('A','B')] > conflict[('A','X')] + conflict[('B','X')]

# B: a new native snapshot justifies a local adjustment
old = {'A':0., 'B':2., 'C':4.}
current = {('A','B'):2., ('B','C'):1.6, ('A','C'):3.6,
           ('C','X'):.4, ('B','X'):2., ('A','X'):4.}
fixed = {**old, 'X':4.}
local = {**fixed, 'C':3.6}
e_fixed = max_error(fixed, current)
e_local = max_error(local, current)
assert close(e_fixed, .4) and e_fixed > .1
assert close(e_local, 0)
assert local['A'] == old['A'] and local['B'] == old['B']

# C: incompatible perspectives, deliberately pooled challenger
p = {'Q':0., 'A':1., 'B':3.}
t = {'Q':0., 'A':3., 'B':1.}
g = {'Q':0., 'A':(1+4*3)/5, 'B':(3+4*1)/5}
def pooled(c):
    return sum((c[k]-p[k])**2 + 4*(c[k]-t[k])**2 for k in ('A','B'))
core_error = max_error(g, {('Q','A'):1., ('Q','B'):3.})
assert close(pooled(p), 32) and close(pooled(g), 6.4)
assert nearest(p) == 'A' and nearest(t) == 'B'
assert nearest(g) == 'B' and close(core_error, 1.6)
branch = {'P': deepcopy(p), 'T': deepcopy(t)}
conditioned = deepcopy(branch)
assert [nearest(branch[k]) for k in ('P','T')] == ['A','B']
assert conditioned == branch

# Pair reuse accounting
n,m = 100,10
old_pairs = n*(n-1)//2
new_pairs = n*m + m*(m-1)//2
total = (n+m)*(n+m-1)//2
assert old_pairs + new_pairs == total == 5995

# In-memory computational rollback; native registry is independent.
native = {'obs-P': ('P', 'evidence-P'), 'obs-T': ('T', 'evidence-T')}
original = deepcopy(native)
snapshots = {'v1': deepcopy(p), 'v2': deepcopy(g)}
active = 'v2'  # fault injection, not an authorized commit
native['obs-independent'] = ('P', 'independent-evidence')
active = 'v1'
assert nearest(snapshots[active]) == 'A'
assert all(native[k] == v for k,v in original.items())
assert 'obs-independent' in native

print(f'A exact={e_exact:.3f}, conflict={e_conflict:.3f}')
print(f'B fixed={e_fixed:.3f}, local={e_local:.3f}')
print(f'C pooled={pooled(p):.3f}->{pooled(g):.3f}, core_error={core_error:.3f}')
print('C nearest:', nearest(p), nearest(t), nearest(g))
print(f'Pairs old={old_pairs}, new={new_pairs}, total={total}, reuse={old_pairs/total:.2%}')
print('All embedded assertions passed.')
```

## 11. Expected output and interpretation

```text
A exact=0.000, conflict=0.500
B fixed=0.400, local=0.000
C pooled=32.000->6.400, core_error=1.600
C nearest: A B B
Pairs old=4950, new=1045, total=5995, reuse=82.57%
All embedded assertions passed.
```

The pooled objective improves by 80%, yet core Top-1 correctness falls from one successful query to zero. This is a constructive counterexample to the assumption that aggregate optimization guarantees preservation. It does not establish the frequency of negative transfer in realistic data.

## 12. Acceptance tests

| ID | Requirement | Reference coverage |
|---|---|---|
| T01 | Exact fixed insertion | Executable |
| T02 | Old anchors unchanged | Executable |
| T03 | Incompatible insertion fails tolerance | Executable |
| T04 | Triangle violation detected | Executable |
| T05 | Local adjustment reduces error | Executable |
| T06 | Protected anchors survive adjustment | Executable |
| T07 | Pooled objective improves | Executable |
| T08 | Core nearest-neighbor regression detected | Executable |
| T09 | Core maximum distortion reported | Executable |
| T10 | Branch preserves both task answers | Executable |
| T11 | Conditioned global alternative represented | Executable |
| T12 | Pair accounting reconciles | Executable |
| T13 | Computational rollback restores core answer | Executable |
| T14 | Independent observation survives rollback | Executable |
| T15 | Full evidence drilldown and version resolution | Planned |
| T16 | Stale baseline commit rejected atomically | Planned |
| T17 | Mandatory unassessed gate blocks commit | Planned |
| T18 | Equal-budget lifecycle benchmark | Planned |
| T19 | Sparse missing-pair coverage audit | Planned |
| T20 | Branch lifecycle and dependency revalidation | Planned |

Executable coverage refers to the toy assertions, not full production conformance.

## 13. Reproducibility and rollback

Record fixture version, observation snapshot, coordinate frame, protected pairs, thresholds, candidate strategy, objective values, task results, and unresolved gates. Keep candidate and committed artifacts separate. The in-memory rollback in Section 10 restores only a computational pointer; it does not implement durable atomic transactions or a dependency graph. A production rollback must invalidate dependent indexes and revalidate dependent deltas while preserving independently qualified observations.

Suggested output files: `manifest.json`, `observations.json`, `candidate-results.json`, `preservation-gates.json`, `residuals.json`, and `rollback-log.json`. These are proposed outputs, not files generated by the reference script.

## 14. Falsification and next experiments

Run repeated insertion batches against a batch challenger with identical native evidence, task suites, and resource budgets. Include compatible growth, conflicting perspectives, noisy evidence, changing task distributions, and rare but critical relations. Report worst-case and per-perspective metrics as well as pooled averages. Include branch overhead and cross-BU recall. Do not tune thresholds on the held-out evaluation tasks.

The incremental-economy hypothesis is weakened if global reconstruction consistently yields higher validated utility per lifecycle cost under matched preservation constraints. The branching hypothesis is weakened if conditioned global representations preserve diversity with lower cost and equivalent operational isolation. Incremental methods may accumulate path-dependent distortion; periodic independent challengers should test whether reconstruction is justified.

## 15. Relay and conclusion

Connect this lab to [EX-008](EX-008-All-in-One-versus-Professional-BU-Lab.md) for architecture comparison and [EX-009](EX-009-Active-and-Bidirectional-Distillation-Lab.md) for selective intelligence flow. A specialist branch can later act as a Guest without surrendering its native perspective. Residual-driven calling can propose new observations, local repair, or a reconstruction challenge. Method learning should compare the resulting decisions, including failed and deferred candidates, rather than learn only from successful commits.

The lab closes the example series with a distinction between growth of observations, growth of computational representation, and growth of independently qualified capability. These need not proceed at the same rate.

> Grow incrementally where qualified. Preserve core intelligence. Branch when diversity requires it. Reconstruct when evidence justifies it.
