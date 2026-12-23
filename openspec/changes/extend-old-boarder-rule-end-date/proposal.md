# Proposal

## Why

The IRR Income Report stops comparing against the Old Boarder Rule from 02 March 2027. Some clients had their IRR recalculated under the Old Boarder Rule after the New Boarder Rule began on 02 March 2026, so that comparison is still needed for longer. REQ-001 (`Requirement_01.md`) moves the end date to 01 April 2028.

## What Changes

- The `boarder_rule_cutoff` value in the control table moves from 02MAR2027 to 01APR2028. This is the value the report uses today, so it is the change that takes effect.
- The program's default Old Boarder Rule end date, used only when the control table has no value, moves from 02 March 2027 to 01 April 2028.
- For order dates from 02 March 2027 to 31 March 2028, the report keeps suppressing tasks for cases whose current IRR matches the Old Boarder Rule estimate, and keeps the Old Boarder Rule columns in its output. Today both would stop on 02 March 2027.
- Program comments and the change log are brought into line with the new date.

Not changing: any IRR calculation, the -1 to +4 dollar window, the New Boarder Rule, and results for order dates before 02 March 2027.

## Capabilities

### New Capabilities

- `old-boarder-rule-period`: how long the Old Boarder Rule estimate takes part in the IRR Income Report, and what stops when it ends. No specs exist yet, so this records the existing behaviour with the new date.

### Modified Capabilities

None.

## Impact

- **Code**: `hsg_tenancy_income_changes_n_weeks_v10.sas`. The date appears twice: the `boarder_rule_cutoff` default (line 328) and a change-log line (line 205).
- **Control table**: the DEV copy of `HSGDAY.CONTROL_TABLE` has a `boarder_rule_cutoff` row holding 02MAR2027, effective 01JAN1900 to 31DEC9999. It overrides the program default, so changing the program alone would have no effect. The v10 control table script, which adds this row with the old date, had not been run in DEV until this change was tested, so other environments may have no row yet. Each one must end up with 01APR2028, or with no row. Only the DEV copy has been seen.
- **Outputs**: the S2P file, the suppressed-records file and the `HSGDAY` history table keep their current columns until 31 March 2028.
- **Timing**: both changes must be in production before the run for order date 02 March 2027.
