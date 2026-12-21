# Gap Analysis

## AS-IS process (current state)

The process was modelled as six sequential stages and validated with the centre's workplace mentor.

1. **Initial contact:** a person calls, walks in or is referred. Frontline staff greet the person and check immediate safety.
2. **Data recording:** details are written on paper forms or entered in an unencrypted spreadsheet.
3. **Immediate triage:** urgent cases are escalated; others go to a counsellor.
4. **Counsellor assessment:** the counsellor reads paper notes, opens a case file and begins support.
5. **Partner referral dispatch:** client information is emailed or phoned to shelters, clinics or SAPS units.
6. **Follow-up and closure:** follow-ups and closures are logged on paper calendars or notes.

![AS-IS process diagram](../diagrams/as-is-process.png)

## Validated gap log

| ID | Touchpoint | Defect | Exposure | Severity |
|---|---|---|---|---|
| GAP-01 | Demographic intake | Information held on paper and unsecured spreadsheets | Risk of unauthorised disclosure of special personal information (POPIA s19, as cited in the report) | Critical |
| GAP-02 | Case file logging | No central case ID; duplicates and incomplete histories | Data-integrity risk; affects continuity of care | High |
| GAP-03 | Counsellor handoff | Handwritten notes lost, illegible or delayed | Clients may have to re-tell traumatic accounts | High |
| GAP-04 | External referral dispatch | Referral data sent by unsecured messaging or personal email; no delivery or acceptance tracking | Third-party transmission without secure channel or audit trail (POPIA s20, as cited) | Critical |
| GAP-05 | Follow-up tracking | Follow-up relies on workers' memory and desk notes | Client-safety risk: vulnerable clients not monitored after intake | High |
| GAP-06 | Management reporting | No visibility of workload or de-identified statistics; no breach-response process | Cannot identify or report security incidents (POPIA s22, as cited) | High |

*POPIA section references are taken from the project report. They should be checked against the Act before being relied on.*

## TO-BE process (proposed state) and how it responds

![TO-BE process diagram](../diagrams/to-be-process.png)

| Gap | Response in the TO-BE model | Coverage |
|---|---|---|
| GAP-01 | One guided intake form with minimum-necessary identifiers and a staff-only registry | Addressed (design) |
| GAP-02 | Structured fields and a case ID make the registry the single source of truth | Addressed (design) |
| GAP-03 | Triage priority and assigned worker are captured at intake and travel with the record | Addressed (design) |
| GAP-04 | Referral register tracks agency, date and status; **secure transmission to partners is not demonstrated** | Partly addressed |
| GAP-05 | Follow-up schedule with date and action; dashboard shows follow-ups due | Addressed (design) |
| GAP-06 | Status trail added; **breach response (POPIA s22) is not covered by the prototype** | Partly addressed |

The TO-BE diagram carries a note that it was still to be confirmed with the centre at the time it was produced, and that implementation would need access control, encryption, audit logging and a breach-response procedure.
