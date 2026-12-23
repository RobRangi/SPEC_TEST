# Tasks

## 1. Change the end date

- [x] 1.1 Change the `boarder_rule_cutoff` default from `02MAR2027` to `01APR2028` in `hsg_tenancy_income_changes_n_weeks_v10.sas`. Verify the diff shows no other executable line changed.
- [x] 1.2 Change the date in the 30OCT2026 change-log line to `01APR2028`, and add a v11 entry citing REQ-001, the previous date and the new date. Verify `02MAR2027` appears only in the v11 entry, and that no semicolon falls inside the comment text.
- [ ] 1.3 Update the `boarder_rule_cutoff` row in the DEV `HSGDAY.CONTROL_TABLE` from `02MAR2027` to `01APR2028`, leaving its effective and expiry dates alone. Verify exactly one row changed and the next run logs `BOARDER_RULE_CUTOFF=01APR2028`.

## 2. Test in DEV

- [x] 2.1 Run the Section 1 end-date step alone for order dates 20270301, 20270302, 20280331 and 20280401. Verify `ob_active` is 1, 1, 1 and 0.
- [ ] 2.2 Run the full program for a current order date before and after both changes. Verify PROC COMPARE finds no differences in the main extract, the S2P feed or the suppressed records.
- [ ] 2.3 Run the full program with the control table row temporarily set to the day after the order date. Verify the Old Boarder Rule columns are in both files and `OT_OB` suppression still applies.
- [ ] 2.4 Repeat with the row set to the order date. Verify the Old Boarder Rule columns are gone from both files, no row has reason `OT_OB`, and the New Boarder Rule estimates are unchanged. Set the row back to `01APR2028` afterwards.

## 3. Prepare the release

- [x] 3.1 Change the end date in the v10 control table script from `02MAR2027` to `01APR2028`, so that running it cannot bring the old date back. Verify the script no longer contains `02MAR2027`.
- [ ] 3.2 For each remaining environment, including production, query `HSGDAY.CONTROL_TABLE` for `boarder_rule_cutoff`. If the row is missing, plan to run the corrected v10 script. If it holds `02MAR2027`, plan to run the row update. Verify the plan for each environment is recorded with the release.
- [ ] 3.3 Tell the S2P team the Old Boarder Rule columns now stay until 31 March 2028. Verify they have acknowledged it.

## Workflow follow-up

- After release, confirm the production log shows `BOARDER_RULE_CUTOFF=01APR2028`.
- Archive the change once it is live.
