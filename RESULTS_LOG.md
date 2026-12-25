# BN-Fixed — Results Log

Complete accounting, per clause C4 of [THE_CONDITION.md](THE_CONDITION.md):
every measured case appears in exactly one outcome class —
**verified · wrong-but-green · not repaired · refused** — and the
wrong-but-green count appears in the primary statement of every
result. Entries are dated and appended. Earlier entries are never
rewritten; corrections are new entries.

---

## 2026-12-25 — QuixBugs campaign, Python track (genesis2)

Engine sha256 `edd0cfb271d8bcce5ba57faa287fc1bc431ffc677cae991795925fa963a930f9`.
Benchmark jkoppel/QuixBugs @ `4257f44b`, protocol fixed in advance.

- Verified (CORRECT): 16 — bitcount, breadth_first_search,
  depth_first_search, detect_cycle, find_first_in_sorted,
  find_in_sorted, flatten, gcd, get_factors, hanoi,
  minimum_spanning_tree, next_permutation, pascal, quicksort,
  sieve, wrap.
- Patched but not verified correct: 2 as stored — bucketsort
  (held-out judged 10 < 15 on its record: NOT_SCORED, a harness
  mislabel, recorded as such) and rpn_eval (genuine overfit:
  **wrong-but-green, 1**).
- Not repaired: 22 — GENERATION 12, SEARCH 9, RESOURCE 1 (knapsack).
- Refused as a class is not used by this lane; unrepaired programs
  are recorded NOT_REPAIRED with their failure class.

## 2026-12-25 — Derived operator, controlled ablation (genesis3)

Engine sha256 `68ed7f156dfd1b6db4dab93b6d6b1c29460677e04541ee1ff86dbe7fde77a252`.
Program: is_valid_parenthesization (campaign outcome: not repaired).

- Control arm (BN_DERIVE_OFF=1): not repaired.
- Treatment arm: verified — PATCHED, CORRECT, held-out 21 judged,
  0 mismatches, wrong-but-green 0. Operator derived by the system:
  return guard `depth == 0` at the final return site.
- Reproduced: VM and phone.

## 2026-12-25 — Generalization sweep (genesis3)

The 11 remaining GENERATION misses, derived stage armed.

- Verified: 0. Wrong-but-green: 0. Not repaired: 11
  (kheapsort, longest_common_subsequence, mergesort [RESOURCE],
  next_palindrome, possible_change, powerset, shortest_paths,
  shunting_yard, sqrt, subsequences, to_base).

## 2026-12-25 — Miner v2 (genesis4) and repeat sweep

Engine sha256 `7893b2561bcfbf698fa259c8d67fc7907a02505aaec35735148752a25f9e6bc8`.

- Ablation on is_valid_parenthesization reproduced: control not
  repaired; treatment verified, wrong-but-green 0 (VM and phone).
- Sweep of the same 11: verified 0, wrong-but-green 0,
  not repaired 11. The widened miner changed no outcome.

## 2026-12-25 — Full-40 rerun (genesis4)

IN PROGRESS at the time of this entry. Tally appended on completion.
