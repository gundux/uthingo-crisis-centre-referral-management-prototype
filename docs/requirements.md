# Requirements

Twelve requirements were baselined using the MoSCoW framework (Must, Should, Could, Won't). Acceptance hints are the **targets** set in the project, not measured results.

## Must have

| ID | Requirement | Category | Acceptance hint |
|---|---|---|---|
| REQ-01 | Guided three-step web intake form | Functional | Form completion under 120 seconds during crisis calls |
| REQ-02 | Pseudonymous case ID generation | Privacy / Security | Unique IDs (e.g. UT-1048) generated automatically; real names hidden from main views |
| REQ-03 | Role-based access control (RBAC) | Security | Workers see assigned cases only; administrators oversee operations |
| REQ-04 | Immutable activity audit trail | Compliance | Logs staff ID, timestamp, action and record ID for every view or edit, without logging sensitive text |

## Should have

| ID | Requirement | Category | Acceptance hint |
|---|---|---|---|
| REQ-05 | Automated follow-up flags | Functional | Dashboard highlights overdue follow-ups with priority sorting |
| REQ-06 | External referral status register | Functional | Tracks each referral from dispatched to accepted or declined |
| REQ-07 | Hybrid paper-sync protocol | Operational | Paper intake allowed during load-shedding; synced to the digital registry within 24 hours |

## Could have

| ID | Requirement | Category | Acceptance hint |
|---|---|---|---|
| REQ-08 | Anonymised service export reports | Reporting | Aggregated outcome statistics for donors without client identities |
| REQ-09 | Automated SMS safety reminders | Functional | Optional appointment reminders through a secure gateway |
| REQ-10 | Multi-language intake fields | Usability | Labels in English, isiZulu and isiXhosa |

## Won't have (this phase)

| ID | Requirement | Reason |
|---|---|---|
| REQ-11 | Custom mobile app development | Avoids app-store licensing and maintenance costs |
| REQ-12 | Direct live SAPS integration | Legal restrictions, API unavailability and third-party cost |

## Non-functional themes

Drawn from the project constraints and security principles:
- **Confidentiality:** minimum-necessary data, pseudonymous identifiers, least-privilege access.
- **Usability:** must not slow intake during a crisis call; simple enough for non-technical staff.
- **Availability:** a defined fallback during power outages.
- **Cost:** R0 budget, no paid licences, no new hardware.
- **Accountability:** access logging and a breach-response procedure.

## Prototype coverage

The prototype demonstrates the interface for the Must and Should requirements using fictional data. It does not enforce REQ-03 or REQ-04: sign-in is not verified, and logging is not tamper-proof. See [prototype.md](prototype.md).
