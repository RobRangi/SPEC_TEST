# REQ-001: Move the Old Boarder Rule end date

**Change**

Change every reference of the Old Boarder Rule end date from 02 March 2027 to 01 April 2028.

**Background**

Boarder and Rent contributions originally came from CURAM. They were sourced from the CURAM Evidence Descriptor tables using a set of business rules.

On 02 March 2026, a policy change added a second source, TENTI, from the SWIFTT system. As a safeguard, the system falls back to the CURAM contribution when TENTI has none.

The change created two rules, which set the source of a contribution by date:

| Rule | Source | Contribution date | End of Rule date |
|---|---|---|---|
| Old Boarder Rule | CURAM | Before 02 March 2026 | 01 April 2028 |
| New Boarder Rule | TENTI | On or after 02 March 2026 | No end date |

**Reason**

The original change ended the Old Boarder Rule on 02 March 2027. Some clients had their IRR recalculated under the Old Boarder Rule but after the New Boarder rule was introduced, so we are extending the Old Boarder rule end date to 01 April 2028.
