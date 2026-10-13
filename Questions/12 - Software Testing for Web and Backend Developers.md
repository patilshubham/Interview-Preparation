# Software Testing for Web & Backend Developers — Interview Question Bank

**Purpose:** An interview-ready question bank covering testing fundamentals, test design, unit and integration testing, API and contract verification, browser testing, performance and security testing, distributed-system resilience, release confidence, and quality governance. Questions progress from fundamentals to architect-level decisions and emphasize practical reasoning over memorized definitions.

**How to use:** Difficulty markers indicate the expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions provide a realistic situation; code questions ask the candidate to inspect behavior and improve the test. Follow-up bullets are prompts for deeper discussion, not mandatory subquestions. This bank focuses on testing and quality practices; ASP.NET Core hosting, EF Core, identity, and broader web-platform topics may be covered in separate banks.

---

## Table of Contents

1. [Testing Fundamentals & Risk](#1-testing-fundamentals--risk)
2. [Test Qualities & Structure](#2-test-qualities--structure)
3. [Test Levels & Purposes](#3-test-levels--purposes)
4. [Unit Testing](#4-unit-testing)
5. [Integration & Database Testing](#5-integration--database-testing)
6. [API & Contract Testing](#6-api--contract-testing)
7. [Web UI, Browser E2E & Component Testing](#7-web-ui-browser-e2e--component-testing)
8. [Test Doubles](#8-test-doubles)
9. [Test Design Techniques & Test-First Practices](#9-test-design-techniques--test-first-practices)
10. [Test Data & Environment Management](#10-test-data--environment-management)
11. [CI Test Execution & Test Suite Performance](#11-ci-test-execution--test-suite-performance)
12. [Performance Testing & Analysis](#12-performance-testing--analysis)
13. [Security Testing](#13-security-testing)
14. [Concurrency & Distributed-System Testing](#14-concurrency--distributed-system-testing)
15. [Resilience, Chaos & Disaster-Recovery Testing](#15-resilience-chaos--disaster-recovery-testing)
16. [Production Verification & Release Confidence](#16-production-verification--release-confidence)
17. [.NET & ASP.NET Core Testing](#17-net--aspnet-core-testing)
18. [Flaky Test Engineering](#18-flaky-test-engineering)
19. [Test Architecture, Metrics & Governance](#19-test-architecture-metrics--governance)
20. [Code Reading & Debugging](#20-code-reading--debugging)
21. [Scenario-Based Interviews](#21-scenario-based-interviews)

---

## 1. Testing Fundamentals & Risk

### Q1.1 [J] — Purpose of Testing

**Why do teams test software, and how do testing and defect prevention complement each other?**

- Distinguish defect prevention, defect detection, and evidence used to make release decisions.
- Why is it usually misleading to ask whether testing can prove that software is defect-free?

### Q1.2 [J] — Verification, Validation, and Test Oracles

**What is the difference between verification and validation, and what is a test oracle?**

- Give an example of checking conformance to a specification versus checking that the product meets a real user need.
- How would you test behavior when the expected result is difficult to calculate independently?

### Q1.3 [M] — False Positives and False Negatives

**What do false-positive and false-negative test results mean, and how would you manage their consequences?**

- How does the cost of each type of error vary between a security-critical system and a low-risk internal tool?
- Distinguish a false alarm from a flaky test and from a genuine defect that a test fails to detect.

### Q1.4 [M] — Coverage Versus Confidence

**What does code coverage tell you, and why is it not a reliable standalone measure of release confidence?**

- Distinguish line, branch, and other coverage measures from assertion quality and behavioral coverage.
- What evidence would you combine with coverage to assess risk?

### Q1.5 [M] — Risk-Based Testing

**How would you prioritize testing for a feature when time and test resources are limited?**

- Consider likelihood, impact, exposure, change size, dependency risk, and difficulty of detecting failure.
- How would you make the prioritization explicit and revisit it when requirements or production evidence change?

### Q1.6 [S] (Scenario) — High Coverage, Low Confidence

**Scenario:** A release candidate has 95% line coverage, but the feature changes authorization and money movement. A product owner asks whether it is safe to release.

**Question:** What evidence would you require before recommending release, and how would you explain the limits of the coverage number?

- Which invariants, negative cases, integration boundaries, and operational risks need explicit verification?
- Which measures—such as escaped defects, mutation results, critical-journey coverage, and production signals—would be useful, and what are their limitations?

### Q1.7 [L] (Scenario) — Building a Testing Culture

**Scenario:** A team has little automated testing, treats defects as an individual failure, and sees testing as work done after implementation.

**Question:** How would you improve the team's quality practices without making testing a bureaucratic gate?

- What would you change first in planning, code review, test ownership, and feedback loops?
- How would you evaluate whether the changes reduce risk rather than merely increase test counts?

---

## 2. Test Qualities & Structure

### Q2.1 [J] — Determinism and Repeatability

**What makes a test deterministic and repeatable, and how are those qualities different?**

- Discuss time, randomness, external services, environment state, ordering, and concurrency.
- Can a test be repeatable on one machine but not portable across environments?

### Q2.2 [M] — Isolation and Independence

**What do test isolation and test independence mean, and how can shared state undermine them?**

- Consider database rows, static fields, files, ports, environment variables, singletons, and external resources.
- How would you diagnose tests that pass alone but fail in a full or parallel run?

### Q2.3 [M] — Feedback Speed

**How should a team decide whether unit, integration, and end-to-end tests are fast enough for their feedback loops?**

- Why are fixed duration targets less useful than measuring suite latency, bottlenecks, and developer behavior?
- Which tests belong on a pull-request path, and which can run later without creating unacceptable risk?

### Q2.4 [S] — Readability and Diagnostics

**What makes a test readable, maintainable, and easy to diagnose when it fails?**

- How should test names, setup, assertions, failure messages, and diagnostic artifacts help the next person?
- What is the trade-off between eliminating duplication and hiding intent behind elaborate helpers?

### Q2.5 [S] — AAA and Given–When–Then

**How do Arrange–Act–Assert and Given–When–Then help structure tests, and when can rigid use of either become counterproductive?**

- How would you keep setup from obscuring the behavior under test?
- When are multiple assertions appropriate because they establish one coherent outcome?

### Q2.6 [S] — Test Review

**When reviewing a test in a code review, what signals would make you trust it or ask for changes?**

- Check whether the test can fail for the defect it is intended to prevent, asserts meaningful behavior, and avoids incidental implementation details.
- How would you explain the change constructively without turning a preferred style into a universal rule?

---

## 3. Test Levels & Purposes

### Q3.1 [J] — Unit, Integration, and End-to-End Tests

**What distinguishes a unit test, an integration test, and an end-to-end (E2E) test?**

- Explain how the boundary under test and the dependencies exercised influence speed, diagnostic precision, and confidence.
- Why do names alone not reliably define a test's level?

### Q3.2 [M] — Component, System, and Acceptance Testing

**How do component testing, system testing, and acceptance testing differ, and how can the terms vary between teams?**

- Define each test by its boundary, purpose, and relevant dependencies rather than relying only on labels.
- How would you ensure business acceptance criteria are verified without binding tests tightly to internal implementation?

### Q3.3 [M] — Functional, Regression, Exploratory, and Non-Functional Testing

**How do functional, regression, exploratory, and non-functional testing differ, and how can they complement one another?**

- Give examples of performance, accessibility, reliability, usability, compatibility, and security testing.
- Explain why regression testing describes a purpose, not a single test level or tool.

### Q3.4 [J/M] — Smoke and Sanity Checks

**What are smoke tests and sanity checks, and how would you define them for your team?**

- How do these terms differ in common usage, and why should the team's definitions be explicit?
- When would a smoke check be appropriate after deployment versus before a full regression run?

### Q3.5 [S] — Selecting a Test Level

**How would you choose the lowest-cost test boundary that provides credible evidence for a particular behavior?**

- Consider defect type, dependency risk, observability, test fidelity, maintenance cost, and the consequence of failure.
- When is an integration test more valuable than another unit test, and when is a real user journey still necessary?

### Q3.6 [S] (Scenario) — E2E for Every Requirement

**Scenario:** A team proposes implementing every requirement as a browser E2E test, arguing that only E2E tests provide real confidence.

**Question:** How would you challenge or refine the proposal and design a balanced test portfolio?

- What should be verified at unit, component, integration, contract, and E2E boundaries?
- How would you explain the trade-off among coverage of behavior, diagnostic precision, runtime, environmental fragility, and maintenance cost?

### Q3.7 [S] (Scenario) — Traceability in a Regulated System

**Scenario:** An audit requires traceability from requirements and risks to test evidence, results, and release decisions.

**Question:** How would you implement traceability while keeping tests focused on observable requirements rather than implementation details?

- What identifiers, reports, approvals, and retained evidence are proportionate to the regulatory risk?
- How would you manage changed requirements, obsolete tests, and failed or waived checks?

### Q3.8 [L] (Scenario) — Portfolio and Release Prioritization

**Scenario:** You are defining test levels across a new platform and must ship an important change under a tight deadline.

**Question:** How would you design the test portfolio and explain release priorities to technical and business stakeholders?

- Which failure modes and critical journeys deserve mandatory verification?
- What is the minimum acceptable evidence, who accepts residual risk, and what would trigger a delay or rollback?

### Q3.9 [A] (Scenario) — Enterprise Test-Level Standards

**Scenario:** Teams across an organization use inconsistent test terminology, tooling, and release gates.

**Question:** Which standards would you establish centrally, and where should teams retain autonomy?

- How would standards account for different risk profiles and delivery models?
- What outcome measures would reveal whether the standards improve quality without slowing delivery unnecessarily?

---

## 4. Unit Testing

### Q4.1 [J] — Good Unit Tests

**What makes a unit test useful, and what should it prove about the behavior under test?**

- Discuss focused intent, meaningful assertions, representative inputs, independence, and failure diagnostics.
- Why does a high test count not necessarily imply high test quality?

### Q4.2 [M] — Public Behavior and Pure Functions

**What does it mean to test observable behavior rather than private implementation, and why are pure functions often easy to test?**

- When is testing through a public boundary preferable to exposing a private helper?
- Are pure functions automatically correct or sufficient to test a larger workflow?

### Q4.3 [M] — Edge Cases and Boundaries

**How would you identify and test edge cases for a business rule?**

- Consider empty, null, minimum, maximum, invalid, duplicate, and state-dependent inputs where relevant.
- How would you derive cases from a specification rather than relying on intuition alone?

### Q4.4 [S] (Scenario) — Brittle Tests and Mock Expectations

**Scenario:** Refactoring a private helper breaks tests even though external behavior is unchanged. Another service has hundreds of mock expectations that make harmless changes expensive.

**Question:** How would you redesign the tests and choose better boundaries?

- Which collaborators should be mocked, replaced with a fake, or tested through integration?
- How would you keep assertions precise enough to catch regressions without binding tests to call order or internal structure unnecessarily?

### Q4.5 [S] (Scenario) — Time and Retry Logic

**Scenario:** Tests fail around midnight or across time zones, and retry tests take several seconds because they wait through real delays.

**Question:** How would you make time-dependent behavior deterministic without weakening the test?

- How could an injected clock, controllable delay, or retry-policy abstraction help?
- Which business boundary, time zone, daylight-saving, deadline, and cancellation behaviors need explicit coverage?

### Q4.6 [S] (Scenario) — Async Completion and Cancellation

**Scenario:** An async test passes locally but intermittently finishes before background work is complete. A long-running operation also has no cancellation test.

**Question:** How would you make completion observable and test cancellation reliably?

- Identify unawaited tasks, fire-and-forget work, race conditions, unbounded waits, and swallowed exceptions.
- How would you coordinate the test with a completion signal or bounded condition-based wait instead of a fixed delay?

### Q4.7 [S] — Outcomes Versus Interactions

**What should a unit test assert when a service collaborates with a repository or external dependency?**

- When is verifying an interaction essential, such as an audit event or required message publication?
- How would you assert the business outcome and distinguish it from merely proving that a method was called?

### Q4.8 [S] (Scenario) — Test Isolation Failure

**Scenario:** Two tests pass individually but fail when run together or in parallel.

**Question:** How would you find the hidden coupling and make the tests independent?

- Investigate mutable statics, shared fixtures, database state, files, ports, clock state, environment configuration, and cleanup.
- How would you verify the fix under reordered and repeated parallel runs?

### Q4.9 [S] — Coverage and Mutation Testing

**How do line or branch coverage and mutation testing provide different evidence about a unit-test suite?**

- What might surviving mutants reveal about assertions or untested behavior, and what might they fail to tell you?
- Why should mutation score be interpreted with context rather than treated as a universal quality target?

### Q4.10 [S] — Dependency Boundaries

**How would you test a unit that depends on clocks, random values, identifiers, filesystem operations, or network clients?**

- Which dependencies should be abstracted for deterministic control, and when would an abstraction add needless complexity?
- Where should the real dependency behavior be tested separately?

### Q4.11 [L] (Scenario) — Legacy Code With Few Tests

**Scenario:** You inherit a legacy codebase with almost no unit tests and frequent regressions.

**Question:** How would you add tests incrementally while continuing feature delivery?

- How would you identify high-risk seams and use characterization tests before changing behavior?
- What would you avoid on day one, and how would you demonstrate that the investment is reducing change risk?

### Q4.12 [A] (Scenario) — Unit Testing Standards

**Scenario:** You are defining unit-testing guidance for many teams working on different domains and architectures.

**Question:** What would you standardize, and what would you leave to engineering judgment?

- Consider test naming, assertion quality, use of mocks, mutation analysis, coverage reporting, and CI expectations.
- How would you prevent standards from becoming brittle rules that reward test quantity rather than useful evidence?

---

## 5. Integration & Database Testing

### Q5.1 [J/M] — Integration Boundaries

**What is an integration test, and which failure modes can it expose that a unit test with test doubles may miss?**

- Consider serialization, configuration, database translation, authentication middleware, network protocols, and dependency behavior.
- How would you choose the smallest boundary that still exercises the risk of interest?

### Q5.2 [M] — Database and Storage Integration

**Why should database, file/object storage, and message-broker interactions be tested against representative implementations?**

- What can provider-specific behavior—such as SQL translation, constraints, transactions, collation, or concurrency—change?
- When is a lightweight substitute useful, and what evidence must come from the real provider?

### Q5.3 [S] (Scenario) — In-Memory Database Mismatch

**Scenario:** EF Core tests pass with an in-memory provider but fail against SQL Server because of query translation, constraint, or transaction behavior.

**Question:** How would you redesign the test strategy to catch provider-specific failures early?

- Which tests should use the actual database engine, for example through a disposable container or isolated database?
- How would you balance fidelity, startup cost, data cleanup, and developer feedback time?

### Q5.4 [S] (Scenario) — Parallel Database Tests

**Scenario:** Integration tests share one database and fail intermittently when CI executes them in parallel. Some tests also open secondary connections that do not enlist in the test transaction.

**Question:** How would you choose and implement a reliable isolation strategy?

- Compare per-test data, schema/database isolation, transaction rollback, and disposable database instances; explain the limits of each.
- How would you cover independent connections, asynchronous work, and cleanup after cancellation or process failure?

### Q5.5 [S] (Scenario) — Migration Against Realistic Data

**Scenario:** A database migration succeeds on an empty database but fails or runs too long against production-sized data.

**Question:** What migration-verification strategy would you introduce before deployment?

- Include upgrade from supported prior versions, realistic schema/data distributions, constraints, locks, runtime, and rollback or roll-forward plans.
- How would you test expand-and-contract changes when old and new application versions may coexist?

### Q5.6 [S] (Scenario) — Broker Serialization Gap

**Scenario:** A service's tests mock the message broker and pass, but production consumers cannot deserialize messages emitted by the service.

**Question:** Which boundaries and compatibility checks would you add?

- How would you test actual serialization, schema evolution, headers, routing, acknowledgement, and redelivery?
- Which checks need a real broker, and which can run through fast schema or contract tests?

### Q5.7 [S] (Scenario) — Unreliable Third-Party Sandbox

**Scenario:** A third-party sandbox is slow, rate-limited, and intermittently unavailable.

**Question:** How would you combine contract tests, a faithful simulator or stub, and a small number of live integration checks?

- Which behaviors must be validated against the real provider, and how would credentials, rate limits, data cleanup, and failure diagnosis be handled?
- How would you avoid confusing a sandbox outage with a product regression?

### Q5.8 [S] — Performance-Representative Integration Tests

**How would you decide which integration tests require realistic data volume or distribution, rather than only a small correctness-focused dataset?**

- How can cardinality, skew, hot keys, missing indexes, query plans, and data selectivity affect results?
- What belongs in routine CI versus a dedicated performance environment?

### Q5.9 [S] (Scenario) — Expensive Container Fixtures

**Scenario:** Containerized integration tests consume most of CI startup time.

**Question:** How would you reduce the cost without sacrificing isolation or creating order-dependent tests?

- Consider fixture lifetime, reusable service containers, database reset strategy, parallelism, and test selection.
- What must never be shared mutably, and what cleanup is required when a test process is terminated?

### Q5.10 [L] (Scenario) — Integration Test Strategy

**Scenario:** You are designing integration testing for a system with databases, queues, object storage, and external providers.

**Question:** Which dependencies would you exercise directly, which would you virtualize, and how would you justify the boundaries?

- How would you ensure critical integration risks receive real-provider coverage while keeping routine runs stable and affordable?
- What platform capabilities and conventions would help teams use the strategy consistently?

### Q5.11 [A] (Scenario) — Microservice Integration Governance

**Scenario:** Many teams independently build integration-test infrastructure, and cross-service failures continue to escape.

**Question:** What shared capabilities and minimum evidence would you establish without forcing every service into the same architecture?

- How would you detect low-fidelity tests, environment drift, and missing critical dependency coverage?
- What would you measure beyond total integration-test count?

---
## 6. API & Contract Testing

### Q6.1 [J] — API Response Assertions

**What should an API test verify beyond the HTTP status code?**

- Consider response body semantics, headers, content type, schema, side effects, and error behavior.
- How would you distinguish an endpoint's documented contract from incidental implementation details?

### Q6.2 [M] — Schema and Error Contracts

**How would you test API schemas and validation errors so that clients can rely on consistent behavior?**

- Include malformed input, missing fields, invalid ranges, content types, stable error codes, and Problem Details where applicable.
- Which headers matter for your API, and how would you identify those that are contractual rather than incidental?

### Q6.3 [S] — Authentication, Authorization, and Tenant Isolation

**How would you test API authentication and authorization, including resource-level and property-level access?**

- Build a matrix across unauthenticated callers, roles/permissions, owners, tenants, operations, and sensitive fields.
- How would you cover object-level authorization (for example, changing an identifier to access another user's record) and verify both response behavior and absence of unauthorized side effects?

### Q6.4 [S] (Scenario) — Errors Returned as Success

**Scenario:** An endpoint returns HTTP 200 for both successful and failed operations, placing a failure flag in the JSON body.

**Question:** How would you identify the contract problem and propose a backward-compatible correction?

- Which status codes, response schemas, headers, and client compatibility checks should be specified?
- How would you prevent an error from being mistaken for success by monitoring and retry logic?

### Q6.5 [S] — Provider and Consumer Contracts

**What are provider contracts, consumer contracts, and consumer-driven contract testing, and how do they complement end-to-end tests?**

- How are expectations captured, published, verified, and associated with deployed consumer/provider versions?
- What can a passing contract test prove, and what end-to-end behavior can it still miss?

### Q6.6 [S] — Backward Compatibility and API Evolution

**How would you test request and response compatibility as an API evolves across independently deployed consumers?**

- Explain when additive changes are safe and why even an added response field can break some clients.
- How would you test optionality, defaults, enum evolution, unknown fields, deprecation, and supported version skew?

### Q6.7 [S] (Scenario) — Required Field Breaks Consumers

**Scenario:** A provider adds a required response field or changes an existing field's meaning, and independently deployed consumers fail.

**Question:** What checks and release practices would have prevented the incompatibility?

- How would you test old consumers against the new provider and new consumers against supported old providers?
- How would contract verification, staged rollout, version policy, and ownership of compatibility exceptions work together?

### Q6.8 [S] (Scenario) — API Authorization Matrix

**Scenario:** A shared API serves multiple roles and tenants, but tests cover only the administrator happy path.

**Question:** How would you design a maintainable authorization test matrix without blindly testing every theoretical combination?

- Identify representative positive and negative cases, privilege boundaries, tenant boundaries, and property-level restrictions.
- How would risk analysis and reusable test data avoid combinatorial explosion while preserving meaningful coverage?

### Q6.9 [L] (Scenario) — Contract Testing Across Teams

**Scenario:** A platform has many producers and consumers with inconsistent schema and compatibility practices.

**Question:** What contract-testing workflow and governance would you introduce?

- Consider a contract registry, versioning, provider verification in CI, deployment gates, ownership, and support for teams adopting the policy incrementally.
- Which indicators would show improved compatibility rather than merely more registered contracts?

### Q6.10 [A] (Scenario) — API and Event Contract Governance

**Scenario:** You are accountable for compatibility across a large estate of HTTP APIs and asynchronous events.

**Question:** What policies would you standardize, and how would you govern exceptions and legacy contracts?

- How would you address schema evolution, deprecation windows, runtime version skew, security-sensitive fields, and breaking-change detection?
- How would you balance compatibility guarantees with the cost of preserving obsolete versions?

---

## 7. Web UI, Browser E2E & Component Testing

### Q7.1 [J] — User-Visible UI Behavior

**What should an automated UI test verify, and when is visual or layout verification necessary?**

- Distinguish accessible, user-visible behavior from visual-regression checks and implementation-specific DOM details.
- How would you decide whether a behavior belongs in a component test or a browser test?

### Q7.2 [M] — Stable Locators and Form Validation

**How would you choose stable browser-test locators and test form validation?**

- Prefer accessible roles/names or dedicated test attributes over selectors coupled to frequently changing styling classes when appropriate.
- Cover invalid, valid, boundary, keyboard, error-message, focus, and server-side validation behavior.

### Q7.3 [S] — Navigation, Responsive Behavior, and Accessibility

**How would you test navigation, responsive behavior, and essential accessibility requirements efficiently?**

- Which accessibility checks can be automated, and which still require manual review or assistive-technology testing?
- How would you choose browser, viewport, device, locale, and input-method coverage based on user risk?

### Q7.4 [S] (Scenario) — UI Suite Takes an Hour

**Scenario:** Browser tests create all prerequisite data through the user interface, making the suite slow and fragile.

**Question:** How would you speed up the suite while retaining meaningful end-to-end coverage?

- When is API-assisted setup appropriate, and which journey steps must still go through the UI?
- How would you ensure setup does not bypass the behavior the test is meant to validate?

### Q7.5 [S] (Scenario) — Fixed Sleeps and Flaky Waits

**Scenario:** Browser tests use fixed delays and intermittently fail under CI load.

**Question:** How would you replace time-based sleeps with condition-based synchronization and improve diagnostics?

- Which expected state should be awaited, and how would the timeout be bounded?
- What evidence would you capture—such as screenshots, video, console errors, network failures, traces, and relevant server logs—while protecting sensitive data?

### Q7.6 [S] — Component and Network-Boundary Tests

**How do frontend component tests differ from browser E2E tests, and when should API calls be mocked?**

- How would you test loading, success, empty, error, retry, and cancellation states?
- Which behaviors need a real backend or contract test so that a mock does not conceal schema or integration drift?

### Q7.7 [S] (Scenario) — Retries Hide a Race

**Scenario:** An E2E test fails on the first attempt but passes after several automatic retries.

**Question:** How would you use retry data to diagnose the cause without allowing retries to conceal a product defect?

- Which traces, network events, application logs, and timing details would you compare across attempts?
- Under what conditions should a test be quarantined, and who owns repair and expiry?

### Q7.8 [S] (Scenario) — Journey Fails Only After Deployment

**Scenario:** Individual services pass their tests, but the checkout journey fails after deployment because of a sequence or configuration mismatch.

**Question:** Where would you add cross-service verification while avoiding duplicate tests at lower levels?

- Map the critical journey and identify contract, integration, and end-to-end gaps.
- How would you verify that the test environment resembles the deployed topology closely enough to make its evidence useful?

### Q7.9 [L] (Scenario) — Critical-Journey Suite

**Scenario:** You need an E2E suite for a large application with hundreds of possible workflows.

**Question:** How would you select, prioritize, and maintain the journeys worth automating?

- Use business criticality, user frequency, failure impact, recent change risk, and coverage already supplied at lower levels.
- How would you balance reliable execution, browser/device diversity, test data setup, and run cost?

### Q7.10 [A] (Scenario) — Enterprise UI Testing Standards

**Scenario:** Teams use different browser tools and inconsistent definitions of UI quality.

**Question:** Which parts of UI automation would you standardize, and which would remain specific to each product?

- Consider accessible locators, browser support, artifact retention, flaky-test handling, security of test accounts, and visual testing.
- How would you choose a support matrix based on actual user and business risk rather than pursuing every possible browser/device combination?

---

## 8. Test Doubles

### Q8.1 [J] — Types of Test Doubles

**What are dummies, stubs, fakes, mocks, and spies, and what purpose does each serve?**

- Give an example that distinguishes supplying an indirect input from verifying an interaction.
- Terminology varies between libraries and teams; how would you make your meaning clear in a review?

### Q8.2 [M] — State and Interaction Verification

**What is state-based verification, and when is interaction-based verification more appropriate?**

- Which externally meaningful interactions—such as publishing an event, writing an audit record, or charging a payment—must be verified?
- Why can asserting every internal method call make tests brittle?

### Q8.3 [S] — Choosing What to Replace

**How do you decide whether a dependency should be mocked, faked, virtualized, or exercised for real?**

- Consider determinism, cost, side effects, protocol fidelity, and the likelihood of integration defects.
- Why are value objects and simple domain logic usually poor candidates for mocks?

### Q8.4 [S] — Strict and Loose Mocks

**What are strict and loose mock behaviors, and when does each help or harm test quality?**

- How can strictness expose unexpected interactions while over-specification makes refactoring expensive?
- How do defaults and unconfigured calls in the chosen mocking library affect failure visibility?

### Q8.5 [S] — Overspecified Tests

**How would you detect and reduce tests that assert implementation details instead of the contract of a unit?**

- When is verifying an exact call count or order necessary, and when is it an unnecessary coupling?
- How would you replace a large web of mock expectations with outcome-focused tests and a smaller set of integration checks?

### Q8.6 [L] (Scenario) — Test-Double Policy

**Scenario:** Teams disagree about how much mocking is appropriate and use very different conventions.

**Question:** What guidance would you establish for test doubles, and how would you keep it pragmatic?

- What belongs in unit tests versus tests using real databases, brokers, or HTTP boundaries?
- How would you identify mock-heavy suites that provide weak confidence without banning useful isolation?

### Q8.7 [A] (Scenario) — Fidelity Across a Platform

**Scenario:** You must balance test speed with realistic dependency behavior across a microservice platform.

**Question:** How would you decide where real integration is mandatory and where doubles are sufficient?

- How would the decision vary for data stores, identity providers, payment services, queues, and non-critical ancillary services?
- What shared infrastructure would reduce the cost of high-fidelity tests?

---

## 9. Test Design Techniques & Test-First Practices

### Q9.1 [M] — Equivalence Partitioning and Boundaries

**How would you apply equivalence partitioning and boundary-value analysis to a validation rule?**

- Identify valid and invalid partitions, inclusive/exclusive limits, empty values, and transitions between ranges.
- When would testing every boundary be insufficient because multiple inputs interact?

### Q9.2 [M] — Decision Tables and State Transitions

**When are decision tables and state-transition testing useful, and how would you derive tests from them?**

- Consider interacting business rules, workflow states, permitted transitions, and illegal transitions.
- How would you keep the case set manageable while covering high-risk combinations?

### Q9.3 [S] — Error, Exception, and Cancellation Paths

**How would you design tests for failures, exceptions, cancellation, and timeout behavior?**

- Verify the public outcome, resource cleanup, side effects already performed, and whether cancellation is propagated or intentionally translated.
- How would you prevent tests from passing merely because an exception occurred somewhere in the execution path?

### Q9.4 [S] — Parameterized and Property-Based Testing

**When would you choose parameterized tests, property-based tests, or a combination of both?**

- Explain how properties, generated inputs, shrinking/minimal failing examples, and fixed regression examples complement one another.
- Which kinds of rules are well suited to properties, and which require explicit example-based expectations?

### Q9.5 [S] — Controlling Nondeterminism

**How would you design code and tests that depend on the current time, randomness, or generated identifiers?**

- Which dependency should be injected, and what behavior should stay real in separate integration tests?
- How would you test time zones, daylight-saving transitions, expiration boundaries, collisions, and deterministic seeds where relevant?

### Q9.6 [M] — Test-Driven Development

**What is the red–green–refactor cycle in Test-Driven Development (TDD), and what evidence should the initial failing test provide?**

- Why should the test fail for the expected reason before the implementation is changed?
- How can an overly broad failing test or a test that fails to compile weaken the feedback loop?

### Q9.7 [S] — Testability as Design Feedback

**When does difficulty testing a unit indicate a design problem, and when is it simply the cost of a complex requirement?**

- Discuss excessive coupling, hidden dependencies, global state, side effects, and unclear responsibilities.
- Which refactorings improve seams without adding abstractions that the design does not need?

### Q9.8 [S] — BDD and Test-First Trade-offs

**How does Behavior-Driven Development differ from TDD, and when might test-first development be impractical?**

- Consider collaboration around examples and acceptance criteria versus the development feedback cycle.
- How would you approach exploratory discovery, legacy behavior, prototypes, or poorly understood requirements without abandoning verification?

### Q9.9 [S] — Mutation, Characterization, and Snapshot Testing

**How do mutation testing, characterization (golden-master) testing, and snapshot testing differ, and when is each useful?**

- What does a surviving mutant mean, and why are equivalent mutants or mutations outside the intended behavior relevant?
- How would you keep snapshots reviewable and prevent routine snapshot updates from masking regressions?
- When can characterization tests preserve existing defects unless their expected behavior is reviewed deliberately?

### Q9.10 [L] (Scenario) — Introducing Test-First Practices

**Scenario:** A team has never used TDD and believes it will slow delivery.

**Question:** How would you introduce test-first techniques incrementally and evaluate whether they help?

- Which low-risk, deterministic business rules would make good starting points, and where would TDD be a poor fit?
- How would you address resistance using concrete examples and outcomes rather than mandates or test-count targets?

### Q9.11 [A] (Scenario) — Test Design Standards

**Scenario:** You are standardizing test-design practices across services with different domains and risk profiles.

**Question:** What should be standardized, and what should remain a team-level design decision?

- Consider boundaries, edge-case analysis, property-based testing, mutation analysis, and review expectations.
- How would you stop adoption metrics from becoming a substitute for evidence that defects are caught?

---

## 10. Test Data & Environment Management

### Q10.1 [M] — Test Data Builders and Factories

**What are test data builders and factories, and how do they improve test setup?**

- When does a reusable builder improve clarity, and when does it hide important preconditions behind defaults?
- How would you make test data easy to read, deterministic, and safe to change?

### Q10.2 [S] — Minimal, Deterministic, and Unique Data

**How would you choose between minimal relevant test data, deterministic generated data, and unique identifiers?**

- Explain how unique IDs reduce collisions but can make reproduction harder if they are not recorded.
- How would you make cleanup safe and reliable for tests that create external resources?

### Q10.3 [S] — Realistic and Synthetic Data

**How would you produce realistic test data without copying sensitive production data into lower environments?**

- Compare synthetic generation, masking, tokenization, and carefully governed subsets; what residual privacy risks remain?
- How would you preserve realistic distributions, relationships, skew, and edge cases?

### Q10.4 [S] — Data Lifecycle and Environment Parity

**How would you manage test-data lifecycle and environment consistency from provisioning through cleanup?**

- Consider schema and migration versions, dependency versions, configuration, secrets, health checks, environment ownership, and cost.
- What does “production-like” mean for a specific test, and why is exact parity not always feasible or necessary?

### Q10.5 [S] — Ephemeral Environments and Isolation

**When would you use an ephemeral environment, isolated database/schema, or shared staging environment?**

- Compare isolation, provisioning time, resource cost, realism, reproducibility, and deployment coordination.
- How would you prevent one team's deployment or test data from corrupting another team's evidence?

### Q10.6 [S] — Dependency and Configuration Consistency

**How would you prevent test environments from silently using different dependency versions, configuration, or service behavior?**

- Which versions and configuration should be pinned, injected, or validated, and where should secrets be sourced?
- What health checks would verify that an environment is ready to test rather than merely running?

### Q10.7 [S] (Scenario) — Broken Shared Staging

**Scenario:** Shared staging is often unusable because unrelated deployments, stale data, and configuration drift interfere with testing.

**Question:** How would you redesign the environment strategy, and why might ephemeral environments not solve every problem?

- Which workflows need shared integration, durable test data, or a production-like performance setup?
- How would you set ownership, drift detection, cleanup, access control, and resource budgets?

### Q10.8 [L] (Scenario) — Enterprise Test Data Strategy

**Scenario:** Multiple teams need realistic test data, but privacy, regulatory, and environment costs restrict what can be shared.

**Question:** What capabilities and policies would you provide centrally?

- Define approved generation/masking approaches, retention, access, lineage, deletion, and evidence of compliance.
- How would you detect stale datasets and balance realism with reproducibility and cost?

### Q10.9 [A] (Scenario) — Environment Governance

**Scenario:** A platform organization must govern environments used for routine CI, cross-service integration, performance testing, and release validation.

**Question:** What environment tiers and minimum controls would you establish?

- How would you detect environment drift and decide which differences are acceptable for each test purpose?
- Which service-level expectations, ownership rules, and cost controls would keep the platform useful rather than a bottleneck?

---

## 11. CI Test Execution & Test Suite Performance

### Q11.1 [S] — Test Selection and Fast Feedback

**How would you organize test execution in a CI pipeline to provide fast, trustworthy feedback?**

- Explain test categorization, change-risk selection, pull-request checks, scheduled suites, and pre-release verification.
- What is the risk of relying solely on file-based test-impact analysis when behavior crosses module or configuration boundaries?

### Q11.2 [S] — Parallelism, Sharding, and Fixtures

**How do parallel execution, sharding, and fixture scope affect test runtime, isolation, and resource contention?**

- How would you identify collisions involving ports, files, databases, rate limits, and shared accounts?
- Which setup can be shared safely, and which mutable state must be isolated?

### Q11.3 [S] — Retries and Quarantine

**When should CI retry a failed test, and how should quarantined tests be owned and retired?**

- Distinguish a retry of a known transient infrastructure failure from retrying a product assertion until it passes.
- What evidence, expiry, owner, and merge/release policy should accompany a quarantined test?

### Q11.4 [S] — Reports and Artifacts

**What should CI publish on test success and failure so that results are auditable and failures are diagnosable?**

- Consider test results, logs, traces, screenshots, videos, request/response diagnostics, environment versions, and correlation identifiers.
- How would you redact secrets and personal data and control artifact retention?

### Q11.5 [S] (Scenario) — Ninety-Minute Pull-Request Suite

**Scenario:** Pull-request testing takes 90 minutes, so developers batch changes or bypass checks.

**Question:** How would you find the dominant costs and redesign the feedback stages?

- Profile queue time, build time, test execution, environment provisioning, contention, and repeated coverage before optimizing.
- What must remain a blocking check, what can run in parallel or after merge, and how would risk govern that decision?

### Q11.6 [S] (Scenario) — Fast but Incorrectly Green

**Scenario:** A test suite appears green because an external sandbox silently returns canned success, while test selection excludes some affected paths.

**Question:** How would you determine whether the pipeline is producing trustworthy evidence?

- How would environment health checks, explicit dependency modes, and periodic live/real-provider verification expose the gap?
- What controls would prevent change-impact optimization from skipping critical tests?

### Q11.7 [S] — Profiling and Reducing Redundancy

**How would you profile slow tests and remove redundant coverage without losing meaningful diagnostics?**

- Which data would you collect about duration, setup cost, flake rate, defect detection, and shared-resource waits?
- How would you distinguish duplicate tests from tests that protect different boundaries or failure modes?

### Q11.8 [L] (Scenario) — Large-System CI Strategy

**Scenario:** A large system includes unit, integration, contract, browser, security, and performance tests, each with different runtime and resource needs.

**Question:** How would you structure the pipeline and choose gating policy for each test type?

- How would change risk, criticality, production feedback, and test confidence influence execution timing?
- What metrics would show that faster feedback has not reduced the quality of release decisions?

### Q11.9 [A] (Scenario) — Enterprise Test Execution Governance

**Scenario:** Teams have inconsistent pipeline quality, retry policies, artifact handling, and test-selection rules.

**Question:** What minimum platform standards would you enforce, and where would teams retain control?

- How would you set guardrails for required checks, quarantine expiry, diagnostic artifacts, and dependency health?
- How would you detect teams that optimize pipeline duration by silently dropping valuable verification?

---
## 12. Performance Testing & Analysis

### Q12.1 [J] — Latency, Response Time, Throughput, and Concurrency

**How do latency, response time, throughput, and concurrency differ, and why should they be considered together?**

- Explain which part of response time is measured at the client versus a particular service boundary.
- How can higher concurrency increase throughput initially but worsen latency after a resource saturates?

### Q12.2 [M] — Percentiles and Error Rates

**Why are percentiles such as P95 and P99 often more informative than average latency, and which other measurements should accompany them?**

- Consider sample size, request mix, error rate, timeouts, resource utilization, and the distribution hidden by an aggregate.
- When can comparing percentiles across tests be misleading because workload or measurement methods differ?

### Q12.3 [M] — Types of Performance Tests

**How do baseline, load, stress, spike, soak, volume, capacity, and scalability tests differ?**

- For each, identify the main question it answers and the kind of workload or duration it requires.
- How would you avoid using the labels interchangeably when planning a performance program?

### Q12.4 [S] — Representative Workload Design

**How would you design a representative performance workload for a web or backend service?**

- Model arrival rate, concurrency, endpoint mix, payload size, data distribution, think time, cache state, warm-up, ramp-up, and steady-state duration.
- How would you validate assumptions using production telemetry while excluding or safely transforming sensitive information?

### Q12.5 [S] — Open and Closed Workload Models

**What are open and closed workload models, and how can choosing the wrong one distort a performance test?**

- Relate arrival rate, virtual users, response time, and the behavior of clients while the service slows down.
- What is coordinated omission, how can it understate latency, and how would you check whether the load tool accounts for it?

### Q12.6 [S] (Scenario) — Slow After Several Hours

**Scenario:** A five-minute test meets the target, but memory usage grows until the service crashes several hours later.

**Question:** How would you investigate the issue and design a test capable of exposing it?

- Which soak duration and metrics—such as heap size, allocation rate, garbage collection, handles, connections, queues, and error rate—would you track?
- How would you distinguish a leak from legitimate cache growth, workload drift, or a resource that is not being released?

### Q12.7 [S] (Scenario) — Throughput Plateaus

**Scenario:** Throughput stops increasing as load rises, while latency, queue depth, and timeouts increase.

**Question:** How would you identify the saturated resource and determine whether additional capacity would help?

- Examine CPU, memory/GC, thread-pool queues, connection pools, database waits/locks, dependency latency, and network limits.
- How could Little's Law help reason about the relationship between throughput, in-flight work, and latency, and what assumptions must hold?

### Q12.8 [S] (Scenario) — Load Generator Saturation

**Scenario:** The load generator reaches high CPU utilization at the target request rate, and the service appears healthy.

**Question:** Can the result be trusted, and how would you establish that the generator is not the bottleneck?

- Which generator-side measurements, independent checks, distributed generators, and protocol limitations would you inspect?
- How would you report the limits of the test rather than presenting an unsupported capacity number?

### Q12.9 [S] (Scenario) — Model Mismatch

**Scenario:** A closed-model test reports acceptable latency, but production receives a near-constant arrival rate and collapses during slowdowns.

**Question:** How would you revise the workload model and interpret the original result?

- How can a closed workload reduce offered load as latency rises, hiding overload that an open workload exposes?
- What evidence would help match arrival patterns, bursts, hot keys, and user behavior to production?

### Q12.10 [S] — Warm-Up, Caches, and Repeatability

**How would you test cold-start and warm steady-state behavior, and control cache state and run-to-run variance?**

- Consider JIT compilation, connection establishment, cache population, autoscaling, and dependency warm-up where applicable.
- How would you use repeated runs, baselines, confidence intervals or other statistical techniques, and explicit environmental controls?

### Q12.11 [S] — Performance Monitoring and Diagnosis

**Which telemetry would you collect during a performance test, and how would you use it to locate a bottleneck?**

- Discuss request traces, service metrics, structured logs, database waits, lock contention, query plans, connection pools, CPU, allocation, and GC.
- How would you distinguish correlation from causation and confirm that a proposed optimization addresses the limiting resource?

### Q12.12 [S] (Scenario) — Database Pool Exhaustion

**Scenario:** Database connection-pool exhaustion begins before application CPU becomes busy, causing requests to queue and time out.

**Question:** How would you distinguish pool starvation, slow queries, leaked connections, and excessive concurrent work?

- Which application and database metrics, traces, and pool diagnostics would you inspect?
- What experiments would validate the cause before changing pool size, query behavior, concurrency, or resource lifetime?

### Q12.13 [S] — Capacity, SLOs, and Cost

**How should service-level objectives (SLOs) and capacity targets shape performance tests and capacity decisions?**

- Define latency, availability/error, throughput, and saturation objectives in terms relevant to user outcomes.
- How would you assess a change that lowers latency but materially increases infrastructure cost?
- How would headroom, burst capacity, dependency limits, and cost per successful transaction affect the decision?

### Q12.14 [S] (Scenario) — Noisy Performance Regression

**Scenario:** P99 latency appears to regress by 20% after a release, but repeated runs show substantial natural variance.

**Question:** How would you determine whether the regression is real and decide whether it should block release?

- Control workload and environment, repeat measurements, inspect sample size and distributions, and compare with an agreed baseline.
- How would you choose a practical threshold without turning normal noise into constant false alarms?

### Q12.15 [S] — Microbenchmarks Versus Load Tests

**How does a microbenchmark differ from a service-level load test, and when should each be used?**

- Explain warm-up, dead-code elimination, constant folding, allocation measurement, benchmark isolation, and representativeness.
- Why might a method benchmark improve while API throughput or latency remains unchanged?

### Q12.16 [S] (Scenario) — Benchmark Does Not Improve the API

**Scenario:** BenchmarkDotNet shows a method is faster, but an API load test shows no measurable improvement.

**Question:** What would you investigate before concluding that the optimization has no value?

- Assess whether the method is on the critical path, how much time it consumes, measurement variance, allocation effects, and whether another resource dominates.
- How would profiling and an end-to-end measurement validate the practical benefit?

### Q12.17 [L] (Scenario) — Performance Engineering Strategy

**Scenario:** A growing platform needs repeatable performance evidence for pull requests, major releases, and capacity planning.

**Question:** What test types and execution cadence would you establish, and how would results influence engineering decisions?

- Distinguish quick regression checks from scheduled load/soak tests and pre-release capacity exercises.
- How would you standardize workload definitions, environments, thresholds, result comparison, and ownership?

### Q12.18 [A] (Scenario) — Enterprise Performance SLOs

**Scenario:** You are defining performance and capacity requirements for a critical platform with services owned by multiple teams.

**Question:** How would you turn business needs into measurable SLOs, test evidence, and enforceable team responsibilities?

- How would you handle shared dependencies, end-to-end latency budgets, seasonal peaks, and conflicting cost/performance objectives?
- What would trigger remediation, capacity investment, rollout restrictions, or an explicit acceptance of residual risk?

---

## 13. Security Testing

### Q13.1 [S] — Threat-Informed Test Design

**How would you turn a threat model and security requirements into an actionable test plan?**

- Identify assets, trust boundaries, attacker capabilities, abuse cases, and high-impact failure modes.
- How would you select automated regression tests, manual testing, and specialist assessment based on risk?

### Q13.2 [S] — Input Validation and Injection

**How would you test input validation and injection risks in APIs and web applications?**

- Consider SQL/command injection, path traversal, cross-site scripting where relevant, deserialization, malformed payloads, and encoding boundaries.
- How would you test both the security control and the absence of unauthorized side effects?

### Q13.3 [S] — Broken Access Control

**How would you test object-level, function-level, and property-level authorization?**

- Build positive and negative cases across identities, roles, tenants, ownership, resource identifiers, and sensitive fields.
- How would you turn a discovered authorization defect into a regression test that covers the broader class of failure?

### Q13.4 [S] — Identity, Sessions, and Tokens

**What security behaviors would you test for authentication, sessions, and token handling?**

- Consider expiry, revocation where supported, audience/issuer validation, scope/role enforcement, cookie flags, session fixation, replay, and logout semantics.
- How would you verify that invalid identity state produces a safe response without leaking sensitive details?

### Q13.5 [S] — Security Scanning and Supply Chain

**What do static analysis, dynamic application scanning, software composition analysis, secret scanning, and software-supply-chain checks detect, and what can each miss?**

- Where would you run each check in the development and release lifecycle?
- How would you handle transitive dependencies, malicious or compromised packages, reachable versus unreachable vulnerabilities, false positives, and expiring exceptions?

### Q13.6 [S] — SSRF, Abuse, and File Uploads

**How would you test server-side request forgery, rate-limit bypass, and unsafe file-upload handling?**

- Consider network and address allow/deny rules, redirects, DNS behavior, content inspection, size limits, storage permissions, malware scanning, and resource exhaustion.
- How would you safely test these cases in a controlled environment without targeting systems outside the authorized test scope?

### Q13.7 [S] — Penetration Testing and Automation Boundaries

**What can penetration testing discover that automated security checks commonly miss, and how should findings feed back into engineering?**

- Discuss authorization logic, business workflows, chaining weaknesses, configuration, and realistic attacker behavior.
- How would you convert findings into corrective work, regression coverage, threat-model updates, and retesting evidence?

### Q13.8 [S] (Scenario) — Scanner Misses an IDOR

**Scenario:** Security scanning reports no critical findings, but changing an object identifier allows a user to read another tenant's record.

**Question:** How would you close the immediate vulnerability and improve the testing approach?

- What targeted API tests, authorization matrices, code review, and manual exploratory checks would catch this class of problem?
- How would you establish that authorization is enforced at the resource boundary rather than only in the UI?

### Q13.9 [S] (Scenario) — High-Severity Dependency Finding

**Scenario:** A dependency scanner reports a high-severity vulnerability, but initial inspection suggests the vulnerable code path is not reachable in the application.

**Question:** How would you assess and prioritize remediation without treating reachability as proof of safety?

- Consider exploitability, exposure, runtime configuration, transitive dependencies, compensating controls, vendor guidance, and uncertainty in reachability analysis.
- Who can approve an exception, what evidence and expiry are required, and what would trigger reassessment?

### Q13.10 [L] (Scenario) — Security in CI/CD

**Scenario:** You are integrating security verification into a delivery pipeline where scans generate false positives and teams complain about delays.

**Question:** Which checks would you automate, which would remain risk-based or manual, and how would you design exception handling?

- Consider severity policy, exploitable risk, secret exposure, baseline management, ownership, remediation SLAs, and emergency releases.
- How would you prevent exceptions from becoming permanent and measure actual risk reduction?

### Q13.11 [A] (Scenario) — Security Testing Program

**Scenario:** You are accountable for security testing across a platform with different risk tiers and regulatory obligations.

**Question:** What would a central security assurance program own, and what would product teams remain responsible for?

- How would threat modeling, scanning, penetration tests, security regression tests, incident learning, and audit evidence fit together?
- Which outcome measures would indicate improved resilience rather than merely more scans or findings closed?

---

## 14. Concurrency & Distributed-System Testing

### Q14.1 [S] — Race Conditions and Lost Updates

**What are race conditions and lost updates, and how would you design tests to expose them?**

- Consider barriers, synchronization primitives, concurrent request bursts, database isolation, optimistic concurrency tokens, and invariant checks.
- Why are repeated stress runs useful but insufficient as the only method of reproducing a race?

### Q14.2 [S] — Atomicity, Deadlocks, and Locks

**How would you test atomic operations, deadlock risks, and distributed-lock behavior?**

- Which invariants must remain true after timeout, process termination, lease expiry, or partial completion?
- How would you detect lock leaks, unsafe lock ownership, stale leases, and recovery behavior without relying solely on long timeouts?

### Q14.3 [S] — Idempotency and Unknown Outcomes

**How would you test idempotency when a request times out and the caller cannot tell whether the original operation succeeded?**

- Include duplicate requests, concurrent requests with the same key, key reuse with a different payload, retention/expiry, and retries after partial failure.
- What externally visible invariant should hold for payments or other non-repeatable side effects?

### Q14.4 [S] — Network Faults and Retry Amplification

**How would you test timeouts, latency, partial failure, retry amplification, and dependency unavailability in a distributed system?**

- Consider bounded retries, exponential backoff with jitter, deadlines, cancellation propagation, retry budgets, circuit breaking, and cascading load.
- How would you ensure retries do not duplicate non-idempotent operations or outlive the caller's useful deadline?

### Q14.5 [S] — Duplicate, Out-of-Order, and Eventually Consistent Messages

**How would you test duplicate delivery, out-of-order events, redelivery, and eventual consistency?**

- Consider idempotent consumers, event versioning, ordering keys, deduplication windows, poison messages, and observable completion conditions.
- Why are fixed sleeps poor evidence of eventual completion, and how would bounded polling expose a real timeout?

### Q14.6 [S] — Clock Skew and Time-Based Coordination

**How would you test behavior affected by clock skew, expiration, leases, or timestamps across services?**

- Distinguish wall-clock time from elapsed-time measurement and discuss tolerated skew and timestamp authority.
- Which failure cases arise when systems disagree about time or use timestamps as a substitute for ordering?

### Q14.7 [S] (Scenario) — Concurrent Coupon Redemption

**Scenario:** Two concurrent requests redeem the final available coupon, and both sometimes report success.

**Question:** How would you reproduce the defect and verify that the underlying invariant is enforced atomically?

- Design a coordinated contention test that checks final state, returned outcomes, and side effects rather than merely running many requests.
- What database constraint, transaction, conditional update, or concurrency-control mechanism would you verify in integration tests?

### Q14.8 [S] (Scenario) — Payment Consumer Failure

**Scenario:** A payment consumer is tested only with one successful message delivery. In production, it may receive duplicates, redeliver after a crash, or fail after charging but before acknowledging the message.

**Question:** Which failure sequences would you test, and what guarantees can the system reasonably provide?

- Include duplicate delivery, partial failure, idempotency storage, acknowledgement timing, retries, dead-letter handling, and reconciliation.
- How would you verify the design against a crash at each meaningful point in the operation?

### Q14.9 [S] (Scenario) — Dead-Letter Queue Never Exercised

**Scenario:** The dead-letter path has never run outside production.

**Question:** How would you test poison-message handling, alerting, retention, inspection, replay, and recovery without accidentally causing duplicate business effects?

- What diagnostic metadata and operator permissions should accompany a dead-lettered message?
- How would you verify replay after the underlying defect is corrected and prevent unsafe bulk replay?

### Q14.10 [S] — Version Skew and Compatibility

**How would you test compatibility when event producers and consumers deploy independently and run different versions simultaneously?**

- Which old/new schema combinations, defaults, unknown fields, and behavioral assumptions matter?
- How would contract testing and staged deployment complement real broker integration tests?

### Q14.11 [L] (Scenario) — Reproducible Concurrency Testing

**Scenario:** A high-contention service has intermittent race conditions that are difficult to reproduce on a developer workstation.

**Question:** What test techniques and observability would you introduce to reproduce and diagnose them more reliably?

- Consider deterministic scheduling where supported, synchronization barriers, fault injection, repeated stress, invariant checking, and production-like concurrency.
- Which evidence would you capture about transaction isolation, ordering, timing, and resource contention?

### Q14.12 [L] (Scenario) — Distributed-System Test Strategy

**Scenario:** A microservice estate needs repeatable testing for partial failures, duplicate events, dependency outages, split-brain risks, and recovery.

**Question:** Which failure modes would you prioritize, and how would you simulate them at appropriate test boundaries?

- Distinguish unit-level policy checks, integration tests, controlled fault injection, and full system experiments.
- How would you keep simulation representative and prevent tests from asserting guarantees the architecture does not actually provide?

### Q14.13 [A] (Scenario) — Distributed-System Testing Governance

**Scenario:** Many teams need consistent evidence for distributed-system correctness but use incompatible test methods.

**Question:** What invariants, failure categories, reusable tools, and minimum evidence would you standardize?

- How would teams record guarantees and limitations for ordering, delivery, idempotency, consistency, and recovery?
- How would you measure whether the standards reduce recurring incidents without imposing a uniform implementation?

---

## 15. Resilience, Chaos & Disaster-Recovery Testing

### Q15.1 [S] — Fault Injection and Resilience Patterns

**How would you test a service's behavior when dependencies are slow, unavailable, or return malformed responses?**

- Discuss timeout, retry, circuit-breaker, bulkhead, fallback, and graceful-degradation behavior, including recovery after the fault is removed.
- How would you ensure a test checks user-visible outcomes and recovery, not only internal policy state?

### Q15.2 [S] — Process, Network, and Resource Failures

**How would you test process termination, network interruption, resource exhaustion, and partial startup/shutdown?**

- Which state must persist or be recoverable, and which work should be safely abandoned or retried?
- How would you bound blast radius and ensure test faults cannot affect unrelated systems?

### Q15.3 [S] — Chaos Experiment Design

**What are a steady-state hypothesis, blast-radius control, observability prerequisites, and abort conditions in a chaos experiment?**

- How would you define a measurable user-facing hypothesis before injecting a fault?
- What permissions, monitoring, runbook, rollback mechanism, and decision authority must be ready before the experiment begins?

### Q15.4 [S] (Scenario) — Slow Dependency and Circuit Breaker

**Scenario:** A circuit breaker passes unit tests for immediate failures, but production experiences slow dependency responses that exhaust request capacity.

**Question:** How would you test the integration behavior under latency, timeouts, and recovery?

- Which fault should be injected, and what should be observed in queue depth, concurrency, errors, fallback, and recovery?
- How would you test the effect of cancellation and retries on the breaker and downstream load?

### Q15.5 [S] (Scenario) — Unsafe Chaos Experiment

**Scenario:** An experiment randomly terminates instances but defines neither a steady-state metric nor an abort condition.

**Question:** How would you redesign the experiment before running it?

- What hypothesis, scoped target, control group if appropriate, observation window, safety limits, and abort signals would you define?
- How would you ensure the system can be restored and that the experiment produces actionable learning?

### Q15.6 [S] — Disaster Recovery and Data Durability

**What are Recovery Time Objective (RTO) and Recovery Point Objective (RPO), and how would you test that a system meets them?**

- Consider backup integrity, restore time, replication lag, recent-write loss, dependency restoration, DNS/routing changes, and data consistency.
- Why is a successful compute failover insufficient evidence of end-to-end recovery?

### Q15.7 [S] (Scenario) — Failover Loses Writes

**Scenario:** Regional failover restores compute and routing, but some acknowledged recent writes are missing or inconsistent.

**Question:** Which recovery and data-consistency tests were missing, and what would you introduce?

- Define which writes may be lost under the agreed RPO and how reconciliation or replay operates.
- How would you test split-brain avoidance, replication lag, failback, and safe handling of in-flight operations?

### Q15.8 [S] (Scenario) — Untested Restore Procedure

**Scenario:** Disaster-recovery documentation exists, but nobody has restored backups in a controlled exercise.

**Question:** How would you create recurring, auditable evidence that restoration works within the required objectives?

- Include backup verification, isolated restore, application-level integrity checks, dependency recovery, timing, access controls, and evidence retention.
- How would findings update the runbook and be verified in a later exercise?

### Q15.9 [S] — Game Days and Safe Capacity Evidence

**What is a game day, and how would you organize one to test operational readiness without creating unacceptable risk?**

- How would you choose a scenario, define participants and observers, prepare abort criteria, and translate findings into owners and deadlines?
- When a production-like performance environment is unavailable, what safer alternatives could provide useful capacity evidence, and what uncertainty remains?

### Q15.10 [L] (Scenario) — Introducing Chaos Engineering

**Scenario:** An organization wants to introduce chaos engineering but has inconsistent observability and operational runbooks.

**Question:** How would you phase adoption so that the program builds evidence and trust rather than creating avoidable incidents?

- Which prerequisites and low-blast-radius experiments would come first?
- How would findings be prioritized, tracked, retested, and used to justify broader experiments?

### Q15.11 [L] (Scenario) — Resilience Assurance

**Scenario:** A critical system has multiple dependencies, regional recovery requirements, and limited fault-testing experience.

**Question:** Which failure modes would you test first, and how would you measure whether resilience is improving?

- Consider dependency latency/outage, process loss, data-store failover, queue backlog, restore, capacity depletion, and operator error.
- Which user-facing SLOs, RTO/RPO results, unresolved risks, and repeat-test evidence should guide investment?

### Q15.12 [A] (Scenario) — Enterprise Resilience Governance

**Scenario:** You are accountable for resilience and disaster-recovery assurance across systems with different criticality tiers.

**Question:** What minimum evidence would you require from each team, and how would exceptions be governed?

- How would testing cadence, blast-radius requirements, RTO/RPO, backup restoration, and regulator/customer obligations vary by risk tier?
- How would you handle a team that cannot meet its recovery objective, and who accepts the residual risk?

---

## 16. Production Verification & Release Confidence

### Q16.1 [S] — Smoke Tests and Synthetic Monitoring

**What should a post-deployment smoke test verify, and how does synthetic monitoring differ from Real User Monitoring (RUM)?**

- Distinguish deployment health, a scripted synthetic journey, and telemetry from actual user sessions.
- How would you keep synthetic transactions safe, identifiable, and non-disruptive to production data?

### Q16.2 [S] — Progressive Delivery and Canary Analysis

**How do canary releases, feature flags, shadow traffic, and progressive delivery reduce release risk, and what does each fail to guarantee?**

- Which technical and business metrics should influence rollout, and how would the comparison account for traffic mix and expected variance?
- How would you ensure shadow traffic cannot trigger duplicate external side effects?

### Q16.3 [S] — Release Risk and Required Checks

**How would you classify change risk and define required automated checks or manual reviews for each tier?**

- Consider data migrations, authorization changes, critical workflows, infrastructure changes, blast radius, and reversibility.
- Who can accept residual risk, how are exceptions recorded, and what evidence should accompany the decision?

### Q16.4 [S] (Scenario) — Technical Metrics Green, Business Outcome Red

**Scenario:** A canary has normal CPU, error, and latency metrics, but checkout completion drops sharply.

**Question:** How would you determine whether the new version is responsible and decide whether to halt or roll back rollout?

- Which business KPI, segmentation, control comparison, sample size, and time window would you inspect?
- How would business outcome signals be integrated into automated rollout policy without making it overly sensitive to noise?

### Q16.5 [S] (Scenario) — Unsafe Smoke Test

**Scenario:** Post-deployment smoke tests create real customer-like records, send notifications, and sometimes trigger billing.

**Question:** How would you redesign production verification to be safe and still prove that critical paths work?

- Consider synthetic identities, isolated tenant/account, explicit test markers, idempotency, cleanup, suppressed external side effects, and auditable access.
- What should happen if cleanup fails or a test transaction reaches a downstream system?

### Q16.6 [S] — Rollback and Production Telemetry

**What signals should trigger automated rollback, human investigation, or continued observation during a progressive rollout?**

- Consider technical health, business KPIs, data correctness, dependency health, and observability gaps.
- How would you distinguish an automatically reversible application change from a database or data migration that requires roll-forward recovery?

### Q16.7 [L] (Scenario) — Release Confidence for a Critical System

**Scenario:** You are designing release controls for a critical system where downtime and data corruption have substantial business impact.

**Question:** Which automated gates, manual decisions, progressive-delivery stages, and post-deployment checks would you require?

- How would you balance delivery speed, reversibility, monitoring readiness, and explicit risk acceptance?
- What release evidence must be preserved for incident review or audit?

### Q16.8 [A] (Scenario) — Enterprise Release Governance

**Scenario:** Teams across a platform have different release methods, while some systems are regulated or business-critical.

**Question:** What release-confidence controls would you standardize, and what should remain service-specific?

- How would you set risk tiers, minimum rollout signals, exception authority, and evidence requirements?
- How would you measure whether controls improve outcomes without encouraging teams to bypass them?

---

## 17. .NET & ASP.NET Core Testing

### Q17.1 [S] — .NET Test Frameworks and CLI

**How do xUnit, NUnit, and MSTest compare, and how would you use `dotnet test` to run and filter tests?**

- Compare discovery, assertions, lifecycle/fixture models, data-driven tests, parallelization behavior, and ecosystem support without assuming one framework is universally best.
- How would traits/categories and CI filters support different feedback stages?

### Q17.2 [S] — Fixtures and Test Lifecycle

**What is a test fixture, and how would you choose its lifecycle and scope in a .NET test suite?**

- Distinguish per-test setup from class, collection, assembly, or broader shared infrastructure where the framework supports those scopes.
- How would you prevent mutable entities, shared `DbContext` instances, or cached state from leaking across tests?

### Q17.3 [S] — `WebApplicationFactory` and Test Host

**What does `WebApplicationFactory<TEntryPoint>` provide for ASP.NET Core integration tests, and what are the limitations of the in-memory test server?**

- Which application pipeline components can be exercised, and which real hosting/network/environment behaviors may still require a deployed or containerized test?
- How would you preserve the production middleware pipeline while overriding only necessary dependencies?

### Q17.4 [S] — Service, Configuration, and Authentication Overrides

**How would you replace dependencies, override configuration, and configure test authentication in an ASP.NET Core integration test?**

- Which substitutions are safe for the purpose of the test, and which would bypass the behavior you need to verify?
- How would you separately test real authentication/authorization configuration so that a test-only scheme does not hide a production defect?

### Q17.5 [S] — HTTP Clients and Middleware Order

**How would you test outbound `HttpClient` behavior and verify that ASP.NET Core middleware is registered and ordered correctly?**

- Consider request/response serialization, timeouts, cancellation, retries, handlers, headers, error translation, and disposal.
- Which middleware-order defects can affect exception handling, authentication, authorization, routing, CORS, and response headers?

### Q17.6 [S] — Testcontainers and Real Infrastructure

**When would you use Testcontainers for .NET instead of an in-memory substitute, and how would you manage container lifecycle?**

- Consider real database, broker, cache, and protocol behavior; image pinning; readiness checks; reuse; logs; and cleanup.
- How would you make the tests robust to process cancellation and container startup failures in CI?

### Q17.7 [S] (Scenario) — Authentication Middleware Accidentally Bypassed

**Scenario:** An ASP.NET Core integration test replaces the database, but test setup also removes or bypasses authentication middleware.

**Question:** How would you restructure the test host so that it replaces the intended dependency without weakening the behavior under test?

- Which tests should use a deterministic test identity, and which should validate real authentication configuration and authorization policies?
- How would you prove the relevant production middleware is still executed?

### Q17.8 [S] (Scenario) — `ProblemDetails` Over-Assertion

**Scenario:** An integration test asserts an exact timestamp and trace identifier in a `ProblemDetails` response.

**Question:** Which assertions should be exact, which should be invariant-based, and why?

- Verify status, stable error type/code, relevant detail policy, content type, and contractually guaranteed fields.
- How would you test that diagnostic identifiers are present and propagated without hard-coding values generated per request?

### Q17.9 [S] (Scenario) — Mocked EF Core `DbSet`

**Scenario:** Tests mock `DbSet` and pass LINQ operations that the actual EF Core provider cannot translate to SQL.

**Question:** Which testing boundary would you use for query behavior, and what would stay in unit tests?

- Explain why a LINQ-to-Objects mock or the EF Core InMemory provider does not reproduce all relational semantics.
- How would you use the production database provider in focused integration tests?

### Q17.10 [S] (Scenario) — Background Service and Cancellation

**Scenario:** A `BackgroundService` test depends on timing and does not shut down cleanly; another test invokes an async method through `.Result` and hangs.

**Question:** How would you test background work, asynchronous completion, and cancellation without arbitrary sleeps or sync-over-async?

- Use bounded waits and observable signals; verify cancellation propagation, exception behavior, and host shutdown.
- How would you ensure the test fails clearly if the worker never completes?

### Q17.11 [S] — Tool Selection for UI, Benchmarks, and Load

**How would you choose among Playwright for .NET, BenchmarkDotNet, and service-level load-testing tools?**

- Match browser automation, microbenchmarking, and system load testing to the level of behavior being measured.
- What does each tool not prove, and how would results be correlated across layers?

### Q17.12 [L] (Scenario) — Standardizing .NET Testing

**Scenario:** You are standardizing .NET test tooling and ASP.NET Core integration tests across multiple teams.

**Question:** Which tools, templates, lifecycle patterns, and CI conventions would you standardize, and what should teams choose themselves?

- How would you manage framework/runtime upgrades, compatibility, container images, security updates, and migration from legacy tests?
- How would you measure adoption and test effectiveness without mandating one architecture?

### Q17.13 [A] (Scenario) — .NET Testing Platform Governance

**Scenario:** An enterprise needs consistent test quality across .NET services with different criticality, deployment models, and infrastructure dependencies.

**Question:** What would you require, what would you recommend, and how would exceptions be managed?

- Consider supported frameworks, test boundaries, real-provider coverage, security, diagnostics, CI reliability, and lifecycle cleanup.
- How would the platform enable teams instead of forcing them through a central bottleneck?

---
## 18. Flaky Test Engineering

### Q18.1 [S] — Reproducing and Diagnosing Flakiness

**How would you investigate a test that fails intermittently, and what evidence would you collect before changing it?**

- Consider failure frequency, run order, parallel execution, timing, resource pressure, network dependencies, environment drift, and data collisions.
- How would repeated runs, randomized ordering, traces, logs, and comparison of passing versus failing attempts narrow the cause?

### Q18.2 [S] — Timing, Races, State, and Environment

**What are the common causes of flaky tests, and how would you distinguish a test defect from a product defect or infrastructure problem?**

- Discuss fixed sleeps, unawaited tasks, shared state, eventual consistency, cleanup, resource exhaustion, time zones, and external services.
- Why is simply increasing the timeout often insufficient or actively harmful?

### Q18.3 [S] — Retries and Quarantine Policy

**How should a team use retries and quarantines without normalizing unreliable tests?**

- Distinguish diagnostic retries from a policy that allows a flaky test to appear green; preserve first-attempt failure data.
- What owner, ticket, expiry, impact assessment, and re-enable criteria should be mandatory?

### Q18.4 [S] — Flake Rate and Feedback Cost

**How would you measure flaky-test impact on engineering productivity and confidence?**

- Define a measurement denominator carefully; distinguish test failures, rerun passes, infrastructure failures, and confirmed product defects.
- How would you track wasted CI time, delayed merges, quarantine age, and trends without encouraging teams to suppress failures?

### Q18.5 [L] (Scenario) — Flakiness Across a Large Codebase

**Scenario:** A large test suite has recurring intermittent failures, automatic retries hide the first failure, and teams rarely repair quarantined tests.

**Question:** How would you establish an organization-wide program that finds causes and makes repairs sustainable?

- How would ownership, severity, quarantine expiry, CI dashboards, and escalation work?
- Which measures would show fewer false alarms and stronger release confidence rather than merely fewer reported failures?

### Q18.6 [A] (Scenario) — Flakiness Governance

**Scenario:** Some teams repeatedly accumulate flaky tests because delivery metrics reward speed and treat retry-green results as success.

**Question:** What policies and incentives would you change while preserving rapid delivery?

- How would you define acceptable retry behavior, blocking thresholds, risk-based exceptions, and accountability for repair?
- How would you prevent a central reliability process from becoming an approval bottleneck?

---

## 19. Test Architecture, Metrics & Governance

### Q19.1 [S] — Shared Test Infrastructure

**What test infrastructure should be shared across teams, and what should remain domain-specific?**

- Consider provisioning, fixtures, data generation, contract registries, reusable diagnostics, and service-specific builders.
- How would you prevent shared helpers from hiding setup requirements or becoming a breaking-change bottleneck?

### Q19.2 [S] — Diagnostics and Traceability

**How would you standardize diagnostic artifacts and correlate failures across services?**

- Consider structured logs, traces, correlation identifiers, environment/version metadata, HTTP details, server logs, and timestamps.
- How would you avoid exposing credentials, tokens, personal data, or confidential payloads in test artifacts?

### Q19.3 [S] — Quality Metrics

**Which quality and delivery metrics would you use to understand whether a testing strategy is effective?**

- Discuss escaped defects, change failure rate, time to detect and repair, flake rate, feedback time, critical-journey coverage, and mutation score where appropriate.
- Define denominators, time windows, segmentation, and known limitations so the measures remain interpretable.

### Q19.4 [S] — Coverage and Mutation Metrics

**Why can line coverage be a poor performance target, and how can mutation score add evidence without becoming another misleading target?**

- How would you combine coverage with risk, assertion quality, test-level coverage, production defects, and review of important business invariants?
- What would you do if a team met a numerical target while meaningful defects continued to escape?

### Q19.5 [S] — Ownership of Quality

**Who should own automated tests, and how should responsibilities be divided among developers, quality engineers, product owners, and platform teams?**

- Distinguish accountability for product quality from specialist expertise in exploration, test strategy, tooling, and risk.
- How would acceptance criteria and test evidence be agreed without creating a handoff in which one group “owns quality” for everyone else?

### Q19.6 [S] — Risk Tiers and Exceptions

**How would you define risk tiers for systems and changes, and translate them into minimum verification requirements?**

- Consider criticality, data sensitivity, regulatory obligations, external exposure, reversibility, and failure impact.
- How should exceptions be approved, recorded, time-limited, and reviewed after incidents or architectural changes?

### Q19.7 [S] (Scenario) — Rising Cost, Flat Confidence

**Scenario:** Test infrastructure costs keep rising while release confidence and escaped-defect rates show little improvement.

**Question:** How would you find and retire low-value testing while avoiding a false economy?

- Assess redundant suites, low-value environments, flaky reruns, idle capacity, coverage gaps, and escaped-defect patterns.
- How would you pilot changes and monitor whether cost reduction affects detection or release outcomes?

### Q19.8 [L] (Scenario) — Shared Test Platform

**Scenario:** You are designing a shared test platform for many teams; centrally owned infrastructure risks becoming a bottleneck.

**Question:** What capabilities, service expectations, and contribution model would you establish?

- Consider self-service environments, contract verification, test data, artifact storage, browser workers, observability, templates, and safe defaults.
- How would you balance platform standards, adoption, versioning, cost, and team autonomy?

### Q19.9 [L] (Scenario) — Enterprise Quality Strategy

**Scenario:** The organization wants minimum quality standards, but its teams work on systems with very different risk profiles and regulatory obligations.

**Question:** How would you design a tiered enterprise quality strategy that is measurable and proportionate?

- What controls are mandatory, recommended, or risk-dependent?
- How would you incorporate domain-specific requirements and measure outcomes beyond technical activity metrics?

### Q19.10 [L] (Scenario) — Quality Culture and Responsibilities

**Scenario:** Teams view quality engineers as gatekeepers and developers as responsible only for implementation.

**Question:** How would you change responsibilities and day-to-day behavior so quality becomes a shared engineering concern?

- What would you change in planning, reviews, incident learning, acceptance criteria, and coaching?
- How would you assess cultural improvement without relying only on surveys or test counts?

### Q19.11 [A] (Scenario) — Enterprise Quality Governance

**Scenario:** You govern quality across many teams, platforms, and regulated systems, and leadership wants both faster delivery and defensible evidence of control.

**Question:** What would you standardize, what would remain local, and how would you demonstrate program effectiveness?

- How would you set risk-tiered minimums, manage exceptions, preserve audit evidence, and avoid central approval becoming a bottleneck?
- How would you combine engineering outcomes, operational risk, customer impact, and delivery performance to evaluate success?

---

## 20. Code Reading & Debugging

For each snippet, ask the candidate to explain the test's behavior, identify what it does and does not prove, and propose a correction. Do not assume every test is wrong in every context; candidates should state the contract and assumptions behind their recommendations.

### Q20.1 [S] (Code) — Testing a Private Implementation Detail

**What is the risk in this test, and how would you choose a better test boundary?**

```csharp
[Fact]
public void CalculateDiscount_ReturnsCorrectValue()
{
    var service = new PricingService();
    var result = service.CalculateDiscountInternal(100m, 0.1m);
    Assert.Equal(90m, result);
}
```

- What would justify testing the calculation through a public behavior rather than calling a private/internal helper directly?

### Q20.2 [S] (Code) — Fixed Delay for Async Completion

**Why is the synchronization in this test unreliable, and how would you rewrite it?**

```csharp
[Fact]
public async Task Order_Completes_Async()
{
    await _service.PlaceOrderAsync(order);
    await Task.Delay(2000);
    Assert.True(order.IsCompleted);
}
```

- Is `PlaceOrderAsync` expected to complete the work itself, or does it enqueue background work? How should the test observe the contract in either case?
- How would you use an explicit completion signal or bounded condition wait instead of guessing a delay?

### Q20.3 [S] (Code) — Static Shared State

**What makes these tests dependent on execution order, and how would you make them independent?**

```csharp
private static readonly List<Order> Orders = new();

[Fact]
public void Test1() => Orders.Add(new Order());

[Fact]
public void Test2() => Assert.Single(Orders);
```

- How might parallelization, reruns, or a previous test invocation affect the result?

### Q20.4 [S] (Code) — Hidden Test Ordering Dependency

**What is wrong with this pair of tests, and how should the behavior be verified?**

```csharp
[Fact]
public void CreateUser() => _userId = _service.Create("a@b.com");

[Fact]
public void GetUser() => Assert.NotNull(_service.Get(_userId));
```

- What happens if the runner reorders or parallelizes them, or if the process starts with `_userId` unset?
- How would you arrange and assert the create-and-read workflow without coupling independent test cases?

### Q20.5 [S] (Code) — Mocking a Value Object

**What assumptions does this mock make, and what would you test or mock instead?**

```csharp
var mockMoney = new Mock<Money>();
mockMoney.Setup(m => m.Amount).Returns(100m);
```

- Consider whether `Money` is a value object, whether its members are mockable, and whether mocking it bypasses meaningful behavior.
- Under what circumstances would a fake or a real `Money` instance be more appropriate?

### Q20.6 [S] (Code) — Weak Assertions

**What does this assertion pair prove, and what business behavior remains unverified?**

```csharp
Assert.NotNull(result);
Assert.True(result.Id > 0);
```

- Which relevant fields, state transitions, invariants, or persisted outcomes should be asserted for the behavior under test?

### Q20.7 [S] (Code) — Live External Dependency

**What risks does this test introduce, and how would you test the HTTP client without relying on a public service?**

```csharp
[Fact]
public async Task GetWeather_ReturnsData()
{
    using var client = new HttpClient();
    var result = await client.GetStringAsync("https://api.weather.com/...");
    Assert.Contains("temp", result);
}
```

- How would you test request construction, response handling, timeouts, and error cases with a controlled HTTP handler?
- Which small live-provider smoke test, if any, would still be justified?

### Q20.8 [S] (Code) — EF Core InMemory Provider

**What does this setup allow you to test, and what important relational behavior does it not reproduce?**

```csharp
var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseInMemoryDatabase("test")
    .Options;
```

- Consider SQL translation, constraints, transaction semantics, relational behavior, and provider-specific behavior.
- Which tests should use the real database provider?

### Q20.9 [S] (Code) — Brittle Browser Locator

**What makes this locator vulnerable to unrelated UI changes, and how would you replace it?**

```csharp
await page.ClickAsync(".btn-primary.submit-order");
```

- Which accessible role/name or stable test attribute would express the intended user action?
- How would you ensure the locator selects the correct element if multiple similar buttons exist?

### Q20.10 [S] (Code) — Swallowed Failures and Hidden Retries

**What does this retry loop hide, and how would you preserve useful diagnostics while making the test reliable?**

```csharp
[Fact]
public async Task Flaky_Test()
{
    for (var i = 0; i < 5; i++)
    {
        try
        {
            await _service.DoAsync();
            break;
        }
        catch
        {
        }
    }
}
```

- What happens if all attempts fail, and what if the operation has already caused a side effect?
- How should a test distinguish a retryable infrastructure condition from a product assertion failure?

### Q20.11 [S] (Code) — Over-Specified Diagnostic Fields

**What is brittle about this assertion, and which parts of the response should be asserted precisely?**

```csharp
Assert.Equal("2025-01-01T00:00:00Z", problem.Timestamp);
```

- Which timestamp formats or fields are part of the API contract, and which values are generated per request?
- How would you verify the presence and semantics of a timestamp without hard-coding a volatile value?

### Q20.12 [S] (Code) — Sync-Over-Async

**Why can this test deadlock or obscure asynchronous failures, and how should it be written?**

```csharp
[Fact]
public void GetData_Returns()
{
    var result = _service.GetDataAsync().Result;
    Assert.NotNull(result);
}
```

- What changes when the test method returns `Task` and uses `await`?

### Q20.13 [S] (Code) — Database Test Isolation

**What can make this test pass alone but fail in a shared database, and how would you isolate it?**

```csharp
[Fact]
public async Task CreateOrder()
{
    await _db.Orders.AddAsync(new Order());
    await _db.SaveChangesAsync();
    Assert.Equal(1, await _db.Orders.CountAsync());
}
```

- Why might counting all rows be an invalid assertion if the database contains data from other tests?
- How would you use per-test data, an isolated database/schema, or safe cleanup while exercising the real provider?

### Q20.14 [S] (Code) — No Meaningful Assertion

**What does this test establish, and what should it verify instead?**

```csharp
[Fact]
public void Process_DoesNotThrow()
{
    _service.Process(input);
}
```

- When is “does not throw” itself a valid requirement, and how could success, state changes, emitted events, or side effects be verified?

### Q20.15 [S] (Code) — Hard-Coded Time

**What assumptions make this expiry test fragile, and how would you control time?**

```csharp
[Fact]
public void IsExpired_ReturnsTrue()
{
    var policy = new Policy { Expiry = new DateTime(2020, 1, 1) };
    Assert.True(policy.IsExpired());
}
```

- How would you test just-before, exact-boundary, and just-after expiry, including UTC/local-time semantics where relevant?
- How could an injected clock make the test explicit and deterministic?

### Q20.16 [S] (Code) — Cancellation Not Tested

**What does this test prove about cancellation, and what cases are missing?**

```csharp
[Fact]
public async Task LongRunning_Completes()
{
    await _service.RunAsync(CancellationToken.None);
}
```

- How would you trigger cancellation deterministically and verify it is observed and propagated according to the contract?
- How would you prevent a broken implementation from hanging the test indefinitely?

### Q20.17 [S] (Code) — Interaction Without Argument Verification

**What is missing from this mock verification, and when would this interaction be meaningful to assert?**

```csharp
mockRepo.Verify(
    r => r.SaveAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()),
    Times.Once);
```

- How would you verify that the saved order contains the expected business state without coupling the test to irrelevant implementation details?
- Would an integration test be needed to establish that persistence actually works?

### Q20.18 [S] (Code) — Shared File Collision

**What parallel-safety and cleanup risks does this test introduce, and how would you improve it?**

```csharp
[Fact]
public async Task WritesToSharedFile()
{
    await File.WriteAllTextAsync("test.txt", "data");
}
```

- How would unique temporary paths, deterministic content, assertions, and `try/finally` or fixture cleanup help?
- What should happen when cancellation or a failed assertion interrupts the test?

### Q20.19 [S] (Code) — Insufficient Input Coverage

**What confidence does this single example provide, and which additional cases would you choose from the calculator's specification?**

```csharp
[Fact]
public void Calculate_ReturnsZero()
{
    Assert.Equal(0, _calculator.Calculate(0));
}
```

- How would equivalence partitions, boundaries, invalid inputs, negative values, overflow, and property-based testing apply if permitted by the contract?

### Q20.20 [S] (Code) — Incorrect Error-Status Expectation

**How would you determine the correct expected status and response contract for a missing order?**

```csharp
var response = await _client.GetAsync("/orders/999");
Assert.Equal(HttpStatusCode.InternalServerError, response.StatusCode);
```

- Which status is correct under the API's documented semantics, and could a deliberate non-disclosure policy affect the response?
- What would you assert about the error schema and ensure is absent, such as internal exception details?

---

## 21. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Use these to assess diagnosis, risk prioritization, trade-offs, communication, and prevention across multiple testing boundaries. Avoid asking every follow-up mechanically; select the ones that expose the candidate's reasoning.

### Q21.1 [S] (Scenario) — Flaky E2E Suite

**Scenario:** An end-to-end suite fails about 20% of the time in CI, and reruns frequently pass.

**Question:** How would you diagnose the failure pattern and decide which repairs to make first?

- What evidence would distinguish timing, data, environment, product race, and infrastructure causes?
- How would you use retry results without hiding genuine product defects?
- What ownership and verification would prevent recurrence?

### Q21.2 [S] (Scenario) — Production Defects Despite Green Tests

**Scenario:** The automated suite is green, but users continue to find production defects.

**Question:** How would you identify which risks the current portfolio fails to cover and improve it without simply adding more tests everywhere?

- How would you map incidents to missing assumptions, test boundaries, assertions, or environment differences?
- Which critical-path, contract, exploratory, security, or production-verification checks would you add?
- How would you measure changes in escaped defects and time to detect or repair?

### Q21.3 [S] (Scenario) — Cross-Service Failure After Deployment

**Scenario:** Each service passes its own tests, but a deployed customer journey fails after independently released services integrate.

**Question:** How would you diagnose the failure and choose the right mix of contract, integration, and E2E checks?

- How would you identify schema, configuration, identity, routing, timing, and version-skew mismatches?
- Which compatibility gates or representative journey tests would prevent recurrence without duplicating every lower-level test?

### Q21.4 [S] (Scenario) — Production Performance Regression

**Scenario:** Latency and timeout rates increase after a release even though the existing performance suite passed.

**Question:** How would you determine the cause and improve regression detection?

- Compare workload, data distribution, deployment configuration, dependency health, traces, saturation, and release baselines.
- How would you decide whether to roll back, mitigate, or continue investigation?
- Which repeatable performance checks and SLO-based alerts would prevent recurrence?

### Q21.5 [S] (Scenario) — Security Finding Missed by Automation

**Scenario:** A penetration test finds a security flaw that existing automation missed.

**Question:** How would you fix the immediate problem and improve detection for the broader class of vulnerability?

- What threat-model, authorization, abuse-case, and regression tests need to change?
- Which checks belong in CI, which require manual assessment, and how would you verify remediation?

### Q21.6 [S] (Scenario) — Migration Failure in Production

**Scenario:** A database migration fails against real production data, although it passed on an empty database in pre-production.

**Question:** How would you manage recovery and redesign migration verification?

- Which rollback or roll-forward options preserve data integrity, and what evidence would determine the safest path?
- How would you add realistic data, supported-version upgrades, lock/runtime checks, and compatibility tests for mixed application versions?
- How would you verify the revised migration procedure in a production-like environment?

### Q21.7 [S] (Scenario) — Inconsistent or Sensitive Test Data

**Scenario:** Test datasets are stale and inconsistent, and a review discovers that some contain real personal data.

**Question:** What would you do immediately, and how would you establish a sustainable test-data lifecycle?

- How would you limit exposure, remove or rotate compromised data, investigate access, and preserve any required evidence?
- How would synthetic generation, masking, access control, retention, and deletion be governed?
- How would you retain realistic relationships and distributions without retaining unnecessary personal information?

### Q21.8 [S] (Scenario) — Staging Differs From Production

**Scenario:** A release works in staging but fails in production because of configuration, dependency versions, permissions, or topology differences.

**Question:** How would you find the material differences and prevent a repeat?

- Which configuration, infrastructure, dependency, identity, data-volume, and routing differences should be inspected?
- How would automated provisioning, environment health checks, drift detection, and safe post-deployment verification help?

### Q21.9 [S] (Scenario) — Undiagnosable CI Failure

**Scenario:** CI reports only a failed assertion; there are no useful request traces, server logs, environment versions, or test artifacts.

**Question:** What diagnostic standards would you introduce, and how would you protect sensitive information?

- Which artifacts should be captured automatically for API, browser, database, and distributed-system tests?
- How would correlation identifiers connect client-side failure to server-side activity?
- How would artifact access, redaction, retention, and cleanup be enforced?

### Q21.10 [S] (Scenario) — Legacy Test Suite With No Documentation

**Scenario:** You inherit a large legacy test suite with unclear ownership, long runtime, and unreliable failures.

**Question:** How would you assess the suite and sequence improvements while keeping feature delivery moving?

- Which tests are trusted, redundant, slow, flaky, or protecting critical behavior?
- How would you prioritize characterization, repair, isolation, and replacement work?
- What evidence would justify deleting a test rather than merely reducing its runtime?

### Q21.11 [L] (Scenario) — Microservice Contract Strategy

**Scenario:** Hundreds of services have no consistent contract-testing strategy, and cross-team integration failures occur weekly.

**Question:** What platform and governance would you establish, and how would you sequence adoption?

- Define contract ownership, registration, provider verification, compatibility policy, version-skew testing, and deployment integration.
- How would you support teams with legacy consumers or providers that cannot adopt immediately?
- Which outcome measures would show that compatibility failures are decreasing?

### Q21.12 [L] (Scenario) — Critical-System Capacity Without a Production-Like Environment

**Scenario:** A critical platform cannot afford a fully production-sized performance environment, but leadership needs credible capacity evidence.

**Question:** How would you design a safe and defensible performance-assurance approach, including build-versus-buy choices?

- Consider representative workload, scalable subsets, dependency virtualization, production telemetry, controlled tests, and the limits of extrapolation.
- How would you validate the model and communicate uncertainty, cost, and residual risk?

### Q21.13 [L] (Scenario) — Coverage as the Primary Quality Target

**Scenario:** Leadership rewards teams for line coverage, and teams optimize the number while customer defects remain unchanged.

**Question:** How would you change the quality scorecard and handle resistance to the new approach?

- Which measures would combine escaped defects, critical risks, feedback time, flakiness, change failure rate, and production outcomes?
- How would you avoid replacing one simplistic target with another and show that the new measures support better decisions?

### Q21.14 [L] (Scenario) — Quality Ownership Dispute

**Scenario:** Developers say test automation belongs to quality engineers; quality engineers say developers should own it.

**Question:** How would you structure responsibility so testing is shared without losing specialist quality expertise?

- How would developers, quality engineers, product owners, and platform teams contribute at planning, implementation, exploration, and release stages?
- How would you prevent a gatekeeping silo and resolve gaps in accountability?

### Q21.15 [L] (Scenario) — Disaster Recovery Has Never Been Tested

**Scenario:** A critical service has a documented disaster-recovery plan, but restoration and failover have never been rehearsed.

**Question:** How would you establish an auditable program of recovery exercises?

- How would you sequence isolated backup restoration, application-level integrity checks, dependency recovery, failover, failback, and full recovery exercises?
- How would RTO/RPO evidence, findings, owners, and retests be incorporated into the runbook and risk register?

### Q21.16 [L] (Scenario) — Rising Test-Infrastructure Costs

**Scenario:** Test infrastructure and pipeline costs are rising while confidence in releases remains flat.

**Question:** How would you investigate the value of the existing suites and environments, then reduce cost safely?

- Assess idle capacity, duplicate checks, expensive fixtures, flake-driven reruns, feedback latency, and defects each boundary catches.
- How would you pilot changes and monitor for degraded detection, increased escaped defects, or longer recovery time?

### Q21.17 [A] (Scenario) — Enterprise Quality Strategy

**Scenario:** You are responsible for an enterprise quality strategy across teams, products, architectures, and regulated systems.

**Question:** How would you define risk tiers, minimum verification standards, governance, and measures of success while preserving team autonomy?

- Which requirements are mandatory, recommended, or conditional on system risk?
- How would you govern exceptions, audit evidence, platform capabilities, domain-specific extensions, and remediation of unmet requirements?
- How would you measure customer and operational outcomes, delivery performance, and risk reduction beyond raw test metrics?
