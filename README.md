# Hodan Hospital Enterprise V12 Demo

A self-contained, browser-based hospital operations demonstration, built on the existing V9 HTML application. Open `Hodan_Hospital_Enterprise_V12_Complete_Demo.html` in Chrome or Edge; no server or installation is required.

> **Demonstration only.** All patient, employee, operational, and financial records are fictional. Login, roles, approvals, and workflows are simulations—not production authentication, authorization, clinical guidance, or ERPNext transactions. Do not enter real patient information or credentials.

## Demo sign-in

| Email | Workspace |
| --- | --- |
| `admin@hodanhospital.com` | Administrator |
| `doctor@hodanhospital.com` | Doctor |
| `nurse@hodanhospital.com` | Nurse |
| `hr@hodanhospital.com` | Human Resources |

Use `123` for all four accounts. Invalid addresses or passwords are rejected by the simulated login form. Sign out to switch roles.

## What is included

- Hodan Hospital colors, logo, slogan, responsive layout, and light/dark theme.
- Preserved V9 module catalog and navigation, with additional modules and functional submenus.
- Executive and role-specific dashboards with date filters, calculated indicators, charts, quick actions, and recent records.
- Browser-local fictional records, including 150 patients, 200 appointments, 150 encounters, 100 laboratory orders/results, 60 imaging orders/reports, 110 chargeable beds, 200 invoices, 150 payments, 100 inventory items, 50 purchase orders, 50 employees, 100 attendance records, 40 leave requests, 50 salary slips, 50 satisfaction surveys, 30 complaints, and 50 tasks.
- Expandable module-to-page-to-form navigation, dashboard module details, and dedicated page views with related forms and records.
- Module workspaces, searchable/filterable/sortable lists, pagination, card/calendar views, bulk status actions, record creation/editing, activity history, comments, and workflow transitions.
- Report center with clinical, financial, inventory, HR, and administration reports; report filters, drill-down, CSV/Excel exports, and print/PDF preview.
- Branded print sheets with the hospital logo, slogan, reference, status, signature area, and a clinical-use disclaimer.
- Global search, notifications, favorites, recently visited workspaces, profile/preferences, local JSON backup/restore, simulated assistant, and presentation mode.

## Module inventory

The original V9 module names and categories are retained. The catalog covers:

- **Patient Access & Experience:** reception, call center, CRM, membership, patient registration, appointments, satisfaction, complaints, and hospital data entry.
- **Clinical & Outpatient:** clinic/OPD, emergency and triage, vital signs, nursing, dental, dressing, day care, immunization, maternity, eye care, physiotherapy, and pediatrics.
- **Admission & Critical Care:** admission, inpatient wards, bed management, ICU/NICU/P-ICU, maternity, nursing director, and discharge/follow-up.
- **Surgery & Theatre:** pre-op, confirmed cases, operating room, recovery, surgery scheduling, and safety checklists.
- **Diagnostics & Blood Bank:** laboratory, supervision, imaging, ultrasound, ECG/ECHO, donations, blood requests, and compatibility records.
- **Pharmacy & Supply Chain:** pharmacy, purchasing, suppliers, stores, inventory, CPO, receipts, and stock movement.
- **Finance & Revenue Cycle:** accounting, billing, finance, CFO, payments, insurance, credit, discounts, budgets, commissions, and financial statements.
- **People & Quality:** HR dashboards, employees, leave, attendance, payroll, training, infection control, recognition, and department checklists.
- **Facilities & Administration:** assets, maintenance, facilities, files, projects, tasks, requests, IT, settings, and administration.
- **Leadership & Intelligence:** CXO, executive dashboards, health/medical reports, MIS, insights, AI demonstration, and reporting center.
- **Marketing & Communication:** digital marketing, marketing, WhatsApp module, and internal communication.
- **Additional Workflows:** patient journey, discharge/follow-up, dialysis, approvals, complaints/quality, and the original operational workspaces.

Role-based visibility is for demonstration only. Some legacy module names and submenu labels are retained as they appeared in V9.

## Form inventory

The forms are organized by workflow and use local demo records:

- **Clinical:** patient registration and appointments; encounters, triage, and vital signs; medication/procedure prescriptions; laboratory orders/results; radiology orders/reports; admission, inpatient, and bed allocation; nursing assessment/care plan, medication administration, and handover; surgical checklists; discharge, referrals, follow-up, blood-bank records, and satisfaction surveys.
- **Finance:** sales invoices, payments, journal entries, purchase invoices, credit notes, advances, expense claims, budgets, bank reconciliation, insurance claims, discounts, commissions, and customer credit limits.
- **Inventory and procurement:** items, suppliers, material requests, RFQs, quotations, purchase orders/receipts, stock entries/reconciliation/transfers, batches, warehouses, reorder requests, and asset maintenance.
- **Human resources:** employees, attendance/check-ins, leave/allocation, shift assignment, contracts, job openings/applicants, onboarding, appraisals, training, salary structures/slips, payroll, promotions, transfers, and recognition.
- **Administration and quality:** complaints/investigations, incident reports/corrective actions, department checklists, maintenance and IT tickets, projects/tasks, management actions, approvals, user management, and audit records.

Forms include required-field validation, status handling, generated references, record editing, and local history. Medication prescriptions have a multi-row demonstration child table; medication names and details must remain fictional and non-actionable.

## Report inventory

- **Clinical:** daily patient visits, OPD/emergency, triage, appointments, doctor/department performance, encounters/diagnoses, admissions/discharges, bed occupancy/length of stay, ICU/NICU, surgery, referrals, lab volume/turnaround/pending results, radiology, ultrasound, ECG/ECHO, and nursing activity.
- **Financial:** profit/loss, balance sheet, cash flow, ledger/trial balance, receivables/payables, revenue/collections, outstanding invoices, discounts, commissions, budget variance, department/pharmacy/lab profitability, and insurance aging.
- **Inventory:** stock balance/ledger/valuation, aging/expiry, reorder/shortage, purchasing/supplier performance, pharmacy consumption, movement, and fast/slow-moving items.
- **HR:** headcount, attendance/absence, leave, payroll/salary, turnover, recruitment, training, performance, and recognition.
- **Administration:** complaints/resolution, tasks, maintenance, asset register, checklists, incidents, user activity, and audit trail.

## Print and presentation

Record and report views provide **Print / save PDF** using a branded A4 print sheet. Prescription printing has a dedicated medication/procedure layout; other document types use a shared branded record format. Every print is marked as a demonstration and not valid for clinical use.

Use **Presentation** in the header or dashboard to open the guided executive walkthrough. Arrow keys move between sections; Escape exits. Browser fullscreen availability depends on the window/browser permissions.

## Local data and privacy

Records and preferences are stored in the browser's local storage (with a session-only fallback if persistent storage is unavailable). **System settings** provides JSON backup and restore, and a demo-data reset. Data is local to the browser profile and is not synchronized to ERPNext or any external service.

## Testing performed

- Both embedded JavaScript blocks pass Node.js syntax compilation.
- Browser checks covered valid sign-in for all four accounts, invalid sign-in, role-specific module visibility, global search, patient record creation, list filtering, status transition, report filtering/results, complaint comments, theme switching, and local persistence.
- Navigation checks covered the styled dashboard header, opening module and record details, expanding nested page/form menus, and global search for workspaces, pages, reports, and records.
- The fictional dataset is seeded once with approximately 1,975 records; subsequent page reloads do not reseed duplicates.
- `git diff --check` passes.

## Known limitations and ERPNext integration

- This is a standalone demo, not a complete or production-ready HIS/ERP. It has no backend, real account verification, server-enforced role permissions, live hospital data, external messaging, or real AI service.
- Data is synthetic and designed for a presentation. Some modules share generic demonstration workspaces/forms; legacy V9 content is retained.
- Reports calculate over the local demo records, but not every named report has a dedicated accounting/clinical calculation or the full set of production filters, charts, and Excel/PDF generators.
- Print output uses a general branded record layout except for the prescription layout; document-specific official forms and regulatory review remain necessary.
- Before ERPNext integration, validate the module/DocType mapping and hospital SOPs, implement server-side authentication and permission checks, define approved clinical and finance workflows, reconcile reports with the chart of accounts, and complete privacy/security, clinical safety, accessibility, and user-acceptance reviews.
