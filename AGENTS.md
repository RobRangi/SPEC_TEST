<!-- Verified 2026-12-24 against 7ce7a98. -->

# SPEC_TEST

A trial of spec-driven development tools on one production SAS program, `hsg_tenancy_income_changes_n_weeks_v10.sas`. It estimates Income Related Rent (IRR) for housing tenants and waitlist clients. Its S2P output raises tasks that staff process by hand, so a wrong row creates real work. Requirements are in `Requirement_*.md`, and BMAD planning output goes in `_bmad-output/`.

## Policy

- Do not hand-edit `.claude/skills/bmad*`, `.claude/skills/bmod*` or `_bmad/scripts/`. The BMAD installer owns them. Put overrides in `_bmad/custom/`.
- Do not change the arithmetic in `%hh_irr` unless the requirement asks for it. The code marks it as fixed to match production.

## Where things are

- Changing a business date, threshold, tolerance or mailbox: the `%default_param` calls in Section 1.
- Changing which cases raise a task: the `compare_irr` step in Section 10.
- Adding, renaming or retiring an output column: `column_spec` (S2P and history) and `supp_column_spec` (suppressed-records file) in Section 11.
- Finding any other step: the "STEPS IN THE PROGRAM" list in the file header. Search for the section banner instead of reading all 5,000 lines.

## Running and verifying

- The program cannot run from this repo. It needs SAS, the MSD libraries, and macros and formats defined elsewhere, such as `%sthp_transform`. There are no automated tests here.
- Never report a SAS change as tested. Say what you checked by reading, and list the DEV checks a person must run.
- Search the whole program for a value before and after changing it, including the header and change log.

## Conventions that differ from defaults

- Add a change-log entry to the file header for every program change, latest first, with the date, author, ticket and what changed. State whether any calculation changes.
- Add new settings with `%default_param` and check them in `%validate_parameters`. Do not put literals in later sections.
- Give each new macro the header block the others use: `MACRO NAME`, purpose, parameters.
- Start log messages with `NOTE:`, `WARNING:` or `ERROR:`, then the macro name in square brackets.

## Known pitfalls

- `HSGDAY.CONTROL_TABLE` overrides every `%default_param` value. Changing the default alone may do nothing, so also state which control-table row must change in each environment.
- `boarder_rule_cutoff` is exclusive: the Old Boarder Rule is active only before that date. 02 March 2026 is a different date, the start of the New Boarder Rule.
- When `boarder_rule_cutoff` passes, the `OB` columns drop out of both output files. Tell the person when a change affects this.
- Do not put a semicolon inside header or change-log text. It ends the SAS comment early and has broken this file before.
- Keep new column titles under 120 characters, using only letters, digits, spaces and underscores. Other characters stop the run.
- Keep the S2P dataset name to 25 characters or fewer, because staging adds a prefix and date.
- Never send suppressed rows to the S2P mailbox. S2P raises a task for every row it receives.
