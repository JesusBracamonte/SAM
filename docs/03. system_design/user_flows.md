# SAM — User Flows

**Version:** 1.1  
**Status:** Approved  
**Project:** SAM — Workshop Management System

## 1. Purpose

This document describes the main user flows of SAM. It defines how the workshop account interacts with the system and how the main operational processes are expected to work.

These flows guide the database, backend, and frontend implementation.

## 2. General Rules

- SAM V1 uses one general account per workshop.
- The workshop account is shared by the owner and authorized personnel.
- Employees do not have individual login accounts or permissions in V1.
- Workshop data must remain isolated from other workshops.
- Every operational record belongs to a workshop.
- Historical records must preserve relevant information even when related information changes.
- The system must validate operations before saving them.

## 3. Flow 1 — Account Registration

### 3.1. Registration

The workshop owner creates the workshop account by providing:

- Owner's full name.
- Owner's date of birth.
- Workshop name.
- Workshop contact information.
- Login email or username.
- Password.

The account and workshop are created as part of the registration process.

### 3.2. Duplicate Registration Prevention

SAM must prevent duplicate account registration.

The system must validate whether the login email or username is already registered and prevent duplicate workshop account creation according to the registration rules.

Workshop names alone must not be treated as globally unique identifiers.

### 3.3. Registration Completion

After successful registration, the user is redirected to the login screen.

### 3.4. Account Deactivation and Deletion

A workshop account can be deactivated without immediately deleting its information.

Deactivated accounts:

- Cannot access normal workshop operations.
- Retain their associated information.
- May be reactivated through an authorized process.

Permanent deletion requires an explicit request.

After a permanent deletion request:

1. Access to the account is blocked.
2. A 30-day waiting period begins.
3. The deletion request may be cancelled during this period.
4. After the waiting period, controlled deletion begins.

Account deletion and workshop data deletion must be treated as distinct operations. Records that must be retained for financial, warranty, legal, or operational reasons must be handled according to applicable retention requirements.

## 4. Flow 2 — Authentication

### 4.1. Login

The user enters the workshop account's login credentials.

SAM validates the credentials and checks the account status.

If authentication succeeds, the backend creates a server-side session.

### 4.2. Session Management

Sessions are stored in PostgreSQL.

The browser receives a secure cookie containing the session identifier. The actual session data remains on the server.

The system must:

- Expire inactive or invalid sessions.
- Allow users to log out.
- Revoke the session after logout.
- Rotate the session identifier after authentication.
- Prevent access when the workshop account is deactivated or pending permanent deletion.

### 4.3. Workshop Context

The authenticated workshop is identified through the server-side session.

The frontend must never determine or override the active workshop identifier.

All workshop-scoped operations must use the authenticated workshop context.

## 5. Flow 3 — Vehicle Management

### 5.1. Vehicle Registration

A vehicle is registered with the following information:

- VIN (Vehicle Identification Number), required.
- Make.
- Model.
- Year.
- License plate, optional.
- Current customer.

The VIN is the primary vehicle identification value within a workshop.

### 5.2. Vehicle Identification

The VIN must be unique within the same workshop.

The same VIN may exist in another workshop's records. Each workshop manages its own independent vehicle record.

SAM V1 does not share vehicle records or vehicle service history between workshops.

License plates are optional because they may change during vehicle ownership transfers.

### 5.3. Customer Relationship

Customers and vehicles are stored as separate records.

- A customer may have multiple vehicles.
- A vehicle has one current customer.
- A vehicle's current customer may be updated when ownership changes.

SAM V1 does not maintain a separate vehicle ownership history table.

Historical work orders must preserve the customer information associated with the service at the time the work order was created.

### 5.4. Vehicle Updates

Authorized workshop users may update vehicle information.

Changes to current vehicle or customer information must not alter historical work order information.

## 6. Flow 4 — Vehicle Intake and Diagnosis

### 6.1. Physical Intake

The vehicle is first received and inspected physically at the workshop.

The workshop performs the initial intake process and obtains the customer's authorization to proceed with the diagnosis.

### 6.2. Diagnosis

The diagnosis is recorded as a checklist of inspection items.

Each diagnosis item may have one of the following results:

- `PASS`
- `FAIL`
- `NEEDS_ATTENTION`
- `NOT_INSPECTED`

The diagnosis must be associated with the vehicle and workshop.

### 6.3. Customer Rejects the Diagnosis

If the customer rejects the diagnosis process or does not authorize it, the workshop may charge the applicable diagnosis fee and provide a report outside SAM.

In this case:

- No vehicle intake record is created in SAM.
- No diagnosis record is saved in SAM.
- The workshop may handle the report and payment outside the system.

### 6.4. Diagnosis Fee

When a diagnosis is registered in SAM, its applicable fee is stored with the diagnosis.

The actual payment is recorded separately as a financial transaction.

### 6.5. Diagnosis Attachments

Photo and file attachments are not included in V1.

They may be considered for a future version.

## 7. Flow 5 — Quotation Management

### 7.1. Quotation Creation

A quotation is optional and may be created after a diagnosis.

Only one quotation may be created for a diagnosis.

The quotation may contain multiple items, each representing a fault or proposed repair.

Quotation items may reference the corresponding diagnosis items.

### 7.2. Customer Selection

The customer may accept or reject individual quotation items.

Each quotation item has one of three acceptance states:

- `ACCEPTED`
- `REJECTED`
- `PENDING`

Only accepted items may be included in the resulting work order.

### 7.3. Quotation Totals

The quotation must display:

- Item descriptions.
- Item quantities.
- Unit prices.
- Subtotals.
- Overall total.

The values agreed upon in the quotation must be preserved when accepted items are transferred to a work order.

### 7.4. Quotation Acceptance

When the customer accepts the quotation, SAM displays a confirmation asking whether to proceed with creating a work order.

The confirmation must not require the customer to repeat the item selection.

### 7.5. Quotation Validity and Expiration

A quotation has a validity period of 7 days and an additional 7-day grace period.

After 14 days, an expired quotation without a resulting work order becomes eligible for physical deletion.

Quotation information associated with a created work order must be preserved as part of the relevant historical records.

### 7.6. New Work After a Previous Diagnosis

A new diagnosis is required before creating a work order for a later visit or a new repair case.

A diagnosis may generate a maximum of one work order.

## 8. Flow 6 — Work Order Management

### 8.1. Work Order Creation

A work order is created from a diagnosis.

A quotation may be associated with the work order, but it is not mandatory.

Only accepted quotation items may be transferred from a quotation.

A diagnosis may generate a maximum of one work order.

### 8.2. Work Order Information

A work order contains:

- Workshop reference.
- Related diagnosis.
- Optional quotation.
- Customer information at creation time.
- Work order items.
- Agreed quantities and prices.
- Current status.
- Creation and update dates.

The vehicle is obtained through the related diagnosis.

Customer information must be preserved as a snapshot so that historical work orders remain accurate if the customer's information changes later.

### 8.3. Work Order Items

Work order items represent the actual jobs or repairs authorized for execution.

They are separate from diagnosis checklist items.

Each work order item must preserve its description, quantity, unit price, and relevant agreed information.

### 8.4. Work Order Status

The proposed V1 statuses are:

- `OPEN`
- `IN_PROGRESS`
- `PAUSED`
- `COMPLETED`
- `CANCELLED`

Status changes must be recorded in the work order status history.

### 8.5. Employee Assignment

Individual employee accounts and employee-level work order assignment are excluded from V1.

The workshop operates through its shared account.

## 9. Flow 7 — Work Order Pause and Resume

### 9.1. Pausing a Work Order

An active work order may be paused.

The user must select a reason from a predefined list.

An additional note may be entered to provide more context.

### 9.2. Resuming a Work Order

A paused work order may be resumed.

Its status returns to the appropriate active state.

### 9.3. Status History

SAM must preserve work order status changes, including:

- Previous status.
- New status.
- Pause reason, when applicable.
- Optional note.
- Date and time of the change.

## 10. Flow 8 — Inventory Management

### 10.1. Inventory Items

The workshop can register and manage inventory items.

Each item includes information such as:

- Name.
- Description.
- Current quantity.
- Unit of measurement.
- Optional storage location.
- Optional category or classification.

Supplier management, purchase orders, and multiple warehouses are excluded from V1.

### 10.2. Inventory Movements

Inventory changes must be recorded through movements.

The supported movement types are:

- `IN` — Adds stock.
- `OUT` — Removes stock.
- `ADJUSTMENT` — Corrects the recorded quantity.

Each movement records the affected item, quantity, movement type, date, and relevant notes.

### 10.3. Stock Control

The system must prevent stock from becoming negative.

The current stock balance must remain consistent with recorded inventory movements.

Stock updates and movement creation must be handled transactionally.

### 10.4. Inventory Used in Repairs

When inventory is used for a specific repair, the stock-out movement must be linked to the corresponding work order item.

This provides a clear relationship between the consumed item and the repair performed.

## 11. Flow 9 — Financial Management

### 11.1. Financial Transactions

SAM records workshop-related income and expenses.

Examples include:

- Repair payments.
- Diagnosis payments.
- Parts purchases.
- Electricity.
- Rent.
- Office supplies.
- Paper rolls.
- Other workshop-related expenses.

Financial transactions do not require a work order relationship.

A transaction may optionally be linked to a work order when relevant.

### 11.2. Transaction Information

A financial transaction includes:

- Transaction type: income or expense.
- Category.
- Description.
- Amount.
- Date.
- Optional work order reference.
- Relevant notes.

### 11.3. Currency

SAM V1 uses Mexican pesos (MXN) exclusively.

Multi-currency support is outside the scope of V1.

### 11.4. Financial Reports

SAM generates reports based on recorded financial transactions.

Reports must support the review of:

- Total income.
- Total expenses.
- Financial balance.
- Expense categories.
- Income and expense trends over selected periods.

Reports must be derived from stored financial records rather than independently maintained totals.

## 12. Flow 10 — Warranty Management

### 12.1. Warranty Creation

A warranty is associated with a specific work order item.

Each work order item may have a maximum of one warranty in V1.

Warranty information may include:

- Start date.
- End date or duration.
- Terms and conditions.
- Description.
- Status.

### 12.2. Warranty Claims

A warranty claim may be registered against the corresponding warranty.

The claim must preserve its description, registration date, status, and resolution information.

Warranty records must remain linked to the original work order item.

## 13. Flow 11 — Reports and Historical Records

### 13.1. Operational Reports

SAM provides reports based on existing workshop records.

These may include:

- Vehicle service history.
- Work order history.
- Inventory movements and stock.
- Financial income and expenses.
- Warranty records.
- Diagnosis and quotation history when retained.

### 13.2. Historical Information

Historical records must preserve relevant information from the time an operation occurred.

Changes to current customer, vehicle, or workshop information must not rewrite historical work order details.

### 13.3. Audit Records

SAM records relevant operations in an audit log.

Audit records may include:

- Workshop.
- Shared account.
- Action performed.
- Affected entity.
- Date and time.
- Operation outcome.
- Previous and new values when relevant.

Because V1 uses a shared workshop account, audit records cannot reliably identify the individual employee who performed an action.

Audit records must not expose passwords, session identifiers, or other unnecessary sensitive information.

## 14. V1 Scope Exclusions

The following features are outside the initial version:

- Individual employee login accounts.
- Employee profiles and role-based permissions.
- Individual employee action attribution.
- Employee assignment to work orders.
- Diagnosis photo and file attachments.
- Supplier management.
- Purchase order management.
- Multiple inventory warehouses.
- Shared vehicle records or cross-workshop vehicle history.
- Multi-currency support.
- Advanced multi-account and user-profile management.

These features may be evaluated for future versions without changing the fundamental purpose of SAM V1.

## 15. Related Documentation

- Project Definition
- Functional Requirements
- Non-Functional Requirements
- User Roles and Permissions
- System Architecture
- Database Design
