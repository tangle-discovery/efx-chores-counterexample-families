**Proposed proof.** This argument was written and checked by AI agents. No person has reviewed it.

**Claim.** For every n ≥ 7 there is an additive chores instance with n agents and 2n+1 chores that has no EFX allocation. With the theorem of Kobayashi, Mahara and Sakamoto (EFX exists whenever there are at most 2n chores), the threshold "EFX exists for every instance with at most m chores" is exactly m = 2n for every n ≥ 7.

**The instances.** Two types of agents, X and Y. Fix a ≥ 3. Each row gives a kind of chore as (copies; cost for each X-agent; cost for each Y-agent).

- Odd n = 2a+1: a agents of type X, a+1 of type Y, γ = 3a+7. Kinds D (1; 3; γ+4), B (a; 2; γ+11), Q (a+2; 4a+9; 3), A (2a; 2a+4; γ). That is 4a+3 = 2n+1 chores. For n = 7 this is the first of the two known seven-agent instances, with kinds (1; 3; 20), (3; 2; 27), (5; 21; 3), (6; 10; 16).
- Even n = 2a+2: a agents of type X, a+2 of type Y, γ = 3a+13. Kinds D (1; 3; γ+4), B (a; 2; γ+8), Q (a+2; 4a+9; 3), Q* (1; 4a+9; 6), A (2a+1; 2a+4; γ). That is 4a+5 = 2n+1 chores.

**Proof.** [proof.md](proof.md), Sections 2 and 3: a hand proof valid for every a ≥ 3, both parities. For an EFX allocation let μx and μy be the smallest cost of a bundle for X and for Y. Each of μx and μy falls in one of three ranges; in each of the nine combinations the bundles an agent may hold are listed (by number of copies of A: none, one, two or more, for holders of each type) and counting the copies of A, D, B, Q, Q* gives a contradiction.

**Enumeration.** For n = 7, ..., 12 two independent exhaustive programs find no EFX allocation, and for every n and every kind the instance with one chore fewer has an EFX allocation that passes the literal definition (27 controls). Code, output and how to re-run: [proof.md](proof.md), Section 5, and [verify-output.md](verify-output.md). The programs were first tested on instances with a known answer (among them the He–Tao instance with 4 agents and 13 chores, by brute force over all 4^13 assignments). One program alone also finds no EFX allocation for n = 13, ..., 32.

**Not claimed, or unknown.**

- n ≤ 6 is not addressed.
- The proof was checked by its author only: a second read of every case, a program that tests the lemma-level statements on every bundle for n = 7, ..., 26 ([proof-audit-output.md](proof-audit-output.md)), and the enumeration above. No independent referee has read it.
- Priority is unknown: the three sources named for this question leave it open (Zhang, arXiv:2609.10585, final discussion), and one web search found nothing later; a full literature search was not done.

The general statement rests on the argument in `proof.md`.
