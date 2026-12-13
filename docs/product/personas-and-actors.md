# NEXUS — Personas and Actors

**Document:** Product discovery  
**Phase:** 0 — Product Definition & Domain Discovery  
**Status:** Draft  
**Last updated:** 2026-12-11

---

## 1. Purpose

This document identifies the people, organizations, external systems, and automated processes that interact with NEXUS.

It distinguishes:

- **Personas:** Representative user types, described by their goals, needs, and responsibilities.
- **Actors:** Any human user, external system, or automated process that interacts with NEXUS.

Related documents: [Business Goals & Expected Outcomes](./business-goals-and-expected-outcomes.md).

This document is an initial product-design artifact. It does not, by itself, define final authorization rules or prove that every listed capability has been implemented.

## 2. Product Context

NEXUS is an educational financial-infrastructure platform designed to demonstrate payment processing, double-entry ledger accounting, refunds, merchant settlements, and reconciliation.

The first release uses synthetic data and a simulated payment provider. It does not process real funds or real card data and must not be presented as a certified or production-regulated payment platform.

## 3. Personas

### 3.1 Merchant Owner

**Summary:** The primary business representative responsible for managing their merchant organization on NEXUS. The Merchant Owner oversees merchant onboarding, organization users, and business payment activity.

**Goals**
- Register and maintain the merchant organization's account.
- Complete merchant onboarding and monitor its verification or approval status.
- Initiate payment requests for customers.
- Monitor payment outcomes and access transaction history.
- Track collected amounts, refunds, fees, and pending or completed settlements.
- Invite, manage, and assign roles to organization users, such as Finance Managers.
- Maintain control over access to the merchant organization's data and operations.

**Responsibilities**
- Provide accurate business, legal, and contact information during onboarding.
- Maintain the merchant organization's profile and relevant business information.
- Invite new users and manage their organization membership.
- Assign and update user roles according to the platform's permission model.
- Activate, deactivate, or revoke access for organization users, where permitted.
- Initiate or review payment activity.
- Monitor financial activity and investigate transactions that appear incorrect.
- Ensure that organization users have appropriate access to merchant resources.

**Typical journeys**
- Submit merchant onboarding information.
- Monitor merchant account approval and activation status.
- Update merchant organization details.
- Invite a Finance Manager or another organization user.
- Assign or change a user's role.
- Deactivate a user or revoke their organization access.
- Create a simulated payment.
- Review payment details, statuses, and transaction history.
- Review refunds, fees, and settlement summaries.

**Needs**
- A clear onboarding process with transparent approval statuses.
- Simple organization and user management.
- Clear role and permission boundaries.
- Clear payment statuses and actionable error messages.
- Reliable and traceable transaction history.
- Protection against duplicate payment submissions.
- Visibility into financial activity, including refunds and settlements.
- Strict isolation of their organization's data from other merchants.
- Audit history for important organization and user-management actions.

### 3.2 Merchant Finance Manager

**Summary:** A finance-focused user responsible for monitoring the merchant's financial activity.

**Goals**
- Understand the relationship between payments, refunds, fees, and settlements.
- Review financial reports and transaction records.
- Identify transactions that require investigation.
- Confirm which amounts have been settled.

**Responsibilities**
- Review payment and refund records.
- Review settlement statements.
- Investigate discrepancies and missing records.
- Export or prepare financial information, if that feature is included in the release.

**Typical journeys**
- Filter payments by date, status, or reference.
- Inspect a payment and its related ledger activity.
- Review refunds associated with a payment.
- Compare expected settlement amounts with settlement results.

**Needs**
- Traceability from business transaction to financial records.
- Consistent currency and amount presentation.
- Clear distinction between payment completion and settlement.
- Read-only access to financial information unless explicitly granted additional permissions.

### 3.3 Platform Administrator

**Summary:** An internal NEXUS operator responsible for platform-level administration.

**Goals**
- Keep the platform usable and correctly configured.
- Manage merchant onboarding and account status.
- Investigate operational issues.
- Control administrative access.

**Responsibilities**
- Review merchant applications.
- Approve, reject, suspend, or reactivate merchant accounts according to defined rules.
- Manage platform-level users and roles.
- Review operational records and audit history.
- Escalate financial discrepancies rather than altering posted accounting records.

**Typical journeys**
- Review a merchant application.
- Approve or reject onboarding.
- Suspend a merchant account when required.
- Inspect an operational incident.
- Review an audit trail.

**Needs**
- Strong authentication and role-based access control.
- Auditable administrative actions.
- Clear separation between platform administration and financial operations.
- No ability to silently modify immutable posted ledger entries.

### 3.4 Finance / Reconciliation Operator

**Summary:** An internal finance operations user responsible for checking whether financial records agree.

**Goals**
- Compare internal payment and ledger records with provider and settlement records.
- Identify missing, duplicated, or mismatched transactions.
- Track discrepancies through investigation and resolution.

**Responsibilities**
- Run or review reconciliation jobs.
- Inspect unmatched records.
- Classify and investigate discrepancies.
- Record resolution details.
- Escalate issues that require authorized intervention.

**Typical journeys**
- Start or review a reconciliation run.
- Inspect matched and unmatched records.
- Investigate an amount, currency, or reference mismatch.
- Record a resolution and supporting explanation.

**Needs**
- Traceable source references.
- Repeatable reconciliation runs.
- Clear discrepancy categories and statuses.
- Access to relevant records without permission to rewrite historical ledger postings.

### 3.5 Support / Operations Agent

**Summary:** A support user who investigates merchant or payment issues without having unrestricted financial privileges.

**Goals**
- Understand why a payment or merchant operation failed.
- Respond to merchant questions.
- Escalate issues to administrators or finance operators.

**Responsibilities**
- Search for transactions using permitted identifiers.
- Review operational statuses and error details.
- Record investigation notes.
- Escalate sensitive or financial issues to the correct team.

**Typical journeys**
- Search for a payment.
- Inspect its lifecycle and provider response summary.
- Explain a declined or timed-out operation.
- Escalate a suspected reconciliation discrepancy.

**Needs**
- Searchable operational history.
- Useful, non-sensitive error information.
- Read-only access by default.
- No access to secrets, credentials, or raw payment-card data.

## 4. Actors

An actor is an entity that interacts with the system. An actor may be a human user, an external system, or an automated process. A persona describes a user type; an actor describes the role participating in a particular interaction.

### 4.1 Human actors

| Actor | Related persona | Main interactions | Initial access expectation |
|---|---|---|---|
| Merchant user | Merchant Owner | Manage merchant profile; initiate and inspect payments | Restricted to their merchant organization |
| Merchant finance user | Merchant Finance Manager | Inspect payments, refunds, and settlement information | Merchant-scoped financial read access |
| Platform administrator | Platform Administrator | Review onboarding; manage merchant status and platform users | Privileged administrative access with audit logging |
| Reconciliation operator | Finance / Reconciliation Operator | Run and inspect reconciliation; investigate discrepancies | Financial operations access, separated from ledger mutation |
| Support agent | Support / Operations Agent | Search and inspect operational records; add investigation notes | Limited support access, read-only by default |

A single person may hold more than one role in a small demonstration environment, but permissions should still be granted by role and organization scope rather than assumed from a person's job title.

### 4.2 External system actors

| Actor | Description | Interactions with NEXUS | Important considerations |
|---|---|---|---|
| Payment Provider Simulator | Simulates an external payment provider | Receives authorization/capture requests and returns approved, declined, or failed outcomes | Must support deterministic scenarios for tests, including timeouts and duplicate responses |
| Merchant Client / Demo Application | A simulated merchant integration or frontend client | Calls NEXUS APIs to create and inspect payment operations | Treat all client input as untrusted; server-side validation is authoritative |
| Identity Provider (if externalized) | Provides authentication or identity services | Authenticates users and may issue identity tokens | Validate token issuer, audience, expiry, and relevant claims |

The first release may implement the identity provider internally rather than integrating a separate external identity system. Record the actual choice in an architecture decision record.

### 4.3 Automated actors and processes

| Actor / process | Trigger | Responsibility | Expected behavior |
|---|---|---|---|
| Payment Processing Worker | Payment command or queued work | Advances payment processing by coordinating the required domain operations | Must handle retries and duplicate delivery safely |
| Ledger Posting Handler | A qualifying financial event | Creates balanced ledger postings | Must enforce accounting invariants and prevent duplicate posting |
| Settlement Scheduler | Configured schedule or manual trigger | Identifies eligible transactions and initiates settlement processing | Must be repeatable and safe to retry |
| Settlement Worker | Settlement work becomes available | Calculates and records settlement results | Must preserve traceability to the underlying transactions |
| Reconciliation Engine | Scheduled or manual reconciliation run | Compares internal records with simulated provider/settlement records | Must identify matched, unmatched, and mismatched records |
| Outbox Publisher | Unpublished outbox records are available | Publishes committed domain events to the message broker | Must tolerate retries; consumers must be idempotent |
| Event Consumers | Relevant events arrive | Update their own projections or trigger downstream workflows | Must tolerate duplicate and out-of-order events where applicable |
| Observability / Alerting System | Metrics, logs, or traces meet configured conditions | Reports operational health and failures | Must not expose secrets or sensitive payment data |

These are logical actors/processes. They do not necessarily need to be separate deployable microservices. Deployment boundaries are an architectural decision to be made after domain responsibilities and operational needs are understood.

## 5. Actor-to-Capability Overview

| Capability | Primary human actor | Supporting actor / process |
|---|---|---|
| Merchant onboarding | Merchant Owner, Platform Administrator | Identity and notification processes, if included |
| Payment initiation | Merchant user | Merchant Client, Payment Provider Simulator, Payment Processing Worker |
| Payment authorization / capture | Merchant user (initiates) | Payment Processing Worker, Payment Provider Simulator |
| Ledger posting | No direct end-user action in the normal flow | Ledger Posting Handler |
| Refund request | Merchant user or authorized finance user | Payment Processing Worker, Payment Provider Simulator, Ledger Posting Handler |
| Settlement | Finance Operator (reviews) | Settlement Scheduler, Settlement Worker |
| Reconciliation | Reconciliation Operator | Reconciliation Engine, simulated provider data source |
| Operational investigation | Support Agent, Platform Administrator | Logs, metrics, traces, audit records |

## 6. Key Access and Trust Principles

These are initial product and security principles. Detailed authorization policies will be specified separately.

1. **Tenant isolation:** Merchant users must only access data belonging to their own merchant organization.
2. **Least privilege:** Users receive only the permissions required for their responsibilities.
3. **Server-side authority:** The backend is authoritative for business rules, payment state transitions, and authorization decisions. The browser is not authoritative.
4. **Auditability:** Sensitive administrative and financial operations must leave an attributable audit trail.
5. **Ledger integrity:** Normal user and support workflows must not edit or delete posted ledger entries. Corrections should use explicit compensating entries or other formally defined accounting operations.
6. **Sensitive-data minimization:** Use synthetic data. Do not store real card data, credentials, or secrets in application logs or documentation.
7. **Separation of duties:** Merchant administration, support, reconciliation, and ledger responsibilities should be separated where appropriate.

## 7. Assumptions and Open Questions

The following assumptions need confirmation during product definition:

- The first release is a single-platform educational simulation, not a live payment service.
- Each merchant belongs to a distinct tenant boundary.
- Merchant users may have different roles within the same merchant organization.
- The payment provider is simulated and can produce deterministic success, decline, timeout, and failure scenarios.
- Settlement and reconciliation use generated or synthetic provider data.
- Automated processes may run asynchronously through a message broker.
- Administrative actions and financial operations require auditability.

Questions to resolve:

- ~~Can a merchant owner invite and manage additional merchant users in the first release?~~ **Resolved:** A Merchant Owner manages authorized users within their own organization as a first-release P0 capability (see [`business-goals-and-expected-outcomes.md`](./business-goals-and-expected-outcomes.md), BG-04).
- Is merchant onboarding approval always manual, or can some applications be automatically accepted?
- Which roles may initiate refunds, and are approval limits required? This question is tracked here as the canonical source.
- Can a reconciliation operator resolve a discrepancy, or only record a proposed resolution?
- Will support agents see full payment details or only a redacted operational view?
- Will authentication be handled by an internal identity service or an external identity provider?

Do not silently treat these open questions as implemented requirements. Resolve them in the product requirements and authorization design.

## 8. Out of Scope for the First Release

Unless the product scope is deliberately changed, the following are excluded:

- Real payment processing and movement of real funds.
- Storage or processing of real payment-card data.
- Real bank integrations and real payout execution.
- Claims of PCI DSS, banking, or other regulatory certification.
- Production merchant underwriting or real-world KYC verification.
- Unrestricted manual editing of posted ledger entries.

## 9. Review Checklist

- [ ] Every important user type has a clear goal and responsibility.
- [ ] Human, external-system, and automated actors are distinguished.
- [ ] Each first-release capability has an identified primary actor or process.
- [ ] Merchant tenant boundaries are understood.
- [ ] Initial access expectations are documented.
- [ ] Security and trust assumptions are explicit.
- [ ] Open questions are assigned for resolution.
- [ ] Personas and actors align with the product requirements, use cases, and context map.

## 10. Change History

| Date | Change |
|---|---|
| 2026-12-11 | Initial personas and actors draft created for Phase 0. |
