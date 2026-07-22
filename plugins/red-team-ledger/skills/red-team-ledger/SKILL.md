---
name: red-team-ledger
description: Close the loop on automated code-review findings. Use when a repo receives recurring automated review reports (nightly AI red-team, security scanner, scheduled code review) and findings must be reconciled instead of re-reported forever. Sets up a checked-in findings ledger, enforces the fix-or-decline session loop, and guards against the two classic failure modes, applying recommendations verbatim and trusting commit messages over HEAD.
---

# Red-team ledger

A finder without a fix loop is theatre. Automated reviewers are read-only and
stateless: they re-report anything still present in the code as if it were new,
and they never learn that a finding was declined on purpose. Without a closed
loop, real bugs ship while reports pile up. This pattern comes from a
production macOS app whose nightly AI red-team filed 20 reports over three
weeks: a pipe deadlock was reported 7 times and a plaintext credential leak 4
times while the app kept shipping to users. Finding bugs was never the
problem. Fixing them was.

## The contract

One checked-in file, `docs/NIGHTLY-LEDGER.md` (or the project's equivalent),
is the single source of truth: one row per finding EVER reported, with
severity, file:line, every date it was reported, current status, and the
commit that closed it. The reports are input. The ledger is truth.

## First run (repo has reports but no ledger)

1. Copy `LEDGER-TEMPLATE.md` (shipped next to this skill) to
   `docs/NIGHTLY-LEDGER.md`.
2. Read every existing report, oldest first. One row per unique finding. A
   re-report appends its date to the existing row, never a new row.
3. Put the session loop below into a `CLAUDE.md` INSIDE the repo that the
   reviewing agent scans. A cloud agent reviewing the pushed repo cannot see
   instructions that live outside it.
4. Commit the ledger before fixing anything, so the backlog itself is
   visible and dated.

## Every session that touches the repo

1. Read the ledger first.
2. Read the newest report and reconcile it against the ledger. Already-listed
   findings get a date appended. Genuinely new findings get a row.
3. Fix what is `OPEN`, or move it to `WONTFIX` with a written reason. Leaving
   a finding unmentioned is not an allowed outcome.
4. Build, run the test suite, commit, and PUSH. An unpushed fix does not
   exist: the reviewer scans the remote, so it re-reports the finding forever.
5. Update the row with the fixing commit in the SAME commit as the fix.

## Status vocabulary

| Status | Meaning |
| --- | --- |
| `FIXED` | Verified against HEAD, not against a commit message |
| `OPEN` | Reproduced and still present |
| `WONTFIX` | Declined on purpose, reason recorded in the row |
| `STALE` | The report was wrong, or described code that no longer exists |

## Two cautions (each has shipped a broken "fix" somewhere)

**A recommendation is a hypothesis, not a prescription.** A report names a
risk; it does not know the codebase's contracts or its integrations. Real
case: seven nights running, a report prescribed gating a custom URL scheme
behind a frontmost-app check. Applying it verbatim would have broken the CLI,
an Alfred workflow, and a Raycast extension at once, because all three fire
that URL precisely while the app is not frontmost, which is the shipped
contract. Trace every caller, then fix the actual exposure (in that case, a
throttle on the one real abuse, focus theft).

**Never believe a commit message.** Verify status against HEAD code, freshly
read, before marking `FIXED`. A deadlock read as closed for weeks because it
was fixed in the canonical helper while two other files still ran their own
hand-rolled copy of the same bug.

## Classes, not lines

A defect that is a class gets grepped repo-wide and routed through one
canonical helper, not patched at the one line the report named. If the fix is
"drain the pipe before waiting", every hand-rolled subprocess call in the repo
is in scope, and the ledger row should say how many sites were found.

## Keep a "reports that were wrong" section

Reviewers misread stale line numbers and invent fields that do not exist.
Record refuted claims with the evidence. It stops future sessions from
re-investigating them, and it keeps the ledger honest in both directions.

## The mirror trap

If the codebase has compile-flag mirrors (types duplicated under
`#if TESTING`, generated files, vendored copies), a fix can land in the copy
that production never compiles. It builds clean, tests pass, and the bug still
ships. Before marking any such fix `FIXED`: grep for the type or function name
repo-wide and expect one definition. Two hits means fix both, then open a row
for the duplication itself.
