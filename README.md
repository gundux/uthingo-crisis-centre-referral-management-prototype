# Uthingo Crisis Centre: Referral Follow-Up Prototype

An academic IT Business Systems project exploring a digital client intake, referral and follow-up management prototype for an NGO, with a focus on process improvement, information management and data protection.

**Live demo (fictional data only):** https://uthingo-crisis-center.netlify.app/
**Status:** Academic prototype. Not a production system, and not certified as POPIA compliant or independently security tested.

---

## 1. Introduction

Uthingo Crisis Centre is a non-profit organisation in Durban that provides crisis intervention, psychosocial first aid, emergency accommodation and social work services to people affected by gender-based violence, domestic abuse and community trauma.

This project was completed as the Work Integrated Learning (WIL3) project for the **Bachelor of Information Technology (Business Systems)** at IIE Rosebank International, Durban. It was delivered by **Bright Tech**, a six-member student team, and covers analysis of the centre's client intake, referral and follow-up process, a set of prioritised requirements, a recommended solution, and a working web prototype that demonstrates the proposed approach with fictional data.

## 2. Objectives

- Document the current (AS-IS) intake, triage, referral and follow-up process and validate it with the host organisation.
- Identify operational, information-security and privacy gaps in that process.
- Produce prioritised functional and non-functional requirements using MoSCoW.
- Compare solution options and recommend one that fits a R0 budget and non-technical users.
- Demonstrate the recommended approach in a web prototype using fictional data only.
- Keep client confidentiality central to every design and project-handling decision.

## 3. The problem

From the project's process analysis, staff at the centre record client information on paper log books, lever-arch files, spreadsheets and word documents, and send referrals by telephone or email. Six gaps were logged:

| ID | Area | Gap | Severity (as rated in the project) |
|---|---|---|---|
| GAP-01 | Demographic intake | Client information held on paper and unsecured spreadsheets | Critical |
| GAP-02 | Case file logging | No central case ID, so duplicate or incomplete records | High |
| GAP-03 | Counsellor handoff | Handwritten notes lost, illegible or delayed | High |
| GAP-04 | External referral dispatch | Referral data sent over unsecured channels with no delivery or acceptance tracking | Critical |
| GAP-05 | Follow-up tracking | Follow-up relies on staff memory and desk notes | High |
| GAP-06 | Management reporting | No visibility of workload or de-identified outcomes; no breach-response process | High |

Full detail: [docs/gap-analysis.md](docs/gap-analysis.md).

## 4. Proposed solution

The recommended option (Option B in the project report) is a lightweight, serverless web application, **uThingo Secure Care**, hosted on Netlify's free tier, with two role-separated portals (Administrator and Worker). The design ideas were:

- A guided three-step intake form (basic details, triage, review and save), with a target of under two minutes per intake.
- Pseudonymous case IDs (for example `UT-1048`) so that client names stay out of dashboards and reports.
- Role-based access: workers see assigned cases, administrators oversee operations.
- A follow-up dashboard that flags overdue check-ins.
- A referral register tracking each referral from dispatched to accepted or declined.
- An activity audit trail recording who did what, without logging case content.
- A paper-backup procedure for load-shedding, with sync to the digital record within 24 hours.

> **Proposed vs implemented.** The list above is the *proposed* solution described in the project documents. The prototype demonstrates the interface and workflows with fictional data. It does **not** enforce authentication, store data on a server, or implement encryption or tamper-proof logging. See [docs/prototype.md](docs/prototype.md) for exactly what the demo does and does not do.

## 5. My contribution

I was the **Student Lead and Report Lead** for the final consolidated submission, and the **Risk & Security Lead** in the six-member team.

| Area | What I did |
|---|---|
| Team leadership | Led the six-member Bright Tech team through to the final submission. |
| Consolidated report | Authored and compiled the consolidated project report. |
| Strategic and risk analysis | SWOT analysis and POPIA-related risk analysis. |
| Information security | Security requirements, data-handling rules and the information-security and privacy risk register. |
| Project planning | Work Breakdown Structure, Gantt chart schedule and risk register. |
| Process modelling | Developed the AS-IS and TO-BE process diagrams with the team. |
| Prototype | Built and deployed the Netlify prototype using Netlify's AI-assisted development tools (see below). |

**How the prototype was built.** I specified the requirements and user flows and used Netlify's AI-assisted development tools to generate and deploy the prototype. I directed the build, reviewed the result and published it. I have not listed a programming language or framework here, because I have not yet documented the generated code. Please treat my programming experience as introductory (see my CV), not as the output of this project.

**Teamwork.** Stakeholder engagement, requirements baselining and several other deliverables were shared across the team. This repository presents the project as a group effort and does not claim sole ownership of any team deliverable.

## 6. Technologies and tools

| Area | Tools |
|---|---|
| Hosting | Netlify (free tier) |
| Prototype development | Netlify's AI-assisted development tools |
| Process modelling and diagrams | Flowchart (swimlane) diagrams |
| Planning | WBS, Gantt chart, RACI, risk registers |
| Collaboration | Microsoft Teams / OneDrive |

Programming languages and frameworks used in the generated prototype are not listed because they have not yet been verified from the source.

## 7. Prototype features

What can be seen at the live demo without signing in:

- A landing page with separate **Administrator** and **Worker** portals.
- A clear *DEMO ENVIRONMENT – all records are fictional* banner on every page.
- Invitation-only account model described (no public registration).
- Stated privacy principles: minimum necessary data, least-privilege access, activity logged by staff member, action and record rather than by case content.
- Emergency contact numbers in the footer.

Inside the demo workspace, the prototype shows (with fictional data) the guided intake flow, a case list identified by case ID, follow-up and referral tracking, and an activity log view.

**Limitation:** the preview build does not verify credentials. Any well-formed email and password opens the fictional demo workspace, so role separation is a demonstration of the interface and not an enforced security control.

## 8. Process diagrams

Names of individuals have been replaced with roles in these images.

### AS-IS process: current state

![AS-IS process diagram](diagrams/as-is-process.png)

A swimlane flowchart of the centre's current manual process across four lanes (client, intake staff, counsellor, referral partner). Numbered markers show where each of the six gaps occurs.

### TO-BE process: proposed state

![TO-BE process diagram](diagrams/to-be-process.png)

The proposed future-state process using the prototype. Each marker shows whether a gap is addressed or only partly addressed. For example, breach response and secure transmission of referrals to partners are not covered by the prototype.

## 9. Screenshots

<!-- Add genuine screenshots of the demo workspace here, then delete this comment:
![Landing page](screenshots/landing-page.png)
-->
Screenshots of the demo workspace (fictional data) are available on request. You can also explore the live demo directly.

## 10. Documentation

| Document | What it covers |
|---|---|
| [Project overview](docs/project-overview.md) | Background, objectives, scope, method, options and recommendation |
| [Stakeholder analysis](docs/stakeholder-analysis.md) | Stakeholder groups, interests, concerns, power/interest |
| [Gap analysis](docs/gap-analysis.md) | AS-IS stages, gap log and how the TO-BE process responds |
| [Requirements](docs/requirements.md) | 12 MoSCoW requirements with acceptance hints |
| [Risk and security considerations](docs/risk-and-security-considerations.md) | POPIA-related risks, security principles, prototype limitations |
| [Project planning](docs/project-planning.md) | WBS, Gantt, milestones, roles and deliverables |
| [Prototype](docs/prototype.md) | What the prototype is, how it was built, what it does and does not do |

## 11. Lessons learned

- **Business analysis:** moving from observation to a validated gap log, then to prioritised requirements that trace back to those gaps.
- **Process modelling:** using swimlane diagrams to make a manual process visible and show exactly where risk sits.
- **IT risk management:** scoring risks on likelihood and impact, assigning owners and reviewing the register on a regular cycle.
- **Information security awareness:** applying least privilege, minimum necessary data and pseudonymisation to a setting where confidentiality is a safety issue.
- **Requirements analysis:** using MoSCoW to keep scope realistic for a R0 budget and non-technical users.
- **Team collaboration:** coordinating six people, a workplace mentor and an academic supervisor against fixed deadlines.
- **Technical delivery and honest scoping:** AI-assisted tools can produce a convincing demo quickly. The harder and more important lesson was keeping a clear line between what a demo shows and what a production system must actually enforce.

## 12. Disclaimer

This is an **academic prototype**. It is not a certified or production-ready case-management system. No real client or survivor data was collected, viewed or stored, and the demo must never be used with real client information. Nothing here is a claim of POPIA compliance or of production-level security. Statements about POPIA reflect the team's academic analysis and should be reviewed by a qualified professional before any real-world use.

## 13. Copyright and use

This was a group academic project. No open-source licence has been applied. All rights are reserved by the project team. Please contact me before reusing any material.
