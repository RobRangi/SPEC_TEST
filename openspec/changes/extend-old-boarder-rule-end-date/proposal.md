# Proposal

## Why

The IRR Income Report stops comparing against the Old Boarder Rule from 02 March 2027. Some clients had their IRR recalculated under the Old Boarder Rule after the New Boarder Rule began on 02 March 2026, so that comparison is still needed for longer. REQ-001 (`Requirement_01.md`) moves the end date to 01 April 2028.

## What Changes

- The default Old Boarder Rule end date moves from 02 March 2027 to 01 April 2028.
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
- **Control table**: a `boarder_rule_cutoff` row in `HSGDAY.CONTROL_TABLE` overrides the default. If one holds 02MAR2027, the code change has no effect until that row is updated. The table is not in this repository, so this must be checked in each environment.
- **Outputs**: the S2P file, the suppressed-records file and the `HSGDAY` history table keep their current columns until 31 March 2028.
- **Timing**: must be in production before the run for order date 02 March 2027.
