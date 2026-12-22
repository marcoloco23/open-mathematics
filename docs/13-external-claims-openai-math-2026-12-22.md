# 13. A second, independent set of claims: the `openai/math` repository (read 2026-12-22)

Continues [docs/12](12-external-claims-2026-12-19.md). A dated record: what was read at the primary source,
what was not, and what is established on this date. Nobody was contacted. Nothing here is a review of the
mathematics.

## 1. Read at the source

`github.com/openai/math`, branch `main`, commit `25d68c071b4859f800ddbe07a3d51f37830104d2`
(committed 2026-12-20 01:19 UTC). Read: `README.md`, `history.md`, the entries of `CONTENTS.md` for
families 003, 384 and 386, the scope pages `lean/docs/003.md`, `lean/docs/384.md`, `lean/docs/386.md`, and
the statement file `lean/ComparatorChallenges/ExtendedRiemannHypothesis.lean`. Not read: any manuscript,
any proof file under `lean/OAI/`, `lean/formalization.yaml`, the overview PDF. Nothing was built or checked
by us.

What the repository says about itself (`README.md`):

- The manuscripts and proof artifacts were "produced by an unnamed internal OpenAI model"; 756
  manuscripts in 381 families; about 4,000 problems were posed, about three hours of compute each on
  average.
- "Not all have accompanying Lean formalizations"; "Some of the unformalized results could have issues";
  about 42% of top-line results are formalized.
- The manuscripts are "best understood as a form of raw research data, rather than polished academic
  papers", and questions of credit and precedence are left to the mathematical community.
- The work on a zero-free region for the zeta function did not follow the fixed procedure used for most
  results, and the write-up of the Re s > 11/12 region was edited by a person for readability.

The claims that bear on this project's problem:

| Family | Released | Claim as stated | Lean, as stated by the repository |
|---|---|---|---|
| 384 | 2026-12-12 | "Proves the Riemann hypothesis and extends it to every number field": every zero of a Dedekind zeta function in 0 < Re s < 1 has real part 1/2; the same for Dirichlet L-functions and finite-order Hecke L-functions over any number field | Yes. Scope page: the extended hypothesis for all number fields, "the classical Riemann hypothesis", the generalized hypothesis for primitive Dirichlet characters; Hecke and Artin L-functions with any finite set of Euler factors omitted |
| 003 | autumn 2026 (manuscripts dated 30 September to 5 October) | Zeta and every Dirichlet L-function are zero-free in Re s > 7/8 (a second proof gives 11/12); a uniform exclusion region for Landau–Siegel zeros, 1 − β ≥ c / log q, with no value of c | Yes for the 7/8 bound and the real-zero gap; "The paper's later applications are not included" |
| 386 | 2026-12-19 | Every zero of the completed L-function of every elliptic curve over ℚ, and of its symmetric powers, lies on the critical line; also the Birch and Swinnerton-Dyer rank conjecture | Yes for elliptic curves; the symmetric powers are "not part of this formalization" |

The formal statement of the Riemann hypothesis (statement file, line 58) is Mathlib's own definition:

```
theorem riemannHypothesis : RiemannHypothesis
```

with `RiemannHypothesis` unfolding to
`∀ (s : ℂ), riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2`.
The statement file carries a "Formal Conjectures Authors" licence header and the note "This file was
modified". For Dedekind zeta functions the file does not use Mathlib's `dedekindZeta` outside Re s > 1
(where it is only the series and takes the value 0) but quantifies over every function that is
holomorphic away from s = 1 and agrees with the series for Re s > 1.

The link to the claims in docs/10 to docs/12 (`history.md`, entry of 12 December):

> on December 7, 2026, Levent Alpöge announced that he and a colleague had used Claude to obtain results
> on several of the problems treated here (family 383 and family 384) by sharing their formal problem
> statements in Lean. We wanted to share our own approach, especially the remarkable connection it reveals
> between number theory and the Euclidean geometry of tensors.

`history.md` records one set of withdrawals (7 October, three manuscripts on Weil classes, a sign error).
None concerns families 003, 384 or 386.

## 2. What is established on 2026-12-22

1. A second organisation states, in public, that it holds a Lean proof of the Riemann hypothesis, obtained
   by a different route ("arithmetic tensor geometry") and released five days after the first
   announcement. That it says so is a fact; that the proof is accepted by Lean has not been checked by us
   and no independent verifier's page was found or looked for on this date.
2. The formal statement of the classical hypothesis is the Mathlib definition, so the question of what the
   statement means is easier here than for the December statements of docs/11: it is the question of
   whether Mathlib's `riemannZeta` is the zeta function, which is a matter of the public library and not
   of these authors. For Dedekind, Hecke and Artin L-functions the statements are the repository's own and
   their fidelity is not settled by anything read here.
3. There is a human-readable manuscript for each claim. None has been read here, and no specialist's
   assessment of any was found.
4. Two independent sources now claim the same theorem by what they describe as different methods. That is
   weak evidence about the theorem and none about either proof: both rest on machine-checked artifacts
   that few people have inspected, and agreement between two unverified claims is not verification.

## 3. Judgement (ours, separate from the above)

The status of this project's problem has not changed in the sense of
[docs/01](01-acceptance-criteria.md): no proof has been read and accepted by the community. What has
changed is that the claim no longer depends on a single group or a single unpublished definition. The
decisive events to watch are the same three as in docs/11, now for two bodies of work: an independent
check that Lean accepts the proofs, a specialist's statement that the formal statements are the
conjectures, and a human-readable account that specialists accept.

## 4. Compare next time

| Source | Key on 2026-12-22 |
|---|---|
| `github.com/openai/math`, `main` | commit `25d68c07`, 2026-12-20; `history.md` latest entry "December 19, 2026" |
| family 384 scope page | five comparator statements; classical statement at line 58 of the statement file |
| withdrawals in `history.md` | one set (7 October), none in families 003, 384, 386 |
| independent verification of the `openai/math` Lean proofs | not looked for |
| specialist assessment of the family 384 manuscript | none found |
