# Risk and Security Considerations

This is the area I led as Risk & Security Lead. It covers how the project protected sensitive information while it was being carried out, the risks identified for a future system, and what the prototype does and does not provide.

## 1. Context

The centre works with people who may be vulnerable. A disclosure of a client's identity or location can cause real harm. The project therefore treated privacy as a safety issue as well as a legal one.

## 2. How the project itself handled data

Data-handling rules adopted by the team:
- No real client records, names or case details were collected, viewed, copied or stored.
- Only fictional or anonymised examples were used.
- Project files were kept in a controlled shared workspace. Messaging apps were for logistics only.
- Internal information was summarised or redacted in documents in line with POPIA and the institution's confidentiality expectations.
- A suspected disclosure was to be reported the same day and the material not forwarded.

## 3. Security principles applied to the proposed design

| Principle | Application |
|---|---|
| Confidentiality | Pseudonymous case IDs; names kept out of dashboards and reports |
| Integrity | Distinguish confirmed facts from assumptions; validate the process with the centre |
| Availability | The solution must not make intake harder during a crisis call; paper fallback during outages |
| Least privilege | Workers limited to assigned cases; management functions for administrators only |
| Encryption and access logging | Treated as requirements for any option that stores client information |
| Safe sharing | No identifiable client information through chat or personal email |

## 4. Information security and privacy risk register (summary)

Risks were scored as likelihood × impact (each 1–5).

| ID | Risk | Rating | Main control |
|---|---|---|---|
| R9 | A team member handles or exposes real client data during analysis | 10 (High) | No real records; fictional samples only; restricted folder access |
| R10 | Confidential material shared over WhatsApp or personal email | 16 (High) | Links in the controlled workspace; messaging for logistics only |
| R11 | A proposed solution creates unprotected copies of sensitive records | 15 (High) | Compare options on exposure, storage and access control; no photo scans |
| R12 | Recommended tools store data outside South Africa or lack access control or audit trail | 12 (High) | Check data location, access control and logging; make them Must-have requirements |
| R13 | No breach-response process at the centre | 15 (High) | Add a breach-response requirement; recommend a one-page incident procedure |

## 5. POPIA-related analysis

The gap log links the AS-IS weaknesses to three POPIA areas cited in the project report: safeguards for personal information (s19), transmission to third parties (s20) and notification of security compromises (s22). This is an academic analysis. It is not legal advice, and the section references should be confirmed against the Act.

## 6. What the prototype does and does not provide

| Topic | Status in the prototype |
|---|---|
| Fictional data only | Yes, with a demo banner on every page |
| Role-separated portal screens | Interface demonstration only |
| Sign-in verification | **Not enforced.** Any well-formed email and password opens the demo workspace |
| Server-side storage of client data | **None.** No real data is stored |
| Encryption of stored data | Not implemented |
| Tamper-proof audit logging | Not implemented |
| Secure referral transmission to partners | Not demonstrated |
| Breach-response procedure | Not covered |
| Independent security testing | Not performed |

## 7. What a production system would need

Before any real use, the centre would need at least: real authentication with multi-factor options, enforced server-side authorisation, encryption in transit and at rest, a tamper-evident audit log, a reviewed data-hosting location, a breach-response procedure, a documented lawful basis and retention policy, independent security testing and review by a qualified POPIA professional.

## 8. Statement on compliance

The project does **not** claim POPIA compliance for the prototype. It identifies POPIA-related risks and proposes design principles intended to reduce them.
