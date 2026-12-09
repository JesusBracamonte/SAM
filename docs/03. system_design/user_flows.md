# SAM — User Flows

**Document:** User Flows  
**Version:** 0.1  
**Status:** Version 0.1

This document describes the main workflows within SAM, including user actions, system responses, alternative paths, and possible errors.

The purpose is to define how the system should behave before starting implementation.

---

# 1. Authentication and Workshop Access

## 1.1 Overview

SAM uses a single account per workshop in its initial release.

The account belongs to the workshop rather than to an individual person. The workshop owner is registered as the responsible person, while the account credentials are shared by authorized workshop personnel, such as the owner and receptionist.

Individual user profiles and permissions are planned for future releases.

## 1.2 Workshop Registration

### 1.2.1 Required Information

**Workshop Information**
- Workshop name.
- Owner's full name.
- Business address.
- Workshop phone number.
- Workshop contact email.
- Workshop specialization.

**Account Credentials**
- Username or login email.
- Password.
- Password confirmation.

### 1.2.2 Main Flow

1. The user opens the SAM registration page.
2. The user enters the workshop information.
3. The user enters the account credentials.
4. The system validates all required fields.
5. The system checks whether the username or login email is already registered.
6. The system checks whether the workshop is already registered.
7. If all validations pass, the system securely processes the password.
8. The system creates the workshop account and stores the associated workshop information.
9. The system confirms successful registration.
10. The system redirects the user to the login page.

### 1.2.3 Alternative Flows and Errors

- **Missing information:** The system identifies incomplete required fields and requests corrections.
- **Invalid information:** The system displays validation messages.
- **Duplicate credentials:** The system prevents registration if the username or login email is already associated with an account.
- **Duplicate workshop:** The system prevents registration if the workshop is identified as already registered.
- **Password mismatch:** The system requests matching passwords.
- **Registration failure:** The system displays an error and does not create an incomplete account.

## 1.3 Login

### 1.3.1 Main Flow

1. The user opens the SAM login page.
2. The user enters the workshop username or login email.
3. The user enters the account password.
4. The system validates the credentials.
5. The system establishes an authenticated session.
6. The system redirects the user to the workshop dashboard.

### 1.3.2 Alternative Flows and Errors

- **Incorrect credentials:** The system displays an authentication error.
- **Empty fields:** The system requests the missing information.
- **Inactive or disabled account:** The system denies access and displays an appropriate message.
- **Authentication service failure:** The system informs the user that login is temporarily unavailable.

## 1.4 Workshop Access

After successful authentication:

- The system identifies the workshop associated with the account.
- The system loads the workshop information.
- The system displays the workshop dashboard.
- The user can access the available administrative modules.

**All workshop records must remain associated with their corresponding workshop account.**

## 1.5 Logout

### Main Flow

1. The user selects the logout option.
2. The system terminates the authenticated session.
3. The system redirects the user to the login page.
4. The user must authenticate again to access the workshop dashboard.

## 1.6 Initial Release Limitations

The initial release will use the following access model:

- One account per workshop.
- One set of login credentials per workshop.
- Shared credentials for the owner and receptionist.
- No individual employee accounts.
- No profile selection.
- No individual user permissions.

Future releases may introduce multiple profiles within a workshop account, allowing individual access, roles, and permissions.

---

# 2. Customer Management

## 2.1 Overview

The Customer Management module allows the workshop administration to register, search, consult, and update customer information.

Each customer record must be associated with the workshop account.

A customer may own or bring multiple vehicles to the workshop. Therefore, customer information must be stored independently from vehicle information.

## 2.2 Customer Registration

### 2.2.1 Main Flow

1. The administrator opens the Customer Management module.
2. The administrator selects the option to register a new customer.
3. The system displays the customer registration form.
4. The administrator enters the customer's information.
5. The system validates the required fields.
6. The system checks for possible existing customer records.
7. If no duplicate is identified, the system saves the customer record.
8. The system confirms successful registration.

### 2.2.2 Alternative Flows and Errors

- **Missing information:** The system identifies incomplete required fields.
- **Invalid information:** The system displays validation messages.
- **Possible duplicate customer:** The system warns the administrator if a similar customer record already exists.
- **Registration failure:** The system displays an error and does not save an incomplete record.

## 2.3 Customer Search and Consultation

### 2.3.1 Main Flow

1. The administrator opens the Customer Management module.
2. The administrator enters a search term, such as the customer's name or phone number.
3. The system searches the workshop's customer records.
4. The system displays matching results.
5. The administrator selects a customer.
6. The system displays the customer's information and associated vehicle records.
7. The administrator can access the customer's service history.

### 2.3.2 Alternative Flows

- **No matching results:** The system informs the administrator that no customers were found.
- **Incomplete search:** The system allows the administrator to modify the search criteria.

## 2.4 Customer Information Update

### 2.4.1 Main Flow

1. The administrator searches for and selects a customer.
2. The administrator selects the option to edit customer information.
3. The system displays the existing customer information.
4. The administrator modifies the necessary fields.
5. The system validates the changes.
6. The system saves the updated information.
7. The system confirms successful modification.

### 2.4.2 Alternative Flows and Errors

- **Invalid information:** The system requests corrections.
- **Update failure:** The system informs the administrator that the changes could not be saved.

## 2.5 Customer History

The system must allow the administrator to consult the customer's historical information, including:

- Associated vehicles.
- Previous work orders.
- Diagnostic and repair history.
- Quotations and service records.

Historical records must remain available even if the customer's contact information is updated.

## 2.6 Initial Release Limitations

The initial release will focus on:

- Customer registration.
- Customer search.
- Customer information consultation and updates.
- Association between customers and vehicles.
- Access to historical service records.

Customer-facing accounts and portals are not included in the initial release.

---

# 3. Vehicle Management

## Overview

This flow describes how workshop administrators register, identify, search, and manage customer vehicles.

Each vehicle must be associated with a customer, while preserving its service history independently of ownership changes.

## 3.1 Vehicle Registration

The system must allow administrators to register vehicles using the following information:

- Make (required).
- Model (required).
- Year (required).
- VIN (optional, when unavailable or unreadable).
- License plate (to be defined).
- Color (optional).
- Mileage (to be defined).
- Associated customer (required).

## 3.2 Vehicle Identification

### 3.2.1 Primary identification: VIN

- The VIN is the primary vehicle identifier.
- When available, it must be used to identify the vehicle and detect duplicate registrations.
- The system must prevent the same VIN from being assigned to multiple vehicle records.

### 3.2.2 Alternative identification

When the VIN is unavailable or unreadable, the system must allow administrators to identify and register the vehicle using a combination of:

- Customer's full name.
- Customer's phone number.
- Vehicle make.
- Vehicle model.
- License plate.

This alternative combination should help identify potential matches. However, it must not be treated as definitive proof that two records represent the same vehicle.

The system should warn administrators about possible duplicate records and allow them to verify the information.

## 3.3 Customer-Vehicle Relationship

- A customer can be associated with multiple vehicles.
- Each vehicle must have an associated current owner.
- Vehicle records must remain independent of customer records.
- A vehicle's service history must remain associated with the vehicle, not exclusively with its current owner.

## 3.4 Ownership Changes

When a vehicle changes ownership:

- The administrator locates the vehicle record.
- The administrator selects the option to change its owner.
- The administrator searches for the new customer or registers a new one.
- The administrator confirms the ownership change.
- The system updates the vehicle's current owner.
- The system preserves the previous ownership information and historical records.

## 3.5 Ownership History

The system must preserve ownership history, including:

- Previous owner's information.
- New owner's information.
- Ownership start date.
- Ownership end date.

This information will allow administrators to identify who owned the vehicle when a particular service or work order was registered.

## 3.6 Service History Preservation

A vehicle's historical records must remain available after an ownership change.

For example, if a customer sells a vehicle to another customer, the system must preserve all previous diagnostics, quotations, work orders, services, and warranties associated with that vehicle.

Historical records should retain their original customer association, allowing administrators to distinguish services performed under previous ownership from those performed under current ownership.

## 3.7 Initial Release Limitations

- Vehicle management will be available only to authorized workshop administrators.
- Customer-facing vehicle management and history access are outside the initial release scope.
- Additional ownership management rules will be defined during the development of this flow.

---

# 4. Vehicle Intake and Diagnosis

## Overview

This flow describes how a vehicle is received by the workshop, inspected, diagnosed, and documented before any repair work order is created.

The initial vehicle intake is performed physically and outside SAM. Once the customer authorizes the diagnostic process, the workshop performs the necessary inspections and records the diagnostic information in SAM.

A diagnosis must be an independent record and must not depend on the creation of a work order.

## 4.1 Physical Vehicle Intake

The initial vehicle intake is performed manually by workshop personnel.

During this stage:

- Customer information is collected.
- Vehicle information is collected.
- The customer's reported problem or requested service is recorded physically.
- The vehicle is prepared for inspection and diagnosis.

No vehicle intake record is created in SAM during this initial physical process.

## 4.2 Diagnostic Authorization

Before performing the diagnostic process, the customer must authorize the diagnostic service.

- If the customer authorizes the diagnosis, the workshop proceeds with the inspection.
- If the customer rejects the diagnosis, no diagnostic record or work order is created in SAM.

The diagnostic service may be charged independently of any subsequent repair work.

## 4.3 Vehicle Inspection

The workshop performs the necessary inspections to identify potential problems.

The diagnostic process may include:

- Visual inspection.
- Mechanical inspection.
- Electrical inspection.
- OBD-II scanner readings.

The inspections performed depend on the reported problem and the vehicle's condition.

## 4.4 Diagnostic Checklist

SAM must provide a predefined diagnostic checklist organized into vehicle system categories.

Initial categories may include:

- Engine.
- Transmission.
- Electrical System.
- Suspension.
- Steering.
- Braking System.
- Cooling System.

The administrator selects the relevant categories and marks the findings identified during the inspection.

The checklist must also allow administrators to add observations and additional findings through text fields.

The initial release will use a predefined checklist. Custom checklist creation and advanced customization are outside the initial scope.

## 4.5 OBD-II Diagnostic Information

During the initial release, OBD-II scanner information will be entered manually by the administrator.

The system should allow administrators to record:

- Diagnostic trouble codes (DTCs).
- Scanner observations.
- Related findings.

Direct integration with OBD-II scanning devices may be considered for future releases.

## 4.6 Diagnostic Report

After the inspection is completed, the administrator prepares a diagnostic report containing:

- Vehicle information.
- Diagnostic date.
- Inspection categories.
- Selected findings.
- Additional observations.
- OBD-II diagnostic codes, when applicable.
- Recommended repairs or services.

The diagnostic report must be stored independently and associated with the vehicle's historical records.

## 4.7 Independent Diagnosis Records

Each diagnosis must have its own record and identifier, independent of any work order.

This allows SAM to preserve diagnostic information even when the customer decides not to proceed with the recommended repairs.

A diagnosis may exist without a corresponding quotation or work order.

## 4.8 Customer Decision

After the diagnostic process is completed, the results and recommended repairs are presented to the customer.

### 4.8.1 Accepts the proposed repairs

- The administrator proceeds with quotation management.
- The diagnostic record remains associated with the vehicle.
- If the customer approves the quotation, a work order can be created.
- The work order must reference the corresponding diagnostic record.

### 4.8.2 Rejects the proposed repairs

- The customer is charged only for the diagnostic service.
- The diagnostic record remains stored in SAM.
- No repair work order is created.
- The vehicle retains its diagnostic history.

## 4.9 Diagnostic Attachments and Photographic Evidence

Photographic evidence is planned as a future feature.

The system may eventually allow administrators to:

- Upload photographs related to a diagnosis.
- Associate photographs with specific diagnostic findings.
- Add descriptions or comments to uploaded images.
- View photographic evidence alongside the diagnostic report.

This functionality is not included in the initial release but should be considered during system design to support future expansion.

## 4.10 Initial Release Limitations

- The initial physical vehicle intake is performed outside SAM.
- Diagnostic information is entered manually by the administrator.
- The checklist uses predefined categories and findings.
- OBD-II scanner integration is not included.
- Photographic attachments are planned for future releases.
- Custom checklist creation is outside the initial scope.
- Customer-facing diagnostic access is outside the initial release scope.

--- 

# 5. Quotation Management

## Objective

Define how the workshop administrator creates, manages, presents, and processes quotations based on vehicle diagnoses.

The system must allow customers to authorize all or only selected repairs while maintaining accurate cost calculations and quotation records.

## 5.1 Preconditions

- A vehicle must have an existing diagnostic record.
- The diagnostic must contain the identified failures and recommended repairs.
- The customer and vehicle must already be registered in SAM.
- The administrator must have access to the workshop account.

## 5.2 Quotation Creation

The administrator creates a quotation using the information from the diagnostic record.

### 5.2.1 Workshop Information
- Workshop name.
- Business address.
- Contact information.

### 5.2.2 Customer Information
- Customer name.
- Contact phone number.

### 5.2.3 Vehicle Information
- Make.
- Model.
- Year.
- License plate, when available.

### 5.2.4 Diagnostic Reference
- Associated diagnostic identification.
- Diagnostic date.
- Identified failures.
- Recommended repairs.

### 5.2.5 Cost Breakdown

The quotation must provide a detailed breakdown of costs:

- Labor costs.
- Required parts and their individual prices.
- Materials and their individual prices.
- Additional charges, when applicable.

**Each identified failure must have its own associated repair items and costs.**

## 5.3 Partial Repair Authorization

Customers may authorize all or only selected repairs.

The administrator uses checkboxes to identify which failures and corresponding repairs the customer authorizes.

SAM must:

- Display each failure separately.
- Associate its repair items and costs with that failure.
- Allow individual selection of the repairs authorized by the customer.
- Calculate the subtotal using only the selected repairs.
- Preserve the information about failures that were not authorized.

**Only authorized repairs may be included in the resulting work order.**

## 5.4 Quotation Summary

Every quotation must display:

- **Subtotal:** Sum of authorized labor, parts, and materials.
- **Diagnostic Fee:** Displayed separately.
- **Total:** Subtotal plus applicable additional charges.

If the diagnostic fee has already been paid, SAM must identify it as paid and exclude it from the outstanding amount. If it remains unpaid, it must be included in the amount due.

The quotation is an informational commercial document, not an electronic tax invoice.

## 5.5 Quotation Modification

- Each diagnostic may have one associated quotation.
- The administrator may modify the quotation while its status is Pending.
- Changes must update the corresponding costs and totals.
- SAM will maintain one current quotation rather than generating independent quotation versions.
- Once accepted, the quotation becomes locked against further modifications.

## 5.6 Quotation Statuses

SAM must support the following statuses:

| Status | Description |
|---|---|
| Pending | The quotation has been presented to the customer and is awaiting a response. |
| Accepted | The customer has authorized one or more repairs. |
| Rejected | The customer has declined the proposed repairs. |
| Expired | The quotation has exceeded its validity period. |

### 5.6.1 Accepted Quotations

When the customer accepts the quotation:

1. The administrator records the accepted repairs.
2. SAM changes the quotation status to Accepted.
3. SAM displays a confirmation modal asking whether the administrator wants to continue with work order creation.
4. The administrator can select Confirm or Cancel.

**Confirm:**
- SAM creates the work order.
- Only authorized repairs are included.
- The work order references the customer, vehicle, diagnostic, and quotation.

**Cancel:**
- The modal closes.
- The quotation remains Accepted.
- No work order is created.
- The administrator may continue with work order creation later.

### 5.6.2 Rejected Quotations

When the customer rejects the quotation:

- The administrator changes its status to Rejected.
- SAM optionally allows the administrator to record a rejection reason.
- An additional observation may also be entered.
- Neither field is mandatory.
- Norepair work order is created.

**The quotation remains available as a historical record.**
Suggested rejection reasons:

- Cost is too high.
- Customer decided not to proceed.
- Customer will repair the vehicle elsewhere.
- Other.

### 5.6.3 Expired Quotations

Each quotation has a validity period of seven days from its creation date.

If the customer does not respond within this period:
- SAM automatically changes the quotation status to Expired.
- The administrator receives an in-system notification.
- The notification indicates that a new diagnosis is required if the customer wants to proceed.
- The expired quotation can no longer be accepted or modified.
- The previous quotation remains stored as a historical record.
- A new diagnostic record and a new quotation must be created before proceeding with repairs after expiration.
- Expired quotations must not be physically deleted from the database.

## 5.7 Historical Records

SAM must preserve quotation records and their relationships with:

- Customers.
- Vehicles.
- Diagnostic records.
- Authorized and unauthorized repairs.
- Resulting work orders, when applicable.
- Historical quotations must remain available for administrative consultation, even when rejected or expired.

## 5.8 Business Rules

- A quotation must originate from an existing diagnostic record.
- Each diagnostic may have only one associated quotation.
- A quotation may be modified only while Pending.
- A quotation must be locked after acceptance.
- Customers may authorize individual failures and their associated repairs.
- Only authorized repairs may be transferred to a work order.
- Work order creation requires explicit administrator confirmation.
- Canceling the confirmation modal must not create a work order.
- Rejection reasons are optional.
- Quotation validity is seven days.
- Expired quotations require a new diagnosis before new repair authorization.
- Historical quotations must be preserved.
- Diagnostic fees must be clearly identified as paid or unpaid to prevent duplicate charges.

## 5.9 Out of Scope

The following features are not included in the initial release:

- Automatic customer notifications.
- Customer-facing quotation portals.
- Electronic signatures.
- Electronic tax invoicing.
- Multiple quotation versions.
- Automatic OBD-II scanner integration.

## 5.10 Expected Outcome

SAM provides a controlled quotation process that connects vehicle diagnoses with customer authorization and work order creation.

The system ensures that the workshop performs only authorized repairs, maintains accurate cost information, and preserves quotation history for future consultation.

---

# 6. Work Order Management

## Objective

Define how SAM creates, organizes, assigns, and manages work orders after a customer authorizes vehicle repairs.

The system must allow the workshop administrator to track repair activities, assigned personnel, work progress, and vehicle delivery.

## 6.1 Preconditions

- The customer and vehicle must be registered in SAM.
- An existing diagnostic record must be available.
- The customer must have authorized the repairs.
- If a quotation was created, it must be accepted before proceeding.
- Work order creation must be confirmed by the administrator.

## 6.2 Work Order Creation

SAM allows the administrator to create a work order using information from:

- Customer records.
- Vehicle records.
- Diagnostic records.
- Accepted quotation, when available.

**Since quotations are optional, a work order may also be created without one when the customer has directly authorized the repairs.**

**Each work order must have a unique identifier.**

### 6.2.1 Customer Information

- Customer name.
- Contact phone number.

### 6.2.2 Vehicle Information

- Make.
- Model.
- Year.
- VIN, when available.
- License plate, when available.

### 6.2.3 Repair Information

- Associated diagnostic.
- Authorized failures.
- Approved repair activities.
- Additional observations.
- Estimated costs, when available.

### 6.2.4 Assignment Information

- Assigned head mechanic.
- Assigned assistants, when applicable.

## 6.3 Work Order Assignment

The administrator assigns the work order to the personnel responsible for performing the repairs.

SAM must allow the administrator to:

- Select the responsible mechanic.
- Associate one or more assistants.
- Review assigned personnel.
- Modify assignments when necessary.

**Mechanics and assistants do not have individual SAM accounts in the initial release.**

**The administrator is responsible for recording assignments and updating work progress based on information received from the workshop personnel.**

## 6.4 Work Order Statuses

The proposed statuses are:

- Status
- Description
- Pending
- The work order has been created but work has not started.
- In Progress
- Repair activities are being performed.
- Paused
- Work has temporarily stopped.
- Completed
- All authorized repair activities have been completed.
- Delivered
- The vehicle has been returned to the customer.

## 6.5 Work Progress

The administrator must be able to:

- Consult the current work order status.
- Review authorized repair activities.
- Record observations and relevant updates.
- Identify the personnel assigned to the work order.
- Review the work order history.
- The system must preserve relevant information about the work performed.

## 6.6 Work Order Completion

When all authorized repairs are finished:

- The administrator verifies the completed activities.
- The work order status changes to Completed.
- The administrator contacts the customer.
- The customer is informed that the vehicle is ready for delivery.

## 6.7 Vehicle Delivery

Once the customer collects the vehicle:

- The administrator records the delivery.
- The work order status changes to Delivered.
- The delivery date is stored.
- The repair history remains associated with the vehicle and customer.

**If applicable, the administrator may register warranty information through the Warranty Management flow.**

## 6.8 Business Rules

- Every work order must be associated with a registered vehicle and customer.
- A work order must reference an existing diagnostic.
- Only customer-authorized repairs may be included.
- A quotation is optional.
- Accepted quotations may be used to populate work order information.
- Work order creation requires administrator confirmation when initiated through an accepted quotation.
- Only the administrator updates work order information in SAM.
- Mechanics and assistants do not access SAM directly in the initial release.
- Work order history must be preserved after delivery.

## 6.9 Out of Scope

- Individual employee accounts.
- Direct mechanic access to work orders.
- Automatic employee assignment.
- Automated time tracking.
- Customer-facing work order tracking.

## 6.10 Expected Outcome

SAM provides an organized record of authorized repairs, assigned personnel, work progress, completion, and vehicle delivery.

---

# 7. Work Order Pause and Resume

## Objective

Define how the administrator temporarily pauses and resumes work orders while preserving the reason for interruptions.

This flow is intended to reflect the unpredictable nature of automotive repairs.

## 7.1 Preconditions

- An existing work order must be available.
- The work order must be In Progress.

## 7.2 Pause Work Order

When repair activities must stop temporarily, the administrator selects the Pause action.

SAM displays a list of predefined pause reasons.

Proposed reasons:
- Waiting for parts.
- Waiting for customer authorization.
- Additional diagnosis required.
- Waiting for external service.
- Technical complications.
- Waiting for vehicle testing.
- Other.

**If Other is selected, the administrator may enter an additional explanation.**

## 7.3 Pause Confirmation

Before changing the status, SAM should allow the administrator to review the selected reason.

After confirmation:

- The work order status changes to Paused.
- The pause date and time are recorded.
- The selected reason is stored.

**Additional observations may be recorded.**

## 7.4 Resume Work Order

When repair activities can continue:

- The administrator opens the paused work order.
- Selects Resume.
- SAM changes the status back to In Progress.
- The resume date and time are recorded.
- The previous pause information must remain available in the work order history.

## 7.5 Multiple Pauses

A work order may be paused and resumed multiple times.

Each interruption must generate a separate historical record containing:

- Pause date and time.
- Pause reason.
- Additional observations, when provided.
- Resume date and time.

## 7.6 Business Rules

- Only work orders with In Progress status may be paused.
- Pausing a work order requires selecting a reason.
- Other must allow an additional explanation.
- A Paused work order cannot be treated as Completed.
- Resuming a work order changes its status to In Progress.
- Previous pause records must never be overwritten.
- The administrator is responsible for recording pauses and resumptions.
- 7.8 Out of Scope
- Automatic pause detection.
- Direct mechanic interaction.
- Automatic notifications to employees.
- Automatic deadline recalculation.

## 7.7 Expected Outcome

SAM provides visibility into interruptions during repairs and preserves the reasons and duration of each pause.

---

# 8. Inventory Management

## Objective

Define how SAM records and manages the workshop's basic inventory.

The initial release will provide simple stock control rather than advanced warehouse management.

## 8.1 Preconditions

- The administrator must have access to the workshop account.
- Inventory records must belong to the corresponding workshop.

## 8.2 Inventory Registration

The administrator can register inventory items.

Each item should include:

- Item name.
- Description.
- Item category.
- Current quantity.
- Measurement unit.
- Unit cost, when available.
- Minimum stock level, when applicable.

**The system must assign a unique identifier to each inventory item.**

## 8.3 Inventory Categories

Possible categories include:

- Spare parts.
- Oils and lubricants.
- Fluids.
- Filters.
- Consumables.
- Other materials.

**Categories may be adjusted as the workshop's needs become clearer.**

## 8.4 Stock Management

The administrator must be able to:

- Register new items.
- Consult current stock.
- Update item information.
- Register stock increases.
- Register stock decreases.
- Correct inventory quantities when necessary.

**SAM should distinguish between stock increases and decreases.**

## 8.5 Inventory Movements

Every stock movement should record:

- Inventory item.
- Movement type (increase or decrease).
- Quantity.
- Date and time.
- Reason or observation.
- Associated work order, when applicable.

**This provides a basic history of inventory changes.**

## 8.6 Low Stock Identification

SAM should allow the administrator to define a minimum stock level for inventory items.

When an item's quantity reaches or falls below that level, the system should identify it as low stock.

The administrator can consult these items through an inventory warning or filtered view.

## 8.7 Work Order Relationship

When parts or materials are used during a repair, the administrator may associate the corresponding inventory movement with the work order.

This relationship can help identify which materials were used for a particular vehicle.

Automatic inventory deductions are not assumed in this initial proposal.

## 8.8 Business Rules

- Inventory records belong to a workshop.
- Only the administrator manages inventory in the initial release.
- Stock movements must be recorded.
- Inventory quantities must not be silently overwritten.
- Historical inventory movements must be preserved.
- Low stock identification depends on the configured minimum quantity.
- Advanced warehouse location management is not included.

## 8.9 Out of Scope

- Multiple warehouse locations.
- Shelf and storage location tracking.
- Tool management.
- Supplier management.
- Purchase order management.
- Barcode scanning.
- Automatic inventory purchasing.
- Advanced inventory forecasting.

## 8.10 Expected Outcome

SAM provides basic visibility into available parts and materials, their quantities, and their movements.

---

# 9. Financial Management

## Objective

Define how SAM records workshop income and expenses and provides basic financial information for administrative control.

The initial release focuses on income, expenses, and expense monitoring.

## 9.1 Preconditions

- The administrator must have access to the workshop account.
- Financial records must be associated with the corresponding workshop.

## 9.2 Income Registration

The administrator can register income received by the workshop.

Each income record should include:

- Description.
- Amount.
- Date.
- Related work order, when applicable.
- Payment method, if recorded.
- Additional observations.

**Income may originate from repair services, diagnostics, or other workshop activities.**

## 9.4 Expense Registration

The administrator can register workshop expenses.

Each expense record should include:

- Description.
- Amount.
- Date.
- Expense category.
- Payment method, if recorded.
- Additional observations.
- Proposed expense categories:
- Spare parts.
- Materials and consumables.
- Tools and equipment.
- Utilities.
- Rent.
- Maintenance.
- Other operating expenses.

## 9.4 Expense Control

SAM should allow the administrator to:

- Consult registered expenses.
- Filter expenses by category.
- Filter expenses by date.
- Review total expenses for a selected period.
- Identify major expense categories.

**This information helps the workshop understand where its money is being spent.**

## 9.5 Financial Reports

The initial release should provide:

### 9.5.1 Income Report

- Total income for a selected period.
- Income records.
- Income associated with work orders, when applicable.

### 9.5.2 Expense Report

- Total expenses for a selected period.
- Expense records.
- Expense breakdown by category.

### 9.5.3 Financial Summary

- Total income.
- Total expenses.
- Difference between income and expenses.

**The difference represents a basic financial balance, not necessarily the workshop's complete accounting profit.**

## 9.6 Business Rules

- Financial records must belong to a workshop.
- Only the administrator manages financial records in the initial release.
- Income and expenses must be recorded separately.
- Financial amounts must be validated.
- Financial records must preserve their historical information.
- Reports must use registered financial records.
- Financial reports must support date-based consultation.

## 9.7 Out of Scope

- Advanced accounting.
- Payroll management.
- Tax calculations and declarations.
- Electronic tax invoicing.
- SAT integration.
- Bank account integration.
- Automated payment processing.
- Advanced profitability analysis.

## 9.8 Expected Outcome

SAM provides the administrator with a basic financial overview of the workshop's income and expenses, helping improve expense control and administrative decisions.

---

# 10.  Warranty Management

## Objective

Define how SAM records, manages, and consults warranties associated with completed repairs.

The system must preserve warranty information and distinguish active warranties from expired ones.

## 10.1 Preconditions

- A work order must exist.
- The work order must have reached the Delivered status.
- The completed repair must be eligible for a warranty, when applicable.

## 10.2 Warranty Registration

The administrator may register a warranty after completing and delivering a vehicle.

Each warranty record should include:

- Associated work order.
- Customer.
- Vehicle.
- Covered repair or service.
- Warranty start date.
- Warranty expiration date or duration.
- Warranty conditions.
- Additional observations.

**Warranty duration and conditions must be configurable or defined according to workshop policy.**

## 10.3 Active Warranty Consultation

SAM should allow the administrator to consult active warranties.

The administrator should be able to search by:

- Customer.
- Vehicle.
- Work order.
- Warranty status.
- Active warranties must remain available for administrative consultation.

## 10.4 Warranty Expiration

When a warranty reaches its expiration date:

- SAM identifies the warranty as Expired.
- It is removed from the active warranty view.
- The historical warranty record remains stored.
- The administrator may consult it when reviewing the customer's service history.
- Expired warranties must not be physically deleted.

## 10.5 Historical Warranty Records

Warranty information must remain associated with:

- The original work order.
- The vehicle.
- The customer.
- The covered repairs.

**This allows the workshop to review previous warranty commitments even after expiration or vehicle ownership changes.**

## 10.6 Business Rules

- Warranties must be associated with completed and delivered work orders.
- Not every repair necessarily includes a warranty.
- Warranty conditions must be recorded.
- Expired warranties must remain in the database.
- Expired warranties must not appear in the active warranty view.
- Historical warranty records must remain accessible.
- Warranty duration and coverage rules are still to be defined.

## 10.7 Out of Scope

- Automatic warranty claim approval.
- Customer-facing warranty portal. 
- Automatic customer notifications.
- Supplier or manufacturer warranty integrations.
- Complex warranty claim management.

## 10.8 Expected Outcome

SAM provides a reliable record of workshop warranties and allows the administrator to distinguish active commitments from historical ones.

---

# 11. Reports and Historical Records

## Objective

Define how SAM presents operational, financial, and historical information to help the administrator understand workshop activity.

The system should centralize relevant information without requiring the administrator to manually review every individual record.

## 11.1 Preconditions

- The workshop must have registered information in SAM.
- The administrator must have access to the workshop account.
- Reports must use existing system records.

## 11.2 Operational Reports

SAM should provide information about workshop operations.

### 11.2.1 Work Order Summary
- Total work orders.
- Pending work orders.
- Work orders in progress.
- Paused work orders.
- Completed work orders.
- Delivered work orders.

## 11.2.2 Work Order History
- Work order identification.
- Customer.
- Vehicle.
- Authorized repairs.
- Assigned personnel.
- Current or final status.
- Creation and delivery dates.

## 11.2.3 Vehicle Service History

The administrator may consult a vehicle's historical information, including:

- Diagnostics.
- Quotations.
- Work orders.
- Completed repairs.
- Warranties.

**Historical information must remain associated with the vehicle even if its owner changes.**

## 11.3 Financial Reports

SAM should provide access to the financial reports defined in Financial Management:

- Income reports.
- Expense reports.
- Financial summaries.
- Expense category breakdowns.

**Reports must support date-based filtering.**

## 11.4 Inventory Reports

The administrator should be able to consult basic inventory information:

- Current stock.
- Low stock items.
- Inventory movements.
- Stock increases and decreases.
- Advanced inventory analytics are not included in the initial release.

## 11.5 Search and Filtering

SAM should provide search and filtering options to help the administrator find historical information.

Proposed filters include:

- Date range.
- Customer.
- Vehicle.
- Work order status.
- Assigned personnel.
- Financial category.
- Inventory item.

**Available filters will depend on the report being consulted.**

## 11.6 Historical Data Preservation

SAM must preserve important records even when they are no longer active.

Examples include:

- Delivered work orders.
- Rejected quotations.
- Expired quotations.
- Previous diagnostics.
- Expired warranties.
- Previous vehicle ownership information.
- Historical inventory movements.
- Financial transactions.

**Historical records should remain available for administrative consultation.**

## 11.7 Business Rules

- Reports must use existing workshop data.
- Information must be isolated by workshop.
- Historical records must not be physically deleted as part of normal status changes.
- Reports must reflect the current state of the underlying records.
- Financial reports must use registered income and expenses.
- Vehicle history must remain available after ownership changes.
- Only the administrator accesses reports in the initial release.

## 11.8 Out of Scope

- Advanced business intelligence.
- Predictive analytics.
- AI-generated business recommendations.
- Automated financial forecasting.
- Custom report builder.
- External accounting integrations.
- Customer-facing reports.

## 11.9 Expected Outcome

SAM provides a centralized view of workshop activity, financial information, inventory status, and historical records, allowing the administrator to make better-informed decisions.

---

### Notes:
- Out of Scope sections are possible future releases.
- Updates to be released soon.