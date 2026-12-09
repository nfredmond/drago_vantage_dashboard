# Drago Hub Product Proposal

Draft for discussion, December 9, 2026
Prepared by Nathaniel Redmond (Associate Planner) and Kimberly (QA/QC and Risk)

## Summary

Drago Hub is a single internal web app for project management at Drago Vantage. A PM drops in a signed contract, checks what the app pulled out of it, and gets a draft project management plan, risk plan, quality plan, and safety plan in the same sitting. Project data is entered once and feeds every form, export, and dashboard after that. Leadership gets one place to see staff utilization, workload, revenue, and backlog.

This document is the "pie-in-the-sky" version. It describes the full product we would like to have, so we can agree on direction before writing a detailed development plan. The roadmap at the end starts small, with project intake and data cleanup, because every other feature depends on good project records.

The planned stack runs about $45 per month in hosting and database fees, plus Claude usage that we still need to estimate. Staff time is the larger cost. Sabrina's approval is needed on how much non-billable time Nathaniel can put toward this, and on a few other items listed near the end.

## The problem

Project setup and tracking at Drago Vantage are spread across too many places today.

- Project information lives in Airtable, spreadsheets, contract PDFs, and people's inboxes. The same facts (client, fee, dates, PM, staff) get typed into several forms.
- About 14 of our 28 projects in Airtable are missing assignments, owners, or dates. Any dashboard built on that data will be wrong in ways that are hard to spot.
- Kimberly's project setup process started as 16 separate spreadsheets. She has simplified it into a 6 to 7 page HTML prototype, but it still is not connected to the project records.
- Contract terms such as billing frequency, escalation, and milestone dates are read once at kickoff and then looked up again by hand whenever an invoice or a client request comes up.
- When a client asks for extra work, a PM has to reread the contract to decide whether it is in scope. If it is not, the addendum gets written from scratch.
- Scope language varies by author. Phrases like "as needed" and "attend all meetings" leave the firm exposed to unpaid work.

## Goals

We will know Drago Hub is working when the following are true.

1. Every active project has a named PM, assigned staff, start and end dates, and a contract on file. Target is 28 of 28.
2. A PM can go from signed contract to draft PMP, risk, quality, and safety plans in under one hour, with every field traceable to the contract or to a person who entered it.
3. Nobody types the same project fact into two places.
4. A PM can answer "is this in scope?" in a few minutes and produce a one-page addendum for out-of-scope work the same day.
5. Every scope document the app produces uses counts and names, not open-ended terms.
6. Leadership can see utilization, workload, revenue, and backlog for the whole firm on one screen, updated at least weekly.

## Who uses it

| User | What they need from Drago Hub |
| --- | --- |
| Project managers | Fast project setup, plans they can edit instead of write, quick scope checks, and a clear view of budget and schedule |
| QA/QC and risk lead (Kimberly) | Consistent quality and risk plans across projects, a review queue, and a way to see which projects are missing required items |
| Principal (Sabrina) | Firm-wide view of utilization, workload, revenue, and backlog, plus sign-off on plans and addenda that need it |
| Project staff | Their own assignments, hours budget, and deadlines in one place |
| Accounting and admin | Billing terms, rates, escalation dates, and invoice milestones without reading the contract |

## A PM's week in Drago Hub

Features should map to the things a PM already does every week. This is how we picture it.

| When | PM task today | What Drago Hub does |
| --- | --- | --- |
| New project | Read the contract, set up the project, write the PMP and other plans | Drop in the contract, confirm the extracted terms, get draft plans |
| Monday | Check who is working on what and whether anyone is overloaded | Workload view by person and by project for the next 4 weeks |
| Any day | Client asks for something new | Scope check against the contract, with a one-page addendum if it is out of scope |
| Invoice time | Look up billing frequency, rates, and milestones | Billing summary per project, with escalation dates flagged ahead of time |
| Month end | Report status and percent complete | Status form prefilled from project records |
| Quarterly | Update risk register and quality checks | Risk and quality plans with due dates and review reminders |

## Core modules

### 1. Project intake and contract drop-in

Every project starts here. A PM drags a contract PDF or Word file (and any fee spreadsheet) onto the page. Claude reads the documents and fills in a project record: client, contract number, contract type, dates, fee, rates, key staff, deliverables, and milestones. The PM reviews each field, sees the page in the contract it came from, and corrects anything wrong before saving. Nothing goes into the record without a person confirming it.

Files are uploaded directly. We are not planning live links to SharePoint or Excel, because those links break when files move and make it hard to know which version was used.

### 2. Enter once, use everywhere

The project record is the single source for every form and export. If the PM changes the end date, the PMP, schedule, dashboard, and billing summary all pick it up. Forms show where each value came from and who last changed it. Kimberly's HTML prototype becomes the first set of screens for this module, simplified for PMs.

### 3. Plan generator

From the confirmed project record, the app drafts four plans.

- **Project management plan (PMP).** Scope, team and roles, schedule and milestones, budget, communication plan, and change control.
- **Risk plan.** Risk register with likelihood, impact, owner, response, and review date. Starts from a library of common risks for our project types.
- **Quality plan.** Deliverables, reviewers by name, review type, and review dates. Ties into Kimberly's QA/QC process.
- **Safety plan.** Field work, site conditions, required training, and emergency contacts, for projects with field work.

Each plan opens as an editable draft. The PM finishes it, and the reviewer signs off in the app. Exports go to Word and PDF using Drago Vantage templates. Claude handles the export logic in the backend, so we can change a template's layout or wording without rewriting code.

### 4. Contract intelligence and scope checks

The app keeps the key terms of every contract in a form people can search and use.

- Billing frequency and method (monthly, milestone, percent complete)
- Contract type (lump sum, time and materials, cost plus fixed fee, not to exceed)
- Rates by staff category, and escalation terms with the next escalation date
- Milestone and deliverable schedule
- Notice, change order, and termination clauses

A PM can ask a plain question such as "Is a second public workshop out of scope for this contract?" The app checks the request against the scope of work, quotes the relevant language, and gives an answer of in scope, out of scope, or unclear. For out-of-scope work, it drafts a one-page addendum with the added tasks, hours by staff category, fee, and schedule. The PM reviews and edits it before anything goes to the client.

### 5. Scope language standards

Every scope document the app writes follows the same rules.

- Use counts and names. Write "three meetings of the Technical Advisory Committee, attended by the PM and one planner," not "attend meetings as needed."
- Never use open-ended terms such as "as needed," "all meetings," "ongoing support," or "as directed."
- Name each deliverable, its format, and the number of review rounds included.
- State what is excluded.

The app flags these terms in any draft, including scope text a PM pastes in from elsewhere, and suggests a specific replacement. Claude already follows these instructions for Nathaniel. Building them into Drago Hub makes them the standard for every PM.

### 6. Dashboards

Dashboards read from the same project, assignment, and time records as everything else.

| Dashboard | What it shows |
| --- | --- |
| Utilization | Billable hours as a percent of available hours, by person and firm-wide, against a target |
| Workload | Assigned hours by person for the next 4 to 8 weeks, with overloads flagged |
| Revenue | Billed and projected revenue by month and by project |
| Backlog | Signed, unbilled fee remaining by project and in total, in months of work |
| Data quality | Projects missing a PM, staff, dates, or a contract, so gaps get fixed instead of hidden |

The data quality view matters most at first. A dashboard should show a gap as a gap, not fill it with a guess.

## Draft data model

This is a first pass at the main records and how they connect. The development plan will refine it.

| Record | Key fields | Connects to |
| --- | --- | --- |
| Client | Name, agency type, main contact | Projects, contracts |
| Project | Number, name, client, PM, status, start and end dates, fee | Client, contract, assignments, plans, milestones |
| Contract | Contract number, type, fee, term, billing frequency, escalation terms, source file | Project, rates, milestones, scope items, amendments |
| Rate | Staff category, hourly rate, effective date | Contract |
| Scope item | Task, description, counts (meetings, deliverables, review rounds), excluded items | Contract, addenda |
| Milestone | Name, due date, billing amount, status | Contract, project |
| Staff | Name, title, staff category, available hours per week | Assignments, time entries |
| Assignment | Staff, project, role, hours budgeted, start and end dates | Staff, project |
| Time entry | Staff, project, date, hours, billable or not | Staff, project |
| Plan | Type (PMP, risk, quality, safety), version, status, reviewer, sign-off date | Project |
| Risk | Description, likelihood, impact, owner, response, review date | Plan (risk) |
| Quality review | Deliverable, reviewer, review type, due date, result | Plan (quality) |
| Addendum | Request, scope check result, added tasks, hours, fee, status | Contract, scope items |
| Document | File name, type, upload date, uploaded by | Project or contract |

Time entries may come from an export of our timekeeping system rather than being entered in Drago Hub. That is an open question below.

## Technology and cost

The proposed stack is small, standard, and cheap to run.

| Piece | Choice | Monthly cost |
| --- | --- | --- |
| Hosting | Vercel Pro | $20 (one deploying seat, with $20 of usage credit; read-only viewer seats are free; each added deploying seat is $20) |
| Database, sign-in, and file storage | Supabase Pro | $25 (8 GB database, 100 GB file storage) |
| Domain | Subdomain of dragovantage.com, such as hub.dragovantage.com | $0 (domain already owned) |
| AI | Claude API in the backend | Usage based, to be estimated |
| **Total fixed cost** | | **About $45** |

Prices are from the [Vercel Pro plan](https://vercel.com/docs/plans/pro-plan) and [Supabase pricing](https://supabase.com/docs/pricing) pages as of December 9, 2026.

A few design choices follow from this stack.

- **Drag-and-drop uploads.** Contracts and spreadsheets are uploaded into Drago Hub and stored with the project. This keeps a clear record of which file was used.
- **Claude in the backend.** Claude reads contracts, drafts plans, runs scope checks, and builds exports. Templates and rules live as editable instructions, not hard-coded logic.
- **Sign-in with company accounts.** Staff should sign in with their dragovantage.com Microsoft accounts so access ends when someone leaves.
- **Start fresh, reuse what works.** Nathaniel's existing planning platform has useful pieces, but its code was built bit by bit over about a year and needs cleanup. We propose starting a clean codebase and carrying over specific features one at a time.

## Data handling

Contracts contain client information, rates, and fee details. Before any real contract goes into Drago Hub, we need to agree on the following.

- Which outside services may hold client documents (Supabase for storage, Claude for reading them) and under what terms.
- Who can see rates, fees, and revenue. Most staff likely need assignments and deadlines but not billing data.
- Whether the code repository stays public. It should be private before any client data, real rates, or internal financials are added.
- How long uploaded contracts are kept, and who can delete them.

## Where things stand

| Item | Status as of December 9, 2026 |
| --- | --- |
| Airtable project data | 28 projects. About 14 are missing assignments, owners, or dates. |
| Airtable dashboards | Kimberly is building these in Claude through the Airtable connector, with artifacts as the interim output. |
| Project setup prototype | Kimberly's 6 to 7 page HTML prototype covers scope, fee, risk, quality, and safety plans. It was built from her PMP knowledge and simplified from a 16-spreadsheet version. |
| Planning platform | Nathaniel's platform, built over about a year and not updated in 1 to 2 months. Kimberly will get a login once access is fixed. |
| Repository | Created December 9, 2026. Empty except for this proposal. |
| Staff time | 30-minute weekly sessions through the holidays, stepping up in January pending Sabrina's approval. |

## Phased roadmap

Each phase delivers something PMs can use on its own. Durations are rough and depend on the time Sabrina approves.

| Phase | Focus | What PMs get | Done when |
| --- | --- | --- | --- |
| 0. Data cleanup (December to January) | Fix the Airtable gaps and agree on required fields | Complete project list with owners, staff, and dates | 28 of 28 projects have a PM, staff, start and end dates |
| 1. Project intake (Q1 2027) | Project records, contract upload, extraction with PM review, staff and assignments | One place to set up and look up a project | Every new project is set up in Drago Hub |
| 2. Plans (Q1 to Q2 2027) | PMP, risk, quality, and safety plan drafts from the project record, with Word and PDF export | Draft plans in under an hour | Two pilot projects have all four plans produced in the app |
| 3. Contract intelligence (Q2 2027) | Billing summary, escalation alerts, scope checks, one-page addendum, scope language checker | Fast answers on scope and billing | PMs use the scope check on live client requests |
| 4. Dashboards (Q2 to Q3 2027) | Utilization, workload, revenue, backlog, and data quality, moved from Airtable to Drago Hub | Firm-wide view on one screen | Leadership uses Drago Hub dashboards instead of the Airtable versions |
| 5. Later ideas | See the ideas list below | | |

Kimberly's Airtable dashboards stay in use until Phase 4 replaces them.

## Needs Sabrina's approval

The following items involve cost, scope, or staff time.

1. Non-billable hours for Nathaniel, through the holidays and from January on.
2. Kimberly's time on the project, if it goes beyond her current role.
3. The monthly spend of about $45, plus Claude API usage once estimated.
4. Use of the dragovantage.com domain for the app.
5. Sending client contracts to Supabase and Claude for storage and reading.
6. Whether plans and addenda produced by the app need her sign-off before they go to a client.

## Open questions

- Which timekeeping system holds our hours, and can it export to Drago Hub on a schedule?
- Which fields are required for a project to count as complete?
- What utilization target should the dashboard measure against, and does it differ by role?
- Which project types and risk categories should seed the risk library?
- Do we have current Drago Vantage templates for the PMP, risk, quality, and safety plans, or do those come from Kimberly's prototype?
- Who besides Nathaniel will be able to deploy changes?
- How do we handle subconsultant scopes and fees?
- Should Drago Hub ever send anything to a client directly, or only produce files for a PM to send?

## Ideas to hold for later

- Morning briefing and timecard summary emails, building on the Power Automate email sync Nathaniel is sharing with Kimberly.
- Proposal and fee estimate builder that reuses rates and scope language from past contracts.
- Lessons learned log at project closeout that feeds the risk library.
- Alerts when a project passes 75 percent of budget or a milestone date is within two weeks.

## Decision log

| Date | Decision |
| --- | --- |
| December 9, 2026 | Build one internal app, Drago Hub, for PM work. |
| December 9, 2026 | Planned stack is Vercel, Supabase, the dragovantage.com domain, and Claude in the backend. |
| December 9, 2026 | Use drag-and-drop uploads, not live SharePoint or Excel links. |
| December 9, 2026 | Meet for 30 minutes weekly through the holidays, then step up in January pending approval. |
