# System Architecture

**Project:** SAM — Workshop Management System  
**Document Status:** Approved  
**Version:** 1.0

---

## 1. Architecture Overview

SAM will be developed as a web application using a three-tier architecture:

1. **Presentation Layer:** HTML, CSS, and JavaScript.
2. **Application Layer:** Python and FastAPI.
3. **Data Layer:** PostgreSQL.

The system will follow a Modular Monolith architecture. Its components will be organized into functional modules within a single backend application.

This architecture provides a simple initial structure while allowing SAM to grow without requiring a transition to microservices.

## 2. System Components

SAM consists of three main components.

### 2.1 Frontend

The frontend provides the user interface and communicates with the backend through a REST API.

Technologies:
- HTML
- CSS
- JavaScript

The frontend is responsible for displaying information, collecting user input, and presenting responses from the backend.

It must not be responsible for enforcing business rules, authorization, or tenant isolation.

### 2.2 Backend

The backend handles the application's business logic, authentication, authorization, validation, and communication with the database.

Technologies:
- Python
- FastAPI
- SQLAlchemy
- Pydantic

The backend will be organized into functional modules corresponding to SAM's main features.

### 2.3 Database

PostgreSQL will store the application's persistent data, including workshop information, customers, vehicles, work orders, inventory, financial records, warranties, sessions, and audit events.

SQLAlchemy will manage database access, while Alembic will handle database schema migrations.

## 3. Technology Stack

The approved initial technology stack is:

| Area | Technology | Responsibility |
|---|---|---|
| Frontend | HTML | Page structure |
| Frontend | CSS | Visual presentation |
| Frontend | JavaScript | Interface behavior |
| Backend | Python | Application logic |
| Backend Framework | FastAPI | API and request handling |
| Data Validation | Pydantic | Input and data validation |
| ORM | SQLAlchemy | Database access |
| Database | PostgreSQL | Persistent data storage |
| Migrations | Alembic | Database schema changes |
| Testing | Pytest | Automated testing |

The initial architecture will use these technologies without introducing additional infrastructure services that are not necessary for the application's operation.

## 4. Application Architecture

### 4.1 Modular Monolith

SAM will use a Modular Monolith architecture.

The backend will operate as one application, organized into independent functional modules.

The initial modules will cover:

- Account and workshop management.
- Customers.
- Vehicles.
- Vehicle intake and diagnosis.
- Quotations.
- Work orders.
- Inventory.
- Financial management.
- Warranties.
- Reports and historical records.

Each module will have a defined responsibility and interact with other modules through the application's backend logic.

This approach keeps the initial application manageable while allowing individual modules to evolve as SAM grows.

### 4.2 Proposed Backend Structure

```text
backend/
└── app/
    ├── main.py
    ├── config/
    ├── routes/
    ├── models/
    ├── schemas/
    ├── services/
    └── utils/
```

The structure separates application configuration, API routes, database models, validation schemas, business logic, and shared utilities.

The final organization may be refined during implementation as the application modules are developed.

### 4.3 Proposed Frontend Structure

```text
frontend/
├── index.html
├── css/
│   ├── styles.css
│   └── components.css
├── js/
│   ├── main.js
│   ├── api/
│   ├── modules/
│   └── utils/
└── assets/
    ├── images/
    └── icons/
```

The frontend will separate visual styles, API communication, feature-specific JavaScript, and shared resources.

## 5. API Communication

The frontend and backend will communicate through a REST API using HTTP and JSON.

The API will provide endpoints for the application's functional modules.

The backend will:
- Receive and validate requests.
- Apply business rules.
- Authenticate and authorize operations.
- Enforce workshop-level access.
- Interact with PostgreSQL.
- Return structured responses.

The frontend will consume API responses and display the corresponding information.

Business rules and security decisions must remain under backend control.

## 6. Multi-Tenant Architecture

### 6.1 Database Model

SAM will use a **Shared Database, Shared Schema** multi-tenant architecture.

All workshops will share one PostgreSQL database and common tables.

Each workshop will be identified by a `workshop_id` field in the applicable records.

This approach avoids maintaining separate databases or schemas for individual workshops.

### 6.2 Workshop Context

Every tenant-scoped operation must use the authenticated workshop context.

The backend will obtain the workshop identifier from the authenticated server-side session.

The frontend must not determine or override the workshop identity used for database operations.

### 6.3 Tenant Isolation

The backend must enforce tenant isolation in every relevant operation.

The system must ensure that:
- A workshop can only access its own records.
- Database operations use the authenticated workshop context.
- Records belonging to different workshops cannot be incorrectly associated.
- Cross-workshop access attempts are rejected.

Database constraints must prevent invalid relationships between records from different workshops. For example, a work order belonging to Workshop A must not reference a vehicle belonging to Workshop B.

### 6.4 Database-Level Protection: PostgreSQL RLS

SAM will use PostgreSQL Row-Level Security (RLS) as an additional layer of tenant isolation alongside backend enforcement.

The backend will establish the authenticated `workshop_id` as transaction-local database context before performing tenant-scoped operations.

RLS policies will restrict access to records according to this context and must cover the applicable operations:
- `SELECT`
- `INSERT`
- `UPDATE`
- `DELETE`

The implementation must follow these security requirements:

- Missing or invalid workshop context must not grant access to tenant-protected records.
- Database policies must validate both existing records and new or modified records.
- The application's runtime database role must have limited privileges and must not have `BYPASSRLS`.
- The runtime role should not own the protected tables. Table ownership and migration privileges must be managed separately.
- Connection pooling must not allow workshop context to leak between transactions.
- Cross-tenant access and connection reuse must be covered by automated tests.

RLS provides defense in depth against accidental query omissions. It does not replace backend authentication, authorization, or secure handling of database credentials.

RLS policies, database roles, and transaction-context configuration will be defined and tested during database design and implementation.

## 7. Authentication and Authorization

### 7.1 Authentication Model

SAM's initial version will use one general account associated with each workshop.

The account will provide access to the workshop's administrative functions.

Individual employee login accounts are not included in the initial scope. Employees will be managed as internal workshop records and may be assigned to work orders without having individual system credentials.

### 7.2 Session Management

SAM will use **Server-Side Sessions** stored in PostgreSQL.

The backend will maintain session information, while the browser will hold a secure session cookie containing a randomly generated session identifier.

The backend will validate the session identifier against the stored session record and retrieve the associated authenticated account and workshop context.

Session management must support:
- Session expiration.
- Session revocation upon logout.
- Session identifier rotation after authentication.
- Secure cookie configuration.

Session records will be managed through the existing PostgreSQL database and SQLAlchemy.

The initial implementation will not require an additional session storage service such as Redis.

### 7.3 Authorization

SAM will use Workshop-Level Authorization.

An authenticated workshop account will have administrative access to its own workshop's information and functions.

The backend must verify the authenticated account and workshop context before allowing protected operations.

Individual employee permissions and role-based access control are outside the initial scope and may be considered in a future version.

## 8. Security Considerations

### 8.1 Password Protection

Passwords must never be stored in plain text.

SAM will use Argon2id for password hashing.

Password verification must be performed securely by the backend.

### 8.2 Session and Cookie Security

Session cookies must be configured using appropriate security attributes:
- `HttpOnly`
- `Secure` when using HTTPS.
- An appropriate `SameSite` policy.

Authenticated cookie-based operations must include CSRF protection.

Sessions must support expiration, logout revocation, and identifier rotation after authentication.

### 8.3 Communication and Configuration Security

Production communication must use HTTPS.

Sensitive configuration values, database credentials, and cryptographic secrets must be stored outside version-controlled source code.

CORS must allow only authorized frontend origins.

Login endpoints must implement rate limiting to reduce automated login attempts.

### 8.4 Application and Database Protection

Pydantic will validate incoming data, and SQLAlchemy will manage database operations.

The backend must enforce authorization and tenant isolation independently of frontend behavior.

PostgreSQL permissions and RLS policies must restrict access to workshop-owned records.

Database operations must preserve data integrity through appropriate constraints and transactions.

### 8.5 Audit Logging

SAM will maintain an audit log in PostgreSQL to record important system operations and changes.

Audit events will include:
- Workshop identifier (`workshop_id`).
- Account identifier (`account_id`).
- Action performed.
- Affected entity type and identifier.
- Event timestamp.
- Operation outcome, when applicable.
- Previous and new values for relevant modifications.

Audit logging will cover important operations across the main system modules, including account configuration, vehicles, quotations, work orders, inventory, finance, and warranties.

Previous and new values will be stored for relevant modifications to support traceability. Sensitive information, such as passwords and session identifiers, must never be included.

Audit events associated with successful database operations must be stored in the same transaction as the corresponding business changes.

Audit records must not be editable or deletable through normal SAM application operations. Access to audit records must be restricted to authorized workshop accounts.

Relevant security events, including unauthorized cross-workshop access attempts, should also be recorded without exposing another workshop's sensitive information.

Audit logging will use the existing PostgreSQL database. A separate logging service is not required for the initial implementation.

Audit retention policies and detailed event definitions will be established during implementation.

## 9. Data Flow Architecture

A typical authenticated operation will follow this sequence:

1. The user performs an action through the frontend.
2. The frontend sends an HTTP request to the FastAPI backend.
3. The backend validates the request data.
4. The backend authenticates the session and obtains the associated workshop context.
5. The backend verifies authorization and applies the relevant business rules.
6. The backend establishes the workshop context within the database transaction.
7. SQLAlchemy executes the required database operations.
8. PostgreSQL applies database constraints and RLS policies.
9. The backend processes the result and returns a structured response.
10. The frontend displays the result to the user.

For operations requiring audit records, the business change and its corresponding audit event must be committed within the same database transaction.

## 10. Error Handling and Data Integrity

### 10.1 Error Handling

The backend will be responsible for handling application errors and returning consistent HTTP responses.

Errors must be handled without exposing internal implementation details, database credentials, sensitive configuration, or stack traces to users.

The API should use appropriate HTTP status codes and structured error responses.

### 10.2 Data Validation

Pydantic will validate incoming request data before it reaches the business logic.

Validation will be complemented by database constraints to protect data integrity.

### 10.3 Database Transactions

Operations involving multiple related database changes must use transactions.

A transaction must either complete successfully or roll back its changes if an operation fails.

This is particularly important for operations involving work orders, inventory movements, financial records, and audit events.

### 10.4 Data Integrity

PostgreSQL will enforce applicable constraints, including:
- Primary keys.
- Foreign keys.
- Unique constraints.
- Not-null constraints.
- Check constraints.

These constraints will help prevent invalid or inconsistent records.

Tenant-related relationships must also preserve workshop ownership and prevent cross-workshop references.

## 11. Architecture Principles

SAM's architecture will follow these principles:

- **Simplicity:** Use only the technologies and components necessary for the initial application.
- **Modularity:** Keep functional responsibilities separated within the backend.
- **Maintainability:** Organize code and documentation so that changes remain manageable.
- **Security:** Enforce authentication, authorization, tenant isolation, and data protection.
- **Data Integrity:** Protect relationships and consistency at both application and database levels.
- **Scalability:** Allow the system to grow without introducing unnecessary complexity at the beginning.
- **Reusability:** Prefer technologies and development practices applicable to other software projects.

## 12. Future Considerations

The initial architecture will focus on a functional and maintainable web application.

Future development may consider:
- Individual employee accounts and role-based permissions.
- Desktop and mobile clients consuming the existing REST API.
- Additional workshop management modules.
- Expanded reporting and analytics.
- Additional infrastructure only when justified by actual application requirements.

These possibilities do not form part of the initial implementation scope.

## 13. Related Documentation

The following documents define other aspects of SAM:

- `project-definition.md` — Project purpose, scope, and objectives.
- `functional-requirements.md` — Functional requirements.
- `non-functional-requirements.md` — Non-functional requirements.
- `user-roles-permissions.md` — User roles and permissions.
- `user-flows.md` — Approved user workflows.
- `database-design.md` — Database structure, entities, relationships, constraints, and database-level implementation details.

---

**Document Status: Approved**  
**Version: 1.0**