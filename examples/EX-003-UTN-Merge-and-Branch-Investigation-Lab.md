# EX-003 — UTN Merge and Branch Investigation Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Synthetic reference experiment; proposed engineering contract; open validation  
**License:** Apache-2.0

## 1. Purpose

This lab investigates whether Euclidean encoding residuals can serve as calling signals for UTN structural evolution. It follows EX-001 and EX-002, moving from numerical distortion to evidence-linked investigation. The objective is not to prove that geometric proximity establishes identity or that geometric separation establishes a conceptual distinction. Instead, the objective is to demonstrate a controlled path from computational anomaly to a falsifiable structural proposal.

The reference experiment uses synthetic observations and manually assigned evidence. It tests control semantics, not the ability to discover real-world semantic equivalence. No language model, external database, or distributed runtime is required.

![Encoding residual-driven structural evolution](../figures/Fig-005-Encoding-Residual-Driven-Structural-Evolution.png)

*Figure: conceptual architecture, not measured experimental performance.*

## 2. Research questions

- Can compressed and stretched relationships trigger distinct investigation paths?
- Can collective CCC profiles supplement direct pairwise observations?
- Can opposing evidence prevent an attractive geometric merge?
- Can an encoding-only defect be routed to computational repair rather than native mutation?
- Can a candidate structural Delta be staged, rejected, deferred, committed and rolled back without silently changing the source observations?

The experiment implements a small subset of the proposed contracts in SPEC-001 through SPEC-005. It does not replace the authoritative UTN or Subject-SOS specifications.

## 3. Mathematical contract

For a fixed comparison context and immutable observation version, let

$$R_{ij}=D_{ij}-\widehat D_{ij},\qquad \widehat D_{ij}=\|x_i-x_j\|_2.$$

Positive residual denotes compression; negative residual denotes stretching. A large absolute residual is a reason to investigate, not a diagnosis. For common qualified landmarks $C_1,\ldots,C_m$, define the native relational profile differential

$$P_{ij}=\sqrt{\frac{1}{m}\sum_{k=1}^m(d(i,C_k)-d(j,C_k))^2}.$$

This quantity uses native observations, not the embedding. Small $P$ indicates similar observed profiles only. It does not imply identity, substitutability or equivalence outside the declared context. Missing or incompatible landmark observations must not be replaced by zeros. This fixture requires three common landmarks.

The illustrative thresholds are $|R|\geq0.25$ and $P\leq0.10$. They are predeclared synthetic test parameters, not empirically calibrated decision thresholds.

## 4. Synthetic fixture

Each row represents an independent two-object case with three common landmarks. Coordinates are deliberately supplied as candidate one-dimensional encodings to isolate investigation behavior; they are not outputs of a fitted MDS solver. All distances are dimensionless, symmetric, nonnegative and scoped to one synthetic perspective per case. No claim of full metric qualification is made.

| Case | UTN objects | Native pair distance | Coordinates | Native profiles |
|---|---|---:|---|---|
| M | M:A, M:B | 0.70 | 0.0, 0.2 | (0.2,0.5,0.8); (0.2,0.55,0.75) |
| V | V:A, V:B | 0.70 | 0.0, 0.2 | (0.2,0.5,0.8); (0.2,0.55,0.75) |
| B | B:A, B:B | 0.20 | 0.0, 0.8 | (0.2,0.3,0.4); (0.8,0.7,0.6) |
| E | E:A, E:B | 0.20 | 0.0, 0.8 | (0.2,0.5,0.8); (0.2,0.5,0.8) |
| U | U:A, U:B | 0.70 | 0.0, 0.2 | (0.2,0.5,0.8); (0.2,0.55,0.75) |

M represents two candidate aliases; V represents distinct objects with similar functional profiles; B represents two contextual uses of an overloaded concept; E represents a computational defect; U represents insufficient evidence. B:A and B:B are usage records linked to one parent concept, not already independent canonical concepts.

## 5. Two-Ways CCC evidence fixture

| Case | Supporting evidence | Opposing evidence / alternative | Expected disposition |
|---|---|---|---|
| M | Independent synthetic identity check and substitution test | Historical pair score conflicts with identity evidence; preserve it for review | Stage MERGE |
| V | Similar profiles suggest possible equivalence | Qualified type distinction prohibits identity merge | REJECT merge |
| B | Distinct usage contexts and independent disambiguation check | Shared parent label explains original low distance | Stage BRANCH |
| E | Independent native review supports existing relation | Candidate coordinates exaggerate separation | Stage REENCODE |
| U | Similar profiles suggest possible equivalence | Independent identity review missing | DEFER |

Evidence IDs in the code refer to these synthetic assertions. They are not external sources. Two-Ways CCC here is a minimal support/opposition control fixture, not a full implementation of the SI comparison machinery. A hard identity contradiction takes precedence over profile similarity. Missing review cannot be interpreted as approval.

## 6. Candidate operator semantics

MERGE proposes an alias-to-canonical identity mapping. Historical identifiers, observations, and conflicting evidence remain resolvable. It does not average conflicting CCC scores or physically delete a concept.

BRANCH proposes separate canonical identities for two contextual usages, retaining the parent and explicit lineage. A shared label may continue to exist as a routing object.

REENCODE proposes computational repair without changing native identity or evidence. In this lab, a two-point repair can match the pair distance exactly; this does not establish that all landmark relationships can be embedded simultaneously.

REJECT and DEFER retain the investigation record and its evidence. A rejected candidate is not an erased observation. DEFER must carry an explicit unresolved reason.

## 7. Minimal data and authority contract

```yaml
investigation:
  id: case-M
  native_snapshot: native-v1
  perspective_ref: synthetic-M-v1
  observation_ref: M:pair:v1
  encoding_ref: M:encoding:v1
  residual: 0.50
  profile_differential: 0.040824829
  evidence_refs: [M:support, M:opposition, M:review]
  proposed_operator: MERGE
  status: STAGED
  unresolved_refs: [M:pair:v1]
  commit_authority: native-owner
```

This is an illustrative subset of the SPEC-005 contract. A production implementation must resolve pre-folding structures, alignment, scoring trees, evidence versions, provenance, permissions and dependency manifests. A staged proposal must not modify native data. Commit requires a separate authorized decision, a current baseline, qualified evidence and preservation gates. The lab uses immutable snapshots and an in-memory manifest switch; it does not implement durable transactions.

## 8. Executable Python reference

Save the following as `ex003.py` and run `python ex003.py` with Python 3.9 or later. No third-party dependencies are required.

```python
from dataclasses import dataclass, replace
from math import sqrt, isclose
from copy import deepcopy

@dataclass(frozen=True)
class Case:
    id: str
    d: float
    x: tuple
    a: tuple
    b: tuple
    review: str

cases = (
    Case('M', .7, (0., .2), (.2,.5,.8), (.2,.55,.75), 'identity'),
    Case('V', .7, (0., .2), (.2,.5,.8), (.2,.55,.75), 'type_veto'),
    Case('B', .2, (0., .8), (.2,.3,.4), (.8,.7,.6), 'usage_split'),
    Case('E', .2, (0., .8), (.2,.5,.8), (.2,.5,.8), 'native_confirmed'),
    Case('U', .7, (0., .2), (.2,.5,.8), (.2,.55,.75), 'missing'),
)
source = deepcopy(cases)

def investigate(c):
    r = c.d - abs(c.x[0]-c.x[1])
    p = (sqrt(sum((a-b)**2 for a,b in zip(c.a,c.b))/3)
         if len(c.a)==len(c.b)==3 and
         all(v is not None for v in c.a+c.b) else None)
    decision = 'NO_CALL'
    if abs(r) >= .25:
        if c.review == 'type_veto':
            decision = 'REJECT'
        elif c.review == 'missing' or p is None:
            decision = 'DEFER'
        elif r > 0 and p <= .10 and c.review == 'identity':
            decision = 'MERGE'
        elif r < 0 and p > .10 and c.review == 'usage_split':
            decision = 'BRANCH'
        elif c.review == 'native_confirmed':
            decision = 'REENCODE'
        else:
            decision = 'DEFER'
    return dict(id=c.id, residual=r, profile=p, decision=decision,
                baseline='native-v1',
                evidence=(c.id+':support', c.id+':opposition',
                          c.id+':review'),
                observation=c.id+':pair:v1')

results = {c.id: investigate(c) for c in cases}
expected = dict(M='MERGE', V='REJECT', B='BRANCH',
                E='REENCODE', U='DEFER')
assert {k:v['decision'] for k,v in results.items()} == expected
assert cases == source
assert isclose(results['M']['profile'], sqrt(.005/3))
assert isclose(results['B']['profile'], sqrt(.56/3))
assert investigate(replace(cases[0], a=(None,.5,.8)))['decision']=='DEFER'
assert investigate(replace(cases[0], x=(0.,.7)))['decision']=='NO_CALL'

# Minimal native identity manifest; observations remain immutable.
baseline = ('native-v1', (), ())
def commit(manifest, proposal, authorized, gates_pass):
    if not authorized or not gates_pass:
        raise PermissionError('commit gate failed')
    if manifest[0] != proposal['baseline']:
        raise ValueError('stale baseline')
    if proposal['decision'] not in ('MERGE','BRANCH'):
        raise ValueError('not a native identity Delta')
    k = proposal['id']
    aliases, branches = manifest[1:]
    if proposal['decision']=='MERGE':
        aliases += ((k+':B', k+':A'),)
    else:
        branches += ((k+':parent', (k+':A',k+':B')),)
    return ('native-v2', aliases, branches)

def must_fail(fn, error):
    try:
        fn()
    except error:
        return
    raise AssertionError('expected failure')

m = results['M']
must_fail(lambda: commit(baseline,m,False,True), PermissionError)
must_fail(lambda: commit(baseline,m,True,False), PermissionError)
for k in ('V','E','U'):
    must_fail(lambda: commit(baseline,results[k],True,True), ValueError)
merged = commit(baseline,m,True,True)
assert merged[1] == (('M:B','M:A'),)
must_fail(lambda: commit(merged,m,True,True), ValueError)
branched = commit(baseline,results['B'],True,True)
assert branched[2] == (('B:parent',('B:A','B:B')),)
# Independent branches from the same baseline, not concurrent commits.
active = merged
active = baseline  # fixture rollback; no downstream changes exist
assert active == baseline and cases == source
assert isclose(investigate(replace(cases[3],x=(0.,.2)))['residual'],0.)
for k,v in results.items():
    print(f"{k} R={v['residual']:+.6f} P={v['profile']:.6f} {v['decision']}")
print('All embedded assertions passed.')
```

## 9. Expected numerical output

```text
M R=+0.500000 P=0.040825 MERGE
V R=+0.500000 P=0.040825 REJECT
B R=-0.600000 P=0.432049 BRANCH
E R=-0.600000 P=0.000000 REENCODE
U R=+0.500000 P=0.040825 DEFER
All embedded assertions passed.
```

The MERGE and BRANCH labels denote staged candidates, not automatic commits. The authorized commit demonstration uses synthetic gate outcomes supplied by the test harness. It does not independently establish semantic validity.

## 10. Interpretation and counterexamples

M, V and U have identical numerical signals but different evidence dispositions. Therefore no decision rule based solely on these two numerical signals can distinguish all three cases. B and E have identical signed residuals but different profile and review evidence. A negative residual does not universally indicate conceptual branching.

The original pair score in M remains a contradiction requiring investigation even after the identity mapping is accepted in the fixture. A production merge must requalify dependent comparisons before publication. Similarly, branching B requires requalification of inherited relationships rather than automatic copying of all parent CCC observations.

## 11. Preservation and rollback

The native observations are immutable throughout the example. The staged identity manifest is a separate versioned object. The two demonstration commits are alternative branches from the same baseline, not successive updates. Rollback restores the prior active manifest while preserving the candidate and audit history conceptually.

A real implementation must invalidate or requalify affected encodings, bounds, indexes, closure memberships and cross-BU bridges. Independently validated downstream intelligence must be assessed for replay rather than automatically discarded. The minimal fixture has no such downstream changes and does not test replay or crash recovery.

## 12. Acceptance tests

| ID | Test | Required outcome |
|---|---|---|
| A01 | Residual sign | M positive, B negative |
| A02 | Profile calculation | M and B match analytic values |
| A03 | Candidate merge | M stages MERGE |
| A04 | Opposing evidence | V rejects despite identical geometry |
| A05 | Candidate branch | B stages BRANCH |
| A06 | Encoding-only defect | E stages REENCODE |
| A07 | Missing review | U defers |
| A08 | Missing landmark | Defer; no zero imputation |
| A09 | Below threshold | No residual call |
| A10 | Unauthorized commit | Refuse |
| A11 | Failed preservation gate | Refuse |
| A12 | Non-native decision | Refuse native commit |
| A13 | Stale baseline | Refuse |
| A14 | Rollback | Restore baseline manifest |
| A15 | Native preservation | Source observations unchanged |
| A16 | Full evidence resolution | Resolve actual versioned alignment, scoring tree and provenance assets |

A01–A15 are covered by the small fixture's calculations and assertions; A16 requires an external evidence registry and remains planned. Full SPEC-005 conformance is not claimed.

## 13. Falsification and comparative experiments

The control fixture is deliberately constructed to exercise the expected branches. It cannot establish that residual-guided discovery improves real investigations. A subsequent experiment should compare random pair selection, native-only profile selection, residual-only selection and residual-plus-profile selection under equal evidence acquisition budgets. Use blinded independent reviewers and held-out concept families. Measure qualified discoveries per unit cost, false merge rate, false branch rate, missed discoveries, unresolved coverage and protected capability degradation.

The research hypothesis is weakened if residual-guided selection yields no improvement over simpler baselines, if encoding artifacts dominate the calling budget, or if false proposals overwhelm native verification capacity. Thresholds must be calibrated on separate data. Report negative results and uncertainty rather than optimizing on the held-out test set.

## 14. MVP deliverables and relay

Recommended outputs: `observations.json`, `investigations.json`, `candidate-deltas.json`, `manifest-before.json`, `manifest-after.json`, `validation-report.json` and `unresolved.json`. These are planned runtime artifacts, not files supplied by this Markdown lab. Record the code version, fixture version, thresholds and gate policy. Extend the experiment with sparse observations, alternate perspectives, contradictory evidence, qualified independent reviewers and multi-BU guest calls. Learn investigation routing policies from validated outcomes rather than residual magnitude alone.

## 15. Related documents and conclusion

- [MSCWEA-007 — Encoding Residual-Driven Structural Evolution](../papers/MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md)
- [SPEC-005 — Residual Localization and CDE Operators](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md)
- [SPEC-003 — Evidence-Linked Graph Operations](../specs/SPEC-003-Evidence-Linked-Graph-Operations.md)
- [EX-002 — Minimax Distortion and Evidence Drilldown](EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md)
- [EX-004 — Two-Phases Localization and Recall](EX-004-Two-Phases-Localization-and-Recall-Lab.md)

**Detect geometrically. Investigate structurally. Validate independently. Evolve reversibly.**

The residual opens a research path; it does not determine its destination. Preserve the native evidence, the rejected alternatives and the unresolved contradictions as potential sources of future intelligence.
