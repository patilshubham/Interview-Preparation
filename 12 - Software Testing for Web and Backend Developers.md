# Software Testing for Web & Backend Developers — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Testing Fundamentals

- **(J)** Why do we test software?
  - What is defect prevention versus defect detection?
- **(J)** What is verification?
  - What is validation?
  - How do they differ?
- **(J)** What is a test oracle?
  - Why does it matter?
- **(M)** What is a false positive?
  - What is a false negative?
  - Which is worse in a test suite?
- **(M)** What is test coverage?
  - How does it differ from test confidence?
- **(M)** What is risk-based testing?
  - How would you apply it to a new feature?
- **(S)** How would you explain the difference between coverage and confidence to a product owner?
  - What metrics would you use instead of coverage?
- **(L)** How would you establish a testing culture in a team that has none?
  - What would you do first?

---

## 2. Test Qualities & Structure

- **(J)** What makes a test deterministic?
  - Why is determinism important?
- **(J)** What makes a test repeatable?
- **(M)** What does test isolation mean?
  - Why is shared state dangerous?
- **(M)** What does "fast enough for its feedback loop" mean?
  - How fast should a unit test be? An integration test?
- **(S)** What makes a test readable?
  - What makes it maintainable?
- **(S)** What makes a test diagnosable?
  - What should a failure message include?
- **(S)** What is Arrange, Act, Assert?
  - How does it relate to Given, When, Then?
- **(S)** Why should a test verify one clear behavior?
  - When is it acceptable to assert multiple things?
- **(S)** How would you name a test?
  - What naming conventions would you use?
- **(S)** Why must tests be independent?
  - What happens when they are not?
- **(L)** How would you review a test for quality?
  - What would you check?

---

## 3. Test Levels

- **(J)** What is a unit test?
  - What is an integration test?
- **(J)** What is an end-to-end test?
  - How does it differ from a unit test?
- **(M)** What is a component test?
  - How does it differ from a unit test?
- **(M)** What is system testing?
  - What is acceptance testing?
- **(S)** How do you choose the right test level for a behavior?
  - What factors matter?
- **(S)** How do unit, integration, and E2E tests differ in cost and confidence?
  - When would you use each?
- **(S)** A team proposes full E2E coverage for every requirement.
  - How would you balance confidence, feedback time, and maintenance cost?
- **(L)** How would you design a test strategy across levels for a new system?
- **(A)** How would you govern test-level standards across teams?

---

## 4. Test Purposes

- **(J)** What is functional testing?
  - What is regression testing?
- **(J)** What is smoke testing?
  - What is sanity testing?
- **(M)** What is exploratory testing?
  - How does it differ from scripted testing?
- **(M)** What is non-functional testing?
  - Give examples.
- **(S)** How do smoke, sanity, and regression testing differ?
  - When would you run each?
- **(S)** What is acceptance testing?
  - How does it differ from functional testing?
- **(S)** What is the role of exploratory testing in a highly automated suite?
  - When is it most valuable?
- **(L)** How would you decide which test purposes to prioritize for a release?
- **(A)** How would you balance automated and manual testing across a portfolio?

---

## 5. Unit Testing

- **(J)** What is a unit test?
  - What makes a good unit test?
- **(J)** Why should unit tests be fast?
- **(M)** What does "test public behavior, not implementation" mean?
  - Why is it important?
- **(M)** What is a pure function?
  - Why is it easy to test?
- **(M)** What are edge cases?
  - How would you find them?
- **(S)** How do you test dependency boundaries?
  - When would you use a test double?
- **(S)** Why can excessive mocking reduce confidence?
  - How would you detect it?
- **(S)** A unit test fails whenever a private helper method is refactored, although behavior is unchanged.
  - How would you redesign the test boundary?
- **(S)** A service has hundreds of mock expectations and small changes break dozens of tests.
  - Which dependencies should remain mocked?
- **(S)** A date-sensitive test fails after midnight or in another time zone.
  - How would you control time and define the expected behavior?
- **(S)** An async test passes locally but sometimes exits before background work completes in CI.
  - Which awaiting and synchronization problem would you investigate?
- **(S)** A retry test uses real delays and takes several seconds.
  - How would controllable time or policy callbacks improve it?
- **(S)** A test verifies that a repository method was called but never checks the resulting business outcome.
  - What confidence is missing?
- **(S)** Two tests pass alone but fail when run together.
  - Which shared state, static data, environment, and cleanup causes would you inspect?
- **(S)** Code coverage is high, but mutation testing shows many changes survive.
  - What does that reveal about the assertions?
- **(L)** How would you improve unit testing in a legacy codebase?
- **(A)** What unit testing standards would you establish for a platform?

---

## 6. Integration Testing

- **(J)** What is an integration test?
  - How does it differ from a unit test?
- **(M)** What is a component integration test?
  - What is a system integration test?
- **(M)** Why test database integration?
  - Why test file or object storage integration?
- **(S)** What is a message broker integration test?
  - What would you verify?
- **(S)** What is an external-service integration boundary?
  - How would you test it?
- **(S)** How do you decide the smallest realistic boundary for an integration test?
  - What would you include?
- **(S)** EF Core tests pass with an in-memory substitute but fail against SQL Server.
  - Which relational behaviors were not exercised?
- **(S)** Integration tests share one database and fail during parallel execution.
  - How would you isolate data without making the suite prohibitively slow?
- **(S)** A migration succeeds on an empty database but fails on realistic production data.
  - What migration tests and datasets were missing?
- **(S)** Tests roll back each transaction, but code opens a second connection that does not participate.
  - How would you redesign isolation and cleanup?
- **(S)** A test uses a mocked message broker and misses serialization incompatibility.
  - Which real integration boundary should be added?
- **(S)** A third-party sandbox is slow and unreliable.
  - How would you divide contract, virtualized, and limited live integration tests?
- **(S)** Containerized integration tests dominate CI startup time.
  - How would fixture scope, reuse, and parallelism improve feedback safely?
- **(S)** Database tests use one tiny dataset and never expose a missing index.
  - Where should performance-realistic data be introduced?
- **(L)** How would you design an integration testing strategy?
- **(A)** How would you govern integration testing across a microservice estate?

---

## 7. Functional Testing

- **(J)** What is functional testing?
  - What does it verify?
- **(M)** What is a happy path?
  - What is a validation edge case?
- **(M)** What is an error path?
  - Why test it?
- **(S)** What are user and business outcomes?
  - How would you test them?
- **(S)** How does functional testing differ at different test levels?
  - Give examples.
- **(S)** An endpoint returns `200` for every error and encodes failure in JSON.
  - Which functional and contract assertions would detect the problem?
- **(L)** How would you ensure functional coverage for a complex workflow?
- **(A)** How would you map functional tests to business requirements?

---

## 8. End-to-End Testing

- **(J)** What is an end-to-end test?
  - What does it cover?
- **(M)** What is a complete user journey?
  - How would you identify critical journeys?
- **(M)** What are deployed-system boundaries?
  - Why test them?
- **(S)** What is a browser-to-backend flow?
  - How would you test it?
- **(S)** Why should E2E tests remain small?
  - What is the cost of E2E tests?
- **(S)** Browser tests create all prerequisites through the UI and take an hour.
  - How would API-assisted setup preserve useful coverage?
- **(S)** An E2E test uses fixed sleeps and fails under slower CI load.
  - How would condition-based waiting and diagnostics replace them?
- **(S)** Every service passes its own tests, but checkout fails after deployment.
  - Which cross-service journey and contract boundaries need coverage?
- **(S)** UI tests rely on CSS classes that designers frequently rename.
  - Which user-facing or accessible locators are more stable?
- **(S)** An E2E test retries three times and eventually passes, hiding a race condition.
  - How should retries and quarantine be handled?
- **(L)** How would you design a critical-journey E2E suite?
- **(A)** How would you govern E2E testing across many teams?

---

## 9. Acceptance Testing

- **(M)** What is acceptance testing?
  - How does it differ from functional testing?
- **(M)** What are business acceptance criteria?
  - How would you write them?
- **(S)** What is the product-owner or stakeholder perspective?
  - How would you test from it?
- **(S)** What is User Acceptance Testing?
  - When would you use it?
- **(S)** When are automated acceptance tests valuable?
  - When are they not?
- **(L)** How would you integrate acceptance testing into a delivery process?
- **(A)** How would you ensure acceptance criteria are testable?

---

## 10. Test Doubles

- **(J)** What is a dummy?
  - What is a stub?
- **(J)** What is a mock?
  - What is a fake?
- **(M)** What is a spy?
  - How does it differ from a mock?
- **(M)** What is state-based verification?
  - What is interaction-based verification?
- **(S)** When should a dependency be mocked?
  - When should it not?
- **(S)** Why can excessive mocking reduce confidence?
  - How would you detect it?
- **(S)** What is a strict mock?
  - What is a loose mock?
  - When would you use each?
- **(S)** How would you decide between a fake and a stub?
  - What about a spy?
- **(S)** Why should mocks be used at architectural boundaries?
  - What happens if you mock value objects?
- **(S)** What is the risk of overspecified tests?
  - How would you prevent it?
- **(S)** A test verifies that a repository method was called but never checks the resulting business outcome.
  - What confidence is missing?
- **(L)** What test-double standards would you establish?
- **(A)** How would you balance test doubles against real integration?

---

## 11. Test Pyramid & Portfolio

- **(J)** What is the test pyramid?
  - What does it represent?
- **(M)** What is the shape of the pyramid?
  - Why does it matter?
- **(M)** What are the trade-offs between feedback speed and realism?
  - How would you balance them?
- **(S)** Is the testing pyramid always the right model?
  - When would you use a different shape?
- **(S)** How would you base test strategy on system risk rather than fixed ratios?
  - What would you measure?
- **(S)** Teams duplicate expensive E2E coverage for behavior already proven at lower levels.
  - How would you rationalize the portfolio?
- **(L)** How would you design a test portfolio for a new system?
- **(A)** How would you govern test portfolio design across teams?

---

## 12. API Testing

- **(J)** What should an API test verify?
  - Status codes?
  - Response body?
- **(M)** What is schema validation?
  - Why is it important?
- **(M)** What headers should be tested?
  - Which ones matter most?
- **(S)** How would you test validation errors?
  - What would you assert?
- **(S)** How would you test authentication?
  - How would you test authorization?
- **(S)** What should an error response test verify?
  - How would you ensure consistency?
- **(S)** An endpoint returns `200` for every error and encodes failure in JSON.
  - Which functional and contract assertions would detect the problem?
- **(S)** A role-based test passes, but users can update resources owned by another tenant.
  - How would you build the authorization matrix?
- **(L)** How would you standardize API testing across a platform?
- **(A)** How would you govern API contract testing?

---

## 13. Web UI Testing

- **(J)** What should a UI test verify?
  - User-visible behavior?
- **(M)** What makes a stable element locator?
  - Why does it matter?
- **(M)** What is form validation testing?
  - What would you cover?
- **(S)** How would you test navigation?
  - What about responsive behavior?
- **(S)** What accessibility basics would you test?
  - How would you automate them?
- **(S)** UI tests rely on CSS classes that designers frequently rename.
  - Which user-facing or accessible locators are more stable?
- **(S)** How would you test authentication in E2E tests?
  - What would you avoid?
- **(L)** What UI testing standards would you establish?
- **(A)** How would you balance UI testing across browsers and devices?

---

## 14. Performance Testing Terminology

- **(J)** What is response time?
  - What is latency?
- **(J)** What is throughput?
  - What is concurrency?
- **(M)** What is error rate?
  - What is resource utilization?
- **(M)** What is the difference between average and percentile?
  - Why do percentiles matter?
- **(S)** Average latency meets the target, but users report frequent slow requests.
  - Which percentile and workload data would you inspect?
- **(L)** How would you establish performance baselines?
- **(A)** How would you set performance SLOs for a system?

---

## 15. Common Testing Mistakes

- **(J)** Why is testing private implementation details bad?
  - What should you test instead?
- **(J)** Why is shared mutable test state dangerous?
  - How would you fix it?
- **(M)** Why are arbitrary waits harmful?
  - What should you use instead?
- **(M)** Why are order-dependent tests problematic?
  - How would you make tests independent?
- **(S)** Why are real network calls in unit tests dangerous?
  - How would you eliminate them?
- **(S)** What is an assertion without business meaning?
  - Why is it a problem?
- **(S)** Why is ignoring failing or flaky tests dangerous?
  - What should you do instead?
- **(S)** A flaky test is retried until green and has failed intermittently for months.
  - Which ownership, quarantine, and repair policy would you introduce?
- **(L)** How would you address common testing mistakes across a team?
- **(A)** How would you build a culture that avoids these mistakes?

---

## 16. Unit Test Design Techniques

- **(M)** What is equivalence partitioning?
  - How would you use it?
- **(M)** What is boundary-value analysis?
  - Why is it important?
- **(M)** What is a decision table?
  - When would you use one?
- **(S)** What is state-transition testing?
  - When is it useful?
- **(S)** How would you test error and exception paths?
  - What would you cover?
- **(S)** What is parameterized testing?
  - When would you use it?
- **(S)** How would you test async and cancellation behavior?
  - What would you verify?
- **(S)** How would you abstract time, randomness, and identifiers?
  - Why is it important?
- **(S)** A date-sensitive test fails after midnight or in another time zone.
  - How would you control time and define the expected behavior?
- **(L)** How would you teach unit test design techniques?
- **(A)** How would you standardize unit test design?

---

## 17. Test-First Practices

- **(M)** What is Test-Driven Development?
  - What is the cycle?
- **(M)** Why write a failing test first?
  - What does it prove?
- **(S)** How does hard-to-test code provide design feedback?
  - What would you change?
- **(S)** What is Behavior-Driven Development?
  - How does it differ from TDD?
- **(S)** What are shared examples?
  - When would you use them?
- **(S)** When is test-first impractical?
  - What would you do instead?
- **(L)** How would you introduce TDD to a team?
- **(A)** How would you balance test-first against other practices?

---

## 18. Test Double Decisions

- **(S)** When should a dependency be mocked?
  - When should it not?
- **(S)** What is a fake?
  - When would you use one over a mock?
- **(S)** What is a stub?
  - When would you use one?
- **(S)** Why should value objects and pure logic not be mocked?
  - What would you do instead?
- **(S)** What is a strict mock?
  - What is a loose mock?
  - When would you use each?
- **(S)** What is the risk of overspecified tests?
  - How would you prevent it?
- **(S)** How would you verify outcomes before interactions?
  - Why is that better?
- **(S)** A service has hundreds of mock expectations and small changes break dozens of tests.
  - Which dependencies should remain mocked?
- **(L)** What test-double guidelines would you establish?
- **(A)** How would you govern test-double usage across a codebase?

---

## 19. Integration Test Scope

- **(S)** What is the smallest realistic boundary for an integration test?
  - How would you decide?
- **(S)** When would you use a real database provider?
  - When would you use a substitute?
- **(S)** When would you use a real serializer?
  - What about real middleware?
- **(S)** What is a containerized infrastructure?
  - When would you use it?
- **(S)** What is a third-party service sandbox?
  - What are its limitations?
- **(S)** What is a local emulator?
  - What are its limitations?
- **(S)** What is service virtualization?
  - When would you use it?
- **(S)** How would you choose the smallest realistic boundary?
  - What factors matter?
- **(S)** A test uses a mocked message broker and misses serialization incompatibility.
  - Which real integration boundary should be added?
- **(L)** How would you design integration test scope for a complex system?
- **(A)** How would you standardize integration testing?

---

## 20. Database Testing

- **(S)** What is schema validation?
  - How would you test it?
- **(S)** What is migration validation?
  - What would you check?
- **(S)** How would you test query and mapping behavior?
  - What would you assert?
- **(S)** How would you test constraints?
  - How would you test transactions?
- **(S)** How would you test optimistic concurrency?
  - What would you simulate?
- **(S)** How would you test isolation levels?
  - What would you verify?
- **(S)** What is seed data?
  - How would you manage it?
- **(S)** What is per-test data isolation?
  - How would you implement it?
- **(S)** What is a cleanup strategy?
  - When would you use each?
- **(S)** When would you use a real provider versus an in-memory substitute?
  - What are the trade-offs?
- **(S)** EF Core tests pass with an in-memory substitute but fail against SQL Server.
  - Which relational behaviors were not exercised?
- **(S)** Integration tests share one database and fail during parallel execution.
  - How would you isolate data without making the suite prohibitively slow?
- **(S)** A migration succeeds on an empty database but fails on realistic production data.
  - What migration tests and datasets were missing?
- **(S)** Tests roll back each transaction, but code opens a second connection that does not participate.
  - How would you redesign isolation and cleanup?
- **(L)** How would you design database testing for a high-volume application?
- **(A)** How would you govern database testing across services?

---

## 21. API Functional Testing

- **(S)** How would you test routing and model binding?
- **(S)** How would you test request validation?
- **(S)** How would you test authentication challenges?
- **(S)** How would you test authorization by role?
  - What about resource and tenant?
- **(S)** How would you test content negotiation?
- **(S)** How would you test pagination?
  - What about filtering and sorting?
- **(S)** How would you test idempotency?
  - What would you verify?
- **(S)** How would you test concurrency conflicts?
  - What would you simulate?
- **(S)** How would you test consistent error contracts?
  - What would you assert?
- **(S)** How would you test rate-limit behavior?
  - What would you verify?
- **(S)** An endpoint returns `200` for every error and encodes failure in JSON.
  - Which functional and contract assertions would detect the problem?
- **(S)** A role-based test passes, but users can update resources owned by another tenant.
  - How would you build the authorization matrix?
- **(L)** How would you standardize API functional testing?
- **(A)** How would you govern API testing across a platform?

---

## 22. ASP.NET Core Integration Testing

- **(S)** What is `WebApplicationFactory`?
  - How does it work?
- **(S)** What is an in-memory test host?
  - What are its limitations?
- **(S)** How would you replace dependencies through test services?
  - What would you replace?
- **(S)** How would you configure test authentication schemes?
  - What would you avoid?
- **(S)** How would you override configuration?
  - What would you test?
- **(S)** How would you test HTTP client behavior?
  - What would you assert?
- **(S)** How would you verify middleware order?
  - Why does it matter?
- **(S)** When would you use real infrastructure through containers?
  - What would you test?
- **(S)** An ASP.NET Core integration test replaces the database but accidentally bypasses authentication middleware.
  - How would `WebApplicationFactory` setup preserve the pipeline?
- **(S)** A test asserts an exact `ProblemDetails` timestamp and trace identifier.
  - Which fields should remain flexible?
- **(S)** An xUnit fixture shares mutable entities across tests.
  - How would fixture scope and fresh test data change?
- **(S)** A .NET test blocks on `.Result` and hangs under a synchronization context.
  - How should async tests be written?
- **(S)** A mocked EF Core `DbSet` passes LINQ behavior that the provider cannot translate.
  - Which testing boundary is appropriate?
- **(S)** A `BackgroundService` test relies on timing and never shuts down cleanly.
  - How would cancellation and observable completion improve it?
- **(S)** BenchmarkDotNet shows a method is faster, but the API load test does not improve.
  - How do microbenchmark and system bottlenecks differ?
- **(S)** A Testcontainers suite leaves resources after cancellation.
  - Which lifecycle and CI cleanup controls are required?
- **(L)** What is your ASP.NET Core integration testing standard?
- **(A)** How would you govern ASP.NET Core testing across a platform?

---

## 23. Contract Testing

- **(S)** What is a provider contract?
  - What is a consumer contract?
- **(S)** What is request and response compatibility?
  - How would you test it?
- **(S)** What is schema validation?
  - When would you use it?
- **(S)** What is consumer-driven contract testing?
  - How does it differ from provider-driven?
- **(S)** What is additive evolution?
  - Why is it safer?
- **(S)** How would you prevent integration drift?
  - What would you automate?
- **(S)** How do contract tests differ from end-to-end tests?
  - When would you use each?
- **(S)** A provider adds a required response field and independently deployed consumers fail.
  - Which compatibility and contract policy was missing?
- **(L)** How would you design a contract testing strategy?
- **(A)** How would you govern API and event contracts across teams?

---

## 24. Messaging & Event Testing

- **(S)** How would you test message serialization?
  - What would you assert?
- **(S)** How would you test duplicate delivery?
  - What would you verify?
- **(S)** How would you test ordering assumptions?
  - What would you simulate?
- **(S)** How would you test retry behavior?
  - What would you assert?
- **(S)** How would you test dead-letter handling?
  - What would you verify?
- **(S)** How would you test idempotent consumers?
  - What would you simulate?
- **(S)** How would you test the transactional Outbox pattern?
  - What would you verify?
- **(S)** How would you test eventual consistency?
  - What would you avoid?
- **(S)** A payment consumer is tested only for one successful delivery.
  - How would you test duplicates, redelivery, partial failure, and idempotency?
- **(S)** An event-driven test uses a fixed wait and intermittently misses eventual completion.
  - How would bounded polling and observability improve it?
- **(L)** How would you design messaging and event testing?
- **(A)** How would you govern event-driven testing across services?

---

## 25. Browser End-to-End Testing

- **(S)** What are critical user journeys?
  - How would you identify them?
- **(S)** What is Playwright-style browser automation?
  - What does it provide?
- **(S)** What are role-based locators?
  - What are accessible locators?
  - Why are they more stable?
- **(S)** What is automatic waiting?
  - Why is it better than fixed sleeps?
- **(S)** What is browser context isolation?
  - Why does it matter?
- **(S)** What is API-assisted test setup?
  - When would you use it?
- **(S)** What evidence should be captured on failure?
  - Screenshots? Video? Traces?
- **(S)** How would you avoid UI setup for every prerequisite?
  - What would you use instead?
- **(S)** An E2E test uses fixed sleeps and fails under slower CI load.
  - How would condition-based waiting and diagnostics replace them?
- **(S)** UI tests rely on CSS classes that designers frequently rename.
  - Which user-facing or accessible locators are more stable?
- **(S)** An E2E test retries three times and eventually passes, hiding a race condition.
  - How should retries and quarantine be handled?
- **(L)** How would you design a browser E2E testing strategy?
- **(A)** How would you govern browser testing across teams?

---

## 26. Frontend Component Testing

- **(S)** What is component behavior?
  - How would you test it?
- **(S)** How would you test user interactions?
  - What would you simulate?
- **(S)** What are input and output contracts?
  - How would you test them?
- **(S)** What accessibility semantics would you verify?
  - How would you automate them?
- **(S)** What is network-boundary mocking?
  - When would you use it?
- **(S)** How do component tests differ from browser E2E tests?
  - When would you use each?
- **(S)** How would you test a component that depends on an API?
  - What would you mock?
- **(L)** How would you design frontend component testing?
- **(A)** How would you balance component and E2E testing?

---

## 27. Regression Suite Design

- **(S)** How would you test a fixed defect?
  - Why is it important?
- **(S)** What is critical business behavior?
  - How would you identify it?
- **(S)** What is change-risk coverage?
  - How would you prioritize?
- **(S)** What is a fast pull-request suite?
  - What should it include?
- **(S)** What is a broader post-merge suite?
  - What should it include?
- **(S)** What is a scheduled long-running suite?
  - What should it include?
- **(S)** Teams duplicate expensive E2E coverage for behavior already proven at lower levels.
  - How would you rationalize the portfolio?
- **(L)** How would you design a regression suite for a large system?
- **(A)** How would you govern regression testing across teams?

---

## 28. Exploratory Testing

- **(S)** What is a session charter?
  - How would you write one?
- **(S)** How would you focus on risk and edge cases?
  - What would you explore?
- **(S)** What is reproducible evidence?
  - How would you capture it?
- **(S)** How would exploratory findings feed into automated coverage?
  - What would you automate?
- **(S)** How does exploratory testing complement scripted tests?
  - When is it most valuable?
- **(S)** A regulated system requires traceability from requirements to evidence.
  - How would you automate this without making tests implementation-bound?
- **(L)** How would you introduce exploratory testing to a team?
- **(A)** How would you balance exploratory and automated testing?

---

## 29. Test Data Management

- **(S)** What is a test data builder?
  - What is a factory?
- **(S)** What is minimal relevant data?
  - Why does it matter?
- **(S)** What is deterministic data generation?
  - Why is it important?
- **(S)** What are unique identifiers?
  - Why would you use them?
- **(S)** What is a production-like data distribution?
  - How would you create one?
- **(S)** How would you avoid sensitive data?
  - What would you use instead?
- **(S)** What is data lifecycle?
  - What is cleanup?
- **(S)** A database test uses one tiny dataset and never exposes a missing index.
  - Where should performance-realistic data be introduced?
- **(L)** How would you design a test data management strategy?
- **(A)** How would you govern test data across a platform?

---

## 30. Test Environment Management

- **(S)** What is environment parity?
  - Why does it matter?
- **(S)** What is an ephemeral environment?
  - When would you use one?
- **(S)** What is an isolated database or schema?
  - How would you implement it?
- **(S)** What is versioned dependencies?
  - Why is it important?
- **(S)** What is configuration consistency?
  - How would you enforce it?
- **(S)** What is an environment health check?
  - What would you check?
- **(S)** What is ownership and cost?
  - How would you manage them?
- **(S)** A shared staging environment is constantly broken by unrelated deployments.
  - Would ephemeral environments solve the whole problem?
- **(L)** How would you design a test environment strategy?
- **(A)** How would you govern test environments across a platform?

---

## 31. CI Test Execution

- **(S)** What is fast fail?
  - Why is it important?
- **(S)** What is parallel execution?
  - What challenges does it create?
- **(S)** What is test categorization?
  - How would you categorize?
- **(S)** How would you filter by scope?
  - What would you run when?
- **(S)** What is result and artifact publishing?
  - What should be published?
- **(S)** What is coverage reporting?
  - How would you use it?
- **(S)** When would you retry for infrastructure failures?
  - When would you not?
- **(S)** What is quarantine?
  - What ownership and expiry should it have?
- **(S)** Pull-request tests take 90 minutes, so developers batch changes and bypass checks.
  - How would you redesign the feedback stages?
- **(S)** Parallelizing the suite makes it faster but causes port, file, and database collisions.
  - How would you make tests parallel-safe?
- **(S)** A pull request changes only documentation but runs every performance and browser test.
  - Where can risk-based selection reduce cost safely?
- **(L)** How would you design CI test execution for a large system?
- **(A)** How would you govern test execution across teams?

---

## 32. Performance Test Types

- **(M)** What is a baseline test?
- **(M)** What is a load test?
- **(M)** What is a stress test?
- **(S)** What is a spike test?
- **(S)** What is a soak or endurance test?
- **(S)** What is a volume test?
- **(S)** What is a scalability test?
- **(S)** What is a capacity test?
- **(S)** A five-minute load test passes, but memory grows until the service crashes after several hours.
  - Which test type is needed?
- **(L)** How would you design a performance test strategy?
- **(A)** How would you govern performance testing across a platform?

---

## 33. Performance Test Preparation

- **(S)** What are service-level objectives?
  - How do they relate to performance tests?
- **(S)** What is a representative workload?
  - How would you model it?
- **(S)** What is realistic data volume?
  - Why does it matter?
- **(S)** What is warm-up?
  - Why is it important?
- **(S)** What is test duration?
  - How would you choose it?
- **(S)** What is load shape?
  - How would you design it?
- **(S)** What are production-like dependencies?
  - Why do they matter?
- **(S)** What monitoring should be in place during the test?
  - What would you watch?
- **(S)** A load test sends unrealistic uniform traffic across users and data.
  - How could hot keys and production distributions change the result?
- **(L)** How would you prepare a performance test?
- **(A)** How would you govern performance test preparation?

---

## 34. Basic Security Testing

- **(S)** What is an authentication and authorization matrix?
  - How would you build it?
- **(S)** How would you test input validation?
  - What would you try?
- **(S)** How would you test for injection?
  - What would you use?
- **(S)** What is dependency scanning?
  - When would you run it?
- **(S)** What is secret scanning?
  - What would it catch?
- **(S)** What is static analysis?
  - What is dynamic scanning?
- **(S)** What is a security regression test?
  - When would you add one?
- **(S)** A security scan finds no issue, but changing an object ID exposes another user's record.
  - Which manual and automated tests should cover this?
- **(L)** How would you integrate security testing into a pipeline?
- **(A)** How would you build a security testing program?

---

## 35. .NET Testing Tools & Patterns

- **(S)** What is xUnit?
  - What is NUnit?
  - What is MSTest?
- **(S)** What is `dotnet test`?
  - How would you filter tests?
- **(S)** What are traits?
  - How would you use them?
- **(S)** What is a fixture?
  - When would you use one?
- **(S)** What is Testcontainers for .NET?
  - When would you use it?
- **(S)** What is `WebApplicationFactory`?
  - What does it provide?
- **(S)** What is Playwright for .NET?
  - When would you use it?
- **(S)** What is BenchmarkDotNet?
  - When would you use it?
- **(S)** What load-test tools would you use?
  - When would you use each?
- **(S)** A Testcontainers suite leaves resources after cancellation.
  - Which lifecycle and CI cleanup controls are required?
- **(L)** What .NET testing tools would you standardize?
- **(A)** How would you govern .NET testing tooling?

---

## 36. Testability Architecture

- **(S)** What is an explicit dependency boundary?
  - Why does it matter?
- **(S)** What is pure domain logic?
  - Why is it easy to test?
- **(S)** What are ports and adapters?
  - How do they help testing?
- **(S)** What are side effects behind interfaces?
  - Why is that important?
- **(S)** What are observable state transitions?
  - How would you test them?
- **(S)** How would you make time and randomness controllable?
  - Why is it important?
- **(S)** What is dependency injection without test-only production design?
  - How would you achieve it?
- **(S)** A unit test fails whenever a private helper method is refactored, although behavior is unchanged.
  - How would you redesign the test boundary?
- **(L)** How would you improve testability in a legacy system?
- **(A)** How would you design for testability at an architecture level?

---

## 37. Advanced Test Design

- **(S)** What is property-based testing?
  - When would you use it?
- **(S)** What is model-based testing?
  - When is it useful?
- **(S)** What is mutation testing?
  - What does it measure?
- **(S)** What is fuzz testing?
  - When would you use it?
- **(S)** What is differential testing?
  - When would you use it?
- **(S)** What is metamorphic testing?
  - When would you use it?
- **(S)** What is a golden-master test?
  - When would you use it for legacy characterization?
- **(S)** What is snapshot testing?
  - When would you use it?
- **(S)** Code coverage is high, but mutation testing shows many changes survive.
  - What does that reveal about the assertions?
- **(L)** How would you introduce advanced test design techniques?
- **(A)** How would you govern advanced test design?

---

## 38. Concurrency Testing

- **(S)** What is a race condition?
  - How would you test for one?
- **(S)** What is a lost update?
  - How would you test it?
- **(S)** What is a deadlock?
  - How would you test for one?
- **(S)** What is atomicity?
  - How would you test it?
- **(S)** What is idempotency?
  - How would you test it?
- **(S)** What is repeatable scheduling?
  - Why is it challenging?
- **(S)** What is a high-contention test?
  - How would you design one?
- **(S)** How would you test database and distributed-lock behavior?
  - What would you simulate?
- **(S)** Two concurrent requests redeem the same coupon.
  - Which high-contention test would expose the violated invariant?
- **(S)** A service retries after timeout and duplicates a side effect whose first result was unknown.
  - What failure test demonstrates the need for idempotency?
- **(L)** How would you design concurrency testing?
- **(A)** How would you govern concurrency testing?

---

## 39. Distributed-System Testing

- **(S)** How would you test network latency and timeout?
- **(S)** How would you test partial failure?
- **(S)** How would you test duplicate messages?
  - What about out-of-order messages?
- **(S)** How would you test eventual consistency?
  - What would you avoid?
- **(S)** How would you test retry amplification?
  - What would you simulate?
- **(S)** How would you test clock skew?
  - Why does it matter?
- **(S)** How would you test dependency unavailability?
- **(S)** How would you test split-brain?
  - How would you test failover assumptions?
- **(S)** An event-driven test uses a fixed wait and intermittently misses eventual completion.
  - How would bounded polling and observability improve it?
- **(L)** How would you design distributed-system testing?
- **(A)** How would you govern distributed-system testing?

---

## 40. Resilience Testing

- **(S)** What is fault injection?
  - When would you use it?
- **(S)** What is dependency latency injection?
  - What would you test?
- **(S)** What is process termination?
  - What would you verify?
- **(S)** What is network interruption?
  - What would you test?
- **(S)** What is resource exhaustion?
  - How would you simulate it?
- **(S)** How would you test Circuit Breaker behavior?
- **(S)** How would you test bulkhead isolation?
- **(S)** How would you test graceful degradation?
- **(S)** How would you verify recovery?
- **(S)** The circuit breaker is unit-tested, but a real dependency returns slowly rather than failing.
  - Which integration fault should be injected?
- **(S)** A regional failover succeeds for compute but loses recent writes.
  - Which recovery and data-consistency tests were missing?
- **(L)** How would you design resilience testing?
- **(A)** How would you govern resilience testing?

---

## 41. Chaos Engineering

- **(S)** What is a steady-state hypothesis?
  - How would you define one?
- **(S)** What is controlled blast radius?
  - How would you limit it?
- **(S)** What is a production-like environment?
  - Why is it important?
- **(S)** What are abort conditions?
  - How would you define them?
- **(S)** What are observability prerequisites?
  - Why are they necessary?
- **(S)** How does learning differ from random failure?
  - What is the goal?
- **(S)** What is an automated recurring experiment?
  - When would you use one?
- **(S)** A chaos experiment terminates random instances but has no steady-state metric or abort condition.
  - How would you redesign it?
- **(L)** How would you introduce chaos engineering?
- **(A)** How would you govern chaos engineering?

---

## 42. Performance Test Methodology

- **(S)** What is an open workload model?
  - What is a closed workload model?
- **(S)** What is arrival rate?
  - What are virtual users?
- **(S)** What is coordinated omission?
  - Why is it dangerous?
- **(S)** What is warm versus cold behavior?
  - How would you test both?
- **(S)** What is cache state?
  - How does it affect results?
- **(S)** What is ramp-up and steady state?
  - How would you design them?
- **(S)** What is test-generator capacity?
  - How would you know it is the bottleneck?
- **(S)** What is network placement?
  - Why does it matter?
- **(S)** What is repeatability and variance?
  - How would you manage them?
- **(S)** A closed-model test reports good latency, but production receives a fixed arrival rate and collapses.
  - How did the workload model distort the result?
- **(S)** A load test reaches the target request rate, but the load generator CPU is saturated.
  - Can the result be trusted?
- **(L)** How would you design a performance test methodology?
- **(A)** How would you govern performance testing?

---

## 43. Performance Analysis

- **(S)** What is median latency?
  - What is P95?
  - What is P99?
  - What is maximum latency?
- **(S)** What is throughput?
  - What is error rate?
- **(S)** What is saturation?
  - What is queueing?
- **(S)** What is Little's Law?
  - How does it relate to concurrency, throughput, and latency?
- **(S)** How would you analyze CPU?
  - What about memory?
  - What about allocation and garbage collection?
  - What about thread pools?
- **(S)** How would you analyze database waits?
  - What about locks and connection pools?
- **(S)** How would you analyze dependency latency?
  - What about distributed traces?
- **(S)** How would you confirm a bottleneck before optimizing?
  - What would you measure?
- **(S)** Throughput stops increasing while latency and queue depth rise.
  - How would you identify the saturated resource?
- **(S)** A database connection pool reaches its limit before CPU is busy.
  - Which application and database metrics would confirm the bottleneck?
- **(L)** How would you lead a performance investigation?
- **(A)** How would you build performance analysis capability?

---

## 44. Benchmarking

- **(S)** What is a microbenchmark?
  - How does it differ from a load test?
- **(S)** What is a baseline?
  - How would you compare statistically?
- **(S)** What is warm-up?
  - Why is it important?
- **(S)** What is dead-code elimination?
  - What is constant folding?
- **(S)** How would you measure allocations?
  - Why does it matter?
- **(S)** What are representative inputs?
  - Why are they important?
- **(S)** What is BenchmarkDotNet?
  - When would you use it?
- **(S)** BenchmarkDotNet shows a method is faster, but the API load test does not improve.
  - How do microbenchmark and system bottlenecks differ?
- **(L)** How would you design a benchmarking strategy?
- **(A)** How would you govern benchmarking?

---

## 45. Contract & Compatibility Testing

- **(S)** What is backward compatibility?
  - What is forward compatibility?
- **(S)** What is a version-skew matrix?
  - How would you test it?
- **(S)** What is a tolerant reader?
  - Why is it important?
- **(S)** What is event-schema evolution?
  - How would you test it?
- **(S)** What is database expand-and-contract?
  - How would you test it?
- **(S)** What is mobile and external-client compatibility?
  - How would you test it?
- **(S)** What is provider verification in CI?
  - When would you run it?
- **(S)** A provider adds a required response field and independently deployed consumers fail.
  - Which compatibility and contract policy was missing?
- **(L)** How would you design contract and compatibility testing?
- **(A)** How would you govern compatibility across a platform?

---

## 46. Advanced API Testing

- **(S)** How would you test property-level authorization?
- **(S)** How would you test multi-tenant isolation?
- **(S)** How would you test replay and idempotency keys?
- **(S)** How would you test conditional requests and ETags?
- **(S)** How would you test partial failure?
- **(S)** How would you test large and malformed payloads?
- **(S)** How would you test content-type confusion?
- **(S)** How would you test timeout and cancellation propagation?
- **(S)** A role-based test passes, but users can update resources owned by another tenant.
  - How would you build the authorization matrix?
- **(L)** How would you design advanced API testing?
- **(A)** How would you govern API testing?

---

## 47. Security Testing Depth

- **(S)** How would you derive tests from a threat model?
- **(S)** How would you test broken access control?
- **(S)** How would you test injection and output encoding?
- **(S)** How would you test session and token handling?
- **(S)** How would you test SSRF?
  - How would you test unsafe outbound requests?
- **(S)** How would you test rate-limit bypass?
- **(S)** How would you test file upload abuse?
- **(S)** How would you test software supply-chain controls?
- **(S)** What are the boundaries of penetration testing?
  - When would you use it?
- **(S)** A security scan finds no issue, but changing an object ID exposes another user's record.
  - Which manual and automated tests should cover this?
- **(L)** How would you design security testing depth?
- **(A)** How would you govern security testing?

---

## 48. Data & Migration Testing

- **(S)** How would you test backward-compatible schema changes?
- **(S)** How would you validate data backfill?
- **(S)** How would you verify referential and business invariants?
- **(S)** How would you test large-volume migration performance?
- **(S)** How would you test rollback and roll-forward?
- **(S)** How would you test dual-read or dual-write comparison?
- **(S)** How would you test backup restoration?
- **(S)** A migration succeeds on an empty database but fails on realistic production data.
  - What migration tests and datasets were missing?
- **(L)** How would you design data and migration testing?
- **(A)** How would you govern data migration testing?

---

## 49. Production Verification

- **(S)** What is a post-deployment smoke test?
  - What would you include?
- **(S)** What is synthetic monitoring?
  - How does it differ from RUM?
- **(S)** What is canary analysis?
  - What would you measure?
- **(S)** What is feature-flag validation?
  - How would you test it?
- **(S)** What is shadow traffic?
  - When would you use it?
- **(S)** What is Real User Monitoring?
  - What does it provide?
- **(S)** What is business KPI monitoring?
  - Why is it important?
- **(S)** What does testing in production mean?
  - What guardrails are required?
- **(S)** A canary has normal technical metrics but sharply lower checkout completion.
  - Which business signal should control rollout?
- **(S)** Post-deployment smoke tests mutate production data.
  - How would you design safe synthetic transactions and cleanup?
- **(L)** How would you design production verification?
- **(A)** How would you govern production testing?

---

## 50. Flaky Test Engineering

- **(S)** How would you reproduce a flaky test?
  - What evidence would you collect?
- **(S)** What are timing and race causes?
  - How would you diagnose them?
- **(S)** What are shared-state causes?
  - How would you fix them?
- **(S)** What are environment and resource causes?
  - How would you fix them?
- **(S)** What is ownership and repair target?
  - How would you assign it?
- **(S)** What is quarantine?
  - How would you prevent normalization?
- **(S)** How would you track flake rate?
  - How would you track affected feedback time?
- **(S)** A flaky test is retried until green and has failed intermittently for months.
  - Which ownership, quarantine, and repair policy would you introduce?
- **(S)** An E2E test retries three times and eventually passes, hiding a race condition.
  - How should retries and quarantine be handled?
- **(L)** How would you build a flaky test program?
- **(A)** How would you govern flaky test management?

---

## 51. Test Suite Performance

- **(S)** What makes tests parallel-safe?
  - How would you achieve it?
- **(S)** What is sharding?
  - When would you use it?
- **(S)** What is fixture scope?
  - How would you choose it?
- **(S)** What are container reuse trade-offs?
  - When would you reuse?
- **(S)** What is test-impact analysis?
  - How would you use it?
- **(S)** How would you profile slow tests?
  - What would you optimize?
- **(S)** How would you remove redundant coverage?
  - What would you keep?
- **(S)** How would you preserve failure diagnostics?
  - What would you capture?
- **(S)** Pull-request tests take 90 minutes, so developers batch changes and bypass checks.
  - How would you redesign the feedback stages?
- **(S)** Parallelizing the suite makes it faster but causes port, file, and database collisions.
  - How would you make tests parallel-safe?
- **(L)** How would you optimize a slow test suite?
- **(A)** How would you govern test suite performance?

---

## 52. Observability as Test Capability

- **(S)** What is a correlation identifier?
  - How would you use it in tests?
- **(S)** What are structured logs?
  - How would you assert on them?
- **(S)** When would you assert on traces?
  - What would you verify?
- **(S)** What metrics indicate asynchronous completion?
  - How would you use them?
- **(S)** What deployment and version metadata would you capture?
  - Why?
- **(S)** How would you capture server diagnostics on failure?
  - What would you capture?
- **(S)** How would you avoid secrets and personal data in artifacts?
  - What redaction would you apply?
- **(S)** Test failures provide only an assertion message with no logs or request trace.
  - Which artifacts should CI capture automatically?
- **(L)** How would you use observability for testing?
- **(A)** How would you govern test observability?

---

## 53. Risk-Based Test Strategy

- **(S)** What is business criticality?
  - How would you assess it?
- **(S)** What is change frequency?
  - How does it affect testing?
- **(S)** What is failure impact?
  - How would you measure it?
- **(S)** What is technical complexity?
  - How does it affect risk?
- **(S)** What are regulatory obligations?
  - How do they affect testing?
- **(S)** What is existing control strength?
  - How does it affect strategy?
- **(S)** What is cost of detection at each stage?
  - How would you optimize it?
- **(L)** How would you design a risk-based test strategy?
- **(A)** How would you govern risk-based testing?

---

## 54. Test Portfolio Design

- **(S)** How would you balance unit, component, integration, contract, and E2E?
  - What factors matter?
- **(S)** How would you balance functional and non-functional coverage?
  - What would you prioritize?
- **(S)** How would you balance fast feedback versus realism?
  - What trade-offs exist?
- **(S)** How would you remove duplicate coverage?
  - What would you keep?
- **(S)** What are explicit gaps and accepted risks?
  - How would you document them?
- **(S)** What is test ownership?
  - Who owns what?
- **(S)** Teams duplicate expensive E2E coverage for behavior already proven at lower levels.
  - How would you rationalize the portfolio?
- **(L)** How would you design a test portfolio?
- **(A)** How would you govern test portfolio design?

---

## 55. Quality Model

- **(S)** What is functional correctness?
  - How would you test it?
- **(S)** What is reliability?
  - How would you test it?
- **(S)** What is performance?
  - How would you test it?
- **(S)** What is security?
  - How would you test it?
- **(S)** What is accessibility?
  - How would you test it?
- **(S)** What is compatibility?
  - How would you test it?
- **(S)** What is operability?
  - How would you test it?
- **(S)** What is recoverability?
  - How would you test it?
- **(L)** How would you define a quality model?
- **(A)** How would you govern quality across a platform?

---

## 56. Release Confidence

- **(S)** What is change-risk classification?
  - How would you classify?
- **(S)** What are required checks by risk?
  - How would you define them?
- **(S)** What is progressive delivery?
  - How does it build confidence?
- **(S)** What are canary health criteria?
  - What would you measure?
- **(S)** What are automated rollback signals?
  - When would you roll back?
- **(S)** When is manual exploratory review valuable?
  - How would you use it?
- **(S)** What is production telemetry as evidence?
  - How would you use it?
- **(S)** A canary has normal technical metrics but sharply lower checkout completion.
  - Which business signal should control rollout?
- **(L)** How would you build release confidence?
- **(A)** How would you govern release confidence?

---

## 57. Test Architecture

- **(S)** What is shared test infrastructure?
  - What would you share?
- **(S)** What are domain-specific test helpers?
  - When would you create them?
- **(S)** What are stable abstraction boundaries?
  - How would you define them?
- **(S)** What is a contract registry?
  - How would you use it?
- **(S)** What is environment provisioning?
  - How would you automate it?
- **(S)** What are test-data services?
  - When would you use them?
- **(S)** What are diagnostic artifact standards?
  - What would you standardize?
- **(L)** How would you design test architecture?
- **(A)** How would you govern test architecture?

---

## 58. Quality Metrics

- **(S)** What are escaped defects?
  - How would you measure them?
- **(S)** What is change failure rate?
  - How would you measure it?
- **(S)** What is detection and repair time?
  - How would you measure it?
- **(S)** What is flake rate?
  - How would you measure it?
- **(S)** What is test feedback time?
  - How would you measure it?
- **(S)** What is critical-journey coverage?
  - How would you measure it?
- **(S)** What is mutation score?
  - When is it useful?
- **(S)** Why avoid coverage percentage as a target?
  - What would you use instead?
- **(S)** Leadership uses code coverage as the primary quality target.
  - Which outcome and risk metrics would you propose instead?
- **(L)** How would you define quality metrics?
- **(A)** How would you govern quality measurement?

---

## 59. Performance Engineering

- **(S)** How would you model workload from production evidence?
- **(S)** How would you forecast capacity?
- **(S)** What is a performance budget?
  - How would you enforce it?
- **(S)** What is a baseline and regression threshold?
  - How would you set them?
- **(S)** What is shared dependency capacity?
  - How would you test it?
- **(S)** What is cost-per-transaction?
  - How would you measure it?
- **(S)** What is continuous performance testing?
  - How would you implement it?
- **(S)** A performance improvement lowers latency but doubles infrastructure cost.
  - Which cost-per-transaction decision should be made?
- **(S)** P99 regresses by 20 percent between releases, but natural variance is high.
  - How would baselines, repeats, and thresholds establish confidence?
- **(L)** How would you build performance engineering capability?
- **(A)** How would you govern performance engineering?

---

## 60. Reliability Assurance

- **(S)** What is a failure-mode catalog?
  - How would you build one?
- **(S)** How would you test dependency failure?
  - How would you test regional failure?
- **(S)** What are Recovery Time and Recovery Point Objectives?
  - How would you test them?
- **(S)** What are backup and restore exercises?
  - How would you run them?
- **(S)** What are chaos experiments?
  - When would you use them?
- **(S)** What are incident regression tests?
  - When would you add them?
- **(S)** What is a game day?
  - How would you run one?
- **(S)** A regional failover succeeds for compute but loses recent writes.
  - Which recovery and data-consistency tests were missing?
- **(S)** Disaster-recovery documentation exists, but no restore has been attempted.
  - How would you build recurring, auditable evidence?
- **(L)** How would you build reliability assurance?
- **(A)** How would you govern reliability assurance?

---

## 61. Security Assurance

- **(S)** What is threat-model traceability?
  - How would you achieve it?
- **(S)** What are automated security checks?
  - What would you automate?
- **(S)** What is an authorization test matrix?
  - How would you build it?
- **(S)** What is dependency and artifact integrity?
  - How would you verify it?
- **(S)** When would you use manual penetration testing?
  - What would it find that automation misses?
- **(S)** What is remediation verification?
  - How would you verify?
- **(S)** What is risk-acceptance expiry?
  - How would you manage it?
- **(S)** A dependency vulnerability has a high severity score but is unreachable in the application.
  - How would reachability and threat context affect prioritization?
- **(S)** A production incident recurs because the fix has no regression test.
  - At which test level should the failure be captured?
- **(L)** How would you build security assurance?
- **(A)** How would you govern security assurance?

---

## 62. Test Environment Strategy

- **(S)** What is local realism?
  - How would you achieve it?
- **(S)** What is an ephemeral integration environment?
  - When would you use one?
- **(S)** What are shared staging constraints?
  - How would you manage them?
- **(S)** What is production-like scale?
  - How would you achieve it?
- **(S)** What are third-party sandboxes?
  - What are their limitations?
- **(S)** What is cost and lifecycle management?
  - How would you manage it?
- **(S)** What is environment drift prevention?
  - How would you detect and prevent drift?
- **(S)** A shared staging environment is constantly broken by unrelated deployments.
  - Would ephemeral environments solve the whole problem?
- **(S)** A feature works in staging but fails under production Content Security Policy.
  - Which environment and browser tests should detect it earlier?
- **(L)** How would you design a test environment strategy?
- **(A)** How would you govern test environments?

---

## 63. Team & Organizational Practices

- **(S)** Who should own automated tests?
  - Why?
- **(S)** What is the role of quality engineers?
  - How does it differ from developers?
- **(S)** What is product ownership of acceptance criteria?
  - Why is it important?
- **(S)** How do security and operations collaborate?
  - What would you change?
- **(S)** What is quality coaching?
  - How would you provide it?
- **(S)** What is blameless defect learning?
  - How would you implement it?
- **(S)** How would you avoid a separate quality gatekeeping silo?
  - What would you do instead?
- **(S)** Teams disagree whether quality engineers or developers own automation.
  - How would responsibilities be structured?
- **(L)** How would you build a quality culture?
- **(A)** How would you govern quality across an organization?

---

## 64. Enterprise Quality Strategy

- **(S)** What are risk tiers by system and change?
  - How would you define them?
- **(S)** What are minimum verification standards?
  - How would you enforce them?
- **(S)** What are domain-specific extensions?
  - When would you allow them?
- **(S)** What is evidence and traceability?
  - How would you automate it?
- **(S)** What is exception governance?
  - How would you manage exceptions?
- **(S)** What is quality ownership model?
  - Who owns what?
- **(S)** A regulated system requires traceability from requirements to evidence.
  - How would you automate this without making tests implementation-bound?
- **(L)** How would you design an enterprise quality strategy?
- **(A)** How would you govern enterprise quality?

---

## 65. Test Platform Architecture

- **(S)** What is self-service environment provisioning?
  - How would you build it?
- **(S)** What are standard test runners and templates?
  - What would you provide?
- **(S)** What are containerized dependencies?
  - How would you manage them?
- **(S)** What is a contract-testing platform?
  - How would you build it?
- **(S)** What is test-data management?
  - How would you provide it?
- **(S)** What is result and artifact retention?
  - How would you manage it?
- **(S)** What is flake and performance analytics?
  - How would you build it?
- **(S)** Test infrastructure costs keep rising while release confidence remains flat.
  - How would you identify redundant suites and low-value environments?
- **(L)** How would you design a test platform?
- **(A)** How would you govern a test platform?

---

## 66. CI/CD Verification Architecture

- **(S)** What is pull-request feedback?
  - What should it include?
- **(S)** What is post-merge integration?
  - What should it include?
- **(S)** What is pre-production qualification?
  - What should it include?
- **(S)** What is progressive production verification?
  - How would you implement it?
- **(S)** What are scheduled resilience and performance tests?
  - When would you run them?
- **(S)** What are risk-based deployment gates?
  - How would you define them?
- **(S)** What is fast rollback or roll-forward?
  - How would you decide?
- **(S)** Teams disable pipeline security checks because they are slow and noisy.
  - How would you improve signal, feedback speed, exception handling, and ownership?
- **(L)** How would you design CI/CD verification architecture?
- **(A)** How would you govern verification across a delivery pipeline?

---

## 67. Test Data Architecture

- **(S)** What is synthetic data generation?
  - How would you implement it?
- **(S)** What are referentially valid datasets?
  - Why are they important?
- **(S)** What is data masking?
  - When would you use it?
- **(S)** What is tenant isolation?
  - How would you enforce it in test data?
- **(S)** What is retention and deletion?
  - How would you manage it?
- **(S)** What are regulatory constraints?
  - How do they affect test data?
- **(S)** What are repeatable large-volume datasets?
  - How would you create them?
- **(S)** Test infrastructure costs keep rising while release confidence remains flat.
  - How would you identify redundant suites and low-value environments?
- **(L)** How would you design test data architecture?
- **(A)** How would you govern test data?

---

## 68. Environment Architecture

- **(S)** What are local developer dependencies?
  - How would you provide them?
- **(S)** What are ephemeral per-change environments?
  - How would you implement them?
- **(S)** What are shared integration environments?
  - When would you use them?
- **(S)** What are production-like performance environments?
  - How would you build one?
- **(S)** What are region and failure-domain tests?
  - How would you run them?
- **(S)** What are cost controls?
  - How would you manage them?
- **(S)** What is environment ownership?
  - Who owns what?
- **(S)** A critical platform has no production-like performance environment.
  - How would you obtain trustworthy capacity evidence safely?
- **(L)** How would you design environment architecture?
- **(A)** How would you govern environments?

---

## 69. Contract Governance

- **(S)** What are API and event schemas?
  - How would you manage them?
- **(S)** What are consumer-driven expectations?
  - How would you collect them?
- **(S)** What is a compatibility policy?
  - How would you define one?
- **(S)** What are deprecation windows?
  - How would you enforce them?
- **(S)** What is version-skew testing?
  - How would you test it?
- **(S)** What are provider and consumer ownership?
  - Who owns what?
- **(S)** Hundreds of microservices share no contract-testing strategy and integration failures occur weekly.
  - What platform and governance would you establish?
- **(L)** How would you govern contracts?
- **(A)** How would you build a contract governance program?

---

## 70. Performance & Capacity Architecture

- **(S)** What are user-journey SLOs?
  - How would you define them?
- **(S)** What are workload and growth models?
  - How would you build them?
- **(S)** What is shared-platform capacity?
  - How would you test it?
- **(S)** What are bottleneck and saturation tests?
  - How would you run them?
- **(S)** What are cost-performance goals?
  - How would you balance them?
- **(S)** What are release regression budgets?
  - How would you set them?
- **(S)** What is a capacity review cadence?
  - How would you run it?
- **(S)** A critical platform has no production-like performance environment.
  - How would you obtain trustworthy capacity evidence safely?
- **(L)** How would you design performance and capacity architecture?
- **(A)** How would you govern performance and capacity?

---

## 71. Resilience & Disaster-Recovery Assurance

- **(S)** What are failure-mode-driven experiments?
  - How would you design them?
- **(S)** What is dependency degradation?
  - How would you test it?
- **(S)** What is zone and region loss?
  - How would you test it?
- **(S)** What is data recovery?
  - How would you test it?
- **(S)** What are operational runbooks?
  - How would you validate them?
- **(S)** What are failover and restore exercises?
  - How often would you run them?
- **(S)** What is verified RTO and RPO?
  - How would you verify?
- **(S)** Disaster-recovery documentation exists, but no restore has been attempted.
  - How would you build recurring, auditable evidence?
- **(L)** How would you design resilience and DR assurance?
- **(A)** How would you govern resilience and DR?

---

## 72. Security Assurance Architecture

- **(S)** What are secure SDLC controls?
  - How would you integrate them?
- **(S)** What is threat-model-derived testing?
  - How would you implement it?
- **(S)** What is identity and tenant-boundary verification?
  - How would you test it?
- **(S)** What is supply-chain testing?
  - How would you implement it?
- **(S)** What is continuous exposure validation?
  - How would you build it?
- **(S)** When would you use independent penetration testing?
  - What would it cover?
- **(S)** What are incident-response exercises?
  - How would you run them?
- **(S)** A dependency vulnerability has a high severity score but is unreachable in the application.
  - How would reachability and threat context affect prioritization?
- **(L)** How would you design security assurance architecture?
- **(A)** How would you govern security assurance?

---

## 73. Governance Outcomes

- **(S)** What is release confidence?
  - How would you measure it?
- **(S)** What is fast feedback?
  - How would you measure it?
- **(S)** What is low escaped-defect impact?
  - How would you measure it?
- **(S)** What is predictable performance?
  - How would you measure it?
- **(S)** What is recoverability?
  - How would you measure it?
- **(S)** What is developer productivity?
  - How would you measure it?
- **(S)** What is sustainable test cost?
  - How would you measure it?
- **(S)** Leadership uses code coverage as the primary quality target.
  - Which outcome and risk metrics would you propose instead?
- **(L)** How would you define governance outcomes?
- **(A)** How would you measure quality program success?

---

## 74. Scenario-Based Questions — Unit Tests & Test Design

**S1. Private Helper Refactor Breaks Test**
A unit test fails whenever a private helper method is refactored, although behavior is unchanged.
- How would you redesign the test boundary?
- What would you change?

**S2. Hundreds of Mock Expectations**
A service has hundreds of mock expectations and small changes break dozens of tests.
- Which dependencies should remain mocked?
- How would you fix it?

**S3. Date-Sensitive Test Fails After Midnight**
A date-sensitive test fails after midnight or in another time zone.
- How would you control time and define the expected behavior?
- What would you change?

**S4. Async Test Exits Before Completion**
An async test passes locally but sometimes exits before background work completes in CI.
- Which awaiting and synchronization problem would you investigate?
- What would you fix?

**S5. Retry Test Uses Real Delays**
A retry test uses real delays and takes several seconds.
- How would controllable time or policy callbacks improve it?
- What would you change?

**S6. Mock Verification Without Outcome**
A test verifies that a repository method was called but never checks the resulting business outcome.
- What confidence is missing?
- What would you change?

**S7. Tests Pass Alone but Fail Together**
Two tests pass alone but fail when run together.
- Which shared state, static data, environment, and cleanup causes would you inspect?
- What would you fix?

**S8. High Coverage, Low Mutation Score**
Code coverage is high, but mutation testing shows many changes survive.
- What does that reveal about the assertions?
- What would you change?

---

## 75. Scenario-Based Questions — Integration & Database Testing

**S9. In-Memory Passes, SQL Server Fails**
EF Core tests pass with an in-memory substitute but fail against SQL Server.
- Which relational behaviors were not exercised?
- What would you change?

**S10. Parallel Database Test Failures**
Integration tests share one database and fail during parallel execution.
- How would you isolate data without making the suite prohibitively slow?
- What would you change?

**S11. Migration Fails on Realistic Data**
A migration succeeds on an empty database but fails on realistic production data.
- What migration tests and datasets were missing?
- What would you change?

**S12. Second Connection Not in Transaction**
Tests roll back each transaction, but code opens a second connection that does not participate.
- How would you redesign isolation and cleanup?
- What would you change?

**S13. Mocked Broker Misses Serialization**
A test uses a mocked message broker and misses serialization incompatibility.
- Which real integration boundary should be added?
- What would you change?

**S14. Unreliable Third-Party Sandbox**
A third-party sandbox is slow and unreliable.
- How would you divide contract, virtualized, and limited live integration tests?
- What would you change?

**S15. Slow Container Startup**
Containerized integration tests dominate CI startup time.
- How would fixture scope, reuse, and parallelism improve feedback safely?
- What would you change?

**S16. Tiny Dataset Hides Missing Index**
Database tests use one tiny dataset and never expose a missing index.
- Where should performance-realistic data be introduced?
- What would you change?

---

## 76. Scenario-Based Questions — API, Contract & E2E Testing

**S17. 200 for Every Error**
An endpoint returns `200` for every error and encodes failure in JSON.
- Which functional and contract assertions would detect the problem?
- What would you change?

**S18. Cross-Tenant Resource Update**
A role-based test passes, but users can update resources owned by another tenant.
- How would you build the authorization matrix?
- What would you change?

**S19. Required Field Breaks Consumers**
A provider adds a required response field and independently deployed consumers fail.
- Which compatibility and contract policy was missing?
- What would you change?

**S20. UI Prerequisites Slow Tests**
Browser tests create all prerequisites through the UI and take an hour.
- How would API-assisted setup preserve useful coverage?
- What would you change?

**S21. Fixed Sleeps Flaky Under Load**
An E2E test uses fixed sleeps and fails under slower CI load.
- How would condition-based waiting and diagnostics replace them?
- What would you change?

**S22. Cross-Service Checkout Failure**
Every service passes its own tests, but checkout fails after deployment.
- Which cross-service journey and contract boundaries need coverage?
- What would you change?

**S23. CSS Class Locators Break**
UI tests rely on CSS classes that designers frequently rename.
- Which user-facing or accessible locators are more stable?
- What would you change?

**S24. E2E Retry Hides Race Condition**
An E2E test retries three times and eventually passes, hiding a race condition.
- How should retries and quarantine be handled?
- What would you change?

---

## 77. Scenario-Based Questions — Performance & Load Testing

**S25. Average Latency Good, Users Complain**
Average latency meets the target, but users report frequent slow requests.
- Which percentile and workload data would you inspect?
- What would you change?

**S26. Load Generator CPU Saturated**
A load test reaches the target request rate, but the load generator CPU is saturated.
- Can the result be trusted?
- What would you change?

**S27. Throughput Plateau**
Throughput stops increasing while latency and queue depth rise.
- How would you identify the saturated resource?
- What would you change?

**S28. Closed-Model Distortion**
A closed-model test reports good latency, but production receives a fixed arrival rate and collapses.
- How did the workload model distort the result?
- What would you change?

**S29. Memory Grows Over Hours**
A five-minute load test passes, but memory grows until the service crashes after several hours.
- Which test type is needed?
- What would you change?

**S30. Cold-Start Latency**
Cache-warmed tests look fast, but a deployment causes severe cold-start latency.
- How would you test both states?
- What would you change?

**S31. Connection Pool Exhaustion**
A database connection pool reaches its limit before CPU is busy.
- Which application and database metrics would confirm the bottleneck?
- What would you change?

**S32. Cost-Per-Transaction Trade-Off**
A performance improvement lowers latency but doubles infrastructure cost.
- Which cost-per-transaction decision should be made?
- What would you change?

**S33. Unrealistic Uniform Traffic**
A load test sends unrealistic uniform traffic across users and data.
- How could hot keys and production distributions change the result?
- What would you change?

**S34. P99 Regression with High Variance**
P99 regresses by 20 percent between releases, but natural variance is high.
- How would baselines, repeats, and thresholds establish confidence?
- What would you change?

---

## 78. Scenario-Based Questions — Messaging, Concurrency & Failure Testing

**S35. Duplicate Delivery**
A payment consumer is tested only for one successful delivery.
- How would you test duplicates, redelivery, partial failure, and idempotency?
- What would you change?

**S36. Fixed Wait for Eventual Completion**
An event-driven test uses a fixed wait and intermittently misses eventual completion.
- How would bounded polling and observability improve it?
- What would you change?

**S37. Concurrent Coupon Redemption**
Two concurrent requests redeem the same coupon.
- Which high-contention test would expose the violated invariant?
- What would you change?

**S38. Retry Duplicates Side Effect**
A service retries after timeout and duplicates a side effect whose first result was unknown.
- What failure test demonstrates the need for idempotency?
- What would you change?

**S39. Slow Dependency Not Failing**
The circuit breaker is unit-tested, but a real dependency returns slowly rather than failing.
- Which integration fault should be injected?
- What would you change?

**S40. Dead-Letter Path Never Exercised**
A dead-letter queue path has never run outside production.
- What messages, alerts, and replay behavior should be exercised?
- What would you change?

**S41. Regional Failover Loses Writes**
A regional failover succeeds for compute but loses recent writes.
- Which recovery and data-consistency tests were missing?
- What would you change?

**S42. Chaos Without Steady State**
A chaos experiment terminates random instances but has no steady-state metric or abort condition.
- How would you redesign it?
- What would you change?

---

## 79. Scenario-Based Questions — Security & Production Verification

**S43. Authentication Passes, Authorization Missed**
Authentication tests pass, but an ordinary user can call an admin operation directly.
- Which distinction between authentication and authorization was missed?
- What would you change?

**S44. Scan Clean, IDOR Exists**
A security scan finds no issue, but changing an object ID exposes another user's record.
- Which manual and automated tests should cover this?
- What would you change?

**S45. Tokens in Test Logs**
Logs generated during tests contain tokens and personal data.
- How would artifact and redaction controls change?
- What would you change?

**S46. Canary Metrics Normal, Business KPI Down**
A canary has normal technical metrics but sharply lower checkout completion.
- Which business signal should control rollout?
- What would you change?

**S47. Smoke Tests Mutate Production**
Post-deployment smoke tests mutate production data.
- How would you design safe synthetic transactions and cleanup?
- What would you change?

**S48. CSP Fails in Production**
A feature works in staging but fails under production Content Security Policy.
- Which environment and browser tests should detect it earlier?
- What would you change?

**S49. High CVSS but Unreachable**
A dependency vulnerability has a high severity score but is unreachable in the application.
- How would reachability and threat context affect prioritization?
- What would you change?

**S50. Recurring Incident Without Regression Test**
A production incident recurs because the fix has no regression test.
- At which test level should the failure be captured?
- What would you change?

---

## 80. Scenario-Based Questions — CI, Flakiness & Test Operations

**S51. 90-Minute PR Tests**
Pull-request tests take 90 minutes, so developers batch changes and bypass checks.
- How would you redesign the feedback stages?
- What would you change?

**S52. Flaky Test Retried Until Green**
A flaky test is retried until green and has failed intermittently for months.
- Which ownership, quarantine, and repair policy would you introduce?
- What would you change?

**S53. Parallel Collisions**
Parallelizing the suite makes it faster but causes port, file, and database collisions.
- How would you make tests parallel-safe?
- What would you change?

**S54. Shared Staging Broken**
A shared staging environment is constantly broken by unrelated deployments.
- Would ephemeral environments solve the whole problem?
- What would you change?

**S55. No Failure Artifacts**
Test failures provide only an assertion message with no logs or request trace.
- Which artifacts should CI capture automatically?
- What would you change?

**S56. Duplicate Expensive Coverage**
Teams duplicate expensive E2E coverage for behavior already proven at lower levels.
- How would you rationalize the portfolio?
- What would you change?

**S57. Docs Change Runs Everything**
A pull request changes only documentation but runs every performance and browser test.
- Where can risk-based selection reduce cost safely?
- What would you change?

**S58. Canned Success from Sandbox**
Tests are green because a required external sandbox silently returns canned success.
- How would environment health validation expose it?
- What would you change?

---

## 81. Scenario-Based Questions — .NET Implementation

**S59. Auth Middleware Bypassed**
An ASP.NET Core integration test replaces the database but accidentally bypasses authentication middleware.
- How would `WebApplicationFactory` setup preserve the pipeline?
- What would you change?

**S60. Exact ProblemDetails Assertions**
A test asserts an exact `ProblemDetails` timestamp and trace identifier.
- Which fields should remain flexible?
- What would you change?

**S61. Shared Mutable Fixture**
An xUnit fixture shares mutable entities across tests.
- How would fixture scope and fresh test data change?
- What would you change?

**S62. .Result Deadlock**
A .NET test blocks on `.Result` and hangs under a synchronization context.
- How should async tests be written?
- What would you change?

**S63. Mocked DbSet Misleads**
A mocked EF Core `DbSet` passes LINQ behavior that the provider cannot translate.
- Which testing boundary is appropriate?
- What would you change?

**S64. BackgroundService Timing Test**
A `BackgroundService` test relies on timing and never shuts down cleanly.
- How would cancellation and observable completion improve it?
- What would you change?

**S65. Microbenchmark vs Load Test**
BenchmarkDotNet shows a method is faster, but the API load test does not improve.
- How do microbenchmark and system bottlenecks differ?
- What would you change?

**S66. Testcontainers Resource Leak**
A Testcontainers suite leaves resources after cancellation.
- Which lifecycle and CI cleanup controls are required?
- What would you change?

---

## 82. Scenario-Based Questions — Senior & Architect

**S67. Full E2E for Every Requirement**
A team proposes full E2E coverage for every requirement.
- How would you balance confidence, feedback time, and maintenance cost?
- What would you recommend?

**S68. Regulated Traceability**
A regulated system requires traceability from requirements to evidence.
- How would you automate this without making tests implementation-bound?
- What would you do?

**S69. No Contract-Testing Strategy**
Hundreds of microservices share no contract-testing strategy and integration failures occur weekly.
- What platform and governance would you establish?
- What would you do?

**S70. No Production-Like Performance Environment**
A critical platform has no production-like performance environment.
- How would you obtain trustworthy capacity evidence safely?
- What would you do?

**S71. Coverage as Primary Target**
Leadership uses code coverage as the primary quality target.
- Which outcome and risk metrics would you propose instead?
- What would you do?

**S72. Ownership Disagreement**
Teams disagree whether quality engineers or developers own automation.
- How would responsibilities be structured?
- What would you do?

**S73. Untested Disaster Recovery**
Disaster-recovery documentation exists, but no restore has been attempted.
- How would you build recurring, auditable evidence?
- What would you do?

**S74. Rising Test Infrastructure Costs**
Test infrastructure costs keep rising while release confidence remains flat.
- How would you identify redundant suites and low-value environments?
- What would you do?

---

## 83. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Test verifies private method
```csharp
[Fact]
public void CalculateDiscount_ReturnsCorrectValue()
{
    var service = new PricingService();
    var result = service.CalculateDiscountInternal(100, 0.1m);
    Assert.Equal(90m, result);
}
```

**(S)** Fixed sleep in async test
```csharp
[Fact]
public async Task Order_Completes_Async()
{
    await _service.PlaceOrderAsync(order);
    await Task.Delay(2000);
    Assert.True(order.IsCompleted);
}
```

**(S)** Shared mutable state
```csharp
private static List<Order> _orders = new();

[Fact]
public void Test1() { _orders.Add(new Order()); }

[Fact]
public void Test2() { Assert.Single(_orders); }
```

**(S)** Test depends on execution order
```csharp
[Fact]
public void CreateUser() { _userId = _service.Create("a@b.com"); }

[Fact]
public void GetUser() { Assert.NotNull(_service.Get(_userId)); }
```

**(S)** Mocking pure value object
```csharp
var mockMoney = new Mock<Money>();
mockMoney.Setup(m => m.Amount).Returns(100);
```

**(S)** Assertion without business meaning
```csharp
Assert.NotNull(result);
Assert.True(result.Id > 0);
```

**(S)** Real network call in unit test
```csharp
[Fact]
public async Task GetWeather_ReturnsData()
{
    var client = new HttpClient();
    var result = await client.GetStringAsync("https://api.weather.com/...");
    Assert.Contains("temp", result);
}
```

**(S)** Database test with in-memory provider
```csharp
var options = new DbContextOptionsBuilder<AppDbContext>()
    .UseInMemoryDatabase("test")
    .Options;
```

**(S)** E2E test with CSS locator
```csharp
await page.ClickAsync(".btn-primary.submit-order");
```

**(S)** Test retries without condition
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

**(S)** Assertion on exact timestamp
```csharp
Assert.Equal("2025-01-01T00:00:00Z", problem.Timestamp);
```

**(S)** Blocking on async
```csharp
[Fact]
public void GetData_Returns()
{
    var result = _service.GetDataAsync().Result;
    Assert.NotNull(result);
}
```

**(S)** Test without cleanup
```csharp
[Fact]
public async Task CreateOrder()
{
    await _db.Orders.AddAsync(new Order());
    await _db.SaveChangesAsync();
    Assert.Equal(1, await _db.Orders.CountAsync());
}
```

**(S)** Coverage-only assertion
```csharp
[Fact]
public void Process_DoesNotThrow()
{
    _service.Process(input);
}
```

**(S)** Test with hardcoded date
```csharp
[Fact]
public void IsExpired_ReturnsTrue()
{
    var policy = new Policy { Expiry = new DateTime(2020, 1, 1) };
    Assert.True(policy.IsExpired());
}
```

**(S)** Missing cancellation
```csharp
[Fact]
public async Task LongRunning_Completes()
{
    await _service.RunAsync(CancellationToken.None);
}
```

**(S)** Test asserts implementation detail
```csharp
mockRepo.Verify(r => r.SaveAsync(It.IsAny<Order>()), Times.Once);
```

**(S)** Parallel-unsafe test
```csharp
[Fact]
public async Task WritesToSharedFile()
{
    await File.WriteAllTextAsync("test.txt", "data");
}
```

**(S)** Test without meaningful input
```csharp
[Fact]
public void Calculate_ReturnsZero()
{
    Assert.Equal(0, _calculator.Calculate(0));
}
```

---

## 84. Real-World Scenario Scripts

**S75. The Flaky E2E Suite**
An E2E suite fails 20% of the time in CI.
- How would you diagnose?
- What would you change?
- How would you prevent recurrence?

**S76. The Slow Test Suite**
The test suite takes 90 minutes and developers avoid it.
- How would you profile?
- What would you optimize?
- What would you change?

**S77. The False Confidence**
Tests pass but production defects escape.
- How would you investigate?
- What would you change?
- How would you measure improvement?

**S78. The Database Test Isolation Problem**
Integration tests interfere with each other.
- How would you diagnose?
- What would you change?
- How would you verify?

**S79. The Contract Drift**
Services integrate successfully in tests but fail in production.
- How would you detect?
- What would you add?
- How would you prevent?

**S80. The Performance Regression**
Performance degrades after a release.
- How would you detect?
- What would you measure?
- How would you prevent?

**S81. The Security Gap**
A penetration test finds a vulnerability missed by automation.
- How would you investigate?
- What would you add?
- How would you prevent?

**S82. The Coverage Illusion**
Coverage is high but bugs escape.
- How would you investigate?
- What would you change?
- What metrics would you use instead?

**S83. The Migration Failure**
A database migration fails in production.
- How would you recover?
- What would you change?
- How would you test?

**S84. The Chaos Experiment**
A chaos experiment causes an outage.
- How would you investigate?
- What would you change?
- How would you prevent?

**S85. The Test Data Problem**
Test data is inconsistent or sensitive.
- How would you fix?
- What would you change?
- How would you govern?

**S86. The Environment Drift**
Staging behaves differently from production.
- How would you detect?
- What would you fix?
- How would you prevent?

**S87. The Observability Gap**
You cannot diagnose a test failure.
- What would you add?
- How would you capture it?
- How would you standardize?

**S88. The Legacy Test Suite**
You inherit a legacy test suite with no documentation.
- How would you assess it?
- What would you keep?
- What would you modernize?

**S89. The Quality Culture**
A team treats testing as a gatekeeping activity.
- How would you change the culture?
- What would you do first?
- How would you measure success?

**S90. The Test Platform**
Multiple teams duplicate test infrastructure.
- How would you consolidate?
- What would you provide?
- How would you govern?

---