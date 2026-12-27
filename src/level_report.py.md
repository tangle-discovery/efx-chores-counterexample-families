# level_report.py

Decider 2 restricted to each of the nine cases of the proof; the case of every EFX allocation of the two perturbed instances.

```python
#!/usr/bin/env python3
"""Link between the enumeration and the nine cases of proof.md.

Part 1: for n = 7..NMAX and each of the nine level pairs (Xi, Yj), decider 2 is run with its thresholds
restricted to that pair.  If an EFX allocation had (mu_x, mu_y) in the pair, the thresholds equal to its
true minima would succeed; so "none" in a cell means: no EFX allocation falls in that case.
Part 2: for the two perturbed instances, every EFX allocation is listed with its true (mu_x, mu_y) and
the level pair it falls in.
Usage: python3 level_report.py [NMAX]   (needs ./efx_dfs)
"""
import sys, subprocess, family, decider_dp

def levels(n):
    cnt, names, cop, (X, Y) = family.instance(n)
    alpha, gamma = X[names.index("A")], Y[names.index("A")]
    xl = [lambda m: m < alpha, lambda m: alpha <= m <= 2 * alpha, lambda m: m >= 2 * alpha + 1]
    yl = [lambda m: m < gamma, lambda m: gamma <= m <= gamma + 3, lambda m: m >= gamma + 4]
    return alpha, gamma, xl, yl

NMAX = int(sys.argv[1]) if len(sys.argv) > 1 else 12
print("== 1. Decider 2 restricted to each level pair ==")
bad = 0
for n in range(7, NMAX + 1):
    cnt, names, cop, cost = family.instance(n)
    alpha, gamma, xl, yl = levels(n)
    cells = []
    for i in range(3):
        for j in range(3):
            ok, wit, pairs = decider_dp.decide(cnt, cop, cost, keep0=xl[i], keep1=yl[j])
            cells.append(f"(X{i},Y{j}): {'EXISTS' if ok else 'none'} [{pairs} threshold pairs]"); bad += ok
    print(f"n={n} alpha={alpha} gamma={gamma}: " + "; ".join(cells), flush=True)

print("== 2. The two perturbed instances: every EFX allocation and the case it falls in ==")
for label, n0, (t, k, delta) in (("n=8, Y-cost of B lowered by 1", 8, (1, 1, -1)), ("n=7, X-cost of Q raised by 1", 7, (0, 2, +1))):
    cnt, names, cop, cost = family.instance(n0); c2 = [list(cost[0]), list(cost[1])]; c2[t][k] += delta
    alpha, gamma, xl, yl = levels(n0)
    out = subprocess.run(["./efx_dfs", "all", "100"], input=family.to_text(cnt, cop, c2), capture_output=True, text=True).stdout.strip().split("\n")
    print(f"{label}: {out[-1]}")
    for line in out[:-1]:
        bundles = [tuple(int(z) for z in tok.split("(")[1].rstrip(")").split(",")) for tok in line.split()]
        mux = min(sum(v[q] * c2[0][q] for q in range(len(cop))) for v in bundles)
        muy = min(sum(v[q] * c2[1][q] for q in range(len(cop))) for v in bundles)
        i = [f(mux) for f in xl].index(True); j = [f(muy) for f in yl].index(True)
        print(f"   allocation {' '.join(line.split())} (kinds {names}): mu_x={mux}, mu_y={muy}, alpha={alpha}, gamma={gamma} -> case (X{i},Y{j})")
print("LEVEL REPORT OK: no EFX allocation in any of the nine cases" if bad == 0 else "LEVEL REPORT: an allocation was found")
```
