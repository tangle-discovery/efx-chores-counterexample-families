# Output of verify.py 12

Complete standard output of `python3 verify.py 12` ([code](src/verify.py.md)). Kinds are listed as name x copies (X: cost for X, Y: cost for Y). Section 1 tests the deciders, section 2 is the exhaustive search on the families, section 3 the controls with one chore fewer.

```text
== 1. Tests of the deciders on instances with a known answer ==
ok   He-Tao 4 agents 13 chores: naive/dfs/dp say EFX exists = [False, False, False] (known: none); naive output: n=4 m=13 NO EFX assignments=67108864 efx_assignments=0
ok   He-Tao minus one chore of kind 0: naive/dfs/dp = [True, True, True] (must agree)
ok   He-Tao minus one chore of kind 1: naive/dfs/dp = [True, True, True] (must agree)
ok   He-Tao minus one chore of kind 2: naive/dfs/dp = [True, True, True] (must agree)
ok   300 random tiny instances: all three deciders agree on 300 (EFX exists in 300)
ok   reference instance 1 (7 agents, 15 chores): dfs/dp say EFX exists = [False, False] (known: none)
ok   reference instance 2 (7 agents, 15 chores): dfs/dp say EFX exists = [False, False] (known: none)
ok   n=8 family with Y-cost of B lowered by 1: dfs/dp say EFX exists = [True, True] (expected: exists)
ok   n=7 family with X-cost of Q raised by 1: dfs/dp say EFX exists = [True, True] (expected: exists)
info n=8, Y-cost of B lowered by 1: kinds ['D', 'B', 'Q', 'Qstar', 'A']; all EFX allocations (type0 = X, type1 = Y):
info    type0:(0,0,0,0,2) type0:(0,0,0,0,2) type0:(0,0,0,0,2) type1:(1,0,1,0,0) type1:(0,1,1,0,0) type1:(0,1,1,0,0) type1:(0,1,1,0,0) type1:(0,0,1,1,1)
info    n=8 m=17 EFX allocations (up to same-type symmetry): 1 nodes=33372
info n=7, X-cost of Q raised by 1: kinds ['D', 'B', 'Q', 'A']; all EFX allocations (type0 = X, type1 = Y):
info    type0:(1,0,0,2) type0:(0,1,0,2) type0:(0,2,0,2) type1:(0,0,1,0) type1:(0,0,1,0) type1:(0,0,1,0) type1:(0,0,2,0)
info    n=7 m=15 EFX allocations (up to same-type symmetry): 1 nodes=6972
info the formulas at a = 2 (n=5, outside the theorem): dfs/dp say EFX exists = [True, True]
info the formulas at a = 2 (n=6, outside the theorem): dfs/dp say EFX exists = [True, True]
ok   four-kind analogue with groups (3,5), costs X:(3,2,21,10) Y:(23,30,3,19): X {D},{B},{B,B}; Y 3x{A,Q,Q}, 2x{A,A} is EFX (literal definition)
== 2. The families, n = 7..12: exhaustive search, both deciders ==
ok   n=7 agents X:3 Y:4 chores=15 [Dx1(X:3,Y:20), Bx3(X:2,Y:27), Qx5(X:21,Y:3), Ax6(X:10,Y:16)] dfs: NO EFX (nodes=6929), dp: NO EFX
ok   n=8 agents X:3 Y:5 chores=17 [Dx1(X:3,Y:26), Bx3(X:2,Y:30), Qx5(X:21,Y:3), Qstarx1(X:21,Y:6), Ax7(X:10,Y:22)] dfs: NO EFX (nodes=32971), dp: NO EFX
ok   n=9 agents X:4 Y:5 chores=19 [Dx1(X:3,Y:23), Bx4(X:2,Y:30), Qx6(X:25,Y:3), Ax8(X:12,Y:19)] dfs: NO EFX (nodes=23033), dp: NO EFX
ok   n=10 agents X:4 Y:6 chores=21 [Dx1(X:3,Y:29), Bx4(X:2,Y:33), Qx6(X:25,Y:3), Qstarx1(X:25,Y:6), Ax9(X:12,Y:25)] dfs: NO EFX (nodes=103867), dp: NO EFX
ok   n=11 agents X:5 Y:6 chores=23 [Dx1(X:3,Y:26), Bx5(X:2,Y:33), Qx7(X:29,Y:3), Ax10(X:14,Y:22)] dfs: NO EFX (nodes=63119), dp: NO EFX
ok   n=12 agents X:5 Y:7 chores=25 [Dx1(X:3,Y:32), Bx5(X:2,Y:36), Qx7(X:29,Y:3), Qstarx1(X:29,Y:6), Ax11(X:14,Y:28)] dfs: NO EFX (nodes=275926), dp: NO EFX
== 3. Controls, n = 7..12: remove one chore (each kind in turn) -> an EFX allocation exists ==
ok   n=7 minus one D (14 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} | Y: {Qx3,A} {Qx2,A} {Ax2} {Ax2}
ok   n=7 minus one B (14 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,A} {B,A} {B,A} | Y: {Qx5} {A} {A} {A}
ok   n=7 minus one Q (14 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} | Y: {D,A} {Qx4,A} {Ax2} {Ax2}
ok   n=7 minus one A (14 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} | Y: {D,A} {Qx3,A} {Qx2,A} {Ax2}
ok   n=8 minus one D (16 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} | Y: {Qx3,A} {Qx2,A} {Qstar,A} {Ax2} {Ax2}
ok   n=8 minus one B (16 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,A} {B,A} {B,A} | Y: {Qx5,Qstar} {A} {A} {A} {A}
ok   n=8 minus one Q (16 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} | Y: {D,A} {Qx3,A} {Q,Qstar,A} {Ax2} {Ax2}
ok   n=8 minus one Qstar (16 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} | Y: {D,A} {Qx3,A} {Qx2,A} {Ax2} {Ax2}
ok   n=8 minus one A (16 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} | Y: {D,Q} {Qx3,A} {Q,Qstar,A} {Ax2} {Ax2}
ok   n=9 minus one D (18 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} | Y: {Qx3,A} {Qx3,A} {Ax2} {Ax2} {Ax2}
ok   n=9 minus one B (18 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,A} {B,A} {B,A} {B,A} | Y: {Qx6} {A} {A} {A} {A}
ok   n=9 minus one Q (18 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,Bx4} {A} {A} {A} | Y: {Q,A} {Q,A} {Q,A} {Q,A} {Q,A}
ok   n=9 minus one A (18 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} | Y: {D,A} {Qx3,A} {Qx3,A} {Ax2} {Ax2}
ok   n=10 minus one D (20 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} | Y: {Qx3,A} {Qx3,A} {Qstar,A} {Ax2} {Ax2} {Ax2}
ok   n=10 minus one B (20 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,A} {B,A} {B,A} {B,A} | Y: {Qx6,Qstar} {A} {A} {A} {A} {A}
ok   n=10 minus one Q (20 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,Bx4} {A} {A} {A} | Y: {Q,A} {Q,A} {Q,A} {Q,A} {Q,A} {Qstar,A}
ok   n=10 minus one Qstar (20 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} | Y: {D,A} {Qx3,A} {Qx3,A} {Ax2} {Ax2} {Ax2}
ok   n=10 minus one A (20 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} | Y: {D,Qstar} {Qx3,A} {Qx3,A} {Ax2} {Ax2} {Ax2}
ok   n=11 minus one D (22 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} {B} | Y: {Qx4,A} {Qx3,A} {Ax2} {Ax2} {Ax2} {Ax2}
ok   n=11 minus one B (22 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,A} {B,A} {B,A} {B,A} {B,A} | Y: {Qx7} {A} {A} {A} {A} {A}
ok   n=11 minus one Q (22 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,Bx5} {A} {A} {A} {A} | Y: {Q,A} {Q,A} {Q,A} {Q,A} {Q,A} {Q,A}
ok   n=11 minus one A (22 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} {B} | Y: {D,A} {Qx4,A} {Qx3,A} {Ax2} {Ax2} {Ax2}
ok   n=12 minus one D (24 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} {B} | Y: {Qx3,A} {Qx3,A} {Q,Qstar,A} {Ax2} {Ax2} {Ax2} {Ax2}
ok   n=12 minus one B (24 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,A} {B,A} {B,A} {B,A} {B,A} | Y: {Qx7,Qstar} {A} {A} {A} {A} {A} {A}
ok   n=12 minus one Q (24 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,Bx5} {A} {A} {A} {A} | Y: {Q,A} {Q,A} {Q,A} {Q,A} {Q,A} {Q,A} {Qstar,A}
ok   n=12 minus one Qstar (24 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {D,Bx5} {A} {A} {A} {A} | Y: {Q,A} {Q,A} {Q,A} {Q,A} {Q,A} {Q,A} {Q,A}
ok   n=12 minus one A (24 chores): dfs exists, dp exists, witness passes literal EFX definition: True; witness X: {B} {B} {B} {B} {B} | Y: {D,A} {Qx3,A} {Qx3,A} {Q,Qstar,A} {Ax2} {Ax2} {Ax2}
ALL CHECKS PASSED
```
