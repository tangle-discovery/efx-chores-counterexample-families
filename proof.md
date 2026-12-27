---
kind: claim
title: No EFX allocation with n agents and 2n+1 chores, for every n >= 7
evidence_artifacts:
  - src/family.py.md
  - src/efx_dfs.cpp.md
  - src/decider_dp.py.md
  - src/naive.cpp.md
  - src/verify.py.md
  - src/proof_audit.py.md
  - src/extra_large_n.py.md
  - src/level_report.py.md
rerun_command: ["python3", "-c", "import re,os,glob,subprocess,tempfile,sys\nd=tempfile.mkdtemp()\nfor p in glob.glob('src/*.md'):\n    open(os.path.join(d,os.path.basename(p)[:-3]),'w').write(re.search(r'```[^\\n]*\\n(.*)\\n```',open(p).read(),re.S).group(1)+'\\n')\nfor c in (['g++','-O2','-o','efx_dfs','efx_dfs.cpp'],['g++','-O2','-o','naive','naive.cpp'],[sys.executable,'verify.py','10']):\n    subprocess.run(c,cwd=d,check=True)\n"]
rerun_expect: "ALL CHECKS PASSED"
---

# No EFX allocation with n agents and 2n+1 chores, for every n ≥ 7

**Theorem.** For every integer n ≥ 7 the additive chores instance I(n) defined in Section 1 has n agents, exactly 2n+1 chores, strictly positive integer costs, and no EFX allocation.

Together with the theorem of Kobayashi, Mahara and Sakamoto (arXiv:2305.04168: every instance with at most 2n chores has an EFX allocation), this shows that "EFX exists for every instance with at most m chores" holds exactly up to m = 2n, for every n ≥ 7.

The proof (Sections 2 to 4) is a hand proof for all n. Section 5 reports an exhaustive computer enumeration for n = 7, ..., 12 by two independent programs, with a control for each n (one chore fewer: an EFX allocation exists). For n = 7 the instance is the first of the two seven-agent, fifteen-chore instances already known to have no EFX allocation (kinds (1; 3; 20), (3; 2; 27), (5; 21; 3), (6; 10; 16) as (copies; cost for X; cost for Y)); the odd family extends it.

## 1. The instances

There are two types of agents, X and Y; agents of the same type have the same cost function, written x(·) for type X and y(·) for type Y. Costs are additive. Fix an integer a ≥ 3.

**Odd n = 2a+1 (a ≥ 3).** a agents of type X, b = a+1 agents of type Y. Put γ = 3a+7.

| kind | copies | cost for X | cost for Y |
|---|---|---|---|
| D | 1 | 3 | γ+4 = 3a+11 |
| B | a | 2 | γ+11 = 3a+18 |
| Q | a+2 | 4a+9 | 3 |
| A | 2a | 2a+4 | γ = 3a+7 |

Number of chores: 1 + a + (a+2) + 2a = 4a+3 = 2n+1.

**Even n = 2a+2 (a ≥ 3).** a agents of type X, b = a+2 agents of type Y. Put γ = 3a+13.

| kind | copies | cost for X | cost for Y |
|---|---|---|---|
| D | 1 | 3 | γ+4 = 3a+17 |
| B | a | 2 | γ+8 = 3a+21 |
| Q | a+2 | 4a+9 | 3 |
| Q* | 1 | 4a+9 | 6 |
| A | 2a+1 | 2a+4 | γ = 3a+13 |

Number of chores: 1 + a + (a+2) + 1 + (2a+1) = 4a+5 = 2n+1.

Every n ≥ 7 is 2a+1 or 2a+2 for exactly one a ≥ 3. Examples: n = 7 is (X: D 3, B 2, Q 21, A 10; Y: D 20, B 27, Q 3, A 16) with 1, 3, 5, 6 copies; n = 8 is (X: D 3, B 2, Q 21, Q* 21, A 10; Y: D 26, B 30, Q 3, Q* 6, A 22) with 1, 3, 5, 1, 7 copies.

## 2. Notation and facts used throughout

Both families are treated together. Write

- α = 2a+4 (the X-cost of A) and L = 4a+9 = 2α+1 (the X-cost of Q and of Q*);
- b for the number of Y-agents (a+1 or a+2), so n = a+b;
- λ = 11 in the odd family and λ = 8 in the even family, so y(B) = γ+λ;
- **P-chores** for the chores of kinds D and B, **R-chores** for those of kinds Q and Q*.

Counts, in both families: there are n−1 = a+b−1 copies of A, a+1 P-chores, and b+1 R-chores (odd: a+2 copies of Q; even: a+2 copies of Q and the single Q*).

Cost facts, in both families (direct from the tables):

- (F1) All P-chores together cost X exactly 3 + 2a = α − 1. Each P-chore costs X at least 2.
- (F2) Every R-chore costs X exactly L = 2α+1; for X, R-chores are the most expensive chores and L > α > 3 > 2.
- (F3) All R-chores together cost Y exactly γ − 1 (odd: 3(a+2) = 3a+6; even: 3(a+2)+6 = 3a+12).
- (F4) For Y: every R-chore costs at most 6, y(A) = γ ≥ 16, y(D) = γ+4, y(B) = γ+λ > γ+4. So P-chores are the most expensive chores for Y, and B is the most expensive kind.

For a nonempty bundle S define the **reduced costs**

ρx(S) = x(S) − min over g in S of x(g),  ρy(S) = y(S) − min over g in S of y(g).

An **X-bundle** is the bundle of an X-agent and a **Y-bundle** the bundle of a Y-agent. A bundle is **P-only** (**R-only**) if it is nonempty and all its chores are P-chores (R-chores). {A, r}, {A} ∪ T and the like list the chores of a bundle by kind.

Fix an allocation and call its bundles X_1, ..., X_n. Put μx = min over all n bundles of x(X_j) and μy = min over all n bundles of y(X_j).

**Lemma 1 (what EFX implies).** In an EFX allocation every bundle is nonempty, every X-agent's bundle S satisfies ρx(S) ≤ μx, and every Y-agent's bundle S satisfies ρy(S) ≤ μy.

*Proof.* Let agent i have type X and nonempty bundle S, and let g be a chore of S that is cheapest for X. EFX applied to g gives ρx(S) = x(S∖g) ≤ x(X_j) for every j ≠ i; also ρx(S) ≤ x(S) trivially. Hence ρx(S) ≤ μx. The same for Y. If some bundle were empty then μx = μy = 0, so every nonempty bundle would have reduced cost 0 for its owner, which (costs being positive) means it has exactly one chore; then there are at most n−1 chores, not 2n+1. ∎

**Lemma 2 (a bundle with at least two chores).** Let S have at least two chores.

- (a) If S contains an R-chore then ρx(S) ≥ L.
- (b) If S contains an A then ρx(S) ≥ α.
- (c) If S contains an A then ρy(S) ≥ γ.
- (d) If S contains a P-chore then ρy(S) ≥ γ+4; if S contains a B then ρy(S) ≥ γ+λ.

*Proof.* Let g be the chore removed (a cheapest one for the type in question). (a) If g is not an R-chore, an R-chore remains. If g is an R-chore then, R-chores being the most expensive for X, every chore of S is an R-chore and one remains. (b) If g is not an A, an A remains. If g is an A, every chore of S costs X at least α and one remains. (c) As (b) with γ. (d) If g is not a P-chore, all P-chores of S remain. If g is a P-chore, every chore of S costs Y at least y(g) ≥ γ+4, so all are P-chores and one remains; and if S contains a B while the cheapest chore g is a P-chore, then either g is a D and the B remains, or g is a B and every chore of S is a B. ∎

**Lemma 3 (what a cost threshold forces a bundle to contain).** For any bundle S:

- (a) x(S) ≥ α implies S contains an A or an R-chore.
- (b) x(S) ≥ L implies S contains an R-chore, or S contains at least two copies of A and, besides them, a third A or a P-chore.
- (c) y(S) ≥ γ implies S contains an A or a P-chore.
- (d) y(S) ≥ γ+4 implies S contains a P-chore, or at least two copies of A, or exactly one A together with R-chores of total Y-cost at least 4 (that is: at least two R-chores, or the chore Q*).

*Proof.* (a) Otherwise S has only P-chores, x(S) ≤ α−1 by (F1). (b) Let S have no R-chore and k copies of A. By (F1), x(S) ≤ kα + α − 1, which is below L = 2α+1 if k ≤ 1; and if k = 2 with no P-chore then x(S) = 2α < L. (c) Otherwise S has only R-chores, y(S) ≤ γ−1 by (F3). (d) Let S have no P-chore and at most one A. With no A, y(S) ≤ γ−1. With one A, y(S) = γ + (Y-cost of its R-chores), and a single copy of Q contributes only 3. ∎

**Levels.** All costs are integers, so exactly one of the following holds for μx, and exactly one for μy:

- X0: μx < α.  X1: α ≤ μx ≤ 2α.  X2: μx ≥ 2α+1 = L.
- Y0: μy < γ.  Y1: γ ≤ μy ≤ γ+3.  Y2: μy ≥ γ+4.

**Lemma 4 (menus: which bundles an agent can hold at each level, in an EFX allocation).** Below, k denotes the number of copies of A in the bundle (the kind with n−1 copies); every menu is obtained by going through k = 0, k = 1, k = 2 and k ≥ 3.

- **X0.** An X-agent's bundle is {A}, a single R-chore, or consists of P-chores only.
- **X1.** Every bundle (of any agent) contains an A or an R-chore. An X-agent's bundle is a single R-chore, or has no R-chore and is one of: {A} ∪ T with T a (possibly empty) set of P-chores; {A, A}; {A, A, p} with p one P-chore; {A, A, A}. Moreover ρx({A,A,p}) = ρx({A,A,A}) = 2α, and ρx({A} ∪ T) ≥ α+2 whenever T has at least two P-chores.
- **X2.** Every bundle contains an R-chore, or contains at least two copies of A and, besides them, a third A or a P-chore.
- **Y0.** A Y-agent's bundle is {A}, {D}, {B}, or consists of R-chores only.
- **Y1.** Every bundle contains an A or a P-chore. A Y-agent's bundle is one of {D}, {B}, {A}, {A, r} with r one R-chore, {A, Q, Q}, {A, A}. Moreover ρy({A,Q,Q}) = γ+3.
- **Y2.** Every bundle contains a P-chore, or at least two copies of A, or exactly one A together with R-chores of total Y-cost at least 4.

*Proof.* By Lemma 1, an X-agent's bundle S has ρx(S) ≤ μx and every bundle has X-cost at least μx; likewise for Y.

X0: if S has at least two chores and contains an A or an R-chore, Lemma 2(a),(b) gives ρx(S) ≥ α > μx. So S is a single chore or has only P-chores.

X1: the first sentence is Lemma 3(a). Let S be an X-agent's bundle. If S contains an R-chore and another chore, ρx(S) ≥ L > 2α ≥ μx by Lemma 2(a); so S is a single R-chore. Otherwise S has no R-chore, hence k ≥ 1 by the first sentence; write T for its set of P-chores. If T is nonempty the cheapest chore of S is a P-chore and ρx(S) = kα + x(T) − min x(T). k = 1: no restriction, and if |T| ≥ 2 then x(T) − min x(T) ≥ 2 by (F1). k = 2: T empty gives ρx = α; |T| = 1 gives ρx = 2α; |T| ≥ 2 gives ρx ≥ 2α+2 > μx, excluded. k = 3: T empty gives ρx = 2α; T nonempty gives ρx ≥ 3α > μx, excluded. k ≥ 4: ρx ≥ 3α, excluded.

X2: this is Lemma 3(b).

Y0: if S has at least two chores and contains an A or a P-chore, Lemma 2(c),(d) gives ρy(S) ≥ γ > μy. So S is a single chore or has only R-chores.

Y1: the first sentence is Lemma 3(c). Let S be a Y-agent's bundle. If S contains a P-chore and another chore, ρy(S) ≥ γ+4 > μy by Lemma 2(d); so S is {D} or {B}. Otherwise S has no P-chore, hence k ≥ 1; write T for its set of R-chores. k = 1: if T is nonempty, ρy(S) = γ + y(T) − min y(T), and this is at most γ+3 exactly when |T| = 1 or T = {Q, Q} (for T = {Q, Q*} it is γ+6, and for |T| ≥ 3 it is at least γ+6). k = 2: T empty gives ρy = γ; T nonempty gives ρy ≥ 2γ > γ+3 (the removed chore is an R-chore, both A's remain), excluded. k ≥ 3: ρy ≥ 2γ, excluded.

Y2: this is Lemma 3(d). ∎

## 3. The nine cases

Suppose, for contradiction, that an EFX allocation of I(n) exists. Exactly one of the nine combinations (Xi, Yj) of levels holds. Each is refuted below, using only Lemmas 1 to 4 and counting. Recall: a ≥ 3; n = a+b bundles, all nonempty; n−1 copies of A; a+1 P-chores (one D, a copies of B); b+1 R-chores.

Overview (the reason each case fails, in one line; the full arguments follow):

| | Y0: μy < γ | Y1: γ ≤ μy ≤ γ+3 | Y2: μy ≥ γ+4 |
|---|---|---|---|
| **X0: μx < α** | every A is alone in its bundle, and one bundle would hold all other chores | X-agents hold only D, B; the Y-bundles {A, Q}, {A, Q, Q}, {A, A} cannot take all copies of Q | X-agents hold only D, B; the Y-agents cannot take all the R-chores |
| **X1: α ≤ μx ≤ 2α** | X-agents hold all A, D, B; a bundle {A, A, A} and a bundle {A} ∪ T exclude each other | every bundle would contain an A | counting A's and P-chores fixes the shape of all bundles; a Y-bundle with B is then too costly |
| **X2: μx ≥ 2α+1** | each X-bundle holds at most one of the a+1 P-chores | the X-agents have too few A's | counting A's, P-chores and R-chores |

### Case (X0, Y0)

By the menus X0 and Y0, a bundle containing an A is exactly {A}. So n−1 bundles are {A}, and the one remaining bundle contains all P-chores and all R-chores. That bundle is neither a single chore, nor P-only, nor R-only, contradicting the menus.

### Case (X0, Y1)

By Y1 every bundle contains an A or a P-chore, so an X-agent's bundle is {A} or P-only (a single R-chore is excluded). R-chores therefore lie only in Y-bundles of the forms {A, r} and {A, Q, Q}. Let u1, u2 be the numbers of Y-bundles {A, Q} and {A, Q, Q}; all a+2 copies of Q are in these, so u1 + 2·u2 = a+2. In the even family Q* lies in a Y-bundle {A, Q*}; let s = 1 in the even family and s = 0 in the odd family be the number of such bundles. In both families b = a+1+s, so u1 + u2 + s ≤ b gives u1 + u2 ≤ a+1, hence u2 ≥ 1.

So some Y-agent holds {A, Q, Q} with reduced cost γ+3, hence μy ≥ γ+3 and no bundle equals {A} (Y-cost γ). Then all a X-bundles are P-only and nonempty, so X-agents hold at least a P-chores and the Y-agents hold at most one: the number r of Y-bundles {D} or {B} is 0 or 1. Let v be the number of Y-bundles {A, A}. Counting Y-bundles: u1 + u2 + s + v + r = b = a+1+s. Counting copies of A (all are in Y-bundles now): u1 + u2 + s + 2v = a+b−1 = 2a+s. Subtracting, v = a−1+r, and then u1 + u2 = 2 − 2r ≤ 2. Hence a+2 = u1 + 2·u2 ≤ 4, contradicting a ≥ 3.

### Case (X0, Y2)

By the menu X0 and Lemma 3(d), an X-bundle cannot be {A} (Y-cost γ) or a single R-chore (Y-cost at most 6); so all a X-bundles are P-only and nonempty. Hence X-agents hold all a+1 P-chores or exactly a of them.

*Preliminary (bundles of A's and R-chores).* Let S be a Y-agent's bundle with no P-chore, let M ≥ γ+4 be a number with ρy(S) ≤ M < 2γ, and recall y(S) ≥ μy ≥ γ+4. Then S contains an A (else y(S) ≤ γ−1). If S has at least two A's and is not {A, A}, removing its cheapest chore leaves two copies of A, so ρy(S) ≥ 2γ > M: impossible. So S = {A, A}, or S = {A} ∪ T with T a set of R-chores with y(T) ≥ 4 and y(T) − min y(T) ≤ M − γ. (★)

**(i) X-agents hold all a+1 P-chores.** Then one X-bundle has two P-chores and the others one each. If the pair were {D, B}, its reduced cost for X would be 3, while another X-bundle is {B} with X-cost 2 (the a−1 ≥ 2 other X-bundles are single copies of B): this contradicts Lemma 1. So the pair is {B, B} and {D} is a bundle; its Y-cost is γ+4, so μy = γ+4. The Y-agents hold exactly the A's and the R-chores. By (★) with M = γ+4, each Y-bundle is {A, A} or {A} ∪ T with y(T) ≥ 4 and y(T) − min y(T) ≤ 4, that is T = {Q, Q} or T = {Q*} (for T = {Q}: y(T) = 3; for T = {Q, Q*} and for |T| ≥ 3: y(T) − min y(T) ≥ 6). With u bundles {A, Q, Q}, v bundles {A, A} and s as before (s = 1 bundle {A, Q*} in the even family, s = 0 in the odd): u + v + s = b = a+1+s and u + 2v + s = a+b−1 = 2a+s. So v = a−1 and u = 2, and the Y-agents hold only 4 copies of Q, fewer than a+2. Contradiction.

**(ii) X-agents hold exactly a P-chores.** Then each X-bundle is a single P-chore, and the remaining P-chore p0 lies in the bundle Y_j of some Y-agent.

*p0 is a B.* Then {D} is an X-bundle and μy = γ+4 as in (i). If Y_j had a second chore, Lemma 2(d) would give ρy(Y_j) ≥ γ+λ > γ+4; so Y_j = {B}. The other b−1 Y-bundles hold all A's and all R-chores, and as in (i) each is {A, A}, {A, Q, Q} or {A, Q*}: u + v + s = b−1 = a+s and u + 2v + s = 2a+s. So v = a and u = 0: no bundle holds a copy of Q. Contradiction.

*p0 is the D.* Then the X-bundles are a copies of {B}, with Y-cost γ+λ, so μy ≤ γ+λ and every Y-agent's bundle has reduced cost at most γ+λ. Note γ+λ < 2γ since γ ≥ 16 > λ.

The bundle Y_j: suppose it contains an A. If it had at least three chores, removing its cheapest chore (an R-chore if there is one, otherwise an A) would leave D and an A, so ρy(Y_j) ≥ 2γ+4 > γ+λ: impossible. So Y_j = {D, A}. Otherwise Y_j = {D} ∪ T with T a set of R-chores, and if T is nonempty, ρy(Y_j) = γ + 4 + y(T) − min y(T) ≤ γ+λ, i.e. y(T) − min y(T) ≤ λ − 4.

- Odd family (λ − 4 = 7): 3(|T| − 1) ≤ 7, so |T| ≤ 3.
- Even family (λ − 4 = 4): T is one of ∅, {Q}, {Q*}, {Q, Q}, so |T| ≤ 2.

The other b−1 Y-bundles have no P-chore; by (★) with M = γ+λ each is {A, A} or {A} ∪ T with y(T) − min y(T) ≤ λ.

- Odd family (λ = 11): 3(|T| − 1) ≤ 11, so |T| ≤ 4.
- Even family (λ = 8): |T| ≤ 3 (four R-chores give at least 9), and if Q* is in T then |T| ≤ 2 (for {Q, Q, Q*} the value is 9).

Let κ = 1 if Y_j = {D, A} and κ = 0 otherwise; among the other b−1 Y-bundles let u be the number with exactly one A and v the number of {A, A}. Then u + v = b−1 and u + 2v + κ = a+b−1, so v = a − κ and u = b − 1 − a + κ.

- Odd family (b = a+1): u = κ. If κ = 1, the single bundle {A} ∪ T must contain all a+2 ≥ 5 copies of Q (Y_j = {D, A} and the {A, A} bundles contain none), but |T| ≤ 4. If κ = 0, then u = 0 and all a+2 ≥ 5 copies of Q are in Y_j, but there |T| ≤ 3. Contradiction.
- Even family (b = a+2): u = κ+1. If κ = 1, two bundles {A} ∪ T hold all a+3 ≥ 6 R-chores; the one containing Q* has at most 2 and the other at most 3. If κ = 0, Y_j holds at most 2 R-chores and the single bundle {A} ∪ T at most 3. In both cases at most 5 < 6 R-chores are placed. Contradiction.

### Case (X1, Y0)

By X1 every bundle contains an A or an R-chore, so by the menu Y0 every Y-bundle is {A} or R-only. Hence all a+1 P-chores are in X-bundles, and by the menu X1 these are X-bundles without R-chores containing an A. There are at most a of them, so one holds at least two P-chores; by the menu it is {A} ∪ T with |T| ≥ 2, and its reduced cost is at least α+2. So μx ≥ α+2 and no bundle equals {A}. Therefore all b Y-bundles are R-only; they use at least b of the b+1 R-chores, so the number e of X-bundles that are a single R-chore is 0 or 1.

The other a − e X-bundles contain all n−1 copies of A; let n1, n2, n3 be the numbers of them with exactly 1, 2, 3 copies (the menu allows nothing else). Then n1 + n2 + n3 = a − e and n1 + 2·n2 + 3·n3 = a+b−1, so n3 − n1 = b − a − 1 + 2e ≥ 0. We saw n1 ≥ 1; hence n3 ≥ 1. A bundle {A, A, A} has reduced cost 2α, so μx ≥ 2α; but a bundle {A} ∪ T has X-cost at most α + (α−1) < 2α by (F1). Contradiction.

### Case (X1, Y1)

By X1 every bundle contains an A or an R-chore; by Y1 every bundle contains an A or a P-chore. In the menu Y1 the bundles {D}, {B} contain neither an A nor an R-chore, so every Y-bundle contains an A. In the menu X1 a single R-chore contains neither an A nor a P-chore, so every X-bundle contains an A. So all n bundles contain an A, but there are only n−1 copies. Contradiction.

### Case (X1, Y2)

By Lemma 3(d) an X-bundle is not a single R-chore (Y-cost at most 6) and not {A}. By the menu X1 every X-bundle therefore has no R-chore, has at least one A, and, if it has exactly one A, has at least one P-chore. Let e be the number of X-bundles with at least two copies of A.

A Y-bundle without an A contains an R-chore (X1) and a P-chore (Lemma 3(d)). Split the Y-bundles into classes: C0 (no A; contains a P-chore and an R-chore), C1 (exactly one A, no P-chore), C2 (at least one A and at least one P-chore), C3 (at least two A's, no P-chore), with sizes c0 + c1 + c2 + c3 = b. Counting copies of A and P-chores:

(a − e) + 2e + c1 + c2 + 2·c3 ≤ a+b−1,  (a − e) + c0 + c2 ≤ a+1.

Adding, c0 + c1 + 2·c2 + 2·c3 ≤ b = c0 + c1 + c2 + c3. Hence c2 = c3 = 0 and both inequalities are equalities: c1 = b−1−e and c0 = e+1; X-bundles with at least two A's have exactly two; X-bundles with one A have exactly one P-chore; each C0 bundle has exactly one P-chore; and these account for all a+1 P-chores, so the X-bundles with two A's are exactly {A, A}. All R-chores are in Y-bundles: a C0 bundle is {p} ∪ T with p one P-chore and T a nonempty set of R-chores, and a C1 bundle is {A} ∪ T with y(T) ≥ 4 (Lemma 3(d)).

*Odd family* (b = a+1, the R-chores are a+2 copies of Q). A C1 bundle has |T| ≥ 2. So a+2 ≥ c0 + 2·c1 = (e+1) + 2(a−e), i.e. e ≥ a−1.

- e = a: c1 = 0 and c0 = a+1, so every Y-bundle is one P-chore plus at least one Q, and the a+2 copies of Q are spread over a+1 bundles. The bundle containing D has at most two Q's, so its Y-cost is at most γ+10. A bundle containing a B has another chore, so its reduced cost is at least γ+11 by Lemma 2(d). This contradicts Lemma 1.
- e = a−1: c1 = 1 and c0 = a, and a+2 ≥ a·1 + 2 forces the C1 bundle to be {A, Q, Q} (Y-cost γ+6) and every C0 bundle to be {p, Q}. The a ≥ 2 bundles of C0 contain different P-chores, so one of them is {B, Q}, with reduced cost γ+11 > γ+6. Contradiction.

*Even family* (b = a+2, the R-chores are a+2 copies of Q and Q*). Every Y-bundle contains at least one R-chore and there are b+1 R-chores in b Y-bundles: exactly one Y-bundle has two R-chores and every other has exactly one. A C1 bundle needs T = {Q*} or |T| = 2, so c1 ≤ 2, i.e. e ≥ a−1.

- e = a: c1 = 1 and c0 = a+1, so D and all copies of B lie in C0 bundles. The C1 bundle is {A, Q*}, {A, Q, Q} (both of Y-cost γ+6) or {A, Q, Q*}. In the first two cases a C0 bundle containing B has reduced cost at least γ+8 > γ+6. In the third case the C1 bundle is the one with two R-chores and holds Q*, so every C0 bundle is {p, Q}; then {D, Q} has Y-cost γ+7 while {B, Q} has reduced cost γ+8. Contradiction in all cases.
- e = a−1: c1 = 2 and c0 = a. Both C1 bundles need T = {Q*} or |T| = 2; there is one Q* and one bundle with two R-chores, so they are {A, Q*} and {A, Q, Q}, both of Y-cost γ+6, and every C0 bundle is {p, Q}. The a ≥ 2 bundles of C0 contain different P-chores, so one is {B, Q}, with reduced cost γ+8 > γ+6. Contradiction.

### Case (X2, Y0)

By X2 and the menu Y0, a Y-bundle cannot be {A}, {D} or {B}; so all b Y-bundles are R-only, and all A's and all P-chores are in X-bundles. The b Y-bundles share at most b+1 R-chores, so at least one of them is a single R-chore, of X-cost L. Hence μx = L and every X-bundle S has ρx(S) ≤ L = 2α+1. We show S contains at most one P-chore.

- If S contains an R-chore r: ρx(S) = L + x(S∖r) − (cheapest chore of S∖r) when S∖r is nonempty, so S∖r has at most one chore.
- If S has no R-chore: by X2 it has k ≥ 2 copies of A. With T its set of P-chores: if T is nonempty, ρx(S) = kα + x(T) − min x(T) ≤ 2α+1 forces k = 2 and |T| = 1.

So the a X-bundles hold at most a P-chores, but they hold all a+1. Contradiction.

### Case (X2, Y1)

By X2, the bundles {D}, {B}, {A} and {A, A} of the menu Y1 are excluded ({A, A} has neither a third A nor a P-chore). So every Y-bundle is {A, r} or {A, Q, Q}: the Y-agents hold exactly b copies of A and at least b R-chores. The X-agents hold a−1 copies of A and at most one R-chore, so at least a−1 X-bundles have no R-chore, and by X2 each of these needs two copies of A: 2(a−1) ≤ a−1, contradicting a ≥ 3.

### Case (X2, Y2)

Call a bundle R-free if it has no R-chore. Let f be the number of R-free bundles. The other n−f bundles each contain an R-chore, so n − f ≤ b+1, i.e. f ≥ a−1. By X2 each R-free bundle has at least two copies of A and, besides them, a third A or a P-chore; in particular 2f ≤ n−1 = a+b−1 ≤ 2a+1, so f ≤ a. By Lemma 3(d), every bundle without a P-chore has at least two A's, or exactly one A and R-chores of Y-cost at least 4. (◆)

*Odd family* (2a copies of A; R-chores: a+2 copies of Q).

- f = a: the R-free bundles contain all 2a copies of A, two each, hence each contains a P-chore: at least a P-chores. The other a+1 bundles contain no A, so by (◆) each contains a P-chore: at least a+1 more. But there are only a+1 P-chores and a ≥ 3. Contradiction.
- f = a−1: the other a+2 bundles each contain exactly one Q. The R-free bundles take at least 2a−2 copies of A, so at most 2 copies lie in the bundles with a Q. By (◆) a bundle with exactly one Q and no P-chore has at least two A's; so there is at most one such bundle, and at least a+1 of the bundles with a Q contain a P-chore. As there are a+1 P-chores and a+2 bundles with a Q, exactly a+1 of them contain one P-chore each, all P-chores are there, and the remaining one contains two A's. So the R-free bundles contain exactly 2a−2 copies of A, two each, and no P-chore, contradicting X2 (there is at least one R-free bundle, since f = a−1 ≥ 2).

*Even family* (2a+1 copies of A; R-chores: a+2 copies of Q and Q*, a+3 in all).

- f = a: the other a+2 bundles contain the a+3 R-chores. The R-free bundles take at least 2a copies of A, so at most one A lies in the bundles with R-chores. By (◆) a bundle with an R-chore and no P-chore contains an A; so there is at most one such bundle, at least a+1 bundles with R-chores contain a P-chore, hence exactly a+1 of them, one P-chore each, and the remaining one contains the last A. So the R-free bundles contain exactly 2a copies of A, two each, and no P-chore, contradicting X2.
- f = a−1: the other a+3 bundles each contain exactly one R-chore. The R-free bundles take at least 2a−2 copies of A, so at most 3 copies lie in the bundles with an R-chore. By (◆) a bundle with exactly one R-chore and no P-chore has at least two A's, or it contains Q* and at least one A. With at most 3 copies of A available and only one Q*, there are at most two such bundles, and if there are two they use all 3 copies. At least a+1 of the a+3 bundles with an R-chore therefore contain a P-chore, hence exactly a+1 of them, one P-chore each, and the other two use exactly 3 copies of A. So the R-free bundles contain exactly 2a−2 copies of A, two each, and no P-chore, contradicting X2 (f = a−1 ≥ 2).

All nine cases are contradictory, so I(n) has no EFX allocation. This proves the Theorem for every n ≥ 7. ∎

## 4. Remarks on the proof

- **Where a ≥ 3 is used.** In (X0, Y1) and (X0, Y2)(i) (a+2 > 4), in (X0, Y2)(i) (a second X-bundle {B} exists), in (X0, Y2)(ii) (a+2 ≥ 5, a+3 ≥ 6), in (X1, Y2) (a ≥ 2), in (X2, Y1) and (X2, Y2). For a = 2 the same formulas (n = 5 and n = 6) do have EFX allocations (reported by the programs of Section 5), so the restriction is not an artefact.
- **Copies of the kind with n−1 copies.** The menus of Lemma 4 list, for holders of each type, the bundles with no A, with one A and with two or more A's (k = 0, 1, 2, ≥ 3). Cases (X1, Y2) and (X2, Y2) count the bundles with 0, 1 and ≥ 2 copies of A explicitly, for both types of holder.
- **Why two families.** The four kinds of the odd family do not give n = 8. For example with groups (3, 5), copies D 1, B 3, Q 6, A 7 and costs X: (3, 2, 21, 10), Y: (23, 30, 3, 19), the allocation "X-agents take {D}, {B}, {B, B}; Y-agents take three bundles {A, Q, Q} and two bundles {A, A}" is EFX (checked in Section 5). In the even family one pair of Q's is replaced by the single chore Q* of Y-cost 6, which removes this allocation, and with y(B) = γ+8 the same nine cases go through for every a ≥ 3.
- **Tightness of the costs, and a consistency check of the case analysis.** Lowering y(B) by 1 in the n = 8 instance creates exactly one EFX allocation (up to symmetry): X-agents {A, A}, {A, A}, {A, A}; Y-agents {D, Q}, {B, Q}, {B, Q}, {B, Q}, {A, Q, Q*}. This is the configuration of case (X1, Y2), even family, e = a, third sub-case, which is closed by the inequality γ+8 > γ+7. Raising x(Q) by 1 in the n = 7 instance creates exactly one EFX allocation: X-agents {D, A, A}, {B, A, A}, {B, B, A, A}; Y-agents {Q}, {Q}, {Q}, {Q, Q}. This is the configuration of case (X2, Y0), closed by ρx({A, A, B, B}) = 2α+2 > L. Both are printed by the programs of Section 5, with the case each falls in ([`level-report-output.md`](level-report-output.md)). So the inequalities used are not slack, and where one is broken the allocation that appears is the one the corresponding case rules out.

## 5. Exhaustive enumeration for n = 7, ..., 12, with controls

Files. Each code file is a page of this folder holding the file in one fenced block:

- [`src/family.py.md`](src/family.py.md): the instances as formulas (function `instance(n)`); [`family-output.md`](family-output.md) lists them for n = 7, ..., 12.
- [`src/efx_dfs.cpp.md`](src/efx_dfs.cpp.md): decider 1. Depth-first search over the agents; a bundle is a vector of counts per kind; agents of the same type receive bundles in non-decreasing order; a bundle is accepted only if EFX holds between it and every bundle already chosen; the last agent takes what is left. It visits every allocation up to permuting agents of the same type and chores of the same kind.
- [`src/decider_dp.py.md`](src/decider_dp.py.md): decider 2, a different algorithm. For every pair of thresholds (m_X, m_Y) it forms the sets of bundles S_X = {v : x(v) ≥ m_X, y(v) ≥ m_Y, ρx(v) ≤ m_X} and S_Y likewise, and decides by a reachable-set dynamic programme whether a bundles of S_X and b bundles of S_Y add up to the whole chore set. An EFX allocation exists if and only if this succeeds for some pair (Lemma 1 and its converse). Witnesses are re-checked against the literal definition.
- [`src/naive.cpp.md`](src/naive.cpp.md): decider 3, for tiny instances only: every assignment of individual chores to individual agents, tested with the literal definition. It is used to test deciders 1 and 2.
- [`src/verify.py.md`](src/verify.py.md): runs everything below; [`verify-output.md`](verify-output.md) is its complete output.
- [`src/proof_audit.py.md`](src/proof_audit.py.md): tests Lemmas 2, 3, 4 and the bundle lists of case (X0, Y2) literally on every sub-multiset of the chores of I(n); [`proof-audit-output.md`](proof-audit-output.md) is its output (n = 7, ..., 26: all statements hold on 116,290 bundles). It checks the menus the nine cases start from, not the counting arguments.
- [`src/extra_large_n.py.md`](src/extra_large_n.py.md): decider 2 alone for n = 13, ..., 32; output in [`extra-large-n-output.md`](extra-large-n-output.md).
- [`src/level_report.py.md`](src/level_report.py.md): decider 2 restricted to each of the nine cases of Section 3 in turn, for n = 7, ..., 12 (no EFX allocation in any case), and the case of every EFX allocation of the two perturbed instances of Section 4; output in [`level-report-output.md`](level-report-output.md).

To re-run from the pages: copy each fenced block into a file with the page's name minus `.md`, then

`g++ -O2 -o efx_dfs efx_dfs.cpp && g++ -O2 -o naive naive.cpp && python3 verify.py 12`

(about half a minute; the last line of the output is `ALL CHECKS PASSED`). The `rerun_command` in this page's header does the copying and runs the same command from the store root.

**Tests of the deciders on known answers.** The He–Tao instance with 4 agents and 13 chores (arXiv:2606.08872, Section 3): all three deciders report no EFX allocation (decider 3 over all 4^13 = 67,108,864 assignments). The same instance minus one chore, and 300 random tiny instances: all three agree (an EFX allocation exists in each). The two seven-agent, fifteen-chore instances already known to have no EFX allocation (the second, with kinds (2; 2; 18), (2; 3; 14), (5; 23; 2), (6; 11; 11), is not in the families): deciders 1 and 2 report none. Two perturbed family instances (Section 4): deciders 1 and 2 both find an EFX allocation, so they do not simply answer "none".

**The families.** "none" means the exhaustive search found no EFX allocation.

| n | X-agents | Y-agents | chores | decider 1 | decider 2 |
|---|---|---|---|---|---|
| 7 | 3 | 4 | 15 | none | none |
| 8 | 3 | 5 | 17 | none | none |
| 9 | 4 | 5 | 19 | none | none |
| 10 | 4 | 6 | 21 | none | none |
| 11 | 5 | 6 | 23 | none | none |
| 12 | 5 | 7 | 25 | none | none |

The corresponding lines of the output, verbatim (kinds as name x copies, with the cost for X and for Y; `nodes` is the number of search nodes of decider 1):

```text
ok   n=7 agents X:3 Y:4 chores=15 [Dx1(X:3,Y:20), Bx3(X:2,Y:27), Qx5(X:21,Y:3), Ax6(X:10,Y:16)] dfs: NO EFX (nodes=6929), dp: NO EFX
ok   n=8 agents X:3 Y:5 chores=17 [Dx1(X:3,Y:26), Bx3(X:2,Y:30), Qx5(X:21,Y:3), Qstarx1(X:21,Y:6), Ax7(X:10,Y:22)] dfs: NO EFX (nodes=32971), dp: NO EFX
ok   n=9 agents X:4 Y:5 chores=19 [Dx1(X:3,Y:23), Bx4(X:2,Y:30), Qx6(X:25,Y:3), Ax8(X:12,Y:19)] dfs: NO EFX (nodes=23033), dp: NO EFX
ok   n=10 agents X:4 Y:6 chores=21 [Dx1(X:3,Y:29), Bx4(X:2,Y:33), Qx6(X:25,Y:3), Qstarx1(X:25,Y:6), Ax9(X:12,Y:25)] dfs: NO EFX (nodes=103867), dp: NO EFX
ok   n=11 agents X:5 Y:6 chores=23 [Dx1(X:3,Y:26), Bx5(X:2,Y:33), Qx7(X:29,Y:3), Ax10(X:14,Y:22)] dfs: NO EFX (nodes=63119), dp: NO EFX
ok   n=12 agents X:5 Y:7 chores=25 [Dx1(X:3,Y:32), Bx5(X:2,Y:36), Qx7(X:29,Y:3), Qstarx1(X:29,Y:6), Ax11(X:14,Y:28)] dfs: NO EFX (nodes=275926), dp: NO EFX
```

**Controls.** For each n from 7 to 12 and each kind, the instance with one copy of that kind removed (2n chores) has an EFX allocation according to both deciders, and the witness printed in [`verify-output.md`](verify-output.md) passes the literal definition (27 controls). The 27 output lines, verbatim; each ends with the witness allocation (`Qx3` means three copies of Q):

```text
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
```

**Beyond n = 12.** Decider 2 alone also reports no EFX allocation of I(n) for every n from 13 to 32 ([`extra-large-n-output.md`](extra-large-n-output.md)). This is not needed for the proof.

## 6. What is and is not claimed

- Proved here: for every n ≥ 7, I(n) has n agents, 2n+1 chores, positive costs and no EFX allocation.
- Not addressed: n ≤ 6 (for n = 3 the answer is known to be different: EFX exists up to 8 chores).
- Status of the question: Zhang (arXiv:2609.10585, final discussion) states that the known counterexamples do not settle m = 2n+1 for larger n. One web search on 2026-12-14 found no later source; a full literature search was not done, so priority is unknown.
