# 🌍 University of Dubai — Short Research Visits System (SRVS)
## Product Requirements Document · v1.0

---

> **Document Status:** Draft — For Review  
> **Version:** 1.0  
> **Date:** May 2026  
> **Prepared by:** Research Affairs  
> **Audience:** IT Dept  
> **Classification:** Confidential — Internal Use Only

---

## 📋 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Current-State Analysis](#2-problem-statement--current-state-analysis)
3. [Goals & Success Metrics](#3-goals--success-metrics)
4. [Stakeholders & User Roles](#4-stakeholders--user-roles)
5. [System Architecture Overview](#5-system-architecture-overview)
6. [Functional Requirements](#6-functional-requirements)
   - 6.1 [Module 1: Authentication & Profile Management](#61-module-1-authentication--profile-management)
   - 6.2 [Module 2: Research Visit Application Form](#62-module-2-research-visit-application-form)
   - 6.3 [Module 3: Eligibility & Department Quota Engine](#63-module-3-eligibility--department-quota-engine)
   - 6.4 [Module 4: Approval Workflow](#64-module-4-approval-workflow)
   - 6.5 [Module 5: Dashboard & Analytics](#65-module-5-dashboard--analytics)
7. [Post-Visit Compliance & Reminder Module](#7-post-visit-compliance--reminder-module)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [GitHub Repository Structure](#9-github-repository-structure)
10. [Implementation Roadmap](#10-implementation-roadmap)
11. [Core Data Model](#11-core-data-model-entity-overview)
12. [UI/UX Design Guidelines](#12-uiux-design-guidelines)
13. [Creative & AI Enhancement Suggestions](#13-creative--ai-enhancement-suggestions)
14. [Risks & Mitigations](#14-risks--mitigations)
15. [Acceptance Criteria for Go-Live](#15-acceptance-criteria-for-go-live)
16. [Glossary](#16-glossary)
17. [Document Sign-Off](#17-document-sign-off)

---

## 1. Executive Summary

The University of Dubai (UD) currently manages faculty **Short Research Visits** — summer research stays at reputable international universities — entirely through **unstructured email correspondence**. A faculty member emails a Dean, who manually relays the request onward; there is no standard form, no enforced supporting-document checklist, no tracking of departmental participation limits, and no system to follow up on a faculty member's obligations after they return. Approvals, rejections, and silence are all communicated informally, with no audit trail.

The **Short Research Visits System (SRVS)** is a purpose-built, web-based platform that digitises and governs this entire lifecycle — from the faculty member's initial application, through a four-tier approval chain (Dean → Director of Research → VP of Academic Affairs → University President), to automated post-visit obligation tracking and reminders that ensure faculty members fulfil their reporting and publication commitments on time.

> **Strategic Objective:** Replace an ad-hoc, email-based process with a governed digital workflow that automatically enforces the Short Research Visits Policy (eligibility rules, the 25% departmental participation cap, and post-visit obligations), reduces approval turnaround to within faculty members' mandatory one-month notice window, and gives leadership full visibility into research mobility activity across the university.

---

## 2. Problem Statement & Current-State Analysis

### 2.1 Current Workflow Pain Points

- Faculty members submit free-form emails to their Dean with no standard structure, often missing required attachments (invitation letter, research proposal, visit plan, research profile, collaborator bio).
- There is no system enforcing the policy's eligibility rules — probationary status, resignation notice, or the **25% departmental participation cap** are checked manually, inconsistently, or not at all.
- The approval chain (Dean → Director of Research → VP of Academic Affairs → President) happens through manual email forwarding, with no visibility into where a request currently sits or how long it has been pending.
- Nothing tracks whether a faculty member who participated in a previous year actually demonstrated publication progress — a precondition for reapplying under the policy.
- **There is no mechanism to remind faculty members of their post-visit obligations** (progress report, research seminar presentation, publication proof) once they are back at UD — this is the single most frequently missed part of the process today.
- Deans have no visibility into how many of their faculty are concurrently away, risking breaches of the departmental absence ratio.
- No historical record exists for accreditation reporting (e.g., demonstrating faculty research mobility and output to QS, THE, or institutional review bodies).

---

## 3. Goals & Success Metrics

### 3.1 Primary Goals

1. Eliminate the email-based application and approval process entirely.
2. Digitise and enforce every eligibility rule in the Short Research Visits Policy automatically at the point of application (probation, resignation notice, departmental 25% cap, prior-year publication compliance).
3. Automate the four-stage sequential approval chain with in-system and email notifications, deep links, and SLA tracking.
4. Guarantee that **no faculty member forgets a post-visit obligation** through a structured, automated reminder system covering the progress report, the research seminar presentation, and the one-year publication requirement.
5. Give the Dean, Director of Research, VP of Academic Affairs, and President real-time visibility into pending requests, departmental participation levels, and compliance status.
6. Maintain a complete, auditable historical record of every application, approval decision, and post-visit outcome.

### 3.2 Success Metrics (KPIs)

| KPI | Baseline (Current Email Process) | Target (12 months post-launch) |
|---|---|---|
| Average approval cycle time (submission to President decision) | Untracked; often 3+ weeks | ≤ 10 working days |
| Applications missing a required document at first submission | ~50% (estimated) | < 5% |
| Departmental 25% cap violations | Unmonitored / manual | 0 — automatically blocked |
| Post-visit obligations completed on time (report, seminar, publication checkpoint) | Unmonitored — frequently missed | ≥ 90% |
| One-year publication compliance tracked and verifiable | Largely undocumented | 100% tracked, ≥ 80% compliant |
| Management reporting time (mobility & output statistics) | Several days, manual | Real-time, self-service |
| Faculty satisfaction with the application process | N/A | ≥ 4.2 / 5.0 |

---

## 4. Stakeholders & User Roles

### 4.1 Stakeholder Map

| Role | Access Level | Primary Responsibilities in SRVS |
|---|---|---|
| **Faculty Member** | Applicant | Submit research visit application, upload required documents, track request status, fulfil post-visit obligations and reminders. |
| **College Dean** | Approver — Level 1 | Review applications from own college, validate departmental quota and calendar conflicts, approve/reject/return, notify applicant of final outcome. |
| **Director of Research** | Approver — Level 2 | Assess application against the policy's research-quality criteria (Clause N), confirm research record and publication potential. |
| **VP of Academic Affairs (VPAA)** | Approver — Level 3 | Academic sign-off on all applications; mandatory explicit clearance for faculty in senior administrative roles (Clause K). |
| **University President** | Approver — Level 4 (Final) | Final binding approval or rejection, digital signature on the official approval letter. |
| **HR Department** | Data Feed / Observer | Supplies probation and resignation-notice status used by the eligibility engine; receives notification of approved leave for payroll/records continuity. |
| **System Administrator** | Admin | Manage users, roles, department headcounts, academic year/summer session configuration, notification templates, audit logs. |

---

## 5. System Architecture Overview

### 5.1 Technology Stack Recommendations

| Layer | Technology / Approach |
|---|---|
| **Frontend** | React.js (TypeScript) with Tailwind CSS. Responsive design supporting desktop and tablet. Role-based UI rendering. |
| **Backend** | Node.js / Express.js REST API, or Django (Python) — to be confirmed with IT team. |
| **Database** | PostgreSQL — relational model for application data, approval chains, departmental quota tracking, and audit logs. |
| **Authentication** | OAuth 2.0 / SAML 2.0 integration with existing UD Active Directory / Microsoft 365 SSO. MFA enforced for all approver roles. |
| **File Storage** | Supabase (or Azure Blob Storage) for uploaded documents (proposals, invitation letters, visit plans). Version-controlled with access logs. |
| **Email Service** | Microsoft Exchange integration or SendGrid for automated notification and reminder emails with deep-link tokens. |
| **Digital Signature** | DocuSign API integration (or Adobe Sign) for the President's binding signature on the final approval letter. |
| **HR Data Integration** | Scheduled (nightly) sync or API call to the HR/HRIS system for probation status, resignation-notice status, and department headcounts. |
| **Hosting** | Azure Government / on-premise UD data centre per institutional policy. TLS 1.3 in transit, AES-256 at rest. |
| **Version Control** | GitHub (private repository under UD organisation). GitFlow branching strategy. |
| **CI/CD** | GitHub Actions for automated testing, linting, and deployment pipelines. |

### 5.2 Architecture Note

> The system follows a **three-tier architecture**: (1) a React SPA served via CDN / Azure Static Web Apps, (2) a stateless REST API layer with JWT token validation, and (3) a PostgreSQL database with read replicas for dashboard and quota queries. Unlike a procurement-style system, SRVS has **no financial/PRF workflow** — visits are salary-continuation leave, not a funded expense — so the architecture is intentionally lighter, with the HR integration and the post-visit compliance scheduler being the most operationally critical components.

---

## 6. Functional Requirements

### 6.1 Module 1: Authentication & Profile Management

#### FR-AUTH-001 — Single Sign-On
Faculty and staff authenticate via UD's existing **Microsoft 365 SSO**. No separate password registration. All roles are provisioned by the System Administrator.

#### FR-AUTH-002 — Role-Based Access Control (RBAC)
- Each user holds exactly one primary role (see Section 4). Roles determine visible menus, accessible records, and available actions.
- Approvers see only applications currently at their stage.
- Faculty see only their own applications and post-visit task lists.
- HR-sourced eligibility data (probation, resignation status) is visible only to the System Administrator and surfaced as a pass/fail flag elsewhere — never as raw HR data to Deans or other approvers, to protect employee privacy.

#### FR-AUTH-003 — Faculty Profile Auto-Population
On first login, the system auto-populates the faculty profile from Active Directory/HR feed: full name, employee ID, college, department, academic rank, and — internally — probation/resignation/administrative-role flags used later by the eligibility engine.

---

### 6.2 Module 2: Research Visit Application Form

#### FR-APP-001 — Form Sections

| # | Section | Fields |
|---|---|---|
| **A** | Applicant Information | Full name (auto), Employee ID (auto), College (auto), Department (auto), Academic rank (auto), Submission date (auto). |
| **B** | Host Institution Details | Host university name, Country, City, World ranking tier (QS / THE / ARWU Top 200 — selectable, with "Other" option per policy preference, not a hard requirement), Confirmation that host has a program/policy for hosting international researchers (Yes/No + description), Facilities & resources to be provided (text + supporting document), Collaborator name (optional), Collaborator bio (upload, if applicable). |
| **C** | Visit Details | Visit type (Individual / Collaborative research), Planned start date, Planned end date, Duration (auto-calculated), Confirmation that the visit concludes by the date of reporting back to duty at UD. |
| **D** | Research Proposal & Output | Purpose of the visit / brief research proposal, Intended output of the visit, Updated research profile/CV (upload). |
| **E** | Eligibility Checklist | Auto-checked: Not on probation, Not on resignation notice, Departmental 25% cap not exceeded, Prior-year publication compliance satisfied (if applicable), Senior administrative role flag (informational — triggers mandatory VPAA clearance). **Any auto-fail blocks submission** with the specific policy clause cited. |
| **F** | Document Uploads | Detailed research visit plan covering the full duration (PDF, required), Invitation letter from the host institution signed by the relevant Department Head/Dean (PDF, required), Updated research profile/CV (PDF, required — mirrors Section D), Collaborator bio (PDF, required only if a collaborator is named). |
| **G** | Calendar & Coverage | Known College/UD calendar events (conferences, accreditation visits, etc.) during the requested period (text), Teaching/administrative coverage plan during absence (text). |

#### FR-APP-002 — Smart Validation
- Section E is computed automatically from the eligibility engine (see 6.3); faculty cannot override a "No" answer. Each failed condition shows the exact policy clause (e.g., *"Clause H — faculty on probation are not entitled to participate"*).
- The visit's start date must fall on or after the start of the UD summer session, and the end date must be on or before the faculty member's date of reporting back to duty (Clause C).
- All required uploads in Sections D and F must be present before the Submit button activates.
- Collaborative visits require the Collaborator Bio upload; individual visits hide that requirement.

#### FR-APP-003 — Minimum Notice Enforcement
Per Clause L, the system blocks submission if the requested visit start date is **less than 30 calendar days** away, displaying a live countdown ("You must submit at least 30 days before your visit start date — 18 days remaining until this deadline closes for your selected dates").

#### FR-APP-004 — Save as Draft
Faculty can save the form at any point and resume later. Drafts are retained for **90 days**, with reminder emails at 7 and 3 days before expiry.

#### FR-APP-005 — Application Reference Number
Upon submission, the system generates a unique reference number:

```
SRV-[YEAR]-[COLLEGE CODE]-[SEQUENTIAL NUMBER]
Example: SRV-2026-CB-0017
```

This reference appears on all screens, documents, and notification emails related to the request.

---

### 6.3 Module 3: Eligibility & Department Quota Engine

This module is the policy-enforcement core of SRVS and is what most directly replaces the judgment calls Deans currently make manually (and inconsistently) over email.

#### FR-ELIG-001 — Departmental 25% Cap Calculation
The system maintains, per department per academic year, a live ratio:

```
Department Participation % = (Faculty currently approved/active on a visit) ÷ (Total faculty headcount in department)
```

If a new application would push this ratio above **25%** (Clause D), the system blocks submission and notifies the faculty member that the department is at capacity, with an option to be placed on a **waitlist** that auto-notifies them if a slot opens (e.g., another faculty member withdraws).

#### FR-ELIG-002 — HR Eligibility Feed
A nightly (or on-demand) sync with the HR system supplies each faculty member's **probation status** and **resignation-notice status**. Faculty in either state are automatically blocked from starting a new application, citing Clauses H and I respectively. The System Administrator can apply a logged manual override only in exceptional, documented cases.

#### FR-ELIG-003 — Prior-Year Publication Compliance Check
Before allowing a new application, the system checks whether the faculty member participated in a Short Research Visit in the prior cycle. If so, it verifies that the post-visit publication-progress obligation (see Section 7) was marked **compliant** by the Director of Research. If not, the application is blocked per Clauses G and J until compliance is resolved or an administrative exception is logged.

#### FR-ELIG-004 — New-Applicant Priority Flag
Per Clause J ("priority is given to new applicants"), when a department is near its quota cap, the system visually flags **first-time applicants** with a "Priority" badge in the Dean's and Director of Research's review queues. This is advisory only — it does not auto-reject repeat, policy-compliant applicants.

#### FR-ELIG-005 — Senior Administrator Clearance Flag
If the faculty member's profile indicates a senior administrative role (e.g., Dean, Associate Dean, Department Chair), the system flags the application and inserts a mandatory **"Administrative Responsibility Clearance"** checkbox at the VPAA stage that must be explicitly checked before approval can proceed, per Clause K.

---

### 6.4 Module 4: Approval Workflow

#### FR-WF-001 — Approval Chain Sequence

| Stage | Approver | SLA Target | Actions Available |
|---|---|---|---|
| **1** | College Dean | 3 working days | Approve, Reject, Return to faculty with comments, Request additional information. Dean's screen surfaces the live departmental quota gauge and any calendar-conflict notes from Section G. |
| **2** | Director of Research | 3 working days | Approve, Reject, Return with comments. Assessment is structured against the policy's Clause N criteria: research project quality/UD priority fit, faculty research record, publication potential, host institution suitability, potential benefit to UD, long-term collaboration potential. |
| **3** | VP of Academic Affairs | 2 working days | Approve, Reject, Return with comments. Mandatory Administrative Responsibility Clearance checkbox if the Senior Administrator flag (FR-ELIG-005) is set. |
| **4** | University President | 2 working days | **Final Approve, Final Reject.** Digital signature captured on the official approval letter. |

> **Total target turnaround: ≤ 10 working days**, comfortably inside the mandatory 30-day advance-notice window, leaving the faculty member time to arrange visas and travel.

#### FR-WF-002 — Approver Actions

| Action | Description |
|---|---|
| **Approve** | Moves the application to the next stage. Captures approver identity, digital signature/timestamp, and optional comments. |
| **Reject** | Terminates the workflow. Faculty receives a notification with the stated reason. Application is archived. |
| **Return for Revision** | Sends the application back to the faculty member with specific comments; faculty may revise and resubmit. Full revision history is preserved. |
| **Request Information** | Approver posts a question to the faculty member without formally returning the form; the thread is attached to the application record. |
| **Delegate** | An approver may temporarily delegate authority to a named deputy (e.g., during summer leave); the delegation is logged with timestamps. |

#### FR-WF-003 — SLA Monitoring & Escalation
- At **50% of SLA elapsed**: reminder email sent to the current approver.
- At **100% of SLA elapsed**: second reminder sent, and the application is flagged **"Urgent"** in red on the approver's queue and the Dean's dashboard.

#### FR-WF-004 — Comments & Audit Trail
Every action (submission, approval, rejection, return, comment, delegation) is logged immutably with actor identity, timestamp, IP address, and action type. Available to System Administrators and the President.

#### FR-WF-005 — Notification Emails
All emails include the application reference number, applicant name, host institution, current stage, a direct deep-link to the record, the relevant deadline, and standard UD branding.

#### FR-WF-006 — Approval Letter & Applicant Notification
Upon final Presidential approval, the system auto-generates a digitally signed **official approval letter** (PDF) stating the approved dates, host institution, salary-continuation status, and a summary of post-visit obligations and deadlines. Per Clause P, the notification to the applicant is routed **through the Dean** — the Dean receives the letter first and the system sends the faculty member notice that "your Dean has been notified of your approval," with the letter attached/available in-system.

---

### 6.5 Module 5: Dashboard & Analytics

#### FR-DASH-001 — Faculty Dashboard
- **My Applications**: list with status badges — `Draft` · `Pending Dean` · `Pending Director of Research` · `Pending VPAA` · `Pending President` · `Approved` · `Rejected` · `Returned` · `Waitlisted`.
- **Timeline view**: horizontal progress bar showing current and completed stages.
- **Post-visit checklist**: prominent banner and task list activated automatically once the visit end date passes (see Section 7).
- **Quick actions**: Continue Draft, View Status, Download Approval Letter, View Post-Visit Tasks.

#### FR-DASH-002 — Dean / Director of Research / VPAA Dashboard
- Pending Approvals queue sorted by submission date, SLA colour-coded (🟢 within SLA · 🟡 50–100% elapsed · 🔴 overdue).
- **Departmental Quota Gauge**: live view of each department's participation percentage against the 25% cap.
- College-level statistics: applications by status, by host country, by faculty member, year-to-date.
- Export to Excel / PDF.

#### FR-DASH-003 — Executive Dashboard (VPAA + President)
- University-wide real-time counters: Total Applications YTD, Approved, Pending, Rejected, Waitlisted.
- **Interactive charts**: Applications by college (pie), Applications by month (bar), Host institutions by ranking tier — QS/THE/ARWU Top 200 vs. other (donut), Approval cycle time trend (line), Departmental quota heat map across all departments.
- **Publication compliance tracker**: percentage of faculty meeting the one-year publication requirement, broken down by college and academic year — directly useful for accreditation reporting.
- One-click export: formatted PDF executive summary report.

#### FR-DASH-004 — System Administrator Dashboard
- User management: add/edit/deactivate users, assign roles, manage delegations.
- Department headcount configuration (feeds the quota engine) and HR feed sync status/log.
- Workflow configuration: SLA thresholds, notification templates, summer session calendar dates.
- Audit log viewer: searchable, exportable.

---

## 7. Post-Visit Compliance & Reminder Module

This is the module the faculty member specifically asked for, and the part of the policy most frequently missed today. Once a visit's end date passes, SRVS automatically activates a **post-visit obligation tracker** for that faculty member.

### 7.1 Obligations Tracking

| Obligation | Policy Reference | Suggested Deadline | Evidence Required |
|---|---|---|---|
| Submit a written progress report to the Dean, matching the originally submitted visit plan | Section 2, Item 1 | 10 working days after return | Upload PDF/document |
| Deliver a presentation at the college's research seminar sharing the visit experience and outcomes | Section 2, Item 2 | Scheduled within the current/next academic semester after return | Confirm seminar date in-system (upload of slides optional) |
| Demonstrate significant progress toward a Scopus-indexed publication (showing both UD and host institution affiliation) | Section 2, Item 3 / Clauses G, FP 5.13 | Within 1 year of return, with interim checkpoints | Upload proof (acceptance letter, submission confirmation, DOI, etc.) at each checkpoint |

### 7.2 Automated Reminders

| Obligation | Reminder Schedule | Escalation |
|---|---|---|
| **Progress Report** | Reminder emails at D+5 and D+8 after return. | If not submitted by D+10, Dean receives an automated overdue alert. |
| **Seminar Presentation** | Reminder at 30 days and 7 days before the scheduled date; if no date has been scheduled within 60 days of return, a reminder is sent to both faculty and Dean. | If unscheduled after 90 days, escalates to the Director of Research. |
| **Publication Progress** | Quarterly "checkpoint" reminders at 3, 6, and 9 months post-return inviting an optional progress update; a "final notice" reminder at 11 months; mandatory evidence due by the 12-month mark. | If no compliant evidence is logged by month 12, the record is marked **"Publication Non-Compliant"**, which automatically blocks the faculty member's eligibility for a new visit application the following year (FR-ELIG-003), per Clauses G and J. |

### 7.3 Compliance Dashboard
Deans and the Director of Research see a consolidated view of every returned faculty member's obligation status — 🟢 Complete, 🟡 In progress / within deadline, 🔴 Overdue — making it immediately visible who still owes a report, a seminar date, or publication evidence, without anyone having to remember to check.

---

## 8. Non-Functional Requirements

### 8.1 Performance
- Page load time ≤ **2 seconds** for all primary views on a standard university network.
- Dashboard data refresh ≤ **5 seconds**, including the departmental quota gauge.
- Form auto-save completes within **1 second** of field blur.
- System supports a minimum of **100 concurrent users** without degradation (smaller expected user base than the conference system).

### 8.2 Security & Compliance
- All data encrypted in transit (**TLS 1.3**) and at rest (**AES-256**).
- HR-sourced eligibility data (probation, resignation status) is restricted to System Administrator visibility and is never exposed as raw data to Deans, Director of Research, VPAA, or President — only as a computed pass/fail eligibility flag.
- All file uploads scanned for malware before storage.
- Session timeout: **30 minutes** for approver roles, **60 minutes** for faculty.
- Complete audit log retained for a minimum of **7 years**.
- Compliant with UAE data protection regulations and UD's Information Security Policy.

### 8.3 Availability & Reliability
- Target uptime: **99.5%** (excluding scheduled maintenance).
- Automated daily database backups with 30-day retention and a tested restore procedure.
- Disaster recovery: **RTO ≤ 4 hours**, **RPO ≤ 1 hour**.

### 8.4 Usability & Accessibility
- Responsive design: fully functional on desktop (≥1024px) and tablet (768–1023px); mobile read-only for status checks and reminders.
- **Arabic language support** across UI text and email templates, with RTL layout.
- **WCAG 2.1 Level AA** accessibility compliance.
- Inline contextual help on every form field, referencing the relevant Short Research Visits Policy clause.

### 8.5 Integrations

| Integration | Purpose |
|---|---|
| **Microsoft 365 / Active Directory** | SSO authentication and faculty profile auto-population. |
| **HR / HRIS System** | Probation status, resignation-notice status, department headcounts for the quota engine. |
| **Email (Exchange / SMTP)** | Transactional notification and reminder emails with deep-link tokens. |
| **DocuSign or Adobe Sign** | Binding e-signature for the President's final approval letter. |
| **Scopus API** *(future)* | Auto-verify publication indexing and dual UD/host affiliation for post-visit compliance. |
| **QS / THE / ARWU Ranking Data** *(future)* | Auto-verify whether a proposed host institution falls within the Top 200, surfacing a live badge on the application form. |

---

## 9. GitHub Repository Structure

### 9.1 Repository

```
github.com/university-of-dubai/short-research-visits-system
```

### 9.2 Directory Layout

```
short-research-visits-system/
│
├── README.md                        ← This file (PRD)
├── .gitignore
├── docker-compose.yml
├── .env.example
│
├── docs/
│   ├── PRD.md                       ← Full PRD (this document)
│   ├── architecture/
│   │   ├── system-diagram.png
│   │   └── database-erd.png
│   ├── api/
│   │   └── openapi.yaml             ← OpenAPI 3.0 specification
│   └── wireframes/
│       └── ...
│
├── frontend/                        ← React (TypeScript) application
│   ├── public/
│   ├── src/
│   │   ├── components/              ← Reusable UI components
│   │   ├── pages/
│   │   │   ├── ApplicationForm/     ← 7-section wizard
│   │   │   ├── Dashboard/           ← Faculty dashboard
│   │   │   ├── ApprovalQueue/       ← Approver queue view
│   │   │   ├── QuotaEngine/         ← Departmental cap visualisations
│   │   │   ├── PostVisitCompliance/ ← Obligation tracker & reminders
│   │   │   └── Admin/               ← System admin panel
│   │   ├── hooks/
│   │   ├── store/                   ← State management (Redux / Zustand)
│   │   ├── services/                ← API call functions
│   │   ├── types/                   ← TypeScript interfaces
│   │   └── utils/
│   ├── tailwind.config.js
│   └── package.json
│
├── backend/                         ← Node.js / Express API
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts
│   │   │   ├── rbac.middleware.ts
│   │   │   └── audit.middleware.ts
│   │   ├── services/
│   │   │   ├── approvalWorkflow.service.ts
│   │   │   ├── eligibilityEngine.service.ts
│   │   │   ├── quotaCalculator.service.ts
│   │   │   ├── postVisitReminder.service.ts
│   │   │   ├── notification.service.ts
│   │   │   ├── signature.service.ts
│   │   │   ├── hrSync.service.ts
│   │   │   └── audit.service.ts
│   │   └── utils/
│   └── package.json
│
├── database/
│   ├── migrations/                  ← Numbered SQL migration files
│   ├── seeds/                       ← Dev/test seed scripts
│   └── erd.png
│
├── infrastructure/
│   ├── terraform/                   ← Azure IaC scripts
│   ├── k8s/                         ← Kubernetes manifests
│   └── nginx/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── security_vulnerability.md
│   └── workflows/
│       ├── lint.yml
│       ├── test.yml
│       ├── deploy-staging.yml
│       └── deploy-production.yml
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/                         ← Playwright end-to-end tests
│
└── scripts/
    ├── migrate-headcounts.js        ← Initial department headcount import
    ├── seed-roles.js
    └── generate-test-data.js
```

### 9.3 Branching Strategy (GitFlow)

| Branch | Purpose |
|---|---|
| `main` | Production-ready code only. Protected — requires 2 approvals + passing CI before merge. |
| `develop` | Integration branch. All feature branches merge here first. |
| `feature/[ticket-id]-[description]` | Individual features. e.g. `feature/SRVS-18-quota-engine` |
| `hotfix/[description]` | Critical production bug fixes. Branch from `main`, merge back to both `main` and `develop`. |
| `release/[version]` | Release preparation. Version bumps, changelogs, final QA. |

### 9.4 GitHub Issues & Project Board

- **Labels**: `bug` · `feature` · `enhancement` · `documentation` · `security` · `ux`
- **GitHub Projects (Kanban)**: `Backlog → To Do → In Progress → In Review → Done`
- **Milestones**: map to 2-week sprint cycles and project phases
- **Issue templates**: Bug Report · Feature Request · Security Vulnerability (private)

---

## 10. Implementation Roadmap

| Phase | Scope | Duration | Key Deliverables |
|---|---|---|---|
| **Phase 0** — Discovery | Requirements validation, stakeholder interviews (Deans, Director of Research, VPAA, HR), data model design, UX wireframes, tech stack finalisation. | 3 weeks | Approved wireframes, ERD, finalised tech stack, signed-off PRD. |
| **Phase 1** — Foundation | SSO integration, user management, database setup, application form (Sections A–D), file upload, draft save, reference number generation. | 5 weeks | Working authentication, form submission to database, file storage. |
| **Phase 2** — Eligibility & Quota Engine | HR system integration, departmental quota calculation, probation/resignation auto-checks, prior-year publication compliance check, senior administrator flag. | 4 weeks | Fully automated eligibility gate ahead of any approval routing. |
| **Phase 3** — Approval Workflow Engine | Four-stage approval chain, notification system, SLA monitoring/escalation, delegation, approval letter generation, approver dashboards. | 5 weeks | End-to-end application-to-approval flow in staging. |
| **Phase 4** — Post-Visit Compliance Module | Obligation tracker (report, seminar, publication), automated reminder scheduler, compliance dashboards for Dean/Director of Research. | 4 weeks | Working reminder engine tied to visit end dates. |
| **Phase 5** — Dashboards, UAT & Launch | Executive dashboard, college dashboards, charts/export, Arabic localisation, User Acceptance Testing, performance/penetration testing, go-live. | 5 weeks | Production-ready system, user training completed. |
| **Phase 6** — Post-Launch | Monitoring, feedback incorporation, Scopus API integration, QS/THE/ARWU ranking data integration. | Ongoing | v1.1 enhancement releases, integration roadmap. |

> **Total estimated timeline (Phases 0–5):** approximately **6–7 months** from project kick-off.
> **Assumed team:** 1 Project Manager · 2 Frontend Developers · 2 Backend Developers · 1 DevOps Engineer · 1 QA Engineer.

---

## 11. Core Data Model (Entity Overview)

### 11.1 Key Entities

| Entity | Key Attributes |
|---|---|
| `users` | id, employee_id, full_name, email, role, college_id, department_id, is_senior_admin, is_active, created_at |
| `colleges` | id, name, code, dean_user_id |
| `departments` | id, college_id, name, total_faculty_count, director_of_research_user_id |
| `research_visit_applications` | id, reference_number, faculty_user_id, department_id, college_id, host_institution_name, host_country, host_city, ranking_tier, visit_type (INDIVIDUAL/COLLABORATIVE), start_date, end_date, purpose, intended_output, eligibility_flags (JSONB), status (ENUM), current_stage, academic_year, is_first_time_applicant |
| `application_documents` | id, application_id, document_type (ENUM: VISIT_PLAN, INVITATION_LETTER, RESEARCH_PROFILE, COLLABORATOR_BIO, FACILITIES_LETTER), file_name, storage_path, uploaded_by, uploaded_at |
| `approval_records` | id, application_id, stage (ENUM), approver_user_id, action (ENUM: APPROVED/REJECTED/RETURNED/INFO_REQUEST), comment, signature_reference, timestamp, delegate_user_id |
| `department_quota_snapshots` | id, department_id, academic_year, total_faculty_count, faculty_on_visit_count, percentage, calculated_at |
| `post_visit_tasks` | id, application_id, task_type (ENUM: PROGRESS_REPORT, SEMINAR_PRESENTATION, PUBLICATION_PROOF), due_date, completed_at, evidence_path, is_compliant |
| `publication_records` | id, application_id, faculty_user_id, title, venue, scopus_indexed, dual_affiliation_confirmed, status, recorded_at |
| `hr_eligibility_snapshots` | id, faculty_user_id, is_on_probation, is_on_resignation_notice, synced_at |
| `notifications` | id, user_id, type, reference_id, message, is_read, sent_at, email_sent_at |
| `audit_logs` | id, actor_user_id, action_type, entity_type, entity_id, old_value (JSONB), new_value (JSONB), ip_address, timestamp |

---

## 12. UI/UX Design Guidelines

### 12.1 Design Principles

| Principle | Description |
|---|---|
| **Clarity first** | Every screen has one primary action. Status is always visible — faculty should never need to email anyone to ask "where is my request?" |
| **Trust through transparency** | The full approval journey and every post-visit obligation deadline is visible at all times, not buried in email threads. |
| **Reduce cognitive load** | Multi-section form with progress indicator; eligibility checks run automatically rather than requiring faculty to self-assess policy clauses. |
| **Mobile-conscious** | Approvers and faculty often need to act from a phone; approval actions and reminder responses work on a 375px-wide screen. |
| **Institutional identity** | Primary: UD Navy Blue `#1B3A6B`. Accent: UD Gold `#C8972A`. Professional aesthetic aligned with UD branding. |

### 12.2 Key Screens

1. Login page (SSO redirect, no password field)
2. Faculty home / My Applications dashboard
3. New Application Form (multi-step wizard, 7 sections, progress bar, live eligibility indicator)
4. Application status detail view (timeline, comments thread, documents)
5. Approver queue view (filterable, sortable, SLA-highlighted, quota-aware)
6. Single application review (read-only form + approve/reject/return actions, Clause N criteria checklist for Director of Research)
7. Departmental quota heat map (Dean / Director of Research / Executive views)
8. Post-visit obligation tracker (faculty-facing checklist with countdowns)
9. Compliance dashboard (Dean / Director of Research — who owes what)
10. Executive dashboard (charts, counters, college comparison)
11. System Admin panel (users, department headcounts, configuration, audit log)

---

## 13. Creative & AI Enhancement Suggestions

> These features go beyond replicating the manual email process and are recommended to make SRVS a strategic asset for research mobility management at UD.

### 13.1 🤖 Intelligent Application Assistant
Guides faculty during form completion: suggests host institutions from a curated database tagged by QS/THE/ARWU ranking tier and discipline, and offers a "Policy Check" button summarising the relevant Short Research Visits Policy clause in plain language for any field.

### 13.2 ✅ Smart Ranking Verification
Integration with QS/THE/ARWU ranking data shows a live badge on the host-institution field:
- `✅ Top 200 — Preferred` — green
- `⚠️ Outside Top 200 — Requires Dean Justification` — amber
- `⏳ Verification Pending` — grey

This doesn't block submission (the policy states a preference, not a hard rule) but surfaces it early for Dean review.

### 13.3 🗺️ Department Quota Heat Map
A visual, real-time heat map across all departments and colleges showing utilisation against the 25% cap, with a predictive warning when pending applications (not yet approved) would push a department over the line if all were approved.

### 13.4 📊 Publication Compliance Tracker with Scopus Auto-Detection
Once the Scopus API integration is live, the system can periodically check for new publications matching the faculty member's name with both UD and host-institution affiliation, **auto-marking the post-visit publication obligation as compliant** without requiring manual upload.

### 13.5 📄 Automated Annual Research Mobility Report
At the end of each academic year, the system auto-generates a formatted PDF "University of Dubai Short Research Visits Annual Report" — visits by college, host institutions and ranking tiers, and publication compliance rates — directly useful for accreditation submissions.

### 13.6 📅 Calendar Integration
Approved visit dates are pushed automatically to the faculty member's Microsoft Outlook calendar, and a blocked-period entry is added to the Dean's team calendar for teaching/coverage visibility.

### 13.7 🔗 QR Code on Approval Letter
The digitally signed approval letter includes a QR code linking to the application record in SRVS, allowing visa or immigration officers, or the host institution, to verify the approval in real time.

### 13.8 🔄 Smart Delegation
Approvers can configure: *"If I do not act within 48 hours, automatically delegate to [named deputy]."* This is especially relevant given that approvals for **summer** visits often land while Deans and Directors themselves are partially on leave.

---

## 14. Risks & Mitigations

| Risk | Likelihood / Impact | Mitigation |
|---|---|---|
| Faculty or Deans dispute the departmental quota calculation | Medium / Medium | Fully transparent, real-time quota dashboard with a clear audit trail of the headcount source and calculation method. |
| HR data feed delays or inaccuracies in probation/resignation status | Medium / High | Nightly automated sync with a manual, logged override available to the System Administrator for documented exceptions. |
| Faculty continue to miss post-visit obligations despite reminders | Medium / High | Escalating reminder cadence with automatic Dean alerts and a hard eligibility block on next-year applications for non-compliance — making the consequence systemic, not just a reminder email. |
| Authenticity of host-institution invitation letters is hard to verify digitally | Medium / Medium | Manual Dean/Director validation checklist remains in the workflow; optional follow-up contact with the host institution for high-value or first-time host relationships. |
| Low adoption among faculty/Deans accustomed to email | Medium / High | Mandatory short training session, video walkthrough, and a parallel-running period where email submissions are accepted but logged into SRVS by an administrator. |
| Scope creep (e.g., requests to add a funding/PRF module) | Medium / Medium | Strict change control; new feature requests logged in GitHub Issues and deferred to Phase 6 unless policy-critical. |
| Security/privacy of sensitive HR employment-status data | Low / High | Strict role-based access isolating raw HR data from approvers; only computed eligibility flags are ever displayed outside the Admin role. |
| Scopus API / ranking data integration delays | Medium / Low | Manual document upload remains the default verification path until automated integrations land in Phase 6. |

---

## 15. Acceptance Criteria for Go-Live

The following criteria must all be met before production deployment:

- [ ] Faculty can submit a complete research visit application with all required documents through the web portal.
- [ ] The eligibility engine correctly blocks submission for faculty on probation, on resignation notice, or in a department at/above the 25% cap, citing the correct policy clause.
- [ ] Prior-year publication non-compliance correctly blocks a new application until resolved.
- [ ] Each approval stage routes correctly to the next approver on approval and notifies the faculty member at every stage change.
- [ ] Rejection at any stage sends an email to the faculty member with the reason and halts the chain.
- [ ] Senior administrator applications correctly require the Administrative Responsibility Clearance checkbox at the VPAA stage.
- [ ] An approved application (President-signed) automatically generates the official approval letter and routes notification through the Dean.
- [ ] Post-visit obligation tasks (progress report, seminar presentation, publication proof) activate automatically once the visit end date passes, with reminders firing on schedule.
- [ ] Non-compliant publication status after 12 months correctly flags the faculty member as ineligible for next-year application.
- [ ] Departmental quota heat map and executive dashboard display real-time, accurate data.
- [ ] All notification and reminder emails contain correct content and working deep-links.
- [ ] System supports an Arabic language toggle across all major views.
- [ ] Load test confirms system performance with 100 concurrent users.
- [ ] Penetration test report issued with **no Critical or High severity findings**.
- [ ] User Acceptance Testing sign-off obtained from: a Faculty representative, a Dean, the Director of Research, VP Academic Affairs, HR, and IT.

---

## 16. Glossary

| Term | Definition |
|---|---|
| **ARWU** | Academic Ranking of World Universities (ShanghaiRanking) — one of the three rankings referenced in the policy's host-institution preference. |
| **FP 5.13** | UD Faculty Policy reference governing publication requirements in ranked, Scopus-indexed venues, cited by the Short Research Visits Policy. |
| **HRIS** | Human Resources Information System — source of probation, resignation, and headcount data. |
| **MFA** | Multi-Factor Authentication. |
| **PRD** | Product Requirements Document. |
| **QS** | QS World University Rankings — one of the three rankings referenced in the policy's host-institution preference. |
| **RBAC** | Role-Based Access Control. |
| **RPO** | Recovery Point Objective — maximum acceptable data loss in a disaster. |
| **RTO** | Recovery Time Objective — maximum acceptable system downtime in a disaster. |
| **Scopus** | Elsevier's abstract and citation database; used as the publication-quality benchmark for the post-visit obligation. |
| **SLA** | Service Level Agreement — the maximum time an approver should take to act. |
| **SRVS** | Short Research Visits System — the platform described in this PRD. |
| **SSO** | Single Sign-On — one login credential (UD Microsoft 365) used across all systems. |
| **THE** | Times Higher Education World University Rankings — one of the three rankings referenced in the policy's host-institution preference. |
| **UAT** | User Acceptance Testing. |
| **VPAA** | Vice President of Academic Affairs. |
| **WAF** | Web Application Firewall. |
| **WCAG** | Web Content Accessibility Guidelines. |
| **YTD** | Year-to-Date. |

---

## 17. Document Sign-Off

This document requires review and formal approval from the following stakeholders before development commences:

| Name & Title | Role in SRVS | Signature | Date |
|---|---|---|---|
| Director of Research | Document Owner / System Sponsor | | |
| VP of Academic Affairs | Executive Sponsor | | |
| University President | Final Approver | | |
| IT Director / CIO | Technical Authority | | |
| College Deans (all colleges) | College Stakeholders | | |
| HR Director | Eligibility Data Owner | | |

---

<div align="center">

**University of Dubai · Short Research Visits System · PRD v1.0**

*Confidential — Internal Use Only*

</div>
