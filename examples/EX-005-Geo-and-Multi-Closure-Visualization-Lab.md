# EX-005 — Geo and Multi-Closure Visualization Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Bottom-up synthetic experiment; proposed engineering contract, open validation  
**License:** Apache-2.0

## 1. Purpose

This lab extends the pairwise encoding experiments to geographical and recursive multi-closure structural intelligence. It asks whether an evidence-linked computational map can expose useful relationships between entities and closures without confusing physical proximity, structural proximity, membership, or political judgment.

All entities, memberships, coordinates, and evidence records below are synthetic. They do not describe actual countries, alliances, or economic dependencies. The experiment is deliberately small enough to audit by hand. Its objective is computational correctness, not geopolitical prediction.

![Recursive multi-closure intelligence](../figures/Fig-006-Recursive-Multi-Closure-Intelligence.png)

*Conceptual architecture; the figure is not an empirical result of this lab.*

## 2. Research questions

- Can one UTN entity participate in multiple independently governed closures?
- Can the same entities have different neighborhoods under different Perspective Views?
- Can closure-level summaries accelerate localization while retaining member-level resolution?
- Can a centroid collision be detected without merging the underlying closures?
- Can directional dependency be preserved outside a symmetric Euclidean representation?

The experiment follows [MSCWEA-008](../papers/MSCWEA-008-Recursive-Multi-Closure-Structural-Intelligence.md) and uses the proposed contracts in SPEC-001 through SPEC-006. It does not redefine the existing Subject-SOS role organization.

## 3. Fixture A — Three geographical and structural planes

Six fictional regional entities have stable UTN identifiers. Coordinates are dimensionless synthetic units, not latitude and longitude. Each plane has its own declared comparison context and scale. For this controlled fixture, native distances are generated from the listed coordinates using Euclidean distance; therefore exact encoding is possible in two dimensions by construction. Real CCC observations need not have this property.

| UTN | Physical plane | Economic plane | Technology plane |
|---|---|---|---|
| A | (0,0) | (0,0) | (4,0) |
| B | (1,0) | (4,0) | (0,0) |
| C | (8,0) | (0.5,0) | (5,0) |
| D | (9,0) | (4.5,0) | (0.5,0) |
| E | (4,3) | (2,2) | (2,2) |
| F | (5,3) | (2,3) | (2,3) |

For each plane $p$, define the synthetic native observation

$$D_{ij}^{(p)}=\|z_i^{(p)}-z_j^{(p)}\|_2.$$

The coordinates $z$ generate the fixture; a classical MDS solver receives only the distance matrix and returns computational coordinates $x$. The original observations remain separately addressable. Coordinate rotation, translation and reflection are immaterial to distance reconstruction.

The nearest neighbor of A is B physically, C economically, and C technologically. The nearest neighbor of B is A physically and D in both structural planes. This demonstrates that changing the comparison context can change the calling target without changing the entity identity.

## 4. Fixture B — Explicit closure membership

| Closure | Declared members | Membership rule (synthetic) |
|---|---|---|
| Trade | A, C, E | Registered trade participation |
| Research | B, D, E | Registered research participation |
| Transit | E, F | Registered transit participation |
| Regional | Trade, Research | Declared union of child closures |

Membership is supplied by an independent fixture registry, not inferred from point proximity. E belongs to three leaf closures. Regional expands recursively to A, B, C, D, E; E is counted once under set-union semantics. Other aggregation semantics would require explicit declarations.

Each closure needs a stable ID, version, membership rule, evidence references, scope, and expansion policy. Membership is not automatically transitive for arbitrary closure types. This fixture explicitly permits recursive union and rejects cycles.

## 5. Intra- and inter-closure calculations

For a nonempty leaf member set $S$, use the following descriptive summaries in a fixed plane:

$$\mu_S=\frac{1}{|S|}\sum_{i\in S}x_i,\qquad r_S=\max_{i\in S}\|x_i-\mu_S\|.$$

For at least two members, define mean native intra-closure distance as the average over unordered distinct pairs. For two closures, define a separate inter-closure statistic as the mean native distance over ordered cross-membership pairs with distinct entity IDs. Exclude shared-identity self-pairs explicitly and report the denominator. This statistic is not a universal CCC definition; other tasks may require directed flow, minimum separation, or distributional comparison.

In the economic plane Trade and Research share E. Their centroid separation, mean cross-member distance, and membership overlap answer different questions. The overlap Jaccard coefficient is $1/5$. None of these quantities establishes political agreement or equivalence.

## 6. Fixture C — Centroid collision

Consider two independent synthetic closures U and V with member coordinates:

- U: (-1,0), (1,0)
- V: (0,-3), (0,3)

Both centroids are (0,0). Their radii are 1 and 3; their internal pair distances are 2 and 6. A centroid-only comparison produces zero distance while discarding internal dispersion and orientation. A recursive closure encoding must retain member references and the summary policy. A zero centroid distance is not a merge authorization.

A useful extension is to compare closures with equal centroids and radii but different internal topology, demonstrating that even several summary statistics need not uniquely determine structure.

## 7. Directional relationships and explicit leftovers

Add a separate synthetic dependency observation A → C = 0.8 and C → A = 0.2, where the score denotes dependency strength, not distance. A symmetric Euclidean distance cannot represent both directions as the same scalar. Even if the values were compatible distance observations, the maximum error of any symmetric scalar approximation would be at least half their absolute difference, or 0.3.

Preserve the directed records and their provenance. Display arrows in a separate overlay, and do not silently convert dependency strength into a distance. Any such conversion requires a qualified CCC policy and an explicit residual contract.

## 8. Recursive localization with safe closure exclusion

For query coordinate $x_q$, every member $i$ of closure $S$ satisfies

$$\|x_q-x_i\|\ge \max(0,\|x_q-\mu_S\|-r_S).$$

If a certified error bound $\epsilon_S$ applies to every query-member native distance in this closure, a safe native lower bound is

$$L_S=\max(0,\|x_q-\mu_S\|-r_S-\epsilon_S).$$

For inclusive native threshold $T$, exclude the closure only if $L_S>T$. Equality must remain eligible. A missing or invalid bound disables certified exclusion. Overlapping closures require deduplication, and the union of searched and safely excluded members must cover the declared search universe. Uncovered entities require separate search or explicit leftovers.

Use the economic plane, query A, threshold 1.0, and a zero error bound certified only for this finite synthetic fixture by exhaustive comparison. Trade remains eligible, Research and Transit are safely excluded; their shared member E remains a candidate through Trade. Native verification returns A and C if the query itself is included. The code below checks the result against exhaustive search. The fixture is not a claim of general speedup.

## 9. Executable reference experiment

Requires Python 3 and NumPy. Save the following block as `ex005.py` and run `python ex005.py`. No external data or network access is needed.

```python
import numpy as np
from itertools import combinations, product

ids = list('ABCDEF')
planes = {
    'physical': np.array([[0,0],[1,0],[8,0],[9,0],[4,3],[5,3]], float),
    'economic': np.array([[0,0],[4,0],[.5,0],[4.5,0],[2,2],[2,3]], float),
    'technology': np.array([[4,0],[0,0],[5,0],[.5,0],[2,2],[2,3]], float),
}

def distances(x):
    return np.linalg.norm(x[:,None,:]-x[None,:,:], axis=2)

def mds(d):
    n = len(d)
    j = np.eye(n)-np.ones((n,n))/n
    g = -.5*j@(d*d)@j
    vals, vecs = np.linalg.eigh(g)
    order = np.argsort(vals)[::-1][:2]
    return vecs[:,order]*np.sqrt(np.maximum(vals[order],0))

native = {p: distances(z) for p,z in planes.items()}
encoded = {p: mds(d) for p,d in native.items()}
evidence = {(p,a,b): {'id': f'obs:{p}:{a}:{b}:v1',
            'distance': float(d[i,j]), 'source': 'synthetic-generator-v1'}
            for p,d in native.items()
            for i,j in combinations(range(len(ids)),2)
            for a,b in [(ids[i],ids[j])]}
for p in planes:
    err = np.max(np.abs(native[p]-distances(encoded[p])))
    assert err < 1e-10
    print(p, 'max reconstruction error', f'{err:.3e}')

def nearest(p,a):
    i = ids.index(a)
    return min((b for b in ids if b != a),
               key=lambda b: (native[p][i,ids.index(b)], b))
assert [nearest(p,'A') for p in planes] == ['B','C','C']
assert [nearest(p,'B') for p in planes] == ['A','D','D']
print('A neighbors:', [nearest(p,'A') for p in planes])

closures = {'Trade':['A','C','E'], 'Research':['B','D','E'],
            'Transit':['E','F'], 'Regional':['Trade','Research']}
def expand(c, path=()):
    if c in path:
        raise ValueError('closure cycle')
    if c in ids:
        return {c}
    return set().union(*(expand(v,path+(c,)) for v in closures[c]))
assert expand('Regional') == set('ABCDE')
assert sum('E' in expand(c) for c in ['Trade','Research','Transit']) == 3
s,t = expand('Trade'),expand('Research')
assert len(s&t)/len(s|t) == .2
p = 'economic'
d = native[p]
x = encoded[p]
def nd(a,b): return float(d[ids.index(a),ids.index(b)])
def summary(c):
    members = sorted(expand(c))
    points = x[[ids.index(a) for a in members]]
    center = points.mean(axis=0)
    radius = float(np.max(np.linalg.norm(points-center,axis=1)))
    return members,center,radius
cross = [nd(a,b) for a,b in product(sorted(s),sorted(t)) if a != b]
assert len(cross) == 8
print('Trade/Research cross mean:', round(float(np.mean(cross)),6))
for c in ['Trade','Research','Transit']:
    m,center,r = summary(c)
    intra = np.mean([nd(a,b) for a,b in combinations(m,2)])
    print(c, 'radius', round(r,6), 'intra mean', round(float(intra),6))

u = np.array([[-1.,0],[1,0]])
v = np.array([[0.,-3],[0,3]])
assert np.allclose(u.mean(0),v.mean(0))
assert distances(u)[0,1] == 2 and distances(v)[0,1] == 6
print('centroid collision: internal distances 2 and 6')

q = x[ids.index('A')]
T = 1.0
# Conservative numerical allowance; valid only for the audited fixture.
eps = 1e-10
assert np.max(np.abs(d-distances(x))) <= eps
candidates, excluded = set(),set()
for c in ['Trade','Research','Transit']:
    m,center,r = summary(c)
    lower = max(0.,float(np.linalg.norm(q-center))-r-eps)
    if lower > T:
        excluded.update(m)
        print(c, 'excluded', round(lower,6))
    else:
        candidates.update(m)
        print(c, 'retained', round(lower,6))
assert candidates | excluded == set(ids)
result = {a for a in candidates if nd('A',a) <= T}
truth = {a for a in ids if nd('A',a) <= T}
assert result == truth == {'A','C'}
assert candidates == set('ACE')
print('native calls:',len(candidates),'of',len(ids),'result:',sorted(result))
assert evidence['economic','A','C']['distance'] == .5
assert evidence['physical','A','C']['distance'] == 8.
print('evidence drilldown:',evidence['economic','A','C'])
print('All embedded assertions passed.')
```

## 10. Reference execution results

The reference block was executed for this release preparation. Floating-point reconstruction errors may vary slightly by platform. The mathematical fixture is exact; the implementation uses a conservative numerical allowance of $10^{-10}$ rather than literal zero for the finite audit.

```text
physical max reconstruction error 1.776e-15
economic max reconstruction error 1.332e-15
technology max reconstruction error 2.665e-15
A neighbors: ['B', 'C', 'C']
Trade/Research cross mean: 3.419802
Trade radius 1.771691 intra mean 1.942809
Research radius 2.006932 intra mean 2.176663
Transit radius 0.5 intra mean 1.0
centroid collision: internal distances 2 and 6
Trade retained 0.0
Research excluded 1.555994
Transit excluded 2.701562
native calls: 3 of 6 result: ['A', 'C']
evidence drilldown: {'id': 'obs:economic:A:C:v1', 'distance': 0.5, 'source': 'synthetic-generator-v1'}
All embedded assertions passed.
```

The closure search uses three distinct native evaluations instead of six, a reduction of three calls in this fixture. Bound construction, audit, closure maintenance and vector computations are not included in that count. It is not a measured wall-clock acceleration. The offline exhaustive audit itself costs native evaluations; its reuse is a separate economic question.

## 11. Visualization and evidence-linked operations

A proposed UI contains three side-by-side maps, one for each plane, with shared UTN selection. Use the original synthetic physical coordinates for the physical map and MDS coordinates for the two structural maps. Label each axis as synthetic units and each panel with its perspective version. Do not interpret a structural map as geographical territory.

Show membership through overlapping outlines or membership badges rather than forced disjoint coloring. Draw closure centroids as a distinct symbol, with optional radius circles. A radius circle is a computational bound, not a membership boundary. Draw directed dependency arrows as a separate evidence layer.

Selecting A in any panel highlights the same UTN in the other panels. Selecting A–C in the economic panel resolves `obs:economic:A:C:v1`, its distance 0.5, and synthetic generator provenance. Selecting the physical counterpart resolves its separate observation of 8. The minimal code stores only source and distance; a production drilldown must additionally resolve the pre-fold structure, Alignment, Scoring Tree, supporting and opposing evidence, and explicit leftovers per SPEC-001 and SPEC-003.

The UI is a proposed design, not a rendered or implemented application in this lab.

## 12. Candidate graph operation contract

```yaml
operation: EXPAND_CLOSURE
closure_id: Regional
closure_version: 1
perspective_ref: economic:v1
expansion_policy: recursive_set_union
result:
  members: [A, B, C, D, E]
  child_closures: [Trade, Research]
  duplicate_members_resolved: [E]
  unresolved_members: []
mutation_authority: none
```

Other operations include `COMPARE_CLOSURES`, `INSPECT_MEMBERSHIP`, `RESOLVE_PAIR`, `COMPARE_PERSPECTIVES`, and `INVESTIGATE_CENTROID_COLLISION`. These are candidate read-only or investigation interfaces. A change of membership or definition requires a separately validated CDE Delta. No graph selection commits a structural change.

## 13. Acceptance tests

| ID | Test | Expected result | Status |
|---|---|---|---|
| T01 | Exact fixture MDS | All plane errors below tolerance | Executed |
| T02 | A neighbor across planes | B, C, C | Executed |
| T03 | B neighbor across planes | A, D, D | Executed |
| T04 | Recursive expansion | Five unique members | Executed |
| T05 | Multiple membership | E in three leaf closures | Executed |
| T06 | Membership overlap | Jaccard 0.2 | Executed |
| T07 | Cross-member denominator | Eight distinct-identity pairs | Executed |
| T08 | Centroid collision | Equal centers, different internal distances | Executed |
| T09 | Finite error audit | Bound holds on fixture | Executed |
| T10 | Coverage and deduplication | All six covered, three candidates | Executed |
| T11 | Native result equality | A and C | Executed |
| T12 | Pair provenance | Correct plane-specific observations | Executed |
| T13 | Inject closure cycle | Reject with explicit error | Planned |
| T14 | Invalid bound or missing member | Disable certified exclusion | Planned |
| T15 | Directed dependency overlay | Preserve both directional records | Planned |
| T16 | Interactive drilldown and rollback | Resolve versioned evidence; no unauthorized mutation | Planned |

## 14. Falsification and relay

The exact synthetic embedding is a sanity check, not evidence that real geopolitical relationships are Euclidean. A stronger next experiment should introduce noisy, sparse, asymmetric and incompatible CCC observations, compare multiple embedding dimensions, and measure neighborhood recall against independent native judgments. Compare centroid-only summaries against radius bounds and richer distributional summaries under identical budgets.

Reject a proposed implementation if it silently drops overlapping members, treats a missing distance as zero, uses an uncertified bound to exclude a closure, confuses directed dependency with symmetric distance, or merges closures solely because their centers coincide. Test whether closure-level localization actually saves lifecycle cost once summary construction, updates, bridge acquisition and evidence resolution are included. A negative result is a legitimate research outcome.

For future real-world studies, declare data provenance, dates, missingness, comparison purpose and perspective assumptions. Preserve competing interpretations. Do not treat a numerical score as a normative judgment. Related research directions are [EXT-002](../extensions/EXT-002-Geopolitical-and-Multi-Closure-Structural-Intelligence.md) and [EXT-003](../extensions/EXT-003-Non-Euclidean-Directional-and-Multi-Plane-Encoding.md).

## 15. Conclusion

This lab demonstrates a minimal numerical and structural pathway from individual UTN objects to overlapping and recursively organized closures. It verifies perspective-specific neighborhoods, membership deduplication, a centroid counterexample, and finite-fixture safe localization. It does not establish empirical geopolitical validity, general computational acceleration, or full runtime conformance.

> Encode the closure without losing its members.  
> Compare perspectives without confusing their meanings.  
> Fold for computation, unfold for understanding.  
> Verify before structural evolution.

**Next lab:** [EX-006 — Perspective Selection and Rollback](EX-006-Perspective-Selection-and-Rollback-Lab.md).
