# EX-002 — Minimax Distortion and Evidence Drilldown Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Bottom-up reference experiment; synthetic fixtures; open engineering validation  
**License:** Apache-2.0

## 1. Purpose

This lab connects numerical distortion optimization to evidence-linked structural investigation. It extends [EX-001](EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md) and operationalizes [MSCWEA-004](../papers/MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md) and [MSCWEA-005](../papers/MSCWEA-005-Visualization-and-Evidence-Linked-Graph-Operations.md).

The central question is not simply whether an embedding can be improved. It is whether the system can identify what has been compressed or stretched, resolve the original comparison, and initiate an appropriate investigation without silently changing native knowledge.

![Folding, distortion and evidence drilldown](../figures/Fig-003-Folding-Distortion-and-Evidence-Drilldown.png)

*Conceptual architecture; not an experimental plot.*

## 2. Scope and prerequisites

Use Python 3 and NumPy on a CPU. No LLM, external dataset, graph database or numerical optimization service is required. The lab uses a deliberately restricted one-dimensional fixture with an analytic solution, so the expected results do not depend on optimizer convergence.

The native observation model follows [SPEC-001](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md); encoding and graph operations follow [SPEC-002](../specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md) and [SPEC-003](../specs/SPEC-003-Evidence-Linked-Graph-Operations.md). The compact records below are teaching adapters, not a claim of full schema conformance.

## 3. Fixture A — incompatible distance triangle

Three synthetic UTN objects A, B and C share one fixed comparison context P1, CCC definition D1 and observation version V1. Distances are dimensionless, symmetric and nonnegative. They are not a qualified metric because the triangle inequality fails.

| Pair | Native folded distance | Encoding weight | Observation ID |
|---|---:|---:|---|
| A–B | 1 | 1 | O-AB |
| B–C | 1 | 1 | O-BC |
| A–C | 3 | 4 | O-AC |

Weights are optimization priorities, not confidence values. All observations remain immutable during this lab. The inconsistency is intentional and does not identify which observation, if any, should be revised.

## 4. Minimax solution and proof

Let $x_A=0$, $x_B=u$, $x_C=u+v$ with $u,v\geq0$. The encoded distances are $u,v,u+v$. Define signed residual $R_{ij}=D_{ij}-\widehat D_{ij}$; positive means compression and negative means stretching.

If every absolute residual is at most $t$, then the Euclidean triangle inequality implies

$$3-t\leq \widehat D_{AC}\leq \widehat D_{AB}+\widehat D_{BC}\leq 2+2t.$$

Consequently $t\geq 1/3$ in every Euclidean dimension. The coordinates $(0,4/3,8/3)$ attain this bound, proving global minimax optimality for this fixture. This proof does not establish a general minimax solver.

## 5. Weighted stress and competing objectives

For the same ordered line, minimize

$$J(u,v)=(u-1)^2+(v-1)^2+4(u+v-3)^2.$$

The stationary equations give $u=v=13/9$. The Hessian is positive definite and the solution lies in the feasible interior. Thus it is optimal for this ordered line. It also attains the global Euclidean weighted-stress minimum: for any distances with short-edge sum $s$, the short-edge squared errors are at least $(s-2)^2/2$, while the long-edge penalty is at least $4\max(0,3-s)^2$. Minimizing that bound gives $s=26/9$, attained by the stated coordinates.

| Objective | Encoded AB, BC | Encoded AC | Signed residuals AB, BC, AC | Weighted stress | Max absolute residual |
|---|---:|---:|---|---:|---:|
| Minimax | 4/3 | 8/3 | −1/3, −1/3, +1/3 | 2/3 | 1/3 |
| Weighted stress | 13/9 | 26/9 | −4/9, −4/9, +1/9 | 4/9 | 4/9 |

Neither objective dominates the other. The weighted solution favors the long edge; minimax protects the worst pair. Report both objectives rather than selecting a winner from a single aggregate score.

## 6. Critical relationship preservation

Suppose AC is a protected comparison with absolute distortion tolerance 0.2, fixed before optimization. The unconstrained minimax solution fails this gate; the weighted-stress solution passes it.

A constrained minimax alternative must have encoded AC at least 2.8. The triangle inequality forces at least one short edge to be at least 1.4, hence maximum distortion at least 0.4. Coordinates $(0,1.4,2.8)$ attain that lower bound and satisfy the AC gate. Its weighted stress is 0.48.

This example illustrates a hard preservation constraint, not permission to revise native AC. If all pairs instead require distortion at most 0.2, the problem is infeasible by Section 4. Report infeasibility explicitly.

## 7. Fixture B — folding collision and evidence resolution

Two additional synthetic pairs D–E and F–G use a separate fixed context P2 and the same folding rule $F(z_1,z_2)=(z_1+z_2)/2$. Their component values are illustrative dissimilarity scores, not measured facts.

| Observation | Component vector | Folded distance | Supporting evidence | Opposing evidence |
|---|---|---:|---|---|
| O-DE | (0.1, 0.9) | 0.5 | E-DE-S: component 1 close | E-DE-O: component 2 distant |
| O-FG | (0.5, 0.5) | 0.5 | E-FG-S: shared attributes | E-FG-O: remaining differences |

The identical folded distance does not imply identical comparison structure. Store alignment IDs, component values, scoring tree references, evidence IDs and explicit leftovers separately. The fold is not invertible. Evidence drilldown resolves the original record by identity and version; it never reconstructs it from a vector distance.

## 8. Evidence-linked operation contract

A residual record binds an observation ID and version to an encoding ID, context, coordinate frame, native distance, encoded distance and signed residual. A query must resolve the exact observation version. Missing evidence is returned as an explicit unresolved reference; a mismatched version fails closed.

A large positive residual may call an investigation into compression, identity alignment, collective relational similarity or inadequate dimensionality. A large negative residual may call an investigation into stretching, mixed perspectives or possible branching. Neither sign establishes a structural defect. In Fixture A the triangle inconsistency itself guarantees nonzero residual, even if all source records are faithfully preserved.

Use the operation levels Q (query), I (investigation), P (proposal), C (commit). This lab implements Q and produces I-level calling signals only. P and C are deliberately outside the executable scope. A later proposal must pass [SPEC-005](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md).

## 9. Executable reference implementation

Save the following as `ex002.py` and run `python ex002.py`. The script computes analytic embeddings, evaluates gates and resolves a minimal synthetic evidence registry. It does not modify native records or implement a general-purpose optimizer.

```python
import numpy as np
from copy import deepcopy

pairs = [(0, 1), (1, 2), (0, 2)]
ids = ['O-AB', 'O-BC', 'O-AC']
D = np.array([1., 1., 3.])
w = np.array([1., 1., 4.])
registry = {}
for oid, d in zip(ids, D):
    registry[(oid, 'V1')] = dict(
        context='P1', ccc='D1', distance=float(d),
        alignment='ALIGN-' + oid, tree='TREE-' + oid,
        components=[float(d)],
        supporting=['E-' + oid + '-S'],
        opposing=['E-' + oid + '-O'],
        leftovers=['Synthetic evidence; no real-world claim'])
for oid, z in [('O-DE', [.1, .9]), ('O-FG', [.5, .5])]:
    registry[(oid, 'V1')] = dict(
        context='P2', ccc='D2', distance=sum(z)/2,
        alignment='ALIGN-' + oid, tree='TREE-' + oid,
        components=z, supporting=['E-' + oid + '-S'],
        opposing=['E-' + oid + '-O'],
        leftovers=['Component-level differences retained'])

baseline = deepcopy(registry)

def evaluate(name, x):
    dh = np.array([abs(x[i]-x[j]) for i,j in pairs])
    r = D-dh
    records = [dict(observation=oid, version='V1',
                    encoding=name, context='P1',
                    native=float(d), encoded=float(h),
                    residual=float(e))
               for oid,d,h,e in zip(ids,D,dh,r)]
    return dict(records=records, stress=float(w @ (r*r)),
                rmse=float(np.sqrt(np.mean(r*r))),
                maximum=float(np.max(abs(r))),
                ac_gate=bool(abs(r[2]) <= .2+1e-12))

def resolve(record):
    key = (record['observation'], record['version'])
    if key not in registry:
        raise KeyError('UNRESOLVED_OBSERVATION_VERSION')
    native = registry[key]
    if native['context'] != record['context']:
        raise ValueError('CONTEXT_MISMATCH')
    if not np.isclose(native['distance'], record['native'],
                      rtol=0, atol=1e-12):
        raise ValueError('NATIVE_DISTANCE_MISMATCH')
    return deepcopy(native)

def investigate(record, threshold=.3):
    if abs(record['residual']) <= threshold:
        return None
    return dict(level='I', observation=record['observation'],
                signal=('COMPRESSION' if record['residual'] > 0
                        else 'STRETCHING'),
                evidence=resolve(record), commit_authorized=False)

results = {
    'minimax': evaluate('minimax', [0,4/3,8/3]),
    'weighted': evaluate('weighted', [0,13/9,26/9]),
    'protected': evaluate('protected', [0,1.4,2.8])}
for name, result in results.items():
    print(name, 'stress=%.6f rmse=%.6f max=%.6f AC_gate=%s' %
          (result['stress'],result['rmse'],result['maximum'],
           result['ac_gate']))
    for record in result['records']:
        resolve(record)
        call = investigate(record)
        if call:
            assert not call['commit_authorized']
            print(' ', call['observation'], call['signal'])

assert np.isclose(results['minimax']['maximum'],1/3)
assert np.isclose(results['weighted']['stress'],4/9)
assert np.isclose(results['weighted']['maximum'],4/9)
assert np.isclose(results['protected']['maximum'],.4)
assert np.isclose(results['protected']['stress'],.48)
assert not results['minimax']['ac_gate']
assert results['weighted']['ac_gate'] and results['protected']['ac_gate']
assert registry[('O-DE','V1')]['distance'] == registry[('O-FG','V1')]['distance']
assert registry[('O-DE','V1')]['components'] != registry[('O-FG','V1')]['components']
record = results['minimax']['records'][0]
for field, value, error in [('version','V2',KeyError),
                            ('context','P2',ValueError),
                            ('native',99.,ValueError)]:
    try:
        resolve(dict(record, **{field:value}))
    except error:
        pass
    else:
        raise AssertionError('Invalid reference accepted')
assert registry == baseline
print('All embedded assertions passed.')
```

## 10. Expected outputs and interpretation

| Encoding | Weighted stress | RMSE (unweighted) | Maximum distortion | AC gate |
|---|---:|---:|---:|---|
| Minimax | 0.666667 | 0.333333 | 0.333333 | FAIL |
| Weighted | 0.444444 | 0.368514 | 0.444444 | PASS |
| Protected minimax | 0.480000 | 0.346410 | 0.400000 | PASS |

At investigation threshold 0.3, minimax calls all three pairs; weighted and protected minimax call AB and BC only. A smaller residual does not imply stronger evidence. A threshold controls investigation cost, not epistemic validity.

## 11. Acceptance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Analytic minimax | Maximum = 1/3 |
| T02 | Weighted objective | Stress = 4/9 |
| T03 | Objective conflict | Weighted max > minimax max |
| T04 | Protected minimax | Maximum = 0.4, AC gate passes |
| T05 | Infeasible all-pair gate | Reject tolerance 0.2 analytically |
| T06 | Signed residual | AC compressed, AB/BC stretched |
| T07 | Folding collision | Equal fold, distinct component records |
| T08 | Evidence drilldown | Resolve exact observation and context |
| T09 | Missing version | Explicit failure |
| T10 | Context mismatch | Explicit failure |
| T11 | Native value mismatch | Explicit failure |
| T12 | Investigation authority | No commit authorization |
| T13 | Native immutability | Registry equals baseline |
| T14 | Missing evidence asset | Preserve unresolved reference; no fabrication |
| T15 | Snapshot rollback | Restore consistent encoding and residual versions |
| T16 | Unobserved pair | No deterministic bound inferred from observed maximum |

T14–T16 require additional engineering fixtures. The script checks selected numerical and reference invariants, not full production conformance.

## 12. Optional experiments

Sweep the AC weight from 1 to 100 and plot stress, maximum distortion and AC error. For weight $q>0$, the ordered-line weighted optimum is $u=v=(1+3q)/(1+2q)$. Compare it with the minimax solution and the protected solution. Report the Pareto tradeoff without treating weight as confidence.

Next, introduce a missing observation, a competing perspective, and an evidence reference that cannot be resolved. Preserve missingness instead of imputing a native zero. Test whether investigation can distinguish structural inconsistency from representational limitation. Finally, implement a general constrained optimizer and compare its outputs against the analytic lower bounds above; report solver failures and tolerances.

## 13. Reproducibility and outputs

Suggested local output directory: `runs/EX-002/<run-id>/`, containing input snapshot, context and encoding manifests, coordinates, residual records, gate report, investigation calls, unresolved references and test results. Record Python and NumPy versions, floating-point tolerance, objective, and source revision. This layout is proposed; the compact script prints results rather than writing these artifacts.

Never overwrite the original observations when producing a new encoding. An observed maximum applies to the evaluated pairs only. It is not a certified bound for new objects or missing relationships.

## 14. Falsification and limitations

The implementation fails this lab if it reports a maximum below the proved lower bound, silently accepts incompatible references, treats a folding collision as identity equivalence, authorizes a merge from a residual sign, or changes the native registry during numerical optimization.

The larger research hypothesis is that evidence-linked residual investigation improves structural learning relative to numerical optimization alone. This fixture demonstrates the mechanism, not the hypothesis's empirical superiority. Compare against an optimization-only baseline on held-out structural tasks, including investigation cost, false proposals, missed contradictions and preservation failures. Record negative results in [FALSIFICATION-AND-NEGATIVE-RESULTS](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

## 15. Relay and next steps

Proceed to [EX-003](EX-003-UTN-Merge-and-Branch-Investigation-Lab.md) to investigate candidate structural changes using native evidence, collective relational profiles and Two-Ways CCC. Use [EX-004](EX-004-Two-Phases-Localization-and-Recall-Lab.md) to examine the separate question of candidate recall and qualified exclusion.

The lab establishes a small, inspectable boundary between computational improvement and structural evolution. A better map may reveal a better question; it does not automatically authorize a different world.

> Minimize distortion where appropriate. Preserve critical relationships. Resolve the evidence. Investigate before evolution.
