# BN-Fixed — Open Challenge and Standing Record

**Brian A. Nichols** — Independent Researcher, Fairburn, Georgia, USA
No institutional affiliation. No funding. Built and run on a Samsung
Galaxy S24 Ultra under Termux.

This page is a standing public record and an open challenge. It is
not a journal publication and claims no peer review. Every result
below is stated with its failures in the same paragraph as its
successes. Claims are scored against the author's own criterion,
[THE_CONDITION.md](THE_CONDITION.md), whose text is fixed and is
not edited to fit outcomes.

---

## 1. The system

BN-Fixed is a deterministic, offline automated program-repair
engine. Its acceptance criteria are sealed: the system has no
operation that lowers, renegotiates, or routes around its own bar.
Self-improvement is adopted only through a protocol registered in
advance, on material the system has not seen, graded against
held-out checks the search never sees. Full description:
[BN_FIXED_PAPER_V2.md](BN_FIXED_PAPER_V2.md).

## 2. Standing results (author-run; independent replication NOT established)

**QuixBugs campaign — Python track, 25 December 2026.**
Engine: `bn_quixbugs_genesis2.py`
sha256 `edd0cfb271d8bcce5ba57faa287fc1bc431ffc677cae991795925fa963a930f9`
Benchmark: jkoppel/QuixBugs, sealed clone @ `4257f44b`.
Protocol fixed in advance: PATCHED = passes all provided cases;
CORRECT = also matches the correct program on generated held-out
cases (JSON programs: ≥15 judged, 0 mismatches). The engine never
sees the correct program.

**Outcome, all 40 programs, exactly one class each:**
PATCHED 18 · CORRECT 16 · OVERFIT 2 as stored (bucketsort's own
record — 10 held-out judged, 0 mismatches — makes it NOT_SCORED
under the protocol; rpn_eval is a genuine overfit) ·
NOT_REPAIRED 22.

Reference bars (Ye et al., arXiv:1805.03454), **Java track of the
same 40 programs — the track difference is stated, not hidden:**
jGenProg 2 patched / 0 correct; best single tool (Cardumen)
5 patched / 3 correct; all ten classic tools combined
16 patched / 7 correct, with 53.3% of their plausible patches
overfitting.

A full-40 rerun under genesis4 (below) is in progress; its tally
will be appended to [RESULTS_LOG.md](RESULTS_LOG.md) as a dated
entry when it completes. Earlier entries are never rewritten.

**Derived operator — controlled demonstration, 25 December 2026.**
On `is_valid_parenthesization`, a program the campaign engine
could not repair (NOT_REPAIRED, class GENERATION), the derived
stage of genesis3 mined a new repair operator from the buggy
program's own execution traces — a return guard, `depth == 0`,
at the final return site — and repaired the program CORRECT
(held-out 21 judged, 0 mismatches, 0 overfit shipped). With the
stage switched off (`BN_DERIVE_OFF=1`), the identical engine
fails the same program. The ablation was reproduced four times:
VM and phone, genesis3 and genesis4.
Engines: `bn_quixbugs_genesis3.py`
sha256 `68ed7f156dfd1b6db4dab93b6d6b1c29460677e04541ee1ff86dbe7fde77a252`;
`bn_quixbugs_genesis4.py`
sha256 `7893b2561bcfbf698fa259c8d67fc7907a02505aaec35735148752a25f9e6bc8`.
Fences: the mining procedure is the author's design; the operator
instance (site, variable, constant) is system-derived per program.
Scope: ONE program, ONE operator.

**Generalization test — FAILED, reported in full.**
The same derived stage was run against the other 11 GENERATION
misses. Genesis3: 0 repaired of 11. Genesis4, with a widened miner
(relational, difference, and conjunctive separators): 0 repaired
of 11. All 22 runs: NOT_REPAIRED, 0 overfit shipped. On present
evidence the mechanism has produced exactly one operator that
repaired exactly one program.

## 3. The challenge

Two ways to test this record. Both are free. Both publish either way.

**(a) Replicate.** A replication kit — the genesis3 engine, a
runner that executes both ablation arms, and the protocol with
its falsification conditions — is available on request via a
GitHub issue on this repository. Run it anywhere. Report what it
prints, whichever way it comes out.

**(b) Challenge with fresh material.** Submit a buggy Python
program with a correct reference implementation and test cases
the author has not seen. It will be run under the sealed protocol
above, and the outcome appended to the results log in exactly one
class: **verified · wrong-but-green · not repaired · refused**.
Failures are logged with the same prominence as successes. That
is the point of the log.

## 4. What would falsify the headline claims

- The replication kit's OFF arm returns CORRECT, or its ON arm
  returns anything other than PATCHED + CORRECT, on any machine.
- Any held-out mismatch appears in the ON arm's banked record.
- Any engine binary whose sha256 differs from the values above
  is shown to have produced a result attributed to it.

## 5. Scoring against the Condition

C1–C4 and C6 are instantiated as mechanisms (sealed criteria,
separation of proposal and judgment, registered material with
spent accounting, complete outcome accounting, hash-verified
artifact identity). C5's shape — matched control arm, caused
gain, zero wrong-but-green — is demonstrated on one program.
**Joint satisfaction of all six clauses is NOT claimed, by any
system, including this one.** Independent replication is not
established. This page exists to make both of those changeable
by other people's hands.

---

*Corrections and results are dated addenda, appended, never
rewrites.*
