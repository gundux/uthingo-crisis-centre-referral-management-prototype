# Project Overview

## Background

Uthingo Crisis Centre is a non-profit organisation in Durban providing crisis intervention, psychosocial first aid, emergency accommodation and social work services to people affected by gender-based violence, domestic abuse and community trauma. Call takers, intake officers and volunteer counsellors record client information on paper log books, lever-arch files, spreadsheets and word documents.

The project was completed by **Bright Tech**, a six-member team of third-year Bachelor of Information Technology (Business Systems) students at IIE Rosebank College, Durban, as the Work Integrated Learning 3 (WIL3) module project. The team worked with the centre's director as workplace mentor and with an academic supervisor. The project ran from September to mid-November 2026.

## Problem statement

The centre needs a simple, affordable and secure way to manage client intake, referrals and follow-up so that sensitive information is protected, continuity of support improves and staff are not burdened with unnecessary administration.

The process analysis found that the manual approach can lead to duplicate or missing files, missed follow-ups, and exposure of sensitive information. Details are in [gap-analysis.md](gap-analysis.md).

## Objectives

The project set six objectives (summarised from the project plan):

1. Confirm the target process and boundaries, and complete a validated AS-IS process diagram.
2. Document 5–8 evidence-based gaps, including information-security and POPIA risks.
3. Produce 8–12 prioritised functional and non-functional requirements using MoSCoW.
4. Develop one or two solution options that fit the centre's constraints and recommend one.
5. Run a mini Request for Comments (mini-RFC) with the centre and record the feedback.
6. Submit the project report, individual contribution statements and portfolio of evidence.

## Scope

**In scope**
- One business process: client intake, case registration, triage, referral to external agencies, and follow-up.
- Organisational snapshot, stakeholder analysis and a SWOT analysis.
- AS-IS and TO-BE process models and a gap log covering operational, security and POPIA risks.
- Prioritised requirements (MoSCoW), solution options and a recommendation.
- A web prototype demonstrating the recommended approach using fictional data.

**Out of scope**
- Production deployment or live operation of any software.
- Purchasing hardware, licences or paid services.
- Accessing, copying, migrating or storing real client records.
- Native mobile app development and live integration with SAPS systems (explicitly excluded as "Won't Have").
- Other processes such as volunteer scheduling or donor management.

> **A note on the planning baseline.** The Task 2 planning documents (WBS, Gantt chart, project plan) were written around analysis and recommendation, and their scope statements say software development was out of scope at that stage. The Netlify prototype is a separate demonstrator that does not appear as a work package in the planning baseline. The planning diagrams in this repository are therefore presented as the original planning artefacts, unedited apart from the removal of personal names.

## Method

The team worked through six phases: project management and chartering, discovery with the host organisation, analysis (SWOT, AS-IS model, gap log), requirements and options (MoSCoW and option comparison), risk and security, and the mini-RFC with final submission.

## Solution options considered

| Criterion | Option A: Paper and Excel overhaul | Option B: uThingo Secure Care (Netlify) |
|---|---|---|
| People and usability | Familiar, but retains heavy manual entry | Guided three-step digital form |
| Process and efficiency | Bottlenecks during peak calls; manual tracking | Instant case ID, follow-up alerts |
| Technology and security | No access logging; vulnerable to loss and theft | Role-separated portals, logging and transport encryption proposed |
| Cost | R0 up front, high long-term inefficiency | Free hosting tier |

**Recommendation:** Option B. The report presents it as addressing all six logged gaps within a R0 budget. These are design-level claims. The prototype demonstrates the interface only, and a production version would need independent security and compliance review (see [risk-and-security-considerations.md](risk-and-security-considerations.md)).

## Stakeholder feedback incorporated

The mini-RFC with the workplace mentor and academic supervisor produced three documented changes:
- A guaranteed intake time of under two minutes led to requirement REQ-01.
- Concern about load-shedding led to the hybrid paper-sync protocol (REQ-07).
- Emphasis on POPIA Section 22 breach notification led to stronger audit-logging and breach-procedure requirements.
