# Core User Journeys

## 1. Purpose

This document defines the primary user journeys supported by NEXUS.

A user journey describes how an actor interacts with the platform to achieve a specific business goal, including the main workflow, alternative scenarios, and expected outcomes.

These journeys establish the foundation for defining functional requirements, business rules, domain boundaries, and system architecture.

## 2. Actors

The following actors participate in the core NEXUS workflows:

- **Merchant Owner:** Manages the merchant account, payment operations, refunds, and settlement activities.
- **Merchant Staff:** Performs authorized operational activities on behalf of the merchant.
- **Platform Administrator:** Manages platform operations, merchant onboarding, and administrative activities.
- **Finance Operator:** Monitors financial operations, settlements, and reconciliation results.
- **Customer:** Initiates and completes payments and may request refunds through the merchant.

## 3. Core User Journeys

### 3.1 Merchant Onboarding and Account Activation

**Primary Actor:** Merchant Owner

**Goal:** Register a business on NEXUS and obtain an active merchant account.

**Preconditions:**
- The merchant owner has access to the platform.
- The business is not already registered.

**Trigger:**
- The merchant owner initiates the registration process.

**Main Flow:**
1. Merchant owner creates a user account.
2. Merchant owner provides the required business information.
3. Merchant owner submits the merchant onboarding application.
4. NEXUS validates the submitted information.
5. The application enters a pending review state.
6. Platform Administrator reviews the application.
7. Platform Administrator approves the application.
8. NEXUS activates the merchant account.
9. Merchant owner receives an activation notification.

**Alternative Flows:**
- Registration information is incomplete or invalid.
- Administrator requests additional information.
- Administrator rejects the application.
- Merchant application is already registered.

**Expected Outcome:**
- An approved merchant account is created and activated.
- The merchant owner can access merchant payment operations.

### 3.2 Merchant User Management

**Primary Actor:** Merchant Owner

**Goal:** Manage employees and control their access to merchant operations.

**Preconditions:**
- Merchant account is active.
- Merchant owner is authenticated.

**Trigger:**
- Merchant owner wants to invite or manage a staff member.

**Main Flow:**
1. Merchant owner accesses user management.
2. Merchant owner invites a staff member.
3. Merchant owner assigns an appropriate role and permissions.
4. NEXUS sends an invitation.
5. Staff member accepts the invitation and creates or accesses their account.
6. Staff member gains access according to assigned permissions.

**Alternative Flows:**
- Invitation expires.
- Invitation is rejected.
- Merchant owner changes staff permissions.
- Merchant owner suspends or removes a staff member.
- Unauthorized user attempts to access a restricted operation.

**Expected Outcome:**
- Merchant users have controlled access to the organization's operations.
- All privileged actions are attributable to the user who performed them.

### 3.3 Payment Initiation and Processing

**Primary Actors:** Merchant Owner, Merchant Staff, Customer

**Goal:** Allow a merchant to collect a payment from a customer.

**Preconditions:**
- Merchant account is active.
- Merchant user is authenticated and authorized.
- Merchant is allowed to initiate payments.

**Trigger:**
- Merchant creates a payment request for a customer.

**Main Flow:**
1. Merchant initiates a payment request.
2. Merchant provides the payment amount, currency, and relevant reference information.
3. NEXUS validates the payment request.
4. NEXUS creates a payment record with an initial status.
5. Customer completes the simulated payment.
6. Payment Service processes the payment outcome.
7. Payment status is updated according to the processing result.
8. NEXUS publishes the corresponding payment event.
9. Merchant receives the payment result.
10. Payment becomes available for subsequent financial processing.

**Alternative Flows:**
- Payment request contains invalid information.
- Customer abandons the payment.
- Payment is declined.
- Payment processing times out.
- Customer submits the payment request multiple times.
- Payment succeeds but downstream services are temporarily unavailable.

**Expected Outcome:**
- A payment record exists with an accurate processing status.
- Successful captured payments are eligible for ledger posting.
- Failed payments do not create incorrect financial records.
- Payment operations remain traceable throughout their lifecycle.

### 3.4 Ledger Posting and Financial Recording

**Primary Actor:** System (Ledger Service)

**Supporting Actor:** Merchant Owner

**Goal:** Record the financial impact of successful payment operations using double-entry accounting.

**Preconditions:**
- A payment has been successfully captured.
- The corresponding payment event is available for processing.

**Trigger:**
- Ledger Service receives a payment capture event.

**Main Flow:**
1. Ledger Service receives the payment event.
2. Ledger Service validates the event and its financial information.
3. Ledger Service verifies that the event has not already been processed.
4. Ledger Service determines the appropriate accounting entries.
5. Ledger Service creates a journal entry.
6. Ledger Service records the corresponding debit and credit entries.
7. Ledger Service verifies that total debits equal total credits.
8. Journal entry is committed and marked as posted.
9. Merchant financial records become available for reporting.

**Alternative Flows:**
- Duplicate payment event is received.
- Event contains invalid financial information.
- Journal entry does not satisfy accounting invariants.
- Database transaction fails.
- Ledger Service is temporarily unavailable.

**Expected Outcome:**
- Every successfully posted financial operation has a corresponding balanced journal entry.
- Duplicate events do not create duplicate financial postings.
- Posted accounting records remain immutable and traceable.
- Failed posting attempts can be safely retried.

### 3.5 Refund Processing

**Primary Actors:** Merchant Owner, Merchant Staff, Customer

**Goal:** Refund all or part of a previously captured payment.

**Preconditions:**
- Original payment has been successfully captured.
- Merchant user has refund permissions.
- Payment has a remaining refundable amount.

**Trigger:**
- Merchant initiates a refund request following a customer refund request.

**Main Flow:**
1. Merchant accesses the original payment.
2. Merchant initiates a refund request.
3. Merchant specifies the refund amount and reason.
4. Refund Service validates the original payment.
5. Refund Service verifies the remaining refundable amount.
6. Refund Service creates a refund operation.
7. The simulated payment provider processes the refund.
8. Refund status is updated.
9. NEXUS publishes the corresponding refund event.
10. Ledger Service records the financial impact of the refund.
11. Merchant receives the refund result.

**Alternative Flows:**
- Refund amount exceeds the remaining refundable amount.
- Original payment is not eligible for a refund.
- Duplicate refund request is received.
- Refund processing fails.
- Refund succeeds but ledger posting is delayed.
- Partial refunds are performed multiple times.

**Expected Outcome:**
- Refund operations are accurately tracked.
- Total refunded amounts never exceed the captured amount.
- Successful refunds are reflected in the ledger.
- Refund operations are traceable and idempotent.

### 3.6 Merchant Settlement

**Primary Actors:** Merchant Owner, Finance Operator

**Goal:** Calculate and process the amount payable to a merchant for eligible payment operations.

**Preconditions:**
- Merchant account is active.
- Eligible captured payments have been recorded in the ledger.
- Settlement configuration and fee rules are available.

**Trigger:**
- A settlement cycle starts or an authorized operator initiates a settlement.

**Main Flow:**
1. Settlement Service identifies eligible payment transactions.
2. Settlement Service retrieves relevant financial records.
3. Settlement Service calculates the merchant's gross payable amount.
4. Applicable refunds, fees, and adjustments are considered.
5. Settlement Service calculates the net settlement amount.
6. NEXUS creates a settlement record.
7. Settlement is submitted for simulated payout processing.
8. Payout processing result is received.
9. Settlement status is updated.
10. Merchant can view settlement details and payout history.

**Alternative Flows:**
- No eligible transactions exist.
- Settlement calculation encounters inconsistent financial records.
- Payout processing fails.
- Settlement processing is interrupted.
- Duplicate settlement execution is attempted.
- Settlement requires manual review.

**Expected Outcome:**
- Eligible financial transactions are included in the appropriate settlement.
- Merchant payout amounts are accurately calculated.
- A transaction cannot be settled more than once.
- Settlement status and financial movements are traceable.

### 3.7 Financial Reconciliation

**Primary Actors:** Finance Operator, Platform Administrator

**Goal:** Verify that NEXUS internal financial records match external payment provider records.

**Preconditions:**
- Internal payment and ledger records are available.
- A simulated external payment provider report is available.

**Trigger:**
- Finance Operator initiates a reconciliation process or a scheduled reconciliation job starts.

**Main Flow:**
1. Finance Operator uploads or selects an external provider report.
2. Reconciliation Service retrieves relevant internal financial records.
3. Reconciliation Service normalizes the records.
4. The system matches internal transactions against external transactions.
5. The system identifies matching records.
6. The system identifies unmatched or inconsistent records.
7. Reconciliation results are generated.
8. Finance Operator reviews identified discrepancies.
9. Finance Operator investigates and records resolution actions.
10. Reconciliation run is finalized.

**Alternative Flows:**
- External report contains invalid records.
- Internal transaction is missing from the provider report.
- Provider transaction is missing from internal records.
- Transaction amounts or currencies do not match.
- Duplicate transactions exist in either dataset.
- Reconciliation process is interrupted.

**Expected Outcome:**
- Financial discrepancies are identified and classified.
- Matching transactions are verified.
- Unresolved discrepancies remain visible for investigation.
- Reconciliation results and resolution actions are auditable.

## 4. Cross-Journey Requirements

The following requirements apply across multiple user journeys.

### 4.1 Idempotency

Operations that may be retried must support idempotent processing to prevent duplicate financial effects.

### 4.2 Financial Integrity

All posted accounting entries must satisfy double-entry accounting rules.

Financial records must not be silently modified or deleted after posting.

### 4.3 Traceability and Auditability

Financial operations must maintain sufficient identifiers and historical information to trace their lifecycle across services.

### 4.4 Authorization

Users must only perform operations permitted by their assigned roles and organizational permissions.

### 4.5 Failure Recovery

Temporary service failures, message delivery failures, and processing interruptions must not result in lost or duplicated financial operations.

### 4.6 Consistency

The system must maintain critical financial invariants while supporting eventual consistency between independently operating services.

## 5. Scope Boundaries

The initial NEXUS release focuses on simulated financial operations.

The following are included:

- Merchant onboarding and activation.
- Merchant user and permission management.
- Simulated payment processing.
- Double-entry ledger posting.
- Full and partial refunds.
- Merchant settlement calculations and simulated payouts.
- Financial reconciliation using simulated provider reports.
- Financial operation history and auditability.

The following are outside the initial scope:

- Real payment gateway integrations.
- Real bank transfers and payouts.
- Actual card processing and sensitive card data storage.
- Real banking integrations.
- Regulatory licensing and production financial operations.

## 6. Relationship with Other Product Documents

This document establishes the business workflows that guide the remaining product and engineering specifications.

- **Product Vision:** Defines the overall purpose and direction of NEXUS.
- **Business Goals:** Defines the expected business outcomes.
- **Personas and Actors:** Defines the users and external actors interacting with NEXUS.
- **Functional Requirements:** Defines the detailed system capabilities required to support these journeys.
- **Non-Functional Requirements:** Defines quality attributes and system constraints.
- **Business Rules:** Defines the financial and operational rules governing the workflows.
- **Domain Design:** Translates business workflows into domain concepts, responsibilities, and boundaries.
- **Architecture:** Defines how system components collaborate to implement these workflows.
