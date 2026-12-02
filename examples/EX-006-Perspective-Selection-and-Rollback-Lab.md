# EX-006 — Perspective Selection and Rollback Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Bottom-up synthetic computational experiment; open validation  
**License:** Apache-2.0

## 1. Purpose

This lab tests the distinction between correct representation and correct selection of a representation. A Euclidean encoding can faithfully represent its native CCC observations while being inappropriate for the task at hand. Perspective selection is therefore a separate localization problem, not merely a parameter of the embedding solver.

The experiment also tests whether a perspective can be rolled back without destroying independently qualified structural intelligence. It implements a small in-memory reference model, not a production transaction system.

![Perspective control and lifecycle](../figures/Fig-007-Perspective-Control-and-Lifecycle.png)

*Conceptual architecture; the figure is not an experimental result.*

## 2. Research questions and boundaries

- Can zero encoding distortion coexist with a wrong task answer?
- Can Phase 0 select a suitable perspective before the two localization phases?
- Can competing perspectives retain meaningful differences without forcing their distances onto a common scale?
- Can rollback invalidate dependent artifacts while preserving independently qualified native knowledge?
- Can a selection failure become a learning observation rather than an automatic authorization to change CCC definitions?

The lab uses manually defined, version-fixed perspectives. Its context records reference existing Subject-SOS organization; they do not define a replacement role tree. No autonomous perspective discovery, actual geopolitical inference, or general learning advantage is claimed.

## 3. Synthetic fixture

Four UTN objects represent abstract technical components. Q is the query, A a physically nearby component, B a functionally similar component, and C an alternative component. Coordinates are one-dimensional and deliberately chosen to produce exact Euclidean distance matrices.

| UTN | Physical P1 | Functional F1 | Candidate functional F2 |
|---|---:|---:|---:|
| Q | 0 | 0 | 0 |
| A | 1 | 4 | 0.5 |
| B | 4 | 1 | 3 |
| C | 6 | 3 | 4 |

Each column defines its own native synthetic CCC observations by absolute coordinate difference. The coordinates are supplied as exact constructive embeddings, not fitted by an optimizer. All six unordered pairs in each plane are observed. Distances are dimensionless within their declared comparison context; numerical differences across contexts are not interpreted as a common physical quantity.

The task is functional substitution. An independently specified task oracle assigns utility 0.2 to A, 1.0 to B, and 0.4 to C. The oracle is not derived from any embedding or CCC distance. These are synthetic labels, not empirical measurements.

## 4. Exact encoding and the wrong-perspective counterexample

For perspective $p$, define

$$D_{ij}^{(p)}=|x_i^{(p)}-x_j^{(p)}|,\qquad R_{ij}^{(p)}=D_{ij}^{(p)}-\widehat D_{ij}^{(p)}.$$

The reference embedding uses the supplied coordinates, so every observed residual is zero. P1 ranks A first, whereas F1 ranks B first. F2 ranks A first despite its functional label. Thus a name or a zero residual cannot qualify a perspective for a task.

For the finite task fixture, define selection regret as

$$R_{sel}(p,t)=\max_{a\in A_t}U_t(a)-U_t(a_p).$$

Here $a_p$ is the verified result under perspective $p$. The maximum is available only because the fixture has a complete independent oracle. In a real task it may be unknown; an observed challenger improvement must not be called globally optimal regret.

Expected regret is 0.8 for P1 and F2 and zero for F1. This is task-level loss, not encoding distortion.

## 5. Phase 0 and Two-Phases Localization

Phase 0 receives a task, identifies eligible perspective versions, and selects a version using declared purpose and qualification scope. In the MVP, the selection rule is manual and deterministic: functional substitution calls F1, while physical proximity calls P1. F2 is experimental and cannot be published without passing its task gate.

Phase 1 ranks candidates by computational distance in the selected plane. Phase 2 resolves and verifies native observations in that same context. The reference code uses exhaustive vector ranking and verifies the first candidate; this is complete for this closed fixture because all distances are exactly certified by construction. For general data, SPEC-004 coverage and exclusion requirements apply.

A native verification in the wrong perspective can still be mathematically correct. The independent task oracle tests whether the selected comparison serves the intended purpose.

## 6. Cross-perspective differential

The nearest-neighbor sets of P1 and F1 are {A} and {B}. Their Jaccard similarity is zero. This rank-based comparison reveals a meaningful difference without subtracting distances from incompatible contexts.

For general top-k sets, use $J=|N_p\cap N_q|/|N_p\cup N_q|$, with an explicit policy for empty sets. Numerical distance subtraction requires compatible CCC semantics, scales, versions and alignment. Different neighborhoods are investigation signals, not proof that one perspective is defective.

## 7. Lifecycle and qualification

Candidate and experimental perspectives may be evaluated in a sandbox. Only a qualified version with explicit scope and operational authorization can serve production tasks. The fixture uses P1 and F1 as prequalified baselines for their respective purposes. F2 is a challenger and must satisfy an illustrative utility floor of 0.9 for functional substitution before publication.

F2 fails. Its zero distortion does not compensate for failure of the independent task gate. Record the failure and preserve the candidate for investigation; do not overwrite F1.

A separate forced-publication fault injection below simulates a controller bypassing this gate. It is intentionally invalid, and exists only to test recovery.

## 8. Rollback fixture and dependency governance

| Artifact | Dependencies | Recovery disposition |
|---|---|---|
| F1 encoding and index | F1 version | Restore coherent baseline |
| F2 encoding and index | F2 version | Invalidate for active use |
| Delta dependent | F2 version | Suspend pending revalidation |
| Delta independent | independent native evidence | Preserve qualified status |
| F2 failure record | audit history | Retain for learning |

Perspective rollback switches the active version. Computational rollback restores the corresponding encoding and index. Structural rollback or suspension concerns native deltas whose qualification depends on the withdrawn version. These are distinct operations, even if one coordinator executes them together.

A native delta independently verified after a perspective change is not automatically invalidated by temporal association. Conversely, a dependent delta cannot remain qualified merely because its data still exists. The reference fixture models suspension, not deletion, and retains all audit records.

## 9. Executable Python reference

Python 3.10+; standard library only. Save the following block as `ex006.py` and run `python ex006.py`. All thresholds and labels are synthetic design choices.

```python
from itertools import combinations
from copy import deepcopy

X = {
    'P1': dict(Q=0, A=1, B=4, C=6),
    'F1': dict(Q=0, A=4, B=1, C=3),
    'F2': dict(Q=0, A=.5, B=3, C=4),
}
# Native observations are frozen separately from computational artifacts.
D = {p: {tuple(sorted((a,b))): abs(v[a]-v[b])
         for a,b in combinations(v,2)} for p,v in X.items()}
original = deepcopy(D)
U = {'A': .2, 'B': 1., 'C': .4}

def native(p,a,b):
    return D[p][tuple(sorted((a,b)))]

def max_residual(p):
    return max(abs(d-abs(X[p][a]-X[p][b]))
               for (a,b),d in D[p].items())

def localize(p):
    # Exact exhaustive vector ranking; deterministic tie policy.
    a = min(U, key=lambda a: (abs(X[p]['Q']-X[p][a]),a))
    assert native(p,'Q',a) == min(native(p,'Q',b) for b in U)
    return a

def regret(p):
    return max(U.values())-U[localize(p)]

def phase0(task):
    return {'functional_substitution':'F1', 'physical_proximity':'P1'}[task]

for p in X:
    print(p, 'max residual', max_residual(p), 'result', localize(p),
          'functional regret', round(regret(p),6))
    assert max_residual(p) == 0
assert [localize(p) for p in X] == ['A','B','A']
assert abs(regret('P1')-.8)<1e-12 and regret('F1')==0
assert abs(regret('F2')-.8)<1e-12
assert phase0('functional_substitution')=='F1'
assert phase0('physical_proximity')=='P1'
assert not (U[localize('F2')] >= .9)
a,b = {localize('P1')},{localize('F1')}
assert len(a & b)/len(a | b)==0

# Fault injection: an unqualified version was incorrectly activated.
state = {'active':'F2', 'encoding':'F2-enc', 'index':'F2-index',
         'deltas': {
             'dependent': {'deps':['F2'], 'status':'QUALIFIED'},
             'independent': {'deps':['native-independent'],
                             'status':'QUALIFIED'}},
         'audit':['F2 failed task gate','FAULT: F2 activated']}
manifest = {'F1':('F1-enc','F1-index'), 'F2':('F2-enc','F2-index')}

def rollback(s, target):
    # Copy-on-write simulation; no durable atomicity is claimed.
    new = deepcopy(s)
    withdrawn = s['active']
    new['active'] = target
    new['encoding'],new['index'] = manifest[target]
    for delta in new['deltas'].values():
        if withdrawn in delta['deps']:
            delta['status']='SUSPENDED'
    new['audit'].append(f'rollback {withdrawn} -> {target}')
    return new

before = deepcopy(state)
restored = rollback(state,'F1')
assert state == before
assert restored['active']=='F1'
assert (restored['encoding'],restored['index'])==manifest['F1']
assert restored['deltas']['dependent']['status']=='SUSPENDED'
assert restored['deltas']['independent']['status']=='QUALIFIED'
assert restored['audit'][:len(state['audit'])]==state['audit']
assert D == original
print('rollback:', restored['active'], restored['encoding'],restored['index'])
print('dependent:',restored['deltas']['dependent']['status'])
print('independent:',restored['deltas']['independent']['status'])
print('All embedded assertions passed.')
```

## 10. Expected results

| Perspective | Maximum distortion | Native nearest | Functional selection regret | Functional gate |
|---|---:|---|---:|---|
| P1 | 0 | A | 0.8 | Fail |
| F1 | 0 | B | 0 | Pass |
| F2 | 0 | A | 0.8 | Fail |

P1 is not defective for physical proximity. Its functional gate failure is scope-specific. F2 is not qualified for the proposed functional task. The recovery fixture must restore F1, suspend the F2-dependent delta, preserve the independent delta and retain audit history.

## 11. Evidence and selection learning record

A minimal learning record contains the task ID, candidate perspective versions, qualification scope, selected version, verified native result, task oracle reference, selection regret, alternative results, and explicit leftovers. It also records whether the alternative was evaluated independently or selected using the same task labels.

The current fixture can demonstrate a selection failure but cannot demonstrate generalization of a learned selection policy. A future learner should train on separate tasks, then evaluate on held-out tasks with a fixed budget and compare against manual selection, random selection and parallel multi-perspective calling. Failed alternatives and counterevidence must remain accessible.

## 12. Acceptance tests

| ID | Acceptance criterion | Reference coverage |
|---|---|---|
| T01 | All observed distances exactly represented | Embedded assertion |
| T02 | Physical nearest is A | Embedded assertion |
| T03 | Functional nearest is B | Embedded assertion |
| T04 | Wrong perspective has regret 0.8 | Embedded assertion |
| T05 | Correct perspective has zero regret | Embedded assertion |
| T06 | Phase 0 routes functional task to F1 | Embedded assertion |
| T07 | Phase 0 routes physical task to P1 | Embedded assertion |
| T08 | F2 fails independent utility gate | Embedded assertion |
| T09 | Top-1 cross-view Jaccard is zero | Embedded assertion |
| T10 | Restore active perspective | Embedded assertion |
| T11 | Restore matching encoding and index | Embedded assertion |
| T12 | Suspend dependent delta | Embedded assertion |
| T13 | Preserve independent delta | Embedded assertion |
| T14 | Preserve original snapshot, native data and audit prefix | Embedded assertions |
| T15 | Reject unauthorized publication in production API | Pending |
| T16 | Resolve actual Subject-SOS and evidence references | Pending |
| T17 | Recover after process crash during durable commit | Pending |
| T18 | Revalidate transitive dependencies and concurrent writes | Pending |

## 13. Reproducibility and controls

Record Python version, fixture version, task oracle version, comparison contexts, candidate selection policy, thresholds, code hash and output log. There is no randomness in this reference. Do not modify the fixture after examining results without creating a new version. Keep the deliberately invalid publication event separate from the valid lifecycle path.

Suggested outputs: `fixture.json`, `perspective-evaluation.json`, `selection-residuals.json`, `rollback-before.json`, `rollback-after.json`, `audit.json`, and `test-log.txt`. These are proposed runtime outputs; the reference script prints a minimal log and does not create those files.

## 14. Falsification and next relay

A mismatch between native and encoded distances falsifies the exact-encoding fixture implementation. A wrong result under F1 falsifies the specified routing/localization implementation. Failure to suspend a dependent delta or loss of independent knowledge falsifies the recovery contract for this fixture.

The broader hypothesis that Phase 0 improves task performance at acceptable lifecycle cost remains open. It may fail when perspectives are redundant, task intent is ambiguous, selection costs dominate, or the oracle is unreliable. Compare single-view, multi-view and learned selection under matched budgets. Include tasks where the best response is to retain multiple perspectives rather than select one winner.

Extend rollback to versioned dependency DAGs, independent evidence lineage, stale index detection, transactional failure injection and requalification of suspended deltas. Avoid interpreting successful synthetic assertions as production conformance.

## 15. Conclusion and related specifications

This lab separates encoding residual, cross-perspective difference and selection regret. It demonstrates why correct computation is insufficient without a suitable comparison perspective, and why perspective evolution must be reversible without indiscriminately erasing intelligence.

- [MSCWEA-009 — Perspective-Governed Encoding and Learning](../papers/MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md)
- [SPEC-006 — Perspective View Lifecycle and Rollback](../specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md)
- [SPEC-004 — Two-Phases Localization Contract](../specs/SPEC-004-Two-Phases-Localization-Contract.md)
- [SPEC-005 — Residual Localization and CDE Operators](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md)
- [EX-005 — Geo and Multi-Closure Visualization Lab](EX-005-Geo-and-Multi-Closure-Visualization-Lab.md)
- [EX-007 — Cross-BU Alignment and Bridge Lab](EX-007-Cross-BU-Alignment-and-Bridge-Lab.md)

> Select the perspective before trusting the map. Verify the task independently. Roll back consistently. Preserve qualified intelligence.
