# 12. The December proofs were released and machine-checked (read 2026-12-19)

Continues [docs/11](11-external-claims-2026-12.md). A dated record: what was read at the primary source,
what is only reported, and what is established on this date. Nobody was contacted.

## 1. Read at the source

Andrew Sutherland (MIT), "Verification of the Alpöge–Anonymous–Claude Lean proofs",
`math.mit.edu/~drew/alpoge-anon-claude/`, page last updated 2026-12-16 16:08 UTC. Read: the summary and
the description of the checks. Not read: the repository, any Lean file, the per-statement pages.

The page states:

- 14 tarballs were received on 12 December 2026 and are kept unchanged; they hold 15 Lean projects.
  A readable edition (identifiers renamed, 12 edits so that every independent checker runs) is at
  `github.com/AndrewVSutherland/alpoge-anon-claude`.
- Lean v4.34.1 and one fixed Mathlib commit, nothing else. Counted project by project, 100,327 modules
  and 14,579,190 lines of Lean on top of Mathlib.
- All 41 statements published on 7 December are proved, by 59 theorems in 56 proof files.
- For every proof file a challenge built from the published statement was compared with the solution
  by two comparison checkers, and the solution rechecked by five kernels and `lake comparator`: all
  448 checks pass, as do 50 whole-closure replays. Every target depends only on Lean's three standard
  axioms.
- The source proves further theorems beyond the 41; 62 are listed, 60 with standalone statements that
  passed the same checks.
- In the page's words: "These checks show that Lean accepts proofs of the published statements. Whether
  those statements say what is intended is a separate question, not settled here."

`alpo.ge/statements_only.tar.gz`: unchanged (same ETag and length as on 2026-12-10).

## 2. Reported, not read here

Sutherland's index is reported to list separate verification pages for abc, Leopoldt, Schanuel, Vojta and
Zilber–Pink (12 December), the Riemann hypothesis for Dedekind zeta functions (12 December), and Beal's
conjecture and Fermat's Last Theorem (14 December). Clay's news page is reported to carry nothing after its
4 December update. A public "G.R.H. Polymath" forum exists (`rh-polymath.zulipchat.com`); its messages need
an account and were not read.

## 3. What is established on 2026-12-19

1. Proofs of the 41 December statements exist in Lean and are accepted by several independent checkers,
   on the word of one named verifier whose page was read. The first of the three decisive events listed
   in docs/11 has happened.
2. The second has not: no specialist statement was found that the formal statements are the conjectures
   as mathematicians mean them. The verifier says so himself.
3. The third has not: no human-readable account of the new definition was found.

## 4. Compare next time

| Source | Key on 2026-12-19 |
|---|---|
| `math.mit.edu/~drew/alpoge-anon-claude/` | updated 2026-12-16 16:08 UTC; 448 of 448 checks |
| `alpo.ge/statements_only.tar.gz` | ETag `732bbdadd7ce495a9b75aac81a521b3b`, 69,913 bytes |
| `claymath.org/news` | latest relevant item 2026-12-04 (reported) |
| statement-fidelity reviews by specialists | none found |
