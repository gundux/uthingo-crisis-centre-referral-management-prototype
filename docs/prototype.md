# Prototype: uThingo Secure Care

**Live demo:** https://uthingo-crisis-center.netlify.app/

> **DEMO ENVIRONMENT.** All records are fictional. Do not enter real client or survivor information. The site is set not to be indexed by search engines.

## What it is

A web prototype of the recommended solution, hosted on Netlify's free tier. It demonstrates the proposed look, flow and information model for client intake, referral tracking and follow-up. It was created to help stakeholders understand the proposal. It is not a working case-management system.

## How it was built

The prototype was built and deployed by me using Netlify's AI-assisted development tools. I defined the requirements and user flows from the project analysis, directed the generation and revision of the interface, and published the result to Netlify.

The programming languages and frameworks in the generated code have not been documented here. This page will be updated once the deployed source has been reviewed.

## What the demo shows

- Landing page with separate Administrator and Worker sign-in portals.
- Invitation-only account model (no public registration).
- A guided three-stage intake flow.
- Cases identified by pseudonymous case ID rather than by name.
- Follow-up and referral tracking.
- Anonymised-reporting and activity-log views.
- Stated privacy principles: minimum necessary data, least-privilege access, activity logged by staff member, action and record.

## What the demo does not do

- **It does not verify sign-in.** The preview build accepts any well-formed email and password and opens the fictional workspace. Credentials are not checked, sent or stored.
- It does not store client data on a server.
- It does not encrypt stored data or keep tamper-proof audit logs.
- It does not securely transmit referrals to partner agencies.
- It has not been security tested or reviewed for POPIA compliance.

Role-based access, audit logging and breach response are therefore **design proposals** shown through the interface, not enforced controls.

## Project-documentation claims that go beyond the prototype

Some project documents (written for the academic submission) describe the proposed system in stronger terms than the prototype supports, for example around encryption, tamper-proof logging and compliance. In this repository those statements should be read as design goals for a future production system.

## Source code

The deployed source is not currently included in this repository. If it is added later it would live in a `prototype/` folder with a note on how to run it.
