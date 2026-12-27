# extra_large_n.py

Decider 2 alone on the families for larger n.

```python
#!/usr/bin/env python3
"""Extra check beyond the required range: the DP decider alone on the families for larger n."""
import sys, time, family, decider_dp
lo, hi = int(sys.argv[1]), int(sys.argv[2])
for n in range(lo, hi + 1):
    cnt, names, cop, cost = family.instance(n)
    t = time.time(); ok, wit, pairs = decider_dp.decide(cnt, cop, cost)
    print(f"n={n} chores={sum(cop)} dp: {'EFX EXISTS' if ok else 'NO EFX'} threshold_pairs={pairs} seconds={time.time()-t:.1f}", flush=True)
```
