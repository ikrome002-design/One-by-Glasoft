# ONE BY GLASOFT DATA POLICY — SUPER ADMINISTRATOR

| Document field | Value |
|---|---|
| Target role/context | Super Administrator |
| Mode/context | Platform-wide / Glasoft-controlled |
| Effective date | [[VERIFY BEFORE PUBLICATION: EFFECTIVE DATE]] |
| Last updated | [[VERIFY BEFORE PUBLICATION: LAST UPDATED DATE]] |

## 1. Purpose and legal character

This Data Policy governs operational data stewardship for Super Administrator in Platform-wide / Glasoft-controlled within One by Glasoft, which is owned and operated by Glasoft Limited. It states who may view, create, edit, approve, validate, correct, export, retain, and rely on data. It is not the personal-data transparency notice and does not expand permissions.

## 2. Scope and target role

The role is scoped to entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. Its governing focus is: Exceptional platform-wide authority must be reason-bound and logged; emphasize platform configuration, support, security and immutable privileged audit.

## 3. Definitions

“Draft” means changeable only within permission before a finalization event. “Finalized” means a governed state requiring a linked corrective record. “Evidence” includes status, audit, approval, payment, stock, QC, document, photo, and support-access records. “Export” means data leaving the interactive platform through an authorized file or document.

## 4. Data-governance architecture

Every merchant-owned record carries an immutable tenant key, and every branch operation carries merchant and branch identifiers. Authorization is checked at service and query level. Role combinations may add compatible permissions, but they do not remove record, purpose, approval, or active-context controls.

## 5. Tenant and branch attribution

Every action by Super Administrator must carry the correct Merchant and active branch when the record is branch-operated. A URL, copied identifier, saved view, export, or prior assignment does not grant cross-tenant or cross-branch authority.

## 6. Glasoft, Merchant, and end-user data roles

Glasoft owns the platform technology and governs platform security, support, billing, and privileged operations. The Merchant governs its operational records and staff authority subject to rights held by others. End-users may see only verified linked and released records and cannot rewrite merchant financial truth.

## 7. Data ownership and licence boundaries

Hosting does not transfer Merchant operational ownership to Glasoft. The Merchant and users grant only the processing rights needed to provide, secure, support, document, back up, and lawfully govern the service. Third-party and personal rights remain effective.

## 8. Target-role stewardship

Super Administrator must keep Merchant lifecycle, platform billing, plans/usage, security events, support access, integrations and privileged audit. accurate, current for its operational purpose, branch-attributed, and traceable. The role receives work from Glasoft governance, security monitoring, billing operations, and support and hands it to merchant administrators, platform operations, and immutable audit. It must not create a parallel unofficial truth.

## 9. Data classification

Data should be classified as public; internal operational; confidential merchant/customer/staff; restricted financial, tax, payment-reference, identity, security, or allegation data; and privileged platform/support data. The highest applicable class controls access, export, support, and disposal.

## 10. Platform and identity data

Platform and identity data can include User, StaffProfile, EmailIdentity, Invitation, Role, Permission, RoleAssignment, BranchAssignment, OTPChallenge metadata, Session, DeviceRisk, and AccessReview. Super Administrator contexts can additionally involve Merchant, Plan, Subscription, Entitlement, UsageSnapshot, PlatformInvoice, and FeatureFlag.

## 11. Merchant and branch data

Merchant identity, legal and tax details, branch identity, one primary mode, address, hours, catalogues, settings, document sequences, local records, subscription context, and policies remain separated by tenant and branch. A mode change after transactions requires controlled migration and audit.

## 12. Staff and access data

Privileged Glasoft-controlled provisioning only; mandatory MFA, short sessions and device/risk checks. Staff access records include verified email, invitation, role, branch assignment, account state, locks, sessions, and access review. Deactivation revokes new access but never removes the actor from historical records. The MVP does not include payroll, leave, or attendance.

## 13. Customer and end-user data

MerchantCustomer and EndUser identities are separate but may be linked through verified claims. No name-only match, licence plate alone, or reused phone number may expose history. One Merchant cannot see an end-user’s relationships with another. Duplicate detection does not permit an automatic destructive merge.

## 14. Role-specific operational data

The principal domain is Merchant lifecycle, platform billing, plans/usage, security events, support access, integrations and privileged audit. Normal workflow: Enter through Glasoft-controlled privileged access and complete MFA and risk checks → Review merchant lifecycle, platform health, billing, security, or integration exceptions → Open support access only for an approved reason and bounded period → Take the permitted platform action without rewriting merchant operational truth → Leave an immutable privileged audit trail and close the access grant. Each state change must identify the record, actor, role, Merchant, branch, time, prior state, new state, and reason or evidence where configured.

## 15. Catalogue, inventory, and procurement data

Where relevant, CatalogueItem, SKU, Barcode, Price, TaxClass, Supplier, PurchaseOrder, GoodsReceipt, StockMovement, Batch, StockCount, and SupplierReturn data preserve product, unit, quantity, cost or price permission, source document, branch, and actor. Stock never changes by direct on-hand overwrite.

## 16. Financial, billing, and payment data

Invoice lines preserve issue-time description, price, discount, tax class, rate, and currency snapshot. External payment evidence preserves method, amount, paid and recorded time, reference where applicable, recorder, validator, allocation, reconciliation, rejection or correction linkage, and audit. Merchant operational billing remains separate from Glasoft commercial billing.

## 17. Tax and eTIMS data

Tax data is jurisdictional, effective-dated, and permission-controlled. It can include Merchant KRA PIN and VAT status where applicable, branch tax point, tax class, rate source, WHT attributes, and official eTIMS identifiers or status. An internal or pro forma document must not masquerade as an official eTIMS invoice. Current official information: https://www.kra.go.ke/online-services/etims.

## 18. Documents, media, and attachments

Documents and media carry Merchant, branch, related record, stage, creator or uploader, issue or capture time, state, revision or correction history, access control, and integrity metadata. Reprinting does not create a new transaction. Earlier condition, approval, or QC evidence is not silently replaced by a later upload.

## 19. Notifications and communications

Notification data identifies recipient, channel, approved template/version, related record, attempt, delivery state where available, failure, and user action. MVP channels are in-app, transactional email, shareable/downloadable links, and copyable WhatsApp text. Direct WhatsApp API, SMS, and push are not current MVP channels.

## 20. Audit and evidence data

Sensitive actions retain actor, role, merchant, active branch, time, session/device context, record, change, reason, and correlation context where applicable. Audit evidence is append-only and cannot be modified by Merchant Audit, a manager, a role-holder, or support. A review note remains separate from the underlying evidence.

## 21. Support and administrative-access data

Support or privileged access requires authorization, a specific reason, bounded scope and duration, identity, session, actions, and closure. It must be logged and may not be used for curiosity or silent Merchant-record alteration. Support does not inherit unrestricted transaction authority.

## 22. Security, session, and device data

Authentication governance covers verified email, OTP challenge metadata without raw OTP, active account/role/branch state, session issue and expiry, device context, login success or failure, locks, revocation, privileged MFA or step-up, signed document access, and suspicious events.

## 23. System-generated and diagnostic data

Correlation IDs, domain events, integration attempts, idempotency keys, queue state, delivery state, error and performance logs, storage usage, and security signals support reliability and evidence. Logs must exclude raw OTP values and unnecessary personal content.

## 24. Data-entry quality and accuracy

The user must verify identifiers, branch, state, quantities, values, references, dates, and evidence before submission. Duplicate checks help but do not replace human verification. No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity.

## 25. Required fields and minimum collection

A workflow may require only the fields necessary to identify, authorize, perform, bill, evidence, release, or audit the task. Optional free-text fields are not permission to collect unrelated identity, health, financial, allegation, or secret data.

## 26. Role, permission, and branch access controls

Denial is the default. Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. Field, record, action, Merchant, and branch checks apply server-side. Multi-role union is limited to compatible active assignments and preserves the role/context used for each sensitive action.

## 27. Sensitive-field masking and restriction

Restricted cost, profit, tax, identity, payment-reference, address, staff, allegation, security, and platform-billing details are shown only where the role and purpose require them. Role boundary: No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity.

## 28. High-risk approval and separation of duties

Payment validation, refund, reversal, tax change, price override, stock variance, privileged role assignment, full export, tenant closure, mode migration, QC exception, and similar actions require the configured authority, reason, evidence, and sometimes dual control or step-up. A creator should not approve the same high-risk event where policy forbids it.

## 29. Finalization and locking

Status and audit history are append-oriented where specified. Finalized financial events, validated payments, customer approvals, submitted order versions, stock movements, QC outcomes, exports, and privileged actions are not silently rewritten. A correction links the original and adjusting record.

## 30. Correction governance

Use the record-appropriate revised version, rejection, reversal, refund, credit or debit note, void, replacement, write-off, adjustment, return, rework, reassignment, or linked explanatory note. The correction records authority, reason, before/after impact, and reference to the original.

## 31. Inventory-movement integrity

Opening, receipt, sale or use, return, issue, wastage, expiry, damage, quarantine, count adjustment, internal consumption, and transfer are distinct movement reasons. Blind count differences require reason and approval; posting creates movements rather than rewriting history.

## 32. External payment-evidence governance

One by Glasoft records evidence of money paid outside the platform. It does not initiate STK Push, capture raw card data, or hold, route, or settle customer funds. References are normalized and checked for duplicates; cash is reconciled through register and shift data rather than a fake electronic reference.

## 33. Receipt issuance

A numbered receipt follows the configured validation control and links to Merchant, branch, bill or invoice, payment allocation, customer where identified, recorder, validator, issue time, and correction history. A reprint does not create another payment or transaction.

## 34. Platform commercial-billing data

Where permitted, Plan, Subscription, UsageSnapshot, PlatformInvoice, PlatformPayment, credit, dispute, and balance data show the plan version, billing period, inputs, adjustments, tax, total, payment, due date, and state. Issued platform invoices are corrected through later adjustments, not silent rewrite.

## 35. Reports, analytics, and estimates

Reports inherit the same permissions, tenant scope, branch filters, and field restrictions as source records. Operational profit or margin is labelled estimated because payroll, depreciation, accruals, tax liabilities, and full general-ledger entries are outside the MVP.

## 36. Search, filters, and saved views

Search and filters may use authorized identifiers, date, branch, state, responsible employee, and record type. A private or shared saved view stores criteria, not new permission. Results and exports are reauthorized when used.

## 37. Exports, downloads, and signed URLs

Large or sensitive exports may run in the background, expire, use signed access, and record requester, parameters, row count or size, time, and download event. A watermark may be applied. The exported file must contain only the role’s authorized scope.

## 38. Responsibility after export

After download, the file may be outside platform access controls. The user and Merchant must secure it, restrict recipients, avoid personal email or storage, retain it only as authorized, and report loss or misdirection. Export permission does not permit a new unrelated purpose.

## 39. Sharing within Merchant roles

Data may move from Glasoft governance, security monitoring, billing operations, and support to Super Administrator and then to merchant administrators, platform operations, and immutable audit only as the workflow and permission require. A recipient must not use a role’s broader view to disclose restricted information to a narrower role.

## 40. End-user linking and released records

An end-user sees only verified linked and Merchant-released records. Link disputes are frozen. Unlinking removes portal access but does not erase the Merchant’s lawful operational record. The end-user cannot edit payment, tax, stock, or staff truth.

## 41. Third-party services and integrations

Integrations use versioned, authenticated, and idempotent contracts, retry and failure records, and authorization. No integration may bypass validation or tenant scope. External provider data handling must be assessed and documented before activation.

## 42. Subprocessors and vendors

Vendors receive only necessary data and access under approved contracts, security review, confidentiality, incident, deletion or return, and audit provisions appropriate to risk. No unverified provider, country, or certification is named in this policy.

## 43. Cross-border handling

Cross-border storage, access, backup, or support requires legal and security assessment, documented safeguards, vendor governance, and accurate privacy transparency. No location promise is made without verified hosting and transfer facts.

## 44. Retention framework

Records are retained by approved record class and legitimate business, financial, tax, audit, security, dispute, contractual, and legal purpose. No universal duration is stated because no approved retention schedule was supplied. Expired purpose triggers authorized archival, anonymization, deletion, or continued restricted retention under the applicable schedule.

## 45. Retention-schedule governance

Before publication, Glasoft and the Merchant must approve record-class rules covering active, archived, backup, legal-hold, export, and deletion states. Current schedule input: [[VERIFY BEFORE PUBLICATION: APPROVED DATA CLASSIFICATION AND RETENTION SCHEDULE]].

## 46. Archival

Archival removes a record from normal active use without removing tenant, branch, actor, state, document sequence, or correction links. Archived branches, staff, products, and records remain inaccessible for new operations unless properly reactivated.

## 47. Deletion

Deletion is permitted only where no legal, financial, tax, stock, audit, security, dispute, service-history, or contractual need requires retention and where the approved controller authorizes it. Deletion does not mean altering an append-only event to state something untrue.

## 48. Deactivation, suspension, and closure

Suspension, deactivation, assignment removal, or role change blocks new access and revokes affected sessions; it does not erase historical attribution or lawfully retained records.

## 49. Backups and restoration

Backups protect availability and recovery and remain subject to access, encryption, testing, retention, and restoration controls. Restored data must preserve tenant scope, historical attribution, and subsequent reconciliation; restoration is not a path to revive deleted permission.

## 50. Data-subject requests

Personal-data requests are verified and routed to the responsible controller. Glasoft may handle platform-account and security data directly and assist a Merchant with Merchant-controlled records. The response must balance applicable rights with accurate multi-party, financial, audit, and legal records.

## 51. Security safeguards

Safeguards include HTTPS and secure headers, managed-storage encryption at rest, tenant and branch scoping, OTP and session controls, privileged MFA or step-up, signed media access, audit/security logging, secret management, file controls, backups, tested restore, and secure development review.

## 52. Incident and breach handling

Suspected loss of confidentiality, integrity, or availability triggers containment, preservation, assessment, internal escalation, controller/processor coordination, remediation, and legally required notification. Users must not destroy evidence or continue an unsafe workaround.

## 53. Regulatory and legal requests

A valid regulator, court, or law-enforcement request is assessed for identity, authority, jurisdiction, scope, confidentiality, and proportionality. Disclosure is recorded where lawful and limited to the required data. Legal holds suspend normal deletion for the covered records.

## 54. Confidentiality

Super Administrator may use non-public records only for the assigned role purpose. Confidentiality applies to customer, staff, supplier, vehicle, address, payment, pricing, tax, security, allegation, and platform information and continues after access ends.

## 55. Prohibited access and use

The user must not browse for curiosity, impersonate, bypass scope, export for personal use, share OTPs or sessions, alter evidence, backdate approval, fabricate payment, upload raw card data, or collect unrelated personal data. No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity.

## 56. Monitoring and investigation

Glasoft and authorized Merchant personnel may monitor access, security, exceptions, and audit events for legitimate operations, compliance, abuse prevention, and investigation. Monitoring must remain purpose-limited, permission-controlled, and proportionate; an exception is not proof of misconduct.

## 57. Privileged and support access

Privileged access is exceptional, named, reason-bound, time-bound, minimum necessary, and fully logged. It does not permit silent Merchant transaction alteration. A support result should document what was inspected or changed and close the access grant.

## 58. Auditability and evidentiary records

Audit records preserve actor, role, Merchant, branch, session/device, action, entity, timestamp, change set, reason, source, and correlation context. Exports, access changes, payment corrections, stock variance, QC rework, price changes, support access, and retention actions are auditable.

## 59. No absolute security guarantee

Controls reduce risk but cannot promise zero breach, perfect availability, or universal compliance. Users and Merchants must maintain device, email, authorization, export, configuration, and incident responsibilities and should assess risks appropriate to their operations.

## 60. Risk allocation

Operational responsibility follows authority: the person entering or approving a record must act accurately and lawfully; the Merchant governs staff and business decisions; Glasoft governs the platform within its contracts and applicable law. The Terms of Service control contractual limitations and remedies.

## 61. Changes to this policy

Changes require version, approval, effective date, reason, affected roles or records, and appropriate notice. A change cannot silently expand a role’s access or retroactively alter finalized operational truth. Material new AI, payment, messaging, or integration use requires prior assessment.

## 62. Relationship to Privacy Policy and Terms

The Privacy Policy explains personal-data purposes, roles, sharing, retention drivers, and rights. The Terms govern service use, obligations, and risk allocation. This Data Policy governs operational authority, integrity, lifecycle, corrections, and evidence. The strictest applicable access rule controls.

## 63. Contact

One by Glasoft is operated by Glasoft Limited: [[VERIFY BEFORE PUBLICATION: GLASOFT LIMITED COMPANY NUMBER AND JURISDICTION OF INCORPORATION]]; [[VERIFY BEFORE PUBLICATION: GLASOFT LIMITED REGISTERED OR POSTAL ADDRESS]] Data-governance or support questions must use the Help / Support area or [[VERIFY BEFORE PUBLICATION: GLASOFT LIMITED SUPPORT EMAIL OR PUBLISHED SUPPORT CHANNEL]] Privacy rights use [[VERIFY BEFORE PUBLICATION: GLASOFT LIMITED PRIVACY CONTACT]] Legal notices use [[VERIFY BEFORE PUBLICATION: GLASOFT LIMITED LEGAL NOTICES EMAIL]].

## 64. Schedule 1 — Super Administrator data authority matrix

| Record/data | View | Create | Edit before finalization | Approve/validate | Reverse/correct | Export | Scope | Restricted fields | Audit |
|---|---|---|---|---|---|---|---|---|---|
| Merchant Lifecycle | Yes, within permission | Yes, only for authorized platform configuration or lifecycle records | Yes, before issue or activation and within privileged policy | Yes, for assigned platform or merchant-lifecycle decisions | Use a governed platform adjustment; never alter Merchant operational truth | Yes, reason-bound and logged | Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. | Actor, role, branch, time, state, reason/evidence |
| Platform Billing | Yes, within permission | Yes, only for authorized platform configuration or lifecycle records | Yes, before issue or activation and within privileged policy | Yes, for assigned platform or merchant-lifecycle decisions | Use a governed platform adjustment; never alter Merchant operational truth | Yes, reason-bound and logged | Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. | Actor, role, branch, time, state, reason/evidence |
| Plans/Usage | Yes, within permission | Yes, only for authorized platform configuration or lifecycle records | Yes, before issue or activation and within privileged policy | Yes, for assigned platform or merchant-lifecycle decisions | Use a governed platform adjustment; never alter Merchant operational truth | Yes, reason-bound and logged | Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. | Actor, role, branch, time, state, reason/evidence |
| Security Events | Yes, within permission | Yes, only for authorized platform configuration or lifecycle records | Yes, before issue or activation and within privileged policy | Yes, for assigned platform or merchant-lifecycle decisions | Use a governed platform adjustment; never alter Merchant operational truth | Yes, reason-bound and logged | Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. | Actor, role, branch, time, state, reason/evidence |
| Support Access | Yes, within permission | Yes, only for authorized platform configuration or lifecycle records | Yes, before issue or activation and within privileged policy | Yes, for assigned platform or merchant-lifecycle decisions | Use a governed platform adjustment; never alter Merchant operational truth | Yes, reason-bound and logged | Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. | Actor, role, branch, time, state, reason/evidence |
| Integrations | Yes, within permission | Yes, only for authorized platform configuration or lifecycle records | Yes, before issue or activation and within privileged policy | Yes, for assigned platform or merchant-lifecycle decisions | Use a governed platform adjustment; never alter Merchant operational truth | Yes, reason-bound and logged | Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. | Actor, role, branch, time, state, reason/evidence |
| Privileged Audit | Yes, within permission | Yes, only for authorized platform configuration or lifecycle records | Yes, before issue or activation and within privileged policy | Yes, for assigned platform or merchant-lifecycle decisions | Use a governed platform adjustment; never alter Merchant operational truth | Yes, reason-bound and logged | Entire platform: merchant lifecycle, plans/entitlements, platform billing, country/tax templates, integrations, security monitoring, controlled support access, platform health and audit. | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. | Actor, role, branch, time, state, reason/evidence |

## 65. Schedule 2 — Role-specific record lifecycle matrix

| Record | Created by/source | Draft/changeable stage | Finalization event | Correction method | Deletion/retention | Audit trail |
|---|---|---|---|---|---|---|
| Merchant Lifecycle | Super Administrator | Authorized draft or active-work state | Enter through Glasoft-controlled privileged access and complete MFA and risk checks | Linked revised version, correction, rework, reversal, return, or adjustment as applicable | Retain by class and lawful purpose; no invented duration | Original plus status, actor, branch, reason, and corrective link |
| Platform Billing | Glasoft governance, security monitoring, billing operations, and support | Authorized draft or active-work state | Review merchant lifecycle, platform health, billing, security, or integration exceptions | Linked revised version, correction, rework, reversal, return, or adjustment as applicable | Retain by class and lawful purpose; no invented duration | Original plus status, actor, branch, reason, and corrective link |
| Plans/Usage | Glasoft governance, security monitoring, billing operations, and support | Authorized draft or active-work state | Open support access only for an approved reason and bounded period | Linked revised version, correction, rework, reversal, return, or adjustment as applicable | Retain by class and lawful purpose; no invented duration | Original plus status, actor, branch, reason, and corrective link |
| Security Events | Glasoft governance, security monitoring, billing operations, and support | Authorized draft or active-work state | Take the permitted platform action without rewriting merchant operational truth | Linked revised version, correction, rework, reversal, return, or adjustment as applicable | Retain by class and lawful purpose; no invented duration | Original plus status, actor, branch, reason, and corrective link |
| Support Access | Glasoft governance, security monitoring, billing operations, and support | Authorized draft or active-work state | Leave an immutable privileged audit trail and close the access grant | Linked revised version, correction, rework, reversal, return, or adjustment as applicable | Retain by class and lawful purpose; no invented duration | Original plus status, actor, branch, reason, and corrective link |
| Integrations | Glasoft governance, security monitoring, billing operations, and support | Authorized draft or active-work state | Leave an immutable privileged audit trail and close the access grant | Linked revised version, correction, rework, reversal, return, or adjustment as applicable | Retain by class and lawful purpose; no invented duration | Original plus status, actor, branch, reason, and corrective link |

## 66. Schedule 3 — Role-specific high-risk actions and controls

| Action | Why high risk | Initiator | Approver/validator | Reason/evidence | Audit consequence | Role limit |
|---|---|---|---|---|---|---|
| Approve/activate/suspend/reactivate/close merchant tenants. | Can affect access, money, stock, customer commitment, service quality, or evidence | Super Administrator | Configured independent authority or validation where required | Current record, reason, and supporting evidence | Append event with actor, branch, time, decision, and effect | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. |
| Configure plans, entitlements, billing/usage rules and approved commercial settings. | Can affect access, money, stock, customer commitment, service quality, or evidence | Super Administrator | Configured independent authority or validation where required | Current record, reason, and supporting evidence | Append event with actor, branch, time, decision, and effect | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. |
| Maintain country/currency/tax templates. | Can affect access, money, stock, customer commitment, service quality, or evidence | Super Administrator | Configured independent authority or validation where required | Current record, reason, and supporting evidence | Append event with actor, branch, time, decision, and effect | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. |
| Configure OTP/session/file/retention/security policy. | Can affect access, money, stock, customer commitment, service quality, or evidence | Super Administrator | Configured independent authority or validation where required | Current record, reason, and supporting evidence | Append event with actor, branch, time, decision, and effect | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. |
| Monitor jobs, integrations, storage, suspicious access and system health. | Can affect access, money, stock, customer commitment, service quality, or evidence | Super Administrator | Configured independent authority or validation where required | Current record, reason, and supporting evidence | Append event with actor, branch, time, decision, and effect | No public signup; not a merchant employee; never silently alter merchant operational or financial truth; privileged access is not for curiosity. |
| Sensitive export | Moves governed data outside platform controls | Super Administrator | Permission owner | Purpose, scope, filters, and recipient | Requester, parameters, size, time, expiry, download | No unrelated or cross-scope export |
| Finalized-record correction | Can change financial, stock, approval, QC, or audit interpretation | Super Administrator | Record owner or separate approver | Original record, correction reason, and authority | Preserve original and linked corrective record | No silent edit or deletion |
