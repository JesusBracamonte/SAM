# SAM — Database Design

**Version:** 0.9  
**Status:** Approved  
**Project:** SAM — Workshop Management System

## 1. Purpose

This document defines the logical database design for SAM V1.

It identifies the main entities, their responsibilities, relationships, data integrity requirements, and database security considerations.

The design is based on the approved User Flows and System Architecture.

This document describes the logical structure of the database. Exact SQL definitions, column types, constraints, indexes, and migrations will be specified during implementation.

## 2. Design Principles

The database must follow these principles:

- Maintain a clear and consistent relational structure.
- Avoid unnecessary duplication of data.
- Preserve important historical information.
- Enforce workshop-level data isolation.
- Use database constraints to protect data integrity.
- Support transactional operations.
- Keep the initial implementation simple while allowing future expansion.
- Use PostgreSQL as the database management system.

## 3. Technology

The approved database-related stack is:

- **PostgreSQL:** Relational database management system.
- **SQLAlchemy:** ORM and database access.
- **Alembic:** Database schema migrations.
- **Pydantic:** Data validation at the application layer.
- **Pytest:** Automated testing.

Server-side sessions will also be stored in PostgreSQL.

Redis or another external session store is not required for V1.

## 4. Multi-Tenant Data Model

### 4.1. Database Structure

SAM uses a Shared Database, Shared Schema model.

All workshops use the same PostgreSQL database and schema.

Each workshop has its own records, identified by `workshop_id` in workshop-scoped tables.

### 4.2. Tenant Isolation

Workshop data isolation is enforced through two layers:

1. FastAPI backend authorization and tenant filtering.
2. PostgreSQL Row-Level Security (RLS) as an additional protection layer.

The authenticated workshop context must be obtained from the server-side session.

The frontend must never be trusted to provide or override the active `workshop_id`.

### 4.3. Cross-Workshop Relationships

Relationships between workshop-scoped records must not cross workshop boundaries.

For example, a work order belonging to one workshop must not reference a diagnosis, vehicle, or quotation belonging to another workshop.

Composite foreign keys and unique constraints must be used where appropriate to enforce this rule at the database level.

### 4.4. Vehicle Records Across Workshops

The same vehicle VIN may exist in multiple workshops.

Each workshop maintains its own vehicle record and service history.

VIN uniqueness is enforced within a workshop, not globally.

SAM V1 does not share vehicle records or service history between workshops.

## 5. Core Entities

### 5.1. `workshops`

Stores the main information about each registered workshop.

Proposed fields:

- `id`
- `name`
- `contact_information`
- `address`
- `status`
- `created_at`
- `updated_at`
- `deactivated_at`

The workshop is the main tenant boundary for its operational data.

### 5.2. `accounts`

Stores the login account associated with a workshop.

Proposed fields:

- `id`
- `workshop_id`
- `owner_full_name`
- `owner_date_of_birth`
- `username`
- `email`
- `password_hash`
- `status`
- `created_at`
- `updated_at`
- `deactivated_at`

V1 supports one general account per workshop.

The account is shared by the owner and authorized workshop personnel.

Individual employee accounts, profiles, and role-based permissions are excluded from V1.

The application must enforce the one-account-per-workshop rule.

Login credentials must be unique according to the registration rules.

Passwords must be stored as secure password hashes, never as plaintext.

### 5.3. `customers`

Stores workshop customer information.

Proposed fields:

- `id`
- `workshop_id`
- `full_name`
- `phone`
- `email`
- `address`
- `status`
- `created_at`
- `updated_at`
- `deactivated_at`

A customer may have multiple vehicles.

Customers with historical work orders must be retained. If they are no longer active, their records should be deactivated rather than deleted.

### 5.4. `vehicles`

Stores vehicles registered by each workshop.

Proposed fields:

- `id`
- `workshop_id`
- `customer_id`
- `vin`
- `make`
- `model`
- `year`
- `license_plate`
- `created_at`
- `updated_at`

Rules:

- VIN is required.
- VIN must be unique within the same workshop.
- License plate is optional.
- License plate may change.
- Each vehicle has one current customer.
- A customer may have multiple vehicles.
- The same VIN may be registered independently by different workshops.

When vehicle ownership changes, `customer_id` is updated.

A separate vehicle ownership history table is not required in V1.

Historical work orders preserve customer information through snapshots.

## 6. Diagnosis Management

### 6.1. `diagnoses`

Stores vehicle diagnosis records.

Proposed fields:

- `id`
- `workshop_id`
- `vehicle_id`
- `diagnosis_date`
- `diagnostic_fee`
- `general_observations`
- `created_at`
- `updated_at`

The diagnosis belongs to one workshop and one vehicle.

The diagnosis fee is stored with the diagnosis.

The payment of that fee is recorded separately in `financial_transactions`.

A diagnosis may generate a maximum of one work order.

If the customer rejects the diagnosis process before it is registered in SAM, no vehicle intake or diagnosis record is created in the system.

### 6.2. `diagnosis_items`

Stores individual inspection checklist items belonging to a diagnosis.

Proposed fields:

- `id`
- `workshop_id`
- `diagnosis_id`
- `description`
- `result`
- `observations`
- `created_at`

Supported results:

- `PASS`
- `FAIL`
- `NEEDS_ATTENTION`
- `NOT_INSPECTED`

Each diagnosis may contain multiple diagnosis items.

Photo and file attachments are excluded from V1.

## 7. Quotation Management

### 7.1. `quotations`

Stores quotations created from diagnoses.

Proposed fields:

- `id`
- `workshop_id`
- `diagnosis_id`
- `status`
- `subtotal`
- `total`
- `created_at`
- `expires_at`
- `deleted_at`

Rules:

- A quotation is optional.
- A diagnosis may have a maximum of one quotation.
- A quotation belongs to one diagnosis.
- A quotation has a 7-day validity period and an additional 7-day grace period.
- Expired quotations without a resulting work order are physically deleted after 14 days.
- Quotation information needed by a created work order must be preserved in the resulting historical records.

The application must ensure that a quotation and its diagnosis belong to the same workshop.

### 7.2. `quotation_items`

Stores the individual faults or proposed repairs included in a quotation.

Proposed fields:

- `id`
- `workshop_id`
- `quotation_id`
- `diagnosis_item_id` (optional)
- `description`
- `quantity`
- `unit_price`
- `subtotal`
- `acceptance_status`
- `created_at`

Supported acceptance states:

- `ACCEPTED`
- `REJECTED`
- `PENDING`

Each quotation may contain multiple quotation items.

A quotation item may reference a diagnosis item when the proposed repair corresponds to a specific diagnosis finding.

Only accepted quotation items may be transferred to a work order.

The agreed descriptions, quantities, and prices must be preserved when transferred.

## 8. Work Order Management

### 8.1. `work_orders`

Stores the main information about each work order.

Proposed fields:

- `id`
- `workshop_id`
- `diagnosis_id`
- `quotation_id` (optional)
- `customer_id_at_creation` (optional)
- `customer_name_snapshot`
- `customer_phone_snapshot`
- `status`
- `created_at`
- `updated_at`
- `completed_at`

Rules:

- A work order must reference one diagnosis.
- A diagnosis may generate a maximum of one work order.
- A quotation is optional.
- A work order may only use a quotation associated with its diagnosis.
- The vehicle is obtained through the related diagnosis.
- Customer information is preserved through snapshots.
- The current customer record may be retained as an optional reference for traceability.

The database must enforce or the application must validate that the diagnosis, quotation, and customer references belong to the same workshop.

The relationship between `diagnosis_id` and `quotation_id` must ensure that a work order cannot reference a quotation belonging to a different diagnosis.

Proposed statuses:

- `OPEN`
- `IN_PROGRESS`
- `PAUSED`
- `COMPLETED`
- `CANCELLED`

### 8.2. `work_order_items`

Stores individual jobs or repairs included in a work order.

Proposed fields:

- `id`
- `workshop_id`
- `work_order_id`
- `description`
- `quantity`
- `unit_price`
- `subtotal`
- `created_at`
- `updated_at`

Work order items represent the actual work authorized for execution.

They are separate from diagnosis checklist items.

The agreed descriptions, quantities, and prices must be preserved.

Each work order item may have a maximum of one warranty in V1.

### 8.3. `work_order_status_history`

Stores changes to work order statuses.

Proposed fields:

- `id`
- `workshop_id`
- `work_order_id`
- `previous_status`
- `new_status`
- `pause_reason` (optional)
- `notes` (optional)
- `changed_at`
- `account_id`

Pause reasons must be selected from a predefined list maintained by the application or an appropriate reference structure.

Additional notes are optional.

The history must preserve status changes, including pauses and resumptions.

Because V1 uses a shared workshop account, the system cannot reliably attribute an action to a specific employee.

## 9. Inventory Management

### 9.1. `inventory_items`

Stores the workshop's inventory items.

Proposed fields:

- `id`
- `workshop_id`
- `name`
- `description`
- `unit_of_measure`
- `quantity_on_hand`
- `storage_location`
- `category` (optional)
- `created_at`
- `updated_at`

Each inventory item belongs to one workshop.

The current stock balance is stored in `quantity_on_hand`.

### 9.2. `inventory_movements`

Stores all inventory stock changes.

Proposed fields:

- `id`
- `workshop_id`
- `inventory_item_id`
- `work_order_item_id` (optional)
- `movement_type`
- `quantity`
- `notes`
- `created_at`
- `account_id`

Supported movement types:

- `IN`
- `OUT`
- `ADJUSTMENT`

Rules:

- Every stock change must create an inventory movement.
- Stock must not become negative.
- Stock updates and movement creation must occur in the same database transaction.
- Inventory movements must preserve the history of stock changes.
- An `OUT` movement used for a specific repair must reference the corresponding `work_order_item`.
- Movements unrelated to a repair may exist without a work order item reference.

The movement history is the record of stock changes. The current balance must remain consistent with that history.

Supplier management, purchase orders, and multiple warehouses are excluded from V1.

## 10. Financial Management

### 10.1. `financial_categories`

Stores categories used to classify workshop income and expenses.

Proposed fields:

- `id`
- `workshop_id`
- `name`
- `transaction_type`
- `created_at`
- `updated_at`

Categories must support the different types of workshop-related income and expenses.

Examples include repairs, diagnosis fees, parts, rent, electricity, office supplies, and other operating expenses.

Categories belong to a workshop.

### 10.2. `financial_transactions`

Stores all financial income and expenses.

Proposed fields:

- `id`
- `workshop_id`
- `category_id`
- `work_order_id` (optional)
- `transaction_type`
- `description`
- `amount`
- `currency`
- `transaction_date`
- `notes`
- `created_at`
- `account_id`

Supported transaction types:

- `INCOME`
- `EXPENSE`

Rules:

- Every transaction belongs to one workshop.
- A transaction may optionally reference a work order.
- Transactions do not require a work order relationship.
- Diagnosis payments are recorded as financial transactions.
- The diagnosis fee itself is stored on the diagnosis record.
- Reports must be generated from financial transaction records.

SAM V1 uses MXN exclusively.

The database and application must validate that V1 financial transactions use the MXN currency code.

All monetary values must use an appropriate fixed-precision numeric type rather than floating-point types.

## 11. Warranty Management

### 11.1. `warranties`

Stores warranty information for individual work order items.

Proposed fields:

- `id`
- `workshop_id`
- `work_order_item_id`
- `start_date`
- `end_date`
- `terms`
- `description`
- `status`
- `created_at`
- `updated_at`

Rules:

- A warranty belongs to one work order item.
- A work order item may have a maximum of one warranty in V1.
- Warranty information must remain linked to the original repair.

The one-warranty-per-item rule must be enforced through a unique constraint on the appropriate work order item reference.

### 11.2. `warranty_claims`

Stores claims made against a warranty.

Proposed fields:

- `id`
- `workshop_id`
- `warranty_id`
- `description`
- `claim_date`
- `status`
- `resolution_notes`
- `resolved_at`
- `created_at`
- `updated_at`

A warranty may have multiple claims.

Each claim belongs to one warranty and one workshop.

## 12. Reports and Audit Records

### 12.1. Reports

Reports do not require independent tables in V1.

They are generated from existing operational records, including:

- Work orders.
- Diagnoses.
- Quotations.
- Inventory items and movements.
- Financial transactions.
- Warranties and claims.

Reports must use the authenticated workshop context and must not expose data belonging to other workshops.

### 12.2. `audit_logs`

Stores relevant actions performed in SAM.

Proposed fields:

- `id`
- `workshop_id`
- `account_id`
- `action`
- `entity_type`
- `entity_id`
- `previous_values` (optional)
- `new_values` (optional)
- `outcome`
- `created_at`

Audit logs should cover relevant operations involving:

- Account and workshop configuration.
- Customers and vehicles.
- Diagnoses and quotations.
- Work orders and status changes.
- Inventory.
- Financial transactions.
- Warranties.

Rules:

- Audit events must be recorded in the same transaction as the corresponding business change when applicable.
- Normal SAM operations must not allow audit records to be modified or deleted.
- Access must be restricted.
- Passwords, session identifiers, and unnecessary sensitive information must never be stored in audit records.
- Audit events identify the shared workshop account, not the individual employee.

Security events, including unauthorized cross-workshop access attempts, must be logged without exposing another workshop's data.

## 13. Sessions and Deletion Requests

### 13.1. `sessions`

Stores server-side authentication sessions.

Proposed fields:

- `id`
- `account_id`
- `session_token_hash` or equivalent secure session identifier representation
- `created_at`
- `last_activity_at`
- `expires_at`
- `revoked_at`

The browser stores only the secure session cookie.

Session data remains on the server in PostgreSQL.

The session implementation must use secure identifiers and must not store raw session tokens unnecessarily.

### 13.2. `deletion_requests`

Stores permanent deletion requests.

Proposed fields:

- `id`
- `workshop_id`
- `account_id`
- `request_date`
- `scheduled_deletion_date`
- `status`
- `cancelled_at`
- `completed_at`

The deletion process must:

1. Require an explicit request.
2. Block normal account access while deletion is pending.
3. Provide a 30-day waiting period.
4. Allow cancellation during the waiting period.
5. Begin controlled deletion after the waiting period.

Account deletion and workshop data deletion must be handled as distinct scopes.

Financial, warranty, audit, and other records subject to retention requirements must be considered before deletion.

## 14. Data Integrity

The database must enforce integrity through appropriate constraints.

### 14.1. Primary Keys

Every main entity must have a primary key.

### 14.2. Foreign Keys

Relationships must use foreign keys.

Foreign keys must prevent references to records that do not exist.

### 14.3. Tenant-Aware Relationships

Workshop-scoped relationships must include workshop ownership validation.

Where appropriate, tables should expose a composite unique key such as:

`UNIQUE (workshop_id, id)`

Related tables should use composite foreign keys containing both `workshop_id` and the referenced record identifier.

This prevents records from referencing entities belonging to another workshop.

### 14.4. Unique Constraints

Examples include:

- One account per workshop in V1.
- Unique login identifiers according to registration rules.
- Unique VIN per workshop.
- One quotation per diagnosis.
- One work order per diagnosis.
- One warranty per work order item.

These constraints must be implemented at the database level where applicable.

### 14.5. Check Constraints

Appropriate check constraints must validate values such as:

- Positive quantities where required.
- Non-negative stock balances.
- Valid monetary amounts.
- Supported status and movement values.
- MXN as the V1 transaction currency.

### 14.6. Transactions

Operations that modify multiple related records must use database transactions.

Examples include:

- Creating a work order and its items.
- Recording an inventory movement and updating stock.
- Registering a financial transaction.
- Creating a business record and its corresponding audit event.

A failed operation must not leave partially updated data.

## 15. PostgreSQL Row-Level Security (RLS)

RLS provides an additional protection layer for workshop data isolation.

### 15.1. Workshop Context

Before executing tenant-scoped database operations, FastAPI must establish the authenticated workshop context within the current database transaction.

A transaction-local setting, such as `SET LOCAL`, should be used so the context does not persist beyond the transaction.

### 15.2. RLS Policies

RLS policies must cover the applicable operations:

- `SELECT`
- `INSERT`
- `UPDATE`
- `DELETE`

Policies must fail closed when the workshop context is missing or invalid.

### 15.3. Database Roles

The normal application runtime role must follow least-privilege principles.

It must:

- Not have `BYPASSRLS`.
- Not own protected tables.
- Have only the permissions required for normal application operations.

Migration and administrative privileges must be separated from the normal runtime role.

### 15.4. Connection Pooling

The implementation must prevent workshop context from leaking between database transactions or pooled connections.

Transaction-local context must be reset automatically when a transaction ends.

### 15.5. Testing

Automated tests must verify:

- One workshop cannot read another workshop's records.
- One workshop cannot modify or delete another workshop's records.
- Cross-workshop foreign key relationships are rejected.
- Missing workshop context denies access.
- Reused database connections do not retain a previous workshop's context.

RLS is defense-in-depth. It does not replace backend authentication, authorization, or secure database configuration.

## 16. Indexes

Indexes must be added to columns frequently used in searches, filters, joins, and sorting.

Expected index candidates include:

- `workshop_id` in workshop-scoped tables.
- `vehicles.vin` together with `workshop_id`.
- `vehicles.customer_id` together with `workshop_id`.
- `diagnoses.vehicle_id` together with `workshop_id`.
- `quotations.diagnosis_id` together with `workshop_id`.
- `work_orders.diagnosis_id` together with `workshop_id`.
- `work_order_items.work_order_id` together with `workshop_id`.
- `inventory_movements.inventory_item_id` together with `workshop_id`.
- `inventory_movements.work_order_item_id` together with `workshop_id`.
- `financial_transactions.transaction_date` together with `workshop_id`.
- `warranties.work_order_item_id` together with `workshop_id`.
- Session expiration and lookup fields.

Final indexes must be selected based on actual query patterns and implementation testing.

## 17. Data Types and Monetary Values

The database must use appropriate PostgreSQL data types.

General guidelines:

- Identifiers: appropriate integer or UUID strategy, selected consistently.
- Dates: `DATE` where only a calendar date is needed.
- Timestamps: timezone-aware timestamps for events and audit records.
- Text: `VARCHAR` or `TEXT` according to field requirements.
- Boolean: `BOOLEAN`.
- Monetary values: fixed-precision `NUMERIC`.
- Quantities: appropriate numeric types based on the inventory unit of measurement.

SAM V1 uses MXN exclusively.

Floating-point types must not be used for financial amounts.

## 18. Deletion and Historical Data

Deletion behavior must preserve operational consistency.

### 18.1. Deactivation

Accounts, workshops, and customers may be deactivated when they should no longer be used.

Deactivation does not immediately remove their associated data.

### 18.2. Permanent Deletion

Permanent deletion must follow the approved 30-day waiting process for account and workshop deletion requests.

Related records must be evaluated before deletion.

### 18.3. Historical Records

Historical work orders must preserve relevant customer, vehicle, and agreed service information.

Financial, warranty, and audit records must be retained when required by legal, operational, or warranty obligations.

### 18.4. Expired Quotations

Quotations without a resulting work order are physically deleted after their 14-day validity and grace period.

Quotation information required by an existing work order must be preserved through the work order's historical records.

### 18.5. Customer Records

Customers with historical work orders must be retained.

When no longer active, they should be deactivated rather than deleted.

## 19. Database Migrations

Alembic will manage database schema changes.

All structural changes must be represented through migrations.

Migrations must be version-controlled and tested before being applied to production.

The migration process must support:

- Creating tables.
- Modifying columns.
- Adding or removing constraints.
- Creating indexes.
- Managing database-level RLS policies and roles where appropriate.

Database migrations must use the appropriate administrative privileges, separate from the normal application runtime role.

## 20. V1 Scope Exclusions

The following database features are excluded from SAM V1:

- Individual employee accounts.
- Employee profiles and role-based permissions.
- Employee-level action attribution.
- Employee assignments to work orders.
- Shared vehicle records across workshops.
- Cross-workshop vehicle service history.
- Diagnosis photo and file attachments.
- Supplier management.
- Purchase orders.
- Multiple inventory warehouses.
- Multi-currency support.
- Advanced multi-account and user-profile management.

These features may be considered in future versions.

## 21. Approved Design Decisions

The following decisions are confirmed for V1:

| Area | Approved decision |
|---|---|
| Database model | Shared database, shared schema |
| Tenant isolation | FastAPI enforcement + PostgreSQL RLS |
| Workshop account | One shared account per workshop |
| Vehicle identification | Mandatory VIN |
| VIN uniqueness | Unique within each workshop |
| License plate | Optional and changeable |
| Customer relationship | One current customer per vehicle |
| Vehicle ownership history | No separate history table in V1 |
| Diagnosis to work order | Maximum one work order per diagnosis |
| Quotation | Optional, maximum one per diagnosis |
| Quotation validity | 7 days + 7-day grace period |
| Expired quotation | Physical deletion after 14 days if no work order exists |
| Quotation item acceptance | Accepted, rejected, or pending |
| Warranty | Maximum one warranty per work order item |
| Inventory repair usage | OUT movement linked to a specific work order item |
| Historical customers | Retain and deactivate when no longer used |
| Currency | MXN only |
| Diagnosis fee | Stored on diagnosis; payment recorded in financial transactions |
| Sessions | Server-side sessions stored in PostgreSQL |
| Permanent deletion | Explicit request + 30-day waiting period |

## 22. Related Documentation

- Project Definition.
- Functional Requirements.
- Non-Functional Requirements.
- User Roles and Permissions.
- User Flows.
- System Architecture.
