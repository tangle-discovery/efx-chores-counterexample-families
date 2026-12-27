# family.py

The two families as formulas: `instance(n)` returns agent counts, kind names, copies and the two cost rows.

```python
#!/usr/bin/env python3
"""The two explicit families (n agents, 2n+1 chores) claimed to have no EFX allocation.

instance(n) returns (agent_counts, kind_names, kind_copies, cost_rows) with
agent_counts = [#X agents, #Y agents], cost_rows = [X costs per kind, Y costs per kind].
"""
def instance(n, allow_small=False):
    assert n >= 7 or (allow_small and n >= 5)   # the theorem is for n >= 7; n = 5, 6 only for the remark in Section 4
    if n % 2 == 1:                      # odd family: n = 2a+1, a X-agents, a+1 Y-agents
        a = (n - 1) // 2; b = a + 1
        g = 3 * a + 7                   # gamma = Y-cost of A
        names = ["D", "B", "Q", "A"]
        copies = [1, a, a + 2, 2 * a]
        X = [3, 2, 4 * a + 9, 2 * a + 4]
        Y = [g + 4, g + 11, 3, g]
    else:                               # even family: n = 2a+2, a X-agents, a+2 Y-agents
        a = (n - 2) // 2; b = a + 2
        g = 3 * a + 13                  # gamma = Y-cost of A
        names = ["D", "B", "Q", "Qstar", "A"]
        copies = [1, a, a + 2, 1, 2 * a + 1]
        X = [3, 2, 4 * a + 9, 4 * a + 9, 2 * a + 4]
        Y = [g + 4, g + 8, 3, 6, g]
    assert a + b == n and sum(copies) == 2 * n + 1
    assert all(c > 0 for c in X + Y)
    return [a, b], names, copies, [X, Y]

def to_text(cnt, copies, cost):
    return (f"{len(cnt)} {len(copies)}\n{' '.join(map(str, cnt))}\n{' '.join(map(str, copies))}\n"
            + "\n".join(" ".join(map(str, r)) for r in cost) + "\n")

if __name__ == "__main__":
    import sys
    top = int(sys.argv[1]) if len(sys.argv) > 1 else 12
    for n in range(7, top + 1):
        cnt, names, copies, cost = instance(n)
        print(f"n={n}: X-agents={cnt[0]} Y-agents={cnt[1]} chores={sum(copies)}")
        for k, nm in enumerate(names):
            print(f"   {nm:6s} x{copies[k]:<3d} X-cost {cost[0][k]:<4d} Y-cost {cost[1][k]}")
```
