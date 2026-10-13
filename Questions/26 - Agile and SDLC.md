# Agile and SDLC — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Agile values and frameworks, the software development lifecycle, requirements and discovery, planning and estimation, flow optimization, quality, delivery, security, and organizational delivery design for software engineers, senior engineers, technical leads, Scrum Masters, product owners, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and organizational implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering or organizational situation. Questions marked **(Code)** include a snippet or artifact to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on Agile and SDLC as disciplines; CI/CD pipelines, microservices, and software architecture patterns have separate banks, though cross-references are noted where useful.

---

## Table of Contents

1. [SDLC Fundamentals](#1-sdlc-fundamentals)
2. [SDLC Approaches & Selection](#2-sdlc-approaches--selection)
3. [Agile Foundations & Values](#3-agile-foundations--values)
4. [Scrum](#4-scrum)
5. [Kanban & Flow](#5-kanban--flow)
6. [Scrum vs Kanban Selection](#6-scrum-vs-kanban-selection)
7. [Requirements, Discovery & Backlog](#7-requirements-discovery--backlog)
8. [Work Decomposition & Slicing](#8-work-decomposition--slicing)
9. [Planning, Estimation & Forecasting](#9-planning-estimation--forecasting)
10. [Prioritization & Value](#10-prioritization--value)
11. [Quality & Built-in Quality](#11-quality--built-in-quality)
12. [Agile Engineering Practices](#12-agile-engineering-practices)
13. [Release, Deployment & Continuous Delivery](#13-release-deployment--continuous-delivery)
14. [Feedback Loops & Operational Lifecycle](#14-feedback-loops--operational-lifecycle)
15. [Risk, Technical Debt & Evolutionary Design](#15-risk-technical-debt--evolutionary-design)
16. [Flow Optimization & Delivery Metrics](#16-flow-optimization--delivery-metrics)
17. [Secure SDLC & Compliance](#17-secure-sdlc--compliance)
18. [Team Collaboration & Team Topology](#18-team-collaboration--team-topology)
19. [Product Operating Model & Portfolio](#19-product-operating-model--portfolio)
20. [Scaling Delivery & Managing Dependencies](#20-scaling-delivery--managing-dependencies)
21. [Organizational Impediments & Transformation](#21-organizational-impediments--transformation)
22. [Governance, Metrics & Incentives](#22-governance-metrics--incentives)
23. [Scenario-Based Interviews](#23-scenario-based-interviews)

---

## 1. SDLC Fundamentals

**Q1.1 [J]** What is the Software Development Life Cycle, and why does it exist?

**Q1.2 [J]** What are the common phases of an SDLC — discovery, planning, requirements analysis, architecture and design, implementation, testing, release and deployment, operations and maintenance, retirement?

**Q1.3 [M]** Why does retirement deserve a place in the lifecycle, and what kinds of systems tend to be retired badly?

**Q1.4 [S]** What is feedback throughout the lifecycle, and how does it differ from phase-gate review?

**Q1.5 [S] (Scenario)** A team has no feedback loop after deployment.

Follow-up questions:

- **Q1.5.1:** What problems does this cause over time?
- **Q1.5.2:** How would you introduce a feedback loop incrementally?

**Q1.6 [J]** What is a software development role, and what are the common roles on a team?

**Q1.7 [J]** What is a requirement, and what is a design?

**Q1.8 [J]** What is coding, and what is testing?

**Q1.9 [J]** What is deployment, and what is version control?

**Q1.10 [M]** What is a code review, and why is it important?

**Q1.11 [M]** What is the testing pyramid, and what are its layers?

**Q1.12 [M]** What is CI/CD, and how does it relate to the SDLC?

**Q1.13 [S]** What is a product, and what is a project?

**Q1.14 [S]** What is risk, and what is security awareness in the SDLC?

**Q1.15 [S]** What is operational awareness, and why does it matter for engineers?

**Q1.16 [L] (Scenario)** You are designing an SDLC for a new product that will serve both internal and external customers.

Follow-up questions:

- **Q1.16.1:** How would you tailor the lifecycle to internal versus external concerns?
- **Q1.16.2:** How would you measure whether the lifecycle is working?

**Q1.17 [A] (Scenario)** You are governing SDLC across an enterprise with many product teams, legacy systems, and regulatory obligations.

Follow-up questions:

- **Q1.17.1:** What would you standardize, and what would you leave to teams?
- **Q1.17.2:** How would you handle regulated and safety-critical systems?

---

## 2. SDLC Approaches & Selection

**Q2.1 [J]** What is Waterfall, and what is iterative development?

**Q2.2 [J]** What is incremental delivery, and what is Agile?

**Q2.3 [M]** What is hybrid delivery, and when would you use it?

**Q2.4 [M]** How do predictive and adaptive approaches differ, and what factors drive the choice?

**Q2.5 [S] (Scenario)** A stable, well-understood migration has a fixed legal deadline.

Follow-up questions:

- **Q2.5.1:** Would a predictive, iterative, or hybrid lifecycle fit best?
- **Q2.5.2:** What would you recommend, and why?

**Q2.6 [S] (Scenario)** A startup uses extensive upfront architecture for unvalidated features.

Follow-up questions:

- **Q2.6.1:** How would you balance architectural risk with rapid learning?
- **Q2.6.2:** What would you change?

**Q2.7 [L] (Scenario)** You are choosing an SDLC approach for a program that spans several teams and stakeholders.

Follow-up questions:

- **Q2.7.1:** What factors drive the choice?
- **Q2.7.2:** How would you sequence adoption?

**Q2.8 [A] (Scenario)** You are governing SDLC approaches across an enterprise.

Follow-up questions:

- **Q2.8.1:** What governance would you put in place?
- **Q2.8.2:** How would you handle teams that want to use different approaches?

---

## 3. Agile Foundations & Values

**Q3.1 [J]** What are the Agile values, and what are the Agile principles?

**Q3.2 [J]** What is early and frequent value delivery, and why does it matter?

**Q3.3 [M]** What is responding to change, and how does it work in practice?

**Q3.4 [M]** What is customer collaboration, and why is it important?

**Q3.5 [S]** What is working software as evidence of progress, and how does it differ from documentation?

**Q3.6 [S]** What is sustainable pace, and why does it matter?

**Q3.7 [S]** What is continuous improvement, and how would you implement it?

**Q3.8 [S]** What does "Agile as a mindset, not a framework" mean, and what are the practical implications?

**Q3.9 [S] (Scenario)** An organization performs every Scrum ceremony but still has six-month release cycles.

Follow-up questions:

- **Q3.9.1:** Which system constraints would you investigate first?
- **Q3.9.2:** What would you change about the underlying system rather than the ceremonies?

**Q3.10 [L] (Scenario)** You are introducing Agile to an organization with a long history of predictive delivery.

Follow-up questions:

- **Q3.10.1:** What would you do first?
- **Q3.10.2:** How would you handle resistance?

**Q3.11 [A] (Scenario)** You are governing Agile across an enterprise with many teams and stakeholders.

Follow-up questions:

- **Q3.11.1:** What governance would you put in place?
- **Q3.11.2:** How would you prevent Agile from degrading into ceremony?

---

## 4. Scrum

**Q4.1 [J]** What is a Product Owner, what is a Scrum Master, and what are Developers?

**Q4.2 [J]** What is a Product Backlog, and what is a Sprint Backlog?

**Q4.3 [J]** What is an Increment, what is a Product Goal, and what is a Sprint Goal?

**Q4.4 [M]** What is a Definition of Done, and why is it important?

**Q4.5 [M]** What is Sprint Planning, what is the Daily Scrum, what is Sprint Review, and what is Sprint Retrospective?

**Q4.6 [M]** What is backlog refinement, and how does it work?

**Q4.7 [S] (Scenario)** A Product Owner changes priorities halfway through every Sprint.

Follow-up questions:

- **Q4.7.1:** What would you preserve, renegotiate, or change about the planning model?
- **Q4.7.2:** How would you protect the Sprint Goal while remaining responsive?

**Q4.8 [S] (Scenario)** Daily Scrum has become a manager status report.

Follow-up questions:

- **Q4.8.1:** How would you restore its purpose?
- **Q4.8.2:** What would you change about how the team coordinates day to day?

**Q4.9 [S] (Scenario)** A team repeatedly carries half its Sprint Backlog into the next Sprint.

Follow-up questions:

- **Q4.9.1:** How would you diagnose planning, interruption, slicing, and quality issues?
- **Q4.9.2:** What would you change?

**Q4.10 [S] (Scenario)** Retrospectives generate many actions, but none are completed.

Follow-up questions:

- **Q4.10.1:** How would you make improvement work visible?
- **Q4.10.2:** How would you keep it from being deprioritized?

**Q4.11 [S] (Scenario)** A team repeatedly declares features done before integration and security testing.

Follow-up questions:

- **Q4.11.1:** How should the Definition of Done change?
- **Q4.11.2:** What would you do to enforce it?

**Q4.12 [S]** What is scope negotiation within a Sprint, and what is a potentially releasable Increment?

**Q4.13 [S]** What is a burndown chart, and what is a burnup chart?

**Q4.14 [L] (Scenario)** You are designing a Scrum implementation for a team that has never used it.

Follow-up questions:

- **Q4.14.1:** What would you customize for their context?
- **Q4.14.2:** How would you measure whether it is working?

**Q4.15 [A] (Scenario)** You are governing Scrum across an enterprise with many teams.

Follow-up questions:

- **Q4.15.1:** What governance would you put in place?
- **Q4.15.2:** How would you handle teams that resist?

---

## 5. Kanban & Flow

**Q5.1 [J]** What is visualizing workflow, and why is it important?

**Q5.2 [J]** What is a work-in-progress limit, and how does it work?

**Q5.3 [M]** What is pull-based work, and how does it differ from push?

**Q5.4 [M]** What are explicit workflow policies, and why are they important?

**Q5.5 [M]** What is managing flow, and how would you measure it?

**Q5.6 [M]** What is continuous improvement in a Kanban context?

**Q5.7 [S] (Scenario)** Twenty items are in progress and code review is the bottleneck.

Follow-up questions:

- **Q5.7.1:** How would WIP limits and swarming change the workflow?
- **Q5.7.2:** What would you change first?

**Q5.8 [S]** What is a workflow state, and how would you define one?

**Q5.9 [S]** What is a pull criterion, and how would you define it?

**Q5.10 [S]** What is a blocked-work policy, and why is it important?

**Q5.11 [S]** What are classes of service, and how do they work?

**Q5.12 [S]** What is lead time, what is cycle time, and what is throughput?

**Q5.13 [S]** What is a cumulative-flow diagram, and what does it show?

**Q5.14 [S] (Scenario)** Production support work makes Sprint commitments unreliable.

Follow-up questions:

- **Q5.14.1:** Would you reserve capacity, use classes of service, or adopt continuous flow?
- **Q5.14.2:** What would you recommend?

**Q5.15 [L] (Scenario)** You are designing a Kanban system for a team that has never used one.

Follow-up questions:

- **Q5.15.1:** How would you design the workflow and initial WIP limits?
- **Q5.15.2:** How would you evolve the system over time?

**Q5.16 [A] (Scenario)** You are governing Kanban across an enterprise.

Follow-up questions:

- **Q5.16.1:** What would you standardize?
- **Q5.16.2:** How would you handle teams with very different workflows?

---

## 6. Scrum vs Kanban Selection

**Q6.1 [S]** What is timeboxed delivery, and what is continuous flow?

**Q6.2 [S]** What is Sprint commitment, and what is WIP control?

**Q6.3 [S]** What is Scrum with Kanban, and how does it work?

**Q6.4 [S]** How do you choose based on work characteristics, and what factors matter?

**Q6.5 [S] (Scenario)** A team has unpredictable interrupt-driven work.

Follow-up questions:

- **Q6.5.1:** Would Scrum or Kanban fit better?
- **Q6.5.2:** What would you recommend?

**Q6.6 [S] (Scenario)** A team has a stable, predictable backlog.

Follow-up questions:

- **Q6.6.1:** Would Scrum or Kanban fit better?
- **Q6.6.2:** What would you recommend?

**Q6.7 [L] (Scenario)** You are choosing between Scrum and Kanban for a team.

Follow-up questions:

- **Q6.7.1:** What factors matter?
- **Q6.7.2:** How would you sequence adoption?

**Q6.8 [A] (Scenario)** You are governing the choice across an enterprise.

Follow-up questions:

- **Q6.8.1:** What would you standardize?
- **Q6.8.2:** How would you handle teams that want to switch?

---

## 7. Requirements, Discovery & Backlog

**Q7.1 [J]** What is a product vision, and what is a product goal?

**Q7.2 [J]** What is an epic, a feature, a user story, and a task?

**Q7.3 [M]** What is the purpose of a user story, and what makes a useful one?

**Q7.4 [M]** What are acceptance criteria, and how do they differ from a Definition of Done?

**Q7.5 [M]** What are functional requirements, and what are non-functional requirements?

**Q7.6 [M]** What is backlog ordering, and how would you prioritize?

**Q7.7 [S] (Scenario)** Acceptance criteria describe only the happy path, and production defects appear around edge cases.

Follow-up questions:

- **Q7.7.1:** How would you improve requirement conversations?
- **Q7.7.2:** What would you change in how the team writes stories?

**Q7.8 [S] (Scenario)** A mandatory regulatory requirement has little visible customer value.

Follow-up questions:

- **Q7.8.1:** How should it be prioritized and represented?
- **Q7.8.2:** How would you communicate the trade-off to stakeholders?

**Q7.9 [S]** What are stakeholder interviews, example mapping, and user-story mapping?

**Q7.10 [S]** What are acceptance criteria by example, and how would you write them?

**Q7.11 [S]** What is a Definition of Ready, and is it required by Scrum?

**Q7.12 [S] (Scenario)** Teams spend weeks refining stories that are later discarded.

Follow-up questions:

- **Q7.12.1:** How would you improve discovery and backlog refinement?
- **Q7.12.2:** What would you change about the amount of upfront refinement?

**Q7.13 [L] (Scenario)** You are designing a backlog management process for a product.

Follow-up questions:

- **Q7.13.1:** How would you structure refinement, ordering, and readiness?
- **Q7.13.2:** How would you keep the backlog from becoming a wish list?

**Q7.14 [L] (Scenario)** You are designing a discovery process for a product.

Follow-up questions:

- **Q7.14.1:** How would you gather and validate requirements?
- **Q7.14.2:** How would you avoid excess discovery?

**Q7.15 [A] (Scenario)** You are governing requirements and discovery across an enterprise.

Follow-up questions:

- **Q7.15.1:** What governance would you put in place?
- **Q7.15.2:** How would you handle regulated workloads?

---

## 8. Work Decomposition & Slicing

**Q8.1 [S]** What is vertical slicing, and how does it work?

**Q8.2 [S]** What is a thin end-to-end increment, and why is it important?

**Q8.3 [S]** How do you split a feature by workflow, by rule, by data, or by happy path?

**Q8.4 [S]** What are technical-layer stories, and why are they problematic?

**Q8.5 [S]** What is a spike, and when would you use one?

**Q8.6 [S]** What is enabler work, and how would you handle it?

**Q8.7 [S] (Scenario)** A team completes many tasks but rarely finishes user stories within a Sprint.

Follow-up questions:

- **Q8.7.1:** Which flow and slicing problems would you inspect?
- **Q8.7.2:** What would you change?

**Q8.8 [S] (Scenario)** A feature is estimated as several months of work.

Follow-up questions:

- **Q8.8.1:** How would you split it into valuable, testable increments?
- **Q8.8.2:** What would you do first?

**Q8.9 [L] (Scenario)** You are designing a work decomposition strategy for a complex product.

Follow-up questions:

- **Q8.9.1:** How would you ensure increments are valuable?
- **Q8.9.2:** How would you handle enabler work?

**Q8.10 [A] (Scenario)** You are governing decomposition across an enterprise.

Follow-up questions:

- **Q8.10.1:** What standards would you set?
- **Q8.10.2:** How would you handle teams that resist?

---

## 9. Planning, Estimation & Forecasting

**Q9.1 [J]** What is estimation, what is commitment, and how do they differ?

**Q9.2 [J]** What is relative estimation, and what are story points?

**Q9.3 [M]** What is capacity, and how would you calculate it?

**Q9.4 [M]** What are dependencies, and what are risks in planning?

**Q9.5 [M]** What is Planning Poker, and how does it work?

**Q9.6 [M]** What is capacity-based planning, and how does it work?

**Q9.7 [S]** What is velocity, and what are its limitations?

**Q9.8 [S]** What is throughput-based forecasting, and how does it work?

**Q9.9 [S]** What are confidence ranges, and why are they useful?

**Q9.10 [S] (Scenario)** A feature is estimated as several months of work.

Follow-up questions:

- **Q9.10.1:** How would you split it into valuable, testable increments?
- **Q9.10.2:** How would you forecast delivery without false precision?

**Q9.11 [S] (Scenario)** A team cannot estimate unfamiliar integration work.

Follow-up questions:

- **Q9.11.1:** When would you use a spike, prototype, range, or dependency investigation?
- **Q9.11.2:** What would you recommend?

**Q9.12 [S] (Scenario)** Executives demand a precise annual feature roadmap despite major uncertainty.

Follow-up questions:

- **Q9.12.1:** How would you provide useful forecasts without false certainty?
- **Q9.12.2:** What would you recommend?

**Q9.13 [S] (Scenario)** Velocity rises every quarter, but releases do not become faster.

Follow-up questions:

- **Q9.13.1:** What might be happening?
- **Q9.13.2:** Which metrics would you use instead?

**Q9.14 [S] (Scenario)** Management compares individual developers by story points.

Follow-up questions:

- **Q9.14.1:** What behavioral and measurement problems would this create?
- **Q9.14.2:** How would you push back?

**Q9.15 [L] (Scenario)** You are designing an estimation process for a team.

Follow-up questions:

- **Q9.15.1:** How would you balance precision against effort?
- **Q9.15.2:** How would you connect estimation to forecasting?

**Q9.16 [L] (Scenario)** You are leading forecasting for a product with major uncertainty.

Follow-up questions:

- **Q9.16.1:** How would you use historical flow data?
- **Q9.16.2:** How would you communicate confidence?

**Q9.17 [A] (Scenario)** You are governing estimation and forecasting across an enterprise.

Follow-up questions:

- **Q9.17.1:** What standards would you set?
- **Q9.17.2:** How would you handle teams that resist?

---

## 10. Prioritization & Value

**Q10.1 [S]** What is customer value, and what is business value?

**Q10.2 [S]** What is risk reduction, and how does it affect priority?

**Q10.3 [S]** What is cost of delay, and how would you calculate it?

**Q10.4 [S]** What are dependencies, and how do they affect priority?

**Q10.5 [S]** What are regulatory and operational obligations, and how do they influence priority?

**Q10.6 [S]** What is technical debt, and how would you prioritize it?

**Q10.7 [S] (Scenario)** A stakeholder fixes the deadline, scope, and team size while requirements remain uncertain.

Follow-up questions:

- **Q10.7.1:** How would you expose and manage the trade-offs?
- **Q10.7.2:** What would you recommend?

**Q10.8 [L] (Scenario)** You are designing a prioritization framework for a product.

Follow-up questions:

- **Q10.8.1:** What dimensions would you use?
- **Q10.8.2:** How would you avoid the framework becoming a scoring ritual?

**Q10.9 [A] (Scenario)** You are governing prioritization across an enterprise.

Follow-up questions:

- **Q10.9.1:** What governance would you put in place?
- **Q10.9.2:** How would you handle competing priorities across teams?

---

## 11. Quality & Built-in Quality

**Q11.1 [J]** What is a Definition of Done, and why is it important?

**Q11.2 [J]** What is automated testing, and what is code review?

**Q11.3 [M]** What is continuous integration, and how does it work?

**Q11.4 [M]** What is defect tracking, and how would you manage it?

**Q11.5 [S]** What is shared quality ownership, and why is it important?

**Q11.6 [S] (Scenario)** Features are declared done before integration and security testing.

Follow-up questions:

- **Q11.6.1:** How should the Definition of Done change?
- **Q11.6.2:** What would you do to enforce it?

**Q11.7 [S] (Scenario)** A quality gate finds defects days after developers merge code.

Follow-up questions:

- **Q11.7.1:** How would you move feedback closer to the change?
- **Q11.7.2:** What would you change in the pipeline?

**Q11.8 [S] (Scenario)** The test suite takes three hours and frequently fails nondeterministically.

Follow-up questions:

- **Q11.8.1:** How would you restore fast, trustworthy feedback?
- **Q11.8.2:** What would you change first?

**Q11.9 [S]** What is a test strategy by risk, and how would you design it?

**Q11.10 [S]** What are test automation boundaries, and how would you define them?

**Q11.11 [S]** What is exploratory testing, and when would you use it?

**Q11.12 [S]** What are contract tests, integration tests, and flaky-test management?

**Q11.13 [S]** What is static analysis, and what are quality gates?

**Q11.14 [L] (Scenario)** You are designing a quality process for a team.

Follow-up questions:

- **Q11.14.1:** How would you balance automation and manual testing?
- **Q11.14.2:** How would you measure effectiveness?

**Q11.15 [L] (Scenario)** You are designing built-in quality for a platform.

Follow-up questions:

- **Q11.15.1:** How would you prevent quality from becoming a gatekeeping function?
- **Q11.15.2:** How would you make quality visible?

**Q11.16 [A] (Scenario)** You are governing quality across an enterprise.

Follow-up questions:

- **Q11.16.1:** What governance would you put in place?
- **Q11.16.2:** How would you handle regulated workloads?

---

## 12. Agile Engineering Practices

**Q12.1 [S]** What is continuous integration, and how does it work?

**Q12.2 [S]** What is trunk-based development, and how does it work?

**Q12.3 [S]** Why are small changes important, and what are automated tests, code review, and pairing?

**Q12.4 [S]** What is refactoring, and when would you refactor?

**Q12.5 [S]** What are feature flags, and how do they support continuous delivery?

**Q12.6 [S]** What is collective code ownership, and why is it important?

**Q12.7 [S] (Scenario)** A team has no automated tests and releases monthly.

Follow-up questions:

- **Q12.7.1:** How would you introduce engineering practices?
- **Q12.7.2:** What would you prioritize first?

**Q12.8 [L] (Scenario)** You are designing engineering practices for a team that is scaling.

Follow-up questions:

- **Q12.8.1:** What would you standardize?
- **Q12.8.2:** How would you keep the practices from becoming bureaucratic?

**Q12.9 [A] (Scenario)** You are governing engineering practices across an enterprise.

Follow-up questions:

- **Q12.9.1:** What governance would you put in place?
- **Q12.9.2:** How would you handle teams that resist?

---

## 13. Release, Deployment & Continuous Delivery

**Q13.1 [S]** What is release planning, and how would you do it?

**Q13.2 [S]** What is deployment, what is release, and how do they differ?

**Q13.3 [S]** What is incremental rollout, and how does it work?

**Q13.4 [S]** What is rollback, what is roll-forward, and when would you use each?

**Q13.5 [S]** What are release notes, and what is operational readiness?

**Q13.6 [S] (Scenario)** The team deploys monthly because each release contains dozens of risky changes.

Follow-up questions:

- **Q13.6.1:** How would you reduce batch size safely?
- **Q13.6.2:** What would you change?

**Q13.7 [S] (Scenario)** A database change breaks the previous application version during a rolling deployment.

Follow-up questions:

- **Q13.7.1:** How would lifecycle and release practices prevent this?
- **Q13.7.2:** What would you change?

**Q13.8 [S] (Scenario)** Feature flags allow continuous delivery, but hundreds of stale flags now complicate the code.

Follow-up questions:

- **Q13.8.1:** What ownership and removal policy would you introduce?
- **Q13.8.2:** What would you change?

**Q13.9 [S]** What is "build once, promote consistently," and why is it important?

**Q13.10 [S]** What are automated quality checks, environment consistency, database-change compatibility, progressive delivery, canary, and blue-green?

**Q13.11 [S]** What are automated rollback criteria, and how would you define them?

**Q13.12 [S] (Scenario)** An urgent fix bypasses tests and causes a larger outage.

Follow-up questions:

- **Q13.12.1:** What expedited path would preserve both speed and control?
- **Q13.12.2:** What would you change?

**Q13.13 [L] (Scenario)** You are designing a release process for a platform.

Follow-up questions:

- **Q13.13.1:** How would you decouple deployment from release?
- **Q13.13.2:** How would you handle schema and contract changes?

**Q13.14 [L] (Scenario)** You are designing continuous delivery for a platform.

Follow-up questions:

- **Q13.14.1:** How would you handle quality checks and progressive delivery?
- **Q13.14.2:** How would you handle rollback and roll-forward?

**Q13.15 [A] (Scenario)** You are governing releases across an enterprise.

Follow-up questions:

- **Q13.15.1:** What governance would you put in place?
- **Q13.15.2:** How would you handle regulated workloads?

---

## 14. Feedback Loops & Operational Lifecycle

**Q14.1 [S]** What is a Sprint Review, and how does it provide feedback?

**Q14.2 [S]** What is product analytics, and how would you use it?

**Q14.3 [S]** What is customer feedback, and how would you collect it?

**Q14.4 [S]** What is production telemetry, and how would you use it?

**Q14.5 [S]** What is incident feedback, and what is support feedback?

**Q14.6 [S] (Scenario)** A release succeeds technically but causes elevated errors for a small customer segment.

Follow-up questions:

- **Q14.6.1:** Which rollout and observability practices would detect and limit it?
- **Q14.6.2:** What would you change?

**Q14.7 [S]** What is a service-level objective, and what is an error budget?

**Q14.8 [S]** What are observability requirements, and how would you capture them?

**Q14.9 [S]** What is a production readiness review, and how would you conduct it?

**Q14.10 [S]** What is a blameless post-incident review, and why is it important?

**Q14.11 [S] (Scenario)** The same incident recurs because post-incident actions never enter delivery planning.

Follow-up questions:

- **Q14.11.1:** How would you close the feedback loop?
- **Q14.11.2:** What would you change in the delivery process?

**Q14.12 [S] (Scenario)** Teams meet delivery targets by deferring reliability work until outages occur.

Follow-up questions:

- **Q14.12.1:** How would SLOs and error budgets affect prioritization?
- **Q14.12.2:** What would you change?

**Q14.13 [L] (Scenario)** You are designing feedback loops for a platform.

Follow-up questions:

- **Q14.13.1:** How would you integrate product, customer, and operational feedback?
- **Q14.13.2:** How would you keep the loops from overwhelming the team?

**Q14.14 [L] (Scenario)** You are designing the operational lifecycle for a platform.

Follow-up questions:

- **Q14.14.1:** How would you handle SLOs, incident response, and learning?
- **Q14.14.2:** How would you feed learning back into the backlog?

**Q14.15 [A] (Scenario)** You are governing feedback and operations across an enterprise.

Follow-up questions:

- **Q14.15.1:** What governance would you put in place?
- **Q14.15.2:** How would you measure effectiveness?

---

## 15. Risk, Technical Debt & Evolutionary Design

**Q15.1 [S]** What is early risk identification, and how would you do it?

**Q15.2 [S]** What is risk-based prioritization, and how does it work?

**Q15.3 [S]** What is a technical spike, and when would you use one?

**Q15.4 [S]** What is dependency management, and how would you handle it?

**Q15.5 [S]** What are security requirements, and what are privacy requirements?

**Q15.6 [S]** What is operational readiness, and how would you assess it?

**Q15.7 [S] (Scenario)** Security reviews happen immediately before release and regularly discover architectural flaws.

Follow-up questions:

- **Q15.7.1:** How would you integrate security throughout the SDLC?
- **Q15.7.2:** What would you change about the review timing?

**Q15.8 [S]** What is intentional technical debt, and what is accidental technical debt?

**Q15.9 [S]** How do you make technical debt visible, and what metrics would you use?

**Q15.10 [S]** What is incremental remediation, and how would you implement it?

**Q15.11 [S] (Scenario)** A mature product has growing technical debt and slowing delivery.

Follow-up questions:

- **Q15.11.1:** How would you build an evidence-based investment strategy?
- **Q15.11.2:** What would you recommend?

**Q15.12 [S]** What is just-enough architecture, and how would you apply it?

**Q15.13 [S]** What is an Architecture Decision Record, and how would you use one?

**Q15.14 [S]** What are quality attributes, and how do they affect design?

**Q15.15 [S]** What is an architectural runway, and how does it work?

**Q15.16 [S]** What is incremental modernization, and how would you implement it?

**Q15.17 [S]** What is a reversible decision, and what is an irreversible decision?

**Q15.18 [S]** What is an architecture fitness function, and how does it work?

**Q15.19 [L] (Scenario)** You are designing risk management for a program.

Follow-up questions:

- **Q15.19.1:** How would you identify and prioritize risk?
- **Q15.19.2:** How would you track mitigation?

**Q15.20 [L] (Scenario)** You are managing technical debt across a product.

Follow-up questions:

- **Q15.20.1:** How would you balance feature and maintenance work?
- **Q15.20.2:** How would you measure progress?

**Q15.21 [L] (Scenario)** You are designing evolutionary architecture for a long-lived product.

Follow-up questions:

- **Q15.21.1:** How would you balance just-enough architecture with an architectural runway?
- **Q15.21.2:** How would you use ADRs and fitness functions?

**Q15.22 [A] (Scenario)** You are governing risk, technical debt, and architecture across an enterprise.

Follow-up questions:

- **Q15.22.1:** What governance would you put in place?
- **Q15.22.2:** How would you handle regulated workloads?

---

## 16. Flow Optimization & Delivery Metrics

**Q16.1 [S]** What is value-stream mapping, and how would you do it?

**Q16.2 [S]** What is queue time, and what is active time?

**Q16.3 [S]** What is batch-size reduction, and why is it important?

**Q16.4 [S]** What is bottleneck analysis, and how would you do it?

**Q16.5 [S]** What is WIP aging, and how would you measure it?

**Q16.6 [S]** What are dependency queues, and how would you reduce them?

**Q16.7 [S]** What is flow efficiency, and how would you measure it?

**Q16.8 [S] (Scenario)** A team has many handoffs and long lead times.

Follow-up questions:

- **Q16.8.1:** How would you optimize flow?
- **Q16.8.2:** What would you change first?

**Q16.9 [S] (Scenario)** An organization has high local efficiency but slow end-to-end delivery.

Follow-up questions:

- **Q16.9.1:** How would you diagnose the problem?
- **Q16.9.2:** What would you change?

**Q16.10 [S]** What is lead time for changes, deployment frequency, change failure rate, and failed deployment recovery time?

**Q16.11 [S]** What is reliability, and how would you measure it?

**Q16.12 [S]** What is cycle time, and what is throughput?

**Q16.13 [S]** What are escaped-defect trends, and how would you track them?

**Q16.14 [S]** What are outcome and adoption metrics, and how would you use them?

**Q16.15 [S]** What is metric gaming, and how would you avoid it?

**Q16.16 [S] (Scenario)** Management compares individual developers by story points.

Follow-up questions:

- **Q16.16.1:** What behavioral and measurement problems would this create?
- **Q16.16.2:** How would you push back?

**Q16.17 [S] (Scenario)** Executives ask for one metric to measure developer productivity.

Follow-up questions:

- **Q16.17.1:** How would you reframe the decision?
- **Q16.17.2:** What balanced measurement approach would you propose?

**Q16.18 [L] (Scenario)** You are leading flow optimization for a program.

Follow-up questions:

- **Q16.18.1:** How would you use value-stream mapping and bottleneck analysis?
- **Q16.18.2:** How would you measure improvement?

**Q16.19 [L] (Scenario)** You are designing delivery metrics for a platform.

Follow-up questions:

- **Q16.19.1:** What metrics would you use, and how would you avoid gaming?
- **Q16.19.2:** How would you connect metrics to outcomes?

**Q16.20 [L] (Scenario)** You are designing a delivery system for a product.

Follow-up questions:

- **Q16.20.1:** How would you optimize end-to-end value flow?
- **Q16.20.2:** How would you balance demand and capacity?

**Q16.21 [A] (Scenario)** You are governing flow and metrics across an enterprise.

Follow-up questions:

- **Q16.21.1:** What governance would you put in place?
- **Q16.21.2:** How would you handle teams that resist?

---

## 17. Secure SDLC & Compliance

**Q17.1 [S]** What is threat modeling, and how would you do it?

**Q17.2 [S]** What are security requirements, and how would you capture them?

**Q17.3 [S]** What is secure design, and what is secure coding?

**Q17.4 [S]** What is dependency scanning, and what is secret scanning?

**Q17.5 [S]** What is software composition analysis, and how does it work?

**Q17.6 [S]** What is security testing, and how would you do it?

**Q17.7 [S]** What is vulnerability triage, and what is remediation?

**Q17.8 [S]** What is release provenance, and what is audit evidence?

**Q17.9 [S] (Scenario)** A regulated team claims Agile cannot provide traceability or approvals.

Follow-up questions:

- **Q17.9.1:** How would you design continuous, auditable controls?
- **Q17.9.2:** What would you recommend?

**Q17.10 [S] (Scenario)** A critical dependency vulnerability is discovered in production.

Follow-up questions:

- **Q17.10.1:** How should triage, remediation, verification, and release decisions work?
- **Q17.10.2:** What would you do?

**Q17.11 [S]** What are automated controls, traceability from requirement to release, and segregation of duties?

**Q17.12 [S]** What are risk-based approvals, evidence generated by pipelines, and lightweight architecture governance?

**Q17.13 [S] (Scenario)** An external audit requires evidence assembled manually from several systems.

Follow-up questions:

- **Q17.13.1:** How would pipeline-generated evidence change the process?
- **Q17.13.2:** What would you change?

**Q17.14 [S]** What is risk classification, and how would you classify?

**Q17.15 [S]** What is independent approval, and when is it necessary?

**Q17.16 [S]** What is continuous compliance, and how does it work?

**Q17.17 [L] (Scenario)** You are designing a secure SDLC for a platform.

Follow-up questions:

- **Q17.17.1:** How would you integrate security throughout the lifecycle?
- **Q17.17.2:** How would you handle compliance and audit?

**Q17.18 [L] (Scenario)** You are designing an enterprise secure SDLC.

Follow-up questions:

- **Q17.18.1:** How would you handle threat modeling and supply-chain security?
- **Q17.18.2:** How would you handle vulnerability management and policy as code?

**Q17.19 [L] (Scenario)** You are designing regulated delivery.

Follow-up questions:

- **Q17.19.1:** How would you handle evidence, approvals, and traceability?
- **Q17.19.2:** How would you keep delivery efficient?

**Q17.20 [A] (Scenario)** You are governing secure SDLC and compliance across an enterprise.

Follow-up questions:

- **Q17.20.1:** What governance would you put in place?
- **Q17.20.2:** How would you vary controls by risk?

---

## 18. Team Collaboration & Team Topology

**Q18.1 [S]** What is a cross-functional team, and why is it important?

**Q18.2 [S]** What is shared ownership, and how does it work?

**Q18.3 [S]** What are working agreements, and how would you establish them?

**Q18.4 [S]** What is psychological safety, and why does it matter?

**Q18.5 [S]** What is conflict, and what is decision making in teams?

**Q18.6 [S]** What is remote collaboration, and what is distributed collaboration?

**Q18.7 [S] (Scenario)** A distributed team loses decisions across meetings and chat.

Follow-up questions:

- **Q18.7.1:** Which asynchronous practices and artifacts would you establish?
- **Q18.7.2:** What would you change?

**Q18.8 [S]** What is cognitive load, and how does it affect boundaries?

**Q18.9 [S]** What is a stream-aligned team, and how does it work?

**Q18.10 [S]** What is platform enablement, and how does it work?

**Q18.11 [S]** What is complicated-subsystem ownership, and when would you use it?

**Q18.12 [S]** What is temporary enabling support, and when would you use it?

**Q18.13 [S]** What is Conway's Law, and how does it apply?

**Q18.14 [S] (Scenario)** A reorganization is planned around technical specialties.

Follow-up questions:

- **Q18.14.1:** How would value streams, cognitive load, and Conway's Law inform the design?
- **Q18.14.2:** What would you recommend?

**Q18.15 [L] (Scenario)** You are designing team collaboration practices for a distributed organization.

Follow-up questions:

- **Q18.15.1:** How would you handle working agreements and psychological safety?
- **Q18.15.2:** How would you measure effectiveness?

**Q18.16 [L] (Scenario)** You are designing team topology for an organization.

Follow-up questions:

- **Q18.16.1:** How would you structure stream-aligned, platform, and enabling teams?
- **Q18.16.2:** How would you sequence adoption?

**Q18.17 [A] (Scenario)** You are governing collaboration and team topology across an enterprise.

Follow-up questions:

- **Q18.17.1:** What governance would you put in place?
- **Q18.17.2:** How would you handle acquired teams?

---

## 19. Product Operating Model & Portfolio

**Q19.1 [S]** What is continuous discovery, and how does it work?

**Q19.2 [S]** What is hypothesis-driven development, and how does it work?

**Q19.3 [S]** What are prototypes, and what are experiments?

**Q19.4 [S]** What is a Minimum Viable Product, and how does it work?

**Q19.5 [S]** What is outcome versus output, and how do they differ?

**Q19.6 [S]** What is discovery and delivery coordination, and how would you implement it?

**Q19.7 [S] (Scenario)** A startup uses extensive upfront architecture for unvalidated features.

Follow-up questions:

- **Q19.7.1:** How would you balance architectural risk with rapid learning?
- **Q19.7.2:** What would you recommend?

**Q19.8 [S]** What is a persistent product team, and why is it important?

**Q19.9 [S]** What are product outcomes, and what are measurable goals?

**Q19.10 [S]** What is discovery, delivery, and operations ownership?

**Q19.11 [S]** What is funding products versus funding projects?

**Q19.12 [S]** What are stakeholder decision rights, and how would you define them?

**Q19.13 [S] (Scenario)** A company funds temporary projects instead of persistent teams.

Follow-up questions:

- **Q19.13.1:** What problems does this create?
- **Q19.13.2:** What would you recommend?

**Q19.14 [S]** What is strategy-to-product-goal alignment, and how would you connect them?

**Q19.15 [S]** What is an outcome-based roadmap, and how does it differ from a feature roadmap?

**Q19.16 [S]** What is capacity allocation, and how would you decide?

**Q19.17 [S]** What are investment horizons, and how do they work?

**Q19.18 [S]** What is a portfolio WIP limit, and why is it important?

**Q19.19 [S]** What is dependency and risk visibility, and how would you achieve it?

**Q19.20 [S]** What is stopping low-value work, and how would you implement it?

**Q19.21 [S] (Scenario)** Product teams start many initiatives because every request is called high priority.

Follow-up questions:

- **Q19.21.1:** How would portfolio WIP limits and explicit goals help?
- **Q19.21.2:** What would you change?

**Q19.22 [L] (Scenario)** You are designing a product operating model for a business unit.

Follow-up questions:

- **Q19.22.1:** How would you structure teams, funding, and decision rights?
- **Q19.22.2:** How would you sequence adoption?

**Q19.23 [L] (Scenario)** You are designing portfolio planning for a portfolio of products.

Follow-up questions:

- **Q19.23.1:** How would you connect strategy to outcomes and capacity?
- **Q19.23.2:** How would you handle cross-product dependencies?

**Q19.24 [A] (Scenario)** You are governing product operating models across an enterprise.

Follow-up questions:

- **Q19.24.1:** What governance would you put in place?
- **Q19.24.2:** How would you handle teams that resist?

---

## 20. Scaling Delivery & Managing Dependencies

**Q20.1 [S]** What is cross-team dependency visualization, and how would you do it?

**Q20.2 [S]** What is contract-first coordination, and how does it work?

**Q20.3 [S]** What are consumer-driven contract tests, and how do they work?

**Q20.4 [S]** What is an integration cadence, and how would you set one?

**Q20.5 [S]** What is team API ownership, and how does it work?

**Q20.6 [S]** How do you reduce structural dependencies, and what strategies exist?

**Q20.7 [S] (Scenario)** Five teams must coordinate every release because of tightly coupled architecture.

Follow-up questions:

- **Q20.7.1:** Would process scaling solve the underlying problem?
- **Q20.7.2:** What would you recommend?

**Q20.8 [S]** What is a product-aligned team, and why is it important?

**Q20.9 [S]** What are shared goals, and what is a planning cadence?

**Q20.10 [S]** What is a team-of-teams, and how does coordination work?

**Q20.11 [S]** What is a community of practice, and how does it work?

**Q20.12 [S]** What is a platform team, and what does it optimize?

**Q20.13 [S]** How do you avoid framework-driven process overhead, and what factors matter?

**Q20.14 [S] (Scenario)** A high-performing team is forced to adopt a heavyweight enterprise framework.

Follow-up questions:

- **Q20.14.1:** How would you determine which coordination practices are actually needed?
- **Q20.14.2:** What would you recommend?

**Q20.15 [S] (Scenario)** A shared platform team has become a ticket queue and delivery bottleneck.

Follow-up questions:

- **Q20.15.1:** How would a platform-as-product model change its relationship with teams?
- **Q20.15.2:** What would you change?

**Q20.16 [L] (Scenario)** You are scaling delivery across many teams.

Follow-up questions:

- **Q20.16.1:** How would you balance coordination against autonomy?
- **Q20.16.2:** How would you measure effectiveness?

**Q20.17 [L] (Scenario)** You are managing dependencies across a portfolio.

Follow-up questions:

- **Q20.17.1:** How would you make dependencies visible and reduce them?
- **Q20.17.2:** How would you handle dependencies that cannot be removed?

**Q20.18 [A] (Scenario)** You are governing scaled delivery and dependencies across an enterprise.

Follow-up questions:

- **Q20.18.1:** What governance would you put in place?
- **Q20.18.2:** How would you handle teams that resist?

---

## 21. Organizational Impediments & Transformation

**Q21.1 [S]** What is an approval queue, and how would you reduce it?

**Q21.2 [S]** What is siloed development and operations, and how would you address it?

**Q21.3 [S]** What is a shared specialist bottleneck, and how would you resolve it?

**Q21.4 [S]** What are excessive handoffs, and how would you reduce them?

**Q21.5 [S]** What is project overload, and how would you address it?

**Q21.6 [S]** What are misaligned incentives, and how would you align them?

**Q21.7 [S]** What is dependency-heavy architecture, and how would you reduce it?

**Q21.8 [S] (Scenario)** Developers, testers, security, and operations work in separate queues.

Follow-up questions:

- **Q21.8.1:** How would you reduce handoffs without ignoring specialist expertise?
- **Q21.8.2:** What would you change?

**Q21.9 [S]** How do you diagnose before prescribing improvement?

**Q21.10 [S]** What is leadership behavior, and what are incentives?

**Q21.11 [S]** What is a pilot, and what is inspect-and-adapt?

**Q21.12 [S]** What is capability building, and how would you implement it?

**Q21.13 [S]** What are context-specific practices, and why are they important?

**Q21.14 [S]** What is resistance as system feedback, and how would you interpret it?

**Q21.15 [S]** What is cargo-cult Agile, and how would you avoid it?

**Q21.16 [S] (Scenario)** A major Agile transformation improved ceremony compliance but not lead time, quality, or customer outcomes.

Follow-up questions:

- **Q21.16.1:** How would you diagnose and reset it?
- **Q21.16.2:** What would you change?

**Q21.17 [S] (Scenario)** Leadership wants an Agile transformation but continues rewarding utilization and individual output.

Follow-up questions:

- **Q21.17.1:** What must change beyond team ceremonies?
- **Q21.17.2:** What would you recommend?

**Q21.18 [S]** What is current-state diagnosis, target outcomes, and incremental operating-model change?

**Q21.19 [S]** What is technical modernization, and what is organizational modernization?

**Q21.20 [S]** What is adoption measurement, and what is outcome measurement?

**Q21.21 [S]** What is retiring ineffective process, and how would you do it?

**Q21.22 [L] (Scenario)** You are leading an Agile transformation across a business unit.

Follow-up questions:

- **Q21.22.1:** How would you diagnose the current state?
- **Q21.22.2:** How would you sequence the change?

**Q21.23 [L] (Scenario)** You are planning a transformation for a large enterprise.

Follow-up questions:

- **Q21.23.1:** How would you set target outcomes?
- **Q21.23.2:** How would you measure progress?

**Q21.24 [A] (Scenario)** You are governing transformation across an enterprise.

Follow-up questions:

- **Q21.24.1:** What governance would you put in place?
- **Q21.24.2:** How would you handle teams that resist?

**Q21.25 [A] (Scenario)** You are addressing organizational impediments across an enterprise.

Follow-up questions:

- **Q21.25.1:** How would you sequence changes?
- **Q21.25.2:** How would you measure effectiveness?

---

## 22. Governance, Metrics & Incentives

**Q22.1 [S]** What are automated controls, and how would you implement them?

**Q22.2 [S]** What is traceability from requirement to release, and how would you achieve it?

**Q22.3 [S]** What is segregation of duties, and when is it required?

**Q22.4 [S]** What are risk-based approvals, and how would you design them?

**Q22.5 [S]** What is evidence generated by pipelines, and how would you collect it?

**Q22.6 [S]** What is lightweight architecture governance, and how would you implement it?

**Q22.7 [S] (Scenario)** An external audit requires evidence assembled manually from several systems.

Follow-up questions:

- **Q22.7.1:** How would pipeline-generated evidence change the process?
- **Q22.7.2:** What would you change?

**Q22.8 [S]** What are team metrics, and what are system metrics?

**Q22.9 [S]** What is outcome over utilization, and why does it matter?

**Q22.10 [S]** What are metrics as signals, and what are metrics as targets?

**Q22.11 [S]** What is Goodhart's Law, and how does it apply?

**Q22.12 [S]** How do you avoid individual velocity and output rankings?

**Q22.13 [S]** What are qualitative and quantitative evidence, and how do they complement each other?

**Q22.14 [S] (Scenario)** Executives ask for one metric to measure developer productivity.

Follow-up questions:

- **Q22.14.1:** How would you reframe the decision?
- **Q22.14.2:** What balanced measurement approach would you propose?

**Q22.15 [L] (Scenario)** You are designing governance for a platform.

Follow-up questions:

- **Q22.15.1:** How would you use automated controls, traceability, and evidence?
- **Q22.15.2:** How would you keep governance lightweight?

**Q22.16 [L] (Scenario)** You are designing metrics and incentives for an organization.

Follow-up questions:

- **Q22.16.1:** How would you balance outcome and system metrics?
- **Q22.16.2:** How would you avoid metric gaming?

**Q22.17 [A] (Scenario)** You are governing governance and metrics across an enterprise.

Follow-up questions:

- **Q22.17.1:** What governance would you put in place?
- **Q22.17.2:** How would you handle teams that resist?

---

## 23. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q23.1 [S] (Scenario)** A stakeholder fixes the deadline, scope, and team size while requirements remain uncertain.

*Short alternative (optional):* "Tell me how you've handled a fixed deadline with unclear scope."

Follow-up questions:

- **Q23.1.1:** How would you expose and manage the trade-offs?
- **Q23.1.2:** What would you recommend?
- **Q23.1.3:** How would you measure whether the recommendation was right?

**Q23.2 [S] (Scenario)** A Product Owner changes priorities halfway through every Sprint.

Follow-up questions:

- **Q23.2.1:** What would you preserve, renegotiate, or change about the planning model?
- **Q23.2.2:** How would you protect the Sprint Goal while remaining responsive?
- **Q23.2.3:** What would you recommend?

**Q23.3 [S] (Scenario)** A feature is estimated as several months of work.

Follow-up questions:

- **Q23.3.1:** How would you split it into valuable, testable increments?
- **Q23.3.2:** What would you do?
- **Q23.3.3:** How would you measure progress?

**Q23.4 [S] (Scenario)** Teams spend weeks refining stories that are later discarded.

Follow-up questions:

- **Q23.4.1:** How would you improve discovery and backlog refinement?
- **Q23.4.2:** What would you change?
- **Q23.4.3:** How would you measure improvement?

**Q23.5 [S] (Scenario)** Acceptance criteria describe only the happy path, and production defects appear around edge cases.

Follow-up questions:

- **Q23.5.1:** How would you improve requirement conversations?
- **Q23.5.2:** What would you change?
- **Q23.5.3:** How would you prevent recurrence?

**Q23.6 [S] (Scenario)** A mandatory regulatory requirement has little visible customer value.

Follow-up questions:

- **Q23.6.1:** How should it be prioritized and represented?
- **Q23.6.2:** How would you communicate the trade-off?
- **Q23.6.3:** How would you measure success?

**Q23.7 [S] (Scenario)** A team cannot estimate unfamiliar integration work.

Follow-up questions:

- **Q23.7.1:** When would you use a spike, prototype, range, or dependency investigation?
- **Q23.7.2:** What would you recommend?
- **Q23.7.3:** How would you keep the estimate from becoming false precision?

**Q23.8 [S] (Scenario)** Executives demand a precise annual feature roadmap despite major uncertainty.

Follow-up questions:

- **Q23.8.1:** How would you provide useful forecasts without false certainty?
- **Q23.8.2:** What would you recommend?
- **Q23.8.3:** How would you handle pushback?

**Q23.9 [S] (Scenario)** A team completes many tasks but rarely finishes user stories within a Sprint.

Follow-up questions:

- **Q23.9.1:** Which flow and slicing problems would you inspect?
- **Q23.9.2:** What would you change?
- **Q23.9.3:** How would you prevent recurrence?

**Q23.10 [S] (Scenario)** Velocity rises every quarter, but releases do not become faster.

Follow-up questions:

- **Q23.10.1:** What might be happening?
- **Q23.10.2:** Which metrics would you use instead?
- **Q23.10.3:** What would you recommend?

**Q23.11 [S] (Scenario)** Management compares individual developers by story points.

Follow-up questions:

- **Q23.11.1:** What behavioral and measurement problems would this create?
- **Q23.11.2:** How would you push back?
- **Q23.11.3:** What would you propose instead?

**Q23.12 [S] (Scenario)** Twenty items are in progress and code review is the bottleneck.

Follow-up questions:

- **Q23.12.1:** How would WIP limits and swarming change the workflow?
- **Q23.12.2:** What would you change?
- **Q23.12.3:** How would you measure improvement?

**Q23.13 [S] (Scenario)** A team repeatedly carries half its Sprint Backlog into the next Sprint.

Follow-up questions:

- **Q23.13.1:** How would you diagnose planning, interruption, slicing, and quality issues?
- **Q23.13.2:** What would you change?
- **Q23.13.3:** How would you prevent recurrence?

**Q23.14 [S] (Scenario)** Production support work makes Sprint commitments unreliable.

Follow-up questions:

- **Q23.14.1:** Would you reserve capacity, use classes of service, or adopt continuous flow?
- **Q23.14.2:** What would you recommend?
- **Q23.14.3:** How would you measure effectiveness?

**Q23.15 [S] (Scenario)** Daily Scrum has become a manager status report.

Follow-up questions:

- **Q23.15.1:** How would you restore its purpose?
- **Q23.15.2:** What would you change?
- **Q23.15.3:** How would you keep it from regressing?

**Q23.16 [S] (Scenario)** Retrospectives generate many actions, but none are completed.

Follow-up questions:

- **Q23.16.1:** How would you make improvement work visible?
- **Q23.16.2:** How would you keep it from being deprioritized?
- **Q23.16.3:** How would you measure improvement?

**Q23.17 [S] (Scenario)** A distributed team loses decisions across meetings and chat.

Follow-up questions:

- **Q23.17.1:** Which asynchronous practices and artifacts would you establish?
- **Q23.17.2:** What would you change?
- **Q23.17.3:** How would you measure effectiveness?

**Q23.18 [S] (Scenario)** The test suite takes three hours and frequently fails nondeterministically.

Follow-up questions:

- **Q23.18.1:** How would you restore fast, trustworthy feedback?
- **Q23.18.2:** What would you change?
- **Q23.18.3:** How would you prevent recurrence?

**Q23.19 [S] (Scenario)** The team deploys monthly because each release contains dozens of risky changes.

Follow-up questions:

- **Q23.19.1:** How would you reduce batch size safely?
- **Q23.19.2:** What would you change?
- **Q23.19.3:** How would you measure improvement?

**Q23.20 [S] (Scenario)** A database change breaks the previous application version during a rolling deployment.

Follow-up questions:

- **Q23.20.1:** How would lifecycle and release practices prevent this?
- **Q23.20.2:** What would you change?
- **Q23.20.3:** How would you prevent recurrence?

**Q23.21 [S] (Scenario)** Feature flags allow continuous delivery, but hundreds of stale flags now complicate the code.

Follow-up questions:

- **Q23.21.1:** What ownership and removal policy would you introduce?
- **Q23.21.2:** What would you change?
- **Q23.21.3:** How would you prevent recurrence?

**Q23.22 [S] (Scenario)** Security reviews happen immediately before release and regularly discover architectural flaws.

Follow-up questions:

- **Q23.22.1:** How would you integrate security throughout the SDLC?
- **Q23.22.2:** What would you change?
- **Q23.22.3:** How would you measure effectiveness?

**Q23.23 [S] (Scenario)** The same incident recurs because post-incident actions never enter delivery planning.

Follow-up questions:

- **Q23.23.1:** How would you close the feedback loop?
- **Q23.23.2:** What would you change?
- **Q23.23.3:** How would you prevent recurrence?

**Q23.24 [S] (Scenario)** Teams meet delivery targets by deferring reliability work until outages occur.

Follow-up questions:

- **Q23.24.1:** How would SLOs and error budgets affect prioritization?
- **Q23.24.2:** What would you change?
- **Q23.24.3:** How would you measure effectiveness?

**Q23.25 [S] (Scenario)** A mature product has growing technical debt and slowing delivery.

Follow-up questions:

- **Q23.25.1:** How would you build an evidence-based investment strategy?
- **Q23.25.2:** What would you recommend?
- **Q23.25.3:** How would you measure progress?

**Q23.26 [S] (Scenario)** A regulated team claims Agile cannot provide traceability or approvals.

Follow-up questions:

- **Q23.26.1:** How would you design continuous, auditable controls?
- **Q23.26.2:** What would you recommend?
- **Q23.26.3:** How would you handle audit evidence generation?

**Q23.27 [S] (Scenario)** A critical dependency vulnerability is discovered in production.

Follow-up questions:

- **Q23.27.1:** How should triage, remediation, verification, and release decisions work?
- **Q23.27.2:** What would you do?
- **Q23.27.3:** How would you prevent recurrence?

**Q23.28 [S] (Scenario)** A release succeeds technically but causes elevated errors for a small customer segment.

Follow-up questions:

- **Q23.28.1:** Which rollout and observability practices would detect and limit it?
- **Q23.28.2:** What would you change?
- **Q23.28.3:** How would you prevent recurrence?

**Q23.29 [S] (Scenario)** An organization performs every Scrum ceremony but still has six-month release cycles.

Follow-up questions:

- **Q23.29.1:** Which system constraints would you investigate first?
- **Q23.29.2:** What would you change?
- **Q23.29.3:** How would you measure improvement?

**Q23.30 [S] (Scenario)** Developers, testers, security, and operations work in separate queues.

Follow-up questions:

- **Q23.30.1:** How would you reduce handoffs without ignoring specialist expertise?
- **Q23.30.2:** What would you change?
- **Q23.30.3:** How would you measure improvement?

**Q23.31 [S] (Scenario)** Five teams must coordinate every release because of tightly coupled architecture.

Follow-up questions:

- **Q23.31.1:** Would process scaling solve the underlying problem?
- **Q23.31.2:** What would you recommend?
- **Q23.31.3:** How would you measure progress?

**Q23.32 [S] (Scenario)** A shared platform team has become a ticket queue and delivery bottleneck.

Follow-up questions:

- **Q23.32.1:** How would a platform-as-product model change its relationship with teams?
- **Q23.32.2:** What would you change?
- **Q23.32.3:** How would you measure effectiveness?

**Q23.33 [S] (Scenario)** Product teams start many initiatives because every request is called high priority.

Follow-up questions:

- **Q23.33.1:** How would portfolio WIP limits and explicit goals help?
- **Q23.33.2:** What would you change?
- **Q23.33.3:** How would you measure improvement?

**Q23.34 [S] (Scenario)** A high-performing team is forced to adopt a heavyweight enterprise framework.

Follow-up questions:

- **Q23.34.1:** How would you determine which coordination practices are actually needed?
- **Q23.34.2:** What would you recommend?
- **Q23.34.3:** How would you handle pushback?

**Q23.35 [L] (Scenario)** A stable, well-understood migration has a fixed legal deadline.

Follow-up questions:

- **Q23.35.1:** Would a predictive, iterative, or hybrid lifecycle fit best?
- **Q23.35.2:** What would you recommend?
- **Q23.35.3:** How would you sequence the work?

**Q23.36 [L] (Scenario)** A startup uses extensive upfront architecture for unvalidated features.

Follow-up questions:

- **Q23.36.1:** How would you balance architectural risk with rapid learning?
- **Q23.36.2:** What would you recommend?
- **Q23.36.3:** How would you measure whether the balance is working?

**Q23.37 [L] (Scenario)** An enterprise wants one SDLC for low-risk internal tools and safety-critical systems.

Follow-up questions:

- **Q23.37.1:** How would you vary controls while preserving standards?
- **Q23.37.2:** What would you recommend?
- **Q23.37.3:** How would you handle teams that resist?

**Q23.38 [L] (Scenario)** Teams cannot deploy independently because APIs and database changes are incompatible.

Follow-up questions:

- **Q23.38.1:** Which architecture and delivery policies would you introduce?
- **Q23.38.2:** What would you change?
- **Q23.38.3:** How would you measure progress?

**Q23.39 [L] (Scenario)** Executives ask for one metric to measure developer productivity.

Follow-up questions:

- **Q23.39.1:** How would you reframe the decision?
- **Q23.39.2:** What balanced measurement approach would you propose?
- **Q23.39.3:** How would you handle pushback?

**Q23.40 [L] (Scenario)** A reorganization is planned around technical specialties.

Follow-up questions:

- **Q23.40.1:** How would value streams, cognitive load, and Conway's Law inform the design?
- **Q23.40.2:** What would you recommend?
- **Q23.40.3:** How would you sequence the change?

**Q23.41 [L] (Scenario)** A major Agile transformation improved ceremony compliance but not lead time, quality, or customer outcomes.

Follow-up questions:

- **Q23.41.1:** How would you diagnose and reset it?
- **Q23.41.2:** What would you do?
- **Q23.41.3:** How would you measure success?

**Q23.42 [L] (Scenario)** Leadership wants an Agile transformation but continues rewarding utilization and individual output.

Follow-up questions:

- **Q23.42.1:** What must change beyond team ceremonies?
- **Q23.42.2:** What would you recommend?
- **Q23.42.3:** How would you measure effectiveness?

**Q23.43 [L] (Scenario)** A company funds temporary projects instead of persistent teams.

Follow-up questions:

- **Q23.43.1:** What problems does this create?
- **Q23.43.2:** What would you recommend?
- **Q23.43.3:** How would you sequence the change?

**Q23.44 [L] (Scenario)** You must modernize a legacy system while features continue shipping weekly.

Follow-up questions:

- **Q23.44.1:** How would you sequence architecture, data, deployment, and rollback changes?
- **Q23.44.2:** What would you do?
- **Q23.44.3:** How would you measure progress?

**Q23.45 [L] (Scenario)** An enterprise wants to scale delivery across many teams and portfolios.

Follow-up questions:

- **Q23.45.1:** How would you balance coordination against autonomy?
- **Q23.45.2:** How would you structure teams and dependencies?
- **Q23.45.3:** How would you measure effectiveness?

**Q23.46 [A] (Scenario)** You are governing SDLC, Agile practices, and delivery outcomes across an enterprise with many teams, legacy systems, and regulatory obligations.

Follow-up questions:

- **Q23.46.1:** What would you standardize, and what would you leave to teams?
- **Q23.46.2:** How would you handle regulated and safety-critical systems?
- **Q23.46.3:** How would you measure whether the standards are succeeding?
- **Q23.46.4:** How would you evolve the standards over time without breaking teams?

**Q23.47 [A] (Scenario)** You are choosing between one enterprise-wide SDLC and a per-domain approach.

Follow-up questions:

- **Q23.47.1:** What evidence would you require?
- **Q23.47.2:** What alternatives would you evaluate?
- **Q23.47.3:** How would you sequence adoption if a per-domain approach is chosen?
- **Q23.47.4:** How would you measure whether the choice was right?

**Q23.48 [A] (Scenario)** You are designing an enterprise operating model that connects product, engineering, security, and operations.

Follow-up questions:

- **Q23.48.1:** How would you align decision rights across the four functions?
- **Q23.48.2:** How would you vary governance by risk?
- **Q23.48.3:** How would you handle teams that resist?
- **Q23.48.4:** How would you measure success?

**Q23.49 [A] (Scenario)** You are leading an Agile transformation across an enterprise with conflicting stakeholder incentives.

Follow-up questions:

- **Q23.49.1:** How would you diagnose the current state?
- **Q23.49.2:** How would you align incentives and behaviors?
- **Q23.49.3:** How would you sequence the change?
- **Q23.49.4:** How would you measure whether the transformation is succeeding?

**Q23.50 [A] (Scenario)** You are governing delivery outcomes across a global enterprise with regulatory, cost, and reliability constraints.

Follow-up questions:

- **Q23.50.1:** How would you balance outcome, delivery, security, and cost metrics?
- **Q23.50.2:** How would you handle teams that resist?
- **Q23.50.3:** How would you measure effectiveness?

---

*End of question bank.*