# MVP Restaurant Operations Web App for SME Restaurants

A restaurant operations web app is a centralized platform that helps a restaurant manage the daily flow of orders, tables, kitchen preparation, payments, inventory, staff activity, customers, expenses, and business reporting.

For an SME restaurant, the product should replace disconnected notebooks, spreadsheets, WhatsApp messages, printed order tickets, and standalone cash registers with one straightforward operational system.

The MVP should concentrate on the restaurant’s core transaction:

> Receive an order → prepare it → serve or dispatch it → collect payment → update stock → record the sale.

---

## 1. Product Definition

The platform is a responsive web application used by restaurant owners, managers, cashiers, waiters, kitchen staff, and other authorized employees.

It should support the most common restaurant order types:

* Dine-in
* Takeaway
* Delivery
* Counter or quick-service orders
* Telephone and WhatsApp orders entered manually by staff

The platform should provide one reliable record of:

* What customers ordered
* Where each order is in the preparation process
* What has been paid
* What stock was consumed
* Who performed each operation
* How the restaurant is performing

For the MVP, it should be a business-to-business SaaS platform serving multiple independent restaurants. Every restaurant operates in an isolated account or tenant.

---

## 2. Primary Business Problems

SME restaurants commonly experience:

* Lost, duplicated, or illegible handwritten orders
* Delays between waiters and the kitchen
* Incorrect meals being prepared
* Untracked order cancellations
* Staff giving unauthorized discounts
* Cash and sales discrepancies
* Poor visibility into daily revenue
* Ingredients running out unexpectedly
* Stock theft and unexplained wastage
* Inconsistent menu prices
* Difficulty calculating food costs
* No consolidated customer history
* Unreliable end-of-day reporting
* Owners needing to be physically present to understand operations
* Multiple branches operating without centralized oversight

The platform should solve these problems through structured workflows, role-based permissions, real-time order statuses, stock records, payment reconciliation, and audit trails.

---

## 3. Target Users

| User                     | Primary responsibilities                                               |
| ------------------------ | ---------------------------------------------------------------------- |
| Restaurant owner         | Business performance, configuration, finances, users and oversight     |
| Restaurant manager       | Daily supervision, approvals, inventory and reporting                  |
| Cashier                  | Order entry, billing, payment collection and receipt issuance          |
| Waiter or server         | Table assignment, order capture and service monitoring                 |
| Kitchen staff            | View orders, prepare items and update preparation statuses             |
| Inventory officer        | Receive stock, record usage, monitor quantities and perform counts     |
| Accountant or bookkeeper | Review sales, payments, expenses, taxes and exports                    |
| System administrator     | Manage restaurant accounts, subscriptions, support and platform health |

A small restaurant may have one employee performing several roles. The system must therefore allow one user to hold multiple permissions without creating duplicate accounts.

---

# 4. Recommended MVP Scope

## 4.1 Restaurant Account and Onboarding

The restaurant owner creates a business account and configures:

* Restaurant name
* Business registration details
* Phone number and email
* Physical location
* Operating hours
* Currency
* Tax settings
* Service charge settings
* Logo
* Receipt details
* Order numbering format
* Payment methods
* Branch information
* Default printer settings, where supported

The onboarding flow should guide the owner through:

1. Creating the restaurant account
2. Creating the first branch
3. Adding menu categories
4. Adding menu items
5. Adding tables
6. Inviting staff
7. Configuring payment methods
8. Placing a test order
9. Opening the restaurant for live operations

---

## 4.2 User and Role Management

The owner or manager should be able to:

* Invite staff
* Create staff profiles
* Assign roles
* Assign staff to branches
* Activate or deactivate accounts
* Reset access
* Control permissions
* Review basic user activity

Core permissions should cover:

* Create orders
* Edit open orders
* Cancel orders
* Apply discounts
* Accept payments
* Process refunds
* Manage menu items
* View inventory
* Adjust stock
* View reports
* Manage users
* Configure restaurant settings

Sensitive operations such as voids, refunds, stock adjustments and large discounts should require manager authorization.

---

## 4.3 Menu Management

The restaurant needs a digital menu management module containing:

### Menu categories

Examples:

* Breakfast
* Main meals
* Snacks
* Drinks
* Desserts
* Specials

### Menu items

Each item should contain:

* Item name
* Description
* Category
* Selling price
* Tax treatment
* Product image
* Preparation station
* Availability status
* Estimated preparation time
* SKU or internal code
* Variants
* Add-ons
* Kitchen notes
* Inventory recipe association

### Variants

Examples:

* Small, medium or large
* Single or double
* Regular or family size

### Add-ons and modifiers

Examples:

* Extra cheese
* No onions
* Add avocado
* Mild, medium or hot
* Side salad instead of fries

Staff should be able to mark an item as unavailable immediately. This prevents cashiers and waiters from continuing to sell an item that the kitchen cannot prepare.

---

## 4.4 Table and Floor Management

For dine-in restaurants, the MVP should support:

* Table creation
* Table names or numbers
* Seating capacity
* Table status
* Assigned waiter
* Active order
* Table transfer
* Table combination
* Bill splitting

Recommended table statuses:

* Available
* Occupied
* Order placed
* Preparing
* Ready
* Awaiting payment
* Requires cleaning

A graphical floor-plan editor is useful but not essential for the first release. A grid or list of tables is sufficient for an MVP and significantly reduces implementation complexity.

---

## 4.5 Point of Sale and Order Creation

The point-of-sale interface is the operational center of the platform.

Staff should be able to:

1. Select an order type.
2. Select a table or enter customer information.
3. Browse or search the menu.
4. Add menu items.
5. Select variants and modifiers.
6. Change quantities.
7. Add preparation instructions.
8. Review the order.
9. Submit it to the kitchen.
10. Add more items later.
11. Generate the bill.
12. Accept payment.
13. Issue a receipt.

Each order should contain:

* Unique order number
* Branch
* Order type
* Table
* Customer
* Assigned staff member
* Ordered items
* Quantities
* Prices
* Discounts
* Taxes
* Service charge
* Preparation notes
* Payment status
* Fulfilment status
* Creation and completion timestamps

Recommended order statuses:

* Draft
* Confirmed
* Sent to kitchen
* In preparation
* Ready
* Served or dispatched
* Completed
* Cancelled

The system must distinguish between an order’s preparation status and payment status. A meal can be served before it is paid, or paid before it is prepared.

---

## 4.6 Kitchen Display System

The kitchen display should replace or complement printed kitchen tickets.

Kitchen staff should see:

* Order number
* Order type
* Table number
* Ordered items
* Quantities
* Modifiers
* Special instructions
* Order time
* Waiting time
* Assigned preparation station
* Priority

Kitchen workflow:

```mermaid
flowchart TD
    A["New order"] --> B["Accepted"]
    B --> C["In preparation"]
    C --> D["Ready"]
    D --> E["Served or dispatched"]
```

Orders should be sorted by time, with delayed orders visually highlighted.

For restaurants with multiple preparation areas, items may be routed to:

* Main kitchen
* Grill
* Bar
* Coffee station
* Dessert station

The MVP can begin with one general kitchen queue and add station routing when pilot restaurants demonstrate a genuine need.

---

## 4.7 Billing and Payments

The system should calculate:

* Item subtotal
* Discounts
* Tax
* Service charge
* Delivery charge
* Rounding adjustment
* Final amount
* Amount paid
* Outstanding balance
* Change due

Recommended payment methods:

* Cash
* Card
* Mobile money
* Bank transfer
* Voucher
* Complimentary order
* Other configurable payment methods

The MVP should support:

* Full payment
* Multiple payment methods on one bill
* Split bills
* Payment confirmation
* Receipt generation
* Receipt reprinting
* Payment history
* Manager-authorized refunds
* Manager-authorized voids

Payment states should include:

* Unpaid
* Partially paid
* Paid
* Refunded
* Partially refunded
* Failed

Direct integration with payment providers can follow after the core POS workflow is stable. Manual recording of verified payments is sufficient for an initial pilot, but automated verification becomes important once transaction volume increases.

---

## 4.8 Receipts and Invoices

The platform should produce a receipt containing:

* Restaurant identity
* Branch
* Receipt number
* Order number
* Date and time
* Cashier
* Itemized purchases
* Taxes
* Discounts
* Service charge
* Total
* Payment method
* Amount paid
* Change
* Customer details, where provided

Receipts should be:

* Printable
* Downloadable as PDF
* Shareable by email
* Shareable through a generated link
* Reissuable without creating a duplicate transaction

Invoice functionality should support business or corporate customers that require formal billing and deferred payment.

---

## 4.9 Basic Inventory Management

Inventory is valuable, but it is also one of the most complex parts of restaurant software. The MVP should implement a controlled basic version.

### Inventory items

Examples:

* Rice
* Cooking oil
* Chicken
* Flour
* Soft drinks
* Packaging
* Cleaning supplies

Each stock item should contain:

* Name
* Category
* Unit of measurement
* Current quantity
* Minimum quantity
* Purchase cost
* Preferred supplier
* Storage location
* Expiry date, where relevant

### Stock movements

The system should record:

* Opening stock
* Stock received
* Stock consumed
* Stock adjustment
* Wastage
* Returned stock
* Transfer between locations
* Closing stock

### Recipe-based deduction

A menu item may be linked to a recipe.

Example:

| Menu item         | Ingredient  | Quantity consumed |
| ----------------- | ----------- | ----------------: |
| Chicken and chips | Chicken     |           0.25 kg |
| Chicken and chips | Potatoes    |           0.40 kg |
| Chicken and chips | Cooking oil |       0.05 litres |

When the item is completed or sold, the associated quantities are deducted.

Recipe-level inventory increases MVP development effort substantially. A practical first release should support direct product stock for packaged items and basic ingredient adjustments. Full recipe costing should be implemented after real menu and kitchen data have been collected.

---

## 4.10 Procurement and Suppliers

A lightweight procurement module should allow staff to:

* Create supplier records
* Record stock purchases
* Receive inventory
* Capture supplier invoice numbers
* Record purchase costs
* Track payment status
* Review purchase history

A complete purchase-order approval system is more appropriate for a later release.

---

## 4.11 Expense Management

Sales alone do not reveal restaurant profitability. The platform should allow managers to record operational expenses such as:

* Rent
* Electricity
* Water
* Gas
* Internet
* Transport
* Repairs
* Packaging
* Cleaning supplies
* Staff meals
* Petty cash
* Marketing

Each expense should contain:

* Category
* Amount
* Date
* Branch
* Supplier or payee
* Payment method
* Reference
* Description
* Receipt attachment
* Staff member who recorded it

This provides an operating view of revenue minus recorded expenses. It should not be presented as formal accounting profit until payroll, depreciation, taxes, accruals and liabilities are included.

---

## 4.12 Customer Management

Customer profiles should be optional for walk-in transactions.

When captured, a customer record may include:

* Name
* Phone number
* Email address
* Delivery address
* Order history
* Total spend
* Last visit
* Preferences
* Internal notes

The MVP should prioritize service history over complex loyalty features.

A loyalty points programme, marketing automation, customer segmentation and promotional campaigns belong in later releases.

---

## 4.13 Dashboard and Reporting

### Owner dashboard

Recommended metrics:

* Gross sales
* Net sales
* Number of orders
* Average order value
* Dine-in, takeaway and delivery sales
* Payment-method breakdown
* Discounts issued
* Cancelled orders
* Refunds
* Top-selling products
* Low-stock items
* Recorded expenses
* Sales by hour
* Sales by employee

### Core reports

The MVP should include:

* Daily sales report
* Sales by menu item
* Sales by category
* Sales by order type
* Sales by payment method
* Sales by staff member
* Discount report
* Cancellation and void report
* Refund report
* Expense report
* Stock movement report
* Low-stock report
* End-of-day report

Reports should be filterable by:

* Date range
* Branch
* Order type
* Payment method
* Staff member
* Menu category

Exports should support CSV initially. PDF exports can be added where formal presentation is necessary.

---

## 4.14 Shift and Cash Management

A cashier shift should follow this process:

1. Cashier opens a shift.
2. Opening cash float is recorded.
3. Sales are processed.
4. Cash movements are recorded.
5. Cashier closes the shift.
6. Expected cash is calculated.
7. Actual cash is entered.
8. Variance is recorded.
9. Manager reviews the shift.

Key values:

* Opening float
* Cash sales
* Cash refunds
* Cash expenses
* Cash removed
* Expected closing cash
* Actual closing cash
* Surplus or shortage

This module is essential for controlling revenue leakage in cash-heavy SME restaurants.

---

## 4.15 Audit Trail

The audit trail should record sensitive actions, including:

* Price changes
* Order modifications
* Item removals
* Discounts
* Cancellations
* Voids
* Refunds
* Payment changes
* Stock adjustments
* Shift closures
* Permission changes
* User deactivations

Every audit event should identify:

* User
* Action
* Date and time
* Affected record
* Previous value
* New value
* Reason, where required

Audit records should be immutable to ordinary restaurant users.

---

# 5. End-to-End Operational Workflows

## Dine-in order

1. Waiter selects an available table.
2. Waiter adds menu items and modifiers.
3. Order is confirmed.
4. Kitchen receives the order.
5. Kitchen accepts and prepares it.
6. Kitchen marks the order as ready.
7. Waiter receives a notification.
8. Food is served.
9. Additional items can be added to the same table.
10. Cashier generates the final bill.
11. Customer pays.
12. Receipt is issued.
13. Table is marked for cleaning.
14. Table becomes available.

## Takeaway order

1. Cashier selects takeaway.
2. Customer name or phone number is optionally captured.
3. Items are added.
4. Payment is collected before or after preparation.
5. Kitchen prepares the order.
6. Order is packaged.
7. Staff marks it ready.
8. Customer collects it.
9. Order is completed.

## Delivery order

1. Staff creates a delivery order.
2. Customer and address are captured.
3. Delivery fee is added.
4. Kitchen prepares and packages the order.
5. A rider is recorded or assigned.
6. Order is dispatched.
7. Payment or cash-on-delivery status is recorded.
8. Delivery is confirmed.
9. Order is completed.

Rider fleet management, live maps and route optimization should remain outside the initial MVP.

---

# 6. Administrative SaaS Portal

Because this is a multi-restaurant product, the platform operator needs a separate administration portal.

The portal should support:

* Restaurant account listing
* Restaurant account status
* Branch counts
* Subscription plan
* Trial dates
* Billing status
* User counts
* Support records
* Account suspension and reactivation
* Feature flags
* Platform-wide transaction metrics
* Error monitoring
* Audit logs
* Impersonation or support access with strict authorization and logging

The administrator should never modify restaurant transactions silently. Every support action must be attributable and auditable.

---

# 7. Recommended MVP Boundaries

## Include in the first operational MVP

* Restaurant onboarding
* Branch configuration
* User and role management
* Menu management
* Table management
* Dine-in and takeaway orders
* Basic delivery order capture
* POS
* Kitchen display
* Bills and receipts
* Cash, card and mobile-money payment recording
* Shift and cash reconciliation
* Basic inventory
* Basic expenses
* Operational dashboard
* Core reports
* Audit trail
* Multi-tenant SaaS administration

## Defer from the first MVP

* Marketplace for discovering restaurants
* Customer mobile application
* Online ordering website builder
* Advanced delivery fleet management
* Live rider tracking
* Payroll
* Full accounting
* Advanced purchase-order approvals
* Supplier marketplace
* Automated marketing campaigns
* Complex loyalty programme
* AI sales forecasting
* AI menu recommendations
* Reservation marketplace
* Advanced graphical floor-plan designer
* Franchise royalty management
* Multi-country tax engine
* Deep integrations with numerous external platforms

These deferred features would dilute the MVP and delay validation of the core restaurant workflow.

---

# 8. Recommended Navigation

## Restaurant application

* Dashboard
* Orders

  * New Order
  * Active Orders
  * Order History
* Kitchen
* Tables
* Menu

  * Categories
  * Menu Items
  * Modifiers
* Payments

  * Transactions
  * Refunds
  * Cashier Shifts
* Inventory

  * Stock Items
  * Stock Movements
  * Stock Counts
  * Suppliers
* Expenses
* Customers
* Reports
* Staff
* Settings

  * Restaurant Profile
  * Branches
  * Taxes and Charges
  * Payment Methods
  * Receipts
  * Roles and Permissions
  * Audit Log

## Platform administration

* Overview
* Restaurants
* Subscriptions
* Transactions
* Support
* Feature Management
* Audit Logs
* Platform Settings

---

# 9. Essential Non-Functional Requirements

## Mobile and device support

The application should work on:

* Desktop computers
* Laptops
* Tablets
* Android phones
* Touchscreen POS devices

A responsive web application or progressive web app is suitable for the MVP.

## Performance

Recommended targets:

* Common screens loading within 2 seconds on normal connections
* POS interactions responding within 300–500 milliseconds
* Kitchen order updates appearing within 2 seconds
* Order submission protected against duplicate requests
* Dashboard calculations processed without blocking sales operations

## Reliability

The platform should provide:

* Automated backups
* Transaction integrity
* Duplicate-payment protection
* Idempotent order submission
* Error logging
* Health monitoring
* Recovery procedures
* Graceful handling of interrupted connections

Limited offline support is highly valuable in markets with inconsistent internet connectivity, but reliable offline synchronization is technically difficult. The first version can cache the active interface and queue a restricted set of actions, followed by stronger offline functionality after field testing.

## Security

Minimum controls:

* Encrypted HTTPS communication
* Secure password hashing or passwordless authentication
* Role-based access control
* Tenant data isolation
* Session expiration
* Rate limiting
* Audit logs
* Database backups
* Restricted support access
* Protection against common web attacks
* No storage of raw card details
* Staff account deactivation
* Optional two-factor authentication for owners and administrators

## Data ownership

Restaurant agreements should state that:

* Each restaurant retains ownership of its operational data.
* The platform processes and stores that data to provide the service.
* Data export is available.
* Retention and deletion rules are defined.
* Aggregated analytics are anonymized before platform-level use.

---

# 10. Suggested Technical Architecture

A practical SaaS architecture would contain:

| Layer               | Responsibility                                                    |
| ------------------- | ----------------------------------------------------------------- |
| Responsive frontend | POS, kitchen, management and reporting interfaces                 |
| Application API     | Business rules, authentication and workflow processing            |
| Relational database | Restaurants, orders, payments, users, menu and inventory          |
| Real-time service   | Kitchen updates, order statuses and notifications                 |
| Background workers  | Receipts, emails, exports and stock processing                    |
| Object storage      | Logos, menu images, receipts and expense attachments              |
| Cache               | Sessions, menus, dashboards and frequently accessed configuration |
| Monitoring          | Errors, uptime, application performance and audit alerts          |

Recommended core entities include:

* Tenant
* Restaurant
* Branch
* User
* Role
* Permission
* Table
* Menu
* Category
* MenuItem
* Modifier
* Order
* OrderItem
* KitchenTicket
* Payment
* Refund
* Receipt
* Shift
* CashMovement
* InventoryItem
* Recipe
* StockMovement
* Supplier
* Purchase
* Expense
* Customer
* AuditEvent
* Subscription

A modular monolith is the strongest architecture for the MVP. Microservices would introduce unnecessary deployment, debugging and data-consistency overhead at this stage.

---

# 11. Realistic Development Phases

Assuming a competent small product team with one product owner, two full-stack developers, one designer and part-time quality assurance:

| Phase                                |  Duration | Main result                                  |
| ------------------------------------ | --------: | -------------------------------------------- |
| Discovery and workflow validation    | 2–3 weeks | Validated processes and product requirements |
| UX/UI and technical design           | 2–3 weeks | Tested prototypes and architecture           |
| Core POS and menu development        | 4–6 weeks | Order creation and menu operations           |
| Kitchen, payments and receipts       | 3–5 weeks | Full order-to-payment workflow               |
| Shifts, reporting and audit controls | 3–4 weeks | Operational management capability            |
| Basic inventory and expenses         | 3–5 weeks | Cost and stock visibility                    |
| Testing and pilot preparation        | 3–4 weeks | Stable pilot release                         |
| Restaurant pilot                     | 4–8 weeks | Real-world validation and corrections        |

A credible pilot-ready MVP requires approximately **4–6 months**.

A solo developer working full-time would more realistically require **7–11 months**, depending on design quality, payment integrations, offline support, inventory complexity and production-hardening requirements.

A claim that the complete scope can be delivered reliably in four to eight weeks has a roughly **10–20% likelihood** of producing a genuinely usable restaurant system. It is more likely to produce a demonstration or prototype.

---

# 12. Approximate MVP Delivery Risk

| Area                            | Likelihood of causing delays | Reason                                                          |
| ------------------------------- | ---------------------------: | --------------------------------------------------------------- |
| Inventory and recipe deductions |                          75% | Units, portions, wastage and substitutions vary significantly   |
| Offline synchronization         |                          70% | Conflicts and duplicate transactions require careful handling   |
| Payment integrations            |                          60% | Provider approvals, callbacks and reconciliation add complexity |
| Receipt and printer support     |                          55% | Hardware and browser behavior vary                              |
| Restaurant workflow changes     |                          50% | Real operations differ from the initial stakeholder description |
| Kitchen adoption                |                          40% | Staff require an extremely fast and simple interface            |
| Basic POS and menu management   |                          20% | Well-understood application patterns                            |

The strongest risk-reduction strategy is piloting with three to five restaurants representing different formats:

* One table-service restaurant
* One quick-service restaurant
* One takeaway or delivery-focused restaurant
* Optionally, one bar and restaurant
* Optionally, one multi-branch operator

---

# 13. Product Success Metrics

The MVP should be evaluated using operational outcomes rather than registration numbers alone.

Recommended metrics:

* Percentage of orders processed entirely through the platform
* Average order-entry time
* Average kitchen preparation time
* Order-error rate
* Percentage of completed orders successfully reconciled
* Cash variance per shift
* Number of unauthorized voids or discounts
* Stock variance
* Daily active restaurant accounts
* Active staff per restaurant
* Orders per restaurant per day
* Restaurant retention after 30, 60 and 90 days
* Support requests per 100 orders
* System uptime
* Failed payment or receipt rate

Practical pilot targets:

| Metric                              |            Initial target |
| ----------------------------------- | ------------------------: |
| Orders processed digitally          |              At least 90% |
| Payment reconciliation accuracy     |              At least 98% |
| Kitchen status adoption             |              At least 85% |
| Unexplained cash variance reduction |              At least 50% |
| Monthly restaurant retention        | At least 90% during pilot |
| Critical transaction failure rate   |                Below 0.5% |
| System availability                 |            At least 99.5% |

---

# 14. Commercial Model

Suitable pricing models include:

## Subscription per branch

A fixed monthly amount per restaurant branch.

Advantages:

* Predictable revenue
* Easy for restaurants to understand
* Simple billing

## Subscription plus usage

A base monthly fee plus a charge based on orders or transaction volume.

Advantages:

* Lower entry cost
* Revenue grows with restaurant activity

Disadvantages:

* Restaurants can perceive the platform as taxing every sale
* Billing becomes less predictable

## Tiered subscription

Example structure:

| Plan         | Suitable customer             | Scope                                                             |
| ------------ | ----------------------------- | ----------------------------------------------------------------- |
| Starter      | Single small restaurant       | POS, menu, kitchen and basic reports                              |
| Growth       | Busy or multi-user restaurant | Inventory, expenses, advanced reports and integrations            |
| Multi-branch | Restaurant group              | Central management, branch comparisons and consolidated reporting |

For SMEs, a fixed monthly branch subscription has approximately a **70% likelihood** of being easier to sell and retain than a percentage-of-sales fee. Transaction fees remain appropriate when the platform directly processes or guarantees payments.

---

# 15. Recommended Final MVP Definition

The most commercially defensible MVP is:

> A multi-tenant, mobile-responsive restaurant operations platform that enables SME restaurants to manage menus, tables, dine-in and takeaway orders, kitchen preparation, billing, payments, cashier shifts, basic inventory, expenses, staff permissions and daily reporting from one system.

Its primary promise should be:

> Every order, payment and operational action is captured from the moment a customer orders until the restaurant closes and reconciles the day.

The product should not initially attempt to become a food-delivery marketplace, accounting suite, payroll system, customer super-app and restaurant ERP simultaneously. The first milestone is dependable daily operation. Once restaurants trust the platform with every order and every payment, inventory automation, integrations, customer engagement, advanced analytics and multi-branch intelligence become viable expansions.
