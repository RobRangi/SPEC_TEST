---
title: "Move the Old Boarder Rule end date"
ticket: ""
source: "Requirement_01.md"
status: built
interactive: true
review: "medium"
baseline_revision: "f2a34ebc240d50f4cb0c26d7c00ae6c7cd682cb1"
---

# REQ-001 result

The default for `boarder_rule_cutoff` moved from 02 March 2027 to 01 April 2028. SAS is not available in this environment, so nothing was run.

## Verification & AC Proof

| ID | Implementation | Executed Test / Command | Observed Result |
|---|---|---|---|
| REQ-001: default end date | `hsg_tenancy_income_changes_n_weeks_v10.sas`, `%default_param(boarder_rule_cutoff, ...)` | Text search for both dates | The default is 01APR2028 |
| REQ-001: every reference | Same file, 30OCT2026 change-log entry | Text search for both dates | 02MAR2027 remains only in the new v11 entry, to record the old value and the affected run dates |
| New Boarder Rule start date unchanged | Same file, 02MAR2026 comment | Diff | Not touched |
| Rule active before 01 April 2028 | Same file, `ob_active` in Section 1 | Read only | NOT VERIFIED in SAS |
| Control-table row | `HSGDAY.CONTROL_TABLE`, outside this repo | None | NOT VERIFIED |

## Before release

1. In each environment, check `HSGDAY.CONTROL_TABLE` for a `boarder_rule_cutoff` row. If it holds 02MAR2027, change it to 01APR2028. The row overrides the program default.
2. In DEV, run the Section 1 date step with these order dates:

| ODATE | Expected `ob_active` | `OB` columns in both output files |
|---|---|---|
| 20270302 | 1 | Present |
| 20280331 | 1 | Present |
| 20280401 | 0 | Absent |

3. Check that the log shows `BOARDER_RULE_CUTOFF=01APR2028`.
4. Tell the S2P team that the Old Boarder Rule columns now stay until 01 April 2028.

## Rulings

- The 30OCT2026 change-log entry was updated, because REQ-001 says every reference. If this is wrong, restore one line.
- The end date stays exclusive, as before. 31 March 2028 is the last run date with the Old Boarder Rule. If the rule should include 01 April 2028, the cutoff must be 02APR2028.
- The file name keeps `v10`. The new change-log entry is labelled v11.

## Review

Medium, one independent reviewer. No code defects. One finding, now fixed: the change log did not say that the new date changes which cases are suppressed. No findings were rejected. Coverage gap: runtime behaviour and the control table could not be checked.
