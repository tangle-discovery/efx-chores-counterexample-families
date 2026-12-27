# proof_audit.py

Tests the lemma-level statements of proof.md on every bundle of I(n).

```python
#!/usr/bin/env python3
"""Mechanical audit of the finite statements used in proof.md (Lemmas 2, 3, 4 and the lists in case (X0,Y2)),
for both families and every a in a range.  It enumerates every sub-multiset of the chore set of I(n)
(as a vector of counts per kind) and tests each statement literally.  It does not replace the counting
arguments of the nine cases; it checks the menus those arguments start from.
Usage: python3 proof_audit.py [AMAX]      (default AMAX = 12, i.e. n up to 26)
"""
import sys, itertools, family

def audit(n):
    cnt, names, cop, (X, Y) = family.instance(n)
    a, b = cnt
    K = len(cop); odd = (n % 2 == 1)
    iD, iB, iQ, iA = names.index("D"), names.index("B"), names.index("Q"), names.index("A")
    iS = names.index("Qstar") if not odd else None
    alpha, L, gamma = X[iA], X[iQ], Y[iA]; lam = Y[iB] - gamma
    assert L == 2 * alpha + 1 and X[iD] + a * X[iB] == alpha - 1
    assert sum(cop[k] * Y[k] for k in ([iQ] if odd else [iQ, iS])) == gamma - 1
    assert Y[iD] == gamma + 4 and lam == (11 if odd else 8) and gamma >= 16
    assert cop[iA] == n - 1 and cop[iD] + cop[iB] == a + 1 and sum(cop) == 2 * n + 1
    Rk = [iQ] if odd else [iQ, iS]; Pk = [iD, iB]
    checked = 0
    for v in itertools.product(*[range(c + 1) for c in cop]):
        size = sum(v)
        if size == 0: continue
        x = sum(v[k] * X[k] for k in range(K)); y = sum(v[k] * Y[k] for k in range(K))
        rx = x - min(X[k] for k in range(K) if v[k]); ry = y - min(Y[k] for k in range(K) if v[k])
        k = v[iA]; nP = v[iD] + v[iB]; nR = sum(v[q] for q in Rk); yR = sum(v[q] * Y[q] for q in Rk)
        nQ = v[iQ]; nS = v[iS] if not odd else 0
        # Lemma 2
        if size >= 2:
            if nR: assert rx >= L
            if k: assert rx >= alpha and ry >= gamma
            if nP: assert ry >= gamma + 4
            if v[iB]: assert ry >= gamma + lam
        # Lemma 3
        if x >= alpha: assert k or nR
        if x >= L: assert nR or (k >= 2 and (k >= 3 or nP))
        if y >= gamma: assert k or nP
        if y >= gamma + 4: assert nP or k >= 2 or (k == 1 and yR >= 4 and (nR >= 2 or nS == 1))
        # Lemma 4 menus (necessary conditions for an owner of the given type at the given level)
        if rx <= alpha - 1:                                   # X0
            assert (size == 1 and (k == 1 or nR == 1)) or nP == size
        if rx <= 2 * alpha and x >= alpha:                    # X1
            ok = (size == 1 and nR == 1) or (nR == 0 and (k == 1 or (k == 2 and nP <= 1) or (k == 3 and nP == 0)))
            assert ok
            if nR == 0 and k == 2 and nP == 1: assert rx == 2 * alpha
            if nR == 0 and k == 3 and nP == 0: assert rx == 2 * alpha
            if nR == 0 and k == 1 and nP >= 2: assert rx >= alpha + 2
        if ry <= gamma - 1:                                   # Y0
            assert (size == 1 and (k == 1 or nP == 1)) or nR == size
        if ry <= gamma + 3 and y >= gamma:                    # Y1
            ok = (size == 1 and (nP == 1 or k == 1)) or (nP == 0 and k == 1 and nR == 1) \
                 or (nP == 0 and k == 1 and nQ == 2 and nS == 0) or (size == 2 and k == 2)
            assert ok
            if nP == 0 and k == 1 and nQ == 2 and nS == 0: assert ry == gamma + 3
        # Case (X0,Y2): bundles without P-chores, Y-cost >= gamma+4
        if nP == 0 and y >= gamma + 4:
            if ry <= gamma + 4:                               # (i) and (ii, p0 = B)
                assert (size == 2 and k == 2) or (k == 1 and ((nQ == 2 and nS == 0) or (nQ == 0 and nS == 1)))
            if ry <= gamma + lam:                             # (ii, p0 = D), the other Y-bundles
                assert (size == 2 and k == 2) or (k == 1 and nR <= (4 if odd else 3) and (nS == 0 or nR <= 2))
        # Case (X0,Y2)(ii, p0 = D): the bundle containing D and no B
        if v[iD] == 1 and v[iB] == 0 and ry <= gamma + lam:
            assert (size == 2 and k == 1) or (k == 0 and nR <= (3 if odd else 2))
        checked += 1
    return checked

AMAX = int(sys.argv[1]) if len(sys.argv) > 1 else 12
tot = 0
for n in range(7, 2 * AMAX + 3):
    c = audit(n); tot += c
    print(f"n={n}: {c} bundles checked, all statements hold")
print(f"AUDIT PASSED for n = 7..{2*AMAX+2} ({tot} bundles)")
```
