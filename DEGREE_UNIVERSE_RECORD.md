# Exact Minimum-Degree Theorems for Boolean Polynomial Representations

## The NULL//DEGREE-UNIVERSE Results of BN//MATH-GENESIS

**Brian A. Nichols**
Independent researcher
December 22, 2026

---

## Principal results

This record presents a family of exact results characterizing the minimum
maximum degree of systems of Boolean polynomial equations that represent
certain structured Boolean decision relations exactly, using only the
original variables (no auxiliary variables).

1. **Shared-offset degree theorem (Section 9).** For the shared-offset
   relation with L independent leaf blocks of m bits,
   D_min(L, m) = L + min(m, floor(log2(L+1))).
   Upper and lower bounds match. Verified exhaustively by the generating
   engine on 14,524 exact coefficient assignments with zero mismatches,
   including machine-checkable XOR lower-bound certificates.

2. **General degree theorem (Sections 10–12).** For a monotone Boolean
   failure predicate g whose largest minimal failing set has size w, with
   q independent shared offset directions,
   D_min(g, m, q) = w + q * min(m, floor(log2(w+1))).
   The lower bound is established by a punctured affine cube argument
   (Section 11); the upper bound by an explicit construction using
   linearized subspace polynomials over GF(2^r) (Section 12). The bounds
   match. An explicit proof is supplied in the record; independent
   specialist review is pending and worldwide novelty is unestablished.

3. **Scalar-degree theorem (Section 13).** The unique single Boolean
   polynomial equal to the complete failure indicator has exact degree
   D_scalar = m(d + q), where d is the algebraic-normal-form degree of g.
   Consequently any exact conjunction of e equations of maximum degree D
   satisfies e * D >= D_scalar: a rigorous degree-versus-equation-count
   tradeoff within the stated model.

4. **Discovery hardness (Sections 15–16, 19).** An exact polynomial-time
   reduction from 3-SAT shows that deciding the minimum degree in the
   succinct monotone-circuit representation is NP-complete (deciding
   D_min <= 3 is coNP-complete), and that a valid four-dimensional
   punctured affine cube in the lifted representation directly reveals a
   satisfying assignment. The existence of a small certificate does not
   imply it can be found efficiently.

5. **Supporting machinery (Sections 4–8).** Directional-difference
   elimination for Boolean polynomial systems (NULL//QUOTIENT), polar-form
   affine elimination (NULL//DUAL), a mixed structural parameter with an
   exact solving bound and a graph theorem min_H mu_f(H) = n - alpha(G)
   (NULL//MIXED), a fixed-parameter discovery procedure with a provable
   guarantee (NULL//DISCOVERY), and a reverse operation-synthesis engine
   that constructs and certifies finite algebraic operations from required
   properties (BN//MATH-GENESIS).

## Status

This research program was undertaken as an investigation of the P versus
NP problem through alternative mathematical representations. It does not
establish P = NP or P != NP, and no section of the record claims
otherwise. Reported experimental figures are the program's own
measurements; the Section 8–9 results were independently re-verified
against the archived results file on December 22, 2026, and the remaining
executed data awaits independent replication. The record is published in
full, including its stated limitations, corrections, and open problems.

The complete research record follows, unabridged.

---

====================================================================
BRIAN A. NICHOLS
COMPLETE P VERSUS NP MATHEMATICAL RESEARCH RECORD
====================================================================
RESEARCH DATE: DECEMBER 22, 2026
RESEARCH OWNER:
Brian A. Nichols
RESEARCH PROGRAM:
BN//MATH-GENESIS
THE NULL MATHEMATICAL FAMILY
DEVELOPMENT:
Independent researcher Brian A. Nichols, with AI-assisted
mathematical derivation, programming, experimentation, and analysis.
PRIMARY OBJECTIVE:
Investigate whether a fundamentally different mathematical
representation or computational process can resolve the
P versus NP problem.
====================================================================
SECTION 1 — INTELLECTUAL FOUNDATIONS
====================================================================
The research originated from Brian A. Nichols' body of work,
including:
NULL THEORY
MACHINE MATH
DUAL NEXUS POINT
BEYOND NULL
BN-FIXED
AUTOGENESIS
PROOF // LAYER
ADAPT
WORLD // INTERFACE
ASCEND
Their combined research influence includes:
Separation of established knowledge from unresolved states.
Explicit representation of unknown information.
Deterministic exploration of alternative mathematical operations.
Separation of candidate generation from verification.
Preservation of acceptance criteria.
Counterexample-driven improvement.
Construction of mathematical processes from required properties.
Discovery of structural relationships rather than blind search.
Retention of verified operations.
Refusal to classify experimental success as universal proof.
These original systems provided inspiration and engineering
methodologies. They did not independently establish P=NP or P!=NP.
Some earlier conceptual frameworks were not recovered in their
complete original formal definitions during this research sequence.
====================================================================
SECTION 2 — THE P VERSUS NP PROBLEM
====================================================================
P:
The class of decision problems solvable by deterministic algorithms
in polynomial time.
NP:
The class of decision problems possessing proposed solutions that
can be verified in polynomial time.
The unresolved mathematical question:
P = NP
or
P != NP
A valid proof of P=NP requires a deterministic polynomial-time
algorithm for an NP-complete problem such as SAT, together with
proofs of correctness and worst-case computational complexity.
A valid proof of P!=NP requires demonstrating that no deterministic
polynomial-time algorithm can solve an NP-complete problem.
A lower bound on one algorithm, one mathematical representation,
one algebra, or one search mechanism is insufficient to establish
P!=NP.
Likewise, solving selected difficult or enormous instances does
not establish P=NP.
OFFICIAL PROBLEM:
Clay Mathematics Institute
https://www.claymath.org/millennium/p-vs-np/
====================================================================
SECTION 3 — INITIAL MATHEMATICAL BOUNDARY
====================================================================
BLACK-BOX SEARCH LOWER BOUND
For an arbitrary Boolean function on n variables, an algorithm
restricted to evaluating individual assignments can be forced
to inspect all 2^n assignments.
Reason:
Until the algorithm examines a particular assignment, an
all-zero function cannot be distinguished from a function
whose single satisfying assignment occurs at that unexamined
point.
RESULT:
Worst-case black-box deterministic query complexity:
2^n
LIMITATION:
SAT solvers are not restricted to black-box evaluations.
They may inspect the formula and exploit its structure.
Therefore, this lower bound does not prove P!=NP.
RESEARCH IMPLICATION:
The objective is not simply to search faster.
The objective is to discover representations that eliminate
the necessity of searching individual assignments, without
transferring exponential complexity into constructing or
evaluating those representations.
====================================================================
SECTION 4 — NULL//QUOTIENT
====================================================================
PURPOSE:
Discover globally predictable directions in Boolean polynomial
systems and eliminate them without changing satisfiability.
Let:
f: F2^n -> F2^m
F2 denotes arithmetic over the field containing 0 and 1.
Define the directional difference:
D_v f(x) = f(x+v) + f(x)
Define:
H_f = {v : D_v f(x) is independent of x}
THEOREM:
H_f forms a vector subspace.
For h in H_f, define:
L(h) = f(h) + f(0)
L is linear on H_f.
Choose a complementary subspace U satisfying:
V = U direct-sum H_f
Let Q be the quotient projection eliminating the image of L.
Then:
Exists x such that f(x)=0
if and only if
Exists u in U such that Q(f(u))=0.
PROOF PRINCIPLE:
Every assignment decomposes into a retained component u and
an eliminated component h.
The eliminated directions change f predictably through L(h).
Taking the appropriate output quotient removes exactly the
distinctions those eliminated directions can compensate for.
The resulting satisfiability equivalence is exact.
COMPUTATIONAL RESULT:
For fixed-degree Boolean polynomial systems represented
explicitly in algebraic normal form:
T(N) = poly(N) * 2^(n-dim H_f)
The directional space can be determined by successive
coefficient-kernel elimination.
REPORTED HISTORICAL EXPERIMENTS:
Generated systems: 1,200
Coset equivalence checks: 11,482
Successful reductions: 458
Recorded mismatches: 0
EVIDENCE LIMITATION:
The original per-instance raw records for this early stage
were not recovered. These figures are retained as reported
historical results, not independently reproduced measurements.
COUNTEREXAMPLE:
Consider:
x1x2 = 0
x3x4 = 0
x5x6 = 0
...
These equations may produce H_f={0}, even though they can be
satisfied immediately by setting every variable to zero.
CONCLUSION:
The residual dimension measures the limits of this specific
elimination mechanism.
It does not measure the intrinsic difficulty of a computational
problem.
====================================================================
SECTION 5 — NULL//DUAL
====================================================================
PURPOSE:
Extend globally predictable elimination to context-dependent
affine elimination.
For quadratic Boolean f define:
B_f(u,v) = f(u+v) + f(u) + f(v) + f(0)
This is the polar bilinear form of f.
Find a common isotropic subspace H satisfying:
B_f(h1,h2)=0
for all h1,h2 in H.
THEOREM:
After fixing a complementary assignment u, the remaining
function is affine in h.
Therefore, feasibility within that coset can be determined
using Gaussian elimination.
EXACT SOLVING BOUND:
T(N) = poly(N) * 2^(n-dim H)
This bound assumes that H is supplied or discovered within
the stated computational budget.
STRUCTURED 64-VARIABLE RESULT:
Original variables: 64
Isotropic subspace dimension: 63
Retained dimensions: 1
Retained cases: 2
Original assignment space: 2^64
This is an analytical reduction in retained search cases,
not a demonstrated speedup over every existing SAT solver.
REPORTED HISTORICAL EXPERIMENTS:
Quadratic systems: 640
Affine-fiber checks: 4,528
Assignment identity checks: 40,800
SAT systems: 479
UNSAT systems: 161
Systems with trivial global-direction space but useful
contextual affine reduction: 360
Complementary exact-counting tests: 512
Quadratic character sums: 3,317
Total generated systems: 1,152
Reported mismatches: 0
A 128-variable single quadratic parity-pair example had
the exact solution count:
2^127 + 2^63
=
170141183460469231740910675752738881536
IMPORTANT MATHEMATICAL CORRECTION:
The initial proposed output-side counting expression
incorrectly discarded independent affine output constraints.
Counterexample:
f(x1,x2)=(x1,x2)
The nonlinear output rank is zero, but the number of solutions
is one, not four.
The corrected procedure is:
Project onto the quotient complementary to the nonlinear
output span.
Solve all affine constraints.
Restrict the input domain to the resulting affine space.
Apply the reduced quadratic character-sum identity.
The general character-sum identity for m output constraints is:
Z = 2^(-m) sum_lambda sum_x (-1)^(lambda dot f(x))
Only after correctly incorporating affine restrictions may
the number of character sums be reduced to 2^beta.
This correction was retained and subsequently regression-tested.
====================================================================
SECTION 6 — NULL//MIXED
====================================================================
PURPOSE:
Combine input-space and output-space elimination into one
structural optimization parameter.
For arbitrary H, define:
W_H = span{B_f(h,h') : h,h' in H}
beta_H = dim W_H
Define the mixed parameter:
mu_f(H) = n - dim H + beta_H
EXACT MIXED COMPUTATIONAL RESULT:
T(N) = poly(N) * 2^mu_f(H)
ALGORITHM:
Enumerate complementary cosets.
Within each coset, project away W_H.
Solve the resulting affine equations.
Restrict to the affine solution space.
Evaluate the remaining nonlinear constraints using
quadratic character sums.
This permits useful reductions even when H is not completely
isotropic.
STRUCTURED 128-VARIABLE EXAMPLE:
Original variables: 128
Discovered subspace dimension: 127
Rank probes: 257
Input-only exponent lower bound: 32
Output-only exponent: 64
Mixed exponent: 2
Retained exponential factor:
2^2 = 4
SAT variant exact solution count:
85070591750041656494409736256328040448
UNSAT variant:
Correctly determined to have zero solutions.
EXECUTED AND ARCHIVED VALIDATION:
Affine-counting regression cases: 6
Generated random systems: 360
Subspace choices per random system: 3
Exact count comparisons: 1,080
Quadratic character sums: 8,585
Cosets evaluated: 13,995
Small graphs tested: 75
Exhaustive subspace checks: 4,428
Overall status: PASS
GRAPH OPTIMIZATION THEOREM:
Given a graph G with one quadratic map output x_ix_j
for every graph edge:
min_H mu_f(H) = n - alpha(G)
where alpha(G) is the maximum independent-set size.
PROOF PRINCIPLE:
Choose pivot coordinates corresponding to a basis of H.
Independent induced-edge components provide independent
polar-output contributions.
Removing at most one vertex per induced edge produces an
independent set that establishes the required lower bound.
A coordinate subspace corresponding to a maximum independent
set attains the bound.
COMPUTATIONAL CONSEQUENCE:
Finding the globally optimal mixed parameter is NP-hard.
A universal polynomial-time additive approximation with error
O(log N) would also imply P=NP in this model.
Reason:
Replicate disjoint copies of the graph to amplify the integer
optimum, then recover it by rounding.
LIMITATION:
The graph equations used in this theorem can be trivially
satisfiable at zero.
Thus the difficulty of optimizing the representation does not
necessarily equal the difficulty of solving the original
constraint system.
====================================================================
SECTION 7 — NULL//DISCOVERY
====================================================================
PURPOSE:
Discover useful reduction subspaces without requiring
the globally optimal representation in advance.
Define:
k* = min_H [n - dim H + beta_H]
Given a target parameter k, investigate directions whose
bilinear contraction has rank at most k.
Define:
rho(v) = rank B_f(v,.)
Suppose a favorable subspace H has:
codimension r
nonlinear output rank s
and:
r+s <= k
Every v in H has contraction rank at most r+s.
DISCOVERY PRINCIPLE:
Select k+1 independent vectors outside the growing selected
span whenever its codimension exceeds k.
If k<=k, their span must intersect the favorable H in a
nonzero direction.
Enumerating combinations within this small span exposes a
qualifying direction.
If no qualifying direction exists, the test gives a valid
lower-bound outcome for k.
GENERAL CONSTRUCTIVE GUARANTEE:
mu_f(S) <= k(k+1)
whenever:
k* <= k
DISCOVERY COMPLEXITY:
2^O(k) * poly(N)
COMBINED EXACT SOLVING COMPLEXITY:
T(N) = 2^O((k)^2) poly(N)
This is a fixed-parameter tractability result in the defined
representation.
It becomes polynomial if:
k* = O(sqrt(log N))
No such bound has been established for arbitrary SAT instances.
CRITICAL DISTINCTION:
Returning mu(S)>k does not establish k>k.
The valid guarantee and certificate conditions must be used.
EXECUTED AND ARCHIVED RESULTS:
Generated maps: 240
Certified outcomes: 840
Lower-bound outcomes: 245
Upper-bound outcomes: 595
Promised-parameter cases: 590
Direct-sum tests: 120
Recorded guarantee failures: 0
STRUCTURED 128-VARIABLE TEST:
Known optimal parameter: 2
Discovered parameter: 3
Rank probes: 315
Resulting exponential factor: 8
CONCLUSION:
The engine can discover a favorable representation with
a provable parameter-dependent guarantee without solving
the exact optimization problem.
It has not established universal polynomial-time SAT solving.
====================================================================
SECTION 8 — BN//MATH-GENESIS: REVERSE OPERATION SYNTHESIS
====================================================================
PURPOSE:
Construct mathematical operations from required properties
rather than supplying the completed mathematical operation.
Required specification:
a STAR b = 0
if and only if:
a=0 OR b=0
For a bilinear product represented by multiplication matrices,
require every nonzero linear combination of the corresponding
left-multiplication matrices to be invertible.
This produces the desired zero-product property over
finite vector spaces.
The engine searches candidate multiplication tensors, verifies
them, rejects failures, and retains verified tables.
Results:
Generated labeled multiplication tables: 9
Dimension-2 tables: 1
Dimension-3 tables: 4
Dimension-4 tables: 4
Nonassociative tables: 4
Zero-product checks: 1,296
Bilinearity/distributivity checks: 36,992
Intentional corrupted table: REJECTED
Search configuration:
Seed: 20261222
Candidate cap: 2,500,000
Rank-probe cap: 1,500,000
Retained per-dimension cap: 4
EXAMPLE DIMENSION-4 PRODUCT TABLE:
[1, 2, 4, 8]
[2, 12, 5, 1]
[4, 1, 12, 2]
[8, 7, 11, 6]
The following differs:
(2 STAR 2) STAR 2 = 6
2 STAR (2 STAR 2) = 4
This demonstrates nonassociativity.
EXISTENTIAL PROJECTION PRINCIPLE:
A product tree built entirely from operators satisfying the
zero-product property evaluates to zero exactly when at least
one leaf is zero.
For hidden assignment z:
Existence of F(x,z)=0
is equivalent to the corresponding product over all candidate
hidden assignments being zero.
EXECUTED PROJECTION RESULTS:
Universal projection templates: 19
Exhaustive universal checks: 1,036,848
Generated quadratic systems: 90
Candidate operator/tree variants: 810
Equivalence checks: 10,692
Cases improved over initial choice: 40
Overall verification: PASS
MATHEMATICAL LIMIT:
The product tree can still contain 2^h leaves for h hidden
variables.
An exact expression is not necessarily an efficient algorithm
for evaluating that expression.
INDEPENDENT-LEAF LOWER BOUND:
For L independent m-bit leaf blocks, any nonzero polynomial
that vanishes whenever any leaf is zero must contain at least
one variable from each block in every monomial.
Consequently:
Minimum possible degree >= L
If the degree is at most L, at least m equations are necessary
for exact representation.
These are lower bounds in the specified representation model.
Existing semifield and nonassociative algebra research provides
mathematical precedent for related operations. New worldwide
isomorphism classes have not been demonstrated.
====================================================================
SECTION 9 — BN//MATH-GENESIS: PROJECTION FRONTIER
====================================================================
PURPOSE:
Generate exact systems of Boolean polynomial equations directly
from semantic requirements and determine why smaller-degree
representations cannot work.
ENGINE PROCEDURE:
Generate a finite coefficient truth table.
Enumerate monomials of increasing degree.
Construct evaluation vectors on feasible assignments.
Compute the kernel of the feasible evaluation matrix.
Derive candidate annihilating equations.
Determine whether their combined supports reject every
infeasible assignment.
Verify the exact conjunction independently within the
finite coefficient space.
Produce lower-bound certificates when a smaller-degree
equation system cannot reject an infeasible point.
LOWER-BOUND CERTIFICATE:
If the degree-d evaluation row of an infeasible point is an
XOR combination of the degree-d evaluation rows of feasible
points, then every sound degree-d polynomial also vanishes at
that infeasible point.
Therefore no exact conjunction of degree at most d exists.
This is a finite, machine-checkable degree lower bound.
SHARED-OFFSET RELATION:
Let a_1,...,a_L,c be independent vectors in F2^m.
A configuration is feasible exactly when:
There exists i such that:
a_i=0 OR a_i=c
GENERAL DEGREE THEOREM:
D_min(L,m) = L + min(m,floor(log2(L+1)))
The theorem concerns exact conjunctions of Boolean polynomial
equations using only the original independent coefficient bits.
No auxiliary variables are permitted.
LOWER-BOUND PROOF:
Every monomial of a sound equation must touch every leaf block.
Let:
r = min(m,floor(log2(L+1)))
Choose fixed nonzero leaves covering all nonzero members of an
r-dimensional subspace.
As c varies within that subspace, the only infeasible c is zero.
The restriction is therefore a delta-at-zero function of degree r.
Since the polynomial must already touch all L leaf blocks:
D_min >= L+r
UPPER-BOUND PROOF:
For each infeasible configuration, quotient by span(c).
Extend a maximal subspace disjoint from nonzero leaf images.
The remaining quotient dimension is at most floor(log2(L+1)).
Select a linear projection pi into GF(2^r) satisfying:
pi(c)=0
and:
pi(a_i)!=0 for every i.
Use the polynomial:
Product_i [pi(a_i)^2 + pi(c)pi(a_i)]
For all linear pi, its coordinate equations provide an exact
conjunction.
The degree is at most L+r.
Both bounds match.
RESULT:
D_min = L+r
FINITE SYNTHESIS RESULTS:
L | m | Minimum degree | Equations | Terms | Lower witness rows
--|---|----------------|-----------|-------|-------------------
1 | 1 | 2 | 1 | 2 | 3
2 | 1 | 3 | 1 | 2 | 7
4 | 1 | 5 | 1 | 2 | 31
1 | 2 | 2 | 4 | 8 | 3
2 | 2 | 3 | 3 | 12 | 7
4 | 2 | 6 | 9 | 72 | 63
1 | 3 | 2 | 9 | 18 | 3
2 | 3 | 3 | 7 | 36 | 7
1 | 4 | 2 | 16 | 32 | 3
2 | 4 | 3 | 14 | 80 | 7
3 | 2 | 5 | 7 | 40 | 31
5 | 2 | 7 | 21 | 168 | 127
3 | 3 | 5 | 29 | 472 | 31
Templates generated: 13
Exact coefficient assignments: 14,524
No equation-count optimum is claimed.
SAT SOLVER APPLICATION:
The learned equations were compiled into a SAT solver using
Boolean ANF clause-violation equations.
The solver performs bounded projection elimination, accounts
for intermediate monomial operations, branches when projections
do not apply, reconstructs witnesses, and verifies the result.
110 GENERATED SAT BENCHMARK INSTANCES:
SAT: 68
UNSAT: 42
UNKNOWN: 0
Recorded decision disagreements: 0
Projection solver recursion nodes: 2,499
Basic DPLL control recursion nodes: 3,372
Aggregate node reduction:
25.9%
Individual comparisons:
Wins: 45
Losses: 45
Ties: 20
Projection eliminations: 297
Cumulative variables removed: 311
Candidate checks: 39,384
Monomial-pair operations: 59,568
SELECTED BENCHMARK RESULTS:
Fixture n Result Projection DPLL
Pigeonhole 4 into 3 12 UNSAT 28 57
Pigeonhole 4 into 4 20 SAT 20 82
Pigeonhole 5 into 4 25 UNSAT 155 474
K4 three-colouring 12 UNSAT 49 69
K5 three-colouring 15 UNSAT 77 82
Selected random instance 20 SAT 72 21
Selected planted instance 20 SAT 48 21
The losses are retained rather than omitted.
LIMITATIONS:
The control is basic DPLL, not a leading industrial CDCL solver.
Recursion-node improvements are not equivalent to measured
wall-clock speed improvements.
The general degree theorem was mathematically derived through
AI-assisted analysis of the engine's discoveries. The engine did
not independently produce its complete universal proof.
====================================================================
SECTION 10 — NULL//DEGREE-UNIVERSE
====================================================================
PURPOSE:
Generalize the shared-offset theorem to arbitrarily many offset
directions and entire monotone Boolean decision families.
Let:
a_1,...,a_L in F2^m
be independent leaf vectors.
Let:
c_1,...,c_q in F2^m
be independent shared offset columns.
Let:
C = matrix containing the c_j
Define:
b_i = 1 if a_i is NOT in span(C)
b_i = 0 otherwise.
Let g(b) be a nonconstant monotone Boolean failure predicate.
A minimal failing set S satisfies:
g(1_S)=1
and every proper subset of S is feasible.
Define:
w = maximum size of a minimal failing set.
GENERAL MINIMUM-DEGREE THEOREM:
D_min(g,m,q)
=
w + qmin(m,floor(log2(w+1)))
This is the exact minimum maximal degree among all exact
conjunctions of Boolean polynomial equations in the original
independent coefficient variables.
No auxiliary variables are permitted.
For the existential shared-offset relation:
g = AND of all L failure flags
w = L
The original shared-offset theorem is the special case q=1.
====================================================================
SECTION 11 — THE PUNCTURED AFFINE CUBE LOWER-BOUND PRINCIPLE
====================================================================
GENERAL LEMMA:
If p is a Boolean polynomial of degree smaller than d, its
XOR over all points of any injectively parameterized
d-dimensional affine cube is zero.
Reason:
After affine substitution, polynomial degree cannot increase.
Every monomial missing at least one of the d cube variables
has even multiplicity in the XOR.
Consequently, a d-dimensional affine cube containing exactly
one infeasible point proves that every exact conjunction must
contain an equation of degree at least d.
LOWER-BOUND CONSTRUCTION:
Choose a maximum minimal failing set S of size w.
Set all leaves outside S to zero.
Let:
r = min(m,floor(log2(w+1)))
Choose an r-dimensional coordinate subspace U.
Choose nonzero leaf representatives covering all nonzero
members of U.
Each selected leaf independently switches between:
zero
or
its selected nonzero representative.
Each of the q offset columns independently ranges through U.
This produces an affine cube of dimension:
w + qr
The point with all selected leaves nonzero and all offsets
zero is infeasible.
Every other point either has a zero leaf or a nonzero offset
that equals one of the covering leaf representatives.
Thus every other point is feasible because S is a minimal
failing set.
Therefore:
D_min >= w+qr
This is a general analytical argument, not merely an
observed experimental pattern.
====================================================================
SECTION 12 — GENERAL UPPER-BOUND CONSTRUCTION
====================================================================
For each minimal failing set S of size s, let:
r_s = min(m,floor(log2(s+1)))
Suppose all its leaves are outside span(C).
Quotient by span(C).
Find a maximal subspace disjoint from all nonzero leaf images.
The resulting quotient has dimension at most r_s.
Therefore there exists a linear projection pi:
F2^m -> F2^r_s
such that:
pi(c_j)=0 for every offset
and:
pi(a_i)!=0 for every selected leaf.
Identify F2^r_s with the finite field GF(2^r_s).
Define the linearized subspace-polynomial recurrence:
R_0(t)=t
R_(j+1)(t)=R_j(t)^2 + R_j(pi(c_(j+1)))R_j(t)
The roots of the resulting polynomial correspond exactly to
the span of the projected offset columns, including dependent
and repeated offset directions.
For every such projection pi, construct the product:
P_(S,pi)=Product_i R_q(pi(a_i))
Its coordinate equations vanish whenever a leaf belongs to
the offset span.
For an infeasible configuration, a suitable pi makes the
product nonzero.
The polynomial is separately linear in each leaf block.
Its dependence on the projected offsets involves at most
qr_s Boolean bits.
Therefore:
degree <= s+qr_s
Combining the equations associated with all minimal failing
sets yields:
D_min <= w+qr
The lower and upper bounds match.
FINAL GENERAL RESULT:
D_min(g,m,q)=w+qmin(m,floor(log2(w+1)))
Scientific status:
Explicit proof supplied.
Independent specialist acceptance pending.
Worldwide novelty unestablished.
Potential number of equations may be enormous.
No universal polynomial-time algorithm follows.
====================================================================
SECTION 13 — EXACT SCALAR-DEGREE THEOREM
====================================================================
A second mathematical result concerns the unique single
Boolean polynomial representing the complete failure indicator.
Let g be any nonconstant Boolean predicate on the flags b,
not necessarily monotone.
Let d=deg(g) in Boolean algebraic normal form.
Then:
D_scalar = m(d+q)
PROOF PRINCIPLE:
For any fixed C, the coefficient involving every variable
of an m-dimensional leaf block in its failure indicator is:
(2^m - 2^rank(C)) mod 2
This equals:
1 if C=0
0 otherwise.
Therefore the coefficient corresponding to every leaf block
of a highest-degree monomial of g is a delta indicator of
the zero offset matrix.
The resulting term has degree:
md + mq
The upper bound follows because the expression uses at most
d leaf blocks and q offset blocks.
The bounds match.
MATHEMATICAL CONSEQUENCE:
A system of cooperating equations can require much lower
maximum degree than one exact scalar polynomial.
Any exact conjunction of e equations with maximal degree D
has:
eD >= D_scalar
Therefore:
e >= ceiling(D_scalar/D)
EXAMPLE:
L = 128
m = 512
q = 256
g = AND over all L failure flags
D_min = 128+2567 = 1,920
D_scalar = 512(128+256)=196,608
An optimal-degree conjunction requires at least 103 equations.
This is a rigorous degree-versus-equation-count tradeoff in
the defined model, not a general computational time lower bound.
====================================================================
SECTION 14 — SUBSPACE POLYNOMIAL COMPUTATION WITHOUT EXPANSION
====================================================================
For explicitly supplied leaves, a separating projection can be
constructed in polynomial time by extending a disjoint span
without enumerating every candidate subspace.
If the remaining quotient dimension is too large, there must
be an unoccupied nonzero quotient coordinate value because
there are more possible values than selected leaves.
Scan for an unoccupied quotient coordinate label, lift it,
and extend the disjoint subspace.
After obtaining the desired projection, represent the
linearized polynomial by its linear map on a field basis.
Its update cost uses:
2qr + L
field multiplications for the recurrence and final product,
in addition to the necessary linear algebra, field construction,
and XOR operations.
STRUCTURED EXECUTION RESULTS:
Vector dimension m: 128
Offset directions q: 64
Leaves L: 64
Field multiplications: 832
Separator extensions: 58
Possible offset assignments: 2^64
Vector dimension m: 256
Offset directions q: 128
Leaves L: 128
Field multiplications: 1,920
Separator extensions: 121
Possible offset assignments: 2^128
Vector dimension m: 512
Offset directions q: 256
Leaves L: 128
Field multiplications: 3,712
Separator extensions: 249
Possible offset assignments: 2^256
All separating certificates passed their checks.
The largest structured example avoided explicitly expanding:
128 * 2^256
candidate leaf evaluations.
LIMITATION:
Explicit affine membership is already solvable by Gaussian
elimination.
The contribution is the exact connection with the optimal-degree
representation and compressed polynomial realization, rather
than a universal SAT runtime breakthrough.
====================================================================
SECTION 15 — EXACT REDUCTION FROM 3-SAT TO DEGREE DISCOVERY
====================================================================
Given a 3-SAT problem F with n>=3 variables, introduce two
independent failure-selection flags per variable:
u_i
v_i
These represent selection of the positive or negative literal.
Define a monotone circuit:
g_F =
OR over i of (u_i AND v_i)
OR
[
AND over i of (u_i OR v_i)
AND
AND over clauses K of
(OR over literals l in K of selected_flag(l))
]
INTERPRETATION:
A selection fails if:
It contains both positive and negative literals for any

OR
It contains a complete, clause-satisfying literal selection.
MINIMAL FAILING SETS:
A conflicting literal pair is minimal and has size 2.
A conflict-free complete satisfying assignment is minimal
and has size n.
No other minimal failing sets exist.
Therefore:
If F is UNSAT:
w=2
If F is SAT:
w=n
Set m=q=1.
Then the general degree theorem gives:
F UNSAT => D_min=3
F SAT => D_min=n+1
Consequently:
F is satisfiable
if and only if
D_min >= 4
COMPLEXITY:
The monotone circuit is constructible in polynomial time.
A proposed minimal failing set can be checked in polynomial
time by evaluating the circuit on the set and its single
deletions.
The degree decision problem is therefore NP-complete in the
defined succinct monotone-circuit representation.
Correspondingly:
Deciding D_min<=3 is coNP-complete.
The 3 versus n+1 gap also excludes a universal constant-factor
approximation unless P=NP, by polynomial padding.
This is an exact reduction with a stated proof, not merely
a correlation observed experimentally.
====================================================================
SECTION 16 — THE 16-POINT PUNCTURED CUBE FORMULATION
====================================================================
A four-dimensional affine cube contains:
2^4 = 16 points
Define a punctured cube as an affine cube with exactly one
infeasible point.
For the lifted 3-SAT representation:
F is SAT
if and only if
a punctured four-dimensional affine cube exists.
WHY:
If D_min>=4, the constructed maximum failing set yields a
punctured cube of dimension at least four. Restrict to a
four-dimensional affine subcube containing the puncture.
If F is UNSAT, D_min=3.
A punctured four-dimensional cube would contradict the
degree-three lower bound.
A proposed cube is specified by:
One origin
Four independent direction vectors
Its 16 points can be checked in polynomial time.
GENERAL RESULT:
Discovering whether this 16-point certificate exists is
NP-complete in the stated representation.
IMPORTANT DISTINCTION:
A certificate having just 16 points does not imply that the
certificate can be discovered in polynomial time.
====================================================================
SECTION 17 — COUNTEREXAMPLE-DRIVEN CONJECTURE GENERATION
====================================================================
A bounded expression-synthesis engine was implemented to infer
mathematical laws from experimental degree measurements.
Primitive grammar:
Addition
Subtraction
Multiplication
Minimum
Maximum
Integer logarithm base 2
Constants 0, 1, and 2
The engine inferred an affine dependence on q from repeated
measurement groups.
It searched candidate expressions and added counterexamples
when predictions failed.
GENERATION 1:
Predicted slope:
floor(log2(1+w))
Predicted formula:
w + qfloor(log2(1+w))
Result:
8 predictive mismatches.
Counterexample:
w=3
m=1
q=1
Expected degree: 4
Predicted degree: 5
GENERATION 2:
Predicted slope:
floor(log2(w+floor(log2(m))))
Result:
5 predictive mismatches.
Counterexample:
w=4
m=1
q=1
Expected degree: 5
Predicted degree: 6
GENERATION 3:
Predicted slope:
min(m,floor(log2(1+w)))
Result:
0 mismatches across the 66 primary cases.
The expression matched the analytically derived theorem.
A separate scalar expression search generated:
m(d+q)
All 254 q=2 scalar cases withheld from scalar training
matched its predictions.
IMPORTANT ATTRIBUTION LIMITATION:
The expression grammar was designed after the mathematical
theorems were known.
This is an actual demonstration of bounded computational
conjecture generation and falsification.
It is not an independently blind experiment proving that
the system autonomously discovered the universal mathematics
without human or AI design influence.
The full universal proof was derived separately.
====================================================================
SECTION 18 — NULL//DEGREE-UNIVERSE EXECUTED DATA
====================================================================
PRIMARY OPTIMAL-DEGREE SYNTHESIS:
Synthesized systems: 66
Directly synthesized SAT lifts: 12
Retained equations: 375
Exact coefficient checks: 46,814
Punctured cube points: 2,042
Field-map evaluation calls: 450,937
SCALAR DEGREE TESTS:
Nonconstant 3-flag predicates: 254
Offset counts: 0,1,2
Total scalar cases: 762
Coefficient truth points: 341,376
RANK AND SEPARATOR TESTS:
Rank checks: 600
Direct hidden-offset enumeration: 500
Positive separator certificates: 239
Large structured certificates: 3
SAT REDUCTION TESTS:
Total instances: 180
SAT: 114
UNSAT: 66
Fixed four-dimensional cubes: 114
Monotone circuit truth points: 785,664
Observed verification mismatches in final constructions: 0
FRESH POST-REFINEMENT EXPERIMENTS:
New seed: 20261223
New synthesized systems: 18
Retained equations: 81
Exact coefficient checks: 38,400
Punctured cube points: 1,708
COMBINED SYNTHESIS TOTALS:
Optimal-degree systems: 84
Retained equations: 456
Exact coefficient checks: 85,214
Punctured cube points: 3,750
The separate non-synthesis checker verified concrete equations,
affine-cube independence and punctures, scalar coefficients,
rank and separator certificates, and SAT reduction witnesses.
Three generated records reproduced exactly when re-executed.
No independent external researcher has yet replicated the work.
====================================================================
SECTION 19 — NULL//CUBE-FRONTIER
====================================================================
PURPOSE:
Attack the actual computational difficulty of discovering
punctured affine cubes.
The next question is no longer whether the certificate exists.
It is whether the certificate can be found without exponential
search for every possible input.
NEW STRONGER DECODER THEOREM:
Every valid four-dimensional punctured cube in the specified
lifted 3-SAT problem directly reveals a satisfying assignment.
Not merely cubes constructed through our canonical method.
Let:
f_F(u,v,c)=(1+c)g_F(u,v)
At the unique infeasible point of a punctured cube:
c=0
Suppose the point contains a conflicting literal pair:
u_i=v_i=1
Then:
(1+c)u_iv_i
would evaluate to one at that point and zero at the other
15 points of the cube.
But that polynomial has degree at most 3.
A delta function on a four-dimensional cube has degree 4.
Affine substitution cannot raise polynomial degree.
Contradiction.
Therefore the unique failing point cannot contain a conflict.
It must represent a complete conflict-free satisfying
literal selection.
The satisfying assignment is read directly from that point.
CONVERSE:
Given a satisfying assignment, select its corresponding
literal flags and set c=0.
Independently toggle off three selected literals and toggle c.
These four independent directions form a punctured four-cube.
This establishes a direct search correspondence.
====================================================================
SECTION 20 — EXHAUSTIVE CUBE GEOMETRY RESULTS
====================================================================
For n=3, the lifted ambient space has dimension 7.
Number of four-dimensional linear subspaces:
11,811
Number of affine cosets per subspace:
8
Number of affine cubes per formula:
94,488
Three test formulas were examined exhaustively.
FIXTURE A:
Unique satisfying assignment.
Cubes tested: 94,488
Valid punctured cubes: 64
Distinct decoded assignments: 1
Decoded assignment: 5
FIXTURE B:
Contradictory formula.
Cubes tested: 94,488
Valid punctured cubes: 0
FIXTURE C:
All assignments satisfying.
Cubes tested: 94,488
Valid punctured cubes: 64
Distinct decoded assignments: 8
TOTAL:
283,464 affine cubes examined.
No invalid assignment was decoded from a valid punctured cube.
The general decoder theorem is analytical; the exhaustive
experiments support its concrete implementation.
====================================================================
SECTION 21 — NEW RESTRICTED COMPUTATIONAL LOWER BOUNDS
====================================================================
OBSTRUCTION 1:
BLACK-BOX QUERY COMPLEXITY OF THE LIFTED CUBE PROBLEM
Consider a contradictory formula F_0 and a formula F_a with
exactly one satisfying assignment a.
Their lifted failure functions differ at exactly one
distinguished complete literal selection with c=0.
When an algorithm has access only to function evaluations,
the contradictory transcript is indistinguishable from any
unqueried satisfying alternative.
Worst-case deterministic query complexity:
2^n
For a randomized algorithm with bounded error delta:
t >= (1-2delta)2^n
under the stated black-box conditions.
LIMITATION:
The explicit SAT formula may reveal the assignment without
enumerating queries.
Therefore this does not prove P!=NP.
OBSTRUCTION 2:
FAITHFUL ALGEBRAIC REPRESENTATION DIMENSION
Let:
A_n = F2[x_1,...,x_n]/(x_i^2+x_i)
This is the Boolean polynomial quotient algebra.
For every Boolean assignment a, let e_a be its singleton
indicator polynomial.
There are 2^n such indicators.
They satisfy:
e_a^2=e_a
e_ae_b=0 for a!=b
They are pairwise orthogonal nonzero idempotents.
Suppose a fixed F2-linear product-preserving representation
phi maps A_n into an algebra V, preserving nonzero images
for all singleton indicators.
Assume:
Sum_a lambda_aphi(e_a)=0
Multiply by phi(e_b):
lambda_bphi(e_b)=0
Since phi(e_b)!=0:
lambda_b=0
for every b.
Thus all 2^n images are linearly independent.
Therefore:
dim_F2 V >= 2^n
This remains valid even if the ambient target algebra is
noncommutative or nonassociative, as long as the relevant
operations are preserved.
SCIENTIFIC MEANING:
No fixed polynomial-dimensional faithful evaluation algebra
can universally achieve the specified operation-preserving
compression.
This obstruction applies to the stated algebraic model.
It does NOT establish that every SAT algorithm requires
exponential time or space.
Input-dependent representations, nonhomomorphic algorithms,
and succinct descriptions of large algebras remain possible.
====================================================================
SECTION 22 — EXACT AFFINE FRONTIER SOLVER
====================================================================
PURPOSE:
Avoid searching for cubes directly.
Instead solve the mathematical relationships needed to
construct a satisfying witness and then recover its cube.
STEP 1:
Group width-at-most-three CNF constraints by their identical
residual linear row spaces.
