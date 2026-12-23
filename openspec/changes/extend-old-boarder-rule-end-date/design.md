# Design

## Context

See proposal.md for the reason. Line numbers refer to `hsg_tenancy_income_changes_n_weeks_v10.sas`.

The end date is held in two places. The `boarder_rule_cutoff` row in `HSGDAY.CONTROL_TABLE` is loaded first. `%default_param(boarder_rule_cutoff, 02MAR2027)` (line 328) applies only when the table gives no value. In DEV the row exists and holds 02MAR2027, so the default is not used. Section 1 then sets `ob_active` to 1 when the order date is before the cutoff (line 549). Two places read `ob_active`: the `match_ot_ob` suppression test (line 4466) and the `OB` column filter used by both output files (line 4669).

Line 3401 mentions 02MAR2026. That is the start of the New Boarder Rule, not the end date, and stays as it is.

## Goals / Non-Goals

**Goals:**
- Move the end date in the control table and the program default together, with no change to the logic that reads it.

**Non-Goals:**
- Choosing CURAM or TENTI by contribution date. REQ-001's background table describes the two rules that way, but the program does not test the contribution date against 02 March 2026. It calculates both estimates for every case. REQ-001 asks only for the date change.

## Decisions

**Change the control table row and the program default.** The row decides the date, so it has to change. The default changes too because REQ-001 asks for every reference, and because a missing row would otherwise bring the old date back.

**Update the row's value in place.** Expiring the row and adding a second one would give the end date a history it doesn't need: both dates give the same result for every order date before 02 March 2027.

**Keep the comparison as "before the end date".** 01 April 2028 becomes the first run without the Old Boarder Rule, just as 02 March 2027 was. Making the end date inclusive would change the rule's meaning as well as its date.

**Update the 30OCT2026 change-log line.** REQ-001 says every reference, so line 205 changes too. The new change-log entry records the previous date, so the history is not lost.

**Edit the existing file.** Git holds the previous version, so the file is not renamed. The new change-log entry is labelled v11.

## Risks / Trade-offs

- [The program is released but a control table row still holds 02MAR2027] → Update the row in the same release, and confirm the logged `BOARDER_RULE_CUTOFF` afterwards.
- [Full runs for 2028 order dates cannot be tested now, because the rates for those years are not loaded] → Test the date boundary on the Section 1 step alone. Test full runs on a current order date, using the control table to put the end date on either side of it.
- [The S2P file loses its Old Boarder Rule columns on 01 April 2028, the same day new AGA rates apply] → Tell the S2P team the new date. The combined change makes that day's results harder to reconcile.
- [The v10 control table script is run after this release and adds the row with 02MAR2027] → Correct the date in that script before it is used in any other environment.

## Migration Plan

1. In each environment, with the program release, update the `boarder_rule_cutoff` row to 01APR2028. Where the row is missing, run the corrected v10 control table script instead.
2. Complete both before the run for order date 02 March 2027.
3. To roll back, set the row back to 02MAR2027. The program does not need to be restored.
