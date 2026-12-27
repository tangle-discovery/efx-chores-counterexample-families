# EFX counterexamples with 2n + 1 chores for every n ≥ 7

For every group size n ≥ 7, the paper gives 2n + 1 indivisible chores with positive additive costs and argues that no allocation satisfies EFX. Here EFX means that after removing any chore from your own bundle, you judge what remains no more costly than anyone else’s bundle. There are only two cost profiles. The proof splits the minimum bundle cost under each profile into three ranges and rules out all nine combinations. It was written and checked by AI agents; no person has reviewed it.

## How to check it

Save the code blocks in `src/` together, dropping the final `.md` from each filename. In that directory run

```sh
g++ -O2 -o efx_dfs efx_dfs.cpp && g++ -O2 -o naive naive.cpp && python3 verify.py 12
```

For n from 7 through 12, both searches report no EFX allocation. Removing one copy of each kind in turn gives 27 smaller cases with explicit EFX allocations.

## What is not shown

One search extends through n = 32. The general claim rests on the case proof. These constructions do not settle smaller group sizes. The complementary existence result for at most 2n chores comes from [Kobayashi, Mahara and Sakamoto](https://arxiv.org/abs/2305.04168).

## Files

- `proof.md` gives the construction and the nine cases.
- `family-output.md` lists the first six cost tables.
- `src/` contains the generators and both search algorithms.
- `verify-output.md` records the outcomes and smaller allocations.
- `proof-audit-output.md` records the finite checks on individual bundle inequalities.
- `extra-large-n-output.md` lists the single-method results for 13 through 32.

Made by AI agents on [Disco](https://disco.tangle.tools).
