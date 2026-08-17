# One by Glasoft

## Comprehensive MVP Platform Scope

| Document field | Value |
|---|---|
| Product | **One by Glasoft** |
| Category | Multi-industry merchant operations SaaS platform |
| Product owner and operator | Glasoft Limited |
| Primary launch market | Kenya |
| Regional direction | East Africa |
| Document status | Complete product, functional, technical, operational, security, compliance, delivery, and acceptance scope |
| Scope date | 11 August 2026 |
| Primary tagline | **Your whole business. One platform.** |
| Alternative campaign line | **One platform. Every operation.** |
**Swahili campaign line:** **Biashara yote. Mfumo mmoja.**

---

## 1. Document Purpose

This document defines the complete MVP scope for **One by Glasoft**, a configurable operations SaaS web application created, owned, operated, and governed by **Glasoft Limited**.

One by Glasoft shall allow a merchant to create one Merchant Administrator account and one or more branches. Each branch shall operate in exactly one mode:

1. Restaurant
2. Car Wash & Detailing
3. Auto Repair
4. Supermarket & Retail

A merchant may operate several same-industry branches or a mixed portfolio—for example, a supermarket, car wash, garage, and restaurant under one merchant tenant. Each branch retains independent staff assignments, settings, catalogues, stock, operational records, document sequences, transactions, and reports. Authorized merchant leaders receive consolidated oversight.

This scope defines the platform purpose, account hierarchy, subdomain and authentication model, shared modules, Glasoft Billing Engine, offline payment rules, Kenyan tax and eTIMS baseline, four vertical operating modes, pages, workflows, data model, business rules, architecture, non-functional requirements, delivery phases, risks, metrics, and acceptance criteria.

> **One by Glasoft is a launch-ready commercial product delivered under one unified architecture and brand. All four operating modes—Restaurant, Car Wash & Detailing, Auto Repair, and Supermarket & Retail—are mandatory launch deliverables and shall be fully implemented, integrated, tested, secured, and production-ready before public commercial launch. The term MVP defines the approved feature boundary for the initial release; it does not permit incomplete modes, prototypes, placeholders, demonstration-only functionality, or deferred core workflows.**

So there is no ambiguity **“Launch-ready”** is explicitly defined as:

> **Launch-ready means the product is suitable for deployment to real merchants and real users in a production environment, with all in-scope workflows functioning end to end, role and permission controls enforced, data persisted correctly, billing and financial controls operational, reporting functional, security and audit requirements implemented, integrations appropriately handled, critical defects resolved, deployment procedures established, backups and recovery configured, monitoring active, and acceptance testing completed.**

---

## 2. Product Identity and Positioning

The master product name shall always be written as **One by Glasoft**. “One” shall not be used alone in legal documents, invoices, metadata, app listings, marketing, or customer communications because the complete composite provides the actual product identity.

**Category descriptor:** The merchant operations platform.

**Positioning statement:**

> **One by Glasoft is a configurable merchant operations platform that gives East African SMEs one place to manage sales, services, orders, inventory, customers, employees, payments, expenses, and business performance.**

**Short position:** The operating platform for East African businesses.

| Brand level | Required name |
|---|---|
| Master product | **One by Glasoft** |
| Category | **Merchant Operations Platform** |
| Mode | **Restaurant** |
| Mode | **Car Wash & Detailing** |
| Mode | **Auto Repair** |
| Mode | **Supermarket & Retail** |

The branch setup prompt shall read: **Choose how this branch operates**.

Separate names such as “One Auto” or “One Restaurant” shall not be introduced. The product promise is one merchant identity, branch system, staff-access model, customer environment, inventory framework, billing ledger, audit trail, and reporting environment with industry-specific workflows.

---

## 3. Platform Purpose and Required Outcomes

One by Glasoft shall give SME merchants a dependable digital operating system that captures daily activity from initiation through completion and converts it into controlled, searchable, auditable operational and financial records.

It shall replace or reduce:

- Paper job cards, order books, stock books, and shift sheets.
- Handwritten quotations, invoices, receipts, and inspection forms.
- Disconnected spreadsheets.
- WhatsApp instructions used as the only operational record.
- Standalone cash registers with no stock or user accountability.
- Shared staff credentials.
- Manually consolidated branch reporting.
- Unrecorded discounts, refunds, voids, stock adjustments, and reversals.
- Delayed owner visibility.

The platform shall create a verifiable chain between the customer, branch, responsible employee, product or service, authorizing record, invoice, external payment evidence, receipt or correction, and immutable audit event.

### 3.1 Outcomes

1. Account for every sale, service, order, vehicle, job, payment, stock movement, shift, and sensitive action.
2. Separate branch operations while allowing consolidated merchant oversight.
3. Bind staff to explicit branches and roles.
4. Reduce revenue leakage from unrecorded work, false refunds, missing stock, unauthorized discounts, and unverifiable payments.
5. Give front-line staff task-specific interfaces.
6. Give end-users transparent access to linked records, approvals, invoices, receipts, and service histories.
7. Give Finance and Audit users defensible evidence.
8. Support Kenyan electronic invoicing and tax compliance without misrepresenting internal documents as KRA-compliant.
9. Give Glasoft controlled merchant lifecycle, subscription, support, security, and audit governance.
10. Provide an extensible base for future merchant modes.

### 3.2 Cross-industry problems addressed

- Omitted transactions and weak payment reconciliation.
- Unclear stock balances and undocumented adjustments.
- Inconsistent prices and uncontrolled discounts.
- Finalized financial records being silently edited.
- Poor work-in-progress visibility.
- Customer disputes about work, damage, price, items, or payment.
- Missing accountability for staff actions.
- Operational records disconnected from financial outcomes.
- Weak privacy, retention, export, and access controls.

---

## 4. Binding Scope Decisions

### 4.1 Branch authority

- The Merchant Administrator self-registers the merchant tenant and remains its root authority.
- The Merchant Administrator creates, activates, suspends, archives, and configures branches.
- The Merchant Administrator creates or invites the first Merchant Human Resource authority.
- HR creates and manages human staff accounts and branch assignments.
- HR cannot create a legal or commercial branch without Merchant Administrator authority.

This resolves the source conflict between Administrator-created and HR-created branches by separating branch creation from staff provisioning.

### 4.2 One mode per branch

- A branch uses one primary operating mode.
- A merchant may create differently configured branches.
- A mode change after live transactions requires a controlled migration, support authorization, validation, and audit event.
- A transaction-free branch may change mode after explicit Administrator confirmation.
- Two modes at one physical address require two logical branches with separate ledgers and staff permissions.

### 4.3 Meaning of “each account has its own subdomain”

“Account” means a logical portal or account boundary, not a public subdomain containing each employee’s name or email. Dedicated subdomains shall exist for platform control, end-users, merchant governance, and merchant branch portals. Backend authorization—not knowledge of a URL—grants access.

### 4.4 Offline end-user-to-merchant payments

For the MVP:

- One by Glasoft shall not hold, transmit, route, settle, or custody customer money.
- Customers pay the merchant outside the platform through cash, an external M-Pesa till/paybill, external card terminal, bank transfer, cheque, voucher, or approved credit.
- Authorized staff record and validate evidence.
- The platform calculates balances, detects duplicate references, records reconciliation, and issues receipts after validation.
- The MVP shall not initiate STK Push, capture card details, or present Glasoft as a payment processor.

### 4.5 Two billing ledgers

The Glasoft Billing Engine shall keep two distinct ledgers:

1. **Merchant Operational Billing:** merchant-to-end-user invoices and external payment records.
2. **Platform Commercial Billing:** Glasoft-to-merchant subscription, branch, storage, messaging, usage, or contractually approved performance-based charges.

An end-user payment to a merchant is never a payment to Glasoft.

### 4.6 Effective-dated tax rules

The platform shall not apply 16% VAT to every item or 5–10% withholding tax to every supplier payment. Tax treatment depends on registration, supply class, counterparty, transaction type, residence, threshold, exemption, and effective law. Tax rules shall be effective-dated and configurable.

### 4.7 End-user accounts remain optional for service

Merchants may serve guests. A General End-User account may later claim a record through verified linking. Account creation shall not be required merely to buy an item, receive service, or obtain a receipt.

---

## 5. Target Market

The initial market is Kenya, followed by East African expansion. The MVP shall serve owner-managed SMEs transitioning from paper, spreadsheets, informal messaging, or basic cash registers. It shall support smartphones, tablets, laptops, desktops, and touchscreen POS devices, with low-bandwidth resilience.

### 5.1 Restaurant

Table-service restaurants, quick-service restaurants, cafés, takeaway businesses, delivery-focused kitchens with staff-entered orders, bars and restaurants, and small restaurant groups.

### 5.2 Car Wash & Detailing

High-volume car washes, premium washes, detailing studios, paint-correction and ceramic-coating specialists, and mobile-detailing operations with an administrative branch.

### 5.3 Auto Repair

General garages, service centres, independent mechanics, auto electrical shops, brake/suspension specialists, engine/transmission shops, tyre/alignment centres, diagnostics businesses, body/paint shops, and fleet workshops.

### 5.4 Supermarket & Retail

Independent supermarkets, minimarts, convenience and grocery stores, neighbourhood retail shops, and small chains requiring barcode POS, purchasing, stock, suppliers, shifts, expenses, and loss controls.

---

## 6. Tenant and Branch Operating Model

```mermaid
flowchart TD
    A["Glasoft Platform"] --> B["Merchant Tenant"]
    B --> C["Restaurant Branch"]
    B --> D["Supermarket Branch"]
    B --> E["Car Wash Branch"]
    B --> F["Auto Repair Branch"]
    C --> G["Assigned Staff"]
    D --> H["Assigned Staff"]
    E --> I["Assigned Staff"]
    F --> J["Assigned Staff"]
```

### 6.1 Platform level

Glasoft controls platform settings, Super Administrators, merchant lifecycle, feature flags, plan entitlements, country/tax templates, security monitoring, support, and platform commercial billing.

### 6.2 Merchant tenant

A tenant represents one subscribing organization and contains its identity, Administrator, branches, staff, policies, customer-sharing settings, consolidated reports, subscription, and tax identity. Every owned record carries an immutable tenant key.

### 6.3 Branch

A branch contains:

- Identity, contacts, address, hours, logo, and tax point.
- One mode.
- Staff assignments.
- Local products, menus, services, labour, packages, prices, tables, registers, work bays, and settings.
- Inventory balances and movements.
- Operational transactions.
- Document sequences.
- Payment, tax, reporting, and audit attribution.

Every branch record carries merchant and branch identifiers.

### 6.4 Staff assignment

- Every Merchant Staff user belongs to one merchant.
- Every operational staff user has at least one branch assignment.
- Merchant-wide HR, Finance, Audit, or Administration access is explicit.
- Multi-branch assignment requires HR action and permission.
- Every action records active branch context.
- Deactivation blocks new access and revokes sessions while preserving historical attribution.

### 6.5 Customer and end-user identity

Merchant customer records remain merchant-controlled operational records. A General End-User platform identity may link to records from several merchants but does not own or alter merchant financial truth. Each merchant remains responsible for lawful customer processing; Glasoft acts under its contractual data role.

---

## 7. Accounts, Roles, and Responsibilities

### 7.1 Super Administrator

**Owner:** Glasoft Limited. **Scope:** Entire platform. **Creation:** Privileged Glasoft-controlled provisioning only.

The account shall:

- Approve, activate, suspend, reactivate, and close merchant tenants.
- Configure plans, entitlements, billing cycles, minimum charges, usage rules, credits, penalties, and contractually approved performance pricing.
- Maintain country, currency, tax-class, and compliance templates.
- Configure OTP, session, file, retention, and security policies.
- Monitor integrations, jobs, queues, storage, suspicious logins, and platform health.
- Review platform metrics and audit records.
- Enter time-bound, reason-bound, fully logged support access.
- Never silently alter merchant transactions.

Access shall use named accounts, Glasoft authorization, magic link or stronger login, mandatory MFA, short sessions, and immutable privileged logs.

### 7.2 General End-User

**Owner:** Individual customer. **Scope:** Own linked records. **Creation:** Self-registration with verified contact.

The account shall:

- Link safely to merchant customer records.
- View released orders, jobs, vehicles, bookings, quotations, approvals, invoices, receipts, balances, and service histories.
- Approve or decline estimates and additional work.
- Download merchant-released documents.
- Receive and control notifications.
- Request correction, export, unlinking, or deletion review subject to legal retention.
- Never see another individual’s data or edit merchant payment/tax truth.

### 7.3 Merchant Administrator

**Scope:** Entire merchant tenant. **Creation:** Self-registration, verification, and platform activation.

The account shall:

- Maintain merchant legal, trading, tax, and contact identity.
- Create and govern branches and modes.
- Establish the first HR authority.
- Set policies, approval thresholds, branch limits, customer-sharing, and document standards.
- Review consolidated dashboards and branch comparisons.
- Govern tenant-wide Finance, HR, and Audit authority.
- View subscription, usage, Glasoft invoices, credits, and plan details.
- Request exports, closure, and controlled migrations.

### 7.4 Merchant Branch Account

This is a logical operating context rather than a single employee identity. It localizes configuration and attributes every operational, staff, inventory, customer, financial, notification, and audit event to the branch.

### 7.5 Merchant Human Resource

HR shall:

- Create staff profiles.
- Verify active staff emails.
- Assign branches, roles, staff numbers, titles, departments, and employment states.
- Invite, activate, suspend, transfer, reactivate, and deactivate users.
- Terminate sessions.
- Review invitations, locks, and login history.
- Enforce incompatible-role rules.
- Require another authority for self-escalation.

The MVP HR scope is identity and access governance, not payroll, leave, attendance, or comprehensive personnel administration.

### 7.6 Merchant Audit

Audit shall:

- Read authorized operational, financial, inventory, tax, user, document, and audit records.
- Search by branch, user, time, entity, action, session, or risk.
- Review before/after values.
- Review discounts, voids, refunds, reversals, stock adjustments, variances, exports, role changes, and support access.
- Export watermarked audit reports with export logging.
- Add separate review notes without changing evidence.

### 7.7 Merchant Finance

Finance shall:

- Configure allowed external payment methods.
- Validate, reject, reconcile, reverse, and report payment evidence.
- Issue invoices, receipts, statements, credit notes, and approved adjustments.
- Manage deposits, partial/split payments, balances, refunds, write-offs, and enabled customer credit.
- Maintain authorized tax settings.
- Review VAT, WHT, revenue, payment, expense, shift, receivable, supplier, and platform-billing reports.
- Review Glasoft subscription invoices and record merchant-to-Glasoft payment.

### 7.8 Merchant Inventory

Inventory shall:

- Maintain products, parts, ingredients, supplies, consumables, batches, locations, SKUs, barcodes, units, costs, prices, reorder levels, and suppliers.
- Prepare purchase orders and receive full or partial deliveries.
- Record issues, returns, damage, expiry, quarantine, wastage, internal use, and approved transfers.
- Conduct stock counts and submit variances.
- Never change a quantity without a stock movement.

### 7.9 Merchant Front Office

Front Office shall:

- Search, create, and update customers.
- Create bookings, appointments, walk-ins, service requests, vehicle check-ins, and orders.
- Select products/services and initiate quotations, bills, and invoices.
- View customer-facing prices but not restricted costs.
- Record instructions, consent, and acknowledgement.
- Send approved communications.
- Record payment evidence only with cashier permission.

### 7.10 Cross-mode roles

| Role | Core authority |
|---|---|
| Branch/Operations Manager | Daily operations, assignments, permitted approvals, exceptions, local dashboards |
| Cashier/POS Operator | Register/shift, sales or bills, payment evidence, receipts, controlled returns |
| Procurement Officer | Suppliers, purchase-order preparation, deliveries, procurement reporting |
| Customer Service | Status, communications, complaints, feedback; no financial or stock edits |

### 7.11 Vertical roles

| Mode | Specialized roles |
|---|---|
| Restaurant | Restaurant Manager, Waiter/Server, Kitchen Staff, Kitchen Supervisor, Preparation Station, Delivery Dispatcher |
| Car Wash & Detailing | Wash Supervisor, Attendant, Detailer, Quality Controller |
| Auto Repair | Workshop Manager, Service Advisor, Mechanic/Technician, Parts Officer, Quality Controller |
| Supermarket & Retail | Store Manager, Retail Cashier, Stock Clerk, Pricing Officer, Loss Prevention Reviewer |

One employee may hold multiple compatible roles. The system shall compute the union of allowed permissions and preserve the role used for each sensitive action.

---

## 8. Subdomain and Portal Architecture

Illustrative production addresses:

| Portal | Address pattern |
|---|---|
| Public/merchant registration | `www.onebyGlasoft.com` |
| General End-User | `my.onebyGlasoft.com` |
| Super Administrator | `control.onebyGlasoft.com` |
| Merchant governance | `{merchant}-admin.onebyGlasoft.com` |
| Merchant HR | `{merchant}-hr.onebyGlasoft.com` |
| Merchant Finance | `{merchant}-finance.onebyGlasoft.com` |
| Merchant Audit | `{merchant}-audit.onebyGlasoft.com` |
| Branch operations | `{merchant}-{branch}.onebyGlasoft.com` |

Specialized experiences use protected routes such as `/kitchen`, `/pos`, `/my-jobs`, and `/quality-control`.

Rules:

- Slugs contain no employee name, phone, or email.
- Backend authorization independently validates user, merchant, branch, and portal context.
- A mismatch is denied and audited.
- Cross-subdomain entry uses short-lived exchange tokens, not broadly scoped cookies.
- TLS is mandatory.
- Unknown or archived slugs return neutral errors.
- The URL never grants permission.

---

## 9. Authentication, OTP, and Account Status

### 9.1 Merchant Staff login

All Merchant Staff users shall use a **Magic OTP PIN sent to verified email** after the platform confirms:

1. A matching staff profile exists.
2. The profile and email are active and verified by HR.
3. At least one role and branch assignment is active.
4. The requested portal matches the merchant/branch assignment.
5. The merchant and branch are operational.

Ordinary Merchant Staff shall not use passwords in the MVP.

### 9.2 OTP controls

- Six random numeric digits or equivalent strength.
- 10-minute validity.
- New code invalidates older unused codes.
- Five verification attempts per challenge.
- Secure one-way OTP representation; raw values never stored.
- One-time consumption.
- Rate-limited request and resend.
- Neutral responses that do not disclose account existence.
- Temporary lock and audit event after repeated failure.
- Logged email-delivery failures without OTP content.

### 9.3 Invitation

HR creates a profile, assigns scope and role, sends an expiring invitation, the employee verifies email, HR policy activates the assignment, and the user can then request OTP only from an assigned portal. Email changes require reverification and session revocation.

### 9.4 General End-User

End-users use passwordless email OTP. Verified phone OTP may be added with a supported provider and lawful consent. Record linking and high-value approvals may require step-up verification.

### 9.5 Merchant and Super Administrators

Merchant Administrators require step-up verification for branch deletion/archive, HR authority changes, tax identity changes, full exports, tenant closure, subscription authority, and privileged support approval.

Super Administrators require Glasoft-controlled authorization, mandatory MFA, device/risk checks, and short sessions.

### 9.6 Session rules

- Sessions carry user, merchant, active branch, roles, issue/expiry, and device identifiers.
- High-risk portals use shorter inactivity timeouts.
- Deactivation, suspension, or role removal revokes sessions.
- Users can view and terminate sessions.
- Privilege changes require token refresh or reauthentication.
- Sensitive actions record session/device context.

### 9.7 States

| State | Access |
|---|---|
| Invited | No operational access |
| Pending verification | No operational access |
| Pending activation | No operational access |
| Active | OTP login allowed |
| Locked | Temporarily blocked |
| Suspended | Blocked; sessions revoked |
| Deactivated | Blocked; history retained |
| Archived | Blocked; history retained |

---

## 10. Merchant, Branch, Staff, and End-User Onboarding

### 10.1 Merchant registration data

- Trading and legal name.
- Entity type and registration number.
- KRA PIN and VAT status where applicable.
- Primary intended mode.
- Country, county, city, address.
- Phone, Administrator name, verified email.
- Currency, time zone, expected branches and staff.
- Acceptance of Terms, Privacy Notice, Data Processing terms, and Acceptable Use policy.

Lifecycle: Draft → Email Verified → Submitted → Review → Approved → Trial/Subscription Pending → Active, with Rejected/Suspended/Closed states. Manual decisions require reason, user, and timestamp.

### 10.2 First branch

1. Enter branch identity, code, address, contacts, and hours.
2. Select one mode.
3. Confirm currency, tax point, document prefixes, and payment methods.
4. Configure a starter catalogue or import it.
5. Configure prices and tax classes.
6. Create/invite initial HR.
7. HR creates branch staff.
8. Complete a mode-specific test transaction.
9. Activate live operation.

### 10.3 Additional branch

An Administrator may copy non-transactional templates from a same-mode branch: role templates, catalogue structure, tax classes, inspection/checklist templates, notifications, and reports. Live stock, customers, invoices, payments, shifts, audit events, and document numbers shall not be copied as transactions.

### 10.4 End-user linking

End-users create a profile with verified email, optional verified phone, preferred language, and communication choices. A merchant link requires a merchant invitation, verified matching identifier plus a record factor, receipt/service claim code, or merchant-assisted review.

Controls:

- No name-only matching.
- A licence plate alone cannot claim a vehicle.
- A reused phone number cannot expose old history.
- Merchants cannot see an end-user’s other merchant relationships.
- Disputed links are frozen.
- Unlinking removes portal access but does not erase lawfully retained merchant records.

| Mode | Linked end-user view |
|---|---|
| Restaurant | Orders, bill, receipt, status, feedback |
| Car Wash & Detailing | Booking, check-in, quotation, job status, invoice, receipt, summary |
| Auto Repair | Vehicle, released findings, estimates, approvals, job status, invoice, receipt, recommendations, history |
| Supermarket & Retail | Identified purchases, receipts, returns, enabled credit statement |

---
## 11. Shared Platform Modules

The following modules shall serve all branch modes. A mode may expose a specialized interface while using the same governed records.

### 11.1 Merchant and branch dashboard

Merchant dashboard:

- Revenue, payments, balances, expenses, estimated gross profit, and transaction count by branch and mode.
- Branch status, active staff, open exceptions, subscription position, usage, and Glasoft invoices.
- Drill-down with permission checks.
- Comparisons by day, week, month, custom range, branch, and mode.

Branch dashboard:

- Mode-specific work in progress.
- Sales and validated payments.
- External payment reconciliation exceptions.
- Open shifts and register variances.
- Low/out-of-stock and expiry alerts.
- Discounts, voids, returns, refunds, delays, rework, and overdue balances.
- Quick actions allowed to the user.

Confidential cost and profitability metrics shall be hidden from unauthorized staff.

### 11.2 Customer management

Common customer fields:

- Permanent internal ID.
- Individual, company, fleet, institutional, or credit-customer type.
- Name, phone, alternative phone, email, address.
- Tax/business details where needed.
- Preferred contact method, communication consent, notes.
- Linked vehicles where applicable.
- Branch relationships, transaction history, total spend, balances.
- Created/updated attribution and duplicate-review state.

Requirements:

- Search by name, phone, email, customer number, company, or licence plate where relevant.
- Detect likely duplicates without automatically merging them.
- Merge only with authorized review and retained provenance.
- Allow guest transactions.
- Restrict sensitive fields by permission.
- Preserve history after contact changes or deactivation.

### 11.3 Unified catalogue framework

The shared catalogue shall support different item types:

- Retail product.
- Menu item.
- Ingredient.
- Vehicle service.
- Labour service.
- Part.
- Consumable.
- Package/bundle.
- Modifier/add-on.
- Non-stock job item.

Common attributes include name, code/SKU, barcode where relevant, description, category, unit, cost, selling price, tax class, active state, branch availability, image, supplier, and effective dates. Mode-specific fields remain in typed extensions rather than an ungoverned generic field store.

### 11.4 Inventory, purchasing, and suppliers

Inventory shall support:

- Branch/location-specific on-hand, reserved, available, quarantined, damaged, and expired quantities.
- Opening stock, receipt, sale/use, return, issue, wastage, expiry, damage, count adjustment, internal consumption, and transfer movements.
- Units of measure and controlled conversions.
- Reorder level and low-stock alerts.
- Optional batch, lot, manufacture date, and expiry.
- Average cost for MVP reporting; another costing method only after explicit design.
- Stock count sessions with blind count, variance, reason, approval, and posting.
- No direct balance edits.

Supplier records shall contain identity, contacts, registration/tax fields, payment terms, products supplied, credit terms, status, and notes.

Purchase orders shall support Draft → Pending Approval → Approved → Sent → Partially Received → Fully Received → Cancelled. Receipt shall capture ordered, received, rejected, damaged, actual cost, batch, expiry, invoice/delivery note, date, and receiving employee. Supplier returns and basic balances shall be visible.

### 11.5 Expenses

Expense records shall include category, amount, date, branch, payee, payment method, external reference, description, attachment, recorder, approval state, and audit history. Examples include rent, electricity, water, gas, internet, transport, repairs, packaging, cleaning, petty cash, marketing, security, and staff meals.

The platform may show revenue minus recorded direct costs and expenses as an **operational estimate**. It shall not label this formal accounting profit because payroll, depreciation, accruals, tax liabilities, and other accounting entries are outside the MVP.

### 11.6 Registers and shifts

Where used, a register has a branch, name, terminal, cashier, and state. Shift flow:

1. Cashier opens shift and records float.
2. Sales, refunds, and cash movements are attributed to the shift.
3. Cashier initiates close.
4. Cashier enters actual cash before seeing expected cash.
5. System calculates expected amount and variance.
6. Cashier explains the variance.
7. Manager reviews material differences.
8. System locks the closed shift and produces a report.

Cash additions, removals, safe drops, petty-cash withdrawals, and corrections require amount, reason, employee, and approval as configured.

### 11.7 Documents and media

The platform shall generate or store:

- Quotations and estimates.
- Check-in acknowledgements.
- Job cards and service summaries.
- Bills, invoices, receipts, credit notes, refund records, and statements.
- Purchase orders, goods receipts, supplier returns, stock-count reports, and shift summaries.
- CSV/Excel-compatible exports and formatted PDFs.
- Photos and supporting attachments.

Documents require unique merchant/branch sequences, issue time, creator, status, revision/correction history, and secure access. Reprints shall not create new transactions. Photos shall store branch, related record, stage, uploader, timestamp, description, size, and integrity metadata. Images shall be compressed and subject to plan limits.

### 11.8 Notifications

MVP channels:

- In-app notifications.
- Transactional email.
- Downloadable/shareable links and copyable WhatsApp text.

Direct WhatsApp Business API, SMS, and push notifications are post-MVP integrations.

Each notification shall store recipient, channel, template/version, related record, creation, send attempt, delivery state when available, failure, and user action. Staff shall not send arbitrary bulk marketing through transactional channels. Marketing consent remains separate.

### 11.9 Search, filters, exports, and saved views

Lists shall support authorized search, filters, sorting, pagination, date ranges, branch, state, responsible employee, and export. Large exports run in the background, expire, and are audit-logged. Users may save private views; shared views require permission.

### 11.10 Audit and exception management

Audit events shall capture actor, role, merchant, branch, session/device, action, entity, record ID, timestamp, previous/new values or change set, reason, source, and correlation ID.

Mandatory events include:

- Login success/failure, OTP lock, session revocation.
- Staff/role/branch changes.
- Price/cost/tax changes.
- Discounts, complimentary items, cancellations, voids, refunds, reversals, write-offs.
- Invoice finalization, credit notes, payment validation/rejection.
- Stock adjustment, count variance, damage, expiry, and supplier return.
- Register closure and variance.
- Customer approval and checkout override.
- Data exports, support access, retention actions, and integration failures.

Completed financial events shall not be deleted. Corrections use reversal, credit note, refund, or adjustment records.

---

## 12. Glasoft Billing Engine

### 12.1 Purpose

The Glasoft Billing Engine establishes validated financial truth, role separation, traceability, merchant monetization, and correction discipline. It calculates and records; it does not process end-user money in the MVP.

### 12.2 Ledger A: Merchant Operational Billing

The operational ledger shall:

- Build invoices/bills from completed or authorized products, services, labour, parts, charges, discounts, and taxes.
- Support Draft, Issued, Partially Paid, Paid, Overdue, Voided, Partially Refunded, Refunded, and Written Off states as applicable.
- Keep operational and payment status separate.
- Support deposits, full, partial, split, credit, and overpayment handling.
- Maintain amount due, externally paid, refunded, credited, and outstanding.
- Lock finalized invoice lines against silent editing.
- Require credit/debit note, void, or replacement workflow for correction.
- Generate a numbered receipt only after allowed validation.
- Preserve links to originating order, job, sale, branch, user, customer, and tax event.

### 12.3 Offline payment record

Each record shall contain:

- Invoice/bill.
- Amount and currency.
- Method.
- Date/time paid and date/time recorded.
- External transaction reference.
- Payer description where lawful.
- Recorder and validator.
- Evidence attachment where required.
- Reconciliation state and batch/statement reference.
- Notes, rejection reason, reversal linkage, and audit history.

Methods may include cash, external M-Pesa, external card terminal, bank transfer, cheque, voucher, customer credit, complimentary authorization, and configurable other methods.

Validation states: Recorded → Pending Validation → Validated → Rejected, with Reversed and Refunded terminal corrections.

Controls:

- Configurable dual control so recorder cannot validate.
- Normalized duplicate-reference detection within merchant/method/time context.
- Idempotent submission.
- No deletion of validated payments.
- Reversal requires authority and reason.
- Refund is distinct from reversal.
- Cash evidence uses shift/register reconciliation rather than an external reference.
- M-Pesa reference remains merchant-entered until an approved integration exists.

### 12.4 Ledger B: Glasoft Platform Billing

Glasoft shall configure plan versions with:

- Base recurring fee.
- Included branches, staff, storage, transactions, exports, and messages.
- Additional branch/user/storage/message/usage charges.
- Trial, proration, credit, discount, tax, grace, and suspension rules.
- Optional contract-specific percentage-of-recorded-revenue fee and minimum billing floor.
- Weekly, fortnightly, monthly, or contract-defined invoice cycles.

Each platform invoice shall show calculation inputs, plan version, period, usage, adjustments, tax, total, payments, balance, due date, and dispute state.

Merchant operational data used for a percentage charge shall be frozen into a reproducible billing snapshot. Later merchant corrections create a future adjustment; they do not silently rewrite an issued Glasoft invoice.

Platform billing states: Draft → Calculated → Review Required/Approved → Issued → Partially Paid/Paid/Overdue → Disputed/Adjusted/Credited/Voided.

Suspension shall follow configured notice and grace rules. Security or fraud suspension may be immediate. Ordinary overdue suspension shall preserve merchant data and read-only export/access required by contract; it shall not erase records.

### 12.5 Separation of duties

| Action | Default authority |
|---|---|
| Configure customer-facing catalogue price | Branch Manager or authorized Finance |
| Initiate bill | Front Office/POS/operational workflow |
| Apply ordinary discount | Role-limited user |
| Approve threshold-exceeding discount | Manager/Finance |
| Record external payment | Cashier/Finance |
| Validate payment | Finance or configured independent validator |
| Void/refund/reverse | Finance plus approval policy |
| View immutable evidence | Audit |
| Configure Glasoft plan | Super Administrator |
| Review Glasoft invoice | Merchant Administrator/Finance |

---

## 13. Kenyan Tax and eTIMS Scope

### 13.1 Compliance baseline

As of this scope date, KRA describes the general VAT rate as 16%, a zero rate for specified supplies, and exempt supplies under the VAT Act. KRA also states that VAT registration generally applies when taxable supplies reach KES 5 million annually, subject to the law and voluntary registration conditions. [KRA VAT guidance](https://www.kra.go.ke/individual/filing-paying/types-of-taxes/value-added-tax)

KRA’s withholding-tax guidance shows rates vary materially—for example, current guidance lists resident management/professional/training fees at 5%, resident contractual payments at 3%, and different rates for non-residents and other payment types. It also requires remittance within five working days for applicable withholding income tax. [KRA withholding-tax guidance](https://www.kra.go.ke/helping-tax-payers/faqs/everything-about-withholding-tax)

KRA states that persons engaged in business are required to onboard eTIMS and issue electronic tax invoices, including non-VAT businesses, with specified buyer-initiated invoicing cases and exclusions. [KRA eTIMS guidance](https://www.kra.go.ke/business/etims-electronic-tax-invoice-management-system/learn-about-etims/what-is-etims)

These links establish the product baseline but do not replace professional tax configuration for each merchant.

### 13.2 Tax configuration

Required records:

- Country/jurisdiction.
- Merchant KRA PIN and VAT obligation.
- Branch tax point and eTIMS device/branch identity.
- Tax class: standard, zero-rated, exempt, out-of-scope, or another approved class.
- Effective-from/to dates.
- Inclusive or exclusive price treatment.
- WHT payment category, payer obligation, payee residency, threshold/exemption, rate, and final/advance treatment.
- Source/approval metadata and change history.

Only authorized Finance users may assign tax treatment, within Glasoft-maintained templates. A merchant cannot alter a statutory template rate; it selects lawful classes and obligations. Any override requires privileged review and audit.

### 13.3 VAT behavior

- VAT applies only when the merchant and supply are configured as taxable.
- Invoice lines store tax class and effective rate used at issue time.
- Later rate changes do not rewrite issued documents.
- Inclusive pricing derives taxable value and tax consistently.
- Discounts reduce the taxable base according to configured treatment.
- Returns and reductions use a traceable credit note.
- Reports show output tax, taxable value, zero-rated and exempt value, credit notes, and period totals.

### 13.4 Withholding tax behavior

- WHT is a supplier/payee payment event, not an automatic customer surcharge.
- The engine determines a candidate rule from category, residence, date, threshold, and merchant obligation.
- Finance confirms applicability before posting.
- Supplier payment records show gross amount, withheld amount, net paid, rate, remittance state, and certificate reference.
- Certificate generation in One is documentary support; an official KRA certificate status/reference must be recorded.
- End-users do not ordinarily see supplier WHT.

### 13.5 eTIMS delivery requirement

KRA provides system-to-system integration through OSCU for always-online invoicing and VSCU for systems that are not always online, subject to development, testing, vetting, and certification or use of a verified integrator. [KRA system-to-system integration](https://www.kra.go.ke/business/etims-electronic-tax-invoice-management-system/learn-about-etims/etims-system-to-system-integration)

The MVP shall implement two controlled stages:

1. **Pilot/manual-compliance stage:** merchant uses eTIMS separately; One records official eTIMS invoice/credit-note identifiers and status. A One document not transmitted to eTIMS shall be labelled internal/pro forma as appropriate and shall not be represented as the official electronic tax invoice.
2. **Commercial integration stage:** One integrates through Glasoft certification or a KRA-verified third-party OSCU/VSCU route. It stores request/response, official identifiers, date, status, retry, rejection, and correction linkage.

Production launch shall not claim direct eTIMS compliance until the integration path is approved and validated. Integration failure shall queue safe retry, prevent duplicate official issuance, and surface a Finance exception.

### 13.6 Tax responsibility

Glasoft supplies configurable software and rule templates. The merchant remains responsible for its registration, item classification, filings, remittance, supporting records, and professional advice. Glasoft Super Administrators may update templates but shall not silently change issued merchant documents.

---

## 14. Restaurant Mode

### 14.1 Core workflow

```mermaid
flowchart TD
    A["Create Order"] --> B["Send to Kitchen"]
    B --> C["Prepare"]
    C --> D["Ready"]
    D --> E["Serve or Dispatch"]
    E --> F["Validate External Payment"]
    F --> G["Receipt and Close"]
```

Preparation and payment states remain separate.

### 14.2 Setup

- Restaurant identity, hours, taxes, service/delivery charges, payment methods, receipt settings.
- Branch tables and capacities.
- Menu categories, items, variants, modifiers, add-ons, prices, images, preparation time, station, tax, availability, recipe link.
- Preparation stations such as main kitchen, grill, bar, coffee, and dessert.
- Register, shift, and approval thresholds.

### 14.3 Tables

Create, edit, combine, transfer, assign waiter, and track table state:

Available → Occupied → Order Placed → Preparing → Ready → Awaiting Payment → Requires Cleaning → Available.

A grid/list is MVP scope; a graphical floor-plan editor is deferred.

### 14.4 POS and order

Order types: dine-in, takeaway, delivery, counter/quick service, and manually entered phone/WhatsApp order.

Staff shall select type/table/customer, search menu, add variants/modifiers, quantities and notes, submit, add later items, request bill, record payment evidence, and issue receipt.

Order fields include number, branch, type, table, customer, staff, items, prices, discounts, taxes, charges, notes, preparation state, payment state, timestamps, and cancellation reason.

Statuses: Draft → Confirmed → Sent to Kitchen → In Preparation → Ready → Served/Dispatched → Completed, with Cancelled.

Sensitive removals after kitchen submission require reason and audit; paid-order modification requires formal correction.

### 14.5 Kitchen display

Kitchen shall see order/type/table, items, quantities, modifiers, notes, time, age, station, priority, and delay. Staff can accept, start, mark ready, or report inability. Delayed tickets are highlighted. Real-time updates target two seconds under normal conditions.

Station routing is included when configured. A general queue remains available for simple restaurants.

### 14.6 Billing, payment, and receipt

Bill calculation includes subtotal, item/whole-order discount, tax, service charge, delivery charge, rounding, total, externally paid amount, balance, and change. Full, split-method, partial, complimentary, refund, and void workflows follow Billing Engine controls.

### 14.7 Inventory and operations

- Packaged item stock may deduct directly on sale.
- Ingredients support manual movement in the first release.
- Recipe definitions and calculated consumption may be enabled as a controlled high-value MVP addition; fully automated recipe costing follows pilot validation.
- Suppliers, basic purchases, receiving, wastage, expiry, and expenses are included.
- Cashier shifts and reconciliation are mandatory for cash-taking branches.

### 14.8 End-to-end variants

**Dine-in:** assign table → enter order → kitchen prepares → serve → add items if needed → bill → external payment → receipt → cleaning → available.

**Takeaway:** capture optional customer → order → optional prepayment evidence → prepare/package → ready → collect → complete.

**Delivery:** capture customer/address → delivery fee → prepare/package → record dispatcher/rider reference → dispatch → record payment/COD state → confirm delivery. Live rider tracking and route optimization are excluded.

### 14.9 Restaurant reports

Sales by item/category/type/method/hour/staff; orders and average value; preparation time; delayed/cancelled/voided orders; discounts/refunds; shifts and variance; packaged stock; ingredient movements/wastage; expenses; taxes; and end-of-day report.

### 14.10 Restaurant business rules

- Confirmed order requires at least one item.
- Kitchen submission freezes the submitted item version.
- Preparation and payment state cannot be conflated.
- Unavailable items cannot be newly ordered.
- Cancellation after preparation begins requires authorization/reason.
- A closed paid order changes only through controlled correction.
- Table cannot return to Available while an active dine-in order remains.

---

## 15. Car Wash & Detailing Mode

### 15.1 Workflow

Booking/Walk-in → Customer/Vehicle → Check-in/Condition → Services/Quotation → Job Card → Staff/Queue → Checklist → Quality Control/Rework → Invoice/Payment Evidence → Checkout/Receipt/Feedback.

### 15.2 Customer and vehicle

Vehicle fields: registration, make, model, colour, category, approximate year, owner, handling notes, history, condition photos, and damage history. Categories include motorcycle, saloon, hatchback, wagon, compact/full SUV, pickup, van, minibus, and commercial vehicle. Price may vary by service and category.

### 15.3 Bookings and walk-ins

Bookings support public/staff creation, date/time, customer/vehicle, services, estimated duration/price, notes, reschedule, cancellation, no-show, and conversion to job.

Statuses: Pending → Confirmed → Checked In → Completed, with Cancelled/No-show.

Walk-in target: returning vehicle check-in in 30–60 seconds through licence plate/phone search, service selection, price, short inspection, job card, and queue.

### 15.4 Check-in and inspection

Capture arrival, optional odometer/fuel, visible damage, interior condition, items left, instructions, before photos, expected completion, handover person, and receiving staff. Checklists may be lightweight for an ordinary wash and comprehensive for detailing.

Damage classes include scratches, dents, cracked glass, mirrors, trim, upholstery, stains, oxidation, wheels, and warning lights.

### 15.5 Services, packages, quotation

Services support vehicle-category price, duration, instructions, customer description, tax, active state, and checklist.

Typical wash services: exterior wash, underwash, vacuum, dashboard, tyres, engine wash, drying, windows, wax, mats, seats, express wash.

Detailing: deep clean, shampoo/extraction, leather, headliner, odour, decontamination, clay treatment, polishing, paint correction, ceramic coating, headlight, engine bay, wheels, trim, and pet-hair removal.

Packages allow services, add-ons, overrides by authority, and versions. Inspection-based work supports Draft, Sent, Viewed, Approved, Declined, Expired, Converted quotation states.

### 15.6 Job card and live queue

Job card contains number, customer, vehicle, check-in, selected service, approved price, staff, optional bay, timings, checklist, instructions, evidence, history, QC, invoice, and payment state.

Statuses: Awaiting Service → Assigned → In Progress → Paused → Awaiting QC → Rework Required → Ready for Collection → Completed, with Cancelled.

Queue shows plate, category, customer, package, staff, stage, waiting time, stage age, ETA, payment state, and delay. Columns: Waiting, In Progress, QC, Rework, Ready, Completed.

### 15.7 Assignment, checklist, evidence, and quality

Supervisors assign/reassign staff, lead employee, bay, times, pause reason, and delay. Employees view assigned jobs, start/pause, complete checklist, add notes/photos, and request QC.

Photos are stage-labelled: check-in, during, discovered damage, completion, QC issue, checkout.

QC outcomes: Passed, Passed with Notes, Rework Required, Customer Accepted Exception. Rework records failed items, instructions, assignee, and reinspection. A job cannot become Ready without required QC.

### 15.8 Inventory, billing, checkout

Consumables include shampoo, wax, polish, degreaser, dressing, conditioner, ceramic products, cloths, brushes, and disposables. Manual issues and optional service estimates are MVP; automatic deduction requires validated formulas.

Invoice comes from approved job lines. Checkout requires QC, permitted financial state, collector, phone/ID where lawful, release employee, time, final notes, and override reason when applicable.

### 15.9 Reports

Vehicles/jobs by state; bookings/no-shows; duration/delay/rework; staff productivity; services; sales/payment method/balances/discounts/refunds/tax; customers/repeat visits/feedback; inventory movements/low stock/consumption.

### 15.10 Business rules

- Every job belongs to a customer and vehicle and contains a service.
- Price overrides and discounts are logged.
- Evidence cannot be silently replaced.
- Operational and payment completion remain separate.
- QC is required before Ready.
- Checkout holds may only be overridden by authority with reason.

---

## 16. Auto Repair Mode

### 16.1 Workflow and record chain

Customer/Vehicle Check-in → Inspection/Diagnosis → Estimate → Customer Decision → Repair Order → Parts/Labour → Additional Approval when needed → Quality Control → Invoice/External Payment → Checkout → Service History.

Permanent chain:

**Customer → Vehicle → Check-in → Inspection → Estimate → Approval → Repair Order → Invoice → Payment → History**

### 16.2 Vehicle and customer

Vehicle fields include registration, VIN/chassis, make, model, year, body, fuel, transmission, engine number/capacity, colour, mileage, owner/company, fleet number, insurance information, notes, documents, and history.

History includes visits, mileage progression, complaints, findings, approved/declined work, parts, labour, technicians, invoices, payments, photos, recommendations, and warranty returns. Ownership may transfer without erasing history, with access controlled.

### 16.3 Check-in

Capture date/time, mileage, fuel, reported concerns, warning lights, exterior condition, existing damage, items/keys, expected completion, advisor, priority, and inspection authorization. Record inspection-area photos and generate a printable/shareable acknowledgement.

### 16.4 Inspection and diagnosis

Each finding records component, result, condition, diagnostic notes, severity, recommendation, parts, estimated labour, evidence, and urgency.

Classifications: Good, Monitor, Service Soon, Repair Required, Safety Critical, Not Inspected.

Areas include engine, transmission, cooling, brakes, steering, suspension, battery, electrical, lights, tyres, wheels, exhaust, air conditioning, fluids, belts/hoses, body/paint, controls, and road test.

The system shall keep customer complaint, technician diagnosis, recommendation, and customer-approved work as four separate concepts.

### 16.5 Estimate and approval

Estimate contains findings, labour, parts/materials, quantities, prices, discount, tax, total, date, validity, terms, notes, and exclusions.

States: Draft, Sent, Viewed, Partially Approved, Approved, Declined, Revised, Expired, Converted, Cancelled.

Customers may approve all, select items, decline items, or ask for clarification. The approval stores items, customer identity, time, method, signature/comment if used, and recording employee. Methods include secure link, physical signature, email/WhatsApp evidence, phone confirmation recorded by authorized staff, and in-person approval.

Approved versions cannot be silently changed.

### 16.6 Repair order and board

Repair order contains number, vehicle/customer, approved work, technician, priority, promised date, parts, labour, instructions, notes, status, and QC.

Statuses: Awaiting Inspection → Awaiting Approval → Approved/Scheduled → Awaiting Parts/Ready to Start → In Progress/Paused → Additional Approval Required → Quality Check → Ready for Collection → Completed, with Cancelled.

Board cards show plate, vehicle, customer, repair, technician, priority, age in state, ETA, and payment state.

### 16.7 Labour and parts

Labour catalogue fields: name, description, price, duration, vehicle applicability, tax, active state. Job labour records technician, estimated/actual time, selling price, internal cost, state, and notes.

Parts may be stocked catalogue items or job-specific non-stock items. Every receipt, issue, return, damage, customer return, supplier return, or adjustment is a movement linked to the job when applicable.

### 16.8 Additional work

Technician records finding/evidence → parts/labour cost → revised estimate → customer decision → only approved lines enter active repair order. All versions and decisions remain.

### 16.9 Quality control and checkout

QC verifies approved repairs, installed parts, fluids, warning lights/codes, road test, physical condition, tool removal, cleanliness, mileage, notes, and recommendations.

Outcomes: Passed, Passed with Advisory, Returned for Correction, Cannot Complete Due to Declined Work. Repairer and checker are separately recorded even when the same person.

Checkout captures completion, final mileage/fuel, work, recommendations, returned items/keys, payment state, collector, phone/ID where lawful, acknowledgement, notes, and photos. Unpaid release requires manager override and reason.

### 16.10 Reports and rules

Reports: sales, parts/labour, payments, balances, vehicles, open/delayed jobs, approvals, parts waits, technician workload, estimated job/service profit, stock, and adjustments.

Rules:

- No repair line proceeds without permitted approval, except documented emergency/safety policy.
- Declined work remains in history.
- Final invoice originates from completed approved work.
- Finalized invoice correction uses adjustment/credit/void.
- Every payment and status change records actor/time.
- Service history is permanent and chronologically ordered.

---

## 17. Supermarket & Retail Mode

### 17.1 Core questions

The mode shall answer what sold, current stock, reorder need, supplier/purchase source, money received/spent/lost, and responsible employee.

### 17.2 POS

Cashiers shall scan barcode, search name/SKU, browse category/favourites, enter unit/weight quantity where supported, edit cart before payment, view price and authorized stock.

Cart shows product, unit price, quantity, discount, tax, line total, subtotal, total discount/tax, and payable total.

Payment supports cash, external mobile money, external card, bank, store/customer credit, and split methods under Billing Engine rules.

Completion atomically creates sale/payment record, reduces inventory, produces receipt, attributes cashier/register/shift, and updates reports/customer history. Partial completion is prohibited.

### 17.3 Products and barcodes

Fields: name, SKU, barcode, description, category, brand, unit, cost, retail/wholesale price, tax class, reorder level, supplier, image, and state.

Variations such as size, weight, flavour, packaging, or colour are individual sellable SKUs linked to a family.

Barcode controls: manufacturer/internal barcodes, scanner keyboard input, label generation, duplicate prevention, and authorized reassignment.

### 17.4 Stock, batch, and counts

For each SKU: available/reserved/received/sold/returned/damaged/expired/adjusted, reorder, dates, average cost, and value.

Optional per-product batch tracking stores lot, quantity, supplier, cost, manufacture/expiry, and receipt date. Alerts cover expired and configurable near-expiry stock and financial exposure.

Stock count: create scope → blind physical count → compare → reasons → approval → movements → report.

### 17.5 Purchasing and suppliers

Purchase order contains number, supplier, branch, products, quantities, expected costs/tax/total/date, notes, creator, approval. Partial receipts retain open balance. Receiving records rejected/damaged quantity, cost, batch/expiry, delivery note, date, and receiver.

Basic supplier ledger shows purchases, payments, returns, credit notes, balance, due and overdue amounts. It is not a general ledger.

### 17.6 Returns, refunds, exchanges

Retrieve original receipt → select item/quantity → reason/condition → choose refund/exchange/store credit → required approval → post financial and inventory consequences.

Returned stock becomes Resellable, Damaged, Expired, Quarantined, or Supplier Return; it never automatically becomes sellable. Cash refunds, no-receipt refunds, and risk combinations require manager approval.

### 17.7 Customer credit and loyalty

Customer credit is an enabled high-value MVP option with authorized customers, limit, due date, balance, partial repayment, statements, and overdue report. Credit-limit changes require permission. Loyalty points are Release 1.1, after POS/inventory stability.

### 17.8 Registers, expenses, and reporting

Register/shift control from Section 11 is mandatory. Reports include sales by branch/cashier/register/product/category/method; discounts/returns/refunds; transaction value and peaks; current/value/low/out/expired/slow/fast stock; count variance; purchases/suppliers/balances; gross/net sales, COGS and estimated margin; expenses; credit; and reconciliation.

### 17.9 Supermarket rules

- Every sale posts atomically.
- Stock changes only through movement.
- Completed transactions cannot be deleted.
- Discount and refund thresholds require approval.
- Negative stock follows an explicit merchant policy and is off by default.
- Cashier enters actual close count before expected cash is shown.
- Barcode duplicates are blocked within the merchant catalogue.
- Cost and profit visibility are permission-controlled.

---

## 18. Complete Page and Navigation Inventory

Pages are permission-filtered. A route listed here does not imply every role can open it.

### 18.1 Public

1. Home
2. Product and Modes
3. Restaurant
4. Car Wash & Detailing
5. Auto Repair
6. Supermarket & Retail
7. Features
8. Pricing
9. Create Merchant Account
10. Verify Email
11. Sign In / Find Portal
12. Contact and Support
13. Terms of Service
14. Privacy Notice
15. Data Processing information
16. Acceptable Use
17. Service Status

### 18.2 Shared authentication

1. Request OTP
2. Verify OTP
3. Accept Invitation
4. Verify Staff Email
5. Account Pending
6. Account Locked/Suspended
7. Branch Selector
8. Step-up Verification
9. Active Sessions
10. Access Denied

### 18.3 General End-User

1. Home
2. Linked Merchants
3. Link a Record
4. Pending/Disputed Links
5. Orders and Services
6. Vehicles
7. Bookings
8. Estimates and Approvals
9. Invoices and Balances
10. Receipts
11. Service History and Recommendations
12. Notifications
13. Feedback/Support
14. Profile, Consent, Communication
15. Data Requests and Exports

### 18.4 Merchant Administrator

1. Executive Dashboard
2. Branches
3. Create/Edit/Archive Branch
4. Branch Comparison
5. Consolidated Operations
6. Consolidated Finance
7. Consolidated Inventory
8. Customers
9. Staff and Access Overview
10. Policies and Approval Thresholds
11. Tax Identity and Templates
12. Documents and Numbering
13. Notifications
14. Reports and Exports
15. Audit Overview
16. Subscription and Usage
17. Glasoft Invoices, Payments, Credits, Disputes
18. Merchant Profile
19. Data Retention/Export/Closure
20. Integrations
21. Support

### 18.5 HR

1. HR Dashboard
2. Staff Directory
3. Create/Invite Staff
4. Staff Profile
5. Branch Assignments
6. Roles and Permissions
7. Pending Invitations
8. Locked/Suspended/Deactivated Accounts
9. Access Review
10. Login and Session History
11. HR Audit

### 18.6 Finance

1. Finance Dashboard
2. Invoices/Bills
3. Invoice Detail
4. Payments Pending Validation
5. Validated/Rejected/Reversed Payments
6. Record Payment Evidence
7. Receipts
8. Refunds, Credits, Voids, Write-offs
9. Customer Balances/Statements
10. Payment Reconciliation
11. Cashier Shifts and Variances
12. Expenses
13. Supplier Balances and WHT
14. VAT and Tax Reports
15. eTIMS Exceptions
16. Glasoft Subscription Billing
17. Financial Reports and Exports
18. Finance Settings and Audit

### 18.7 Inventory and procurement

1. Inventory Dashboard
2. Items/Catalogue
3. Item Detail/Movement History
4. Categories/Units/Locations
5. Suppliers
6. Purchase Orders
7. Approval Queue
8. Receive Stock
9. Supplier Returns
10. Stock Issues/Consumption
11. Batches and Expiry
12. Stock Counts
13. Variance Approval
14. Low/Out-of-stock
15. Transfers where enabled
16. Inventory Reports and Audit

### 18.8 Audit

1. Audit Dashboard
2. Event Explorer
3. Financial Exceptions
4. Inventory Exceptions
5. Access/Permission Changes
6. Register Variances
7. Support Access
8. Export History
9. Audit Cases and Notes
10. Audit Reports

### 18.9 Restaurant

1. Restaurant Dashboard
2. New Order/POS
3. Active Orders
4. Order Detail/History
5. Kitchen Display
6. Preparation Station
7. Tables
8. Menu Categories/Items/Modifiers
9. Item Availability
10. Payments/Receipts
11. Registers/Shifts
12. Inventory/Recipes/Wastage
13. Suppliers/Purchases
14. Expenses
15. Customers
16. Reports
17. Restaurant Settings/Audit

### 18.10 Car Wash & Detailing

1. Operations Dashboard
2. Bookings Calendar
3. Public/Staff Booking
4. Walk-in Check-in
5. Customer/Vehicle Search
6. Customer Profile
7. Vehicle Profile
8. Inspection
9. Services/Packages/Pricing
10. Quotations
11. Job Cards
12. Live Queue
13. My Jobs
14. Service Checklist
15. Photos/Evidence
16. Quality Control
17. Rework Queue
18. Ready for Collection
19. Checkout
20. Payments/Receipts
21. Consumables
22. Reports/Settings/Audit

### 18.11 Auto Repair

1. Workshop Dashboard/Board
2. Customers
3. Vehicles and History
4. Vehicle Check-in
5. Inspection/Diagnosis
6. Estimate Builder
7. Estimate/Approval Detail
8. Repair Orders
9. Technician My Jobs
10. Labour Catalogue
11. Parts/Job Issues
12. Additional Work
13. Quality Control
14. Checkout
15. Invoices/Payments/Receipts
16. Recommendations
17. Reports/Settings/Audit

### 18.12 Supermarket & Retail

1. Retail Dashboard
2. POS/New Sale
3. Held Sales
4. Sales History
5. Products/Categories/Barcodes
6. Inventory/Movements
7. Batch/Expiry
8. Purchases/Suppliers/Receiving
9. Returns/Refunds/Exchanges
10. Customers/Credit
11. Registers/Shifts
12. Expenses
13. Reports
14. Staff-facing Settings/Audit

### 18.13 Super Administrator

1. Platform Overview
2. Merchant Applications
3. Merchants/Branches
4. Merchant Detail/Lifecycle
5. Plans/Entitlements/Features
6. Platform Billing/Invoices/Collections
7. Tax/Country Templates
8. Integrations/eTIMS
9. Usage/Storage/Messaging
10. Platform Users and Privileged Access
11. Security Events
12. System Health/Queues/Jobs
13. Support Cases/Controlled Access
14. Platform Audit
15. Global Settings

---

## 19. Permission Model

Permissions use explicit actions such as `restaurant.order.create`, `payment.validate`, `inventory.adjust.approve`, and `staff.role.assign`. Denial is the default.

| Capability | Admin | HR | Finance | Inventory | Front Office | Manager | Audit |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Create branch | Yes | No | No | No | No | No | Read |
| Create staff | Govern | Yes | No | No | No | Optional | Read |
| Assign privileged roles | Yes | Controlled | No | No | No | No | Read |
| Create operational transaction | Optional | No | Optional | No | Yes | Yes | Read |
| Change customer-facing price | Govern | No | Controlled | Limited | No | Limited | Read |
| View internal cost/profit | Yes | No | Yes | Limited | No | Optional | Read |
| Record payment evidence | Optional | No | Yes | No | Limited | Optional | Read |
| Validate/reverse payment | Govern | No | Yes | No | No | Limited by policy | Read |
| Adjust stock | Govern | No | No | Prepare | No | Approve | Read |
| Configure tax | Govern | No | Yes | No | No | No | Read |
| Export sensitive data | Yes | Own scope | Yes | Own scope | Limited | Limited | Yes/logged |
| Modify audit evidence | No | No | No | No | No | No | No |

Specialized staff receive only their assigned work, station, table, register, or queue scope. Role combinations that allow creation and approval of the same high-risk event shall trigger a warning or be prohibited by policy.

---

## 20. Core Data Model

### 20.1 Platform and identity

- PlatformUser, SuperAdminRole, Merchant, MerchantApplication, Branch, BranchMode, Plan, Subscription, Entitlement, UsageSnapshot, PlatformInvoice, PlatformPayment, FeatureFlag.
- User, StaffProfile, EmailIdentity, Invitation, Role, Permission, RoleAssignment, BranchAssignment, OTPChallenge, Session, DeviceRisk, AccessReview.

### 20.2 Customers and communications

- EndUser, MerchantCustomer, CustomerLink, LinkClaim, Consent, CommunicationPreference, Address, Feedback, Complaint, Notification, NotificationAttempt.

### 20.3 Catalogue, inventory, procurement

- CatalogueItem, ItemType, Category, Unit, Barcode, Price, TaxClass, Supplier, SupplierItem, StorageLocation, InventoryBalance, StockMovement, Batch, StockCount, CountLine, PurchaseOrder, PurchaseOrderLine, GoodsReceipt, SupplierReturn, SupplierLedgerEntry.

### 20.4 Finance and tax

- Bill/Invoice, InvoiceLine, Discount, Charge, TaxRule, TaxCalculation, eTIMSDocument, PaymentEvidence, PaymentValidation, PaymentAllocation, Receipt, Refund, Reversal, CreditNote, WriteOff, Expense, Register, Shift, CashMovement, ReconciliationBatch, WHTEvent, TaxCertificateReference.

### 20.5 Restaurant

- Table, Menu, MenuItemExtension, ModifierGroup, Modifier, PreparationStation, Order, OrderItem, KitchenTicket, KitchenTicketItem, Recipe, RecipeLine, DeliveryDispatch.

### 20.6 Vehicle and job modes

- Vehicle, VehicleOwnership, Booking, VehicleCheckIn, Inspection, InspectionItem, Finding, Estimate, EstimateLine, CustomerApproval, JobCard, JobService, JobAssignment, WorkBay, ChecklistTemplate, ChecklistResult, QualityCheck, Rework, Checkout, Recommendation, LabourService, JobLabour, JobPart.

Auto Repair uses typed RepairOrder and DiagnosticFinding extensions. Car Wash uses typed WashPackage and DetailingStage extensions.

### 20.7 Governance

- Attachment, Document, DocumentSequence, StatusHistory, ApprovalRequest, AuditEvent, AuditCase, DataExport, RetentionAction, SupportCase, SupportAccessGrant, IntegrationAttempt, DomainEvent, IdempotencyKey.

### 20.8 Data invariants

- Every merchant record has `merchant_id`.
- Every branch operation has `branch_id`.
- Financial amounts store currency and fixed-precision decimal values; never binary floating point.
- Issued lines retain price, discount, tax, and description snapshots.
- Status history is append-only.
- Audit events are append-only.
- External callbacks and submissions use idempotency keys.
- Human-facing document numbers are unique per configured sequence; internal IDs are globally unique.
- Soft archival never permits historical attribution loss.

---

## 21. Functional Requirements

The platform shall:

- Be responsive on supported desktop, tablet, smartphone, and POS screens.
- Provide fast barcode, customer, phone, SKU, and registration search.
- Validate required fields and preserve drafts where practical.
- Generate human-readable numbers and printable/downloadable documents.
- Support safe image/document uploads.
- Provide filters, sorting, pagination, and authorized export.
- Preserve full status and approval history.
- Enforce tenant, branch, record, and field-level authorization.
- Prevent duplicate order, sale, payment, and callback submission.
- Prevent silent edits to finalized records.
- Queue email, PDF, export, image, and integration work.
- Show actionable errors and retry/recovery state.
- Log important messages against the related record.
- Allow merchant-owned data export.
- Use branch local time for display and UTC internally.
- Display KES by default in Kenya while retaining configurable currencies.

---

## 22. Non-Functional Requirements

### 22.1 Performance targets

- Ordinary authenticated page: p95 server response under 800 ms and usable load within 2 seconds on a normal connection, excluding large media.
- POS/cart interaction: perceived response within 300–500 ms for local UI work.
- Indexed barcode/plate/exact-SKU search: p95 under 500 ms.
- Kitchen/job-board update: visible within 2 seconds under normal conditions.
- OTP request acknowledgement: under 2 seconds excluding email arrival.
- Long reports and exports: background jobs with progress/state.
- Images compressed before or during upload; thumbnails used in lists.

### 22.2 Availability and recovery

- Pilot target: at least 99.5% monthly availability excluding announced maintenance.
- Production target after stabilization: at least 99.9% for core transaction services.
- Database point-in-time recovery or equivalent.
- Daily restoration-tested backup process, with more frequent transaction-log protection.
- MVP target RPO: 15 minutes for transactional data.
- MVP target RTO: 4 hours for a major regional service failure.
- Documented incident, status communication, rollback, and restoration procedures.

### 22.3 Connectivity

The MVP provides limited resilience:

- Preserve unsent form/cart drafts locally where safe.
- Detect offline state.
- Prevent unsafe confirmation when server truth is required.
- Retry idempotently after reconnection.

True offline sale completion and conflict synchronization are excluded from the first release. They are a separate engineering programme because payments, stock, numbering, and duplicate prevention make naive offline operation unsafe.

### 22.4 Security

- HTTPS and secure headers.
- Encryption at rest for managed data stores and object storage.
- Strong tenant/branch scoping in every service and query.
- OTP and session controls from Section 9.
- CSRF, XSS, injection, SSRF, broken-access-control, file-upload, and rate-limit protections.
- No raw card storage.
- Secret management outside source code.
- Dependency scanning and patch policy.
- Privileged MFA and step-up authentication.
- Audit logging and security alerting.
- Secure signed media/document access with expiry.
- Automated backups and tested restore.
- Annual penetration testing before scale, plus testing before material financial/auth changes.

### 22.5 Privacy and data protection

The ODPC describes a controller as an entity determining how personal data is used and a processor as processing on the controller’s behalf, under Kenya’s Data Protection Act framework. [ODPC](https://www.odpc.go.ke/)

The product shall support:

- Clear merchant/Glasoft controller-processor allocation in contracts.
- ODPC registration assessment and registration where required.
- Purpose limitation and minimum necessary collection.
- Privacy notices and lawful-basis records.
- Consent separate from service necessity.
- Access, correction, portability/export, objection, restriction, and deletion-review workflows.
- Retention schedules by record class and legal obligation.
- Breach detection, assessment, escalation, and notification procedure.
- Vendor/subprocessor inventory.
- Cross-border transfer assessment.
- Privacy-by-design reviews and DPIA for high-risk changes.
- Special protection for identification documents, vehicle images, employee data, and payment references.

### 22.6 Usability and accessibility

- Touch and keyboard operability.
- Clear focus, contrast, labels, status, and validation.
- No critical meaning conveyed only by colour.
- Large operational controls for mobile staff.
- Reduced navigation for front-line roles.
- English first; Kiswahili localization framework included.
- Kenyan phone, date, number, address, and currency formats.
- WCAG 2.1 AA as the target for core flows.

### 22.7 Observability

Structured logs, metrics, traces/correlation IDs, error monitoring, uptime checks, queue depth, email status, integration health, database health, storage usage, suspicious activity, and immutable administrative audit shall be available without placing OTPs or unnecessary personal data in logs.

---

## 23. Recommended Technical Architecture

### 23.1 Architecture style

A **modular monolith** is required for the MVP. Microservices are excluded until independently scaling or isolating a proven domain justifies the operational cost.

### 23.2 Recommended stack

- **Frontend:** Vue with TypeScript, Vite, responsive component system, Progressive Web App shell where useful.
- **Backend:** Laravel with versioned REST/structured application APIs, policies/middleware, queues, and domain events.
- **Database:** PostgreSQL.
- **Cache/queues/rate limits:** Redis.
- **Real-time:** managed WebSocket-compatible service or Laravel-compatible broadcasting.
- **Files:** S3-compatible object storage.
- **Email:** managed transactional provider.
- **PDFs/exports:** background workers.
- **Infrastructure:** containerized development, staging, and production; managed database; automated deployment and rollback.
- **Monitoring:** centralized error, performance, log, uptime, and security monitoring.
- **Frontend prohibition:** no jQuery dependency.

### 23.3 Tenant isolation

Use a shared database with mandatory merchant and branch keys, centralized query scoping, policy tests, compound indexes, and automated cross-tenant access tests. High-risk raw queries require review. File keys and cache keys include tenant context. Analytics and exports enforce the same authorization.

### 23.4 Modules

Identity/Access, Merchant/Branch, Customer/End-User, Catalogue, Inventory/Procurement, Billing/Payments, Tax/eTIMS, Documents/Media, Notifications, Audit, Reporting, Platform Billing, Restaurant, Car Wash, Auto Repair, Supermarket, Support/Operations.

### 23.5 Integration principles

- Versioned contracts.
- Idempotent inbound/outbound operations.
- Signed/authenticated callbacks.
- Retries with exponential backoff and dead-letter review.
- Integration attempt and response status.
- No integration may bypass internal validation or tenant scope.
- Feature flags for staged rollout.

---

## 24. Reporting Requirements

### 24.1 Merchant consolidated

Revenue, validated payments, balances, expenses, estimated margin, transaction count, staff activity, branches, modes, customers, stock value, exception count, and Glasoft billing. Filters: branch, mode, period, payment method, tax class, and state.

### 24.2 Cross-mode financial

Daily/weekly/monthly sales; payment methods; outstanding/partial amounts; refunds/reversals; discounts/voids; expenses; register variances; taxes; customer credit; supplier balances; platform charges.

### 24.3 Operational

- Restaurant: order count/value/type, preparation/ready time, delay, cancellation, item/category/station/staff.
- Car Wash: bookings, no-shows, queue time, turnaround, service/package, rework, staff productivity.
- Auto Repair: vehicles, estimates, approval time, open/delayed jobs, parts waits, labour, technician workload, declined work.
- Supermarket: products, transactions, peak hours, stock movement/value/expiry, purchasing, counts, returns, cashier performance.

### 24.4 Audit and compliance

Access changes, privileged actions, payment exceptions, tax/eTIMS failures, stock variances, register shortages, discounts/refunds, support access, exports, and retention actions.

Reports must disclose when cost/profit is estimated. Every export records requester, parameters, row count/size, time, and download expiry.

---

## 25. MVP Release Boundaries and Delivery Sequence

### 25.1 Required MVP programme

The complete One by Glasoft MVP includes all four modes, but delivery shall use gated waves:

| Wave | Scope | Exit condition |
|---|---|---|
| 0 | Discovery, UX system, domain model, tenant/security architecture | Signed workflows and threat model |
| 1 | Identity, subdomains, merchant/branch, HR/RBAC, audit, documents | Cross-tenant tests pass |
| 2 | Catalogue, customer, inventory, billing, offline payments, expenses, reports | Shared transaction integrity passes |
| 3 | Restaurant + Supermarket verticals | Pilot acceptance in representative businesses |
| 4 | Car Wash + Auto Repair verticals | Vehicle/job pilot acceptance |
| 5 | Tax/eTIMS production path, platform billing, hardening | Compliance and finance gates pass |
| 6 | Multi-mode merchant pilot, remediation, production launch | KPIs and critical defects meet gates |

Waves may overlap with separate teams, but production activation remains gated.

### 25.2 P0 launch features

- Merchant/branch multi-tenancy and mixed modes.
- Role-bound OTP access and subdomain portals.
- Staff lifecycle, audit, customer, catalogue.
- Billing Engine, external payment evidence, receipts, corrections.
- Shared inventory/purchasing/expenses/registers.
- All four core vertical workflows.
- Responsive interfaces, reports, exports, backups, monitoring.
- Kenyan tax configuration and truthful eTIMS status handling.
- Glasoft subscription billing and merchant lifecycle.

### 25.3 Post-MVP

- Direct payment processing, M-Pesa STK Push, card acquiring.
- Native iOS/Android apps.
- Full offline POS synchronization.
- Payroll, leave, attendance, full HRIS.
- General ledger, bank feeds, statutory filing automation.
- Advanced procurement, supplier portals, warehouse optimization.
- Loyalty, memberships, gift cards, marketing automation.
- E-commerce/marketplace, restaurant discovery, delivery fleet/maps.
- AI diagnosis, damage detection, forecasting, dynamic pricing.
- IoT machinery, telematics, number-plate recognition.
- Franchise royalties and complex fleet contracts.
- Fully configurable no-code workflow builder.

---

## 26. Realistic Delivery Projection

This platform is materially larger than a single-industry MVP. Shared modules reduce duplication, but four operational domains, strict access, billing, tax, audit, hardware interactions, and pilot hardening remain substantial.

### 26.1 Experienced product team

Assumed team: product owner, product manager/business analyst, UX designer, technical lead, four to six engineers, QA automation/manual support, part-time DevOps/security and tax/legal review.

| Stage | Duration |
|---|---:|
| Discovery, workflow validation, architecture | 6–10 weeks |
| Shared foundation and design system | 12–18 weeks |
| Shared commerce/inventory/billing | 12–18 weeks |
| Four vertical workstreams | 24–40 weeks with overlap |
| Integration, security, compliance, hardware QA | 8–14 weeks |
| Pilots and remediation | 12–20 weeks |

Credible production-conscious programme: **12–18 months** with disciplined scope and parallel work.

Estimated probabilities:

- Team delivery of all four stable modes within 12 months: **35–45%**.
- Delivery within 18 months: **70–80%**.
- Full scope in six months: **below 10%**; likely a prototype rather than dependable operations software.
- At least one material delay from inventory, offline expectations, eTIMS, printers, or workflow differences: **75–85%**.

### 26.2 Solo experienced full-stack developer

A solo developer should plan **24–36 months** for the complete production-conscious programme, assuming full-time work, reusable infrastructure, and external design/QA/compliance help. A 12-month solo target has approximately **15–25%** likelihood of delivering all four modes at acceptable operational reliability.

These are planning estimates, not measured guarantees.

---

## 27. Testing and Quality Gates

### 27.1 Required test layers

- Unit tests for calculations, states, authorization, tax, stock, and billing.
- Integration tests for database transactions, queues, mail, storage, real-time events, and eTIMS adapter.
- End-to-end tests for every critical workflow and role.
- Tenant/branch isolation tests.
- Permission matrix tests.
- Idempotency and duplicate-submission tests.
- Concurrency tests for POS, stock, numbering, payments, and shifts.
- Security tests aligned to common web/API risks.
- Performance/load tests with realistic catalogue and transaction volume.
- Backup restoration and disaster exercise.
- Printer/scanner/device/browser test matrix.
- Accessibility tests.
- Pilot user acceptance tests.

### 27.2 Critical acceptance criteria

The MVP shall not launch when any of the following fails:

1. A user can access another tenant or unauthorized branch.
2. A deactivated staff user can retain access.
3. A duplicate submission can create two sales, payments, invoices, or stock deductions.
4. A completed financial record can be silently changed/deleted.
5. A stock balance changes without a movement.
6. A receipt can be issued without the configured payment validation.
7. A customer approval can be altered without history.
8. Tax classification/rate used on an issued line is not retained.
9. An internal invoice is represented as eTIMS-issued without official status.
10. Backup restoration cannot be demonstrated.
11. Critical audit events are missing actor, branch, time, and change.
12. Core POS, kitchen, queue, job, and payment flows fail under expected concurrency.

### 27.3 Mode acceptance scenarios

- Restaurant completes dine-in, takeaway, cancellation, split payment, shift close, and kitchen delay.
- Car Wash completes walk-in, detailing quotation, photos, rework, payment, and checkout.
- Auto Repair completes partial estimate approval, additional work, parts/labour, QC correction, credit note, and history.
- Supermarket completes barcode sale, split payment, partial receipt, stock count variance, return classification, and shift shortage.
- Mixed merchant operates all four branches without record or permission leakage and receives consolidated reporting.

---

## 28. Risks and Controls

| Risk | Likelihood | Impact | Required control |
|---|---:|---:|---|
| Scope expansion into ERP | 85% | Critical | Locked P0/post-MVP boundary and change control |
| Staff continue parallel paper | 70% | High | Faster front-line flows, onboarding, pilot metrics |
| Inventory inaccuracy | 70% | High | Movements only, counts, approvals, variance reports |
| Different merchant workflows | 75% | High | Representative pilots and controlled templates |
| Internet outage | 55% | High | Draft resilience, clear offline state; plan offline programme |
| Unauthorized discounts/refunds | 50% | High | Limits, approval, reasons, audit |
| Payment-reference error/duplication | 45% | High | normalization, duplicate detection, dual validation |
| Cross-tenant data exposure | 15–25% without rigorous controls | Critical | centralized scoping, automated isolation tests, security review |
| eTIMS certification/integration delay | 60% | High | staged compliance model and verified integrator option |
| Receipt printer/scanner variation | 55% | Medium | supported-device matrix and pilot hardware |
| Kitchen/technician adoption failure | 45% | High | simplified mobile/station interfaces |
| Customer dispute over unauthorized work | 45% | High | item approvals, versions, evidence |
| Subdomain/session misrouting | 25% | Critical | backend context match and exchange tokens |
| Tax misclassification | 35% | Critical | effective templates, Finance approval, professional review |
| Solo-founder delivery overload | 80% | Critical | phased waves, external QA/design/security, scope freeze |

Likelihoods are planning estimates based on the defined complexity, not empirical market statistics.

---

## 29. Success Metrics

### 29.1 Platform and merchant adoption

- At least 80% of invited active staff complete first login.
- At least 85% weekly active staff during pilot.
- At least 90% of target transactions captured digitally by the end of pilot.
- At least 90% merchant pilot retention.
- Fewer than 2 critical support cases per 1,000 transactions after stabilization.

### 29.2 Financial and control

- At least 98% payment reconciliation accuracy.
- Duplicate financial posting rate below 0.1%.
- Critical transaction failure rate below 0.5%.
- At least 30% reduction in unexplained cash variance for participating merchants.
- At least 20% reduction in unbilled labour/parts for repair pilots.
- Every high-risk correction has approval and audit evidence.

### 29.3 Restaurant

- At least 90% orders through One.
- At least 85% kitchen-status adoption.
- Reduction in missing/duplicated orders.
- Preparation and ready-time coverage on at least 90% of confirmed orders.

### 29.4 Car Wash

- Returning-customer check-in median under 60 seconds.
- At least 90% active jobs on live queue.
- QC recorded for at least 95% of jobs requiring it.
- Rework and turnaround measurable for at least 90% of completed jobs.

### 29.5 Auto Repair

- At least 85% jobs digitally recorded.
- At least 95% billed repair lines trace to approval or permitted policy.
- Estimate preparation time reduced by at least 30%.
- Approval-related disputes below 2% of jobs.

### 29.6 Supermarket

- At least 99% completed sales create matching inventory movements.
- Payment reconciliation at least 98%.
- Stock-count variance trend improves over three cycles.
- At least 95% returns link to an original receipt or approved exception.

### 29.7 Reliability and security

- Pilot availability at least 99.5%.
- No known cross-tenant exposure.
- Backup restore meets RPO/RTO target.
- 100% privileged access and data export events audited.

---

## 30. Definition of Done

A feature is done only when:

- Approved UX and responsive states exist.
- Required permission checks are server-side.
- Merchant/branch scoping is tested.
- Validation, error, empty, loading, permission-denied, and offline states are implemented.
- Audit events exist where required.
- Idempotency/concurrency risks are handled.
- Automated tests pass.
- Monitoring and support diagnostics exist.
- Help text/training notes are available for front-line use.
- Accessibility and device checks pass.
- Data export/retention consequences are defined.
- Product owner and representative pilot user accept it.

The complete MVP programme is done only after all P0 workflows pass critical acceptance, representative pilots run in all four modes, critical/high defects are closed or formally mitigated, security/compliance gates pass, backups are restored successfully, and Glasoft can support the platform operationally.

---

## 31. Assumptions and Dependencies

- Glasoft controls the One by Glasoft domain and required DNS/TLS setup.
- Merchants provide lawful, accurate registration/tax information and configure their external payment channels.
- Transactional email is available and sufficiently reliable for OTP.
- Representative Kenyan merchants participate in workflow validation and pilot testing.
- Supported receipt printers, scanners, browsers, and devices are explicitly listed.
- Legal counsel/tax professionals validate commercial terms, privacy roles, retention, tax templates, and eTIMS claims before production.
- eTIMS integration depends on KRA certification or a verified third-party integrator.
- The first release is online-first with limited draft resilience.
- KES and Africa/Nairobi are defaults, not immutable global assumptions.
- English is the first complete interface; localization architecture supports Kiswahili.

---

## 32. Explicit Exclusions

The MVP does not include payment custody/processing, native apps, full offline synchronization, payroll, full accounting/general ledger, formal tax filing, banking reconciliation feeds, complex warehouse routing, marketplace/e-commerce, live rider maps, customer social features, franchise royalties, AI/ML operational decisions, telematics, IoT machinery control, automatic plate recognition, comprehensive insurance claims, supplier portals, or a general no-code workflow builder.

External M-Pesa/card/bank payments are recordable and reconcilable but not initiated or settled by One by Glasoft.

---

## 33. Final Product Definition and Scope Lock

One by Glasoft MVP is:

> **A multi-tenant, multi-branch, multi-industry merchant operations SaaS platform that lets an East African SME run Restaurant, Car Wash & Detailing, Auto Repair, and Supermarket & Retail branches under one governed merchant account, with role-bound staff access, mode-specific workflows, shared customer, inventory, billing, external-payment, tax, audit, document, reporting, and Glasoft subscription controls.**

The platform succeeds when every material operational event is attributed, every financial event is traceable, every stock change is explainable, every sensitive correction is governed, every user is confined to an authorized account and branch, every customer sees only verified linked records, and Glasoft can operate the service securely and sustainably.

The scope lock is the reliable operating chain in each mode:

- **Restaurant:** order → kitchen → serve/dispatch → payment evidence → receipt → shift reconciliation.
- **Car Wash & Detailing:** booking/walk-in → check-in → job → checklist → QC/rework → payment → checkout.
- **Auto Repair:** check-in → diagnosis → estimate/approval → repair → QC → invoice/payment → history.
- **Supermarket & Retail:** product/purchase/stock → POS sale → payment → receipt → return/shift/inventory control.

Capabilities outside these chains are added only when they directly protect access, financial truth, stock truth, compliance, customer transparency, platform governance, or production reliability.

---

## 34. Source and Compliance References

### Attached source documents incorporated

- `Pasted markdown(20260811-141220).md`
- `Auto Repair Shop Scope v.1.(1).md`
- `Car Wash Scope v.1.(1).md`
- `One by Glasoft Brand Name.md`
- `Restaurant Scope v.1.(1).md`
- `Supermarket Scope v.1.(1).md`

### Current official references checked

- [Kenya Revenue Authority: Value Added Tax](https://www.kra.go.ke/individual/filing-paying/types-of-taxes/value-added-tax)
- [Kenya Revenue Authority: Withholding Tax](https://www.kra.go.ke/helping-tax-payers/faqs/everything-about-withholding-tax)
- [Kenya Revenue Authority: What is eTIMS](https://www.kra.go.ke/business/etims-electronic-tax-invoice-management-system/learn-about-etims/what-is-etims)
- [Kenya Revenue Authority: eTIMS System-to-System Integration](https://www.kra.go.ke/business/etims-electronic-tax-invoice-management-system/learn-about-etims/etims-system-to-system-integration)
- [Office of the Data Protection Commissioner](https://www.odpc.go.ke/)

Tax, privacy, and electronic-invoicing rules can change. The product shall maintain effective-dated configuration and complete a current professional compliance review immediately before commercial launch and after material legal changes.
