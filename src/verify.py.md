# verify.py

Runs the tests of the deciders, the families for n = 7..NMAX, and the one-chore-fewer controls.

```python
#!/usr/bin/env python3
"""Exhaustive verification of the two families for n = 7..NMAX, with controls and ruler tests.

Usage:  g++ -O2 -o efx_dfs efx_dfs.cpp && g++ -O2 -o naive naive.cpp && python3 verify.py [NMAX]
Deciders: (1) efx_dfs  (C++ depth-first search over bundles, pairwise EFX test),
          (2) decider_dp (Python, threshold pairs + reachable-set DP),
          (3) naive (C++, every assignment of individual chores, literal definition; tiny instances only).
"""
import subprocess, sys, random, itertools
import family, decider_dp

def dfs(cnt, cop, cost):
    out = subprocess.run(["./efx_dfs"], input=family.to_text(cnt, cop, cost), capture_output=True, text=True).stdout
    return "EFX EXISTS" in out, out.strip().split("\n")[-1]
def naive(cnt, cop, cost):
    out = subprocess.run(["./naive"], input=family.to_text(cnt, cop, cost), capture_output=True, text=True).stdout
    return "EFX EXISTS" in out, out.strip()
def dp(cnt, cop, cost):
    ok, wit, pairs = decider_dp.decide(cnt, cop, cost)
    if ok: assert literal_check(cnt, cop, cost, wit), "witness fails the definition"
    return ok, wit

def literal_check(cnt, cop, cost, wit):
    """EFX test of a witness straight from the definition, on individual chores."""
    bundles = [(0, v) for v in wit[0]] + [(1, v) for v in wit[1]]
    K = len(cop)
    if len(wit[0]) != cnt[0] or len(wit[1]) != cnt[1]: return False
    if any(sum(v[k] for _, v in bundles) != cop[k] for k in range(K)): return False
    items = [[k for k in range(K) for _ in range(v[k])] for _, v in bundles]   # chores as kind labels
    for i, (t, _) in enumerate(bundles):
        for pos in range(len(items[i])):
            rest = sum(cost[t][k] for q, k in enumerate(items[i]) if q != pos)
            for j in range(len(bundles)):
                if j != i and rest > sum(cost[t][k] for k in items[j]): return False
    return True

fails = 0
def expect(cond, msg):
    global fails
    print(("ok   " if cond else "FAIL ") + msg, flush=True)
    if not cond: fails += 1

NMAX = int(sys.argv[1]) if len(sys.argv) > 1 else 12
print("== 1. Tests of the deciders on instances with a known answer ==")
hetao = ([2, 2], [3, 5, 5], [[20, 1, 7], [20, 7, 1]])        # He-Tao: 4 agents, 13 chores, no EFX
nv = naive(*hetao)
r = [nv[0], dfs(*hetao)[0], dp(*hetao)[0]]
expect(r == [False, False, False], f"He-Tao 4 agents 13 chores: naive/dfs/dp say EFX exists = {r} (known: none); naive output: {nv[1]}")
for k in range(3):
    cop = list(hetao[1]); cop[k] -= 1
    r = [naive(hetao[0], cop, hetao[2])[0], dfs(hetao[0], cop, hetao[2])[0], dp(hetao[0], cop, hetao[2])[0]]
    expect(r[0] == r[1] == r[2], f"He-Tao minus one chore of kind {k}: naive/dfs/dp = {r} (must agree)")
rng = random.Random(20261214); agree = 0; nexist = 0; trials = 300
for _ in range(trials):
    cnt = [rng.randint(1, 2), rng.randint(1, 2)]; K = rng.randint(2, 4)
    cop = [rng.randint(1, 3) for _ in range(K)]
    while sum(cop) > 9: cop[rng.randrange(K)] = 1
    cost = [[rng.randint(1, 9) for _ in range(K)] for _ in range(2)]
    r = [naive(cnt, cop, cost)[0], dfs(cnt, cop, cost)[0], dp(cnt, cop, cost)[0]]
    agree += (r[0] == r[1] == r[2]); nexist += r[0]
expect(agree == trials, f"{trials} random tiny instances: all three deciders agree on {agree} (EFX exists in {nexist})")
known = {"reference instance 1": ([3, 4], [1, 3, 5, 6], [[3, 2, 21, 10], [20, 27, 3, 16]]),
         "reference instance 2": ([3, 4], [2, 2, 5, 6], [[2, 3, 23, 11], [18, 14, 2, 11]])}
for nm, I in known.items():
    r = [dfs(*I)[0], dp(*I)[0]]
    expect(r == [False, False], f"{nm} (7 agents, 15 chores): dfs/dp say EFX exists = {r} (known: none)")
# degraded versions of the family must be detected as having an EFX allocation (the deciders do not always say NO)
cnt, names, cop, cost = family.instance(8); c2 = [list(cost[0]), list(cost[1])]; c2[1][1] -= 1   # Y-cost of B: gamma+7
r = [dfs(cnt, cop, c2)[0], dp(cnt, cop, c2)[0]]
expect(r == [True, True], f"n=8 family with Y-cost of B lowered by 1: dfs/dp say EFX exists = {r} (expected: exists)")
cnt, names, cop, cost = family.instance(7); c2 = [list(cost[0]), list(cost[1])]; c2[0][2] += 1   # X-cost of Q: 2*alpha+2
r = [dfs(cnt, cop, c2)[0], dp(cnt, cop, c2)[0]]
expect(r == [True, True], f"n=7 family with X-cost of Q raised by 1: dfs/dp say EFX exists = {r} (expected: exists)")
# all EFX allocations of the two perturbed instances (bundles as counts per kind, in the order of the kinds)
for label, n0, (t, k, delta) in (("n=8, Y-cost of B lowered by 1", 8, (1, 1, -1)), ("n=7, X-cost of Q raised by 1", 7, (0, 2, +1))):
    cnt, names, cop, cost = family.instance(n0); c2 = [list(cost[0]), list(cost[1])]; c2[t][k] += delta
    out = subprocess.run(["./efx_dfs", "all", "5"], input=family.to_text(cnt, cop, c2), capture_output=True, text=True).stdout.strip().split("\n")
    print(f"info {label}: kinds {names}; all EFX allocations (type0 = X, type1 = Y):", flush=True)
    for l in out: print("info    " + " ".join(l.split()), flush=True)

# Remarks of Section 4 of proof.md
for nn in (5, 6):
    cnt, names, cop, cost = family.instance(nn, allow_small=True)
    r = [dfs(cnt, cop, cost)[0], dp(cnt, cop, cost)[0]]
    print(f"info the formulas at a = 2 (n={nn}, outside the theorem): dfs/dp say EFX exists = {r}", flush=True)
alt = ([3, 5], [1, 3, 6, 7], [[3, 2, 21, 10], [23, 30, 3, 19]])   # four kinds, groups (3,5): the analogue that fails
wit = ([(1, 0, 0, 0), (0, 1, 0, 0), (0, 2, 0, 0)], [(0, 0, 2, 1)] * 3 + [(0, 0, 0, 2)] * 2)
expect(literal_check(alt[0], alt[1], alt[2], wit) and dfs(*alt)[0] and dp(*alt)[0],
       "four-kind analogue with groups (3,5), costs X:(3,2,21,10) Y:(23,30,3,19): X {D},{B},{B,B}; Y 3x{A,Q,Q}, 2x{A,A} is EFX (literal definition)")

print(f"== 2. The families, n = 7..{NMAX}: exhaustive search, both deciders ==")
for n in range(7, NMAX + 1):
    cnt, names, cop, cost = family.instance(n)
    desc = ", ".join(f"{nm}x{cop[k]}(X:{cost[0][k]},Y:{cost[1][k]})" for k, nm in enumerate(names))
    e1, line = dfs(cnt, cop, cost); e2, _ = dp(cnt, cop, cost)
    expect((not e1) and (not e2) and sum(cop) == 2 * n + 1,
           f"n={n} agents X:{cnt[0]} Y:{cnt[1]} chores={sum(cop)} [{desc}] dfs: {'EFX EXISTS' if e1 else 'NO EFX'} ({line.split()[-1]}), dp: {'EFX EXISTS' if e2 else 'NO EFX'}")

print(f"== 3. Controls, n = 7..{NMAX}: remove one chore (each kind in turn) -> an EFX allocation exists ==")
for n in range(7, NMAX + 1):
    cnt, names, cop, cost = family.instance(n)
    for k, nm in enumerate(names):
        c2 = list(cop); c2[k] -= 1
        e1, _ = dfs(cnt, c2, cost); e2, wit = dp(cnt, c2, cost)
        ok = e1 and e2 and wit is not None and literal_check(cnt, c2, cost, wit)
        show = ""
        if wit is not None:
            f = lambda v: "{" + ",".join(f"{names[q]}" + (f"x{v[q]}" if v[q] > 1 else "") for q in range(len(names)) if v[q]) + "}"
            show = " witness X: " + " ".join(f(v) for v in wit[0]) + " | Y: " + " ".join(f(v) for v in wit[1])
        expect(ok, f"n={n} minus one {nm} ({sum(c2)} chores): dfs {'exists' if e1 else 'none'}, dp {'exists' if e2 else 'none'}, witness passes literal EFX definition: {ok};{show}")

print("ALL CHECKS PASSED" if fails == 0 else f"{fails} CHECK(S) FAILED")
```
