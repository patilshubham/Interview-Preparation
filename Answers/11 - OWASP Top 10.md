# OWASP Top 10:2025 — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering the OWASP Top 10:2025 categories, foundational application-security concepts, and the practical reasoning required to design, review, and troubleshoot secure systems. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on the OWASP Top 10:2025 and its practical application; identity and OAuth topics, .NET/ASP.NET Core internals, and general web platform topics have separate banks, though cross-references are noted where useful.

---

## Table of Contents

1. [Security Fundamentals & Risk](#1-security-fundamentals--risk)
2. [OWASP Top 10:2025 Overview](#2-owasp-top-102025-overview)
3. [A01: Broken Access Control](#3-a01-broken-access-control)
4. [A02: Security Misconfiguration](#4-a02-security-misconfiguration)
5. [A03: Software Supply Chain Failures](#5-a03-software-supply-chain-failures)
6. [A04: Cryptographic Failures](#6-a04-cryptographic-failures)
7. [A05: Injection](#7-a05-injection)
8. [A06: Insecure Design](#8-a06-insecure-design)
9. [A09: Authentication Failures](#9-a09-authentication-failures)
10. [A08: Software & Data Integrity Failures](#10-a08-software--data-integrity-failures)
11. [A09: Security Logging & Alerting Failures](#11-a09-security-logging--alerting-failures)
12. [A10: Mishandling of Exceptional Conditions](#12-a10-mishandling-of-exceptional-conditions)
13. [Cross-Cutting Controls & Implementation](#13-cross-cutting-controls--implementation)
14. [API & Cloud-Native Security](#14-api--cloud-native-security)
15. [Security Program, Testing & Risk Prioritization](#15-security-program-testing--risk-prioritization)
16. [.NET / ASP.NET Core Security Controls](#16-net--aspnet-core-security-controls)
17. [Code Reading & Debugging](#17-code-reading--debugging)
18. [Scenario-Based Interviews](#18-scenario-based-interviews)

---

## 1. Security Fundamentals & Risk

**Q1.1 [J]** What is the CIA triad, and how does each property relate to web application security?

**Q1.2 [J]** What is a threat, what is a vulnerability, and what is an exploit?

**Q1.3 [J]** What is attack surface, and what is a trust boundary?

**Q1.4 [M]** What is the difference between likelihood and impact, and how do they combine into risk?

**Q1.5 [M]** What is defense in depth? Give an example across several layers.

**Q1.6 [M]** What is least privilege, and what is deny by default?

**Q1.7 [S]** What is the difference between a risk category and an individual vulnerability, and why does the distinction matter for remediation?

**Q1.8 [S]** How does the OWASP Top 10 differ from a complete security standard, and what does it not cover?

**Q1.9 [L] (Scenario)** You want to use the OWASP Top 10 as part of an engineering program.

- **Q1.9.1:** What would you add beyond the Top 10 to make the program effective?
- **Q1.9.2:** How would you avoid it becoming a checklist?

---

## 2. OWASP Top 10:2025 Overview

**Q2.1 [J]** What is the OWASP Top 10, and who maintains it?

**Q2.2 [J]** Name the OWASP Top 10:2025 categories.

**Q2.3 [M]** What changed between the 2021 and 2025 editions, and why?

- **Q2.3.1:** What new risks were added, and what does that say about the threat landscape?

**Q2.4 [M]** How should a team use the Top 10, and what should it not be used for?

**Q2.5 [S]** How does the OWASP Top 10 relate to ASVS and the Web Security Testing Guide?

**Q2.6 [S] (Scenario)** A team treats a clean Top 10 scan as proof of security.

- **Q2.6.1:** How would you reframe the conversation?
- **Q2.6.2:** What evidence would you ask them to produce instead?

**Q2.7 [L] (Scenario)** You need to map Top 10 risks to your organization's application-specific threats.

- **Q2.7.1:** What evidence would you require before treating a category as covered?
- **Q2.7.2:** How would you keep the mapping current as the system evolves?

---

## 3. A01: Broken Access Control

### Fundamentals

**Q3.1 [J]** What is Broken Access Control, and how does it differ from authentication?

**Q3.2 [J]** What is Insecure Direct Object Reference, and what does a typical example look like?

**Q3.3 [M]** What is horizontal privilege escalation, and what is vertical privilege escalation?

**Q3.4 [M]** What is forced browsing, and how would you prevent it?

**Q3.5 [M]** What is cross-tenant access, and how would you enforce tenant boundaries?

**Q3.6 [M]** What is CSRF, and how does it relate to Broken Access Control?

**Q3.7 [M]** What is SSRF, and why is it especially dangerous in cloud environments?

### Authorization Design & Enforcement

**Q3.8 [S]** What is resource-level authorization, and where should it be enforced?

**Q3.9 [S]** What is deny by default, and how would you implement it in an API?

**Q3.10 [S]** What is property-level authorization, and when is it needed?

**Q3.11 [S]** What is Broken Function Level Authorization, and how does it differ from object-level authorization?

**Q3.12 [S]** What is a multi-step workflow bypass, and how would you prevent it?

**Q3.13 [S]** What are HTTP method and alternate-route bypasses, and how would you test for them?

**Q3.14 [S]** What are encoded path and canonicalization issues, and how do they enable access control bypass?

**Q3.15 [S]** What is SSRF through redirects, and what is DNS rebinding?

**Q3.16 [S]** How would you restrict access to cloud metadata endpoints, and what egress controls would you add?

### Scenario-Based

**Q3.17 [S] (Scenario)** A user changes `/api/orders/123` to `/api/orders/124` and reads another customer's order.

- **Q3.17.1:** How would you fix the authorization boundary?
- **Q3.17.2:** How would you regression-test it so the same class of bug cannot recur?

**Q3.18 [S] (Scenario)** An administrator endpoint is hidden from the UI but remains callable by ordinary users.

- **Q3.18.1:** Which server-side control is missing?
- **Q3.18.2:** How would you audit the rest of the application for the same pattern?

**Q3.19 [S] (Scenario)** A tenant identifier comes from a request header and is trusted by every query.

- **Q3.19.1:** How would you prevent cross-tenant access structurally?
- **Q3.19.2:** How would you test that tenant isolation holds under every code path?

**Q3.20 [S] (Scenario)** A file-download endpoint validates the user but not ownership of the requested file.

- **Q3.20.1:** Where should resource authorization occur?
- **Q3.20.2:** What would you change about how files are identified and served?

**Q3.21 [S] (Scenario)** An internal URL-preview feature can request cloud metadata endpoints.

- **Q3.21.1:** Which validation and network controls would mitigate SSRF?
- **Q3.21.2:** What would you add at the platform level so every service benefits?

**Q3.22 [L] (Scenario)** You are designing authorization for a multi-tenant API estate.

- **Q3.22.1:** What would you centralize, and what would you leave to each service?
- **Q3.22.2:** How would you keep decisions explainable during an audit?

**Q3.23 [A] (Scenario)** You must govern access control across a microservice estate.

- **Q3.23.1:** What platform-level defaults would you set?
- **Q3.23.2:** How would you detect a service that has drifted from them?

---

## 4. A02: Security Misconfiguration

### Fundamentals

**Q4.1 [J]** What is Security Misconfiguration, and what are common examples?

**Q4.2 [J]** What are default accounts and credentials, and why are they dangerous?

**Q4.3 [M]** Why should debug features be disabled in production, and what can detailed errors leak?

**Q4.4 [M]** What are unnecessary services, ports, pages, and features, and how would you reduce them?

**Q4.5 [M]** Which security headers should an application set, and what does each protect against?

### Specific Misconfigurations

**Q4.6 [S]** What is overly permissive CORS, and why is `Access-Control-Allow-Origin: *` with credentials dangerous?

**Q4.7 [S]** What are insecure cookie settings, and what attributes should be set?

**Q4.8 [S]** What are common cloud storage and IAM misconfigurations, and how would you detect them?

**Q4.9 [S]** What are XML external entities, and how would you prevent XXE?

**Q4.10 [S]** What is repeatable security hardening, and what is configuration drift detection?

**Q4.11 [S]** What is reverse-proxy and forwarded-header trust, and what misconfiguration risks exist?

**Q4.12 [S]** What is cache-control for sensitive responses, and how would you prevent caching of personal data?

**Q4.13 [S]** What is host-header validation, and what attack does it prevent?

**Q4.14 [S]** How would you configure request-size and upload limits, and why are they security controls?

**Q4.15 [S]** What container and orchestrator security context settings matter, and how would you harden them?

**Q4.16 [S]** How would you prevent development features from reaching production, and what automated checks would you add?

### Scenario-Based

**Q4.17 [S] (Scenario)** Production returns stack traces and framework versions after an unhandled error.

- **Q4.17.1:** Which configuration and exception controls would you change?
- **Q4.17.2:** How would you verify the change across every environment?

**Q4.18 [S] (Scenario)** An API uses `Access-Control-Allow-Origin: *` with credentialed browser requests.

- **Q4.18.1:** How would you assess the actual exposure?
- **Q4.18.2:** How would you correct it without breaking legitimate clients?

**Q4.19 [S] (Scenario)** A cloud storage bucket containing exports becomes public after an infrastructure change.

- **Q4.19.1:** How would prevention and drift detection work together?
- **Q4.19.2:** What would you change about the deployment pipeline to prevent a repeat?

**Q4.20 [S] (Scenario)** A reverse proxy forwards requests with internal hostnames, and links in responses use them.

- **Q4.20.1:** How would you fix the forwarded-header trust and the link generation?
- **Q4.20.2:** What would you standardize for the rest of the platform?

**Q4.21 [L] (Scenario)** You are defining a security baseline for a platform.

- **Q4.21.1:** What would the baseline cover?
- **Q4.21.2:** How would you enforce it across environments?

**Q4.22 [A] (Scenario)** You must manage configuration drift across many environments and teams.

- **Q4.22.1:** What would you automate?
- **Q4.22.2:** How would you handle legitimate environment-specific differences?

---

## 5. A03: Software Supply Chain Failures

### Fundamentals

**Q5.1 [J]** What is a Software Supply Chain Failure? Give examples.

**Q5.2 [J]** What is a vulnerable component, and what is an unsupported component?

**Q5.3 [M]** What are direct dependencies, and what are transitive dependencies?

**Q5.4 [M]** What are untrusted package sources, and why do they matter?

**Q5.5 [M]** What is a Software Bill of Materials, and what does it contain?

**Q5.6 [M]** What is software composition analysis, and how does it differ from static analysis?

### Specific Threats

**Q5.7 [S]** What is dependency confusion, and how would you prevent it?

**Q5.8 [S]** What is typosquatting, and how would you detect it?

**Q5.9 [S]** What is a compromised build tool, and what is a compromised CI/CD pipeline?

**Q5.10 [S]** How would you establish trusted repositories and immutable artifacts?

**Q5.11 [S]** What is artifact signing, and what is provenance?

**Q5.12 [S]** What is a hermetic build, and why does it matter?

**Q5.13 [S]** What is promotion instead of environment-specific rebuilds, and why is rebuilding per environment risky?

**Q5.14 [S]** What is patch prioritization, and what compensating controls would you use when patching is delayed?

**Q5.15 [S]** What is canary rollout for vendor updates, and when would you use it?

### Scenario-Based

**Q5.16 [S] (Scenario)** A critical dependency has a published vulnerability, and no compatible patch exists.

- **Q5.16.1:** How would you evaluate exploitability?
- **Q5.16.2:** What compensating controls would you put in place while waiting for a fix?
- **Q5.16.3:** When would you consider replacing the dependency?

**Q5.17 [S] (Scenario)** A transitive package appears in production, but no team knows why it is present.

- **Q5.17.1:** How would an SBOM and dependency graph support the response?
- **Q5.17.2:** How would you decide whether it can be removed?

**Q5.18 [S] (Scenario)** A package with a familiar name is downloaded from a public feed instead of the internal registry.

- **Q5.18.1:** How would source mapping and build policy prevent dependency confusion?
- **Q5.18.2:** How would you audit for other packages with the same exposure?

**Q5.19 [S] (Scenario)** A CI token is used to publish a malicious artifact.

- **Q5.19.1:** Which identity, approval, provenance, and signing controls would contain the attack?
- **Q5.19.2:** How would you redesign the pipeline to prevent recurrence?

**Q5.20 [S] (Scenario)** A trusted vendor update may have been compromised.

- **Q5.20.1:** How would staged rollout and artifact verification limit the blast radius?
- **Q5.20.2:** What would you do about deployments that already received the update?

**Q5.21 [L] (Scenario)** You are building a supply-chain security program.

- **Q5.21.1:** What would you standardize across teams?
- **Q5.21.2:** How would you measure whether the program is reducing risk?

**Q5.22 [A] (Scenario)** A portfolio-wide supply-chain incident is suspected.

- **Q5.22.1:** How would inventory, ownership, containment, and coordinated recovery operate?
- **Q5.22.2:** How would you communicate with stakeholders throughout?

---

## 6. A04: Cryptographic Failures

### Fundamentals

**Q6.1 [J]** What is a Cryptographic Failure? Give examples.

**Q6.2 [J]** What is sensitive-data classification, and why does it matter?

**Q6.3 [M]** What is data in transit, and what is data at rest?

**Q6.4 [M]** What is plaintext transmission or storage, and why is it dangerous?

**Q6.5 [M]** What are weak or obsolete algorithms? Give examples.

**Q6.6 [M]** How should passwords be stored, and why should they not be encrypted?

### Implementation Depth

**Q6.7 [S]** What are hard-coded or exposed keys, and how would you detect them?

**Q6.8 [S]** What is secure randomness, and why is `Random` unsuitable for security?

**Q6.9 [S]** What is key generation, storage, rotation, and revocation, and how would you implement each?

**Q6.10 [S]** What is authenticated encryption, and why is it preferred over unauthenticated encryption?

**Q6.11 [S]** What is TLS, and what does it protect?

**Q6.12 [S]** What is a key hierarchy, and what is envelope encryption?

**Q6.13 [S]** What is a nonce, and what happens if one is reused?

**Q6.14 [S]** What is constant-time comparison, and why is it important?

**Q6.15 [S]** What is certificate and trust-chain validation, and what can go wrong?

**Q6.16 [S]** What is cryptographic deletion, and when would you use it?

**Q6.17 [S]** What is algorithm agility, and why is it important?

**Q6.18 [S]** What is a hardware security module, and when would you use one?

**Q6.19 [S]** What is emergency key-compromise response, and what would you do?

### Scenario-Based

**Q6.20 [S] (Scenario)** Passwords are stored with reversible encryption so support staff can retrieve them.

- **Q6.20.1:** How would you redesign storage and account recovery?
- **Q6.20.2:** How would you migrate existing passwords without forcing every user to reset?

**Q6.21 [S] (Scenario)** A database backup is encrypted, but the encryption key is stored beside it.

- **Q6.21.1:** What trust boundary must change?
- **Q6.21.2:** How would you design the key management so this cannot recur?

**Q6.22 [S] (Scenario)** A production signing key is found in source control history.

- **Q6.22.1:** What must be rotated, invalidated, investigated, and monitored?
- **Q6.22.2:** How would you prevent secrets from reaching source control in the first place?

**Q6.23 [S] (Scenario)** Encryption uses a repeated nonce with an authenticated cipher.

- **Q6.23.1:** What security property is at risk?
- **Q6.23.2:** How should nonce generation change?

**Q6.24 [L] (Scenario)** You are governing cryptography across an engineering organization.

- **Q6.24.1:** What would you standardize?
- **Q6.24.2:** How would you handle teams that have already chosen different approaches?

**Q6.25 [A] (Scenario)** You are designing a cryptographic architecture for a regulated system.

- **Q6.25.1:** What compliance and audit requirements would shape the design?
- **Q6.25.2:** How would you handle key lifecycle across regions?

---

## 7. A05: Injection

### Fundamentals

**Q7.1 [J]** What is injection? Give examples.

**Q7.2 [J]** What is SQL injection, and how does it work?

**Q7.3 [J]** What is Cross-Site Scripting, and how does it differ from SQL injection?

**Q7.4 [M]** What is NoSQL injection, and how does it differ from SQL injection?

**Q7.5 [M]** What is command injection, and what is LDAP injection?

**Q7.6 [M]** What is expression injection, and where does it occur?

**Q7.7 [M]** How do parameterized queries prevent SQL injection?

**Q7.8 [M]** What is context-aware output encoding, and why is context important?

### Advanced Injection

**Q7.9 [S]** What is second-order injection, and how does it differ from first-order?

**Q7.10 [S]** What is stored XSS, and what is DOM-based XSS?

**Q7.11 [S]** What is server-side template injection, and how would you prevent it?

**Q7.12 [S]** What is header injection, and what is log injection?

**Q7.13 [S]** What are Unicode and canonicalization bypasses, and how would you prevent them?

**Q7.14 [S]** What are the limits of sanitization, and why is encoding preferred?

**Q7.15 [S]** How does Content Security Policy act as defense in depth, and what does it not replace?

**Q7.16 [S]** What is allowlist validation, and when is it appropriate?

**Q7.17 [S]** How would you safely invoke an external process, and what APIs would you use?

**Q7.18 [S]** How would you handle rich-text sanitization, and what libraries would you use?

### Scenario-Based

**Q7.19 [S] (Scenario)** A developer escapes single quotes before concatenating a SQL query.

- **Q7.19.1:** Why is parameterization still required?
- **Q7.19.2:** How would you fix the pattern across the codebase?

**Q7.20 [S] (Scenario)** A reporting endpoint allows users to choose sort columns and directions.

- **Q7.20.1:** How would you support dynamic queries safely?
- **Q7.20.2:** What would you standardize so other teams do not reintroduce the problem?

**Q7.21 [S] (Scenario)** Razor normally encodes output, but one page uses raw HTML rendering for user content.

- **Q7.21.1:** How would you distinguish encoding from sanitization?
- **Q7.21.2:** How would you decide whether the page needs sanitization or a different rendering approach?

**Q7.22 [S] (Scenario)** An API passes a user-supplied filename to a shell command.

- **Q7.22.1:** How would you remove the command-injection boundary?
- **Q7.22.2:** What would you change about the interface to the external process?

**Q7.23 [S] (Scenario)** Stored user input is safe when written, but becomes executable in a later HTML or JavaScript context.

- **Q7.23.1:** How would contextual output handling prevent second-order injection?
- **Q7.23.2:** How would you test for this class of bug?

**Q7.24 [S] (Scenario)** A file upload uses the submitted filename as a storage path.

- **Q7.24.1:** Which path, content, size, and execution controls are needed?
- **Q7.24.2:** How would you verify the controls are effective?

**Q7.25 [S] (Scenario)** Validation rejects obvious payloads, but Unicode normalization bypasses the allowlist.

- **Q7.25.1:** Where should canonicalization occur?
- **Q7.25.2:** What would you change about the validation strategy?

**Q7.26 [S] (Scenario)** A Content Security Policy blocks an XSS exploit in production.

- **Q7.26.1:** Why must the underlying injection flaw still be fixed?
- **Q7.26.2:** How would you communicate that to the team that considers the issue closed?

**Q7.27 [L] (Scenario)** You are standardizing injection prevention across a codebase with multiple interpreter contexts.

- **Q7.27.1:** What patterns would you require, and what would you forbid?
- **Q7.27.2:** How would you detect drift from the standard?

**Q7.28 [A] (Scenario)** You want to build injection resistance into a platform rather than relying on developer discipline.

- **Q7.28.1:** What framework defaults and abstractions would you provide?
- **Q7.28.2:** How would you measure adoption and effectiveness?

---

## 8. A06: Insecure Design

### Fundamentals

**Q8.1 [J]** What is Insecure Design, and how does it differ from an implementation defect?

**Q8.2 [J]** What is a missing security control? Give an example.

**Q8.3 [M]** What is business-logic abuse? Give an example.

**Q8.4 [M]** What are missing limits and abuse controls, and why are they design concerns?

**Q8.5 [M]** What is threat modeling, and when should it be done?

**Q8.6 [M]** What are abuse and misuse cases, and how do they differ from use cases?

**Q8.7 [M]** What is a secure design pattern? Give an example.

### Design Controls

**Q8.8 [S]** What is trust-boundary review, and how would you conduct one?

**Q8.9 [S]** What are security requirements, and how do they differ from functional requirements?

**Q8.10 [S]** What are security invariants, and how would you express one?

**Q8.11 [S]** What is a race condition, and what is time-of-check/time-of-use?

**Q8.12 [S]** What is replay abuse, and how would you prevent duplicate transactions?

**Q8.13 [S]** What is economic abuse, and what is resource-exhaustion abuse?

**Q8.14 [S]** What is a multi-tenant isolation model, and what design decisions does it involve?

**Q8.15 [S]** What is trust minimization, and how does it reduce attack surface?

**Q8.16 [S]** What are secure state transitions, and how would you model them?

### Scenario-Based

**Q8.17 [S] (Scenario)** A coupon can be redeemed repeatedly through concurrent requests even though each request passes validation.

- **Q8.17.1:** Which invariant and concurrency control are missing?
- **Q8.17.2:** How would you design the redemption so the invariant holds under concurrency?

**Q8.18 [S] (Scenario)** A password-reset code has high entropy but unlimited attempts.

- **Q8.18.1:** Which design control is absent?
- **Q8.18.2:** How would you add it without degrading the experience for legitimate users?

**Q8.19 [S] (Scenario)** A payment workflow debits an account, then crashes before recording completion.

- **Q8.19.1:** How should transaction and recovery semantics work?
- **Q8.19.2:** How would you design the reconciliation process?

**Q8.20 [S] (Scenario)** An authorization service times out, and the application grants access so users are not blocked.

- **Q8.20.1:** When, if ever, is fail-open behavior acceptable?
- **Q8.20.2:** What compensating controls would you add if it is unavoidable?

**Q8.21 [S] (Scenario)** Repeated malformed uploads leak file handles until the service stops responding.

- **Q8.21.1:** How would cleanup, limits, and stress testing expose and prevent this?
- **Q8.21.2:** How would you test that the fix holds under sustained abuse?

**Q8.22 [S] (Scenario)** An application accepts unlimited report complexity, causing CPU and database exhaustion.

- **Q8.22.1:** Which resource and business limits belong in the design?
- **Q8.22.2:** How would you communicate the limits to users?

**Q8.23 [S] (Scenario)** Retries repeat a non-idempotent transaction after an ambiguous timeout.

- **Q8.23.1:** How would idempotency and reconciliation prevent duplicate effects?
- **Q8.23.2:** How would you test the ambiguous-outcome path?

**Q8.24 [L] (Scenario)** You are integrating threat modeling into a development lifecycle.

- **Q8.24.1:** When in the lifecycle would you require it, and how would you keep it lightweight?
- **Q8.24.2:** How would you measure whether it is finding real risks?

**Q8.25 [A] (Scenario)** You are designing a secure architecture for a high-value system.

- **Q8.25.1:** What trust boundaries and invariants would you define up front?
- **Q8.25.2:** How would you verify the design against them before implementation?

---

## 9. A07: Authentication Failures

### Fundamentals

**Q9.1 [J]** What is an Authentication Failure? Give examples.

**Q9.2 [J]** What is a weak credential process, and what is a weak recovery process?

**Q9.3 [M]** What is credential stuffing, and how does it differ from brute force?

**Q9.4 [M]** What is user enumeration, and how would you prevent it?

**Q9.5 [M]** Why is multi-factor authentication important, and what threats does it not eliminate?

**Q9.6 [M]** What is a weak session identifier, and how would you generate strong ones?

### Implementation Depth

**Q9.7 [S]** What is session fixation, and how would you prevent it?

**Q9.8 [S]** What is missing session invalidation, and when should sessions be invalidated?

**Q9.9 [S]** What is secure password hashing, and which algorithms are recommended?

**Q9.10 [S]** What is rate limiting, and what is anomaly detection in the authentication context?

**Q9.11 [S]** What is a proven identity framework, and why use one instead of custom authentication?

**Q9.12 [S]** What is credential-stuffing defense, and what is adaptive authentication?

**Q9.13 [S]** What is MFA fatigue, and what are recovery risks?

**Q9.14 [S]** What is token replay, and what is session replay?

**Q9.15 [S]** What is refresh-token rotation, and why is it important?

**Q9.16 [S]** What are federated-login threats, and what are account-linking risks?

**Q9.17 [S]** What is authentication dependency failure, and how would you handle it?

**Q9.18 [S]** What is step-up authentication, and when would you require it?

**Q9.19 [S]** What is reauthentication for sensitive actions, and how would you implement it?

### Scenario-Based

**Q9.20 [S] (Scenario)** A password-reset endpoint reveals whether an email exists.

- **Q9.20.1:** How would you preserve usability while reducing enumeration?
- **Q9.20.2:** How would you test the endpoint for timing and response differences?

**Q9.21 [S] (Scenario)** Credential-stuffing traffic is distributed across thousands of IP addresses.

- **Q9.21.1:** Which identity-based, behavioral, and MFA controls would you combine?
- **Q9.21.2:** How would you measure whether the defenses are working?

**Q9.22 [S] (Scenario)** A password change leaves existing sessions active.

- **Q9.22.1:** How would you decide which sessions and tokens to revoke?
- **Q9.22.2:** How would you communicate the change to users with legitimate sessions on other devices?

**Q9.23 [S] (Scenario)** Login throttling is blocking legitimate users during a coordinated attack.

- **Q9.23.1:** How would you redesign throttling so it does not become a denial-of-service tool?
- **Q9.23.2:** What signals would you use to distinguish attackers from legitimate users?

**Q9.24 [S] (Scenario)** A password reset can be brute-forced because the code space is small.

- **Q9.24.1:** How would you design a secure password-reset flow?
- **Q9.24.2:** What controls would you add around code generation, storage, and verification?

**Q9.25 [L] (Scenario)** You are designing authentication for a high-security application.

- **Q9.25.1:** What controls would you require beyond a standard implementation?
- **Q9.25.2:** How would you balance security with usability?

**Q9.26 [A] (Scenario)** You must govern authentication across many applications.

- **Q9.26.1:** What would you standardize, and what would you leave to application teams?
- **Q9.26.2:** How would you audit compliance without blocking delivery?

---

## 10. A08: Software & Data Integrity Failures

### Fundamentals

**Q10.1 [J]** What is a Software or Data Integrity Failure? Give examples.

**Q10.2 [J]** What is trusting code or data without integrity verification?

**Q10.3 [M]** What are unsigned software and updates, and why are they dangerous?

**Q10.4 [M]** What is an untrusted script or plugin, and what is an untrusted CDN?

**Q10.5 [M]** What is insecure deserialization, and why is it dangerous?

**Q10.6 [M]** What is client-controlled trusted state? Give an example.

### Implementation Depth

**Q10.7 [S]** What is overposting, and what is mass assignment?

**Q10.8 [S]** What is an artifact signature, and how does it protect integrity?

**Q10.9 [S]** What is a trusted data source, and how would you establish trust?

**Q10.10 [S]** What is a safe serialization format, and how would you handle type safety?

**Q10.11 [S]** What is unsafe polymorphic deserialization, and how would you prevent it?

**Q10.12 [S]** What is signed state, and what is replay protection?

**Q10.13 [S]** What is build and deployment artifact verification, and how would you implement it?

**Q10.14 [S]** What is a trusted update channel, and how would you verify updates?

**Q10.15 [S]** What is third-party JavaScript trust, and how would you mitigate the risk?

**Q10.16 [S]** What is client-side data tampering, and how would you detect it?

**Q10.17 [S]** What is mass-assignment boundary enforcement, and how would you implement it?

**Q10.18 [S]** What is the difference between integrity and confidentiality, and when does each matter more?

**Q10.19 [S]** What is Subresource Integrity, and how would you use it?

### Scenario-Based

**Q10.20 [S] (Scenario)** An application downloads and executes updates without checking a signature.

- **Q10.20.1:** How would you establish update trust and rollback safety?
- **Q10.20.2:** How would you migrate existing deployments to the new mechanism?

**Q10.21 [S] (Scenario)** An API accepts serialized objects that specify arbitrary runtime types.

- **Q10.21.1:** How would you remove the unsafe deserialization path?
- **Q10.21.2:** How would you audit the rest of the codebase for similar issues?

**Q10.22 [S] (Scenario)** A request DTO binds an `IsAdmin` property that the UI never displays.

- **Q10.22.1:** How would explicit contracts and server-controlled fields prevent overposting?
- **Q10.22.2:** How would you test for overposting across the API?

**Q10.23 [S] (Scenario)** A third-party script loaded by the application is modified upstream.

- **Q10.23.1:** Which trust, integrity, and isolation decisions would you revisit?
- **Q10.23.2:** How would you contain the impact on users who already loaded the compromised script?

**Q10.24 [S] (Scenario)** A signed token is replayed.

- **Q10.24.1:** How would you prevent it going forward?
- **Q10.24.2:** How would you handle tokens already issued?

**Q10.25 [L] (Scenario)** You are designing integrity controls for a distributed system.

- **Q10.25.1:** What would you verify at each boundary?
- **Q10.25.2:** How would you balance integrity checks against latency?

**Q10.26 [A] (Scenario)** You must establish trust across a multi-vendor supply chain.

- **Q10.26.1:** What verification would you require from each vendor?
- **Q10.26.2:** How would you handle a vendor that cannot meet the standard?

---

## 11. A09: Security Logging & Alerting Failures

### Fundamentals

**Q11.1 [J]** What is a Security Logging and Alerting Failure? Give examples.

**Q11.2 [J]** Why are authentication events important to log, and why are authorization events important to log?

**Q11.3 [M]** What is a high-value transaction audit, and what should it include?

**Q11.4 [M]** What is log correlation, and what context is needed?

**Q11.5 [M]** What is log tampering, and how would you protect logs?

**Q11.6 [M]** What sensitive data should never be logged, and how would you prevent it?

**Q11.7 [M]** Why is alerting important, and what makes an alert actionable?

### Implementation Depth

**Q11.8 [S]** What is a centralized log, and how would you protect it?

**Q11.9 [S]** What is log retention, and what is time synchronization?

**Q11.10 [S]** What is a security event taxonomy, and how would you define one?

**Q11.11 [S]** What is a tamper-evident log, and how would you implement one?

**Q11.12 [S]** What is cross-service event correlation, and how would you implement it?

**Q11.13 [S]** What is alert quality, and how would you control false positives?

**Q11.14 [S]** What is detection coverage, and what is response time?

**Q11.15 [S]** What is log pipeline failure monitoring, and why does it matter?

**Q11.16 [S]** What is audit-log separation, and why separate audit from operational logs?

**Q11.17 [S]** What are privacy and retention constraints, and how do they affect logging?

**Q11.18 [S]** How would you log without leaking sensitive data, and what redaction strategies exist?

### Scenario-Based

**Q11.19 [S] (Scenario)** Account takeover occurred, but logs contain only successful HTTP status codes.

- **Q11.19.1:** Which security events and context were missing?
- **Q11.19.2:** What would you add to enable detection next time?

**Q11.20 [S] (Scenario)** Logs contain bearer tokens, passwords, and personal data.

- **Q11.20.1:** How would you contain the exposure?
- **Q11.20.2:** How would you redesign redaction across the logging pipeline?

**Q11.21 [S] (Scenario)** Attackers inject line breaks into a username and forge log entries.

- **Q11.21.1:** How should structured logging and encoding address this?
- **Q11.21.2:** How would you verify the fix?

**Q11.22 [S] (Scenario)** Authorization denials surge after a deployment.

- **Q11.22.1:** How would you distinguish an attack from a policy regression?
- **Q11.22.2:** What dashboards or alerts would you consult first?

**Q11.23 [S] (Scenario)** A critical alert fires thousands of times, and responders ignore it.

- **Q11.23.1:** How would aggregation, thresholds, and runbooks improve actionability?
- **Q11.23.2:** How would you rebuild trust in the alerting system?

**Q11.24 [S] (Scenario)** An attacker deletes local logs after compromising a server.

- **Q11.24.1:** How should log transport, access control, and integrity change?
- **Q11.24.2:** How would you verify the new design is resilient?

**Q11.25 [S] (Scenario)** The logging platform is unavailable during a critical business window.

- **Q11.25.1:** Should sensitive transactions continue, fail, or buffer audit records?
- **Q11.25.2:** How would you decide what trade-off is acceptable?

**Q11.26 [L] (Scenario)** You are designing security logging for a platform.

- **Q11.26.1:** What would you standardize across services?
- **Q11.26.2:** How would you balance audit requirements with privacy and cost?

**Q11.27 [A] (Scenario)** You must build a detection and response capability.

- **Q11.27.1:** What detection coverage would you prioritize?
- **Q11.27.2:** How would you measure the effectiveness of the program?

---

## 12. A10: Mishandling of Exceptional Conditions

### Fundamentals

**Q12.1 [J]** What is Mishandling of Exceptional Conditions? Give examples.

**Q12.2 [J]** What is missing malformed-input handling, and why is it dangerous?

**Q12.3 [M]** What are unchecked errors and return values, and what problems do they cause?

**Q12.4 [M]** What is an uncaught exception, and what is an ignored exception?

**Q12.5 [M]** What is failing open, and why is it dangerous?

**Q12.6 [M]** What is partial transaction state, and how would you prevent it?

**Q12.7 [M]** What is a resource cleanup failure, and what problems does it cause?

### Implementation Depth

**Q12.8 [S]** What are sensitive error details, and how would you avoid leaking them?

**Q12.9 [S]** What is centralized exception handling, and how would you implement it?

**Q12.10 [S]** What is fail-secure behavior, and how does it differ from fail-open?

**Q12.11 [S]** What are resource limits and recovery, and why are they security controls?

**Q12.12 [S]** What is fail-open authorization, and when, if ever, is it acceptable?

**Q12.13 [S]** What are partial distributed operations, and how would you handle them?

**Q12.14 [S]** What are exception-driven resource leaks, and how would you prevent them?

**Q12.15 [S]** What are error storms, and what is log amplification?

**Q12.16 [S]** What is inconsistent retry and rollback behavior, and how would you standardize it?

**Q12.17 [S]** What is cancellation and timeout propagation, and why does it matter?

**Q12.18 [S]** What are concurrency and race failures, and how would you test for them?

**Q12.19 [S]** What is fault injection, and what is stress testing?

### Scenario-Based

**Q12.20 [S] (Scenario)** A global exception handler returns generic errors but silently swallows every exception.

- **Q12.20.1:** How would you preserve safe responses, rollback, logging, and alerting?
- **Q12.20.2:** How would you prevent this pattern from being reintroduced?

**Q12.21 [S] (Scenario)** A process crashes mid-operation, leaving partial state.

- **Q12.21.1:** How should transaction and recovery semantics work?
- **Q12.21.2:** How would you test the recovery path?

**Q12.22 [S] (Scenario)** An authorization service times out, and access is granted so users are not blocked.

- **Q12.22.1:** When is fail-open acceptable, and when is it not?
- **Q12.22.2:** What compensating controls would you add if fail-open is required?

**Q12.23 [S] (Scenario)** Repeated malformed input causes CPU, memory, and file handles to be exhausted.

- **Q12.23.1:** How would resource limits, quotas, and timeouts prevent the failure?
- **Q12.23.2:** What stress testing would you add to catch this before production?

**Q12.24 [S] (Scenario)** The same exception fires thousands of times per minute, and the logs are unreadable.

- **Q12.24.1:** How would you aggregate repeated errors without losing actionable detail?
- **Q12.24.2:** What alerts should fire on anomalous failure rates?

**Q12.25 [L] (Scenario)** You are designing exceptional-condition handling for a distributed system.

- **Q12.25.1:** What failure semantics would you standardize across services?
- **Q12.25.2:** How would you verify they hold under partial failure?

**Q12.26 [A] (Scenario)** You must build resilient failure semantics into a platform.

- **Q12.26.1:** What platform-level patterns would you provide to teams?
- **Q12.26.2:** How would you measure whether the patterns are being applied?

---

## 13. Cross-Cutting Controls & Implementation

**Q13.1 [J]** What is server-side enforcement, and why can't client-side controls be trusted?

**Q13.2 [J]** What is input validation, and what is output encoding?

**Q13.3 [M]** What are secure defaults? Give an example.

**Q13.4 [M]** How do validation and encoding complement each other, and when is each appropriate?

**Q13.5 [S]** What is safe failure, and how does it relate to exceptional conditions?

**Q13.6 [S]** How would you enforce authorization on every request path, and what would you check?

**Q13.7 [S]** How would you deny unlisted actions, and what should the default behavior be?

**Q13.8 [S]** How would you avoid trusting client-supplied authority, and what would you validate server-side?

**Q13.9 [S]** How would you authorize file and URL path access?

**Q13.10 [S]** What is outbound URL allowlisting, and what is egress restriction?

**Q13.11 [S]** How would you test authorization across roles, resources, and tenants?

**Q13.12 [S]** What are secure, HttpOnly, and SameSite cookies, and how does each protect against attacks?

**Q13.13 [S]** What is a CSRF token, and how does it work?

**Q13.14 [S]** What is session rotation after authentication, and why is it important?

**Q13.15 [S]** What is session revocation, and how would you implement it?

**Q13.16 [S]** What is Content Security Policy, and how would you deploy one safely?

**Q13.17 [S]** What is safe redirect validation, and how would you prevent open redirects?

**Q13.18 [S]** Why avoid sensitive data in browser storage, and what alternatives exist?

**Q13.19 [S]** What is configuration as code, and why does it matter for security?

**Q13.20 [S]** What is baseline hardening, and how would you maintain it?

**Q13.21 [S]** What are minimal images and services, and how do they reduce attack surface?

**Q13.22 [S]** What automated configuration checks would you add, and what would they catch?

**Q13.23 [S] (Scenario)** A cookie works in development but not in production.

- **Q13.23.1:** How would you reason about `SameSite`, `Secure`, domains, and browser rules?
- **Q13.23.2:** How would you test the fix without breaking legitimate users?

**Q13.24 [S] (Scenario)** You need to test CSRF protection across an application.

- **Q13.24.1:** What would you cover?
- **Q13.24.2:** How would you automate the tests?

**Q13.25 [L] (Scenario)** You are defining a standard browser security configuration for the platform.

- **Q13.25.1:** What would you standardize across applications?
- **Q13.25.2:** How would you handle applications with legitimate deviations?

**Q13.26 [A] (Scenario)** You must govern browser security across many applications.

- **Q13.26.1:** How would you measure compliance?
- **Q13.26.2:** How would you handle non-compliance without blocking delivery?

---

## 14. API & Cloud-Native Security

### API Security

**Q14.1 [S]** What is object-level authorization, function-level authorization, and property-level authorization in an API?

**Q14.2 [S]** What is mass assignment, and how would you prevent it in an API?

**Q14.3 [S]** What is unrestricted resource consumption, and what are pagination and query-complexity limits?

**Q14.4 [S]** How would you handle file upload safely, and how would you handle file download?

**Q14.5 [S]** What is schema validation, and what is content-type validation?

**Q14.6 [S]** What is rate limiting by identity, and what about rate limiting by resource?

**Q14.7 [S]** What is API inventory, and what is version retirement?

**Q14.8 [S] (Scenario)** An API accepts unlimited page size.

- **Q14.8.1:** What attack is possible?
- **Q14.8.2:** What limits would you set, and how would you communicate them?

**Q14.9 [S] (Scenario)** An API trusts a client-supplied role.

- **Q14.9.1:** How would you fix it?
- **Q14.9.2:** How would you audit for other client-trusted authority across the API?

**Q14.10 [L] (Scenario)** You are securing an API estate.

- **Q14.10.1:** What standards would you enforce?
- **Q14.10.2:** How would you detect APIs that have drifted from the standard?

**Q14.11 [A] (Scenario)** You must govern API security across teams.

- **Q14.11.1:** What would you centralize, and what would you leave to each team?
- **Q14.11.2:** How would you measure effectiveness?

### Cloud-Native Security

**Q14.12 [S]** What is workload identity, and how does it differ from static credentials?

**Q14.13 [S]** What is least-privilege IAM?

**Q14.14 [S]** What are network egress controls, and why do they matter for SSRF?

**Q14.15 [S]** What is secret injection, and what is secret rotation?

**Q14.16 [S]** What is image scanning, and what is deployment scanning?

**Q14.17 [S]** What are admission policies in a container platform?

**Q14.18 [S]** What is runtime detection?

**Q14.19 [S]** What are tenant and namespace isolation in a shared cluster?

**Q14.20 [S] (Scenario)** A workload has broad cloud permissions that exceed what it needs.

- **Q14.20.1:** How would you reduce them?
- **Q14.20.2:** How would you keep them reduced as the workload evolves?

**Q14.21 [S] (Scenario)** An SSRF attack reaches cloud metadata endpoints.

- **Q14.21.1:** What controls would prevent it?
- **Q14.21.2:** How would you verify the controls hold across services?

**Q14.22 [L] (Scenario)** You are designing cloud-native security for a new platform.

- **Q14.22.1:** What identity, network, and admission controls would you standardize?
- **Q14.22.2:** How would you handle teams that need elevated permissions?

**Q14.23 [A] (Scenario)** You must govern cloud security across a multi-tenant platform.

- **Q14.23.1:** How would you balance tenant isolation against operational cost?
- **Q14.23.2:** How would you handle a regulated tenant with stricter requirements?

---

## 15. Security Program, Testing & Risk Prioritization

### Security Testing

**Q15.1 [S]** What is manual abuse-case testing, and how does it differ from functional testing?

**Q15.2 [S]** How would you unit test authorization policies?

**Q15.3 [S]** How would you integration test across roles and tenants?

**Q15.4 [S]** What is static application security testing, and what is dynamic application security testing?

**Q15.5 [S]** What is software composition analysis, and what is secret scanning?

**Q15.6 [S]** What is infrastructure scanning, and what is configuration review?

**Q15.7 [S]** What is security-focused code review, and how does it differ from general review?

**Q15.8 [S]** What is property-based testing, and what is fuzz testing?

**Q15.9 [S]** What is penetration testing, and what is a red-team exercise?

**Q15.10 [S]** What is fault injection in a security context?

**Q15.11 [S]** How would you test signing-key or Data Protection key rotation?

**Q15.12 [S]** How would you test for Broken Object Level Authorization?

**Q15.13 [S]** How would you test cross-tenant isolation?

**Q15.14 [S] (Scenario)** A scanner reports hundreds of findings with identical severity.

- **Q15.14.1:** How would you prioritize using reachability, exposure, and business impact?
- **Q15.14.2:** How would you reduce noise without missing real issues?

**Q15.15 [L] (Scenario)** You are integrating security testing into a pipeline.

- **Q15.15.1:** What would you run where, and what would you block on?
- **Q15.15.2:** How would you handle findings that are real but low priority?

**Q15.16 [A] (Scenario)** You must build a security verification strategy for an organization.

- **Q15.16.1:** What verification stages would you require?
- **Q15.16.2:** How would you measure the strategy's effectiveness?

### Risk Prioritization

**Q15.17 [S]** What is exploitability, and what is exposure?

**Q15.18 [S]** What is business impact, and what is data impact?

**Q15.19 [S]** What are compensating controls, and how do they affect priority?

**Q15.20 [S]** What is internet-facing reachability, and how does it differ from internal reachability?

**Q15.21 [S]** What is remediation cost, and what is urgency?

**Q15.22 [S]** What is CVSS, and how does it differ from application context?

**Q15.23 [S]** What is risk acceptance, who owns it, and when does it expire?

**Q15.24 [S] (Scenario)** A critical vulnerability has no exploit in the wild.

- **Q15.24.1:** How would you prioritize it?
- **Q15.24.2:** What evidence would change your prioritization?

**Q15.25 [S] (Scenario)** A high-severity finding is in a non-reachable code path.

- **Q15.25.1:** How would you prioritize it?
- **Q15.25.2:** How would you verify the code is truly unreachable?

**Q15.26 [L] (Scenario)** You are building a risk-based vulnerability management program.

- **Q15.26.1:** What factors would drive prioritization?
- **Q15.26.2:** How would you measure whether the program is reducing risk?

**Q15.27 [A] (Scenario)** You must balance security risk against delivery velocity across many teams.

- **Q15.27.1:** How would you set risk appetite and communicate it?
- **Q15.27.2:** How would you handle teams that consistently exceed acceptable risk?

### Governance & Program

**Q15.28 [S]** What are approved OAuth flows and client types?

**Q15.29 [S]** What is redirect-URI registration, and what policies would you set?

**Q15.30 [S]** What is client onboarding and ownership?

**Q15.31 [S]** What is scope and permission governance?

**Q15.32 [S]** What are key and secret standards?

**Q15.33 [S]** What is threat modeling and security review for a new feature?

**Q15.34 [S]** What is incident-response ownership for security events?

**Q15.35 [S] (Scenario)** Teams use security terminology inconsistently and deploy insecure patterns.

- **Q15.35.1:** Which platform defaults, policies, testing, and governance would you establish?
- **Q15.35.2:** How would you detect a team that has drifted from the standard?

**Q15.36 [L] (Scenario)** You must govern security across many teams.

- **Q15.36.1:** What would you standardize, and what would you leave to teams?
- **Q15.36.2:** How would you handle a team that resists the standard?

**Q15.37 [A] (Scenario)** You must build a security program across an enterprise.

- **Q15.37.1:** What would the program own, and what would it delegate?
- **Q15.37.2:** How would you measure the program's effectiveness?

---

## 16. .NET / ASP.NET Core Security Controls

**Q16.1 [S]** How does authentication middleware work, and where does it fit in the pipeline?

**Q16.2 [S]** How does authorization middleware work, and what is `[Authorize]`?

**Q16.3 [S]** What is resource-based authorization in ASP.NET Core, and when is it needed?

**Q16.4 [S]** What is antiforgery protection, and how does it work?

**Q16.5 [S]** What is model validation, and what are explicit DTOs?

**Q16.6 [S]** How does EF Core parameterize queries, and when can raw SQL be unsafe?

**Q16.7 [S]** How does Razor encode output, and how can developers bypass it?

**Q16.8 [S]** What are Data Protection APIs, and when would you use them?

**Q16.9 [S]** What is HTTPS redirection, and what is HSTS?

**Q16.10 [S]** What is rate limiting middleware, and when would you use it?

**Q16.11 [S]** What is `IExceptionHandler`, and what is `ProblemDetails`?

**Q16.12 [S]** What is structured logging, and how would you redact sensitive data?

**Q16.13 [S] (Scenario)** An ASP.NET Core controller uses `[Authorize]` but does not check resource ownership.

- **Q16.13.1:** Which policy or handler design would you use?
- **Q16.13.2:** How would you audit other endpoints for the same gap?

**Q16.14 [S] (Scenario)** An EF Core query is parameterized until a raw SQL fragment is added for dynamic filtering.

- **Q16.14.1:** How would you preserve safe dynamic behavior?
- **Q16.14.2:** What would you standardize for the rest of the codebase?

**Q16.15 [S] (Scenario)** Developer Exception Page is enabled in production.

- **Q16.15.1:** Which environment and middleware configuration failed?
- **Q16.15.2:** What automated checks would catch this before deployment?

**Q16.16 [S] (Scenario)** Model binding updates every property on an entity received from the client.

- **Q16.16.1:** How would DTOs and explicit mapping prevent mass assignment?
- **Q16.16.2:** How would you audit the rest of the API for the same pattern?

**Q16.17 [S] (Scenario)** A custom password hasher uses a single SHA-256 operation.

- **Q16.17.1:** Which framework abstraction should replace it?
- **Q16.17.2:** How would you migrate existing password hashes without forcing every user to reset?

**Q16.18 [S] (Scenario)** A service catches `Exception`, returns success, and continues after a failed authorization dependency.

- **Q16.18.1:** How would you redesign the failure path?
- **Q16.18.2:** How would you detect this pattern across the codebase?

**Q16.19 [S] (Scenario)** A Data Protection key ring is ephemeral across container restarts.

- **Q16.19.1:** How should key persistence and protection work?
- **Q16.19.2:** How would you verify the change?

**Q16.20 [S] (Scenario)** A rate limiter uses in-memory counters across many instances.

- **Q16.20.1:** When is local limiting sufficient, and when is coordinated enforcement needed?
- **Q16.20.2:** What would you change?

**Q16.21 [L] (Scenario)** You are defining a standard ASP.NET Core security configuration.

- **Q16.21.1:** What would you standardize across services?
- **Q16.21.2:** How would you enforce it?

**Q16.22 [A] (Scenario)** You must build a secure ASP.NET Core platform that many teams will build on.

- **Q16.22.1:** What would the platform provide, and what would it require?
- **Q16.22.2:** How would you handle teams that need to deviate?

---

## 17. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q17.1 [S] (Code)** What is missing here, and how would you fix it?

```csharp
[Authorize]
[HttpGet("/orders/{id}")]
public IActionResult GetOrder(int id)
{
    return Ok(_db.Orders.Find(id));
}
```

- **Q17.1.1:** What would you add to enforce ownership?

**Q17.2 [S] (Code)** What is wrong with this query, and how would you fix it?

```csharp
var sql = "SELECT * FROM Users WHERE Email = '" + email + "'";
var users = _db.Users.FromSqlRaw(sql).ToList();
```

**Q17.3 [S] (Code)** What is wrong with this endpoint, and how would you fix it?

```csharp
[HttpPost]
public IActionResult Update(User user)
{
    _db.Users.Update(user);
    _db.SaveChanges();
    return Ok();
}
```

- **Q17.3.1:** What attack does this enable?

**Q17.4 [S] (Code)** What is wrong with this password hashing, and how would you fix it?

```csharp
var hash = Convert.ToBase64String(
    SHA256.HashData(Encoding.UTF8.GetBytes(password)));
```

**Q17.5 [S] (Code)** What is wrong with this CORS configuration, and how would you fix it?

```csharp
app.UseCors(policy => policy
    .AllowAnyOrigin()
    .AllowCredentials()
    .AllowAnyHeader()
    .AllowAnyMethod());
```

- **Q17.5.1:** What does the browser do when these options are combined?

**Q17.6 [S] (Code)** What is wrong with this line of startup configuration?

```csharp
app.UseDeveloperExceptionPage();
```

- **Q17.6.1:** What information can leak?

**Q17.7 [S] (Code)** What is wrong with this authorization logic?

```csharp
try
{
    var allowed = await _authz.CheckAsync(user, resource);
    if (!allowed) return Forbid();
}
catch
{
    // allow so users are not blocked
}
return Ok(_data);
```

- **Q17.7.1:** When, if ever, is this pattern acceptable?

**Q17.8 [S] (Code)** What is wrong with this cookie, and how would you fix it?

```csharp
Response.Cookies.Append("session", token, new CookieOptions
{
    SameSite = SameSiteMode.Lax
});
```

**Q17.9 [S] (Code)** What is wrong with this logging statement?

```csharp
_logger.LogInformation("Auth header: {Header}",
    Request.Headers.Authorization);
```

**Q17.10 [S] (Code)** What is wrong with this redirect, and how would you fix it?

```csharp
return Redirect(Request.Query["returnUrl"]);
```

**Q17.11 [S] (Code)** What is wrong with this deserialization, and how would you fix it?

```csharp
var obj = JsonSerializer.Deserialize<object>(payload);
```

**Q17.12 [S] (Code)** What is wrong with this file handling, and how would you fix it?

```csharp
var path = Path.Combine(uploadDir, file.FileName);
await using var stream = File.Create(path);
await file.CopyToAsync(stream);
```

- **Q17.12.1:** What attack is possible?

**Q17.13 [S] (Code)** What is wrong with this login endpoint, and how would you fix it?

```csharp
[HttpPost("/login")]
public async Task<IActionResult> Login(LoginRequest request)
{
    var user = await _users.FindByEmailAsync(request.Email);
    if (user == null || !Verify(request.Password, user.Hash))
        return Unauthorized();
    return Ok(GenerateToken(user));
}
```

- **Q17.13.1:** What defenses are missing?

**Q17.14 [S] (Code)** What is wrong with this session handling?

```csharp
HttpContext.Session.SetString("userId", user.Id);
return Ok();
```

- **Q17.14.1:** Why does session rotation matter here?

**Q17.15 [S] (Code)** What is wrong with this exception handling?

```csharp
try { await _service.ProcessAsync(); }
catch { /* ignore */ }
return Ok();
```

**Q17.16 [S] (Code)** What is wrong with this endpoint?

```csharp
[HttpPost("/transfer")]
public IActionResult Transfer(TransferRequest request)
{
    return Ok();
}
```

- **Q17.16.1:** What defense is missing?

**Q17.17 [S] (Code)** What is wrong with this key handling?

```csharp
var key = Encoding.UTF8.GetBytes("MySuperSecretKey1234567890");
```

**Q17.18 [S] (Code)** What is wrong with this outbound call, and how would you fix it?

```csharp
var content = await _httpClient.GetStringAsync(request.Url);
```

- **Q17.18.1:** What attack is possible?

**Q17.19 [S] (Code)** What is wrong with this query?

```csharp
var tenantId = Request.Headers["X-Tenant-Id"];
var orders = _db.Orders.Where(o => o.TenantId == tenantId).ToList();
```

- **Q17.19.1:** How would you fix the tenant boundary?

**Q17.20 [S] (Code)** What is wrong with this error response?

```csharp
catch (Exception ex)
{
    return StatusCode(500, ex.ToString());
}
```

- **Q17.20.1:** What information can leak, and what should be returned instead?

---

## 18. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q18.1 [S] (Scenario)** A penetration test reveals users can access other users' records through ID manipulation.

*Short alternative (optional):* "Tell me how you've handled an IDOR finding from a penetration test."

- **Q18.1.1:** How would you investigate the scope of the exposure?
- **Q18.1.2:** What would you fix first, and how would you prevent recurrence?
- **Q18.1.3:** How would you audit other endpoints for the same pattern?

**Q18.2 [S] (Scenario)** A cloud storage bucket containing sensitive exports becomes public.

- **Q18.2.1:** How would you detect and contain the exposure?
- **Q18.2.2:** How would you prevent recurrence?
- **Q18.2.3:** What would you change about the deployment pipeline?

**Q18.3 [S] (Scenario)** A malicious package is published under a trusted name, and it is pulled into builds.

- **Q18.3.1:** How would you detect it?
- **Q18.3.2:** What would you contain?
- **Q18.3.3:** How would you prevent dependency confusion going forward?

**Q18.4 [S] (Scenario)** A production signing key is found in source control history.

- **Q18.4.1:** What would you rotate?
- **Q18.4.2:** What would you investigate, and what would you communicate?
- **Q18.4.3:** How would you prevent secrets from reaching source control again?

**Q18.5 [S] (Scenario)** A new feature introduces SQL injection despite the team using an ORM.

- **Q18.5.1:** How would you detect the flaw?
- **Q18.5.2:** What would you fix, and how would you test the fix?
- **Q18.5.3:** How would you prevent the pattern from recurring?

**Q18.6 [S] (Scenario)** A coupon can be reused through concurrent requests.

- **Q18.6.1:** How would you investigate the underlying race?
- **Q18.6.2:** What would you fix, and how would you test that the invariant holds?
- **Q18.6.3:** How would you audit other workflows for the same pattern?

**Q18.7 [S] (Scenario)** A password-reset flow allows an attacker to take over an account.

- **Q18.7.1:** How would you investigate what went wrong?
- **Q18.7.2:** What would you fix?
- **Q18.7.3:** How would you test the redesigned flow?

**Q18.8 [S] (Scenario)** A CDN-hosted third-party script is compromised.

- **Q18.8.1:** How would you detect it?
- **Q18.8.2:** What would you contain?
- **Q18.8.3:** What integrity and isolation controls would you add going forward?

**Q18.9 [S] (Scenario)** An attacker operates in the environment for weeks without detection.

- **Q18.9.1:** How would you investigate what logging was missing?
- **Q18.9.2:** What logging and alerting would you add?
- **Q18.9.3:** How would you improve detection coverage?

**Q18.10 [S] (Scenario)** An authorization-service outage grants unauthorized access because the application fails open.

- **Q18.10.1:** How would you investigate the failure mode?
- **Q18.10.2:** What would you fix?
- **Q18.10.3:** What compensating controls would you add so the same failure cannot recur?

**Q18.11 [S] (Scenario)** Security scanners produce hundreds of findings, and teams ignore them.

- **Q18.11.1:** How would you prioritize the findings?
- **Q18.11.2:** What would you fix first?
- **Q18.11.3:** How would you reduce noise without missing real risk?

**Q18.12 [S] (Scenario)** A legacy application cannot be patched quickly and processes sensitive data.

- **Q18.12.1:** How would you mitigate the risk in the interim?
- **Q18.12.2:** What compensating controls would you add?
- **Q18.12.3:** How would you modernize it over time?

**Q18.13 [S] (Scenario)** A multi-tenant query returns another tenant's data under specific conditions.

- **Q18.13.1:** How would you investigate the failure?
- **Q18.13.2:** What controls would you add?
- **Q18.13.3:** How would you test for cross-tenant leakage across the platform?

**Q18.14 [S] (Scenario)** An attacker publishes a malicious artifact through the CI/CD pipeline.

- **Q18.14.1:** How would you detect it?
- **Q18.14.2:** What would you contain?
- **Q18.14.3:** How would you redesign the pipeline to prevent recurrence?

**Q18.15 [S] (Scenario)** A system uses deprecated cryptographic algorithms that must be migrated.

- **Q18.15.1:** How would you plan the migration?
- **Q18.15.2:** What would you change first?
- **Q18.15.3:** How would you validate the migration without disrupting users?

**Q18.16 [L] (Scenario)** An organization wants to move beyond checklist security toward measurable risk reduction.

- **Q18.16.1:** How would you measure risk reduction?
- **Q18.16.2:** What would you prioritize?
- **Q18.16.3:** How would you build a sustainable program?

**Q18.17 [L] (Scenario)** You must build a risk-based verification program for applications across the enterprise.

- **Q18.17.1:** What would the program require from each application?
- **Q18.17.2:** How would you sequence adoption?
- **Q18.17.3:** How would you handle applications that cannot meet the requirements on the standard timeline?

**Q18.18 [L] (Scenario)** Security controls add substantial latency to every request.

- **Q18.18.1:** How would you preserve enforcement while redesigning policy, key, and logging dependencies?
- **Q18.18.2:** What would you change?
- **Q18.18.3:** How would you explain the trade-off to product and security stakeholders?

**Q18.19 [L] (Scenario)** Hundreds of services implement authorization differently.

- **Q18.19.1:** Which controls should become platform capabilities, and which decisions must remain domain-owned?
- **Q18.19.2:** What would you do first?
- **Q18.19.3:** How would you measure the impact?

**Q18.20 [L] (Scenario)** A multi-tenant SaaS platform needs stronger isolation for a regulated customer.

- **Q18.20.1:** Which identity, data, key, compute, and audit boundaries would you evaluate?
- **Q18.20.2:** What would you design?
- **Q18.20.3:** How would you sequence the work without affecting other tenants?

**Q18.21 [L] (Scenario)** A supply-chain incident affects a widely used package across the portfolio.

- **Q18.21.1:** How would inventory, ownership, containment, and coordinated recovery operate?
- **Q18.21.2:** What would you do?
- **Q18.21.3:** How would you communicate progress to stakeholders?

**Q18.22 [L] (Scenario)** Teams disable pipeline security checks because they are slow and noisy.

- **Q18.22.1:** How would you improve signal, feedback speed, exception handling, and ownership?
- **Q18.22.2:** What would you change?
- **Q18.22.3:** How would you measure whether the changes improved the situation?

**Q18.23 [L] (Scenario)** A central authorization platform becomes unavailable.

- **Q18.23.1:** Which decisions can be cached or enforced locally without creating unsafe fail-open behavior?
- **Q18.23.2:** What would you design?
- **Q18.23.3:** How would you test the degraded-mode behavior?

**Q18.24 [A] (Scenario)** You must build a secure ASP.NET Core platform that many teams will build on.

- **Q18.24.1:** What would the platform provide, and what would it require?
- **Q18.24.2:** How would you handle teams that need to deviate?
- **Q18.24.3:** How would you measure whether the platform is improving security outcomes?

**Q18.25 [A] (Scenario)** You must govern application security across an enterprise with many teams, applications, and regulatory requirements.

- **Q18.25.1:** What would you standardize, and what would you leave to teams?
- **Q18.25.2:** How would you handle regulated applications with stricter requirements?
- **Q18.25.3:** How would you measure program effectiveness across the enterprise?

---

*End of question bank.*