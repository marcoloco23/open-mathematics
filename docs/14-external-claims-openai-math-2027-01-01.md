# 14. The `openai/math` claims on the Riemann hypothesis: statements, an outside machine check, and the 31 December release (read 2027-01-01)

Continues [docs/13](13-external-claims-openai-math-2026-12-22.md). A dated record: what was read at the
primary source, what was not, and what is established on this date. Nobody was contacted. Nothing here is a
review of the mathematics, and nothing was built or run by us. Prepared with substantial machine assistance;
no independent human review.

## 1. Read at the source

`github.com/openai/math`, branch `main`, commit `a2bbc6fd79ca59f967fa6599169d1e688ca75185` (committed
2026-12-31 22:34 UTC). All paths below are in that repository.

- **Read in full:** `README.md`; `history.md` from 12 to 31 December; `lean/README.md`;
  `lean/ComparatorChallenges/README.md`; the scope pages `lean/docs/384.md` and `lean/docs/389.md`; the
  statement files `ExtendedRiemannHypothesis.lean`, `HeckeRiemannHypothesis.lean` and
  `GrandRiemannHypothesis.lean` in `lean/ComparatorChallenges/`, with their `.json` files; the solution modules
  those name; and `Main.lean`, `Rational.lean` and `DedekindZeta.lean` of the family 384 proof.
- **Read in part:** the family 384 paper (145 pages), pages 1 to 19: introduction, outline, and the opening of
  Section 3; the family 389 reading guide, pages 1 to 6.
- **Not read:** the other proof files, the rest of that paper, and Papers I to XXIX of family 389.

Also read: A. Sutherland's verification page for family 384 (section 4), and the README of
[`leanprover/comparator`](https://github.com/leanprover/comparator).

## 2. What is claimed, by whom, when

| Family | Released | Claim as the repository states it |
|---|---|---|
| 384 | 2026-12-12 (paper in its "December 11" edition) | "For every number field, the nontrivial zeros of its Dedekind zeta function lie on the critical line. The case of the rational numbers gives the Riemann hypothesis." (`history.md`, line 149) |
| 389 | 2026-12-31 (papers dated 30 December) | "The series proves the Grand Riemann Hypothesis and the Generalized Ramanujan Conjecture for unitary cuspidal representations of GL_n over number fields." (`history.md`, line 34; HTML markup removed) |

The author given is OpenAI. The manuscripts were "produced by an unnamed internal OpenAI model"
(`README.md`, line 3).

**Family 389 is not a second proof of the classical hypothesis.** Its guide says that Paper I "uses the Riemann
hypothesis for Dedekind zeta functions [61] and Artin holomorphy [58]" (p. 5), where [61] is the family 384
paper, and that the count of zeros "uses the Riemann hypothesis for Dedekind zeta functions" (p. 1). On the
guide's account the new series extends the December 11 result to further L-functions and takes it as an input.

**Priority, as the repository states it.** The paper: "The present work makes no claims of priority, insofar as
this notion is applicable, although it was conducted independently of any knowledge about the proofs referred to
in the announcement" (p. 1). It calls its own argument "a new proof" of the hypothesis and cites Alpöge's
November announcement, later AI-assisted proofs over totally real and CM fields, and Alpöge's December
announcement. `history.md`, line 151, dates that last announcement to 7 December and says it concerned "several of
the problems treated here", families 383 and 384. For family 389: "Proofs of some of the results have also been
established elsewhere. We make no priority claim for those results." (`history.md`, line 81).

## 3. What the Lean statements say

**Classical hypothesis.** `lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean`, lines 58 and 59:

```
theorem riemannHypothesis : RiemannHypothesis := by
  sorry
```

The file imports only Mathlib. `RiemannHypothesis` is Mathlib's own definition, used unchanged: the theorem has no
hypotheses, the file adds no axiom, and it does not redefine zeta or "zero". In the Mathlib commit the repository
pins (`d13f23b7`, `Mathlib/NumberTheory/LSeries/RiemannZeta.lean`) the definition is

```
def RiemannHypothesis : Prop :=
  ∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2
```

**The other statements in that file.** For primitive Dirichlet characters (lines 81 to 84) the L-function is
Mathlib's and the set of trivial zeros is defined in the file (lines 73 to 76). For a number field K (lines 98 to
111) the statement covers every function that is holomorphic away from s = 1 and equals Mathlib's Dedekind series
for Re s > 1, and says its zeros with 0 < Re s < 1 have real part 1/2.

**Unitary Hecke characters** (`HeckeRiemannHypothesis.lean`, lines 24 to 38). For each unitary character of the
idèles trivial on K, there *exists* a function equal to the stated Euler product for Re s > 1, meromorphic on the
plane, analytic in the open strip, with its strip zeros on the critical line.

**Cuspidal representations** (`GrandRiemannHypothesis.lean`, lines 317 to 325). This concerns L-functions with
finitely many Euler factors omitted. About 300 lines of the repository's own definitions (completions, adelic
quotient, cusp forms, Satake parameters) carry the meaning. The theorem asserts that a suitable adelic set-up
exists and proves its required properties as part of the conclusion. Whether this is the grand Riemann hypothesis
as specialists mean it is a question of substance that we have not settled.

## 4. Verification

**How the scheme works.** A challenge file states each theorem with `sorry` in place of a proof. A `.json` file names
the challenge, the solution module, the theorems and the axioms allowed. According to its README, the comparator
checks that the solution proves the same statement, uses no other axioms, and is accepted by the Lean kernel,
under listed assumptions about the machine and the sandbox. The axioms allowed in all three files are `propext`,
`Quot.sound` and `Classical.choice`. A second kernel (`nanoda`) is switched off in the family 384 file and on in
the other two.

**The proofs are public, not only the statements.** The family 384 solution module is
`lean/OAI/NumberTheory/ExtendedRiemannHypothesis/FormalConjectures.lean`; its directory holds 631 files, about
3.2 MB. The solution modules for the other two statements are in `lean/OAI/NumberTheory/Langlands/Challenges/`. In
the solution modules we read, the `sorry` is replaced by a proof that calls further modules, which we did not
follow to the end.

**What the repository says about checking.** It gives instructions for running the comparator. It says "This
collection includes results at different stages of verification", that "Not all have accompanying Lean
formalizations", and that the manuscripts are "best understood as a form of raw research data, rather than polished
academic papers" (`README.md`, lines 7 and 12). On the pages we read it does not report a comparator run of its own,
name an outside checker, or mention review of the paper by a specialist.

**An outside check exists for family 384.** Andrew Sutherland (MIT),
[`math.mit.edu/~drew/erh/`](https://math.mit.edu/~drew/erh/), page last updated 2026-12-24 17:35 UTC. The page states:

- commit `0a7d702ba75d` (12 December) was checked with Lean v4.34.1 and Mathlib `d13f23b7`; the proof comes to 1,081
  modules and 199,784 lines "on top of Mathlib and nothing else";
- the build had no errors, and all five theorems depend on exactly the three axioms above;
- every module was replayed by Lean's kernel and by lean4lean; the exported proof was accepted by further kernels,
  including nanoda, and by `lake comparator`. lean4lean could not read the export, and its per-module replay stands
  in for that check;
- on 24 December the proof was rebuilt and rechecked on separate isolated machines, with identical exports and all
  16 checks passing;
- "The statements checked are those in OpenAI's challenge files; whether they say what the papers claim is a separate
  question, not settled by these checks."

The classical statement file and the family 384 proof directory have the same Git hashes at that commit and at the
commit read here, so the check applies to the current files in those two places. We have not reproduced it and report
it on the word of its author.

**For family 389 no independent check is known to us as of 1 January 2027.** It was released the evening before.
Sutherland's home page, read the same day, lists a page on Langlands reciprocity for GL_n; that page concerns a
different repository (`constantterm/gln`), not this one.

**No specialist assessment of the family 384 paper is known to us as of 1 January 2027.** We made one web search,
which returned news coverage but no such assessment.

**Correction to docs/13.** That record says no independent verifier's page "was found or looked for". Sutherland's
page already existed: docs/12 lists it, as reported, without noting that it concerns OpenAI's proof.

## 5. How the paper describes its proof

This is the paper's own account (pages 1 to 17), not our assessment.

- **Framework.** The model is Stepanov's method for counting points on curves over finite fields, in Bombieri's
  simplified form. Primes play the role of points, and the product formula replaces the equality between degrees of
  zeros and poles. Tensors take the place of a single determinant, measured by functionals from Strassen's asymptotic
  spectrum. The paper takes this theory from companion manuscripts in the same repository.
- **Shape.** A zero off the line would give a persistent excess in a weighted count of primes. From that excess,
  Theorem 5.5 bounds a quantity e(T) above by o(1) for every admissible family of tensors. Theorem 5.6 constructs one
  admissible family with e(T) at least c₀A − o(A), where c₀ > 0 and A tends to infinity. The two contradict each other.
- **The step that carries the weight.** The paper does not single out one lemma. It states the difficulty as having "to
  obtain the multiplicity m of (1.7) at the primes we wish to count while retaining an increase in rank" (p. 4). Most
  of the construction, Parts IV to VI, serves the lower bound in Theorem 5.6, which "plays the role of nonvanishing on
  the curve" (p. 17). A specialist reading would naturally start there and with the companion results it cites.

## 6. What is established on 2027-01-01

1. A complete Lean proof of Mathlib's `RiemannHypothesis` is public in `openai/math`, and one named outside
   mathematician reports that several independent checkers accept it. We have read the statement, not run the check.
2. For the classical hypothesis, fidelity of the statement comes down to Mathlib's public definition. For the
   statements of family 389 it is open.
3. A 145-page paper accompanies the proof. We know of no specialist who has said in public that the argument is
   understood and correct. We have not assessed it.
4. The 31 December release adds claims about further L-functions. It adds no independent support for the classical case.

**What would settle the rest:** for family 384, a second independent run of the comparator on the published files and
a specialist reading of the paper; for family 389, a first independent run and a specialist reading of its statements.

## 7. For this repository (our judgement)

No status changes here. This repository has no proof of its own, and `RH` keeps its present entry in
[`CLAIMS.md`](../CLAIMS.md) until a maintainer decides otherwise. By the standard of
[docs/01](01-acceptance-criteria.md), machine verification is reported from outside and human-checkable acceptance is
not. Our smaller audited results do not depend on these claims. One modest task suits this project: reading the
paper's outline against the litmus tests of [docs/06](06-pitfalls-and-litmus-tests.md), in particular finding where it
uses a property that the Davenport–Heilbronn function lacks. That has not been done.

## 8. Compare next time

| Source | Key on 2027-01-01 |
|---|---|
| `github.com/openai/math`, `main` | commit `a2bbc6fd`, 2026-12-31; `history.md` latest entry "December 31, 2026" |
| family 384 statement file | Git blob `0b5f25ae`, unchanged since 12 December |
| family 384 proof directory | Git tree `a10198ce`, unchanged since 12 December |
| `math.mit.edu/~drew/erh/` | updated 2026-12-24 17:35 UTC; all checks pass |
| independent check of family 389 | none known to us |
| specialist assessment of the family 384 paper | none known to us |
