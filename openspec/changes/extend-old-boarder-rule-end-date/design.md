# Design

## Context

See proposal.md for the reason. Line numbers refer to `hsg_tenancy_income_changes_n_weeks_v10.sas`.

The end date has one source. `%default_param(boarder_rule_cutoff, 02MAR2027)` (line 328) applies only when the control table gives no value. Section 1 then sets `ob_active` to 1 when the order date is before the cutoff (line 549). Two places read `ob_active`: the `match_ot_ob` suppression test (line 4466) and the `OB` column filter used by both output files (line 4669).

Line 3401 mentions 02MAR2026. That is the start of the New Boarder Rule, not the end date, and stays as it is.

## Goals / Non-Goals

**Goals:**
- Move the end date in one place, with no change to the logic that reads it.

**Non-Goals:**
- Choosing CURAM or TENTI by contribution date. REQ-001's background table describes the two rules that way, but the program does not test the contribution date against 02 March 2026. It calculates both estimates for every case. REQ-001 asks only for the date change.

## Decisions

**Change the program default, and check the control table.** REQ-001 asks for every reference to change. Setting only a control table row would work, but would leave the program stating the wrong date. Changing only the program fails if a row already overrides it, so deployment checks for one.

**Keep the comparison as "before the end date".** 01 April 2028 becomes the first run without the Old Boarder Rule, just as 02 March 2027 was. Making the end date inclusive would change the rule's meaning as well as its date.

**Update the 30OCT2026 change-log line.** REQ-001 says every reference, so line 205 changes too. The new change-log entry records the previous date, so the history is not lost.

**Edit the existing file.** Git holds the previous version, so the file is not renamed. The new change-log entry is labelled v11.

## Risks / Trade-offs

- [A control table row still holds 02MAR2027] → Query the table in each environment before release, and confirm the logged `BOARDER_RULE_CUTOFF` after it.
- [Full runs for 2028 order dates cannot be tested now, because the rates for those years are not loaded] → Test the date boundary on the Section 1 step alone. Test full runs on a current order date, using the control table to put the end date on either side of it.
- [The S2P file loses its Old Boarder Rule columns on 01 April 2028, the same day new AGA rates apply] → Tell the S2P team the new date. The combined change makes that day's results harder to reconcile.

## Migration Plan

1. Check the control table in each environment and update any `boarder_rule_cutoff` row.
2. Release before the run for order date 02 March 2027.
3. To roll back, restore the previous program, or add a control table row holding 02MAR2027.
