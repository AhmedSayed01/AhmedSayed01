<div align="center">

<h3>Ahmed Sayed</h3>
<p><b>Front-end &amp; ERP developer &middot; Cairo, Egypt</b></p>

<a href="https://github.com/AhmedSayed01">
  <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=21&pause=900&color=2575FC&center=true&vCenter=true&width=600&lines=React+%2B+JavaScript+front-end+developer;ERPNext+%26+Frappe+developer;I+build+the+screen+and+the+logic+behind+it" alt="React and ERPNext developer" />
</a>

<p>
  <a href="https://linkedin.com/in/ahmed-sayed-aaa282208"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ahmedsayed2424@hotmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=AhmedSayed01&style=for-the-badge&color=2575fc" alt="Profile views" />
</p>

</div>

---

### About me

Front-end and ERP developer with three years of shipping business software. I build the interface in React and JavaScript, and the logic behind it in ERPNext and Frappe: forms, list views, dashboards, permissions and the server-side rules the screens sit on.

- Currently: Zoho and ERPNext developer at Firnas, Cairo
- Working in: React, JavaScript, Python
- Ask me about: multi-currency finance flows, DocType design, or a form that has to survive real users

---

### Stack

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
</p>
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/ERPNext-0089FF?style=for-the-badge&logo=frappe&logoColor=white" alt="ERPNext" />
  <img src="https://img.shields.io/badge/Frappe-0089FF?style=for-the-badge&logo=frappe&logoColor=white" alt="Frappe" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---

### Featured work

| Project | What it is | Live |
| --- | --- | --- |
| [Schedule Tracker](https://github.com/AhmedSayed01/schedule-tracker) | React 18, Vite, Supabase and Tailwind: auth, weekly dashboard, drag-and-drop schedule editing | [demo](https://my-schedule-claude.vercel.app) |
| [IWAN Interiors](https://github.com/AhmedSayed01/iwan-interiors) | React and Vite marketing site: responsive layout, galleries, contact flow | [demo](https://iwan-interiors.vercel.app) |
| [Application form](https://github.com/AhmedSayed01/FE-Task1) | React: validated multi-section form with cover-image upload | [demo](https://fe-task1.vercel.app) |
| [ERPNext v15 case study](https://github.com/AhmedSayed01/AhmedSayed01) | Finance, CRM, HR and permissions work running in production, written up with the decisions behind it | [read](https://github.com/AhmedSayed01/AhmedSayed01) |

---

### GitHub numbers

<p>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AhmedSayed01&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&exclude_repo=FE-Task1,iwan-interiors" alt="Top languages" height="165" />
  <img src="https://streak-stats.demolab.com?user=AhmedSayed01&theme=tokyonight&hide_border=true" alt="Streak" height="165" />
</p>

---

# Extending ERPNext v15 for finance, HR, CRM and operations

I am an ERPNext and Frappe developer in Cairo, Egypt. This is a written record of the work I have built and now run in production: finance and multi-currency, HR workflows, meetings, sales documents, CRM naming, permissions, and the support work around all of it.

Client names, domains, internal addresses, records and proprietary code are left out. What follows is how each piece works and the decisions behind it, not a copy of anyone's system.

## The developer

- **Role:** ERPNext and Frappe developer, Cairo
- **Experience:** more than three years across ERP, web development and IT operations
- **Environment:** ERPNext and Frappe v15 on Ubuntu, MariaDB 10.11, Nginx, Redis, background workers
- **Stack:** Python, JavaScript, Jinja, HTML and CSS, SQL, REST APIs, HRMS, Frappe CRM
- **Approach:** custom apps, DocTypes, scripts, reports, print formats and hooks, never core edits

## What was wrong before

- Standard expense claims did not cover foreign-currency expenses, employee advances, reimbursements and exchange differences in one controlled flow.
- The standard General Ledger report did not show the original transaction currency on every row, so finance could not reconcile foreign-currency postings.
- Advance settlements ran on paper and email, with receipts, partial approvals and refunds tracked by hand.
- Meetings produced decisions that nobody could follow up, because minutes, actions and ownership lived in different places.
- Attendance meant walking employees through the standard ERPNext check-in form, which did not suit phones, remote work or lateness rules.
- Quotations went out as plain ERPNext prints instead of a structured, branded multi-page proposal.

## How the work is built

Every solution below follows the same shape: understand the business process, design the states and permissions it needs, build it as a custom app or a supported extension, then document deployment, testing and rollback so someone else can run it.

- **Extend, do not modify.** Every solution is a custom app or a supported extension point, so a bench update does not wipe it.
- **Keep accounting safe.** No rewriting of historical GL entries, and every posted document keeps its own accounting effect.
- **Separate what the user sees from what the document is.** Display numbers and business versions sit beside the real document ID, they do not replace it.
- **Enforce on the server.** Permission rules and validations run server side, with the interface only warning earlier.
- **Batch the queries.** Reports resolve currencies in set-based lookups instead of one database request per row.
- **Say what state the work is in**, and never blend finished work with plans.

## Finance and multi-currency

### Multi Currency Expense Claim

*Production, custom app*

Standard expense claims did not support foreign-currency expenses against employee advances, with exchange differences handled properly at reimbursement.

- Custom Multi Currency Expense Claim DocType with child tables for expenses, taxes and advance allocations.
- One transaction currency per claim, company-currency base values, date-based exchange rates and a controlled override.
- Claimed, sanctioned, tax, allocated, base, reimbursable and exchange-difference calculations, with authoritative advance availability taken from paid, claimed and returned amounts.
- GL posting for sanctioned expenses, taxes, advance clearing, employee payable and exchange gain or loss, with Cost Center and Project dimensions at claim and row level.
- One reviewable draft Payment Entry when reimbursement is due, duplicate drafts prevented, and a real Payment Entry reference kept on the claim.
- Cancellation safeguards: an unsubmitted generated Payment Entry is removed, a submitted one must be cancelled first, GL reverses correctly and outstanding amounts are restored.

Employees submit foreign-currency claims against advances, and finance reviews base and transaction values, GL impact, reimbursement and exchange differences in one controlled workflow. Native Expense Claim behaviour is preserved while submitted allocations feed the Employee Advance totals.

### General Ledger Multi Currency report

*Production, script report*

The standard General Ledger transaction-currency columns did not reliably show the original currency or amount. Payment Entry rows could lack a transaction currency, while custom claims could expose company-currency values in transaction fields.

- Standalone custom app with a Script Report that wraps the standard General Ledger run, keeping native filters, grouping, totals, opening balances and dimensions.
- Only missing or known-incorrect transaction-currency data is normalised, after the standard report executes; correct values are left alone.
- Transaction currency resolved for Payment Entries, Employee Advances and expense claims through batched lookups.
- Debit and credit shown in company currency beside the original transaction debit and credit with the right currency symbol.
- A safe route redirect so the familiar Ledger action opens the custom report.

Finance reads one ledger where every row shows what was actually posted in the currency it was posted in, without touching historical records. Documentation covers installation, configuration, testing, troubleshooting, rollback and extension rules.

### Employee balance and advance reporting

*Production, reporting extension*

Employee advance balances showed only converted company-currency values, which hid the original amounts and exchange rates.

- Reports covering employee advances and related balances across currencies.
- Original transaction amount and exchange rate shown beside the converted value.
- Consistent currency symbols and source amounts, with the report packaged and documented.

Balances can be explained to an employee in the currency they spent, not only in the company currency.

### Budget Settlement and Budget Refund Settlement

*Production, custom DocTypes*

Settling an issued advance, attaching receipts, returning an unused balance and routing the decision through management and finance was a manual process.

- Two DocTypes with parent and child records, receipt rows carrying date, receipt number, description, project, amount and attachment.
- Employee, department, manager, advance, posting date and currency fetched from the Employee Advance, restricted to paid advances belonging to the logged-in employee.
- A manager decision replaces submission: Approved, Partial Approved or Rejected, with notes required for partial approval or rejection and editing limited to authorised managers.
- Department-based visibility, plus routing for site and operations stakeholders.
- Reviewer, manager-decision and refund-decision emails with document links and conditional reasons.
- Naming by currency and year with a counter that resets annually.

A paper settlement process became a traceable workflow with controlled access, attachments, totals, decision history and targeted notifications.

### Sales Invoice numbering and version chain

*Production, custom fields and actions*

Users needed a project-based invoice number and controlled business versions, while accounting and document links had to keep ERPNext's own document ID.

- A separate unique custom invoice number derived from the linked Project name, never a renamed ERPNext document.
- A Create New Version action that preserves project, company, customer and sequence and increments only the version.
- The previous invoice held in a hidden link and its custom number shown read-only, with an Open Previous Version action.
- Older drafts blocked once a successor exists, plus uniqueness, immutability, malformed-prefix correction and maximum sequence and version safeguards.
- Normal amendments and credit notes explicitly excluded from the custom numbering.

Users work with the number their project expects while every submitted version remains a separate, correctly posted Sales Invoice. Version links do not consolidate postings.

## HR and operations

### Meeting and minutes management

*Production, customised module*

Meetings produced decisions that were hard to follow up, because preparation, timing, attendance, minutes, actions and notifications lived in different places.

- Meeting split into pre-meeting and post-meeting sections, with host, notetaker, invitees, attendance and reason-for-attendance behaviour.
- Matters, prerequisites and assignees, conclusions, actions and follow-up actions, with prerequisites copied automatically into invitees and minutes.
- Invitee list built from the users assigned to matters and prerequisites.
- Per-line planned and actual duration with short duration entry, plus a whole-meeting timer with start, pause, resume and finish that persists server side across refreshes.
- Automatic actual start and end, pause protection after an excessive run, and an overall buffer control.
- Assignments, ToDos, in-app and email notifications, and Kanban task cards for follow-up.

The module covers the whole meeting lifecycle: preparation, responsibility, live timing, attendance, minutes, conclusions, actions and follow-up visibility.

### Custom attendance check-in and check-out

*Production, custom endpoints and pages*

Employees needed a simple attendance action that worked on a phone, supported office and remote work, handled lateness, and did not require walking through the standard Employee Checkin form.

- Whitelisted Python endpoints for check-in and check-out, with standalone mobile-friendly pages and QR access.
- An authenticated ERPNext session is required; logged-out users sign in and are returned to the action they asked for.
- The logged-in user is mapped to the correct Employee record, and the matching IN or OUT Employee Checkin log is created.
- Office or remote classification from an approved network rule, stored without exposing the network configuration.
- Normal-late and very-late handling, including a required reason at the threshold, with validation and clear feedback.
- Current attendance state shown on the customised Home workspace with quick actions.

A multi-step form process became a focused attendance flow that works on desktop or phone while keeping ERPNext authentication, Employee Checkin records, work-location classification and lateness controls.

### Leave workflow and leave calendar

*Production, workflow and report*

Leave approval needed a defined hierarchy and a calendar that showed the days that matter to a team working Sunday to Thursday.

- Approval hierarchy scenarios, including self-approver behaviour and automatic submission after the final decision.
- Approval and rejection emails that differ depending on how much notice was given, using a rule that compares notice days with the requested leave duration.
- A custom calendar showing today plus the next five working days, skipping Friday and Saturday, with day labels, filters and employee details.

Approvals follow the hierarchy, and the team can see who is out this week without counting days by hand.

## Sales, CRM and documents

### Quotation and proposal print format

*Production, Jinja print format*

ERPNext quotations went out as a plain print, not as the structured technical and financial proposal the business sells with.

- Items and totals grouped by Item Group, with separate child tables for additional and optional services, a payment schedule and terms and conditions.
- Due date and discount date validation, quotation to customer and CRM deal links in the proposal flow.
- A price list rule that finds the matching Currency Exchange record, validates the currency pair and uses date-specific rates.
- A multi-page Jinja, HTML and CSS format with proposal number, subject, logo, section numbering, grouped financial tables and standard typography.
- Every monetary output in the quotation currency rather than a hard-coded symbol.
- Print engineering for browser output: repeated headers and footers, page numbers starting at one, and margin-box headers because counters inside repeated table headers return zero.

Quotation data becomes a branded, multi-page technical and financial proposal that prints correctly from a browser or to PDF.

### Frappe CRM integration and naming

*Production, ERPNext scripting and CRM portal*

Leads, deals and projects needed names people can read and sort, and a deal needed to produce its quotations without retyping.

- Frappe CRM evaluated beside ERPNext CRM, with the differences documented, and CRM Deal working with ERPNext Quotation.
- Lead naming from project type code, country code and project name; deal naming with a numeric sequence and suffix letters when another client shares the project.
- Project type options updated to two-digit codes, with the key built from the code, country and project name.
- Deal sequence reset and validation fixed, including required country code and increment behaviour.
- A deal action to create all linked quotations, first as ERPNext scripting and later as a CRM portal customisation.

Deals and quotations carry names that match how the business talks about projects, and the deal action runs both from ERPNext scripting and in the CRM portal.

### Project naming and supplier filtering

*Production, naming and configuration*

Projects needed a name that carries type, country and place, and purchasing needed suppliers filtered to the company that may actually transact with them.

- Project naming from internal or external type, project type, project name, country code and specific place, with a prefix for internal projects.
- The generated project name fed into the meeting form.
- Company-aware supplier filtering using Allowed To Transact With, with the interface filter treated as separate from server-side permission enforcement.
- Role permissions, User Permissions, department-based access, manager-only controls, workflow states and email routing across several modules.

Records read the way the business refers to them, and access is enforced where it matters rather than only hidden in the interface.

## Production support and troubleshooting

Support work is not a feature list. It is the part that keeps a live system usable.

- Ubuntu and Bench administration for ERPNext v15: app installation checks, missing apps on a site, and site-level diagnosis.
- Nginx and port configuration, verification of listening services, HTTPS and security-header checks, and non-standard port investigation.
- Worker and supervisor troubleshooting, including abnormal short-worker termination, plus scheduler and cron configuration.
- Password-reset rate-limit investigation, and a site that worked over Wi-Fi but failed on mobile networks.
- Server replica testing, rollback and restore planning, plus an incremental backup setup verified with a restore drill.

## Status at a glance

| Work | What it is | Status |
| --- | --- | --- |
| Multi Currency Expense Claim | Custom app, GL posting, Payment Entry generation | Production |
| General Ledger Multi Currency report | Script report wrapping the standard ledger | Production |
| Employee balance and advance reporting | Currency-aware balance reports | Production |
| Budget Settlement and Refund Settlement | Manager decision workflow with receipts | Production |
| Sales Invoice numbering and versions | Custom number beside the real document ID | Production |
| Meeting and minutes management | Lifecycle, timing and follow-up | Production |
| Attendance check-in and check-out | Custom endpoints and mobile pages | Production |
| Leave workflow and calendar | Approval hierarchy and five-day calendar | Production |
| Quotation and proposal print format | Multi-page Jinja format | Production |
| Frappe CRM integration and naming | Lead and deal naming, deal to quotations | Production |
| Project naming and supplier filtering | Naming rules and company-aware purchasing | Production |
| Incremental backup and restore | Incremental backups with a restore drill | Production |

## What was tested

- Happy paths and full or partial advance allocation, including foreign-currency write-off behaviour.
- Exchange differences and rate overrides, checked against the resulting GL entries.
- Cancellation and deletion: submitted Payment Entries, GL reversal, restored outstanding amounts and no orphaned ledger rows.
- Permissions and unauthorised access, department visibility and manager-only actions.
- Duplicate attendance actions, lateness thresholds and session expiry.
- Print pagination, repeated headers and footers, and the printed page edge.

## What this does not claim

No core ERPNext or Frappe accounting logic was modified. No performance percentages, cost savings, user counts or business impact are claimed, because none were measured. Results are qualitative. Earlier iterations of the ledger report had accuracy questions, and the version in production is the final tested one, so this page points at that version rather than claiming every earlier attempt was correct.

---

<div align="center">

**Open to front-end and ERP roles, remote or in Cairo.** Reach me at [ahmedsayed2424@hotmail.com](mailto:ahmedsayed2424@hotmail.com).

</div>
