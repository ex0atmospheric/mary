# PHP Patch Reconciliation: Power BI Test Set

Synthetic data for 20 hosts. Snapshot date for the dashboard: **2026-12-13**.
Freshness rule: evidence counts only if `collected_at` >= `PatchedDate` AND within 7 days of the snapshot date.

## Files
| File | Role |
|---|---|
| checklist.csv | What the checklist claims (Host, Owner, ChecklistStatus, PatchedDate, Ticket, Exposure) |
| php_verdicts.csv | Call 2 output: one row per host x CVE x install |
| running_processes.csv | Call 1 process output (on_disk = 0 means binary replaced, old code in memory) |
| expected_results.csv | Answer key. Do not load into the report; use only to check it |

## Classification rules (claimed-Patched hosts only)
1. **Contradicted**: any fresh verdict VULNERABLE, or any fresh process with on_disk = 0.
2. **Unverified**: no evidence, any UNDETERMINED, or evidence not fresh.
3. **Confirmed**: fresh evidence, every verdict PATCHED, no stale process.
Precedence: Contradicted > Unverified > Confirmed. Normalize hostnames first (lowercase, strip `.corp.example.com`).

## Planted false-patched hosts (6)
| Host | Why a simple match misses it |
|---|---|
| web-03 | Verdict is PATCHED (package-level scan); only the process table shows 2 stale php-fpm processes |
| web-05 | A PATCHED package row hides a VULNERABLE manual build; needs worst-case rollup |
| crm-01 | Evidence host is `CRM-01.corp.example.com`; fails a raw join, then VULNERABLE |
| app-02 | No evidence rows; an inner join drops it |
| app-04 | UNDETERMINED only; easily lumped in with "not vulnerable" |
| api-02 | Verdict PATCHED but collected before the patch date and over 7 days old |

Trap in the other direction: **app-03** is a backported fix (NVD upstream match would flag it). It must stay Confirmed.
Extra context rows: **batch-01** is PATCHED but checklist says In progress (under-claimed, not a false patch).

## Expected dashboard values
| Measure | Expected |
|---|---|
| Claimed Patched | 14 |
| Confirmed | 8 |
| Contradicted | 3 |
| Unverified | 3 |
| False Patched (Contradicted + Unverified) | 6 |
| False Patched % | 42.9% (6 / 14) |
| Stale Processes | 2 |
| Check | Confirmed + Contradicted + Unverified = Claimed Patched (14) |

## Mutation test
Change both web-03 rows in running_processes.csv from on_disk 0 to 1 and refresh.
Expected: Stale Processes 0, Contradicted 2, Confirmed 9, False Patched 5, False Patched % 35.7%.
