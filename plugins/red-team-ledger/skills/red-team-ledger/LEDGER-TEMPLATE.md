# Nightly red-team ledger

Single source of truth for every finding the automated reviewer has ever
reported against this repo, its current status, and the commit that closed it.

**The reports are not the source of truth. This file is.** The reviewer is
read-only and stateless: it has no memory of previous runs, so it re-reports
anything still present in the code as if it were new, and it never learns that
a finding was deliberately declined.

## Rules for every session

1. Read this file before touching code.
2. Read the newest report and reconcile it here. A finding already listed gets
   its date appended to "reported", not a new row.
3. Fix what is `OPEN`, or move it to `WONTFIX` with a written reason. Leaving
   a finding unmentioned is not an allowed outcome.
4. Build, run the test suite, commit, push. Update the row's commit column in
   the SAME commit as the fix.
5. Verify `FIXED` against HEAD code, never against a commit message. A defect
   that is a class gets grepped repo-wide, not patched at one line.

## Status vocabulary

| Status | Meaning |
| --- | --- |
| `FIXED` | Verified against HEAD, not against a commit message |
| `OPEN` | Reproduced and still present |
| `WONTFIX` | Declined on purpose, reason recorded in the row |
| `STALE` | The report was wrong, or described code that no longer exists |

---

## Findings

### Critical

| # | File:line | Finding | Reported | Status | Commit / note |
| --- | --- | --- | --- | --- | --- |
| C-1 | | | | | |

### High

| # | File:line | Finding | Reported | Status | Commit / note |
| --- | --- | --- | --- | --- | --- |
| H-1 | | | | | |

### Medium

| # | File:line | Finding | Reported | Status | Commit / note |
| --- | --- | --- | --- | --- | --- |
| M-1 | | | | | |

### Reports that were wrong

| Report | Claim | Reality |
| --- | --- | --- |
| | | |
