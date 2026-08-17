# MVP Car Wash and Car Detailing Operations Web App

A car wash and car detailing operations web app is a centralized system for managing customers, vehicles, bookings, walk-ins, service packages, job execution, staff assignments, inspections, payments, inventory usage, and operational reporting.

The MVP should replace paper job cards, WhatsApp-based booking records, informal staff instructions, and manually calculated daily sales with one structured workflow.

It should support both:

* High-volume car wash businesses offering relatively short, standardized services.
* Car detailing businesses offering longer, higher-value, inspection-driven services.

The system should be mobile-first because attendants, supervisors, and business owners will primarily use smartphones or tablets.

---

## 1. Core Business Problem

SME car wash and detailing businesses commonly struggle with:

* Poor tracking of vehicles currently on the premises.
* Missing or incomplete customer records.
* Unrecorded services and payments.
* Weak accountability for cash collections.
* Difficulty assigning attendants and detailers.
* No reliable way to measure employee productivity.
* Customers waiting without knowing service progress.
* Inconsistent service pricing.
* Damage disputes without check-in evidence.
* Untracked use of chemicals and consumables.
* No consolidated daily, weekly, or monthly performance reports.
* Difficulty managing bookings alongside walk-in customers.
* Limited customer retention and follow-up capabilities.
* Revenue leakage caused by staff serving customers without recording transactions.

The platform should establish a digital trail from vehicle arrival through service completion, payment, and collection.

---

# 2. Primary Users

## 2.1 Business Owner

The owner requires visibility into:

* Daily sales.
* Number of vehicles serviced.
* Services sold.
* Cash and M-Pesa collections.
* Outstanding payments.
* Discounts and refunds.
* Staff performance.
* Jobs currently in progress.
* Inventory consumption.
* Customer return rates.
* Activity across one or more branches.

For the MVP, multi-branch management can be deferred unless it is a core commercial requirement.

## 2.2 Business Administrator

The administrator configures and maintains:

* Business information.
* Staff accounts.
* User roles.
* Service packages.
* Prices.
* Vehicle categories.
* Payment methods.
* Taxes and charges.
* Discounts.
* Operating hours.
* Receipt settings.
* Notification preferences.

In a small business, the owner and administrator will often be the same person.

## 2.3 Receptionist or Cashier

The receptionist or cashier manages:

* Walk-in registration.
* Customer and vehicle lookup.
* Bookings.
* Job card creation.
* Service selection.
* Quotations.
* Payment collection.
* Receipt issuance.
* Customer checkout.

## 2.4 Supervisor

The supervisor manages operational execution:

* The live job queue.
* Staff assignments.
* Vehicle inspections.
* Service status changes.
* Quality-control checks.
* Rework requests.
* Job completion approval.
* Operational delays and incidents.

## 2.5 Car Wash Attendant

The attendant needs a simplified interface showing:

* Assigned jobs.
* Vehicle details.
* Selected services.
* Special instructions.
* Required checklist.
* Job status.
* Start and completion actions.
* Before-and-after photographs, where required.

The attendant should not have access to sensitive financial reports.

## 2.6 Car Detailer

The detailer requires more detailed job information:

* Inspection findings.
* Paint, upholstery, or interior condition.
* Selected detailing package.
* Required treatments.
* Products or chemicals to use.
* Estimated completion time.
* Before-and-after photographs.
* Quality-control feedback.
* Rework instructions.

## 2.7 Customer

A full customer account is unnecessary for the initial MVP.

Customers can interact through:

* A public booking page.
* A booking confirmation link.
* Status links sent by SMS or WhatsApp.
* Digital quotation and invoice links.
* Digital receipts.
* Feedback links.

Customer accounts can be introduced later for memberships, subscriptions, loyalty balances, and vehicle history.

---

# 3. Core Operating Workflow

The central workflow should be:

```mermaid
flowchart TD
    A["Booking or Walk-in"] --> B["Find or Register Customer"]
    B --> C["Find or Register Vehicle"]
    C --> D["Vehicle Check-in"]
    D --> E["Select Services"]
    E --> F["Approve Price or Quotation"]
    F --> G["Create Job Card"]
    G --> H["Assign Staff or Work Bay"]
    H --> I["Perform Services"]
    I --> J["Quality-Control Inspection"]
    J --> K{"Approved?"}
    K -- No --> L["Return for Rework"]
    L --> J
    K -- Yes --> M["Invoice and Payment"]
    M --> N["Vehicle Checkout"]
    N --> O["Receipt and Feedback"]
```

This workflow must also support exceptions:

* A customer declines a quotation.
* A customer adds another service after work begins.
* A service is cancelled.
* A job is paused.
* A vehicle requires rework.
* The customer pays partially.
* The job is completed before payment.
* A booking becomes a no-show.
* The vehicle is collected by someone other than the registered customer.
* Existing vehicle damage is discovered during check-in.

---

# 4. MVP Functional Scope

## 4.1 Business Registration and Setup

The business onboarding process should collect:

* Business name.
* Business logo.
* Business phone number.
* Email address.
* Physical location.
* Operating hours.
* Currency.
* Tax status.
* Receipt details.
* M-Pesa till or paybill information.
* Default vehicle categories.
* Default service packages.
* Owner or administrator account.

The platform can generate starter service packages that the business edits during onboarding.

---

## 4.2 User Authentication and Access Control

The system should provide:

* Secure login.
* Password reset.
* Email or phone verification.
* Role-based access.
* Session management.
* Staff account activation and deactivation.
* Basic audit history.

Recommended MVP roles:

| Role          | Main Access                                          |
| ------------- | ---------------------------------------------------- |
| Owner         | Complete business and reporting access               |
| Administrator | Configuration, users, operations and reports         |
| Cashier       | Customers, vehicles, job cards and payments          |
| Supervisor    | Jobs, assignments, inspections and quality control   |
| Attendant     | Assigned jobs and service checklists                 |
| Detailer      | Assigned detailing jobs, inspections and photographs |

Permissions should be configurable later. Fixed role templates are sufficient for the MVP.

---

## 4.3 Customer Management

Each customer record should contain:

* Full name.
* Phone number.
* Email address, when available.
* Preferred contact method.
* Customer type: individual or corporate.
* Notes.
* Registered vehicles.
* Service history.
* Total visits.
* Total expenditure.
* Outstanding balance.
* Marketing consent.
* Date of last service.

Important controls include:

* Searching by phone number, name or license plate.
* Preventing accidental duplicate records.
* Editing customer information.
* Viewing every vehicle associated with the customer.
* Viewing previous jobs, invoices and receipts.

Corporate customers can eventually receive credit limits, monthly billing and fleet dashboards. Basic corporate identification can be included in the MVP, while formal credit management should be deferred.

---

## 4.4 Vehicle Management

The vehicle record should include:

* License plate or registration number.
* Vehicle make.
* Model.
* Colour.
* Vehicle category.
* Approximate year, where known.
* Customer or company owner.
* Special handling notes.
* Previous service history.
* Previous inspection photographs.
* Existing damage history.

Suggested vehicle categories:

* Motorcycle.
* Saloon car.
* Hatchback.
* Station wagon.
* Compact SUV.
* Full-size SUV.
* Pickup.
* Van.
* Minibus.
* Commercial vehicle.

Service prices should be determined by both the selected service and vehicle category.

For example, an exterior wash may cost differently for a saloon car, SUV, van and pickup.

---

## 4.5 Booking and Appointment Management

The booking module should support:

* Staff-created bookings.
* Public customer bookings.
* Date and time selection.
* Vehicle selection or registration.
* Service selection.
* Estimated duration.
* Estimated price.
* Booking notes.
* Customer confirmation.
* Rescheduling.
* Cancellation.
* No-show marking.
* Conversion from booking to active job.

Booking statuses should include:

* Pending.
* Confirmed.
* Checked in.
* Completed.
* Cancelled.
* No-show.

The public booking experience should be deliberately simple:

1. Select vehicle category.
2. Select one or more services.
3. Select date and available time.
4. Enter customer and vehicle details.
5. Review estimated price and duration.
6. Confirm the booking.
7. Receive confirmation.

Complex resource scheduling is not essential for the first MVP. The business can initially control the maximum number of bookings accepted in each time slot.

---

## 4.6 Walk-In Registration

Since many SME car wash customers arrive without appointments, walk-in processing must be exceptionally fast.

The cashier should be able to:

1. Search for the license plate or phone number.
2. Register a new customer or vehicle when not found.
3. Select services.
4. Confirm the price.
5. Record a basic inspection.
6. Create the job card.
7. Place the vehicle in the service queue.

A returning customer should be checked in within approximately 30–60 seconds.

---

## 4.7 Vehicle Check-In and Inspection

The check-in record protects both the customer and the business.

It should capture:

* Arrival date and time.
* Odometer reading, optionally.
* Fuel level, optionally.
* Visible external damage.
* Interior condition.
* Items left inside the vehicle.
* Special customer instructions.
* Before-service photographs.
* Expected completion time.
* Person handing over the vehicle.
* Staff member receiving the vehicle.

The inspection should use a configurable checklist.

Example damage categories:

* Scratches.
* Dents.
* Cracked glass.
* Damaged mirrors.
* Missing trim.
* Torn upholstery.
* Stains.
* Paint oxidation.
* Wheel damage.
* Warning lights.

For ordinary low-value washes, the business may use a shortened inspection. Full detailing jobs should require a more comprehensive condition report and photographs.

---

## 4.8 Service and Package Management

The business should be able to create and manage:

* Individual services.
* Bundled packages.
* Add-on services.
* Vehicle-specific prices.
* Estimated service durations.
* Service descriptions.
* Active or inactive status.
* Staff instructions.
* Customer-facing descriptions.
* Applicable taxes.

### Typical Car Wash Services

* Exterior body wash.
* Underwash.
* Interior vacuuming.
* Dashboard cleaning.
* Tire cleaning.
* Engine wash.
* Hand drying.
* Window cleaning.
* Wax application.
* Mat cleaning.
* Seat wiping.
* Express wash.

### Typical Car Detailing Services

* Interior deep cleaning.
* Seat shampooing.
* Carpet extraction.
* Leather cleaning and conditioning.
* Headliner cleaning.
* Odour removal.
* Paint decontamination.
* Clay-bar treatment.
* Machine polishing.
* Paint correction.
* Ceramic coating.
* Headlight restoration.
* Engine-bay detailing.
* Wheel and rim detailing.
* Trim restoration.
* Pet-hair removal.

### Example Packages

| Package          | Possible Contents                                     |
| ---------------- | ----------------------------------------------------- |
| Express Wash     | Exterior wash, rinse and dry                          |
| Standard Wash    | Exterior wash, vacuum, dashboard and windows          |
| Premium Wash     | Standard wash, tire dressing and wax                  |
| Interior Detail  | Vacuum, shampoo, stain treatment and conditioning     |
| Full Detail      | Interior detail, exterior decontamination and polish  |
| Paint Correction | Inspection, decontamination, polishing and protection |

Packages should permit optional add-ons and price overrides by authorized users.

---

## 4.9 Quotation Management

Detailed services frequently require inspection before the final price is known.

The quotation feature should support:

* Selected services.
* Additional recommended work.
* Labour charges.
* Product or material charges.
* Discount.
* Tax.
* Total amount.
* Estimated duration.
* Terms and conditions.
* Customer approval status.
* Quotation expiry date.
* Digital sharing.

Quotation statuses:

* Draft.
* Sent.
* Viewed.
* Approved.
* Declined.
* Expired.
* Converted to job.

For the leanest MVP, customer approval can be recorded manually by the cashier. Digital approval through a secure link is valuable but not mandatory for the first release.

---

## 4.10 Digital Job Cards

Every accepted service request should generate a job card.

The job card should contain:

* Unique job number.
* Customer.
* Vehicle.
* Check-in record.
* Selected services.
* Price or approved quotation.
* Assigned staff.
* Assigned work bay, optionally.
* Start time.
* Estimated completion time.
* Actual completion time.
* Service checklist.
* Special instructions.
* Photographs.
* Notes.
* Status history.
* Quality-control result.
* Invoice and payment status.

Recommended job statuses:

* Awaiting service.
* Assigned.
* In progress.
* Paused.
* Awaiting quality control.
* Rework required.
* Ready for collection.
* Completed.
* Cancelled.

Financial and operational statuses should remain separate. A job can be operationally complete while its invoice remains unpaid.

---

## 4.11 Live Job Queue

The live operations board is one of the platform’s most important screens.

It should show:

* Vehicle registration number.
* Vehicle category.
* Customer name.
* Selected package.
* Assigned staff.
* Current stage.
* Time entered.
* Time in the current stage.
* Estimated completion time.
* Payment status.
* Delay indicator.

The board can be organized into columns:

| Queue Stage     | Meaning                                  |
| --------------- | ---------------------------------------- |
| Waiting         | Checked in but not started               |
| In Progress     | Staff are actively servicing the vehicle |
| Quality Control | Service is being inspected               |
| Rework          | Corrections are required                 |
| Ready           | Approved and awaiting collection         |
| Completed       | Vehicle has been checked out             |

For busy businesses, the board should be visible on a reception television or tablet. A dedicated large-screen display can be added after the MVP.

---

## 4.12 Staff Assignment and Work Tracking

Supervisors should be able to:

* Assign one or more staff members to a job.
* Reassign jobs.
* Assign a lead attendant or detailer.
* Record service start and stop times.
* Record pauses and delay reasons.
* See staff currently available.
* See jobs assigned to each staff member.
* Review completed jobs.

Staff should be able to:

* View their assigned work.
* Start a job.
* Complete checklist items.
* Add notes.
* Upload photographs.
* Mark the job ready for inspection.

Detailed payroll, commissions and shift scheduling should not be included in the first MVP. The platform should, however, collect enough operational data to support these features later.

---

## 4.13 Service Checklists

Each service or package should have a checklist.

Example standard wash checklist:

* Rinse vehicle.
* Apply shampoo.
* Clean body panels.
* Clean wheels.
* Rinse shampoo.
* Dry exterior.
* Vacuum interior.
* Clean dashboard.
* Clean windows.
* Apply tire dressing.
* Conduct final inspection.

Checklists provide:

* Consistent service quality.
* Clear staff responsibility.
* Evidence of completed work.
* Easier supervisor inspections.
* Better staff training.

For the MVP, checklists can be template-based rather than fully customizable.

---

## 4.14 Photographs and Evidence

Photographs should be associated with specific stages:

* Check-in condition.
* During service.
* Damage discovered.
* Service completion.
* Quality-control issue.
* Checkout.

Each photograph should store:

* Job identifier.
* Date and time.
* Uploaded by.
* Stage.
* Optional description.

Photographs are particularly important for:

* Paint correction.
* Ceramic coating.
* Interior restoration.
* Damage disputes.
* High-value vehicles.
* Corporate or fleet customers.

Storage limits and image compression are necessary to control operating costs.

---

## 4.15 Quality Control and Rework

A completed service should not automatically mean that the vehicle is ready for collection.

The quality-control process should allow the supervisor to:

* Review the required checklist.
* Inspect the vehicle.
* Add photographs.
* Approve the work.
* Reject the work.
* Select failed checklist items.
* Add rework instructions.
* Reassign the job.
* Record the final approval time.

Quality-control outcomes:

* Passed.
* Passed with notes.
* Rework required.
* Customer accepted exception.

This feature differentiates a genuine operations platform from a basic point-of-sale application.

---

## 4.16 Invoicing and Payments

The platform should generate an invoice from the approved job card.

The invoice should include:

* Business details.
* Invoice number.
* Customer details.
* Vehicle registration.
* Services performed.
* Quantity.
* Unit price.
* Discounts.
* Tax.
* Total amount.
* Amount paid.
* Balance due.
* Payment method.
* Payment reference.
* Date and cashier.

Recommended payment methods for Kenyan SMEs:

* M-Pesa.
* Cash.
* Card.
* Bank transfer.
* Credit account.
* Mixed payment.

Payment capabilities should include:

* Full payment.
* Partial payment.
* Split payment.
* Outstanding balance.
* Manual M-Pesa reference entry.
* Payment reversal by an authorized user.
* Receipt generation.
* Receipt sharing through email, SMS or WhatsApp link.

Direct M-Pesa API integration is valuable, but manual confirmation can be used in the first release to reduce development and compliance complexity.

---

## 4.17 Vehicle Checkout

Checkout should capture:

* Quality-control approval.
* Final invoice status.
* Customer or collector’s name.
* Collector’s phone number.
* Collection date and time.
* Staff member releasing the vehicle.
* Optional customer confirmation.
* Outstanding balance acknowledgement.
* Final notes.

The system should prevent unauthorized checkout when:

* Quality control has not been completed.
* Required payment has not been received.
* A supervisor hold exists.

Authorized users should be able to override the restriction, but every override must be logged.

---

## 4.18 Receipts and Customer Notifications

The platform should generate a digital receipt containing:

* Receipt number.
* Business details.
* Customer.
* Vehicle.
* Services.
* Total amount.
* Payment method.
* Payment reference.
* Outstanding balance.
* Date and cashier.

Useful customer notifications include:

* Booking confirmation.
* Booking reminder.
* Vehicle checked in.
* Additional work approval request.
* Vehicle ready for collection.
* Payment confirmation.
* Digital receipt.
* Feedback request.
* Recommended next service reminder.

The lean MVP can use copyable WhatsApp messages and email. Automated WhatsApp Business API and SMS integrations can follow later.

---

## 4.19 Basic Inventory and Consumables

Car wash and detailing businesses consume:

* Shampoo.
* Wax.
* Polish.
* Degreasers.
* Tire dressing.
* Upholstery shampoo.
* Leather conditioner.
* Ceramic coating products.
* Microfiber cloths.
* Brushes.
* Air fresheners.
* Disposable supplies.

A practical MVP inventory module should support:

* Item name.
* Category.
* Unit of measure.
* Current quantity.
* Minimum stock level.
* Stock received.
* Stock adjustment.
* Stock used.
* Low-stock alerts.
* Supplier name, optionally.
* Inventory movement history.

Automatic deduction per completed service sounds attractive, but it depends on reliable product-usage formulas. For an MVP, manual stock issues and optional service-level usage estimates are more realistic.

A full purchasing, supplier invoice and warehouse system should be deferred.

---

## 4.20 Discounts, Refunds and Adjustments

The system should support controlled financial adjustments:

* Fixed-amount discount.
* Percentage discount.
* Promotional code.
* Complimentary service.
* Refund.
* Payment reversal.
* Invoice correction.
* Write-off.

Controls should include:

* Discount limits by role.
* Mandatory reason.
* Supervisor approval above a configured threshold.
* Complete audit history.
* Inclusion in financial reports.

This is essential for reducing revenue leakage.

---

# 5. Dashboards and Reporting

## 5.1 Owner Dashboard

The owner dashboard should show:

* Sales today.
* Payments received today.
* Vehicles serviced today.
* Jobs currently waiting.
* Jobs in progress.
* Vehicles ready for collection.
* Outstanding balances.
* Average service value.
* Average service duration.
* Top-selling services.
* Staff currently working.
* Discounts and refunds.
* Low-stock items.

## 5.2 Operational Reports

The MVP should provide:

* Daily job report.
* Jobs by status.
* Vehicles serviced by date.
* Average turnaround time.
* Delayed jobs.
* Rework report.
* Cancelled jobs.
* Booking no-show report.
* Staff productivity.
* Services completed per employee.

## 5.3 Financial Reports

Required reports include:

* Daily sales summary.
* Sales by service.
* Sales by payment method.
* Payments received.
* Outstanding balances.
* Discounts.
* Refunds.
* Tax summary.
* Cashier collections.
* Average transaction value.

## 5.4 Customer Reports

Useful customer reports include:

* New customers.
* Returning customers.
* Customer visit frequency.
* Top customers by spending.
* Inactive customers.
* Customer vehicle count.
* Last service date.
* Customer feedback.

## 5.5 Inventory Reports

The inventory component should report:

* Current stock.
* Low-stock items.
* Stock received.
* Stock issued.
* Stock adjustments.
* Estimated consumption by period.

Reports should be filterable by date and exportable to CSV. PDF export can follow later.

---

# 6. Car Wash Versus Detailing Requirements

Although these businesses overlap, they are operationally different.

| Area                  | Car Wash                  | Car Detailing                   |
| --------------------- | ------------------------- | ------------------------------- |
| Service duration      | Short                     | Several hours or days           |
| Customer volume       | High                      | Lower                           |
| Pricing               | Mostly standardized       | Often inspection-based          |
| Inspection depth      | Basic                     | Comprehensive                   |
| Photographs           | Optional for routine jobs | Strongly recommended            |
| Staff assignment      | One or several attendants | Skilled detailer or team        |
| Materials             | Relatively predictable    | Product-intensive and variable  |
| Quality control       | Short checklist           | Detailed stage-based inspection |
| Booking importance    | Moderate                  | High                            |
| Quotation requirement | Occasional                | Common                          |
| Progress tracking     | Simple stages             | Multiple detailed stages        |
| Customer approval     | Usually immediate         | Often required after inspection |

The product should therefore use one common job model while allowing the business to configure lightweight or comprehensive workflows.

---

# 7. Recommended Web Application Pages

## Public Pages

* Landing page.
* Services and packages.
* Pricing.
* Book appointment.
* Booking confirmation.
* Booking lookup.
* Contact page.
* Terms and conditions.
* Privacy policy.

## Authentication Pages

* Login.
* Forgot password.
* Reset password.
* Verify account.
* Accept staff invitation.

## Business Setup Pages

* Business profile.
* Operating hours.
* Service packages.
* Vehicle categories.
* Pricing.
* Payment settings.
* Receipt settings.
* Staff and roles.
* Notification settings.

## Operations Pages

* Operations dashboard.
* Booking calendar.
* Walk-in check-in.
* Customer search.
* Customer profile.
* Vehicle profile.
* Vehicle inspection.
* Quotations.
* Job cards.
* Live job queue.
* My assigned jobs.
* Quality control.
* Rework queue.
* Ready-for-collection queue.
* Vehicle checkout.

## Financial Pages

* Invoices.
* Invoice details.
* Record payment.
* Receipts.
* Outstanding balances.
* Discounts and refunds.
* Daily cash reconciliation.

## Inventory Pages

* Inventory dashboard.
* Inventory items.
* Stock movement.
* Receive stock.
* Issue stock.
* Low-stock alerts.

## Reports Pages

* Sales reports.
* Operational reports.
* Staff performance.
* Customer reports.
* Inventory reports.
* Audit history.

---

# 8. Core Data Entities

The platform’s foundational data model should include:

| Entity                 | Purpose                                      |
| ---------------------- | -------------------------------------------- |
| Business               | Stores the subscribing company               |
| Branch                 | Represents an operating location             |
| User                   | Stores staff login information               |
| Role                   | Controls user access                         |
| Customer               | Stores customer information                  |
| Vehicle                | Stores customer vehicle information          |
| Vehicle Category       | Determines service applicability and pricing |
| Booking                | Represents a future appointment              |
| Inspection             | Records vehicle condition                    |
| Inspection Item        | Stores individual inspection findings        |
| Service                | Represents an individual service             |
| Service Package        | Groups multiple services                     |
| Price                  | Stores price by service and vehicle category |
| Quotation              | Stores proposed work and pricing             |
| Job Card               | Controls the operational service process     |
| Job Service            | Connects selected services to a job          |
| Job Assignment         | Connects staff members to a job              |
| Checklist              | Defines required service steps               |
| Checklist Result       | Records completed steps                      |
| Job Status History     | Preserves every status change                |
| Media                  | Stores photographs and documents             |
| Quality-Control Record | Stores inspection and rework decisions       |
| Invoice                | Records money owed                           |
| Invoice Item           | Stores billed services and charges           |
| Payment                | Records received payments                    |
| Receipt                | Confirms payment                             |
| Inventory Item         | Stores consumables                           |
| Stock Movement         | Records inventory additions and deductions   |
| Notification           | Stores customer and staff communication      |
| Audit Log              | Records sensitive system activity            |
| Feedback               | Stores customer ratings and comments         |

Every business-owned record should include a business identifier to maintain tenant separation in a multi-tenant SaaS architecture.

---

# 9. MVP Scope Prioritization

## Must Have

* Business registration.
* Staff accounts and fixed roles.
* Customer management.
* Vehicle management.
* Walk-in check-in.
* Basic bookings.
* Configurable services and prices.
* Vehicle-category pricing.
* Inspection checklist.
* Before-and-after photographs.
* Quotations.
* Digital job cards.
* Live operations queue.
* Staff assignment.
* Service checklists.
* Quality-control and rework.
* Invoices.
* Cash and M-Pesa payment recording.
* Receipts.
* Vehicle checkout.
* Basic dashboards.
* Daily sales reports.
* Staff activity reports.
* Audit logs.
* Mobile-responsive interface.

## Should Have

* Public booking page.
* Partial and split payments.
* Inventory tracking.
* Customer feedback.
* Email notifications.
* Copyable WhatsApp notifications.
* Discount controls.
* CSV exports.
* Corporate customer identification.
* Basic daily cash reconciliation.

## Post-MVP

* Native Android and iOS applications.
* Direct M-Pesa Daraja integration.
* Automated WhatsApp Business messaging.
* SMS integration.
* Customer accounts.
* Loyalty points.
* Memberships.
* Prepaid wash bundles.
* Gift vouchers.
* Recurring subscriptions.
* Fleet management.
* Corporate credit billing.
* Supplier and purchase-order management.
* Payroll and commissions.
* Shift scheduling.
* Automated inventory deduction.
* Accounting integrations.
* License-plate recognition.
* IoT equipment integration.
* AI damage detection.
* Route or mobile-detailing dispatch.
* Franchise management.
* Advanced multi-branch analytics.

---

# 10. Features That Should Not Enter the Initial MVP

The first release should avoid becoming an ERP system.

Exclude:

* Full accounting.
* General ledger.
* Payroll processing.
* Human resources management.
* Complex procurement.
* Advanced CRM automation.
* Native mobile applications.
* AI vehicle inspection.
* Automatic number-plate recognition.
* Marketplace functionality.
* Customer social networking.
* Complex fleet contracting.
* Franchise royalty processing.
* IoT machinery control.
* Advanced route planning.
* Fully configurable workflow builders.

These features increase cost and delivery risk without proving the core operational value.

---

# 11. Recommended MVP Navigation

A concise primary navigation could be:

1. Dashboard
2. Bookings
3. Check In
4. Jobs
5. Customers
6. Payments
7. Inventory
8. Reports
9. Settings

The “Check In” action should remain visible at all times because it is the most frequently used operational entry point.

Staff accounts should see a reduced navigation:

1. My Jobs
2. Job Queue
3. Completed Jobs
4. Profile

---

# 12. Important Business Rules

The system should enforce the following:

* Every job must belong to a customer and vehicle.
* Every active job must contain at least one service.
* Prices overridden by staff must be logged.
* Discounts above the user’s limit require authorization.
* Inspection photographs cannot silently replace earlier evidence.
* Every status change must record the user and timestamp.
* A job cannot become “Ready for Collection” before quality-control approval.
* A completed invoice cannot be edited without creating an adjustment trail.
* Payments cannot be deleted; they can only be reversed with authorization.
* Checkout overrides must record a reason.
* Deactivated staff accounts must retain their historical records.
* One customer can own multiple vehicles.
* One vehicle may have a history involving different owners.
* Operational completion and payment completion must remain separate.
* Every tenant’s data must be isolated from other businesses.

---

# 13. Non-Functional Requirements

## Security

* HTTPS encryption.
* Password hashing.
* Role-based authorization.
* Tenant data isolation.
* Rate limiting.
* Secure file uploads.
* File-type validation.
* Audit logging.
* Automated database backups.
* Protection against common web vulnerabilities.
* Session expiration.
* Account deactivation.

## Performance

The MVP should target:

* Common screen loads within approximately two seconds under normal conditions.
* Fast customer and license-plate search.
* Immediate job-board status updates.
* Compressed image uploads.
* Pagination for long customer, vehicle and transaction lists.

## Reliability

The platform should provide:

* Automated backups.
* Error monitoring.
* Payment idempotency.
* Protection against duplicate form submissions.
* Consistent invoice and receipt numbering.
* Recovery procedures.
* Safe handling of unreliable mobile connections.

## Mobile Responsiveness

Critical actions must work well on mobile:

* Check-in.
* Inspection.
* Photograph upload.
* Staff assignment.
* Checklist completion.
* Job status updates.
* Quality control.
* Payment entry.
* Checkout.

---

# 14. Recommended Technical Architecture

A practical architecture for this SaaS would include:

* Responsive progressive web application.
* REST or structured server API.
* Relational database such as PostgreSQL.
* Cloud object storage for photographs.
* Background job processing for notifications and report generation.
* Multi-tenant data architecture.
* Role-based authorization.
* Automated backups.
* Centralized error monitoring.
* Event-based audit logging.

A Laravel backend with Vue or React and TypeScript would suit this platform well. PostgreSQL would provide strong relational consistency for jobs, invoices, payments and reporting.

The MVP should begin as a modular monolith. Microservices would add infrastructure complexity without a justified operational advantage at this stage.

---

# 15. Suggested SaaS Commercial Model

A sensible pricing model would be based on business size and operational usage.

## Starter

Suitable for a small single-location car wash:

* One branch.
* Limited staff accounts.
* Customers and vehicles.
* Walk-ins and bookings.
* Job cards.
* Payments and receipts.
* Basic reports.

## Growth

Suitable for established car wash and detailing businesses:

* More staff accounts.
* Detailed inspections.
* Quality control.
* Inventory.
* Customer communication.
* Advanced reports.
* Service photographs.

## Business

Suitable for multi-location or high-volume operators:

* Multiple branches.
* Central owner dashboard.
* Corporate customers.
* Fleet functionality.
* Advanced permissions.
* API integrations.
* Priority support.

For the Kenyan SME market, a fixed monthly subscription will be easier for businesses to understand than unpredictable usage billing. Usage limits can apply to photographs, messages, branches and staff accounts.

A hybrid model could combine:

* Base monthly subscription.
* Included staff and storage.
* Additional branch fee.
* Additional messaging fee.
* Optional M-Pesa and WhatsApp integration charges.

---

# 16. Realistic MVP Delivery Estimate

For a properly tested, production-ready web MVP:

| Workstream                        | Approximate Duration |
| --------------------------------- | -------------------: |
| Product definition and UX flows   |            2–3 weeks |
| UI design and design system       |            2–4 weeks |
| Authentication and business setup |            1–2 weeks |
| Customers, vehicles and bookings  |            2–3 weeks |
| Inspections and job cards         |            3–4 weeks |
| Live queue and staff workflows    |            2–3 weeks |
| Quality control and rework        |            1–2 weeks |
| Invoicing, payments and receipts  |            2–3 weeks |
| Dashboards and reports            |            2–3 weeks |
| Inventory basics                  |            1–2 weeks |
| Testing, security and deployment  |            3–4 weeks |

With overlapping work, a capable team could deliver this in approximately 14–20 weeks. A solo full-stack developer should plan for roughly 24–36 weeks.

Delivery probability under a disciplined, frozen MVP scope:

* 14–20 weeks with an experienced product team: approximately 70%.
* Under 12 weeks with full functionality listed above: approximately 20%.
* Solo delivery within six months: approximately 55–65%.
* Scope expansion causing at least a one-month delay: approximately 75% unless post-MVP boundaries are contractually enforced.

---

# 17. Recommended MVP Positioning

The platform should not position itself merely as “car wash software.” That description understates its value.

A stronger positioning statement is:

> A mobile-first operations platform that helps car wash and detailing businesses control every vehicle, service, employee, payment and customer interaction—from check-in to collection.

Its clearest competitive value is:

* Faster vehicle processing.
* Reduced revenue leakage.
* Better service consistency.
* Stronger damage-dispute protection.
* Clear staff accountability.
* Real-time business visibility.
* Better customer retention.
* A complete vehicle service history.

The strongest initial product strategy is to perfect the operational chain of **check-in → job card → staff execution → quality control → payment → checkout**. That is the platform’s core. Booking, inventory, loyalty, subscriptions and integrations should support that chain rather than distract from it.
