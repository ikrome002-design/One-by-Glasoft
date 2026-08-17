# MVP Auto Repair Shop Operations Web App

An auto repair shop operations web app is a centralized platform used to manage a vehicle’s journey through a workshop—from customer arrival and vehicle check-in to inspection, quotation, repair, payment, and final handover.

For an SME auto repair shop, the platform should replace paper job cards, handwritten estimates, scattered WhatsApp conversations, spreadsheets, and disconnected payment records with one straightforward operational system.

The MVP should concentrate on five outcomes:

1. Capture every vehicle and customer correctly.
2. Control which repairs are authorized.
3. Track work through the workshop.
4. Record parts, labour, payments, and profitability.
5. preserve a reliable service history for every vehicle.

---

## 1. Target Businesses

The platform should serve small and medium-sized automotive businesses such as:

* General auto repair garages
* Vehicle service centres
* Independent mechanics
* Auto electrical workshops
* Brake and suspension specialists
* Engine and transmission repair shops
* Tyre and wheel-alignment centres
* Vehicle diagnostics businesses
* Body repair and paint shops
* Fleet maintenance workshops
* Mobile mechanic businesses
* Car detailing businesses that also perform minor repairs

A typical initial customer would have:

* One business location
* One owner or workshop manager
* Two to twenty employees
* Five to fifty active jobs per day
* Limited administrative staff
* A mixture of cash, M-Pesa, bank, card, and credit payments
* Existing operations based on paper, spreadsheets, phone calls, and WhatsApp

---

## 2. Primary Users

### Business owner

The owner needs visibility into:

* Vehicles currently in the workshop
* Daily and monthly revenue
* Outstanding customer balances
* Unpaid supplier or operational costs
* Jobs taking longer than expected
* Parts and labour profitability
* Staff activity
* Discounts, cancelled jobs, and payment adjustments

### Workshop manager or service advisor

This user manages daily operations:

* Checks vehicles in
* Records customer complaints
* Creates inspections and estimates
* Obtains customer approval
* Opens and manages repair orders
* Allocates work
* Monitors repair progress
* Updates customers
* Prepares vehicles for handover

### Mechanic or technician

The technician needs a simplified interface to:

* View assigned jobs
* Review reported problems
* Record inspection findings
* Add diagnostic notes
* Request parts
* Record completed work
* Upload photos
* Update job status
* Flag additional work

### Cashier or accounts user

This user handles:

* Invoices
* Payments
* Receipts
* Partial payments
* Outstanding balances
* Refunds and adjustments
* End-of-day payment reconciliation

### Inventory or parts user

Where applicable, this user:

* Maintains the parts catalogue
* Records received stock
* Issues parts to repair jobs
* Tracks stock levels
* Records suppliers and purchase costs
* Identifies low-stock items

One employee may perform several of these roles in a small workshop.

---

# 3. Core Operational Workflow

The central workflow should be:

```mermaid
flowchart TD
    A["Customer and vehicle check-in"] --> B["Inspection and diagnosis"]
    B --> C["Estimate or quotation"]
    C --> D{"Customer decision"}
    D -->|Approved| E["Repair order"]
    D -->|Partially approved| F["Approved work only"]
    D -->|Declined| G["Close or defer estimate"]
    E --> H["Parts and labour recording"]
    F --> H
    H --> I["Quality check"]
    I --> J["Invoice and payment"]
    J --> K["Vehicle checkout"]
    K --> L["Service history and follow-up"]
```

Every major record should remain connected:

**Customer → Vehicle → Check-in → Inspection → Estimate → Approval → Repair order → Invoice → Payment → Service history**

This relationship is the operational backbone of the platform.

---

# 4. Essential MVP Modules

## 4.1 Business setup and onboarding

The business owner creates the workshop account and configures:

* Business name
* Logo
* Phone number
* Email address
* Physical location
* Tax or registration details
* Invoice numbering
* Default currency
* Business hours
* Accepted payment methods
* Estimate terms
* Invoice terms
* Receipt footer
* Applicable taxes
* User accounts and permissions

For the Kenyan market, the default currency should be KES, with support for:

* Cash
* M-Pesa
* Bank transfer
* Card
* Customer credit

The system should still remain configurable for other countries.

---

## 4.2 Dashboard

The dashboard should provide a clear picture of the current workshop workload.

### Operational information

* Vehicles checked in today
* Vehicles currently in the workshop
* Jobs awaiting inspection
* Estimates awaiting approval
* Approved jobs not started
* Repairs in progress
* Jobs awaiting parts
* Vehicles ready for collection
* Overdue jobs
* Vehicles collected today

### Financial information

* Sales today
* Sales this week
* Sales this month
* Payments collected
* Outstanding balances
* Unpaid invoices
* Average invoice value
* Estimated gross profit

### Attention items

* Delayed repair orders
* Declined estimates
* Low-stock parts
* Unpaid customer balances
* Vehicles awaiting customer decisions
* Jobs without updates
* Failed or incomplete payments

The dashboard should prioritize actions rather than overwhelm the business with complex analytics.

---

## 4.3 Customer management

Each customer record should contain:

* Full name
* Primary phone number
* Alternative phone number
* Email address
* Billing address
* Preferred communication method
* Customer type
* Tax or business information
* Notes
* Vehicles owned
* Service history
* Outstanding balance
* Previous estimates and invoices

### Customer types

* Individual
* Company
* Fleet
* Insurance-related customer
* Government or institutional customer

### Important controls

* Search by name, phone number, email, or registration number
* Detect likely duplicate customers
* Link several vehicles to one customer
* Transfer vehicle ownership without erasing its service history
* Record communication consent
* Restrict sensitive customer information by role

A customer should not be forced to create an account for the shop to serve them.

---

## 4.4 Vehicle management

Every vehicle should have a permanent record.

### Vehicle information

* Registration or licence plate number
* VIN or chassis number
* Make
* Model
* Model year
* Body type
* Fuel type
* Transmission type
* Engine number
* Engine capacity
* Colour
* Current mileage
* Customer or company owner
* Fleet number
* Insurance information
* Vehicle notes
* Uploaded documents
* Service history

The registration number should act as the most practical vehicle identifier, while the internal database uses a permanent unique ID.

### Vehicle history

The vehicle profile should show:

* Previous visits
* Mileage progression
* Reported problems
* Inspection findings
* Estimates
* Approved and declined repairs
* Parts installed
* Labour performed
* Technician notes
* Invoices and payments
* Photos
* Recommended future work
* Warranty-related returns

---

## 4.5 Vehicle check-in

The check-in process creates a formal record of the vehicle’s condition when it enters the workshop.

### Check-in information

* Customer
* Vehicle
* Check-in date and time
* Current mileage
* Fuel level
* Customer’s reported concerns
* Warning lights
* Visible exterior condition
* Existing damage
* Items left in the vehicle
* Number of keys received
* Expected completion date
* Assigned service advisor
* Initial job priority
* Customer authorization for inspection

### Condition inspection

The user should be able to record:

* Scratches
* Dents
* Cracked glass
* Damaged lights
* Tyre condition
* Missing accessories
* Interior condition
* Dashboard warnings
* Existing mechanical damage

Photos should be uploadable for each inspection area.

### Check-in acknowledgement

The system should generate a check-in summary containing:

* Vehicle details
* Mileage and fuel level
* Reported concerns
* Existing damage
* Items received
* Workshop terms
* Customer acknowledgement

The summary can be printed, downloaded, or shared through email or WhatsApp using a generated link or PDF.

---

## 4.6 Inspection and diagnosis

The inspection module converts customer complaints into documented technical findings.

### Inspection structure

The technician should record:

* Component inspected
* Inspection result
* Observed condition
* Diagnostic notes
* Severity
* Recommended action
* Required parts
* Estimated labour
* Supporting photos
* Supporting videos or documents
* Whether immediate repair is required

### Finding classifications

* Good
* Monitor
* Service soon
* Repair required
* Safety critical
* Not inspected

### Example inspection areas

* Engine
* Transmission
* Cooling system
* Braking system
* Steering
* Suspension
* Battery
* Electrical system
* Lights
* Tyres
* Wheels
* Exhaust
* Air conditioning
* Fluids
* Belts and hoses
* Body and paint
* Interior controls
* Road-test observations

The system should distinguish between:

* The problem reported by the customer
* The technician’s diagnosis
* The recommended repair
* The work the customer approved

These four items must not be treated as interchangeable.

---

## 4.7 Estimates and quotations

An estimate communicates the expected repair cost before work begins.

### Estimate content

* Customer and vehicle
* Inspection findings
* Labour items
* Parts and materials
* Quantities
* Unit prices
* Discounts
* Tax
* Subtotal
* Total
* Estimated completion date
* Validity period
* Terms and conditions
* Notes and exclusions

### Estimate statuses

* Draft
* Sent
* Viewed
* Partially approved
* Approved
* Declined
* Revised
* Expired
* Converted to repair order
* Cancelled

### Approval options

The customer should be able to:

* Approve the entire estimate
* Approve selected items
* Decline selected items
* Request clarification

Approval should record:

* Approved items
* Declined items
* Customer name
* Date and time
* Approval method
* Optional signature
* Optional customer comment
* Staff member who recorded the approval

Approval methods may include:

* Digital approval link
* Physical signature
* Email confirmation
* WhatsApp confirmation
* Telephone approval recorded by an authorized employee
* In-person approval

A complete audit trail is essential. Staff should not be able to change an approved estimate silently.

---

## 4.8 Repair orders and digital job cards

Once work is approved, the estimate becomes a repair order or job card.

### Repair order information

* Repair order number
* Customer
* Vehicle
* Approved work
* Assigned technician
* Priority
* Promised completion date
* Required parts
* Labour operations
* Internal instructions
* Customer-facing notes
* Current status
* Quality-control status

### Suggested statuses

* Awaiting inspection
* Awaiting customer approval
* Approved
* Scheduled
* Awaiting parts
* Ready to start
* In progress
* Paused
* Additional approval required
* Quality check
* Ready for collection
* Completed
* Cancelled

### Workshop board

The repair shop should have a visual board grouping jobs by status. Each job card should show:

* Registration number
* Vehicle
* Customer name
* Primary repair
* Assigned technician
* Priority
* Time in current status
* Expected completion time
* Payment status

The board makes bottlenecks visible without opening each repair order.

---

## 4.9 Labour management

The MVP needs practical labour tracking, not a full human-resource management system.

### Labour catalogue

Each labour service should include:

* Service name
* Description
* Standard price
* Estimated duration
* Applicable vehicle category
* Tax treatment
* Active or inactive status

Examples include:

* Oil and filter change
* Brake pad replacement
* Computer diagnosis
* Wheel alignment
* Engine overhaul
* Clutch replacement
* Suspension inspection

### Labour recording

A repair order should record:

* Labour service
* Assigned technician
* Estimated hours
* Actual hours or completion duration
* Selling price
* Internal labour cost
* Status
* Notes

A simple start, pause, and complete timer can be useful but should not block technicians who prefer manual time entry.

---

## 4.10 Parts and materials management

Parts can be managed through two complementary methods.

### Catalogue item

Used for commonly stocked parts:

* Part name
* Part number or SKU
* Category
* Compatible vehicle notes
* Supplier
* Purchase cost
* Selling price
* Current stock
* Reorder level
* Storage location
* Tax setting

### Non-stock item

Used for parts purchased specifically for one job:

* Part description
* Supplier
* Purchase cost
* Selling price
* Quantity
* Repair order
* Purchase reference

### Stock movements

The system should record:

* Stock received
* Part issued to a repair order
* Part returned from a job
* Customer return
* Damaged item
* Manual adjustment
* Supplier return

Every movement should record the user, date, quantity, reason, and associated repair order where applicable.

For a lean MVP, advanced procurement, barcode scanning, multi-warehouse transfers, and automated supplier ordering can wait.

---

## 4.11 Additional-work approval

Technicians commonly discover new problems after starting a repair.

The system needs a controlled workflow:

1. Technician records the additional finding.
2. Photos and diagnostic notes are attached.
3. Parts and labour costs are added.
4. The customer receives a revised estimate.
5. The customer approves or declines the additional work.
6. Only approved work is added to the active repair order.
7. The decision is retained in the audit history.

This prevents disputes caused by unauthorized repairs.

---

## 4.12 Quality control

Before a vehicle is marked ready for collection, an authorized employee should complete a quality check.

### Quality-check items

* Approved repairs completed
* Parts installed and secured
* Fluids checked
* Warning lights checked
* Diagnostic codes cleared or documented
* Road test completed where required
* No new physical damage
* Tools and workshop materials removed
* Vehicle cleaned where applicable
* Final mileage recorded
* Final technician notes recorded
* Outstanding recommendations documented

### Outcomes

* Passed
* Passed with advisory
* Returned for correction
* Cannot complete due to customer-declined work

The person who performed the repair and the person who performed the quality check should be separately identifiable, even when they are the same employee.

---

## 4.13 Invoicing

The final invoice should be generated from completed and approved work.

### Invoice information

* Unique invoice number
* Customer and vehicle
* Repair order reference
* Labour lines
* Parts and materials
* Quantities and prices
* Discounts
* Tax
* Deposit or previous payments
* Amount paid
* Outstanding balance
* Payment terms
* Warranty notes
* Recommended future work

### Invoice statuses

* Draft
* Issued
* Partially paid
* Paid
* Overdue
* Voided
* Refunded

Changing a finalized invoice should require an adjustment, credit note, or documented void action. It should not be silently overwritten.

---

## 4.14 Payments and receipts

The platform should support:

* Full payment
* Partial payment
* Deposit
* Split payment
* Customer credit
* Refund
* Payment reversal
* Outstanding balance

### Payment methods

* Cash
* M-Pesa
* Card
* Bank transfer
* Cheque
* Customer account or credit

### Payment record

Each payment should contain:

* Amount
* Method
* Date and time
* Invoice
* Transaction reference
* Receiving employee
* Notes
* Reconciliation status

For an initial Kenya-focused MVP, M-Pesa can start as a manually confirmed payment method with the transaction reference recorded. Automated M-Pesa STK Push and transaction verification can follow once the basic invoicing workflow is stable.

A numbered receipt should be generated after a successful payment.

---

## 4.15 Vehicle checkout and handover

Vehicle checkout should confirm that operational and financial requirements have been handled.

### Checkout information

* Completion date and time
* Final mileage
* Final fuel level
* Work completed
* Outstanding recommendations
* Items returned
* Keys returned
* Payment status
* Person collecting the vehicle
* Collector’s phone number or identification
* Customer acknowledgement
* Handover notes
* Final vehicle photos

The workshop should be able to prevent ordinary users from releasing vehicles with unpaid balances. A manager can override this restriction with a recorded reason.

---

## 4.16 Service history and recommendations

After checkout, the completed repair order becomes part of the permanent vehicle history.

The system should preserve:

* Visit date
* Mileage
* Customer complaints
* Inspection findings
* Repairs performed
* Parts installed
* Technician
* Invoice amount
* Payment status
* Photos
* Warranty conditions
* Declined work
* Future recommendations

Recommendations should include:

* Recommended service
* Due date
* Due mileage
* Priority
* Estimated cost
* Source repair order
* Current status

This creates the foundation for service reminders and repeat business.

---

## 4.17 Customer communication

The MVP should support consistent operational communication.

### Useful notifications

* Vehicle checked in
* Inspection completed
* Estimate ready
* Estimate revised
* Approval received
* Additional work requires approval
* Repair started
* Repair delayed
* Vehicle ready for collection
* Payment received
* Receipt issued
* Follow-up or service reminder

### Initial communication channels

* Email
* Downloadable PDF
* Printable document
* Copyable WhatsApp message or share link

Direct WhatsApp Business API integration and SMS automation add cost and compliance requirements. They fit a later release unless messaging is central to the commercial proposition.

Every message should be logged against the relevant customer, vehicle, or repair order.

---

# 5. Reports Required in the MVP

The MVP should provide practical business reports.

## Sales reports

* Daily sales
* Weekly sales
* Monthly sales
* Sales by service
* Sales by parts category
* Average invoice value
* Discounts issued
* Voided invoices

## Payment reports

* Payments by method
* Cash collected
* M-Pesa collected
* Outstanding invoices
* Partial payments
* Customer balances
* Refunds
* End-of-day collections

## Workshop reports

* Vehicles checked in
* Completed jobs
* Open repair orders
* Jobs by status
* Average repair duration
* Delayed jobs
* Jobs awaiting approval
* Jobs awaiting parts
* Technician workload

## Profitability reports

* Parts revenue
* Parts cost
* Labour revenue
* Estimated labour cost
* Gross profit by repair order
* Gross profit by service
* Gross profit by period

The platform should label profitability as estimated whenever internal labour cost and indirect expenses are incomplete.

## Inventory reports

* Current stock
* Low-stock items
* Stock movement
* Parts issued to jobs
* Inventory adjustments
* Fast-moving parts
* Dead or slow-moving stock

### Export options

* CSV
* Excel-compatible export
* PDF for formatted reports
* Print view

---

# 6. Roles and Permissions

A basic role system should include:

| Capability                | Owner |  Manager | Service Advisor |    Technician |        Cashier |
| ------------------------- | ----: | -------: | --------------: | ------------: | -------------: |
| View business dashboard   |   Yes |      Yes |         Limited |       Limited |        Limited |
| Manage users              |   Yes | Optional |              No |            No |             No |
| Check vehicles in         |   Yes |      Yes |             Yes |      Optional |             No |
| Record inspections        |   Yes |      Yes |             Yes |           Yes |             No |
| Create estimates          |   Yes |      Yes |             Yes |       Limited |             No |
| Approve discounts         |   Yes |      Yes |         Limited |            No |        Limited |
| View internal costs       |   Yes | Optional |              No |            No |       Optional |
| Manage repair orders      |   Yes |      Yes |             Yes | Assigned jobs |             No |
| Record payments           |   Yes |      Yes |        Optional |            No |            Yes |
| Void invoices or payments |   Yes | Optional |              No |            No |        Limited |
| Release unpaid vehicles   |   Yes | Optional |              No |            No |             No |
| View reports              |   Yes |      Yes |         Limited | Personal only | Financial only |

Permissions should be configurable eventually, but predefined roles are sufficient for the first MVP.

---

# 7. Recommended MVP Pages

## Public and authentication pages

1. Landing page
2. Pricing page
3. Create business account
4. Sign in
5. Forgot password
6. Reset password
7. Email or phone verification
8. Terms and privacy pages

## Application pages

1. Dashboard
2. Workshop board
3. Customers
4. Customer profile
5. Vehicles
6. Vehicle profile and history
7. New vehicle check-in
8. Check-in details
9. Inspection form
10. Inspection report
11. Estimates
12. Estimate builder
13. Estimate details and approval record
14. Repair orders
15. Repair order details
16. Technician’s assigned jobs
17. Quality-control form
18. Parts catalogue
19. Stock movements
20. Labour and services catalogue
21. Invoices
22. Invoice details
23. Payments
24. Receipts
25. Vehicle checkout
26. Reports
27. Team members
28. Roles and permissions
29. Business settings
30. Invoice and estimate settings
31. Notification settings
32. Audit activity

## Customer-facing pages

1. View estimate
2. Approve or decline work
3. View repair progress
4. View invoice
5. View or download receipt
6. View service summary

A complete customer portal is not necessary for the first version. Secure, time-limited links can deliver most of the required customer experience with less complexity.

---

# 8. Functional Requirements

The application should:

* Work on desktop computers, tablets, and smartphones
* Allow rapid registration-number search
* Retain drafts where practical
* Validate mandatory fields
* Generate human-readable record numbers
* Record the user and time for important actions
* Support photo and document uploads
* Generate printable and downloadable documents
* Maintain linked customer, vehicle, job, and financial records
* Provide search, filtering, sorting, and pagination
* Prevent unauthorized access based on roles
* Prevent duplicate payment application
* Protect finalized financial records from silent edits
* Record approval and status histories
* Allow owners to export business data
* Display clear errors and recovery actions
* Handle intermittent connections without losing entered form data where feasible

---

# 9. Non-Functional Requirements

## Performance

* Ordinary pages should load in approximately two seconds under normal conditions.
* Vehicle registration search should feel nearly immediate.
* Common actions should require minimal screens.
* Large images should be compressed before or during upload.

## Security

* Encrypted HTTPS connections
* Secure password hashing
* Role-based authorization
* Rate limiting
* Session expiration
* Account recovery controls
* Audit logging
* Secure file access
* Protection against common web vulnerabilities
* Optional multi-factor authentication for owners
* Regular backups
* Tested restoration procedures

## Reliability

* Automated database backups
* File backup strategy
* Error monitoring
* Payment idempotency
* Document-number integrity
* Recovery from interrupted transactions
* At least a clear maintenance and incident process

## Privacy

The business must be able to:

* Control staff access to customer data
* Export customer and operational records
* Correct inaccurate data
* Apply a documented retention policy
* Record communication consent
* Deactivate users immediately
* Review access and activity logs

For Kenya, the product should be designed around the obligations of the Data Protection Act and applicable tax requirements. Formal legal and tax validation should occur before commercial launch.

---

# 10. Recommended MVP Scope

## Must be included

* Business onboarding
* Authentication
* Team members and basic roles
* Dashboard
* Customer records
* Vehicle records
* Vehicle check-in
* Condition photos
* Inspection and diagnosis
* Estimates
* Customer approval records
* Repair orders and digital job cards
* Workshop status board
* Basic labour catalogue
* Basic parts recording
* Additional-work approval
* Quality check
* Invoices
* Payments and receipts
* Vehicle checkout
* Vehicle service history
* Basic reports
* PDF and print support
* Audit trail
* Responsive interface

## Valuable but conditional

These features can enter the MVP when they are essential to the target shops:

* Basic inventory quantities
* Technician time tracking
* Customer progress links
* Email notifications
* Service reminders
* Fleet customer accounts
* Deposits and partial payments
* Credit customers
* M-Pesa transaction references

## Defer until after MVP validation

* Full accounting system
* Payroll
* Comprehensive human-resources management
* Advanced procurement
* Supplier portals
* Insurance claim processing
* Multi-branch stock transfers
* AI diagnosis
* Predictive maintenance
* Telematics
* VIN decoding across every market
* Barcode hardware integration
* Native Android and iOS applications
* Automated WhatsApp conversations
* Customer loyalty programme
* Marketplace for parts
* Dynamic technician commissions
* Advanced appointment optimization
* Franchise management
* Complex fleet contracts
* Full offline synchronization

Trying to include all these capabilities in the first release would likely double or triple the implementation effort while reducing the probability of a stable launch.

---

# 11. Recommended Technical Architecture

A practical SaaS implementation can use:

## Frontend

* React with TypeScript or Vue with TypeScript
* Responsive web design
* Progressive Web App capabilities where valuable
* Component-based design system
* Form validation and draft handling

## Backend

* Laravel, Node.js, or another mature backend framework
* Versioned REST or structured application API
* Background processing for PDFs, emails, and image optimization
* Permission middleware
* Auditable domain events for sensitive actions

## Data and infrastructure

* PostgreSQL or MySQL
* Object storage for photos and documents
* Redis for queues, cache, and rate limiting
* Automated backups
* Error and performance monitoring
* Managed email service
* Cloud hosting with separate development, staging, and production environments

## Suggested main entities

* Business
* Location
* User
* Role
* Customer
* Vehicle
* CheckIn
* Inspection
* InspectionFinding
* Estimate
* EstimateItem
* Approval
* RepairOrder
* RepairOrderItem
* TechnicianAssignment
* LabourService
* Part
* StockMovement
* QualityCheck
* Invoice
* InvoiceItem
* Payment
* Receipt
* Checkout
* Recommendation
* Attachment
* Notification
* AuditEvent

All operational records should carry the business identifier. This is fundamental to tenant isolation in a multi-business SaaS platform.

---

# 12. Suggested SaaS Subscription Structure

A straightforward initial model could be:

| Plan     | Suitable for                       | Indicative capabilities                             |
| -------- | ---------------------------------- | --------------------------------------------------- |
| Starter  | Owner-operated workshop            | One location, limited users, core job workflow      |
| Workshop | Growing SME garage                 | More users, inventory, reports, customer links      |
| Pro      | Established or multi-team workshop | Advanced reporting, integrations, stronger controls |

Possible Kenyan-market validation ranges:

* Starter: KES 1,500–3,000 per month
* Workshop: KES 4,000–8,000 per month
* Pro: KES 10,000–20,000 per month

These are product-discovery estimates, not proven willingness-to-pay figures. Price validation should be conducted with at least 15–30 workshops before finalizing the model.

Per-job pricing is possible but can discourage staff from recording every repair. A subscription with usage limits is generally easier for workshops to understand and more aligned with complete operational adoption.

---

# 13. Realistic Delivery Projection

For a competent small product team:

| Stage                                           | Estimated duration |
| ----------------------------------------------- | -----------------: |
| Discovery and workflow validation               |          2–4 weeks |
| UX architecture and interface design            |          3–5 weeks |
| Core development                                |        12–18 weeks |
| Testing, security review, and pilot preparation |          3–5 weeks |
| Pilot operation and corrections                 |          4–8 weeks |

A credible pilot-ready MVP therefore requires approximately **5–8 months**.

A solo experienced full-stack developer is more realistically looking at **8–12 months**, assuming consistent full-time work and controlled scope.

A superficially functional prototype can be produced sooner, but it should not be mistaken for a reliable platform handling customer vehicles, approvals, and financial records.

---

# 14. Likely MVP Development Priorities

The recommended implementation order is:

1. Business accounts, authentication, and tenant isolation
2. Customers and vehicles
3. Check-in and inspection
4. Estimate and approval workflow
5. Repair orders and workshop board
6. Parts and labour recording
7. Quality control and checkout
8. Invoices, payments, and receipts
9. Reports and audit history
10. Customer links and notifications
11. Pilot feedback and workflow corrections

This sequence builds the full vehicle lifecycle before adding secondary automation.

---

# 15. Commercial and Operational Risks

| Risk                                          | Likelihood |   Impact | Response                                                            |
| --------------------------------------------- | ---------: | -------: | ------------------------------------------------------------------- |
| Staff continue using paper alongside the app  |        70% |     High | Make check-in and job updates faster than paper                     |
| Workshop processes differ substantially       |        65% |     High | Support configurable statuses and pilot several workshop types      |
| Incomplete technician updates                 |        60% |     High | Use simplified mobile job screens and manager alerts                |
| Customers dispute unauthorized work           |        50% |     High | Preserve item-level approval and revision history                   |
| Inventory records become inaccurate           |        65% |   Medium | Keep stock movements simple and require reasons for adjustments     |
| Owners resist subscription pricing            |        45% |   Medium | Prove reduced leakage, faster invoicing, and better job visibility  |
| Weak internet disrupts usage                  |        40% |     High | Preserve drafts and optimize the application for low bandwidth      |
| Scope expands into accounting and HR          |        75% |     High | Establish strict MVP boundaries                                     |
| Sensitive data leaks through poor permissions |        25% | Critical | Enforce tenant isolation, role checks, audits, and security testing |
| M-Pesa reconciliation becomes unreliable      |        35% |     High | Use transaction references and idempotent payment processing        |

The percentages are planning estimates based on typical SME digitization risks, not measured market statistics.

---

# 16. Success Metrics

The pilot should measure whether the application actually improves workshop operations.

## Adoption metrics

* Percentage of jobs recorded digitally
* Daily active staff
* Percentage of technicians updating assigned work
* Number of paper job cards still used
* Time required to train a new employee

## Operational metrics

* Average check-in time
* Estimate preparation time
* Customer approval time
* Repair turnaround time
* Percentage of delayed jobs
* Percentage of jobs requiring additional approval
* Percentage of jobs with complete inspection records

## Financial metrics

* Invoice completion rate
* Average invoice value
* Outstanding balance rate
* Unbilled parts and labour
* Discount rate
* Estimated gross profit by job
* Payment reconciliation errors

## Customer metrics

* Estimate view rate
* Approval response time
* Customer complaints about unauthorized work
* Repeat-customer rate
* Service-reminder conversion rate

A strong pilot target would be:

* More than 85% of workshop jobs recorded digitally
* More than 80% of staff using the platform weekly
* At least 30% faster estimate preparation
* At least 20% reduction in unbilled labour or parts
* Fewer than 2% of jobs disputed because of missing approval records

---

# 17. Final Product Definition

The MVP should be positioned as:

> A responsive workshop operations platform that helps SME auto repair shops check vehicles in, document inspections, obtain repair approvals, manage job cards, track parts and labour, invoice customers, record payments, and preserve complete vehicle service histories.

The product’s main value is not merely digitizing job cards. Its real value is establishing operational control:

* Every vehicle is accounted for.
* Every problem is documented.
* Every repair is authorized.
* Every part and labour item is chargeable.
* Every payment is traceable.
* Every completed visit becomes useful service history.

There is approximately an **80% likelihood** that check-in, estimates, approval control, repair tracking, invoicing, and payment visibility will deliver more immediate value to SME workshops than advanced inventory, accounting, AI, or fleet functionality. Those six areas should therefore define the first commercially testable release.
