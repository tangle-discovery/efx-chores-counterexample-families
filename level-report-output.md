# Output of level_report.py 12

Complete standard output of `python3 level_report.py 12` ([code](src/level_report.py.md)). Part 1: for each n and each of the nine cases (Xi, Yj) of [proof.md](proof.md), decider 2 with its thresholds restricted to that case finds no EFX allocation. Part 2: each perturbed instance has exactly one EFX allocation, and it falls in the case whose closing inequality the perturbation breaks.

```text
== 1. Decider 2 restricted to each level pair ==
n=7 alpha=10 gamma=16: (X0,Y0): none [48 threshold pairs]; (X0,Y1): none [16 threshold pairs]; (X0,Y2): none [72 threshold pairs]; (X1,Y0): none [54 threshold pairs]; (X1,Y1): none [18 threshold pairs]; (X1,Y2): none [81 threshold pairs]; (X2,Y0): none [24 threshold pairs]; (X2,Y1): none [8 threshold pairs]; (X2,Y2): none [36 threshold pairs]
n=8 alpha=10 gamma=22: (X0,Y0): none [64 threshold pairs]; (X0,Y1): none [16 threshold pairs]; (X0,Y2): none [80 threshold pairs]; (X1,Y0): none [72 threshold pairs]; (X1,Y1): none [18 threshold pairs]; (X1,Y2): none [90 threshold pairs]; (X2,Y0): none [40 threshold pairs]; (X2,Y1): none [10 threshold pairs]; (X2,Y2): none [50 threshold pairs]
n=9 alpha=12 gamma=19: (X0,Y0): none [70 threshold pairs]; (X0,Y1): none [20 threshold pairs]; (X0,Y2): none [100 threshold pairs]; (X1,Y0): none [77 threshold pairs]; (X1,Y1): none [22 threshold pairs]; (X1,Y2): none [110 threshold pairs]; (X2,Y0): none [28 threshold pairs]; (X2,Y1): none [8 threshold pairs]; (X2,Y2): none [40 threshold pairs]
n=10 alpha=12 gamma=25: (X0,Y0): none [90 threshold pairs]; (X0,Y1): none [20 threshold pairs]; (X0,Y2): none [120 threshold pairs]; (X1,Y0): none [99 threshold pairs]; (X1,Y1): none [22 threshold pairs]; (X1,Y2): none [132 threshold pairs]; (X2,Y0): none [45 threshold pairs]; (X2,Y1): none [10 threshold pairs]; (X2,Y2): none [60 threshold pairs]
n=11 alpha=14 gamma=22: (X0,Y0): none [96 threshold pairs]; (X0,Y1): none [24 threshold pairs]; (X0,Y2): none [144 threshold pairs]; (X1,Y0): none [104 threshold pairs]; (X1,Y1): none [26 threshold pairs]; (X1,Y2): none [156 threshold pairs]; (X2,Y0): none [32 threshold pairs]; (X2,Y1): none [8 threshold pairs]; (X2,Y2): none [48 threshold pairs]
n=12 alpha=14 gamma=28: (X0,Y0): none [120 threshold pairs]; (X0,Y1): none [24 threshold pairs]; (X0,Y2): none [156 threshold pairs]; (X1,Y0): none [130 threshold pairs]; (X1,Y1): none [26 threshold pairs]; (X1,Y2): none [169 threshold pairs]; (X2,Y0): none [50 threshold pairs]; (X2,Y1): none [10 threshold pairs]; (X2,Y2): none [65 threshold pairs]
== 2. The two perturbed instances: every EFX allocation and the case it falls in ==
n=8, Y-cost of B lowered by 1: n=8 m=17 EFX allocations (up to same-type symmetry): 1 nodes=33372
   allocation type0:(0,0,0,0,2) type0:(0,0,0,0,2) type0:(0,0,0,0,2) type1:(1,0,1,0,0) type1:(0,1,1,0,0) type1:(0,1,1,0,0) type1:(0,1,1,0,0) type1:(0,0,1,1,1) (kinds ['D', 'B', 'Q', 'Qstar', 'A']): mu_x=20, mu_y=29, alpha=10, gamma=22 -> case (X1,Y2)
n=7, X-cost of Q raised by 1: n=7 m=15 EFX allocations (up to same-type symmetry): 1 nodes=6972
   allocation type0:(1,0,0,2) type0:(0,1,0,2) type0:(0,2,0,2) type1:(0,0,1,0) type1:(0,0,1,0) type1:(0,0,1,0) type1:(0,0,2,0) (kinds ['D', 'B', 'Q', 'A']): mu_x=22, mu_y=3, alpha=10, gamma=16 -> case (X2,Y0)
LEVEL REPORT OK: no EFX allocation in any of the nine cases
```
