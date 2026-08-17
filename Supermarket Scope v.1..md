# MVP Supermarket Operations Web App

A supermarket operations web app is a centralized platform that helps an SME supermarket manage daily sales, products, inventory, purchases, suppliers, customers, expenses, staff activity, payments, and business reporting.

For an MVP, the objective is not to reproduce a full enterprise resource planning system. It is to provide the smallest reliable platform capable of running the supermarket’s essential front-office and back-office operations.

The MVP should answer six operational questions:

1. What was sold?
2. What is currently in stock?
3. What needs to be reordered?
4. What was purchased and from which supplier?
5. How much money was received, spent, or lost?
6. Which staff member performed each transaction?

---

## 1. Target Businesses

The platform would primarily serve:

* Independent supermarkets
* Minimarts
* Convenience stores
* Grocery stores
* Neighborhood retail shops
* Small supermarket chains
* Supermarkets with one or a few branches
* Owner-managed retail businesses
* Businesses transitioning from notebooks, spreadsheets, or basic cash registers

The primary market is supermarkets that require better operational control but cannot justify the cost or complexity of enterprise retail software.

---

## 2. Primary Users

### Business Owner

The owner requires visibility across the entire business.

Typical permissions include:

* View revenue, profit estimates, expenses, and stock value
* Review sales and payment reports
* Manage branches
* Manage staff accounts and permissions
* Review suspicious activities and stock adjustments
* Configure business settings
* Access audit logs
* Approve sensitive transactions

### Store Manager

The manager controls daily store operations.

Typical permissions include:

* Manage products and prices
* Monitor inventory
* create purchase orders
* Receive supplier deliveries
* Perform and approve stock adjustments
* Manage shifts
* Review cashier performance
* View operational reports
* Approve returns, refunds, and discounts

### Cashier

The cashier primarily operates the point-of-sale interface.

Typical permissions include:

* Search or scan products
* Create sales
* Accept payments
* Print or send receipts
* Place sales on hold
* Process authorized returns
* Open and close shifts
* Count the cash drawer

### Inventory or Store Clerk

The clerk controls physical stock movement.

Typical permissions include:

* Receive stock
* Record damaged or expired goods
* Conduct stock counts
* Transfer stock between storage locations
* Print barcode labels
* Monitor low-stock products

### Accountant or Bookkeeper

This can be an optional MVP role.

Typical permissions include:

* View financial summaries
* Review payments and expenses
* Export reports
* Reconcile cash and digital payments
* Review supplier balances
* Access tax-related transaction records

---

# 3. Core MVP Modules

## 3.1 Authentication and Business Setup

The system should provide secure access and initial supermarket configuration.

### Account creation

The owner enters:

* Business name
* Business registration name
* Email address
* Phone number
* Physical address
* Tax or registration number where applicable
* Default currency
* Time zone
* Receipt information
* Initial branch information

### Authentication

The MVP should support:

* Email or phone-number login
* Secure password authentication
* Password recovery
* Session management
* Account activation and deactivation
* Optional one-time-password verification
* Role-based access control

### Initial onboarding

A guided setup process should help the owner:

1. Create the business.
2. Configure the first branch.
3. Add products.
4. Add suppliers.
5. Import or enter opening stock.
6. Create staff accounts.
7. Configure payment methods.
8. Configure receipts.
9. Open the first sales register.

---

## 3.2 Dashboard

The dashboard should provide an immediate view of current operations.

### Recommended dashboard indicators

* Sales today
* Gross sales this week
* Number of transactions
* Average transaction value
* Estimated gross profit
* Cash received
* Digital payments received
* Outstanding credit sales
* Expenses today
* Products low in stock
* Products out of stock
* Products approaching expiry
* Stock value
* Pending purchase orders
* Supplier balances
* Cashier shift status
* Recent returns and refunds

### Quick actions

* Start a new sale
* Add a product
* Receive stock
* Create a purchase order
* Record an expense
* Start a stock count
* Open or close a register
* View low-stock products

The dashboard must use the permissions of the logged-in user. A cashier should not see confidential business-wide profitability information unless authorized.

---

# 4. Point of Sale

The point-of-sale module is the operational center of the supermarket.

## 4.1 Product selection

Cashiers should be able to:

* Scan a barcode
* Search by product name
* Search by SKU
* Browse product categories
* Select frequently sold products
* Enter quantities
* Sell products by unit
* Sell products by weight where supported
* Remove an item before payment
* Change a quantity
* View the current selling price
* View available stock

## 4.2 Shopping cart

The cart should display:

* Product name
* Unit price
* Quantity
* Discount
* Tax where configured
* Line total
* Subtotal
* Total discount
* Tax total
* Final amount payable

## 4.3 Discounts

The MVP should support:

* Per-item discounts
* Whole-sale discounts
* Percentage discounts
* Fixed-amount discounts
* Manager approval above a configured limit
* A mandatory discount reason

Unrestricted discounting creates a substantial fraud risk. Every discount must record the responsible staff member, time, amount, and reason.

## 4.4 Payment methods

Depending on the target market, payment options can include:

* Cash
* Mobile money
* Debit or credit card
* Bank transfer
* Store credit
* Customer credit
* Split payments

A split payment allows one transaction to be settled using more than one method—for example, partly in cash and partly through mobile money.

## 4.5 Sale completion

Once payment is confirmed, the system should:

1. Create the sale record.
2. Record the payment.
3. Reduce inventory.
4. Generate a receipt.
5. Record the cashier and register.
6. Update sales reports.
7. Update the customer’s history when a customer is selected.

## 4.6 Receipts

Receipts should support:

* Thermal printing
* Standard printing
* PDF generation
* Email delivery
* SMS or messaging delivery through later integrations
* Reprinting with permission

The receipt should include:

* Supermarket name
* Branch
* Address and contact information
* Receipt number
* Date and time
* Cashier
* Items purchased
* Quantities and prices
* Discounts
* Taxes
* Total
* Payment method
* Amount tendered
* Change
* Return policy
* Customer details when applicable

---

# 5. Product Catalogue Management

The product catalogue maintains the supermarket’s sellable items.

## 5.1 Product information

Each product should contain:

* Product name
* Internal SKU
* Barcode
* Description
* Category
* Brand
* Unit of measure
* Cost price
* Selling price
* Wholesale price, when applicable
* Tax classification
* Reorder level
* Preferred supplier
* Product image
* Active or inactive status

## 5.2 Product variations

Products can have variations such as:

* Size
* Weight
* Flavor
* Packaging
* Color
* Brand variation

Each variation should have its own barcode, SKU, cost, price, and inventory balance.

For an MVP, each variation can be treated as an individual product linked to a common product family. This approach is simpler and more dependable than building an elaborate variant engine.

## 5.3 Product categories

Example categories include:

* Fresh produce
* Bakery
* Dairy
* Meat
* Beverages
* Household products
* Personal care
* Baby products
* Snacks
* Cleaning supplies
* Stationery
* Cooking ingredients

Categories should support:

* Category creation and editing
* Product assignment
* Category-level sales reporting
* Active and inactive statuses

## 5.4 Barcode management

The system should support:

* Manufacturer barcodes
* Internally generated barcodes
* Barcode scanner input
* Barcode label printing
* Duplicate barcode prevention
* Barcode reassignment with authorization

---

# 6. Inventory Management

Inventory management ensures that recorded stock corresponds with physical stock.

## 6.1 Stock records

For every product, the system should show:

* Quantity available
* Quantity reserved
* Quantity received
* Quantity sold
* Quantity returned
* Quantity damaged
* Quantity expired
* Quantity adjusted
* Reorder level
* Last purchase date
* Last sale date
* Average cost
* Current stock value

## 6.2 Inventory movements

Every stock change should create an inventory movement record.

Movement types include:

* Opening stock
* Supplier delivery
* Customer sale
* Customer return
* Supplier return
* Damage
* Expiry
* Theft or loss
* Manual correction
* Branch transfer
* Internal consumption
* Promotional giveaway

Each movement should record:

* Product
* Quantity
* Previous balance
* New balance
* Movement type
* Reference document
* Branch
* Staff member
* Date and time
* Reason or notes

Stock quantities must never change without a traceable movement record.

## 6.3 Low-stock alerts

The system should:

* Compare available stock with the reorder level
* Identify out-of-stock products
* Display low-stock alerts
* Generate a suggested reorder list
* Identify products that have not been replenished
* Allow alerts to be filtered by category or supplier

## 6.4 Expiry and batch tracking

Supermarkets frequently handle goods with different expiry dates. The MVP should support basic batch tracking for perishable products.

A batch should contain:

* Batch or lot number
* Product
* Quantity received
* Supplier
* Purchase cost
* Manufacturing date, where available
* Expiry date
* Date received

The system should identify:

* Expired stock
* Stock expiring within a configurable number of days
* Products that should be discounted or removed
* The financial value of expiring stock

A practical MVP can make batch tracking optional per product. Requiring it for every product would slow down receiving operations unnecessarily.

## 6.5 Stock counts

The platform should support physical stocktaking.

The workflow should allow staff to:

1. Create a stock-count session.
2. Select a category, location, or the entire store.
3. Record physically counted quantities.
4. Compare recorded and actual stock.
5. Identify shortages and surpluses.
6. Add explanations.
7. Submit discrepancies for approval.
8. Apply approved adjustments.
9. generate a stock-count report.

---

# 7. Purchasing and Supplier Management

## 7.1 Supplier records

Each supplier record should include:

* Supplier name
* Contact person
* Phone number
* Email address
* Physical address
* Tax or registration number
* Products supplied
* Payment terms
* Credit limit
* Current balance
* Notes
* Active or inactive status

## 7.2 Purchase orders

Managers should be able to create purchase orders containing:

* Purchase-order number
* Supplier
* Branch
* Products
* Ordered quantities
* Expected unit costs
* Taxes
* Expected total
* Expected delivery date
* Notes
* Created by
* Approval status

Recommended statuses are:

* Draft
* Pending approval
* Approved
* Sent
* Partially received
* Fully received
* Cancelled

## 7.3 Receiving stock

When a supplier delivers goods, staff should record:

* Purchase order
* Supplier invoice or delivery-note number
* Products received
* Ordered quantity
* Received quantity
* Rejected quantity
* Damaged quantity
* Actual unit cost
* Batch number
* Expiry date
* Delivery date
* Receiving staff member

The system should allow partial deliveries. An order for 100 units can therefore remain partially received after only 70 units arrive.

## 7.4 Supplier returns

Staff should be able to return products because of:

* Incorrect items
* Excess quantities
* Damage
* Expiry
* Poor quality
* Pricing disputes

Supplier returns should reduce stock and update the supplier transaction record.

## 7.5 Supplier balances

A basic supplier ledger should show:

* Purchases
* Payments
* Returns
* Credit notes
* Outstanding balance
* Due dates
* Overdue amounts

Full accounting can remain outside the MVP, but supplier obligations must remain visible.

---

# 8. Customer Management

Customer accounts should be optional during checkout so that walk-in purchases remain fast.

## 8.1 Customer profile

A customer record may contain:

* Customer name
* Phone number
* Email address
* Customer number
* Address
* Purchase history
* Total amount spent
* Loyalty points
* Credit balance
* Outstanding debt
* Notes

## 8.2 Customer credit

Customer credit is operationally useful but carries significant financial risk.

The MVP can support:

* Authorized credit customers
* Credit limits
* Payment due dates
* Outstanding balances
* Partial repayments
* Credit sale receipts
* Customer statements
* Overdue-account reporting

Only authorized roles should create credit sales or change credit limits.

## 8.3 Loyalty functionality

A basic loyalty system can support:

* Points earned from purchases
* Points redemption
* Minimum redemption thresholds
* Points balance
* Points history
* Manual adjustment with authorization

Loyalty is useful but not essential for the first operational release. It should follow stable POS and inventory functionality.

---

# 9. Returns, Refunds, and Exchanges

The system should support controlled post-sale corrections.

## 9.1 Return workflow

Staff should:

1. Search for the original receipt.
2. Select the returned item.
3. Enter the quantity.
4. Choose a return reason.
5. State the condition of the product.
6. Select refund, exchange, or store credit.
7. Obtain approval when required.
8. Complete the transaction.

## 9.2 Return conditions

Returned stock should not automatically become sellable. The receiving employee should classify it as:

* Resellable
* Damaged
* Expired
* Quarantined
* Returned to supplier

## 9.3 Refund controls

The system should record:

* Original transaction
* Returned products
* Refunded amount
* Refund method
* Reason
* Processing employee
* Approving manager
* Date and time

Cash refunds, refunds without receipts, and refunds processed by the original cashier present elevated fraud risks and should require manager approval.

---

# 10. Cash Registers and Shift Management

## 10.1 Register setup

Each checkout point should have a register containing:

* Register name
* Branch
* Assigned device or terminal
* Current cashier
* Opening balance
* Current shift status

## 10.2 Opening a shift

The cashier records:

* Opening cash balance
* Start time
* Register
* Optional denomination count

## 10.3 Closing a shift

The closing workflow should calculate:

* Expected cash
* Actual counted cash
* Cash difference
* Digital-payment totals
* Card-payment totals
* Refunds
* Cash withdrawals
* Cash deposits
* Total transactions
* Opening and closing times

The cashier enters the actual amount counted. The system identifies a shortage or surplus, but the cashier should not be shown the expected cash amount before entering the count.

## 10.4 Cash movements

Non-sale register movements should include:

* Cash added to the drawer
* Cash removed for safe deposit
* Petty cash withdrawal
* Correction
* Manager cash collection

Every cash movement requires a reason and responsible employee.

---

# 11. Expense Management

The supermarket should be able to record operating expenses such as:

* Transport
* Electricity
* Water
* Internet
* Rent
* Repairs
* Cleaning supplies
* Packaging
* Staff meals
* Licenses
* Petty cash
* Marketing
* Security

Each expense record should include:

* Category
* Amount
* Payment method
* Date
* Branch
* Supplier or payee
* Reference number
* Description
* Receipt attachment
* Staff member
* Approval status

Expense recording allows the owner to distinguish sales revenue from actual business performance.

---

# 12. Reports and Analytics

The MVP should produce actionable reports rather than advanced predictive analytics.

## 12.1 Sales reports

* Daily sales
* Weekly sales
* Monthly sales
* Sales by branch
* Sales by cashier
* Sales by register
* Sales by product
* Sales by category
* Sales by payment method
* Discounts issued
* Returns and refunds
* Average transaction value
* Peak transaction periods

## 12.2 Inventory reports

* Current stock
* Stock valuation
* Low-stock products
* Out-of-stock products
* Stock movement history
* Damaged stock
* Expired stock
* Stock approaching expiry
* Stock-count variances
* Slow-moving products
* Fast-moving products
* Products with no recent sales

## 12.3 Purchasing reports

* Purchases by supplier
* Purchases by product
* Pending purchase orders
* Partially received orders
* Purchase-price changes
* Supplier returns
* Supplier balances
* Outstanding supplier payments

## 12.4 Financial summaries

The MVP should provide:

* Gross sales
* Net sales
* Cost of goods sold
* Estimated gross profit
* Gross margin
* Expenses
* Refund totals
* Outstanding customer credit
* Outstanding supplier balances
* Payment-method reconciliation

The system should label profit as “estimated” until a full accounting model covers taxes, payroll, depreciation, accruals, and other liabilities.

## 12.5 Exporting

Reports should be exportable as:

* CSV
* Excel
* PDF
* Printable reports

---

# 13. Staff, Roles, and Permissions

A role-based permission system is essential.

## 13.1 Standard roles

* Owner
* Administrator
* Manager
* Cashier
* Inventory clerk
* Accountant
* Read-only auditor

## 13.2 Permission examples

Permissions should be granular enough to control who can:

* View cost prices
* View profits
* Change selling prices
* Apply discounts
* Process returns
* Issue refunds
* Adjust inventory
* Approve stock discrepancies
* Create purchase orders
* Receive deliveries
* Record supplier payments
* Record expenses
* Manage staff
* Export reports
* View audit logs
* Change business settings

## 13.3 Staff management

The system should support:

* Employee account creation
* Role assignment
* Branch assignment
* Account activation and deactivation
* Password reset
* Session termination
* PIN-based POS access
* Last-login information

---

# 14. Audit Trail and Loss Prevention

Supermarket systems handle cash and physical stock; an audit trail is therefore mandatory.

The platform should record:

* Successful and failed logins
* Price changes
* Cost-price changes
* Discounts
* Voided sales
* Deleted or cancelled transactions
* Refunds
* Returns
* Stock adjustments
* Cash-register differences
* Supplier-payment changes
* Expense changes
* Permission changes
* Report exports

Each audit event should identify:

* User
* Action
* Date and time
* Affected record
* Previous value
* New value
* Branch
* Device or session information where available

Completed financial transactions should not be permanently deleted. Corrections should happen through reversals, voids, refunds, or adjustment records.

---

# 15. Multi-Branch Support

For the smallest MVP, one business with one branch is sufficient. The data architecture should nevertheless prepare for future multi-branch support.

A subsequent release can provide:

* Branch-specific inventory
* Branch-specific pricing
* Branch-specific staff
* Branch-to-branch stock transfers
* Consolidated owner reporting
* Branch comparison
* Centralized purchasing
* Branch-specific registers
* Branch-level permissions

Building full multi-branch functionality into the first release will materially increase complexity. A branch-ready database with single-branch user flows is the more realistic MVP approach.

---

# 16. Notifications

The MVP should provide in-app notifications for:

* Low stock
* Out-of-stock products
* Products approaching expiry
* Pending purchase approvals
* Stock discrepancies
* Excessive discounts
* Large refunds
* Negative stock
* Register shortages
* Overdue customer credit
* Overdue supplier balances

Email, SMS, messaging, and push notifications can be added later.

---

# 17. Settings

The settings area should include:

## Business settings

* Business details
* Logo
* Currency
* Time zone
* Date format
* Receipt footer
* Tax settings
* Default language

## POS settings

* Negative-stock policy
* Discount limits
* Return window
* Receipt printing
* Default payment method
* Sale-hold duration
* Manager-approval rules

## Inventory settings

* Default reorder level
* Expiry-warning period
* Costing method
* Stock-adjustment approval
* Batch tracking
* Barcode configuration

## User settings

* Profile
* Password
* Login security
* Notification preferences
* Default branch
* Default register

---

# 18. Recommended MVP Navigation

A practical sidebar could contain:

1. Dashboard
2. Point of Sale
3. Sales
4. Products
5. Inventory
6. Purchases
7. Suppliers
8. Customers
9. Expenses
10. Registers and Shifts
11. Reports
12. Staff and Roles
13. Audit Log
14. Settings

The cashier interface should remain significantly simpler:

1. New Sale
2. Held Sales
3. Sales History
4. Returns
5. Open or Close Shift
6. Profile

---

# 19. Essential End-to-End Workflows

## Workflow A: Product setup

1. Manager creates a product.
2. Manager assigns a SKU or barcode.
3. Manager sets cost and selling prices.
4. Manager defines the reorder level.
5. Manager links the preferred supplier.
6. Opening stock is recorded.
7. The product becomes available at the POS.

## Workflow B: Supplier purchase

1. Low-stock alert is generated.
2. Manager creates a purchase order.
3. Authorized user approves it.
4. Supplier delivers goods.
5. Clerk records received quantities.
6. Batch and expiry information is captured where required.
7. Inventory increases.
8. Supplier balance is updated.

## Workflow C: Customer sale

1. Cashier opens a shift.
2. Cashier scans products.
3. System calculates totals.
4. Customer selects a payment method.
5. Cashier confirms payment.
6. System completes the sale.
7. Inventory decreases.
8. Receipt is generated.
9. Reports update immediately.

## Workflow D: Product return

1. Cashier retrieves the original receipt.
2. Cashier selects the returned product.
3. Return reason and condition are recorded.
4. Manager approves when required.
5. Refund or exchange is completed.
6. Inventory is routed to sellable, damaged, or quarantined stock.
7. Audit and sales reports are updated.

## Workflow E: Shift closure

1. Cashier initiates shift closure.
2. Cashier counts the drawer.
3. System compares actual and expected cash.
4. Cashier records an explanation for any difference.
5. Manager reviews substantial discrepancies.
6. The shift is closed.
7. A shift summary is generated.

---

# 20. MVP Scope Prioritization

## Release 1: Operationally mandatory

These features constitute the real MVP:

* Business registration and authentication
* Single-branch setup
* Staff roles and permissions
* Product and category management
* Barcode scanning
* Point of sale
* Cash and digital-payment recording
* Receipt generation
* Basic inventory tracking
* Stock receiving
* Stock adjustments
* Suppliers
* Purchase orders
* Low-stock alerts
* Register opening and closing
* Returns and refunds
* Expense recording
* Core sales and inventory reports
* Audit trail
* Data export
* Responsive interface

This scope has approximately an **85–90% likelihood** of meeting the daily operational needs of a typical SME supermarket, assuming the business does not require advanced accounting, sophisticated promotions, e-commerce, or warehouse management.

## Release 1.1: High-value additions

* Batch and expiry tracking
* Customer profiles
* Customer credit
* Supplier balances
* Stock counts
* Excel product import
* Barcode label printing
* Basic loyalty points
* Multi-terminal synchronization
* More detailed profitability reports

## Release 2: Growth functionality

* Complete multi-branch management
* Branch stock transfers
* Mobile-money payment confirmation
* Card-terminal integrations
* Accounting-software integration
* E-commerce storefront
* Online ordering
* Delivery management
* Advanced promotions
* Purchase forecasting
* Automated replenishment
* Employee attendance
* Payroll integration
* Customer-facing loyalty application
* Offline-first POS
* Electronic tax-invoicing integrations
* Advanced fraud detection

---

# 21. Features That Should Not Inflate the Initial MVP

The following should not become first-release priorities:

* Artificial-intelligence demand forecasting
* Full accounting and general ledger
* Payroll
* Human-resource management
* Complex warehouse routing
* Marketplace functionality
* Supplier portals
* Native mobile applications
* Advanced customer segmentation
* Dynamic pricing
* Full e-commerce and delivery logistics
* Franchise management
* Highly customized loyalty tiers

Adding these prematurely could increase development time by approximately **40–100%**, depending on integration depth and quality requirements.

---

# 22. Non-Functional Requirements

## Performance

The POS should:

* Return barcode results almost instantly
* Complete ordinary sales within a few seconds
* Support concurrent cashiers
* Prevent duplicate submissions
* Handle large product catalogues efficiently
* Use pagination and indexed search

## Reliability

The platform should:

* Use transactional database operations
* Prevent partial sale completion
* Maintain consistent inventory balances
* Preserve completed transactions
* Back up business data
* provide recovery procedures
* Log failed integrations

## Security

The platform should include:

* Secure password hashing
* Encrypted network traffic
* Role-based authorization
* Input validation
* Rate limiting
* Secure session handling
* Protection against common web vulnerabilities
* Sensitive-action approvals
* Audit logging
* Regular backups
* Data isolation between supermarkets

## Usability

The interface should be:

* Touch-friendly
* Keyboard-friendly
* Responsive
* Fast on ordinary business computers
* Clear enough for staff with limited technical experience
* Designed to minimize checkout steps
* Capable of displaying actionable error messages

## Offline considerations

Internet connectivity is a major operational risk for a web-based POS.

There are three implementation levels:

1. **Online-only:** cheapest and fastest to build, but checkout stops during an outage.
2. **Limited resilience:** temporarily preserves an interrupted cart but cannot safely complete new sales offline.
3. **Offline-capable POS:** continues selling locally and synchronizes later.

A true offline-capable POS can add approximately **25–50%** to the technical complexity because it introduces local databases, synchronization conflicts, payment restrictions, duplicate prevention, and recovery logic. It should be treated as a deliberate product decision, not a minor feature.

---

# 23. Recommended Technical Architecture

A practical MVP architecture would include:

## Frontend

* Responsive web application
* Dedicated POS interface
* Administrative dashboard
* Progressive Web App capabilities where beneficial
* Barcode-scanner and receipt-printer compatibility

## Backend

* REST or structured API
* Authentication and authorization
* Product and inventory services
* Sales and payment processing
* Purchase and supplier processing
* Reporting
* Audit logging
* Notification processing

## Database

Core entities should include:

* Businesses
* Branches
* Users
* Roles
* Permissions
* Registers
* Shifts
* Products
* Product categories
* Barcodes
* Suppliers
* Purchase orders
* Purchase-order items
* Goods receipts
* Inventory balances
* Inventory movements
* Stock counts
* Sales
* Sale items
* Payments
* Returns
* Customers
* Expenses
* Notifications
* Audit events

## Infrastructure

* Cloud hosting
* Relational database
* Automated backups
* Object storage for receipts and attachments
* Error monitoring
* Application logs
* Health monitoring
* Staging and production environments

A modular monolith is the appropriate architecture for this MVP. Microservices would introduce operational complexity without providing proportional value at SME scale.

---

# 24. Commercial Model

Possible pricing models include:

## Monthly subscription

Charge based on:

* Number of branches
* Number of registers
* Number of active staff
* Feature tier

## Recommended tiers

### Starter

* One branch
* One or two registers
* Limited users
* POS
* Products
* Inventory
* Basic purchasing
* Basic reports

### Business

* Additional registers
* More users
* Customer credit
* Expiry tracking
* Advanced reports
* Approval workflows

### Multi-Branch

* Multiple branches
* Stock transfers
* Consolidated reporting
* Centralized product and purchasing controls
* Priority support

A subscription is generally more predictable and easier for supermarket owners to understand than charging per transaction. Payment-processing charges can remain separate when the platform later processes or verifies payments.

---

# 25. Realistic Development Projection

For an experienced small team, a production-conscious MVP would typically require:

* Product definition and UX design: 3–5 weeks
* Core platform development: 12–18 weeks
* Integration and hardware testing: 3–5 weeks
* Pilot implementation: 3–4 weeks
* Stabilization after pilot feedback: 3–6 weeks

A credible total is approximately **5–8 months** for a stable MVP.

A narrower online-only version can be demonstrated in **10–14 weeks**, but it should be considered a pilot rather than a mature operational product.

For one full-time developer, a reliable production MVP is more realistically **8–14 months**, depending on prior reusable infrastructure, hardware integrations, offline requirements, and scope discipline.

---

# 26. Recommended Final MVP Definition

The strongest first version would be:

> A responsive, single-business, single-branch supermarket operations platform that provides barcode-based point-of-sale transactions, product management, real-time inventory movement, supplier purchasing, stock receiving, returns, expense recording, cashier shift reconciliation, role-based staff access, audit trails, and essential sales and inventory reporting.

That definition is focused enough to be deliverable but substantial enough to replace notebooks, spreadsheets, and disconnected cash-register processes. The highest-risk areas are inventory accuracy, cashier fraud controls, returns, payment reconciliation, transaction immutability, receipt-printer compatibility, and loss of connectivity. Those areas deserve priority over loyalty, e-commerce, artificial intelligence, and advanced analytics.
