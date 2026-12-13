# NEXUS — Business Goals & Expected Outcomes

**Document:** Product discovery  
**Phase:** 0 — Product Definition & Domain Discovery  
**Status:** Draft  
**Last updated:** 2026-12-11

---

## 1. Purpose

This document defines why NEXUS is being built, what value it should provide, and how success will be evaluated.

It distinguishes four concepts:

- **Business goals:** What NEXUS intends to achieve.
- **Product capabilities:** What the platform needs to do to support those goals.
- **Expected outcomes:** The observable results of achieving those goals.
- **Success measures:** Evidence used to verify whether the expected outcomes have been achieved.

NEXUS is an educational financial-infrastructure platform and engineering portfolio project. Its purpose is to demonstrate sound financial-domain modeling, distributed-systems engineering, and software architecture.

It is not a live payment business.

## 2. Product Vision

Build a modular, distributed financial-infrastructure platform that demonstrates how merchant payment operations can be processed, recorded, settled, and reconciled reliably.

NEXUS should provide an end-to-end simulated financial workflow, from merchant onboarding and payment initiation through ledger posting, refunds, settlement, and reconciliation.

The platform should make financial operations traceable and enforce accounting and payment invariants while remaining understandable, testable, observable, and resilient to expected failures.

## 3. Business Goals

### BG-01 — Provide a Complete Simulated Merchant Payment Lifecycle

**Goal:** Allow merchants to complete the main payment-related business journeys through one coherent platform.

**Why it matters:**

Payment initiation alone does not demonstrate the complete financial lifecycle. The platform must also represent the financial consequences of payments, refunds, and settlements.

**Required capabilities:**
- Merchant onboarding and account status management.
- Payment initiation and processing through a simulated provider.
- Payment authorization and capture, where applicable.
- Refund initiation and tracking.
- Financial ledger posting.
- Settlement calculation and recording.
- Reconciliation of internal records against simulated provider or settlement records.

**Expected outcomes:**
- A merchant can be onboarded and become eligible to use the simulated payment functionality.
- A payment can progress through valid states and reach a clearly defined terminal outcome.
- Successful financial operations produce corresponding ledger records.
- Refunds are represented as explicit financial operations without rewriting the original payment history.
- Eligible transactions can be included in a settlement.
- Reconciliation can identify matched and discrepant records.

**Success measures:**
- All agreed first-release journeys have documented acceptance criteria.
- Each in-scope journey has passing automated acceptance tests.
- A reviewer can trace a simulated payment from initiation to its resulting ledger and settlement records.

### BG-02 — Preserve Financial Correctness and Ledger Integrity

**Goal:** Ensure that financial records are accurate, consistent, traceable, and protected from invalid modification.

**Why it matters:**

A financial platform must not rely only on successful API responses. It must preserve accounting rules and provide a reliable record of financial activity.

**Required capabilities and rules:**
- Represent monetary amounts using integer minor units.
- Associate every monetary amount with an explicit currency.
- Prevent mixed currencies within a single journal.
- Require every posted journal to balance: total debits must equal total credits.
- Make posted journal entries immutable.
- Correct posted financial activity through explicit compensating entries rather than editing historical postings.
- Maintain references linking business operations to their ledger postings.

**Expected outcomes:**
- Invalid or unbalanced journals cannot be posted.
- Duplicate processing cannot create duplicate financial postings for the same business operation.
- Every posted journal can be traced to its originating business event or operation.
- Financial corrections preserve the original audit history.

**Success measures:**
- Automated tests cover every defined ledger invariant.
- Tests demonstrate that duplicate events do not create duplicate postings.
- Tests demonstrate that posted journals cannot be modified or deleted through normal application operations.
- Ledger entries can be traced back to their related payment, refund, or other financial operation.

### BG-03 — Make Payment Operations Safe Under Retries and Failures

**Goal:** Ensure that repeated requests, message redelivery, timeouts, and partial failures do not produce incorrect business or financial results.

**Why it matters:**

Distributed systems can deliver messages more than once, lose responses, or experience temporary service failures. NEXUS must handle these situations explicitly.

**Required capabilities:**
- Idempotency for operations that may be retried.
- Defined timeout and retry behavior.
- Transactional outbox for reliable event publication.
- Idempotent event consumers and duplicate-event handling.
- Explicit payment and refund state transitions.
- Recovery and compensation strategies for multi-step workflows.
- Correlation identifiers for tracing operations across services.

**Expected outcomes:**
- Retrying an operation with the same idempotency key does not create a second business operation.
- Duplicate event delivery does not duplicate financial effects.
- A timeout produces a defined and recoverable state rather than an ambiguous success assumption.
- Partial workflow failures can be detected and handled.
- Operators can trace a business operation across the relevant services.

**Success measures:**
- Automated tests simulate duplicate requests and duplicate event delivery.
- Integration tests cover timeouts, retry exhaustion, and downstream service failures.
- Failure-injection tests verify that financial invariants remain intact.
- Logs and traces allow a reviewer to follow a payment across service boundaries.

### BG-04 — Provide Merchant Organization and Access Management

**Goal:** Allow merchant organizations to manage their users while ensuring that each user can access only the resources permitted by their role and organization membership.

**Why it matters:**

Merchant data is tenant-specific. Incorrect access boundaries can expose one merchant's information to another merchant.

**Required capabilities:**
- Merchant organization records and lifecycle states.
- User membership within a merchant organization.
- Role and permission management.
- Invitation, activation, deactivation, and access revocation workflows.
- Platform-level administrative controls.
- Audit records for sensitive access and organization-management actions.

**Expected outcomes:**
- A Merchant Owner can manage authorized users within their organization.
- Merchant users cannot access another merchant's data.
- Administrative actions are attributable and auditable.
- Deactivated or unauthorized users cannot continue accessing protected resources.

**Success measures:**
- Authorization tests cover allowed and denied actions for each defined role.
- Tenant-isolation tests verify that one merchant cannot retrieve another merchant's records.
- Tests verify that revoked access is rejected.
- Sensitive administrative actions produce audit records.

### BG-05 — Make Settlement and Reconciliation Explainable

**Goal:** Provide a traceable way to determine what amounts are due to merchants and whether internal financial records agree with simulated external records.

**Why it matters:**

A successful payment does not necessarily mean that the corresponding amount has been settled. The platform must distinguish payment processing from settlement and reconciliation.

**Required capabilities:**
- Defined settlement eligibility rules.
- Settlement calculation, including applicable fees and adjustments.
- Settlement records with references to included transactions.
- Synthetic provider or settlement statements.
- Reconciliation runs and discrepancy classifications.
- Investigation and resolution records for discrepancies.

**Expected outcomes:**
- Eligible transactions can be grouped into settlements according to defined rules.
- Settlement totals can be explained using their underlying transactions, fees, and adjustments.
- Reconciliation identifies matched, unmatched, duplicated, or mismatched records.
- Discrepancies can be investigated without silently changing historical financial records.

**Success measures:**
- Tests cover settlement eligibility, calculation, and exclusion rules.
- Tests cover matching and discrepancy detection.
- Every settlement total can be traced to its component records.
- Reconciliation results are reproducible for the same input data and rules.

### BG-06 — Demonstrate Maintainable Domain and Service Boundaries

**Goal:** Organize the platform around cohesive business capabilities, with clear ownership of domain logic and data.

**Why it matters:**

The project should demonstrate deliberate architecture rather than splitting code into services without clear reasons.

**Required capabilities:**
- Explicit bounded contexts and domain models.
- Clear service responsibilities and data ownership.
- Documented inter-service contracts and events.
- Versioned architecture decisions.
- Independent tests for domain behavior and service integration.
- Controlled handling of cross-service workflows.

**Expected outcomes:**
- Each service has a clearly stated responsibility and authoritative data ownership.
- Business rules live in the appropriate domain boundary.
- Service interactions are explicit and documented.
- Architectural changes and trade-offs can be understood by another engineer.

**Success measures:**
- Every service has a responsibility and ownership description.
- Important architectural decisions have Architecture Decision Records (ADRs).
- Domain tests verify business rules without requiring infrastructure.
- Integration and contract tests verify important service boundaries.

### BG-07 — Make System Behavior Observable and Operationally Understandable

**Goal:** Make it possible to understand system health, investigate failures, and follow important business operations across the platform.

**Why it matters:**

A distributed system is difficult to operate if logs, metrics, and traces cannot connect events across service boundaries.

**Required capabilities:**
- Structured application logs.
- Correlation and trace identifiers.
- Distributed tracing.
- Service and business metrics.
- Health and readiness checks.
- Dashboards and actionable alerts for important failure conditions.
- Redaction of secrets and sensitive data.

**Expected outcomes:**
- Engineers can trace a payment across the services involved in its processing.
- Important service failures and processing delays are visible.
- Operators can distinguish business failures from infrastructure failures.
- Observability data does not expose secrets or real payment-card data.

**Success measures:**
- A sample end-to-end trace can be inspected across relevant services.
- Dashboards expose agreed service-health and business-processing metrics.
- Tests or reviews verify that sensitive values are not written to logs.
- Documented failure scenarios can be investigated using available telemetry.

### BG-08 — Demonstrate Performance and Resilience Through Evidence

**Goal:** Evaluate how the platform behaves under representative load and controlled failure conditions.

**Why it matters:**

Performance and scalability claims should be supported by reproducible measurements, not assumptions or unverified targets.

**Required capabilities:**
- A repeatable load-testing environment.
- Defined representative workloads.
- Measurements for latency, throughput, and error rates.
- Resource monitoring.
- Tests for dependency failures and recovery behavior.
- Documented test environment and workload assumptions.

**Expected outcomes:**
- The team can establish a measured baseline for important API operations.
- Performance bottlenecks can be identified and explained.
- The platform's behavior under load and failure is documented.
- Improvements can be compared against a previous baseline.

**Success measures:**
- Load-test reports include workload, environment, duration, throughput, latency percentiles, and error rate.
- Resilience tests record expected versus actual behavior.
- Performance claims in the README or portfolio are backed by reproducible results.

## 4. First-Release Goal Prioritization

The first release should prioritize correctness and a complete vertical business flow over implementing a large number of unrelated features.

| Priority | Goal | First-release emphasis |
|---|---|---|
| P0 | BG-01 — Complete simulated payment lifecycle | Merchant onboarding, simulated payment, ledger posting, refund, settlement, reconciliation |
| P0 | BG-02 — Financial correctness | Monetary representation, balanced journals, immutability, traceability |
| P0 | BG-03 — Safe retries and failures | Idempotency, duplicate handling, timeouts, outbox/inbox behavior |
| P0 | BG-04 — Merchant access management | Organization membership, role enforcement, tenant isolation |
| P1 | BG-05 — Explainable settlement and reconciliation | Traceable settlement calculation and discrepancy detection |
| P1 | BG-06 — Maintainable architecture | Bounded contexts, service ownership, contracts, ADRs |
| P1 | BG-07 — Observability | Structured logs, traces, core metrics, health checks |
| P1 | BG-08 — Performance and resilience evidence | Baseline load tests and selected failure-injection scenarios |

Priorities are planning guidance and may be adjusted when implementation risks become clearer.

A P0 goal is not considered complete merely because its API endpoint exists. Its business behavior and required invariants must be verified.

## 5. Non-Goals and Constraints

The following are explicitly outside the product's intended scope unless a future scope decision changes them:

- Processing real payments or moving real funds.
- Storing or processing real payment-card data.
- Connecting to real banks or executing real payouts.
- Claiming PCI DSS, banking, or other regulatory certification.
- Providing production merchant underwriting or real-world KYC verification.
- Making unsupported claims about production-scale throughput or availability.

All payment-provider interactions and financial data used in the project must be simulated or synthetic.

## 6. Cross-Goal Acceptance Principles

The following principles apply across all business goals:

1. **Business behavior must be testable:** Important requirements should have acceptance examples, including failure and rejection cases.
2. **Financial correctness takes precedence:** No performance optimization may weaken accounting invariants or financial traceability.
3. **Retries must be safe:** Retrying a command or redelivering an event must not create unintended duplicate business or financial effects.
4. **The backend is authoritative:** Client-side validation may improve user experience but cannot enforce business rules or resolve distributed concurrency.
5. **Data ownership must be explicit:** Each domain's authoritative data owner must be documented.
6. **Evidence must support claims:** Completion, performance, and resilience claims must be backed by tests, measurements, or inspectable implementation evidence.
7. **Actual implementation must be documented honestly:** Distinguish planned, implemented, and verified behavior.

## 7. Goal-to-Evidence Tracking

Update this table as NEXUS progresses. Link each item to the relevant tests, reports, diagrams, or implementation documentation.

| Goal ID | Evidence to collect | Evidence location | Status |
|---|---|---|---|
| BG-01 | End-to-end journey tests and payment lifecycle example | To be added | Planned |
| BG-02 | Ledger invariant tests and example journal | To be added | Planned |
| BG-03 | Idempotency, duplicate-event, timeout, and retry tests | To be added | Planned |
| BG-04 | Role authorization and tenant-isolation tests | To be added | Planned |
| BG-05 | Settlement calculation and reconciliation test reports | To be added | Planned |
| BG-06 | Context map, service ownership table, and ADRs | To be added | Planned |
| BG-07 | Distributed trace, dashboards, and logging review | To be added | Planned |
| BG-08 | Reproducible load-test and resilience reports | To be added | Planned |

## 8. Open Questions

Resolve these questions before treating the goals and measures as final:

- What exact payment lifecycle and payment states are required in the first release?
- Which fees, adjustments, and timing rules apply to the simulated settlement calculation?
- What source format will the reconciliation engine compare against: generated provider transactions, settlement files, or both?
- Which merchant roles may initiate refunds, and are approval limits needed? (Canonical tracking: [`personas-and-actors.md`](./personas-and-actors.md) §7.)
- Which failure scenarios are mandatory for the first release?
- What representative workload should be used for the initial performance baseline?
- Which metrics and latency percentiles should be reported?

Record decisions in the Product Requirements Document or relevant Architecture Decision Records.

## 9. Phase 0 Review Checklist

- [ ] Product vision is clear and consistent with the project scope.
- [ ] Each business goal explains why it matters.
- [ ] Each goal maps to concrete product capabilities.
- [ ] Expected outcomes are observable and testable.
- [ ] Success measures identify evidence rather than unsupported claims.
- [ ] First-release priorities are agreed.
- [ ] Non-goals and synthetic-data constraints are explicit.
- [ ] Open questions are tracked and assigned.
- [ ] Goals align with the personas, user journeys, domain model, and architecture.

## 10. Change History

| Date | Change |
|---|---|
| 2026-12-11 | Initial business goals and expected outcomes draft created for Phase 0. |
