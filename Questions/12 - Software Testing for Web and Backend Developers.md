# Software Testing for Web & Backend Developers — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering testing fundamentals, test design, unit and integration testing, contract and browser testing, performance and security testing, resilience engineering, and quality governance for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on testing and quality practices; ASP.NET Core hosting, EF Core, identity, and web platform topics have separate banks.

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

**Q1.1 [J]** Why do we test software?

- **Q1.1.1:** What is the difference between defect prevention and defect detection, and which is more valuable?

**Q1.2 [J]** What is verification, and what is validation, and how do they differ?

**Q1.3 [J]** What is a test oracle, and why does it matter?

**Q1.4 [M]** What is a false positive, and what is a false negative in a test suite?

- **Q1.4.1:** Which is worse in a test suite, and why?

**Q1.5 [M]** What is test coverage, and how does it differ from test confidence?

**Q1.6 [M]** What is risk-based testing, and how would you apply it to a new feature?

**Q1.7 [S] (Scenario)** A product owner asks you whether high code coverage means the application is safe to release.

- **Q1.7.1:** How would you explain the difference between coverage and confidence?
- **Q1.7.2:** What metrics would you use instead of coverage?

**Q1.8 [L] (Scenario)** You need to establish a testing culture in a team that has none.

- **Q1.8.1:** What would you do first?
- **Q1.8.2:** How would you measure whether the culture is improving?

---

## 2. Test Qualities & Structure

**Q2.1 [J]** What makes a test deterministic, and why is determinism important?

**Q2.2 [J]** What makes a test repeatable?

**Q2.3 [M]** What does test isolation mean, and why is shared state dangerous?

**Q2.4 [M]** What does "fast enough for its feedback loop" mean, and how fast should unit and integration tests be?

**Q2.5 [S]** What makes a test readable, maintainable, and diagnosable?

- **Q2.5.1:** What should a failure message include so the reader can act on it?

**Q2.6 [S]** What is Arrange, Act, Assert, and how does it relate to Given, When, Then?

**Q2.7 [S]** Why should a test verify one clear behavior, and when is it acceptable to assert multiple things?

**Q2.8 [S]** How would you name a test, and what naming conventions would you use?

**Q2.9 [S]** Why must tests be independent, and what happens when they are not?

**Q2.10 [L] (Scenario)** You are reviewing a test for quality.

- **Q2.10.1:** What would you check for?
- **Q2.10.2:** How would you coach the author without discouraging them?

---

## 3. Test Levels & Purposes

**Q3.1 [J]** What is a unit test, what is an integration test, and what is an end-to-end test?

- **Q3.1.1:** How do they differ from each other?

**Q3.2 [M]** What is a component test, and how does it differ from a unit test?

**Q3.3 [M]** What is system testing, and what is acceptance testing?

**Q3.4 [S]** How do you choose the right test level for a behavior, and what factors matter?

**Q3.5 [S]** How do unit, integration, and E2E tests differ in cost and confidence, and when would you use each?

**Q3.6 [S] (Scenario)** A team proposes full E2E coverage for every requirement.

- **Q3.6.1:** How would you balance confidence, feedback time, and maintenance cost?
- **Q3.6.2:** What alternative portfolio would you propose?

**Q3.7 [J]** What is functional testing, and what is regression testing?

**Q3.8 [J]** What is smoke testing, and what is sanity testing?

**Q3.9 [M]** What is exploratory testing, and how does it differ from scripted testing?

**Q3.10 [M]** What is non-functional testing? Give examples.

**Q3.11 [S]** How do smoke, sanity, and regression testing differ, and when would you run each?

**Q3.12 [S] (Scenario)** A regulated system requires traceability from requirements to evidence.

- **Q3.12.1:** How would you automate this without making tests implementation-bound?

**Q3.13 [L] (Scenario)** You are designing a test strategy across levels for a new system.

- **Q3.13.1:** How would you decide the shape of the portfolio?
- **Q3.13.2:** How would you justify the choices to stakeholders?

**Q3.14 [L] (Scenario)** You must decide which test purposes to prioritize for a release with a short deadline.

- **Q3.14.1:** What factors would drive prioritization?

**Q3.15 [A] (Scenario)** You are governing test-level standards across teams.

- **Q3.15.1:** What would you standardize, and what would you leave to each team?
- **Q3.15.2:** How would you measure whether the standards are helping?

---

## 4. Unit Testing

**Q4.1 [J]** What is a unit test, and what makes a good one?

**Q4.2 [J]** Why should unit tests be fast?

**Q4.3 [M]** What does "test public behavior, not implementation" mean, and why is it important?

**Q4.4 [M]** What is a pure function, and why is it easy to test?

**Q4.5 [M]** What are edge cases, and how would you find them?

**Q4.6 [S] (Scenario)** A unit test fails whenever a private helper method is refactored, although behavior is unchanged.

- **Q4.6.1:** How would you redesign the test boundary?

**Q4.7 [S] (Scenario)** A service has hundreds of mock expectations, and small changes break dozens of tests.

- **Q4.7.1:** Which dependencies should remain mocked?
- **Q4.7.2:** How would you restructure the tests?

**Q4.8 [S] (Scenario)** A date-sensitive test fails after midnight or in another time zone.

- **Q4.8.1:** How would you control time?
- **Q4.8.2:** What behavior should the test actually verify?

**Q4.9 [S] (Scenario)** An async test passes locally but sometimes exits before background work completes in CI.

- **Q4.9.1:** Which awaiting and synchronization problem would you investigate?
- **Q4.9.2:** How would you rewrite the test?

**Q4.10 [S] (Scenario)** A retry test uses real delays and takes several seconds.

- **Q4.10.1:** How would controllable time or policy callbacks improve it?

**Q4.11 [S] (Scenario)** A test verifies that a repository method was called but never checks the resulting business outcome.

- **Q4.11.1:** What confidence is missing?
- **Q4.11.2:** How would you rewrite the assertion?

**Q4.12 [S] (Scenario)** Two tests pass alone but fail when run together.

- **Q4.12.1:** Which shared state, static data, environment, and cleanup causes would you inspect?

**Q4.13 [S] (Scenario)** Code coverage is high, but mutation testing shows many changes survive.

- **Q4.13.1:** What does that reveal about the assertions?
- **Q4.13.2:** What would you change about the test suite?

**Q4.14 [S]** How would you test dependency boundaries, and when would you use a test double?

**Q4.15 [L] (Scenario)** You inherit a legacy codebase with almost no unit tests.

- **Q4.15.1:** How would you introduce unit testing incrementally?
- **Q4.15.2:** What would you avoid doing on day one?

**Q4.16 [A] (Scenario)** You are establishing unit testing standards for a platform.

- **Q4.16.1:** What standards would you set, and what would you leave to team judgment?

---

## 5. Integration & Database Testing

**Q5.1 [J]** What is an integration test, and how does it differ from a unit test?

**Q5.2 [M]** What is a component integration test, and what is a system integration test?

**Q5.3 [M]** Why test database integration, and why test file or object storage integration?

**Q5.4 [S] (Scenario)** EF Core tests pass with an in-memory substitute but fail against SQL Server.

- **Q5.4.1:** Which relational behaviors were not exercised?
- **Q5.4.2:** What real-provider or container-based testing would you introduce?

**Q5.5 [S] (Scenario)** Integration tests share one database and fail during parallel execution.

- **Q5.5.1:** How would you isolate data without making the suite prohibitively slow?

**Q5.6 [S] (Scenario)** A migration succeeds on an empty database but fails on realistic production data.

- **Q5.6.1:** What migration tests and datasets were missing?
- **Q5.6.2:** How would you add them to the pipeline?

**Q5.7 [S] (Scenario)** Tests roll back each transaction, but code opens a second connection that does not participate.

- **Q5.7.1:** How would you redesign isolation and cleanup?

**Q5.8 [S] (Scenario)** A test uses a mocked message broker and misses a serialization incompatibility.

- **Q5.8.1:** Which real integration boundary should be added?
- **Q5.8.2:** How would you keep the test fast enough for routine runs?

**Q5.9 [S] (Scenario)** A third-party sandbox is slow and unreliable.

- **Q5.9.1:** How would you divide contract, virtualized, and limited live integration tests?

**Q5.10 [S] (Scenario)** Containerized integration tests dominate CI startup time.

- **Q5.10.1:** How would fixture scope, reuse, and parallelism improve feedback safely?

**Q5.11 [S] (Scenario)** Database tests use one tiny dataset and never expose a missing index.

- **Q5.11.1:** Where should performance-realistic data be introduced?
- **Q5.11.2:** What would you standardize across the team?

**Q5.12 [S]** What is the smallest realistic boundary for an integration test, and what factors would you consider?

**Q5.13 [L] (Scenario)** You are designing an integration testing strategy.

- **Q5.13.1:** What real dependencies would you exercise, and which would you virtualize?
- **Q5.13.2:** How would you keep the suite fast and deterministic?

**Q5.14 [A] (Scenario)** You are governing integration testing across a microservice estate.

- **Q5.14.1:** What platform capabilities would you provide?
- **Q5.14.2:** How would you detect teams whose integration tests are ineffective?

---

## 6. API & Contract Testing

**Q6.1 [J]** What should an API test verify — status codes, response body, headers?

**Q6.2 [M]** What is schema validation, and why is it important?

**Q6.3 [M]** What headers should be tested, and which ones matter most?

**Q6.4 [S]** How would you test validation errors, and what would you assert?

**Q6.5 [S]** How would you test authentication and authorization on an API?

**Q6.6 [S] (Scenario)** An endpoint returns `200` for every error and encodes failure in the JSON body.

- **Q6.6.1:** Which functional and contract assertions would detect the problem?
- **Q6.6.2:** What would you change about the API contract?

**Q6.7 [S] (Scenario)** A role-based test passes, but users can update resources owned by another tenant.

- **Q6.7.1:** How would you build the authorization matrix?
- **Q6.7.2:** How would you test across every role, resource, and tenant combination?

**Q6.8 [S]** What is a provider contract, and what is a consumer contract?

**Q6.9 [S]** What is request and response compatibility, and how would you test it?

**Q6.10 [S]** What is consumer-driven contract testing, and how does it differ from provider-driven?

**Q6.11 [S]** What is additive evolution, and why is it safer?

**Q6.12 [S] (Scenario)** A provider adds a required response field, and independently deployed consumers fail.

- **Q6.12.1:** Which compatibility and contract policy was missing?
- **Q6.12.2:** How would you prevent recurrence?

**Q6.13 [S]** How do contract tests differ from end-to-end tests, and when would you use each?

**Q6.14 [S] (Scenario)** You need to test property-level authorization on a shared API.

- **Q6.14.1:** What would you test, and what would you assert?

**Q6.15 [S] (Scenario)** A provider and a consumer must remain compatible across multiple versions.

- **Q6.15.1:** How would you test version skew?
- **Q6.15.2:** Where would you run the checks?

**Q6.16 [L] (Scenario)** You are designing a contract-testing strategy for a platform.

- **Q6.16.1:** What would you standardize across teams?
- **Q6.16.2:** How would you handle providers or consumers that cannot adopt the standard immediately?

**Q6.17 [A] (Scenario)** You are governing API and event contracts across many teams.

- **Q6.17.1:** What governance would you put in place?
- **Q6.17.2:** How would you measure whether contracts are holding?

---

## 7. Web UI, Browser E2E & Component Testing

**Q7.1 [J]** What should a UI test verify — user-visible behavior, layout, or both?

**Q7.2 [M]** What makes a stable element locator, and why does it matter?

**Q7.3 [M]** What is form validation testing, and what would you cover?

**Q7.4 [S]** How would you test navigation, and what about responsive behavior?

**Q7.5 [S]** What accessibility basics would you test, and how would you automate them?

**Q7.6 [S] (Scenario)** Browser tests create all prerequisites through the UI and take an hour.

- **Q7.6.1:** How would API-assisted setup preserve useful coverage?
- **Q7.6.2:** What would you reserve for true end-to-end?

**Q7.7 [S] (Scenario)** An E2E test uses fixed sleeps and fails under slower CI load.

- **Q7.7.1:** How would condition-based waiting and diagnostics replace them?
- **Q7.7.2:** What evidence would you capture on failure?

**Q7.8 [S] (Scenario)** Every service passes its own tests, but checkout fails after deployment.

- **Q7.8.1:** Which cross-service journey and contract boundaries need coverage?
- **Q7.8.2:** Where would you add that coverage without duplicating lower-level tests?

**Q7.9 [S] (Scenario)** UI tests rely on CSS classes that designers frequently rename.

- **Q7.9.1:** Which user-facing or accessible locators are more stable?
- **Q7.9.2:** How would you enforce their use?

**Q7.10 [S] (Scenario)** An E2E test retries three times and eventually passes, hiding a race condition.

- **Q7.10.1:** How should retries and quarantine be handled?
- **Q7.10.2:** How would you find the underlying race?

**Q7.11 [S]** What is component behavior, and how would you test it?

**Q7.12 [S]** How do component tests differ from browser E2E tests, and when would you use each?

**Q7.13 [S]** How would you test a frontend component that depends on an API, and what would you mock?

**Q7.14 [S]** What is network-boundary mocking, and when would you use it?

**Q7.15 [L] (Scenario)** You are designing a critical-journey E2E suite for a large application.

- **Q7.15.1:** How would you identify the journeys worth automating?
- **Q7.15.2:** How would you keep the suite fast and stable?

**Q7.16 [A] (Scenario)** You are governing E2E and UI testing across many teams.

- **Q7.16.1:** What would you standardize, and what would you leave local?
- **Q7.16.2:** How would you balance browser and device coverage against cost?

---

## 8. Test Doubles

**Q8.1 [J]** What is a dummy, a stub, a mock, and a fake?

**Q8.2 [M]** What is a spy, and how does it differ from a mock?

**Q8.3 [M]** What is state-based verification, and what is interaction-based verification?

**Q8.4 [S]** When should a dependency be mocked, and when should it not be?

**Q8.5 [S] (Scenario)** A service has hundreds of mock expectations, and small changes break dozens of tests.

- **Q8.5.1:** Which dependencies should remain mocked, and which should be replaced with a fake?
- **Q8.5.2:** How would you restructure the tests?

**Q8.6 [S]** What is a strict mock, what is a loose mock, and when would you use each?

**Q8.7 [S]** How would you decide between a fake, a stub, and a spy?

**Q8.8 [S]** Why should mocks be reserved for architectural boundaries, and what happens if you mock value objects?

**Q8.9 [S]** What is the risk of overspecified tests, and how would you prevent it?

**Q8.10 [S] (Scenario)** A test verifies that a repository method was called but never checks the resulting business outcome.

- **Q8.10.1:** What confidence is missing, and how would you rewrite it?

**Q8.11 [S]** How would you verify outcomes before interactions, and why is that usually better?

**Q8.12 [L] (Scenario)** You are establishing test-double standards for a codebase.

- **Q8.12.1:** What guidelines would you set?
- **Q8.12.2:** How would you enforce them?

**Q8.13 [A] (Scenario)** You must balance test doubles against real integration across a platform.

- **Q8.13.1:** Where would you insist on real integration?
- **Q8.13.2:** How would you keep the cost manageable?

---

## 9. Test Design Techniques & Test-First Practices

**Q9.1 [M]** What is equivalence partitioning, and how would you use it?

**Q9.2 [M]** What is boundary-value analysis, and why is it important?

**Q9.3 [M]** What is a decision table, and when would you use one?

**Q9.4 [S]** What is state-transition testing, and when is it useful?

**Q9.5 [S]** How would you test error and exception paths, and what would you cover?

**Q9.6 [S]** What is parameterized testing, and when would you use it?

**Q9.7 [S]** How would you test async and cancellation behavior, and what would you verify?

**Q9.8 [S]** How would you abstract time, randomness, and identifiers to make tests controllable?

**Q9.9 [S] (Scenario)** A date-sensitive test fails after midnight or in another time zone.

- **Q9.9.1:** How would you control time?
- **Q9.9.2:** What behavior should the test actually verify?

**Q9.10 [M]** What is Test-Driven Development, and what is the cycle?

**Q9.11 [M]** Why write a failing test first, and what does it prove?

**Q9.12 [S]** How does hard-to-test code provide design feedback, and what would you change?

**Q9.13 [S]** What is Behavior-Driven Development, and how does it differ from TDD?

**Q9.14 [S]** When is test-first impractical, and what would you do instead?

**Q9.15 [S]** What is property-based testing, and when would you use it?

**Q9.16 [S]** What is mutation testing, and what does it measure?

**Q9.17 [S]** What is a golden-master test, and when would you use it for legacy characterization?

**Q9.18 [S]** What is snapshot testing, and when would you use it?

**Q9.19 [S] (Scenario)** Code coverage is high, but mutation testing shows many changes survive.

- **Q9.19.1:** What does that reveal about the assertions?
- **Q9.19.2:** What would you change about the test suite?

**Q9.20 [L] (Scenario)** You want to introduce TDD to a team that has never tried it.

- **Q9.20.1:** How would you introduce it incrementally?
- **Q9.20.2:** How would you handle resistance?

**Q9.21 [L] (Scenario)** You are teaching unit test design techniques to a team.

- **Q9.21.1:** Which techniques would you prioritize?
- **Q9.21.2:** How would you measure adoption?

**Q9.22 [A] (Scenario)** You are standardizing unit test design across a platform.

- **Q9.22.1:** What would you standardize, and what would you leave to team judgment?

---

## 10. Test Data & Environment Management

**Q10.1 [S]** What is a test data builder, and what is a factory?

**Q10.2 [S]** What is minimal relevant data, and why does it matter?

**Q10.3 [S]** What is deterministic data generation, and why is it important?

**Q10.4 [S]** What are unique identifiers in tests, and why would you use them?

**Q10.5 [S]** What is a production-like data distribution, and how would you create one?

**Q10.6 [S]** How would you avoid sensitive data in test datasets, and what would you use instead?

**Q10.7 [S]** What is data lifecycle, and what is cleanup?

**Q10.8 [S] (Scenario)** A database test uses one tiny dataset and never exposes a missing index.

- **Q10.8.1:** Where should performance-realistic data be introduced?

**Q10.9 [S]** What is environment parity, and why does it matter?

**Q10.10 [S]** What is an ephemeral environment, and when would you use one?

**Q10.11 [S]** What is an isolated database or schema, and how would you implement it?

**Q10.12 [S]** What is versioned dependency management, and why is it important?

**Q10.13 [S]** What is configuration consistency, and how would you enforce it?

**Q10.14 [S]** What is an environment health check, and what would you check?

**Q10.15 [S]** What is environment ownership and cost, and how would you manage them?

**Q10.16 [S] (Scenario)** A shared staging environment is constantly broken by unrelated deployments.

- **Q10.16.1:** Would ephemeral environments solve the whole problem?
- **Q10.16.2:** What would you change about how environments are used?

**Q10.17 [S]** What is synthetic data generation, and how would you implement it?

**Q10.18 [S]** What is data masking, and when would you use it?

**Q10.19 [S]** What are regulatory constraints on test data, and how do they affect what you can use?

**Q10.20 [L] (Scenario)** You are designing a test data management strategy.

- **Q10.20.1:** What would you provide to teams?
- **Q10.20.2:** How would you balance realism against cost and privacy?

**Q10.21 [L] (Scenario)** You are designing a test environment strategy.

- **Q10.21.1:** What environment types would you provide?
- **Q10.21.2:** How would you keep them usable and affordable?

**Q10.22 [A] (Scenario)** You are governing test data and environments across a platform.

- **Q10.22.1:** What standards would you enforce?
- **Q10.22.2:** How would you detect drift?

---

## 11. CI Test Execution & Test Suite Performance

**Q11.1 [S]** What is fast fail, and why is it important?

**Q11.2 [S]** What is parallel execution, and what challenges does it create?

**Q11.3 [S]** What is test categorization, and how would you categorize tests?

**Q11.4 [S]** How would you filter by scope, and what would you run when?

**Q11.5 [S]** What is result and artifact publishing, and what should be published?

**Q11.6 [S]** What is coverage reporting, and how would you use it?

**Q11.7 [S]** When would you retry for infrastructure failures, and when would you not?

**Q11.8 [S]** What is quarantine for flaky tests, and what ownership and expiry should it have?

**Q11.9 [S] (Scenario)** Pull-request tests take 90 minutes, so developers batch changes and bypass checks.

- **Q11.9.1:** How would you redesign the feedback stages?
- **Q11.9.2:** What would you keep in the pull-request path?

**Q11.10 [S] (Scenario)** Parallelizing the suite makes it faster, but causes port, file, and database collisions.

- **Q11.10.1:** How would you make tests parallel-safe?
- **Q11.10.2:** What shared resources need coordination?

**Q11.11 [S] (Scenario)** A pull request changes only documentation, but runs every performance and browser test.

- **Q11.11.1:** Where can risk-based selection reduce cost safely?

**Q11.12 [S]** What makes tests parallel-safe, and how would you achieve it?

**Q11.13 [S]** What is sharding, and when would you use it?

**Q11.14 [S]** What is fixture scope, and how would you choose it?

**Q11.15 [S]** What is test-impact analysis, and how would you use it?

**Q11.16 [S]** How would you profile slow tests, and what would you optimize?

**Q11.17 [S]** How would you remove redundant coverage while preserving diagnostics?

**Q11.18 [S] (Scenario)** Test failures provide only an assertion message with no logs or request trace.

- **Q11.18.1:** Which artifacts should CI capture automatically?

**Q11.19 [S] (Scenario)** Tests are green because a required external sandbox silently returns canned success.

- **Q11.19.1:** How would environment health validation expose it?

**Q11.20 [L] (Scenario)** You are designing CI test execution for a large system.

- **Q11.20.1:** How would you structure the stages?
- **Q11.20.2:** How would you balance speed against confidence?

**Q11.21 [L] (Scenario)** You are optimizing a slow test suite.

- **Q11.21.1:** Where would you start?
- **Q11.21.2:** How would you measure success?

**Q11.22 [A] (Scenario)** You are governing test execution across many teams.

- **Q11.22.1:** What would you standardize, and what would you leave local?

---

## 12. Performance Testing & Analysis

**Q12.1 [J]** What is response time, and what is latency?

**Q12.2 [J]** What is throughput, and what is concurrency?

**Q12.3 [M]** What is error rate, and what is resource utilization?

**Q12.4 [M]** What is the difference between an average and a percentile, and why do percentiles matter?

**Q12.5 [S] (Scenario)** Average latency meets the target, but users report frequent slow requests.

- **Q12.5.1:** Which percentile and workload data would you inspect?

**Q12.6 [M]** What is a baseline test, what is a load test, and what is a stress test?

**Q12.7 [S]** What is a spike test, what is a soak test, and what is a scalability test?

**Q12.8 [S]** What is a volume test, and what is a capacity test?

**Q12.9 [S] (Scenario)** A five-minute load test passes, but memory grows until the service crashes after several hours.

- **Q12.9.1:** Which test type is needed?
- **Q12.9.2:** What would you measure throughout the test?

**Q12.10 [S]** What are service-level objectives, and how do they relate to performance tests?

**Q12.11 [S]** What is a representative workload, and how would you model it?

**Q12.12 [S]** What is realistic data volume, and why does it matter?

**Q12.13 [S]** What is warm-up, and why is it important?

**Q12.14 [S]** What is test duration, and how would you choose it?

**Q12.15 [S]** What is load shape, and how would you design it?

**Q12.16 [S]** What are production-like dependencies, and why do they matter?

**Q12.17 [S]** What monitoring should be in place during a performance test?

**Q12.18 [S]** What is an open workload model, and what is a closed workload model?

**Q12.19 [S]** What is arrival rate, and what are virtual users?

**Q12.20 [S]** What is coordinated omission, and why is it dangerous?

**Q12.21 [S]** What is warm versus cold behavior, and how would you test both?

**Q12.22 [S]** What is cache state, and how does it affect results?

**Q12.23 [S]** What is ramp-up and steady state, and how would you design them?

**Q12.24 [S]** What is test-generator capacity, and how would you know it is the bottleneck?

**Q12.25 [S]** What is repeatability and variance in performance tests, and how would you manage them?

**Q12.26 [S] (Scenario)** A closed-model test reports good latency, but production receives a fixed arrival rate and collapses.

- **Q12.26.1:** How did the workload model distort the result?
- **Q12.26.2:** What would you change?

**Q12.27 [S] (Scenario)** A load test reaches the target request rate, but the load-generator CPU is saturated.

- **Q12.27.1:** Can the result be trusted?
- **Q12.27.2:** What would you change?

**Q12.28 [S] (Scenario)** Throughput stops increasing while latency and queue depth rise.

- **Q12.28.1:** How would you identify the saturated resource?
- **Q12.28.2:** What would you measure?

**Q12.29 [S]** What is median latency, P95, P99, and maximum latency, and when does each matter?

**Q12.30 [S]** What is saturation, and what is queueing?

**Q12.31 [S]** What is Little's Law, and how does it relate concurrency, throughput, and latency?

**Q12.32 [S]** How would you analyze CPU, memory, allocation, and GC pressure in a performance investigation?

**Q12.33 [S]** How would you analyze database waits, locks, and connection pool pressure?

**Q12.34 [S]** How would you analyze dependency latency using distributed traces?

**Q12.35 [S] (Scenario)** A database connection pool reaches its limit before CPU is busy.

- **Q12.35.1:** Which application and database metrics would confirm the bottleneck?

**Q12.36 [S] (Scenario)** A performance improvement lowers latency but doubles infrastructure cost.

- **Q12.36.1:** Which cost-per-transaction decision should be made?

**Q12.37 [S] (Scenario)** P99 regresses by 20 percent between releases, but natural variance is high.

- **Q12.37.1:** How would baselines, repeats, and thresholds establish confidence?

**Q12.38 [S] (Scenario)** A load test sends unrealistic uniform traffic across users and data.

- **Q12.38.1:** How could hot keys and production distributions change the result?

**Q12.39 [S]** What is a microbenchmark, and how does it differ from a load test?

**Q12.40 [S]** What is warm-up in a benchmark, and why is it important?

**Q12.41 [S]** What is dead-code elimination, and what is constant folding, and why do they matter for benchmarks?

**Q12.42 [S]** How would you measure allocations in a benchmark, and why does it matter?

**Q12.43 [S] (Scenario)** BenchmarkDotNet shows a method is faster, but the API load test does not improve.

- **Q12.43.1:** How do microbenchmark and system bottlenecks differ?
- **Q12.43.2:** What would you investigate next?

**Q12.44 [L] (Scenario)** You are designing a performance test strategy.

- **Q12.44.1:** What test types would you include, and how often would you run them?
- **Q12.44.2:** How would you communicate results to stakeholders?

**Q12.45 [L] (Scenario)** You are leading a performance investigation.

- **Q12.45.1:** How would you confirm the bottleneck before optimizing?

**Q12.46 [L] (Scenario)** You are building performance engineering capability across a team.

- **Q12.46.1:** What would you provide, and how would you measure adoption?

**Q12.47 [A] (Scenario)** You are setting performance SLOs for a critical system.

- **Q12.47.1:** How would SLOs shape the test strategy?
- **Q12.47.2:** How would you enforce them across teams?

---

## 13. Security Testing

**Q13.1 [S]** What is an authentication and authorization matrix, and how would you build it?

**Q13.2 [S]** How would you test input validation, and what would you try?

**Q13.3 [S]** How would you test for injection, and what tools would you use?

**Q13.4 [S]** What is dependency scanning, and when would you run it?

**Q13.5 [S]** What is secret scanning, and what would it catch?

**Q13.6 [S]** What is static analysis, and what is dynamic scanning?

**Q13.7 [S]** What is a security regression test, and when would you add one?

**Q13.8 [S] (Scenario)** A security scan finds no issue, but changing an object ID exposes another user's record.

- **Q13.8.1:** Which manual and automated tests should cover this?
- **Q13.8.2:** How would you extend the test suite for the whole class of bug?

**Q13.9 [S]** How would you derive tests from a threat model?

**Q13.10 [S]** How would you test broken access control, session handling, and token handling?

**Q13.11 [S]** How would you test SSRF, rate-limit bypass, and file upload abuse?

**Q13.12 [S]** How would you test software supply-chain controls?

**Q13.13 [S]** What are the boundaries of penetration testing, and when would you use it?

**Q13.14 [S] (Scenario)** A dependency vulnerability has a high severity score but is unreachable in the application.

- **Q13.14.1:** How would reachability and threat context affect prioritization?

**Q13.15 [S] (Scenario)** A production incident recurs because the fix has no regression test.

- **Q13.15.1:** At which test level should the failure be captured?

**Q13.16 [L] (Scenario)** You are integrating security testing into a pipeline.

- **Q13.16.1:** What would you automate, and what would you leave manual?
- **Q13.16.2:** How would you control false positives?

**Q13.17 [A] (Scenario)** You are building a security testing program.

- **Q13.17.1:** What would the program own, and what would it delegate?
- **Q13.17.2:** How would you measure whether the program is reducing risk?

---

## 14. Concurrency & Distributed-System Testing

**Q14.1 [S]** What is a race condition, and how would you test for one?

**Q14.2 [S]** What is a lost update, and how would you test it?

**Q14.3 [S]** What is a deadlock, and how would you test for one?

**Q14.4 [S]** What is atomicity, and how would you test it?

**Q14.5 [S]** What is idempotency, and how would you test it?

**Q14.6 [S]** What is repeatable scheduling, and why is it challenging to test?

**Q14.7 [S]** What is a high-contention test, and how would you design one?

**Q14.8 [S]** How would you test database and distributed-lock behavior?

**Q14.9 [S] (Scenario)** Two concurrent requests redeem the same coupon.

- **Q14.9.1:** Which high-contention test would expose the violated invariant?

**Q14.10 [S] (Scenario)** A service retries after a timeout and duplicates a side effect whose first result was unknown.

- **Q14.10.1:** What failure test demonstrates the need for idempotency?

**Q14.11 [S]** How would you test network latency and timeout, and how would you test partial failure?

**Q14.12 [S]** How would you test duplicate and out-of-order messages?

**Q14.13 [S]** How would you test eventual consistency, and what would you avoid?

**Q14.14 [S]** How would you test retry amplification?

**Q14.15 [S]** How would you test clock skew, and why does it matter?

**Q14.16 [S]** How would you test dependency unavailability and split-brain conditions?

**Q14.17 [S] (Scenario)** An event-driven test uses a fixed wait and intermittently misses eventual completion.

- **Q14.17.1:** How would bounded polling and observability improve it?

**Q14.18 [S] (Scenario)** A payment consumer is tested only for one successful delivery.

- **Q14.18.1:** How would you test duplicates, redelivery, partial failure, and idempotency?

**Q14.19 [S] (Scenario)** A dead-letter queue path has never run outside production.

- **Q14.19.1:** What messages, alerts, and replay behavior should be exercised?

**Q14.20 [S] (Scenario)** A provider and consumer must remain compatible across multiple versions.

- **Q14.20.1:** How would you test version skew?

**Q14.21 [L] (Scenario)** You are designing concurrency testing for a high-contention system.

- **Q14.21.1:** How would you make races reproducible?
- **Q14.21.2:** What tests would you require?

**Q14.22 [L] (Scenario)** You are designing distributed-system testing for a microservice estate.

- **Q14.22.1:** What failure modes would you prioritize?
- **Q14.22.2:** How would you simulate them realistically?

**Q14.23 [A] (Scenario)** You are governing distributed-system testing across teams.

- **Q14.23.1:** What would you standardize?

---

## 15. Resilience, Chaos & Disaster-Recovery Testing

**Q15.1 [S]** What is fault injection, and when would you use it?

**Q15.2 [S]** What is dependency latency injection, and what would you test?

**Q15.3 [S]** What is process termination in a test context, and what would you verify?

**Q15.4 [S]** What is network interruption testing, and what would you test?

**Q15.5 [S]** What is resource exhaustion in a test context, and how would you simulate it?

**Q15.6 [S]** How would you test Circuit Breaker behavior?

**Q15.7 [S]** How would you test bulkhead isolation?

**Q15.8 [S]** How would you test graceful degradation, and how would you verify recovery?

**Q15.9 [S] (Scenario)** The circuit breaker is unit-tested, but a real dependency returns slowly rather than failing.

- **Q15.9.1:** Which integration fault should be injected?

**Q15.10 [S] (Scenario)** A regional failover succeeds for compute but loses recent writes.

- **Q15.10.1:** Which recovery and data-consistency tests were missing?
- **Q15.10.2:** What would you add?

**Q15.11 [S]** What is a steady-state hypothesis, and how would you define one?

**Q15.12 [S]** What is controlled blast radius, and how would you limit it?

**Q15.13 [S]** What is a production-like environment for chaos, and why is it important?

**Q15.14 [S]** What are abort conditions in a chaos experiment, and how would you define them?

**Q15.15 [S]** What observability prerequisites are needed for chaos experiments, and why?

**Q15.16 [S] (Scenario)** A chaos experiment terminates random instances but has no steady-state metric or abort condition.

- **Q15.16.1:** How would you redesign it?

**Q15.17 [S]** What is a failure-mode catalog, and how would you build one?

**Q15.18 [S]** How would you test dependency failure, and how would you test regional failure?

**Q15.19 [S]** What are Recovery Time and Recovery Point Objectives, and how would you test them?

**Q15.20 [S] (Scenario)** Disaster-recovery documentation exists, but no restore has been attempted.

- **Q15.20.1:** How would you build recurring, auditable evidence?

**Q15.21 [S]** What is a game day, and how would you run one?

**Q15.22 [S] (Scenario)** A critical platform has no production-like performance environment.

- **Q15.22.1:** How would you obtain trustworthy capacity evidence safely?

**Q15.23 [L] (Scenario)** You are introducing chaos engineering to an organization.

- **Q15.23.1:** How would you start safely?
- **Q15.23.2:** How would you scale it as trust grows?

**Q15.24 [L] (Scenario)** You are building resilience assurance for a critical system.

- **Q15.24.1:** What failure modes would you target first?
- **Q15.24.2:** How would you measure improvement?

**Q15.25 [A] (Scenario)** You are governing resilience and disaster-recovery testing across a platform.

- **Q15.25.1:** What evidence would you require from each team?
- **Q15.25.2:** How would you handle teams that cannot meet the requirements?

---

## 16. Production Verification & Release Confidence

**Q16.1 [S]** What is a post-deployment smoke test, and what would you include?

**Q16.2 [S]** What is synthetic monitoring, and how does it differ from Real User Monitoring?

**Q16.3 [S]** What is canary analysis, and what would you measure?

**Q16.4 [S]** What is feature-flag validation, and how would you test it?

**Q16.5 [S]** What is shadow traffic, and when would you use it?

**Q16.6 [S]** What is business KPI monitoring, and why is it important?

**Q16.7 [S]** What does testing in production mean, and what guardrails are required?

**Q16.8 [S] (Scenario)** A canary has normal technical metrics but sharply lower checkout completion.

- **Q16.8.1:** Which business signal should control rollout?
- **Q16.8.2:** How would you integrate business signals into rollout decisions?

**Q16.9 [S] (Scenario)** Post-deployment smoke tests mutate production data.

- **Q16.9.1:** How would you design safe synthetic transactions and cleanup?

**Q16.10 [S]** What is change-risk classification, and how would you classify?

**Q16.11 [S]** What are required checks by risk, and how would you define them?

**Q16.12 [S]** What is progressive delivery, and how does it build confidence?

**Q16.13 [S]** What are canary health criteria, and what would you measure?

**Q16.14 [S]** What are automated rollback signals, and when would you roll back?

**Q16.15 [S]** What is production telemetry as evidence, and how would you use it?

**Q16.16 [L] (Scenario)** You are building release confidence for a critical system.

- **Q16.16.1:** What automated gates and manual reviews would you require?
- **Q16.16.2:** How would you balance speed against safety?

**Q16.17 [A] (Scenario)** You are governing release confidence across a platform.

- **Q16.17.1:** What would you standardize, and what would you leave local?

---

## 17. .NET & ASP.NET Core Testing

**Q17.1 [S]** What is xUnit, NUnit, or MSTest, and how do they compare?

**Q17.2 [S]** What is `dotnet test`, and how would you filter tests?

**Q17.3 [S]** What are traits, and how would you use them?

**Q17.4 [S]** What is a fixture, and when would you use one?

**Q17.5 [S]** What is Testcontainers for .NET, and when would you use it?

**Q17.6 [S]** What is `WebApplicationFactory`, and what does it provide?

**Q17.7 [S]** What is an in-memory test host, and what are its limitations?

**Q17.8 [S]** How would you replace dependencies through test services, and what would you replace?

**Q17.9 [S]** How would you configure test authentication schemes, and what would you avoid?

**Q17.10 [S]** How would you override configuration in a test, and what would you test?

**Q17.11 [S]** How would you test HTTP client behavior, and what would you assert?

**Q17.12 [S]** How would you verify middleware order, and why does it matter?

**Q17.13 [S]** When would you use real infrastructure through containers, and what would you test?

**Q17.14 [S] (Scenario)** An ASP.NET Core integration test replaces the database but accidentally bypasses authentication middleware.

- **Q17.14.1:** How would `WebApplicationFactory` setup preserve the pipeline?

**Q17.15 [S] (Scenario)** A test asserts an exact `ProblemDetails` timestamp and trace identifier.

- **Q17.15.1:** Which fields should remain flexible?

**Q17.16 [S] (Scenario)** An xUnit fixture shares mutable entities across tests.

- **Q17.16.1:** How would fixture scope and fresh test data change?

**Q17.17 [S] (Scenario)** A .NET test blocks on `.Result` and hangs under a synchronization context.

- **Q17.17.1:** How should async tests be written?

**Q17.18 [S] (Scenario)** A mocked EF Core `DbSet` passes LINQ behavior that the provider cannot translate.

- **Q17.18.1:** Which testing boundary is appropriate?

**Q17.19 [S] (Scenario)** A `BackgroundService` test relies on timing and never shuts down cleanly.

- **Q17.19.1:** How would cancellation and observable completion improve it?

**Q17.20 [S] (Scenario)** A Testcontainers suite leaves resources after cancellation.

- **Q17.20.1:** Which lifecycle and CI cleanup controls are required?

**Q17.21 [S]** What is Playwright for .NET, and when would you use it?

**Q17.22 [S]** What is BenchmarkDotNet, and when would you use it?

**Q17.23 [S]** What load-testing tools would you use for .NET services?

**Q17.24 [L] (Scenario)** You are standardizing ASP.NET Core integration testing.

- **Q17.24.1:** What would you standardize?
- **Q17.24.2:** What would you leave to team judgment?

**Q17.25 [L] (Scenario)** You are standardizing .NET testing tooling.

- **Q17.25.1:** What tools would you standardize?
- **Q17.25.2:** How would you manage tool evolution?

**Q17.26 [A] (Scenario)** You are governing .NET testing across a platform.

- **Q17.26.1:** What would you require, and what would you recommend?

---

## 18. Flaky Test Engineering

**Q18.1 [S]** How would you reproduce a flaky test, and what evidence would you collect?

**Q18.2 [S]** What are timing and race causes of flakiness, and how would you diagnose them?

**Q18.3 [S]** What are shared-state causes of flakiness, and how would you fix them?

**Q18.4 [S]** What are environment and resource causes of flakiness, and how would you fix them?

**Q18.5 [S]** What is quarantine, and how would you prevent it from normalizing flakiness?

**Q18.6 [S]** How would you track flake rate and its impact on feedback time?

**Q18.7 [S] (Scenario)** A flaky test is retried until green and has failed intermittently for months.

- **Q18.7.1:** Which ownership, quarantine, and repair policy would you introduce?
- **Q18.7.2:** How would you prevent this from becoming normal?

**Q18.8 [S] (Scenario)** An E2E test retries three times and eventually passes, hiding a race condition.

- **Q18.8.1:** How should retries and quarantine be handled?
- **Q18.8.2:** How would you find the underlying race?

**Q18.9 [L] (Scenario)** You are building a flaky test program for a large codebase.

- **Q18.9.1:** What would the program own?
- **Q18.9.2:** How would you measure progress?

**Q18.10 [A] (Scenario)** You are governing flaky test management across many teams.

- **Q18.10.1:** What policies would you enforce?
- **Q18.10.2:** How would you handle teams that repeatedly let flakiness accumulate?

---

## 19. Test Architecture, Metrics & Governance

**Q19.1 [S]** What is shared test infrastructure, and what would you share?

**Q19.2 [S]** What are domain-specific test helpers, and when would you create them?

**Q19.3 [S]** What are stable abstraction boundaries for testing, and how would you define them?

**Q19.4 [S]** What is a contract registry, and how would you use it?

**Q19.5 [S]** What is environment provisioning, and how would you automate it?

**Q19.6 [S]** What are test-data services, and when would you use them?

**Q19.7 [S]** What are diagnostic artifact standards, and what would you standardize?

**Q19.8 [S]** What is a correlation identifier in tests, and how would you use it?

**Q19.9 [S]** How would you assert on structured logs and traces in tests?

**Q19.10 [S]** How would you capture server diagnostics on failure, and what would you capture?

**Q19.11 [S]** How would you avoid secrets and personal data in test artifacts?

**Q19.12 [S]** What are escaped defects, and how would you measure them?

**Q19.13 [S]** What is change failure rate, and how would you measure it?

**Q19.14 [S]** What is detection and repair time, and how would you measure it?

**Q19.15 [S]** What is flake rate, and how would you measure it?

**Q19.16 [S]** What is test feedback time, and how would you measure it?

**Q19.17 [S]** What is critical-journey coverage, and how would you measure it?

**Q19.18 [S]** What is mutation score, and when is it useful?

**Q19.19 [S]** Why should coverage percentage be avoided as a target, and what would you use instead?

**Q19.20 [S] (Scenario)** Leadership uses code coverage as the primary quality target.

- **Q19.20.1:** Which outcome and risk metrics would you propose instead?
- **Q19.20.2:** How would you communicate the change?

**Q19.21 [S]** Who should own automated tests, and why?

**Q19.22 [S]** What is the role of quality engineers, and how does it differ from developers?

**Q19.23 [S]** What is product ownership of acceptance criteria, and why is it important?

**Q19.24 [S]** What is quality coaching, and how would you provide it?

**Q19.25 [S] (Scenario)** Teams disagree whether quality engineers or developers own automation.

- **Q19.25.1:** How would responsibilities be structured?
- **Q19.25.2:** How would you resolve the disagreement without creating a silo?

**Q19.26 [S]** What are risk tiers by system and change, and how would you define them?

**Q19.27 [S]** What are minimum verification standards, and how would you enforce them?

**Q19.28 [S]** What is exception governance, and how would you manage exceptions?

**Q19.29 [S] (Scenario)** Test infrastructure costs keep rising while release confidence remains flat.

- **Q19.29.1:** How would you identify redundant suites and low-value environments?
- **Q19.29.2:** What would you do about them?

**Q19.30 [S] (Scenario)** A critical platform has no production-like performance environment.

- **Q19.30.1:** How would you obtain trustworthy capacity evidence safely?

**Q19.31 [L] (Scenario)** You are designing a test platform for an organization.

- **Q19.31.1:** What would the platform provide, and what would it require?
- **Q19.31.2:** How would you keep it from becoming a bottleneck?

**Q19.32 [L] (Scenario)** You are designing an enterprise quality strategy.

- **Q19.32.1:** What risk tiers and minimum standards would you define?
- **Q19.32.2:** How would you handle domain-specific extensions?

**Q19.33 [L] (Scenario)** You are building a quality culture in an organization that treats testing as a gatekeeping activity.

- **Q19.33.1:** What would you change about who owns quality?
- **Q19.33.2:** How would you measure cultural change?

**Q19.34 [A] (Scenario)** You are governing quality across an enterprise with many teams, systems, and regulatory requirements.

- **Q19.34.1:** What would you standardize, and what would you leave to teams?
- **Q19.34.2:** How would you handle regulated systems with stricter requirements?
- **Q19.34.3:** How would you measure program success beyond technical metrics?

---

## 20. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q20.1 [S] (Code)** What is wrong with this test, and how would you fix it?

```csharp
[Fact]
public void CalculateDiscount_ReturnsCorrectValue()
{
    var service = new PricingService();
    var result = service.CalculateDiscountInternal(100, 0.1m);
    Assert.Equal(90m, result);
}
```

- **Q20.1.1:** What boundary should the test target instead?

**Q20.2 [S] (Code)** What is wrong with this test, and how would you fix it?

```csharp
[Fact]
public async Task Order_Completes_Async()
{
    await _service.PlaceOrderAsync(order);
    await Task.Delay(2000);
    Assert.True(order.IsCompleted);
}
```

- **Q20.2.1:** What synchronization approach would you use?

**Q20.3 [S] (Code)** What is wrong with this test setup?

```csharp
private static List<Order> _orders = new();

[Fact]
public void Test1() { _orders.Add(new Order()); }

[Fact]
public void Test2() { Assert.Single(_orders); }
```

- **Q20.3.1:** How would you make the tests independent?

**Q20.4 [S] (Code)** What is wrong with these tests?

```csharp
[Fact]
public void CreateUser() { _userId = _service.Create("a@b.com"); }

[Fact]
public void GetUser() { Assert.NotNull(_service.Get(_userId)); }
```

- **Q20.4.1:** What happens when the test runner parallelizes or reorders them?

**Q20.5 [S] (Code)** What is wrong with this mock setup?

```csharp
var mockMoney = new Mock<Money>();
mockMoney.Setup(m => m.Amount).Returns(100);
```

- **Q20.5.1:** What should be mocked instead?

**Q20.6 [S] (Code)** What is missing from these assertions?

```csharp
Assert.NotNull(result);
Assert.True(result.Id > 0);
```

- **Q20.6.1:** What business outcome would you assert?

**Q20.7 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public async Task GetWeather_ReturnsData()
{
    var client = new HttpClient();
    var result = await client.GetStringAsync("https://api.weather.com/...");
    Assert.Contains("temp", result);
}
```

- **Q20.7.1:** How would you eliminate the external dependency?

**Q20.8 [S] (Code)** What is wrong with this test setup?

```csharp
var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseInMemoryDatabase("test")
    .Options;
```

- **Q20.8.1:** What relational behavior is not exercised?

**Q20.9 [S] (Code)** What is wrong with this UI locator?

```csharp
await page.ClickAsync(".btn-primary.submit-order");
```

- **Q20.9.1:** What locator would be more stable?

**Q20.10 [S] (Code)** What is wrong with this retry pattern in a test?

```csharp
[Fact]
public async Task Flaky_Test()
{
    for (int i = 0; i < 5; i++)
    {
        try { await _service.DoAsync(); break; }
        catch { }
    }
}
```

- **Q20.10.1:** What does this pattern hide, and how would you fix it?

**Q20.11 [S] (Code)** What is wrong with this assertion?

```csharp
Assert.Equal("2025-01-01T00:00:00Z", problem.Timestamp);
```

- **Q20.11.1:** Which fields should remain flexible?

**Q20.12 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public void GetData_Returns()
{
    var result = _service.GetDataAsync().Result;
    Assert.NotNull(result);
}
```

- **Q20.12.1:** How should async tests be written?

**Q20.13 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public async Task CreateOrder()
{
    await _db.Orders.AddAsync(new Order());
    await _db.SaveChangesAsync();
    Assert.Equal(1, await _db.Orders.CountAsync());
}
```

- **Q20.13.1:** What cleanup or isolation is missing?

**Q20.14 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public void Process_DoesNotThrow()
{
    _service.Process(input);
}
```

- **Q20.14.1:** What behavior should be asserted?

**Q20.15 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public void IsExpired_ReturnsTrue()
{
    var policy = new Policy { Expiry = new DateTime(2020, 1, 1) };
    Assert.True(policy.IsExpired());
}
```

- **Q20.15.1:** What time-control approach would you use?

**Q20.16 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public async Task LongRunning_Completes()
{
    await _service.RunAsync(CancellationToken.None);
}
```

- **Q20.16.1:** How would you test cancellation?

**Q20.17 [S] (Code)** What is wrong with this verification?

```csharp
mockRepo.Verify(r => r.SaveAsync(It.IsAny<Order>()), Times.Once);
```

- **Q20.17.1:** What is missing from the assertion?

**Q20.18 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public async Task WritesToSharedFile()
{
    await File.WriteAllTextAsync("test.txt", "data");
}
```

- **Q20.18.1:** What parallel-safety issue does this introduce?

**Q20.19 [S] (Code)** What is wrong with this test?

```csharp
[Fact]
public void Calculate_ReturnsZero()
{
    Assert.Equal(0, _calculator.Calculate(0));
}
```

- **Q20.19.1:** What inputs would give more confidence?

**Q20.20 [S] (Code)** What is wrong with this error response test?

```csharp
var response = await _client.GetAsync("/orders/999");
Assert.Equal(HttpStatusCode.InternalServerError, response.StatusCode);
```

- **Q20.20.1:** What status code would be correct, and what would you assert?

---

## 21. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q21.1 [S] (Scenario)** An E2E suite fails 20% of the time in CI.

*Short alternative (optional):* "Tell me how you've handled a flaky test suite."

- **Q21.1.1:** How would you diagnose the causes?
- **Q21.1.2:** What would you change first?
- **Q21.1.3:** How would you prevent recurrence?

**Q21.2 [S] (Scenario)** The test suite takes 90 minutes, and developers avoid running it.

- **Q21.2.1:** How would you profile the slowdown?
- **Q21.2.2:** What would you optimize?
- **Q21.2.3:** How would you restructure the feedback stages?

**Q21.3 [S] (Scenario)** Tests pass, but production defects escape.

- **Q21.3.1:** How would you investigate the gap between tests and defects?
- **Q21.3.2:** What would you change about the portfolio?
- **Q21.3.3:** How would you measure improvement?

**Q21.4 [S] (Scenario)** Integration tests interfere with each other and fail intermittently.

- **Q21.4.1:** How would you diagnose the interference?
- **Q21.4.2:** What isolation strategy would you use?
- **Q21.4.3:** How would you verify the fix?

**Q21.5 [S] (Scenario)** Services integrate successfully in tests but fail in production.

- **Q21.5.1:** How would you detect the gap?
- **Q21.5.2:** What contract or integration testing would you add?
- **Q21.5.3:** How would you prevent recurrence?

**Q21.6 [S] (Scenario)** Performance degrades after a release.

- **Q21.6.1:** How would you detect and diagnose the regression?
- **Q21.6.2:** What would you measure?
- **Q21.6.3:** How would you prevent regressions?

**Q21.7 [S] (Scenario)** A penetration test finds a vulnerability that automation missed.

- **Q21.7.1:** How would you investigate the gap?
- **Q21.7.2:** What tests would you add?
- **Q21.7.3:** How would you prevent the same class of issue elsewhere?

**Q21.8 [S] (Scenario)** Coverage is high, but bugs still escape.

- **Q21.8.1:** How would you investigate what coverage is missing?
- **Q21.8.2:** What would you change about the assertions?
- **Q21.8.3:** What metrics would you use instead?

**Q21.9 [S] (Scenario)** A database migration fails in production.

- **Q21.9.1:** How would you recover?
- **Q21.9.2:** What would you change about migration testing?
- **Q21.9.3:** How would you prevent recurrence?

**Q21.10 [S] (Scenario)** A chaos experiment causes an outage.

- **Q21.10.1:** How would you investigate what went wrong?
- **Q21.10.2:** What would you change about the experiment?
- **Q21.10.3:** How would you prevent recurrence?

**Q21.11 [S] (Scenario)** Test data is inconsistent, out of date, or contains sensitive information.

- **Q21.11.1:** How would you fix the current data?
- **Q21.11.2:** What would you change about data management?
- **Q21.11.3:** How would you govern test data going forward?

**Q21.12 [S] (Scenario)** Staging behaves differently from production.

- **Q21.12.1:** How would you detect the drift?
- **Q21.12.2:** What would you fix?
- **Q21.12.3:** How would you prevent drift?

**Q21.13 [S] (Scenario)** You cannot diagnose a test failure from the CI output.

- **Q21.13.1:** What artifacts would you capture automatically?
- **Q21.13.2:** How would you standardize diagnostics?

**Q21.14 [S] (Scenario)** You inherit a legacy test suite with no documentation.

- **Q21.14.1:** How would you assess it?
- **Q21.14.2:** What would you keep, and what would you modernize?
- **Q21.14.3:** How would you sequence the changes?

**Q21.15 [S] (Scenario)** A team treats testing as a gatekeeping activity rather than a shared responsibility.

- **Q21.15.1:** How would you change the culture?
- **Q21.15.2:** What would you do first?
- **Q21.15.3:** How would you measure success?

**Q21.16 [S] (Scenario)** Multiple teams duplicate test infrastructure, and costs keep rising.

- **Q21.16.1:** How would you consolidate?
- **Q21.16.2:** What would the shared platform provide?
- **Q21.16.3:** How would you govern it?

**Q21.17 [L] (Scenario)** A team proposes full E2E coverage for every requirement.

- **Q21.17.1:** How would you balance confidence, feedback time, and maintenance cost?
- **Q21.17.2:** What portfolio would you recommend instead?
- **Q21.17.3:** How would you explain the trade-off to the team?

**Q21.18 [L] (Scenario)** A regulated system requires traceability from requirements to evidence.

- **Q21.18.1:** How would you automate traceability without making tests implementation-bound?
- **Q21.18.2:** What tooling or conventions would you use?

**Q21.19 [L] (Scenario)** Hundreds of microservices share no contract-testing strategy, and integration failures occur weekly.

- **Q21.19.1:** What platform and governance would you establish?
- **Q21.19.2:** How would you sequence adoption?
- **Q21.19.3:** How would you measure whether the strategy is working?

**Q21.20 [L] (Scenario)** A critical platform has no production-like performance environment.

- **Q21.20.1:** How would you obtain trustworthy capacity evidence safely?
- **Q21.20.2:** What would you build, and what would you buy?
- **Q21.20.3:** How would you keep costs manageable?

**Q21.21 [L] (Scenario)** Leadership uses code coverage as the primary quality target.

- **Q21.21.1:** Which outcome and risk metrics would you propose instead?
- **Q21.21.2:** How would you handle pushback from leadership?
- **Q21.21.3:** How would you measure whether the new metrics are improving outcomes?

**Q21.22 [L] (Scenario)** Teams disagree about whether quality engineers or developers own automation.

- **Q21.22.1:** How would you structure responsibilities?
- **Q21.22.2:** How would you prevent a quality-gate silo?

**Q21.23 [L] (Scenario)** Disaster-recovery documentation exists, but no restore has ever been attempted.

- **Q21.23.1:** How would you build recurring, auditable evidence?
- **Q21.23.2:** How would you sequence the first test?
- **Q21.23.3:** How would you incorporate findings into the plan?

**Q21.24 [L] (Scenario)** Test infrastructure costs keep rising while release confidence remains flat.

- **Q21.24.1:** How would you identify redundant suites and low-value environments?
- **Q21.24.2:** What would you change?
- **Q21.24.3:** How would you communicate the changes?

**Q21.25 [A] (Scenario)** You are building a quality strategy for an enterprise with many teams, systems, and regulatory obligations.

- **Q21.25.1:** What risk tiers and minimum verification standards would you define?
- **Q21.25.2:** How would you handle domain-specific extensions?
- **Q21.25.3:** How would you measure program success across the enterprise?
- **Q21.25.4:** How would you balance central standards against team autonomy?

---

*End of question bank.*