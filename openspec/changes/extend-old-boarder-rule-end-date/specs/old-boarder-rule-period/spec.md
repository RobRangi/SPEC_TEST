# Spec Delta

## Purpose

Defines how long the Old Boarder Rule estimate takes part in the IRR Income Report, and what the report does once that rule has ended.

## ADDED Requirements

### Requirement: Old Boarder Rule end date
The report SHALL treat the Old Boarder Rule as active when the order date is before the end date, and as ended when the order date is on or after it. The end date SHALL be 01 April 2028 unless the control table supplies another.

#### Scenario: Previous end date no longer ends the rule
- **WHEN** the report runs for order date 02 March 2027 with no end date in the control table
- **THEN** the Old Boarder Rule is active

#### Scenario: Last active day
- **WHEN** the report runs for order date 31 March 2028 with no end date in the control table
- **THEN** the Old Boarder Rule is active

#### Scenario: End date reached
- **WHEN** the report runs for order date 01 April 2028 with no end date in the control table
- **THEN** the Old Boarder Rule has ended

#### Scenario: Control table supplies the end date
- **WHEN** the control table holds an end date that is effective on the extract date
- **THEN** the report uses the control table date, whatever the program default is

### Requirement: Task suppression under the Old Boarder Rule
The report SHALL raise no task for a review case when the Old Boarder Rule is active and the Old Boarder Rule estimate minus the current IRR is within the materiality window. Once the rule has ended, that estimate SHALL NOT suppress a task.

#### Scenario: Match while the rule is active
- **WHEN** the rule is active and only the Old Boarder Rule estimate is within the window of the current IRR
- **THEN** no task is raised and the case is recorded as suppressed with reason `OT_OB`

#### Scenario: Match after the rule has ended
- **WHEN** the rule has ended and only the Old Boarder Rule estimate is within the window of the current IRR
- **THEN** the case is not suppressed by the materiality window

### Requirement: Old Boarder Rule output columns
The report SHALL include the Old Boarder Rule columns in the S2P file and the suppressed-records file while the rule is active, and SHALL omit them once it has ended.

#### Scenario: Columns while the rule is active
- **WHEN** the report runs while the rule is active
- **THEN** both files contain the column "Estimated IRR Old Boarder Rule Old Threshold"

#### Scenario: Columns after the rule has ended
- **WHEN** the report runs after the rule has ended
- **THEN** neither file contains a column for the Old Boarder Rule

### Requirement: New Boarder Rule has no end date
The report SHALL calculate and compare the New Boarder Rule estimates on every run, whether or not the Old Boarder Rule has ended.

#### Scenario: New rule after the old rule ends
- **WHEN** the report runs for order date 01 April 2028 or later
- **THEN** the New Boarder Rule estimates are calculated, compared with the current IRR and included in the output
