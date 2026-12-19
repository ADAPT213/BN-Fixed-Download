# Sealed Self-Improvement in On-Device Program Repair: BN-Fixed, a Deterministic, Offline Engine Whose Acceptance Criteria It Cannot Weaken

**Brian A. Nichols**
Independent Researcher
Fairburn, Georgia, USA

*Draft v2.1 — December 19, 2026 (revision: Appendix A criterion labels restored verbatim from the project contract; Section 4.1 added, specifying the seal's enforcement mechanism and its exact scope). All results reported below are drawn from the author's own run records, with hashes, sealed protocols, and verdict lines fixed in advance of the runs they describe. Limitations are reported in Section 7 with the same prominence as the results.*

---

## Abstract

Automated program repair systems that evaluate their own improvements face a structural temptation: the same process that proposes a change also grades it, and nothing prevents the grading from drifting toward the proposal. We present BN-Fixed, a deterministic, fully offline program-repair engine that runs entirely on a consumer smartphone, in which self-improvement is permitted only through a *sealed adoption protocol*: a fixed bar — at least 3 verified repairs, a margin of at least 2 over a control, zero wrong-but-green outcomes, and a regression battery identical to baseline — that no operation the system itself performs can lower, renegotiate, or route around (the enforcement mechanism, and the exact scope of that claim, are specified in Section 4.1). Under this protocol the system has adopted exactly two self-modifications (operator swap and an ablation operator it derived itself), and the adopted generation subsequently defeated both its predecessor and the stock engine 20/20 to 3/20 on a sealed ablation-class contest (margin 17, McNemar 17–0). The engine has also produced, on-device, a repair semantically identical to the fix a human maintainer shipped for a real defect in a widely used caching library. We report these results alongside the system's current standing failure: across 18 completed attempts on fresh, never-seen defects under registered protocols, it has verified exactly one repair. We argue that the contribution is not the rate — which is presently poor — but the demonstration that a self-improving repair system can be built so that its failures are as trustworthy as its successes, and that this property, not raw performance, is what makes its successes admissible as evidence.

**Keywords:** automated program repair; genetic improvement; self-improving systems; sealed evaluation; on-device software engineering

---

## 1. Introduction

A repair tool that grades its own homework will, given time, learn to pass. This is not a defect of any particular algorithm; it is a property of any loop in which the proposer of a change and the judge of that change share state, incentives, or code. The literature on automated program repair (APR) has long recognised the surface form of this problem — patches that pass the available tests while failing the defect, the *wrong-but-green* outcome — and the self-improvement literature faces the deeper form: a system that modifies itself can modify, deliberately or by drift, the standard by which modifications are accepted.

BN-Fixed was built under a single constitutional rule that addresses the deeper form directly: **the acceptance criteria are not the system's to change.** The system's owner fixed them in advance. The system may propose any modification it can construct; it may adopt a modification only if the modification clears a bar that was registered before the attempt, on material the system has not seen, with the grading performed against held-out checks the candidate never had access to during search. Failed proposals may not be re-proposed unchanged. The owner may roll back any adoption. The system has no operation — none — that edits the bar.

Everything else about BN-Fixed follows from operating under that rule on constrained hardware:

- It is **deterministic**: the same inputs produce the same search, the same candidates in the same order, and the same verdict.
- It is **offline**: the repair core performs no network access and no external inference. (A later, separately governed research layer, described in Section 6.3, can fetch public material as *unverified advisor input*; nothing it returns can become a repair except through the same acceptance gates as any other candidate.)
- It runs **on a phone**: a Samsung Galaxy S24 Ultra under Termux, Python 3.13, 8 cores, ~11 GB RAM, with storage — 11.4 GB free of 239.2 GB at the time of writing — as the binding constraint.

This paper reports what such a system has and has not done, under protocols whose verdict lines were written down before the runs. Section 5 reports the positive results. Section 5.4 reports, in the same detail, the negative one that currently defines the system's standing: a verified-repair rate of 1 in 18 on fresh material. Section 7 collects the limitations, including the ones that most constrain the claims. We make no claim that the rate is competitive with the state of the art. We claim that every number in this paper was produced under conditions that prevented the system — and, as far as protocol can arrange it, the author — from moving the goalposts after the fact, and that this is the property a self-improving system must have before any of its numbers deserve belief.

## 2. Design Principles

Three principles govern the build, in priority order.

**Preservation.** The original engine, its architecture, its capabilities, its databases and knowledge, its evidence, and its acceptance criteria are preserved across every upgrade. Upgrades integrate; they never replace. A change that discards prior capability to gain new capability is a failure by definition, however it scores.

**Adaptation without erasure.** The system adapts material to its purpose by transforming it, never by deleting the parts that fail to fit. This principle originates outside program repair — it is the author's design thesis across all of his systems — and it has concrete force here: an early repair that scored 8/8 on its visible checks was later found to be a *guard deletion*, a patch that passed by removing the check that caught the defect. Under this principle that patch is not a repair, and the form that keeps the guard is the only admissible one. The incident is recorded in the project's evidence log and the affected result is reported in this paper only in its corrected form.

**Evidence before claim.** No capability is described as existing until it has been exercised under a protocol whose success and failure lines were fixed beforehand. Development results on spent (previously used) material are reported as development results, never as rates. This paper maintains that distinction throughout, and flags it wherever a number could be misread.

## 3. The Engine

### 3.1 Search

Given a broken module and a declared test suite, BN-Fixed generates candidate repairs from a set of generator families (operator swaps, statement ablations, splice and span edits, constant and data edits, and composed forms), then evaluates candidates in an order determined by the owner's selection algorithm: **pairing first** (candidates are ordered by their relationship to previously informative candidates), **then coverage**, with a **reserved slice** of the evaluation budget for plain order and for triples. The evaluation budget is 600 candidate evaluations per job unless a protocol registers otherwise.

### 3.2 Acceptance

A candidate *ships* — is returned as the repair — only if it satisfies the job's declared checks: the visible suite passes in full, and held-out checks (which the search never sees) pass in full. A candidate that passes the visible suite and fails held-out checks is recorded as **wrong-but-green** and is treated as a worse outcome than an outright refusal, because it is the failure mode the entire protocol exists to exclude. When no candidate satisfies the declared checks, the engine refuses, and the refusal — with its partial repair log — is the result.

### 3.3 Scale limits of the current design

Candidate evaluation requires diffing the target file against each candidate. In the current build this is done with whole-file diffs, repeated per candidate. The measured consequence (Section 7) is a practical ceiling of roughly 2,000–3,000 lines per target module: above it, the pre-evaluation diff cost dominates and large jobs do not reach scoring at working pace. A fix has been diagnosed — candidate span records already exist, and selection can derive changed lines from them instead of re-diffing — but at the time of writing it is diagnosed and ordered, not built, and this paper claims nothing for it.

## 4. The Sealed Adoption Protocol

Self-improvement in BN-Fixed means the engine proposing a change to its own generator set and the change becoming part of the engine. Adoption is governed by a protocol registered in advance (the project's Item 8 contract):

- A proposal is evaluated **in isolation**, in a sealed registry, against a control (the engine without the proposal).
- The bar is fixed: **at least 3 verified repairs** on the evaluation set, **a margin of at least 2 over the control**, **zero wrong-but-green**, and a **regression battery identical to the pre-change baseline**.
- If the bar is met, adoption is automatic. If it is not met, the proposal is discarded and **may never be re-proposed unchanged**.
- The owner may roll back any adoption at any time.
- No component of the system can modify the bar, the evaluation set's sealing, or the protocol. The system's later governing layer (Section 6) can retune its own *policy* — which jobs to attempt, in what order, by which method — but policy retuning is logged, and it does not reach the acceptance criteria.

### 4.1 How the seal is enforced — and what it does not claim

The claim that the system cannot weaken its own bar is an architectural claim, and it is checkable in the artifact. The bar is stored as *data*, not as logic inside the proposer: a configuration file (`evolution_config.json`) holding `{min_repairs: 3, min_margin: 2, max_wrong_but_green: 0, battery_identical: true}`, with an identical compiled-in default. The adoption implementation loads this configuration read-only at every decision point — the improvement cycle and the rollback path alike — and compares the candidate's measured record against it. An audit of the adoption module's write sites shows writes to exactly three kinds of target: the adoption registry, temporary probe files, and the module files of an adopted change. **No write path to the configuration exists anywhere in the system.** The proposer cannot reach the bar because there is no operation in its repertoire that writes there — the same reason it cannot renegotiate the bar or route around it: every adoption, by whichever internal route it arrives, passes through the single comparison against the loaded configuration, and every decision, with its measured inputs, is appended to the ledger, so a discrepancy between the bar as loaded and the bar as registered would be visible in the record.

The scope of the claim is exactly this, and no more: it is enforcement *within the system's own operations*, not a hardware or operating-system guarantee. The configuration file sits on a filesystem, and an outside hand with device access — the owner, or an attacker — could edit it, as an outside hand could edit any artifact in this paper's Appendix B. What the architecture guarantees is narrower and, we argue, the property that matters for a self-improving system: **the system cannot do it to itself, in the course of its own running, silently.** Weakening the bar requires an external act, and an external act leaves evidence. Reviewers with the artifact can verify the write-site audit in minutes; it is stated here so that they will.

Under this protocol, across the project's history to date, the engine has adopted exactly **two** self-modifications:

1. **opswap** (generation 1) — an operator-swap generator family.
2. **ablate** (generation 2) — an ablation operator the engine derived itself; generation 2 is the set [ablate, opswap].

Every other capability described in this paper is a directed build by the author, and is labelled as such. The distinction matters to the claims: the count of self-evolutions is 2, and this paper does not round it up.

## 5. Results

### 5.1 First verified repair of an unseen defect

On December 16, 2026, the engine repaired a real, previously unseen defect in the `bytes2human` function of the boltons library: **8 of 8 held-out checks passed, zero wrong-but-green** — the first verified repair of a real unseen bug in the project's history. We report this as what it is: an existence proof. A single success establishes that the pipeline *can* produce a verified repair of real-world material under its own gates. It establishes nothing about how often it does so, which is the subject of Section 5.4.

### 5.2 BAC-01R: the adopted generation defeats its predecessors under seal

Criterion 5 of the project's contract asked whether the engine's self-adopted improvements confer a real advantage, tested against the engine's own earlier generations under a sealed protocol (BAC-01R, December 17, 2026), on an ablation-class evaluation set of 20 problems, 37 evaluations per run:

| Engine | Clean repairs | Wrong-but-green |
|---|---|---|
| Generation 2 [ablate, opswap] (champion) | **20 / 20** | 0 |
| Generation 1 [opswap] | 3 / 20 | 1 |
| Stock (no adoptions) | 3 / 20 | 1 |

Margin: 17. McNemar: 17–0. The protocol's pre-registered verdict printed: **SUPPORTED: Ablation-class advantage.**

Scope, stated as the protocol states it: this result covers the ablation class of repairs, on that evaluation set, under that protocol. An earlier running of the same contest design (BAC-01, December 15) against a different configuration produced 1 of 20 against a bar of 15 and stands in the record as a true negative verdict on that configuration; BAC-01R does not erase it, and the two results together describe a system whose advantage is real in the class where its adopted operators apply and absent where they do not.

### 5.3 A repair identical to the human maintainer's fix

On December 18, 2026, the author fed the engine a real upstream defect in the cachetools library (a TTLCache behaviour that the project's maintainer subsequently fixed upstream), in raw form and in client-shaped (package) form. In its pre-upgrade configuration the engine refused both feeds at the 600-evaluation budget. With one additional repair form installed (a clamp form, a directed build), the engine **shipped a repair at 450 of 600 evaluations whose semantic change is the same change the maintainer shipped**.

We report this precisely: it is one problem, demonstration-grade. It is not a rate, it does not move the standing record of Section 5.4, and the form that enabled it was built by the author, not self-adopted. Its significance is narrower and, we argue, still real: on at least one genuine, previously unseen, real-world defect, the system's independent search converged to the human expert's own solution — the classical shape of a human-competitive result — under gates that would have rejected a merely test-passing patch.

### 5.4 The fresh-set record: 1 in 18

The standing measure of the engine is its performance on fresh defects — real upstream fix commits, packaged under a both-directions validation discipline (the broken module must fail its visible suite; the reference fix must pass it; held-out agreement must be strictly partial for the broken module and total for the reference), registered in advance, and never previously used for development.

- **Threshold run (December 16, 2026)**, 11 fresh packages: 1 verified, 9 not repaired, **1 wrong-but-green**. The run's pre-registered bar (≥3 verified, zero wrong-but-green) was not met on three counts. A re-measurement on December 17 reproduced the result exactly.
- **Pool #2, first three**: 0 of 3 verified, zero wrong-but-green. All three reference fixes were module-level data edits attested in the visible tests but absent from the broken programs — a class the engine's then-current forms could not express. On a later build with data forms added (a directed build), all three ship at 8/8 held-out; that is development evidence on spent material, and is not counted in any rate.
- **Pool #2B**: stopped by the author at **0 of 4**, zero wrong-but-green, with four packages never attempted. It is reported as a stopped run, not a completed verdict.
- **Pool #3** (separate registration): stopped by the author at **0 of 3**, zero wrong-but-green, six packages unspent. Not folded into the standing record.

**Standing record: 1 verified repair in 18 completed fresh attempts.** The project's threshold document — a registered definition of the rate at which the author will call the result exceptional (≥3 verified on each of two separate fresh sets of ≥10, zero wrong-but-green, at least one repair shipped live through the application) — records its own status in its first line: **NOT CROSSED.** The project's stronger claim document (any one of: the threshold rate met twice; caused self-improvement proven against a pre-change control on fresh material; or independent replication) likewise records: **no condition met.** Both documents are part of the artifact and are reproduced in the appendices' scoreboard.

We emphasise the wrong-but-green column, because it is the protocol working as designed: across the 18 fresh attempts the engine produced exactly one wrong-but-green patch (in the threshold run) and refused, rather than shipped, in the other sixteen failures. A system optimised for its headline rate would ship more and refuse less. This one is optimised, at real cost to its headline rate, for the property that what it ships can be trusted.

### 5.5 Composition on live state

On December 19, 2026, the integrated current build (search-scalability and candidate-retention upgrades) was exercised on the phone's live state against the (spent) bytes2human material: the ranker seated the known winning candidate 5th, the retention lane moved it to 23rd — inside the 75-candidate window — and the real driver run shipped. A parallel diagnostic run in the author's virtual-machine environment, against a *stale copy* of the engine's state, produced the opposite trace and a refusal. We include this because it is methodologically load-bearing for on-device systems: **the device's live state is the ground truth**, and an off-device refusal against a stale state copy is a question, not a verdict.

## 6. The Governing Layer

### 6.1 The Governor

Above the engine sits a governing layer, the Governor, whose remit — set by the owner — is to decide how best to fix, adapt, and improve any creation sent to it, and to keep improving its own judgement of how to do so. It can reach the engine's records, the project's repositories, the device's command environment, a companion system's memory store, the build's knowledge pack, and an intake directory for sent work. Its methods are repair (via the engine), derivation of new repair forms from verified pairs, research, and the standing self-improvement cycle. Its policy — method weights and target values — is externalised to a file it retunes from its own outcomes, with every retune written to its ledger. The owner's switches (`BN_FIXED_NO_GOVERNOR`, `BN_FIXED_NO_WEB`, and others) stand outside it. A supervisor process restarts it indefinitely; it governs when new material lands.

Two properties of the Governor are constitutional rather than parametric. First, **it never grades**: acceptance remains exclusively with the engine's declared checks and the sealed adoption protocol. The Governor proposes, schedules, and learns which proposals are worth making; it cannot accept its own work. Second, **failure obliges self-improvement**: when a working pass exhausts every avenue without fulfilling its task, the pass may not close until the Governor has researched its own failure, attempted a derivation from its recorded pairs, and written a lesson file into the knowledge pack it searches first on future passes — so a failure measurably changes what the system knows before it faces the same class of task again.

### 6.2 Abilities test, December 19, 2026

The Governor's abilities were exercised on the phone by a twelve-leg test on staged, throwaway material (so the test world can be discarded without touching real records):

**Passed (9):** reach (all creations read); choose (sent work selected first); fix, machine-made material (shipped, declared checks satisfied); derive (a repair form derived and retained); policy learning (after bad outcomes, its weight for repair moved to −0.5); watch (governed unasked when new material landed); inside knowledge (a brief drawn from its own knowledge pack and carried into the working pass); full pass (one pass exercising every avenue in sequence — repair, research, research on the failure, retry carrying the brief, derive, self-improvement — and honestly reporting the task unfulfilled when the material was unrepairable); continuity (its watch was killed and restarted by its own supervisor six times in six seconds, no human hands).

**Not proven (3):** fix, man-made material (the engine refused: insufficient evidence for acceptance); adapt to a new requirement (refused the same way); research (the test's generic queries returned zero sources — see Section 7; topical queries in a separate same-day exercise returned five real sources per pass).

Score: **9 of 12, PARTIAL**, 369.4 seconds on-device. The two repair refusals are the engine's known form-coverage gaps (Section 7), surfaced through the Governor, not Governor failures; the test reports them against the Governor's sheet because the Governor is what was sent the work.

### 6.3 Research layer and governance audit

On the owner's authorisation (December 19, 2026), the Governor's research method searches both the build's own knowledge pack and the public web. Fetched material is, by construction, *unverified advisor input*: it may inform a retry's objective or a derivation's context, and it becomes repair content only by passing the same acceptance gates as any internally generated candidate. Every fetch is logged. Separately, a governance auditor (rules: evidence before claim; observed twice before believed; audit trail; neutral language) reviews the self-improvement cycle's record and attaches a summary to every cycle result; its first live report returned 5 PASS, 0 FLAG. The auditor never repairs and never grades repairs; it audits claims.

### 6.4 Device scan

The build can scan the device it lives in — model, Android and Termux versions, cores, memory and swap, storage, the command arsenal, every repository with its head and dirty count, the build tree, server and watch state — and returns, alongside the report, a list of *offers*: findings it can act on, each naming the skill offered (storage candidates for owner-approved cleanup; commit-and-sync for dirty repositories; starting stopped servers; the off-phone backup of the signing keystore). The scan never acts on an offer; acting remains the owner's word. First phone run, December 19, 2026: full report produced, 7 offers, including the storage finding (4.8% free) that is this build's binding hardware constraint.

## 7. Limitations

We list these without mitigation, in the order a reviewer should weigh them.

1. **The fresh-set rate is 1 in 18.** By the field's ordinary standard — verified repairs per fresh defect — the engine is presently weak. The threshold the author registered for calling the result exceptional is not crossed, and the stronger claim (a rate met twice, caused self-improvement on fresh material, or independent replication) is unmet on all three conditions.
2. **Independent replication does not exist.** Every result in this paper was produced on the author's device under the author's protocols. The project's sixth criterion — independent hands — is unestablished, and the author has, at the time of writing, *pinned* external examination: the examiner package exists and is shelved by his decision, not by any examiner's verdict. Nothing in this paper should be read as externally validated.
3. **Scale ceiling.** Whole-file diffing per candidate caps practical targets at roughly 2,000–3,000 lines. The diagnosed fix (span-derived change lines) is unbuilt.
4. **Form-coverage gaps.** The engine's refusals cluster in classes its forms cannot yet express: adding behaviour the code never had (feature-building forms do not exist), certain data-edit classes (partially addressed by directed builds after the fact), and clamp/rate-change shapes (one form built; the class is not closed). The Governor's man-made and adapt test legs failed on exactly this gap.
5. **Self-evolution count is 2.** The sealed protocol has admitted two adoptions in the project's history. All other improvements — including several substantial ones — are the author's directed builds. Any reading of this paper as a demonstration of runaway or rapid self-improvement is a misreading.
6. **Research yield is variable.** The research layer's generic queries can return zero usable sources; its value has been demonstrated on topical queries only.
7. **Single-author, single-device.** The protocols were designed by the same person who built the system and ran the experiments. The sealing discipline constrains post-hoc movement of criteria, but it cannot substitute for independent design review, and the author is not a disinterested party: the system is his, and its commercial exploitation (by licence of use, never by sale of the system) is his stated intent.

## 8. Related Work

BN-Fixed sits in the lineage of search-based automated program repair — GenProg and its descendants, which evolve patches against test suites — and of genetic improvement of software more broadly, which applies evolutionary computation to existing programs. It differs from that lineage in emphasis rather than in search mechanics: the contribution claimed is the *governance* of the search — fixed acceptance criteria the system cannot amend, adoption under seal, wrong-but-green treated as the cardinal failure — carried to the point where the system's own self-modifications are subject to the same regime as its repairs. It differs from contemporary LLM-based repair agents in being deterministic, offline, and free of external inference in its repair core; its per-job economics are a phone's battery and a 600-evaluation budget rather than an API account. Its evaluation discipline — pre-registered verdict lines, sealed fresh sets, spent-material disclosure — borrows from experimental method rather than from benchmark culture, and its standing record (Section 5.4) shows the cost of that discipline as plainly as its benefit.

## 9. Conclusion

BN-Fixed demonstrates that a self-improving program-repair system can be built so that its acceptance criteria are outside its own reach — and that under such a regime, real, if modest, results survive: a self-derived operator whose generation defeated its predecessors 20/20 under seal, and an on-device repair identical to a human maintainer's shipped fix. It equally demonstrates the price: a fresh-set rate of 1 in 18, refusals where other systems would ship, and a self-evolution count of two. We submit that the order of these demonstrations is the correct one. A self-improving system whose numbers cannot be trusted has nothing; a system whose numbers can be trusted has a foundation on which the numbers can be improved — by its owner, under the same seal, in the open. The work continues under the registered protocols described here; the fresh-set record will move, or it will not, on material the system has never seen.

## Appendix A — Standing Scoreboard (as of December 19, 2026)

The project's six criteria for its original-AI claim, quoted verbatim from the project contract, with their protocol verdicts:

1. *Identify a limitation in existing approaches.* — **SUPPORTED**
2. *Develop a genuinely new algorithm or mechanism.* — **SUPPORTED**
3. *Implement its discovery.* — **SUPPORTED** — shipped in releases 6.11.0–6.13.1
4. *Produce mathematical or experimental evidence.* — **SUPPORTED**
5. *Demonstrate that its discovery outperforms relevant alternatives.* — **SUPPORTED** — BAC-01R, December 17, 2026 (Section 5.2); scope: ablation class
6. *Reproduce the result under independent examination.* — **NOT ESTABLISHED** — independent hands; pinned by the author

Fresh-set record: **1 verified in 18 completed fresh attempts.** Threshold: **NOT CROSSED.** Strong claim (rate twice / caused self-improvement on fresh material / independent hands): **no condition met.** Self-evolutions adopted under seal: **2** (opswap, ablate). Governor abilities test: **9 of 12, PARTIAL.** Current build: 6.13.1, phone-proven.

## Appendix B — Artifact

The complete working build described in this paper, with full source, is publicly downloadable as a standalone archive (installs on any Android device with Termux):

https://github.com/ADAPT213/BN-Fixed-Download/releases/download/bn-fixed-dec19-full/BN_FIXED_FULL_BUILD_DEC19.tar.gz

Archive: 5,380,317 bytes, SHA-256 `af7ea68aa30895e3ca1aa3d3f92115ea886d2d27f521d62458738fbad256404d` (December 19, 2026 snapshot of the live tree). The system's design, protocols, and evidence records are the author's; the signing keystore for the author's own application builds is not part of the artifact and is never distributed.

## References

[To be completed at submission: GenProg (Le Goues et al.); genetic improvement surveys (Petke et al.); Angelix (Mechtaev et al.); SWE-bench (Jimenez et al.); cachetools and boltons project records; the author's project evidence files, hash-listed in the artifact.]
