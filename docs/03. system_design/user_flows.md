# SAM — User Flows

**Document:** User Flows  
**Version:** 0.1  
**Status:** In Progress

This document describes the main workflows within SAM, including user actions, system responses, alternative paths, and possible errors.

The purpose is to define how the system should behave before starting implementation.

---

# 1. Authentication and Workshop Access

## 1.1 Overview

SAM uses a single account per workshop in its initial release.

The account belongs to the workshop rather than to an individual person. The workshop owner is registered as the responsible person, while the account credentials are shared by authorized workshop personnel, such as the owner and receptionist.

Individual user profiles and permissions are planned for future releases.

## 1.2 Workshop Registration

### Required Information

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

### Main Flow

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

### Alternative Flows and Errors

- **Missing information:** The system identifies incomplete required fields and requests corrections.
- **Invalid information:** The system displays validation messages.
- **Duplicate credentials:** The system prevents registration if the username or login email is already associated with an account.
- **Duplicate workshop:** The system prevents registration if the workshop is identified as already registered.
- **Password mismatch:** The system requests matching passwords.
- **Registration failure:** The system displays an error and does not create an incomplete account.

## 1.3 Login

### Main Flow

1. The user opens the SAM login page.
2. The user enters the workshop username or login email.
3. The user enters the account password.
4. The system validates the credentials.
5. The system establishes an authenticated session.
6. The system redirects the user to the workshop dashboard.

### Alternative Flows and Errors

- **Incorrect credentials:** The system displays an authentication error.
- **Empty fields:** The system requests the missing information.
- **Inactive or disabled account:** The system denies access and displays an appropriate message.
- **Authentication service failure:** The system informs the user that login is temporarily unavailable.

## 1.4 Workshop Access

After successful authentication:

1. The system identifies the workshop associated with the account.
2. The system loads the workshop information.
3. The system displays the workshop dashboard.
4. The user can access the available administrative modules.

All workshop records must remain associated with their corresponding workshop account.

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

### Main Flow

1. The administrator opens the Customer Management module.
2. The administrator selects the option to register a new customer.
3. The system displays the customer registration form.
4. The administrator enters the customer's information.
5. The system validates the required fields.
6. The system checks for possible existing customer records.
7. If no duplicate is identified, the system saves the customer record.
8. The system confirms successful registration.

### Alternative Flows and Errors

- **Missing information:** The system identifies incomplete required fields.
- **Invalid information:** The system displays validation messages.
- **Possible duplicate customer:** The system warns the administrator if a similar customer record already exists.
- **Registration failure:** The system displays an error and does not save an incomplete record.

## 2.3 Customer Search and Consultation

### Main Flow

1. The administrator opens the Customer Management module.
2. The administrator enters a search term, such as the customer's name or phone number.
3. The system searches the workshop's customer records.
4. The system displays matching results.
5. The administrator selects a customer.
6. The system displays the customer's information and associated vehicle records.
7. The administrator can access the customer's service history.

### Alternative Flows

- **No matching results:** The system informs the administrator that no customers were found.
- **Incomplete search:** The system allows the administrator to modify the search criteria.

## 2.4 Customer Information Update

### Main Flow

1. The administrator searches for and selects a customer.
2. The administrator selects the option to edit customer information.
3. The system displays the existing customer information.
4. The administrator modifies the necessary fields.
5. The system validates the changes.
6. The system saves the updated information.
7. The system confirms successful modification.

### Alternative Flows and Errors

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

## 3. Vehicle Management

### Overview

This flow describes how workshop administrators register, identify, search, and manage customer vehicles.

Each vehicle must be associated with a customer, while preserving its service history independently of ownership changes.

### Vehicle Registration

The system must allow administrators to register vehicles using the following information:

- Make (required).
- Model (required).
- Year (required).
- VIN (optional, when unavailable or unreadable).
- License plate (to be defined).
- Color (optional).
- Mileage (to be defined).
- Associated customer (required).

### Vehicle Identification

**Primary identification: VIN**

- The VIN is the primary vehicle identifier.
- When available, it must be used to identify the vehicle and detect duplicate registrations.
- The system must prevent the same VIN from being assigned to multiple vehicle records.

**Alternative identification**

When the VIN is unavailable or unreadable, the system must allow administrators to identify and register the vehicle using a combination of:

- Customer's full name.
- Customer's phone number.
- Vehicle make.
- Vehicle model.
- License plate.

This alternative combination should help identify potential matches. However, it must not be treated as definitive proof that two records represent the same vehicle.

The system should warn administrators about possible duplicate records and allow them to verify the information.

### Customer-Vehicle Relationship

- A customer can be associated with multiple vehicles.
- Each vehicle must have an associated current owner.
- Vehicle records must remain independent of customer records.
- A vehicle's service history must remain associated with the vehicle, not exclusively with its current owner.

### Ownership Changes

When a vehicle changes ownership:

1. The administrator locates the vehicle record.
2. The administrator selects the option to change its owner.
3. The administrator searches for the new customer or registers a new one.
4. The administrator confirms the ownership change.
5. The system updates the vehicle's current owner.
6. The system preserves the previous ownership information and historical records.

### Ownership History

The system must preserve ownership history, including:

- Previous owner's information.
- New owner's information.
- Ownership start date.
- Ownership end date.

This information will allow administrators to identify who owned the vehicle when a particular service or work order was registered.

### Service History Preservation

A vehicle's historical records must remain available after an ownership change.

For example, if a customer sells a vehicle to another customer, the system must preserve all previous diagnostics, quotations, work orders, services, and warranties associated with that vehicle.

Historical records should retain their original customer association, allowing administrators to distinguish services performed under previous ownership from those performed under current ownership.

### Initial Release Limitations

- Vehicle management will be available only to authorized workshop administrators.
- Customer-facing vehicle management and history access are outside the initial release scope.
- Additional ownership management rules will be defined during the development of this flow.

## 4. Vehicle Intake and Diagnosis

### Overview

This flow describes how a vehicle is received by the workshop, inspected, diagnosed, and documented before any repair work order is created.

The initial vehicle intake is performed physically and outside SAM. Once the customer authorizes the diagnostic process, the workshop performs the necessary inspections and records the diagnostic information in SAM.

A diagnosis must be an independent record and must not depend on the creation of a work order.

### Physical Vehicle Intake

The initial vehicle intake is performed manually by workshop personnel.

During this stage:

- Customer information is collected.
- Vehicle information is collected.
- The customer's reported problem or requested service is recorded physically.
- The vehicle is prepared for inspection and diagnosis.

No vehicle intake record is created in SAM during this initial physical process.

### Diagnostic Authorization

Before performing the diagnostic process, the customer must authorize the diagnostic service.

- If the customer authorizes the diagnosis, the workshop proceeds with the inspection.
- If the customer rejects the diagnosis, no diagnostic record or work order is created in SAM.

The diagnostic service may be charged independently of any subsequent repair work.

### Vehicle Inspection

The workshop performs the necessary inspections to identify potential problems.

The diagnostic process may include:

- Visual inspection.
- Mechanical inspection.
- Electrical inspection.
- OBD-II scanner readings.

The inspections performed depend on the reported problem and the vehicle's condition.

### Diagnostic Checklist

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

### OBD-II Diagnostic Information

During the initial release, OBD-II scanner information will be entered manually by the administrator.

The system should allow administrators to record:

- Diagnostic trouble codes (DTCs).
- Scanner observations.
- Related findings.

Direct integration with OBD-II scanning devices may be considered for future releases.

### Diagnostic Report

After the inspection is completed, the administrator prepares a diagnostic report containing:

- Vehicle information.
- Diagnostic date.
- Inspection categories.
- Selected findings.
- Additional observations.
- OBD-II diagnostic codes, when applicable.
- Recommended repairs or services.

The diagnostic report must be stored independently and associated with the vehicle's historical records.

### Independent Diagnosis Records

Each diagnosis must have its own record and identifier, independent of any work order.

This allows SAM to preserve diagnostic information even when the customer decides not to proceed with the recommended repairs.

A diagnosis may exist without a corresponding quotation or work order.

### Customer Decision

After the diagnostic process is completed, the results and recommended repairs are presented to the customer.

**Accepts the proposed repairs**

- The administrator proceeds with quotation management.
- The diagnostic record remains associated with the vehicle.
- If the customer approves the quotation, a work order can be created.
- The work order must reference the corresponding diagnostic record.

**Rejects the proposed repairs**

- The customer is charged only for the diagnostic service.
- The diagnostic record remains stored in SAM.
- No repair work order is created.
- The vehicle retains its diagnostic history.

### Diagnostic Attachments and Photographic Evidence

Photographic evidence is planned as a future feature.

The system may eventually allow administrators to:

- Upload photographs related to a diagnosis.
- Associate photographs with specific diagnostic findings.
- Add descriptions or comments to uploaded images.
- View photographic evidence alongside the diagnostic report.

This functionality is not included in the initial release but should be considered during system design to support future expansion.

### Initial Release Limitations

- The initial physical vehicle intake is performed outside SAM.
- Diagnostic information is entered manually by the administrator.
- The checklist uses predefined categories and findings.
- OBD-II scanner integration is not included.
- Photographic attachments are planned for future releases.
- Custom checklist creation is outside the initial scope.
- Customer-facing diagnostic access is outside the initial release scope.

# Flow 5 — Quotation Management

**Status:** Approved  
**Version:** 1.0

## 1. Objective

Define how the workshop administrator creates, manages, presents, and processes quotations based on vehicle diagnoses.

The system must allow customers to authorize all or only selected repairs while maintaining accurate cost calculations and quotation records.

## 2. Preconditions

- A vehicle must have an existing diagnostic record.
- The diagnostic must contain the identified failures and recommended repairs.
- The customer and vehicle must already be registered in SAM.
- The administrator must have access to the workshop account.

## 3. Quotation Creation

The administrator creates a quotation using the information from the diagnostic record.

Each quotation must include:

### Workshop Information
- Workshop name.
- Business address.
- Contact information.

### Customer Information
- Customer name.
- Contact phone number.

### Vehicle Information
- Make.
- Model.
- Year.
- License plate, when available.

### Diagnostic Reference
- Associated diagnostic identification.
- Diagnostic date.
- Identified failures.
- Recommended repairs.

### Cost Breakdown

The quotation must provide a detailed breakdown of costs:

- Labor costs.
- Required parts and their individual prices.
- Materials and their individual prices.
- Additional charges, when applicable.

Each identified failure must have its own associated repair items and costs.

## 4. Partial Repair Authorization

Customers may authorize all or only selected repairs.

The administrator uses checkboxes to identify which failures and corresponding repairs the customer authorizes.

SAM must:

- Display each failure separately.
- Associate its repair items and costs with that failure.
- Allow individual selection of the repairs authorized by the customer.
- Calculate the subtotal using only the selected repairs.
- Preserve the information about failures that were not authorized.

Only authorized repairs may be included in the resulting work order.

## 5. Quotation Summary

Every quotation must display:

- **Subtotal:** Sum of authorized labor, parts, and materials.
- **Diagnostic Fee:** Displayed separately.
- **Total:** Subtotal plus applicable additional charges.

If the diagnostic fee has already been paid, SAM must identify it as paid and exclude it from the outstanding amount. If it remains unpaid, it must be included in the amount due.

The quotation is an informational commercial document, not an electronic tax invoice.

## 6. Quotation Modification

- Each diagnostic may have one associated quotation.
- The administrator may modify the quotation while its status is Pending.
- Changes must update the corresponding costs and totals.
- SAM will maintain one current quotation rather than generating independent quotation versions.
- Once accepted, the quotation becomes locked against further modifications.

## 7. Quotation Statuses

SAM must support the following statuses:

| Status | Description |
|---|---|
| Pending | The quotation has been presented to the customer and is awaiting a response. |
| Accepted | The customer has authorized one or more repairs. |
| Rejected | The customer has declined the proposed repairs. |
| Expired | The quotation has exceeded its validity period. |

### 7.1 Accepted Quotations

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

### 7.2 Rejected Quotations

When the customer rejects the quotation:

- The administrator changes its status to Rejected.
- SAM optionally allows the administrator to record a rejection reason.
- An additional observation may also be entered.
- Neither field is mandatory.
- Norepair work order is created.

The quotation remains available as a historical record.

Suggested rejection reasons:

Cost is too high.

Customer decided not to proceed.

Customer will repair the vehicle elsewhere.

Other.

7.3 Expired Quotations

Each quotation has a validity period of seven days from its creation date.

If the customer does not respond within this period:

SAM automatically changes the quotation status to Expired.

The administrator receives an in-system notification.

The notification indicates that a new diagnosis is required if the customer wants to proceed.

The expired quotation can no longer be accepted or modified.

The previous quotation remains stored as a historical record.

A new diagnostic record and a new quotation must be created before proceeding with repairs after expiration.

Expired quotations must not be physically deleted from the database.

## 8. Historical Records

SAM must preserve quotation records and their relationships with:

Customers.

Vehicles.

Diagnostic records.

Authorized and unauthorized repairs.

Resulting work orders, when applicable.

Historical quotations must remain available for administrative consultation, even when rejected or expired.

## 9. Business Rules

A quotation must originate from an existing diagnostic record.

Each diagnostic may have only one associated quotation.

A quotation may be modified only while Pending.

A quotation must be locked after acceptance.

Customers may authorize individual failures and their associated repairs.

Only authorized repairs may be transferred to a work order.

Work order creation requires explicit administrator confirmation.

Canceling the confirmation modal must not create a work order.

Rejection reasons are optional.

Quotation validity is seven days.

Expired quotations require a new diagnosis before new repair authorization.

Historical quotations must be preserved.

Diagnostic fees must be clearly identified as paid or unpaid to prevent duplicate charges.

## 10. Out of Scope

The following features are not included in the initial release:

Automatic customer notifications.

Customer-facing quotation portals.

Electronic signatures.

Electronic tax invoicing.

Multiple quotation versions.

Automatic OBD-II scanner integration.

## 11. Expected Outcome

SAM provides a controlled quotation process that connects vehicle diagnoses with customer authorization and work order creation.

The system ensures that the workshop performs only authorized repairs, maintains accurate cost information, and preserves quotation history for future consultation.

