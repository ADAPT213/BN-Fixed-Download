# The Sealed-Improvement Condition

## A criterion for claims of autonomous self-improvement in automated program repair

**Brian A. Nichols**
Draft, December 21, 2026

---

## 1. The problem

Claims that a software system has improved its own capability are
cheap to make and hard to check, because the claimant typically
controls all three instruments of the demonstration: the criteria
by which success is judged, the material on which the system is
judged, and the accounting by which outcomes are reported. A claim
produced under those conditions cannot be distinguished, from
outside, from a claim manufactured by adjusting any of the three.
The published record of automated program repair contains the
canonical example: of 55 repairs reported for one widely cited
system, independent re-examination found 2 correct (Qi et al.,
2015). The repairs had not been fabricated; the accounting had
never required them to be counted against held-out evidence.

This note states a condition — a set of requirements, fixed in
advance — under which a claim of autonomous self-improvement is
established. The condition judges the demonstration, not the
system's architecture, size, or method. Any system may be
evaluated against it. A claim that does not satisfy the condition
may still be true; it is not established.

## 2. Definitions

A **proposer** is any component that generates candidate changes,
including changes to the system itself. A **judge** is the
procedure that accepts or rejects a candidate. **Criteria** are
the acceptance rule, stated completely enough that a third party
could apply them. **Material** is the set of cases on which
capability is measured. A case outcome is **verified** if the
accepted candidate passes checks the proposer could not see;
**wrong-but-green** if an accepted candidate passes the visible
checks and fails the unseen ones; **not repaired** if no candidate
is accepted; **refused** if the system declines to decide.

## 3. The Condition

A claim that a system has autonomously improved its own
capability is established only if all six clauses hold for the
demonstration offered in its support.

**C1 — Criteria fixed in advance.** The criteria are recorded,
in a form whose integrity can be checked (e.g., a registered,
hashed document), before the measurement material is selected.
The system under evaluation has no write path to them. Changing
the criteria, or changing both the system's behavior and the
criteria judging it in the same step, terminates the claim; a
new claim begins under the new criteria.

**C2 — Separation of proposal and judgment.** The proposer has
no write access to the criteria, to the unseen checks, or to the
adoption decision. Adoption occurs only through the judge
applying the fixed criteria. No component may grade its own
proposal.

**C3 — Disjoint material.** The measurement material is disjoint
from all material available to the system's learning, mining, or
tuning processes, and the disjointness is verified by an explicit
check, not assumed. Material previously measured is spent and is
recorded as spent; material merely unselected is not thereby
fresh.

**C4 — Complete accounting.** Every measured case is reported in
exactly one outcome class — verified, wrong-but-green, not
repaired, refused — and the wrong-but-green and refusal counts
appear in the primary statement of the result, not in an
appendix. A result reported without its wrong-but-green count
does not satisfy the condition regardless of its verified count.

**C5 — Caused gain, under matched control.** A self-improvement
claim requires the pre-change system as a control arm, run on
the same material under the same criteria. The post-change system
must exceed the control by at least the margin fixed in the
criteria, with zero wrong-but-green, and must show no regressions
on the regression battery applied to both arms. A gain measured
without its control is a companion observation, not a cause.

**C6 — Identity of the judged artifact.** The system measured is
the system claimed. Components material to the claim are
hash-identical before and after the demonstration, except for
changes adopted through the sealed channel of C2 during the
demonstration itself. Experimental copies are distinguished from
the production artifact, and results obtained on a copy are
reported as a copy's results.

## 4. Reporting standard

A report invoking this condition states, in its primary text:
the registration of the criteria (date and integrity value) and
evidence it precedes material selection; the size and provenance
of the material and the method of the disjointness check; the
four outcome counts of C4; the control arm's counts beside the
treatment arm's; and the battery comparison of C5. Absence of any
element is reported as the corresponding clause unestablished,
not omitted.

## 5. What the condition sorts

The condition is stated generally because its function is to
sort claims, including earlier ones. Reported repair counts
published without held-out grading fail C4. Benchmark results on
material present in a system's training data fail C3.
Self-modifying systems whose acceptance tests are themselves
modifiable by the system fail C1 and C2 jointly. In each case the
condition does not assert the underlying result is false; it
asserts the demonstration does not establish it.

## 6. Status of the demonstrating instance

The condition was abstracted from the operating rules of
BN-Fixed, a deterministic, offline program-repair system whose
acceptance bar (at least 3 verified repairs, at least 2 above
control, zero wrong-but-green, battery identical) is fixed in
registered documents dated December 14 and December 16, 2026,
before the runs they judge. That system instantiates C1–C6 as
mechanisms: sealed criteria with no write path from the repair
core, registered material with spent accounting, complete outcome
accounting in its harnesses, matched control arms, and
hash-verified artifact identity.

Its record under its own criteria, as of this draft: 2 verified
repairs in 48 completed fresh attempts, with 3 wrong-but-green,
all counted in the primary record. A single verified repair
under C1–C4 was demonstrated on December 16, 2026 (held-out
agreement 8 of 8, zero wrong-but-green). Joint satisfaction of
all six clauses — in particular the caused gain of C5 — is the
subject of a two-phase qualification prepared but not yet run on
conforming material. Independent replication is not established.
The condition is therefore offered as satisfiable in principle
and instantiated in mechanism; it is not yet offered as
satisfied in full by any system known to the author.

---

*Registration note: this statement fixes a criterion in advance
of the demonstrations it will judge. It is not edited to fit an
outcome. Corrections are dated addenda, appended, never rewrites.*
