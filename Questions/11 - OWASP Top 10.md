# OWASP Top 10:2025 — Interview Question Bank (Revised)

**Purpose:** A curated interview bank covering the OWASP Top 10:2025, application-security fundamentals, secure implementation, and the reasoning needed to design, review, test, and operate secure systems. Questions progress from fundamentals to senior, lead, and architect-level judgment. They focus on identifying security boundaries, understanding failure modes, choosing proportionate controls, and verifying that those controls work.

**How to use:** Difficulty markers indicate expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. **Scenario** questions provide a concrete engineering situation; **Code** questions require the candidate to reason about the shown code. Discussion bullets are selective prompts, not mandatory sub-questions. Use the bank as an interview aid, not as a substitute for application-specific threat modeling or a verification standard.

**Scope note:** The OWASP Top 10 is an awareness document, not a complete security standard or proof of compliance. Use OWASP ASVS for verifiable security requirements and the Web Security Testing Guide for testing guidance. This bank covers adjacent API, cloud-native, and ASP.NET Core controls where they help operationalize the Top 10; it does not attempt to replace dedicated identity/OAuth or .NET internals banks.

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
9. [A07: Authentication Failures](#9-a07-authentication-failures)
10. [A08: Software or Data Integrity Failures](#10-a08-software-or-data-integrity-failures)
11. [A09: Security Logging & Alerting Failures](#11-a09-security-logging--alerting-failures)
12. [A10: Mishandling of Exceptional Conditions](#12-a10-mishandling-of-exceptional-conditions)
13. [Cross-Cutting Controls & Implementation](#13-cross-cutting-controls--implementation)
14. [API & Cloud-Native Security](#14-api--cloud-native-security)
15. [Security Testing, Governance & Risk Prioritization](#15-security-testing-governance--risk-prioritization)
16. [.NET / ASP.NET Core Security Controls](#16-net--aspnet-core-security-controls)
17. [Code Reading & Debugging](#17-code-reading--debugging)
18. [Scenario-Based Interviews](#18-scenario-based-interviews)

---

## 1. Security Fundamentals & Risk

### Foundations

### Q1.1 [J] — CIA Triad
**What are confidentiality, integrity, and availability, and how can each be affected in a web application?**

- Give one realistic example of a failure of each property.

### Q1.2 [J] — Threats, Vulnerabilities, and Exploits
**How do a threat, a vulnerability, an exploit, and a security incident differ?**

- Explain how a vulnerability can exist without being exploited, and how an exploit can lead to an incident.

### Q1.3 [J] — Attack Surface and Trust Boundaries
**What is an application’s attack surface, and what is a trust boundary?**

- Identify boundaries in a browser-to-API-to-database or service-to-service flow.

### Q1.4 [M] — Risk Assessment
**How do likelihood, impact, exposure, and existing controls contribute to a risk assessment?**

- Explain why severity scores alone do not fully determine remediation order.

### Q1.5 [M] — Defense in Depth
**How would you apply defense in depth to protect a sensitive API operation?**

- Explain why multiple controls should not all depend on the same assumption or trust boundary.

### Q1.6 [M] — Least Privilege and Deny by Default
**How do least privilege and deny-by-default differ, and how do they reinforce one another?**

- Give examples for user permissions, service identities, and network access.

### Q1.7 [S] — Risk Category vs. Vulnerability
**How does a broad risk category differ from a specific vulnerability, and why does that distinction matter when assigning remediation?**

- Explain how one design weakness can create many findings and how one finding can span multiple risk categories.

### Q1.8 [S] — Security Requirements and Evidence
**What evidence would you require before concluding that a security control is effective?**

- Distinguish policy documentation, implementation evidence, test results, runtime telemetry, and independent verification.

### Q1.9 [L] (Scenario) — Building a Security Program
**Scenario:** An organization wants to use the OWASP Top 10 as the foundation of its application-security program.

**Question:** What additional practices would you introduce, and how would you prevent the Top 10 from becoming a checkbox exercise?

- Consider threat modeling, measurable security requirements, code review, automated tests, penetration testing, incident learning, risk ownership, and exception expiry.

---

## 2. OWASP Top 10:2025 Overview

### Q2.1 [J] — Purpose and Scope
**What is the OWASP Top 10, who maintains it, and what problem is it intended to solve?**

- What should teams not infer from a clean scan or from the absence of a listed category?

### Q2.2 [J] — 2025 Categories
**Name the ten OWASP Top 10:2025 categories in order.**

- Explain why the labels describe broad risk areas rather than mutually exclusive vulnerability classes.

### Q2.3 [M] — Changes from 2021
**What are the material changes between OWASP Top 10:2021 and OWASP Top 10:2025, and what do they indicate about the scope of application security?**

- Discuss the broader supply-chain category, the new exceptional-conditions category, and the consolidation or reorganization of existing risks.

### Q2.4 [M] — Applying the Top 10
**How should a team use the Top 10 during development, assessment, and remediation—and what should it use for more complete verification?**

- Distinguish awareness guidance from testable requirements and testing methodology.

### Q2.5 [S] — Top 10, ASVS, and WSTG
**How do the OWASP Top 10, Application Security Verification Standard (ASVS), and Web Security Testing Guide (WSTG) complement one another?**

- When would you turn a risk category into an explicit requirement and a repeatable test?

### Q2.6 [S] (Scenario) — Scanner Results Mistaken for Assurance
**Scenario:** A team claims its application is secure because the dynamic scanner reports no Top 10 findings.

**Question:** How would you challenge that conclusion and establish a defensible assurance argument?

- What evidence would you request for business logic, authorization, design-level abuse, production configuration, and untested attack paths?

### Q2.7 [L] (Scenario) — Risk Mapping
**Scenario:** You must map the Top 10 to threats and controls for a multi-tenant application that processes sensitive data.

**Question:** How would you establish traceability from threat to requirement, implementation, test, owner, and residual risk?

- How would you keep the mapping current as architecture and dependencies change?

---

## 3. A01: Broken Access Control

### Fundamentals and Authorization Design

### Q3.1 [J] — Authentication vs. Authorization
**What is Broken Access Control, and how is it different from an authentication failure?**

- Explain why proving who a caller is does not establish what that caller may do.

### Q3.2 [J] — IDOR / BOLA
**What is an Insecure Direct Object Reference (IDOR), often discussed as Broken Object Level Authorization (BOLA) in APIs?**

- Give an example involving a user changing an object identifier in a request.

### Q3.3 [M] — Privilege Escalation
**What is the difference between horizontal and vertical privilege escalation?**

- Provide an example involving another user’s record and an administrator-only action.

### Q3.4 [M] — Function- and Property-Level Authorization
**How do object-level, function-level, and property-level authorization differ?**

- Explain why hiding a button or omitting a field in the UI is not sufficient enforcement.

### Q3.5 [M] — Tenant Isolation
**How should an application establish and enforce a tenant boundary when handling a request?**

- Which request values may be treated as selectors, and which must be independently authorized or derived from trusted identity context?

### Q3.6 [M] — CSRF and Access Control
**What is cross-site request forgery (CSRF), and why is it not the same vulnerability as broken authorization?**

- Explain why CSRF defenses depend on the authentication mechanism and browser behavior, and why they do not replace authorization.

### Q3.7 [S] — Workflow and Route Bypass
**How can alternate routes, HTTP methods, workflow-state transitions, or inconsistent canonicalization bypass access controls?**

- What should be tested beyond the main UI path?

### Q3.8 [S] — Resource and Property Authorization
**Where should resource-level and property-level authorization be enforced in a service, and how would you make omission less likely?**

- Discuss authorization near the data operation, explicit update contracts, shared policy mechanisms, and defense-in-depth database constraints where appropriate.

### Q3.9 [S] — SSRF and Network Boundaries
**What is server-side request forgery (SSRF), and why can it be particularly damaging in cloud environments?**

- Consider redirects, DNS resolution and rebinding, internal services, cloud metadata endpoints, and the limits of validating a URL string once.

### Q3.10 [S] — SSRF Mitigation
**How would you design outbound-request controls for a URL-preview or webhook feature?**

- Discuss protocol and destination allowlists, validation after DNS resolution, redirect handling, address-range checks, connection-time validation, egress filtering, timeouts, and response-size limits.

### Scenarios

### Q3.11 [S] (Scenario) — Cross-User Record Access
**Scenario:** A user changes `/api/orders/123` to `/api/orders/124` and receives another customer’s order.

**Question:** How would you locate and fix the missing authorization boundary, then prove the defect is not present on similar endpoints?

- Consider ownership checks, tenant scoping, list/detail/update/download paths, and regression tests with two identities.

### Q3.12 [S] (Scenario) — Hidden Administrator Endpoint
**Scenario:** An administrator endpoint is not linked from the UI, but ordinary users can call it directly.

**Question:** What control is missing, and how would you audit other actions for the same problem?

- Consider route inventories, policy coverage, negative tests, and privileged-operation telemetry.

### Q3.13 [S] (Scenario) — Untrusted Tenant Header
**Scenario:** Every query trusts `X-Tenant-Id` supplied by the caller.

**Question:** How would you redesign tenant resolution and make cross-tenant access structurally difficult?

- What defense-in-depth controls and automated tests would you use?

### Q3.14 [S] (Scenario) — Unprotected File Download
**Scenario:** A download endpoint checks that the caller is signed in but never verifies access to the requested file.

**Question:** Where should authorization occur, and how would you redesign file identification and delivery?

- Include guessed identifiers, object ownership, storage isolation, short-lived download links, and logging without leaking file contents.

### Q3.15 [L] (Scenario) — Authorization Platform
**Scenario:** Multiple services implement authorization differently across a multi-tenant estate.

**Question:** Which primitives and defaults would you centralize, which business decisions must remain domain-owned, and how would you audit a decision?

### Q3.16 [A] (Scenario) — Governance and Drift
**Scenario:** A service has drifted from the organization’s access-control standard without anyone noticing.

**Question:** How would you establish platform-level defaults, continuous verification, exception handling, and drift detection without making a central policy engine a single point of failure?

---

## 4. A02: Security Misconfiguration

### Fundamentals and Platform Hardening

### Q4.1 [J] — Misconfiguration
**What is Security Misconfiguration, and what are common application, server, cloud, and container examples?**

### Q4.2 [J] — Defaults and Debugging
**Why are default credentials, debug features, verbose errors, and unnecessary services risky in production?**

- What should be exposed to the user versus retained in protected diagnostics?

### Q4.3 [M] — Security Headers
**Which browser security headers would you consider for a web application, and what does each one contribute?**

- Include Content Security Policy, HSTS, framing protection, MIME-sniffing protection, and an appropriate Referrer Policy; explain that header selection depends on the application.

### Q4.4 [M] — CORS and Cookies
**What do CORS and cookie attributes protect, and what security assumptions are commonly misunderstood?**

- Explain why CORS is not authentication or authorization, and why credentialed cross-origin access requires a narrowly configured origin policy.

### Q4.5 [S] — Reverse Proxies and Host Headers
**How can trusting forwarded headers or an unvalidated Host header create security problems?**

- Discuss trusted proxy configuration, URL generation, host-based password-reset links, redirects, and cache poisoning risks where applicable.

### Q4.6 [S] — Sensitive Responses and Caching
**How would you prevent sensitive responses from being stored in browser, proxy, or shared caches when that is not appropriate?**

- Explain how cache directives should be chosen based on the data and required behavior, rather than applied blindly to every response.

### Q4.7 [S] — Upload and Request Limits
**How are request-size, upload, decompression, and parser limits security controls?**

- Consider limits at the edge and application, content inspection, storage outside the web root, and safe handling of oversized requests.

### Q4.8 [S] — Cloud and Container Configuration
**Which IAM, object-storage, container, and orchestrator settings most strongly affect application security?**

- Consider public-access blocks, workload permissions, non-root execution, read-only filesystems, capabilities, secret exposure, network policies, and admission controls.

### Q4.9 [S] — Configuration as Code and Drift
**How would you create a repeatable hardening baseline and detect configuration drift across environments?**

- How would you handle legitimate exceptions without silently weakening the baseline?

### Scenarios

### Q4.10 [S] (Scenario) — Production Stack Traces
**Scenario:** Production responses expose stack traces, framework details, and internal paths after an exception.

**Question:** Which application and deployment controls would you change, and how would you verify that debug behavior cannot be enabled accidentally?

### Q4.11 [S] (Scenario) — Credentialed CORS
**Scenario:** A browser application needs cross-origin cookie-based access, but the API currently uses a wildcard origin policy.

**Question:** How would you assess whether the current policy is exploitable, define the intended origins, and test the corrected configuration?

### Q4.12 [S] (Scenario) — Public Storage Regression
**Scenario:** A deployment change makes a bucket containing sensitive exports publicly readable.

**Question:** How would you contain the exposure, identify affected objects and access, and prevent the infrastructure change from recurring?

### Q4.13 [L] (Scenario) — Platform Baseline
**Scenario:** Teams deploy applications with inconsistent security settings.

**Question:** What baseline would you enforce through templates, infrastructure policy, deployment checks, and runtime monitoring, and how would you govern deviations?

---

## 5. A03: Software Supply Chain Failures

### Dependencies and Build Trust

### Q5.1 [J] — Supply-Chain Scope
**What is a software supply-chain failure, and how does it extend beyond using a library with a known vulnerability?**

- Include source code, developer tooling, build systems, package registries, CI/CD identities, artifacts, and update channels.

### Q5.2 [J] — Dependency Inventory
**What are direct and transitive dependencies, and why must both be tracked?**

### Q5.3 [M] — SBOM and SCA
**What is a Software Bill of Materials (SBOM), and how does Software Composition Analysis (SCA) differ from static application security testing?**

- What can an SBOM establish, and what can it not prove about exploitability or artifact integrity?

### Q5.4 [M] — Trusted Package Sources
**What are dependency confusion and typosquatting, and what repository and package-management controls mitigate them?**

- Discuss namespace ownership, source mapping, lockfiles, package review, and private-feed policy.

### Q5.5 [S] — Build Isolation and Provenance
**What makes a build reproducible or hermetic, and what evidence does build provenance provide?**

- Distinguish an artifact checksum, a cryptographic signature, provenance, and a verified build process.

### Q5.6 [S] — Artifact Promotion
**Why is promoting the same immutable artifact across environments generally safer than rebuilding independently for each environment?**

- What must remain externalized as environment configuration, and what checks should occur at promotion time?

### Q5.7 [S] — CI/CD Identity and Separation of Duties
**How would you protect build and deployment pipelines against compromised tokens, over-privileged runners, and a single person pushing unreviewed changes to production?**

- Consider short-lived workload credentials, approval separation, protected branches, isolated runners, scoped secrets, and tamper-evident audit trails.

### Q5.8 [S] — Vulnerability Prioritization
**How would you prioritize a vulnerable or unsupported dependency when exploitability, reachability, exposure, and patch availability differ?**

- How should teams document compensating controls and the deadline or trigger for reassessment?

### Scenarios

### Q5.9 [S] (Scenario) — Critical Dependency Without a Patch
**Scenario:** A critical dependency has a published vulnerability, but no compatible patch is available.

**Question:** How would you estimate actual risk, reduce exposure, monitor for exploitation, and decide when replacement or isolation is necessary?

### Q5.10 [S] (Scenario) — Unexpected Transitive Dependency
**Scenario:** A package appears in a production artifact, but no team can explain why it is included.

**Question:** How would you trace the dependency, determine whether it is needed, and remove it safely if appropriate?

### Q5.11 [S] (Scenario) — Malicious Package or Pipeline Credential
**Scenario:** A package under a trusted name or a stolen CI token is suspected of introducing a malicious artifact.

**Question:** How would you identify affected builds and deployments, contain publication and promotion, verify artifact provenance, and recover trust?

### Q5.12 [S] (Scenario) — Enterprise Program
**Scenario:** You are establishing supply-chain controls for hundreds of repositories and services.

**Question:** Which controls would you standardize, which metrics would demonstrate risk reduction, and how would you coordinate a portfolio-wide incident?

---

## 6. A04: Cryptographic Failures

### Fundamentals and Lifecycle

### Q6.1 [J] — Sensitive Data and Cryptographic Goals
**What is a cryptographic failure, and how should data classification influence protection requirements?**

- Distinguish confidentiality, integrity, authenticity, and non-repudiation where applicable.

### Q6.2 [J] — Data in Transit and at Rest
**What is the difference between protecting data in transit and data at rest, and what threats remain after encryption?**

### Q6.3 [M] — Password Storage
**Why should passwords normally be stored using a dedicated password-hashing scheme instead of reversible encryption or a fast general-purpose hash?**

- What roles do unique salts and configurable work factors play?

### Q6.4 [M] — Algorithm Selection
**How would you identify weak or obsolete cryptographic choices, and how would you choose a modern construction without inventing your own cryptography?**

### Q6.5 [S] — Authenticated Encryption and Nonces
**What does authenticated encryption provide, and why can nonce or IV misuse undermine security even when a strong cipher is selected?**

- Explain why nonce requirements differ by algorithm and why reuse must be assessed against the selected construction.

### Q6.6 [S] — Key Management
**How would you design key generation, access, storage, rotation, revocation, backup, and recovery over the full key lifecycle?**

- Explain separation of duties, key hierarchy, envelope encryption, and the role of a KMS or HSM.

### Q6.7 [S] — TLS and Certificate Validation
**What does TLS protect, and what security checks are lost if certificate or hostname validation is disabled?**

### Q6.8 [S] — Constant-Time Operations and Secure Randomness
**When are cryptographically secure randomness and constant-time comparisons relevant, and what can go wrong if ordinary pseudo-randomness or timing-sensitive comparisons are used?**

### Q6.9 [S] — Crypto Agility and Deletion
**What are cryptographic agility and cryptographic deletion, and what operational dependencies can make them difficult?**

- Consider data re-encryption, key versions, backups, replicas, retention obligations, and region-specific controls.

### Scenarios

### Q6.10 [S] (Scenario) — Reversible Passwords
**Scenario:** Support staff can retrieve user passwords because they are stored with reversible encryption.

**Question:** How would you redesign password storage and account recovery, and how would you migrate existing accounts safely?

- Do not imply that the server can transform an existing reversible ciphertext into a password hash without the user’s plaintext; discuss migration at authentication or a reset strategy.

### Q6.11 [S] (Scenario) — Key Stored Beside Backup
**Scenario:** A database backup is encrypted, but its decryption key is stored in the same repository and access boundary.

**Question:** What trust boundaries must change, and how would you test restore capability without exposing the key?

### Q6.12 [S] (Scenario) — Signing Key Exposure
**Scenario:** A production signing key is found in source-control history.

**Question:** How would you determine what it signs, revoke or replace trust safely, investigate prior use, and prevent recurrence?

### Q6.13 [L] / [A] (Scenario) — Cryptographic Standardization
**Scenario:** A regulated platform uses multiple algorithms and key-management approaches across regions.

**Question:** How would you establish approved patterns, transition legacy data and keys, meet audit requirements, and manage regional availability and recovery?

---

## 7. A05: Injection

### Interpreter Boundaries

### Q7.1 [J] — Injection Fundamentals
**What is injection, and why does it occur when data is interpreted as part of a command or executable expression?**

- Give examples involving SQL, HTML/JavaScript, operating-system commands, LDAP, and templates.

### Q7.2 [J] — SQL Injection
**How does SQL injection occur, and how do parameterized queries prevent untrusted data from changing query structure?**

### Q7.3 [J] — Cross-Site Scripting
**What is cross-site scripting (XSS), and how does its execution context differ from SQL injection?**

### Q7.4 [M] — Dynamic Queries
**How can an application safely support dynamic sorting, filtering, and query composition when SQL parameters cannot represent identifiers such as column names?**

- Distinguish values that can be parameterized from query structure that must come from a fixed allowlist or trusted query builder.

### Q7.5 [M] — NoSQL, LDAP, Command, and Expression Injection
**How do injection risks differ across database query languages, directory filters, shell commands, and expression evaluators?**

- Why is escaping for one interpreter not a general-purpose defense for another?

### Q7.6 [M] — Output Encoding and Sanitization
**What is context-aware output encoding, and when is HTML sanitization required instead?**

- Explain the difference between displaying untrusted text and intentionally allowing a restricted subset of HTML.

### Q7.7 [S] — Stored, Reflected, DOM-Based, and Second-Order Injection
**How do stored, reflected, DOM-based, and second-order injection differ, and where should prevention occur?**

### Q7.8 [S] — Templates, Headers, and Logs
**How can template injection, HTTP header injection, and log injection arise, and what context-appropriate controls prevent them?**

### Q7.9 [S] — Validation, Canonicalization, and CSP
**How should input validation and canonicalization complement output handling, and what role does Content Security Policy play in XSS defense?**

- Why are input filters and CSP not substitutes for context-safe rendering?

### Q7.10 [S] — External Processes and Rich Text
**How would you safely invoke an external process and safely support user-authored rich text?**

- Consider avoiding a shell, passing arguments separately, allowlisting operations, resource limits, vetted HTML sanitizers, and safe rendering contexts.

### Scenarios

### Q7.11 [S] (Scenario) — Quote Escaping in SQL
**Scenario:** A developer escapes apostrophes before concatenating user input into a SQL statement.

**Question:** Why is this fragile, and how would you replace the pattern and find similar queries across the codebase?

### Q7.12 [S] (Scenario) — Untrusted Filename Passed to a Process
**Scenario:** An API passes a user-supplied filename to a shell command.

**Question:** How would you eliminate or constrain the interpreter boundary, validate the allowed operation, and limit the external process’s privileges and resources?

### Q7.13 [S] (Scenario) — Raw HTML Rendering
**Scenario:** A Razor page renders user content as raw HTML, although other pages rely on automatic encoding.

**Question:** How would you determine whether to render plain text, sanitize a restricted HTML subset, or redesign the feature?

### Q7.14 [S] (Scenario) — Canonicalization Bypass
**Scenario:** An allowlist rejects obvious payloads but accepts a bypass involving alternate encodings or Unicode normalization.

**Question:** At which boundary should input be decoded or canonicalized, and how would you ensure validation is applied to the representation actually consumed?

### Q7.15 [L] / [A] (Scenario) — Secure Interpreter Use
**Scenario:** Several teams use different databases, templates, and process APIs.

**Question:** Which safe abstractions, framework defaults, static checks, and exception processes would you establish, and how would you measure adoption and defect recurrence?

---

## 8. A06: Insecure Design

### Design Reasoning

### Q8.1 [J] — Insecure Design vs. Implementation Bug
**What is Insecure Design, and how does it differ from implementing a sound security requirement incorrectly?**

### Q8.2 [J] — Abuse Cases
**How do use cases, misuse cases, and abuse cases differ, and how can they expose missing controls before code exists?**

### Q8.3 [M] — Threat Modeling
**What is threat modeling, when should it be performed, and what useful outputs should it produce?**

- Discuss assets, trust boundaries, attacker goals, threat scenarios, mitigations, owners, and residual risks.

### Q8.4 [M] — Security Requirements and Invariants
**How do security requirements and security invariants differ from general quality goals, and how would you make them testable?**

- Give an example such as “a coupon is redeemed at most once” or “a tenant can never read another tenant’s data.”

### Q8.5 [S] — Business Logic and Economic Abuse
**How would you identify and constrain business-logic abuse, economic abuse, and resource-exhaustion abuse?**

- Consider quotas, budgets, cost ceilings, rate limits, transaction value limits, and fraud signals.

### Q8.6 [S] — State Transitions and Concurrency
**How should a system enforce valid state transitions when requests may be repeated or processed concurrently?**

- Discuss atomicity, database constraints, optimistic concurrency, idempotency keys, and reconciliation.

### Q8.7 [S] — Fail-Secure Design
**How should a system behave when a security dependency is unavailable, and how do you choose between denying, using a bounded cached decision, or another degraded mode?**

- Make the answer depend on the sensitivity, freshness requirements, and revocability of the decision—not on availability alone.

### Scenarios

### Q8.8 [S] (Scenario) — Concurrent Coupon Redemption
**Scenario:** A coupon is validated for two requests at the same time, and both requests redeem it successfully.

**Question:** What invariant was not enforced atomically, and how would you implement and test the redemption so concurrency cannot violate it?

### Q8.9 [S] (Scenario) — High-Entropy Reset Code Without Limits
**Scenario:** A password-reset code has sufficient entropy but the endpoint permits unlimited attempts.

**Question:** Which abuse controls are missing, and how would you apply rate limits, expiry, single use, and monitoring without creating an easy denial-of-service path against legitimate users?

### Q8.10 [S] (Scenario) — Ambiguous Payment Outcome
**Scenario:** A payment request times out after the downstream provider may have accepted it; a retry could charge the customer twice.

**Question:** How would idempotency, durable transaction state, provider reconciliation, and operational recovery work together?

### Q8.11 [L] (Scenario) — Threat Modeling in the Lifecycle
**Scenario:** Teams consider threat modeling too heavyweight to perform consistently.

**Question:** How would you risk-tier the process, integrate it into architecture and change reviews, and measure whether it discovers actionable risks?

### Q8.12 [A] (Scenario) — High-Value System Design
**Scenario:** You are designing a system with sensitive data, financial actions, and multiple trust boundaries.

**Question:** Which invariants, abuse cases, failure modes, and evidence requirements would you define before implementation, and how would you verify them at design and runtime?

---

## 9. A07: Authentication Failures

### Authentication and Session Fundamentals

### Q9.1 [J] — Authentication Failure
**What is an authentication failure, and what are common causes involving credentials, recovery, sessions, or identity verification?**

### Q9.2 [M] — Credential Attacks and Enumeration
**How do brute force, credential stuffing, password spraying, and user enumeration differ?**

- Which controls help each attack, and why is IP-only rate limiting often insufficient?

### Q9.3 [M] — MFA
**What threats does multi-factor authentication reduce, and which attacks can still succeed against MFA-protected accounts?**

- Consider phishing-resistant methods, push fatigue, recovery paths, and stolen sessions.

### Q9.4 [M] — Password and Recovery Design
**What makes a secure password-reset or account-recovery process, beyond choosing a high-entropy token?**

- Discuss single use, expiry, rate limiting, delivery-channel risk, identity proofing, session revocation, and user notification.

### Q9.5 [S] — Session Security
**How would you prevent session fixation and decide when to rotate, expire, or revoke sessions?**

- Consider login, privilege changes, password reset, account recovery, suspected compromise, and logout semantics.

### Q9.6 [S] — Password Hashing and Frameworks
**How would you select a password-hashing scheme and configure it over time, and why prefer a maintained identity framework over custom authentication primitives?**

### Q9.7 [S] — Adaptive Defense and Step-Up Authentication
**How would you combine rate limiting, risk signals, anomaly detection, and step-up authentication without relying on a single brittle signal?**

### Q9.8 [S] — Federated Login and Token Replay
**What risks arise in federated login, account linking, refresh-token handling, and replay of bearer credentials?**

- Distinguish token replay from replay of a business transaction, and explain where revocation and sender-constraining may help.

### Q9.9 [S] — Authentication Dependency Failure
**How should an application behave when its identity provider or authentication dependency is unavailable?**

- Discuss existing sessions, new logins, cached validation material, emergency access, and the risk of extending trust beyond its intended lifetime.

### Scenarios

### Q9.10 [S] (Scenario) — Distributed Credential Stuffing
**Scenario:** Credential-stuffing traffic is distributed across thousands of IP addresses, while aggressive throttling also blocks legitimate users.

**Question:** How would you combine identity-, device-, behavior-, and network-based signals, and how would you measure both attack resistance and user impact?

### Q9.11 [S] (Scenario) — Password Change Leaves Sessions Active
**Scenario:** A user changes a password, but sessions and refresh tokens on other devices remain usable.

**Question:** How should revocation behavior depend on the reason for the change, and how would you make the behavior consistent across applications and token types?

### Q9.12 [L] / [A] (Scenario) — Authentication Governance
**Scenario:** Many applications use different login, recovery, MFA, and session-expiry rules.

**Question:** What would you standardize in a shared identity platform, what remains application-specific, and how would you verify compliance without preventing justified exceptions?

---

## 10. A08: Software or Data Integrity Failures

### Integrity and Trust Boundaries

### Q10.1 [J] — Integrity Failure
**What is a software or data integrity failure, and how does it differ from a confidentiality failure?**

### Q10.2 [J] — Unsigned Updates and Untrusted Scripts
**Why must software updates, plugins, scripts, and other executable content come from trusted sources and be verified appropriately?**

### Q10.3 [M] — Deserialization
**What makes deserialization unsafe, and why does the risk depend on the serializer, type-handling features, input trust, and resulting object behavior?**

- Distinguish parsing untrusted JSON into a fixed data model from allowing input to choose arbitrary runtime types.

### Q10.4 [M] — Overposting and Mass Assignment
**What are overposting and mass assignment, and how can request contracts prevent client-controlled updates to server-owned fields?**

### Q10.5 [S] — Artifact Integrity
**What do checksums, digital signatures, attestations, and provenance each establish, and what must be trusted for verification to be meaningful?**

### Q10.6 [S] — Signed State and Replay
**What security properties can signed client-side state provide, and why does signing alone not prevent replay or make client-supplied claims automatically authorized?**

### Q10.7 [S] — Third-Party JavaScript and SRI
**What risks arise from third-party JavaScript, and how do Subresource Integrity (SRI), CSP, dependency minimization, and isolation complement one another?**

### Q10.8 [S] — Trusted Update Channels
**How would you verify an update and protect against rollback, freeze, or downgrade attacks as well as unauthorized modification?**

### Scenarios

### Q10.9 [S] (Scenario) — Arbitrary Runtime Types
**Scenario:** An API accepts serialized data that allows the sender to choose arbitrary runtime types.

**Question:** How would you determine whether the serializer can instantiate dangerous types, replace the design with an explicit contract, and search for similar patterns elsewhere?

### Q10.10 [S] (Scenario) — Client-Bound Administrative Field
**Scenario:** A request DTO accepts an `IsAdmin` field that the UI never displays, and the server maps the entire request into a persisted entity.

**Question:** How would explicit request models and server-controlled updates fix the issue, and how would you test for overposting systematically?

### Q10.11 [S] (Scenario) — Compromised Third-Party Script
**Scenario:** A vendor-hosted script changes upstream and begins collecting information from the application page.

**Question:** How would you contain the exposure, determine which pages and users were affected, and choose suitable integrity, isolation, and vendor-governance controls?

### Q10.12 [L] / [A] (Scenario) — Integrity Across Vendors
**Scenario:** A distributed product consumes artifacts and data from multiple vendors and internal pipelines.

**Question:** What would you verify at each trust boundary, how would you handle a vendor that cannot meet the standard, and how would you balance verification cost against risk?

---

## 11. A09: Security Logging & Alerting Failures

### Useful and Safe Telemetry

### Q11.1 [J] — Security Events
**Which authentication, authorization, administrative, and high-value business events should be logged, and what purpose should each log serve?**

### Q11.2 [J] — Sensitive Data in Logs
**Which data should generally not be logged, and how would you prevent credentials, bearer tokens, secrets, and unnecessary personal data from entering logs?**

### Q11.3 [M] — Structured Logs and Correlation
**What do structured logging, correlation identifiers, and consistent event schemas contribute to incident investigation?**

- Why should client-supplied correlation values be validated or treated as untrusted metadata?

### Q11.4 [M] — Log Integrity and Access
**How would you protect logs against unauthorized reading, modification, and deletion?**

### Q11.5 [S] — Audit vs. Operational Logs
**When should audit records be separated from operational diagnostics, and what integrity, retention, access, and privacy requirements apply to each?**

### Q11.6 [S] — Alert Quality and Detection Coverage
**How would you design actionable security alerts and measure detection coverage, false positives, time to detect, and time to respond?**

### Q11.7 [S] — Pipeline Failure and Resilience
**How should a service detect dropped, delayed, or unavailable log delivery, and how should it behave when required audit events cannot be durably recorded?**

- The answer should distinguish audit-critical actions from ordinary telemetry and make the business/security trade-off explicit.

### Scenarios

### Q11.8 [S] (Scenario) — Account Takeover Without Useful Logs
**Scenario:** An account takeover is discovered, but logs record only HTTP status codes.

**Question:** What event context would you add to investigate and detect similar activity while minimizing sensitive data collection?

### Q11.9 [S] (Scenario) — Secrets Exposed in Logs
**Scenario:** Production logs contain bearer tokens, passwords, and personal data.

**Question:** How would you contain the incident, decide whether credentials must be revoked, handle retained copies, and prevent recurrence across all logging sinks?

### Q11.10 [S] (Scenario) — Forged Log Entries
**Scenario:** An attacker supplies line breaks and crafted text that make application logs appear to contain events that never occurred.

**Question:** How would structured logging, safe encoding, schema validation, and log viewer design mitigate the issue, and how would you test the fix?

### Q11.11 [S] (Scenario) — Alert Fatigue
**Scenario:** A critical alert fires thousands of times and is routinely ignored.

**Question:** How would you improve aggregation, thresholds, severity, ownership, runbooks, and feedback while ensuring that suppression does not hide a real incident?

### Q11.12 [L] / [A] (Scenario) — Enterprise Detection and Response
**Scenario:** You are designing security logging and alerting across a large platform with privacy and retention obligations.

**Question:** What would you standardize, how would you validate end-to-end event delivery, and which outcome measures would show the program is effective?

---

## 12. A10: Mishandling of Exceptional Conditions

### Failure Semantics

### Q12.1 [J] — Exceptional Conditions
**What does Mishandling of Exceptional Conditions cover, and what security failures can arise when abnormal inputs, timeouts, or internal errors are handled incorrectly?**

### Q12.2 [J] — Exceptions and Return Values
**What risks arise when a program ignores exceptions, fails to check an error result, or reports success after a failed operation?**

### Q12.3 [M] — Fail-Open vs. Fail-Closed
**What is the difference between fail-open and fail-closed behavior, and why is the appropriate choice context-dependent?**

- Explain why an authorization failure must not silently become an allow decision.

### Q12.4 [M] — Partial State and Resource Cleanup
**How can exceptions leave partial business state or leak file handles, connections, memory, or other resources?**

### Q12.5 [S] — Error Responses and Central Handling
**How should an application separate safe client errors from protected diagnostic details, and what should centralized exception handling do beyond returning a generic response?**

### Q12.6 [S] — Retries, Timeouts, and Cancellation
**How would you define retry, timeout, cancellation, rollback, and idempotency behavior for operations that cross service boundaries?**

- Why can automatic retries amplify load or duplicate side effects?

### Q12.7 [S] — Error Storms and Resource Exhaustion
**How can malformed input and repeated failures cause denial of service through CPU, memory, handles, downstream calls, or log amplification?**

### Q12.8 [S] — Fault Injection
**How do fault injection, stress testing, and concurrency testing differ, and when would you use each to validate safe failure behavior?**

### Scenarios

### Q12.9 [S] (Scenario) — Authorization Dependency Timeout
**Scenario:** An authorization service times out, and a catch-all handler grants access so users are not blocked.

**Question:** How would you redesign the failure path and test degraded-mode behavior? Under what narrowly defined conditions, if any, could a bounded cached decision be acceptable?

### Q12.10 [S] (Scenario) — Crash Leaves Partial State
**Scenario:** A process crashes after one service commits a change but before a second service records completion.

**Question:** How would you define transaction boundaries, durable state, retries, compensation, and reconciliation so recovery does not duplicate or lose effects?

### Q12.11 [S] (Scenario) — Malformed Input Exhausts Resources
**Scenario:** Repeated malformed uploads exhaust CPU, memory, and file handles until the service stops responding.

**Question:** Which parsing limits, quotas, timeouts, resource-lifetime controls, and abuse tests would you add at the edge and application layers?

### Q12.12 [L] / [A] (Scenario) — Platform Failure Semantics
**Scenario:** Services implement exception handling and retry behavior inconsistently across a distributed platform.

**Question:** Which resilience patterns and observability standards would you provide, which semantics remain domain-specific, and how would you verify the platform under partial failure?

---

## 13. Cross-Cutting Controls & Implementation

### Q13.1 [J] — Server-Side Enforcement
**Why must security-critical validation and authorization be enforced on the server even when the UI hides controls or validates input?**

### Q13.2 [J] — Validation, Encoding, and Sanitization
**How do input validation, output encoding, and sanitization differ, and when is each appropriate?**

### Q13.3 [M] — Secure Defaults
**What makes a default secure, and how should applications expose or govern exceptions to that default?**

### Q13.4 [S] — Authorization Coverage
**How would you test that authorization is consistently enforced across routes, HTTP methods, resource types, properties, background jobs, exports, and alternate workflows?**

### Q13.5 [S] — Browser Session Protections
**How do `Secure`, `HttpOnly`, and `SameSite` cookie attributes work, and what attacks do they not independently prevent?**

- Explain how cookie choices interact with CSRF defenses, cross-site workflows, HTTPS, and browser behavior.

### Q13.6 [S] — CSRF and Redirects
**How would you protect cookie-authenticated state-changing requests against CSRF and validate post-login redirects against open-redirect attacks?**

### Q13.7 [S] — Browser Storage and CSP
**What are the security trade-offs of storing credentials or tokens in browser-accessible storage, and how can CSP reduce—but not eliminate—the impact of XSS?**

### Q13.8 [S] — Baseline Hardening
**How would configuration-as-code, minimal runtime images, reduced services, and automated configuration checks reinforce one another?**

### Q13.9 [S] — Security Testing by Boundary
**How would you build a reusable test matrix across roles, tenants, resource ownership, input contexts, and dependency failure modes?**

### Q13.10 [L] / [A] (Scenario) — Browser and Application Baselines
**Scenario:** Many applications need consistent browser, cookie, redirect, and server-side security settings but have different product requirements.

**Question:** What would you standardize, how would you support safe rollout and legitimate deviations, and how would you monitor compliance over time?

---

## 14. API & Cloud-Native Security

### API Security

### Q14.1 [S] — API Authorization Model
**How would you combine object-, function-, and property-level authorization in an API, and how would you prevent mass assignment?**

### Q14.2 [S] — Resource Consumption
**How would you limit API resource consumption across page size, query complexity, uploads, concurrency, execution time, and expensive downstream operations?**

- How would you set limits based on business requirements and service capacity?

### Q14.3 [S] — Schema and Content Validation
**How should an API validate request schemas, content types, payload size, and unexpected fields without treating schema validation as a substitute for authorization?**

### Q14.4 [S] — Rate Limiting
**How do rate limits by IP, identity, tenant, operation, and resource differ, and how would you handle distributed deployments and legitimate bursts?**

### Q14.5 [S] — Inventory and Version Retirement
**How would you maintain an API inventory, identify undocumented or obsolete endpoints, and retire versions without leaving unmanaged attack surfaces?**

### Q14.6 [L] / [A] (Scenario) — API Security Standards
**Scenario:** Different teams publish APIs with inconsistent authorization, limits, schemas, and deprecation practices.

**Question:** What belongs in a shared gateway or platform capability, what must remain in service logic, and how would you detect security drift?

### Cloud-Native Security

### Q14.7 [S] — Workload Identity and IAM
**What is workload identity, why is it generally preferable to long-lived static credentials, and how would you scope cloud permissions to least privilege?**

### Q14.8 [S] — Secrets and Rotation
**How should services obtain, use, rotate, and revoke secrets without exposing them in source code, logs, images, or build output?**

### Q14.9 [S] — Network Egress and SSRF
**How do egress restrictions, metadata-service protections, network segmentation, and application-level destination checks complement one another?**

### Q14.10 [S] — Containers and Admission Policies
**Which container image, runtime, workload, and admission controls help prevent a compromised application from gaining unnecessary privileges?**

### Q14.11 [S] — Runtime Detection and Isolation
**What can runtime detection reveal that image scanning cannot, and what isolation boundaries matter in a shared cluster?**

### Q14.12 [L] / [A] (Scenario) — Multi-Tenant Cloud Platform
**Scenario:** A shared cloud-native platform must serve tenants with different sensitivity and regulatory requirements.

**Question:** How would you evaluate identity, compute, network, data, key, audit, and operational isolation, and how would you justify the cost and complexity of stronger isolation for selected tenants?

---

## 15. Security Testing, Governance & Risk Prioritization

### Verification Strategy

### Q15.1 [S] — Security Tests
**How do unit tests for security logic, integration tests, dynamic testing, penetration testing, and red-team exercises differ in purpose and evidence?**

### Q15.2 [S] — SAST, DAST, SCA, and Secret Scanning
**What does each of SAST, DAST, SCA, and secret scanning detect well, and what important classes of risk can each miss?**

### Q15.3 [S] — Fuzzing and Property-Based Testing
**How do fuzz testing and property-based testing help find security bugs, and how would you apply them to parsers, authorization rules, and stateful workflows?**

### Q15.4 [S] — Security-Focused Review
**What does a security-focused code review look for that a general maintainability review might not?**

### Q15.5 [S] — Authorization and Isolation Verification
**How would you test BOLA, cross-tenant isolation, property-level access, and alternate-route authorization beyond a few hand-written happy-path tests?**

### Q15.6 [L] / [A] (Scenario) — Pipeline Security Gates
**Scenario:** Security checks are slow and noisy, so teams regularly bypass them.

**Question:** How would you stage checks by development phase, prioritize blocking findings, make feedback faster, govern exceptions, and measure whether the controls reduce risk?

### Risk Prioritization

### Q15.7 [S] — Contextual Risk
**How would you prioritize findings using exploitability, reachability, exposure, business and data impact, asset criticality, existing controls, and remediation effort?**

### Q15.8 [S] — CVSS and Application Context
**What does CVSS communicate, and why should it not be treated as the application’s complete risk score?**

### Q15.9 [S] — Compensating Controls and Acceptance
**What makes a compensating control credible, who should accept residual risk, and how should exceptions be documented and expire?**

### Q15.10 [S] (Scenario) — Prioritizing Scanner Findings
**Scenario:** A scanner reports hundreds of findings with similar severity, including a critical issue that appears unreachable and a lower-rated issue exposed to the internet.

**Question:** How would you validate the evidence and prioritize remediation without treating current exploit sightings or static reachability results as conclusive proof?

### Q15.11 [L] / [A] (Scenario) — Enterprise Risk Program
**Scenario:** Teams need to deliver features quickly while meeting different security and regulatory obligations.

**Question:** How would you define risk appetite, assign ownership, establish minimum verification, sequence adoption, and measure meaningful risk reduction rather than scanner closure rates alone?

### Governance and Incident Readiness

### Q15.12 [S] — Security Ownership
**How should ownership be divided among application teams, platform teams, security engineering, operations, and incident response?**

### Q15.13 [S] — Identity and Secret Standards
**What governance should exist for OAuth client registration, redirect URIs, scopes, client ownership, secrets, signing keys, and emergency revocation?**

### Q15.14 [S] — Feature Security Review
**What changes should trigger a security review or updated threat model, and how would you keep the process proportional to risk?**

### Q15.15 [L] / [A] (Scenario) — Sustainable Security Governance
**Scenario:** Teams use inconsistent security terminology and repeatedly introduce patterns prohibited by organizational standards.

**Question:** How would you combine paved-road platform capabilities, policy-as-code, training, evidence-based exceptions, remediation support, and escalation to improve outcomes without relying solely on enforcement?

---

## 16. .NET / ASP.NET Core Security Controls

### Framework and Middleware

### Q16.1 [S] — Middleware Ordering
**How do authentication and authorization middleware work in ASP.NET Core, and why does middleware ordering and endpoint configuration matter?**

### Q16.2 [S] — Resource-Based Authorization
**When is `[Authorize]` insufficient by itself, and how would you implement resource-based authorization using policies or handlers?**

### Q16.3 [S] — Antiforgery and Cookies
**How does ASP.NET Core antiforgery protection work, and when is it relevant to cookie-authenticated browser requests?**

### Q16.4 [S] — DTOs and Model Validation
**How do explicit request DTOs, validation, and deliberate mapping reduce mass-assignment risk, and what must still be checked separately?**

### Q16.5 [S] — EF Core and Raw SQL
**How does EF Core parameterize normal queries, and how can developers reintroduce injection through raw SQL or dynamically constructed query fragments?**

### Q16.6 [S] — Razor Output Encoding
**How does Razor’s normal output encoding help prevent XSS, and what changes when developers emit raw HTML or use unsafe client-side DOM APIs?**

### Q16.7 [S] — Data Protection
**What does ASP.NET Core Data Protection provide, how does it differ from a general-purpose secret store or signing-key service, and what must be configured for multi-instance hosting?**

### Q16.8 [S] — HTTPS, HSTS, and Rate Limiting
**How would you configure HTTPS redirection, HSTS, and rate limiting safely behind a reverse proxy or gateway?**

### Q16.9 [S] — Exception Handling and Problem Details
**What should centralized exception handling and `ProblemDetails` provide, and how would you ensure exceptions are neither leaked to clients nor silently swallowed?**

### Q16.10 [S] — Structured Logging
**How would you use structured logging while ensuring that request headers, tokens, secrets, and sensitive payloads are not accidentally captured?**

### Scenarios

### Q16.11 [S] (Scenario) — Authorized Endpoint, Unauthorized Resource
**Scenario:** A controller uses `[Authorize]` but returns a database record based on a caller-provided ID without verifying access to that resource.

**Question:** How would you add resource-based authorization and audit comparable endpoints systematically?

### Q16.12 [S] (Scenario) — Raw SQL Fragment
**Scenario:** An EF Core query is parameterized until a developer adds a dynamic sort or filter fragment.

**Question:** Which parts should be parameters, which must be selected from an allowlist, and what code-review or analyzer rule would prevent recurrence?

### Q16.13 [S] (Scenario) — Developer Exception Page in Production
**Scenario:** Developer Exception Page middleware is enabled in a production deployment.

**Question:** How would you correct environment and middleware configuration, and what pipeline checks would prevent the configuration from returning?

### Q16.14 [S] (Scenario) — Custom Fast Password Hash
**Scenario:** A custom password hasher stores a single SHA-256 digest of each password.

**Question:** Which maintained password-hashing abstraction and supported algorithm would you use, and how would you migrate stored hashes safely when users next authenticate?

### Q16.15 [S] (Scenario) — Ephemeral Data Protection Keys
**Scenario:** A container restart invalidates protected cookies or antiforgery tokens because the Data Protection key ring is ephemeral or differs across instances.

**Question:** How would you persist and protect the key ring, coordinate it across instances, and plan rotation and recovery?

### Q16.16 [S] (Scenario) — In-Memory Rate Limiting
**Scenario:** Each application instance enforces its own in-memory rate limit, so a client can multiply the effective limit by distributing requests across instances.

**Question:** When is per-instance limiting sufficient, and when is gateway- or distributed coordination needed? How would you prevent the limiter itself becoming a denial-of-service vector?

### Q16.17 [L] / [A] (Scenario) — Secure Application Platform
**Scenario:** Many teams build services from a shared ASP.NET Core platform.

**Question:** Which safe defaults, libraries, templates, analyzers, middleware, observability, and conformance tests would the platform provide, and how would you govern exceptions?

---

## 17. Code Reading & Debugging

For each snippet, explain what it does, identify what is demonstrably unsafe versus what depends on surrounding context, and propose a correction. Do not assume that every incomplete snippet is independently exploitable; identify the missing requirements and trust boundaries.

### Q17.1 [S] (Code) — Resource Authorization
**What security check is missing, and how would you implement and test it?**

```csharp
[Authorize]
[HttpGet("/orders/{id:int}")]
public async Task<IActionResult> GetOrder(int id)
{
    var order = await _db.Orders.FindAsync(id);
    return order is null ? NotFound() : Ok(order);
}
```

- How would you avoid revealing the existence of records the caller is not allowed to access, while keeping not-found and forbidden behavior consistent with the API’s policy?

### Q17.2 [S] (Code) — SQL Injection
**What is wrong with this query construction, and how would you correct it?**

```csharp
var sql = "SELECT * FROM Users WHERE Email = '" + email + "'";
var users = _db.Users.FromSqlRaw(sql).ToList();
```

- How would you search for similar dynamic SQL and distinguish parameterizable values from identifiers that require allowlisting?

### Q17.3 [S] (Code) — Mass Assignment
**What is risky about accepting and persisting an entity directly from the request?**

```csharp
[HttpPost("/users")]
public async Task<IActionResult> Update(User user)
{
    _db.Users.Update(user);
    await _db.SaveChangesAsync();
    return Ok();
}
```

- How would a dedicated request DTO and explicit mapping protect server-owned fields, while still enforcing resource authorization?

### Q17.4 [S] (Code) — Password Hashing
**Why is this not an appropriate password-storage scheme, and what would you use instead?**

```csharp
var hash = Convert.ToBase64String(
    SHA256.HashData(Encoding.UTF8.GetBytes(password)));
```

- Discuss an established password-hashing scheme, per-password salts, work-factor tuning, and versioned migration.

### Q17.5 [S] (Code) — Invalid CORS Policy
**What is wrong with this ASP.NET Core CORS policy, and how should the policy be expressed for a credentialed browser client?**

```csharp
app.UseCors(policy => policy
    .AllowAnyOrigin()
    .AllowCredentials()
    .AllowAnyHeader()
    .AllowAnyMethod());
```

- ASP.NET Core treats the combination of wildcard origins and credentials as invalid and returns an invalid CORS response when the policy is evaluated. Explain how to specify trusted origins and why CORS does not replace server-side authorization.

### Q17.6 [S] (Code) — Developer Exception Page
**Why is unconditional use of Developer Exception Page middleware unsafe in a production deployment?**

```csharp
app.UseDeveloperExceptionPage();
```

- How would you configure environment-specific error handling and test the deployed configuration rather than only the source code?

### Q17.7 [S] (Code) — Fail-Open Authorization
**What is the security defect in this error path, and how should dependency failure be handled?**

```csharp
try
{
    var allowed = await _authz.CheckAsync(user, resource);
    if (!allowed) return Forbid();
}
catch
{
    // Allow so users are not blocked.
}
return Ok(_data);
```

- Under what conditions, if any, might a bounded cached decision be acceptable, and what freshness and revocation risks must be considered?

### Q17.8 [S] (Code) — Cookie Security
**Which security properties are not explicitly configured in this cookie, and what else must be considered if it contains a bearer token?**

```csharp
Response.Cookies.Append("session", token, new CookieOptions
{
    SameSite = SameSiteMode.Lax
});
```

- Discuss `Secure`, `HttpOnly`, appropriate `SameSite` behavior, expiration, CSRF exposure, cookie scope, and whether a framework-managed authentication cookie is more suitable.

### Q17.9 [S] (Code) — Sensitive Logging
**What is risky about logging an Authorization header, and how would you prevent similar leaks centrally?**

```csharp
_logger.LogInformation("Authorization header: {Header}",
    Request.Headers.Authorization.ToString());
```

### Q17.10 [S] (Code) — Open Redirect
**How could this redirect be abused, and how would you validate the destination?**

```csharp
return Redirect(Request.Query["returnUrl"]);
```

- Prefer framework helpers for local URLs or use a strict allowlist of approved destinations; account for encoded and normalized forms.

### Q17.11 [S] (Code) — JSON Deserialization Semantics
**Does deserializing into `object` with `System.Text.Json` automatically instantiate arbitrary attacker-selected .NET types? Explain the actual behavior and what additional patterns would create a deserialization risk.**

```csharp
object? value = JsonSerializer.Deserialize<object>(payload);
```

- Discuss `JsonElement` behavior for `object`, explicit target types, custom converters, and polymorphic type handling. Recommend a fixed, validated contract rather than enabling arbitrary type resolution.

### Q17.12 [S] (Code) — File Upload Path
**What path-traversal and file-handling risks exist here, and what additional upload controls are required?**

```csharp
var path = Path.Combine(uploadDir, file.FileName);
await using var stream = File.Create(path);
await file.CopyToAsync(stream);
```

- Consider server-generated names, canonicalized path containment, size limits, file/content validation, malware handling where appropriate, storage outside the web root, and non-executable storage.

### Q17.13 [S] (Code) — Minimal Login Endpoint
**What important protections are not visible in this simplified login implementation, and what should be implemented by a maintained authentication system rather than custom code?**

```csharp
[HttpPost("/login")]
public async Task<IActionResult> Login(LoginRequest request)
{
    var user = await _users.FindByEmailAsync(request.Email);
    if (user is null || !Verify(request.Password, user.Hash))
        return Unauthorized();

    return Ok(GenerateToken(user));
}
```

- Discuss rate limiting, safe recovery, password-hash upgrades, session/token lifecycle, MFA where appropriate, generic external errors, audit events, and token validation requirements. Do not infer that every control must appear inside this method.

### Q17.14 [S] (Code) — Session Semantics
**What must be true before this line is safe, and why does setting a session value not, by itself, establish authenticated identity or prove session fixation has been prevented?**

```csharp
HttpContext.Session.SetString("userId", user.Id);
return Ok();
```

- Explain the distinction between application session data and an authenticated principal, and discuss session rotation or framework-managed sign-in after authentication.

### Q17.15 [S] (Code) — Swallowed Exception
**Why is silently ignoring this exception and returning success dangerous?**

```csharp
try
{
    await _service.ProcessAsync();
}
catch
{
    // Ignore.
}
return Ok();
```

- How would you decide whether to translate, retry, compensate, or propagate the failure while preserving safe diagnostics?

### Q17.16 [S] (Code) — Transfer Invariants
**The endpoint below contains no implementation. Which security and correctness invariants must be established before a transfer can be accepted, and where should they be enforced?**

```csharp
[HttpPost("/transfer")]
public async Task<IActionResult> Transfer(TransferRequest request)
{
    // Transfer implementation omitted.
    return Ok();
}
```

- Discuss authenticated actor, source-account authorization, amount and currency validation, limits, atomic state changes, idempotency, anti-replay requirements, audit trail, and reconciliation. Do not assume any single mechanism replaces all the others.

### Q17.17 [S] (Code) — Hard-Coded Key Material
**What is wrong with sourcing cryptographic key material from a string literal, and why might this byte array also be an invalid key length for the chosen algorithm?**

```csharp
var key = Encoding.UTF8.GetBytes("MySuperSecretKey1234567890");
```

- Discuss key generation, algorithm-specific key size, secret storage, rotation, and why encoding a memorable string does not make it a secure key.

### Q17.18 [S] (Code) — Untrusted Outbound URL
**What SSRF risks exist when a request-controlled URL is fetched directly, and how would you constrain the operation?**

```csharp
var content = await _httpClient.GetStringAsync(request.Url);
```

- Consider schemes, DNS resolution, IP ranges, redirects, metadata endpoints, egress controls, timeouts, and response-size limits. Explain why a one-time string check may be insufficient.

### Q17.19 [S] (Code) — Tenant Boundary
**Why is this query unsafe if the tenant header is controlled by the caller?**

```csharp
var tenantId = Request.Headers["X-Tenant-Id"].ToString();
var orders = await _db.Orders
    .Where(o => o.TenantId == tenantId)
    .ToListAsync();
```

- How should the tenant context be established from trusted identity and authorization, and where could defense-in-depth tenant filtering be enforced?

### Q17.20 [S] (Code) — Leaking Exception Details
**What can this response disclose, and what should be returned to the caller instead?**

```csharp
catch (Exception ex)
{
    return StatusCode(500, ex.ToString());
}
```

- Discuss a stable error contract, correlation identifier, protected server-side diagnostics, and avoiding exposure of internal paths, queries, secrets, or stack traces.

---

## 18. Scenario-Based Interviews

Use these scenarios for a 20–40 minute discussion. Ask the candidate to clarify assumptions, identify affected assets and trust boundaries, prioritize containment, propose a durable fix, and explain how success will be verified. Avoid re-running every category-level scenario; these are intended to assess synthesis across topics.

### Q18.1 [S] (Scenario) — IDOR Discovered in Penetration Testing
**Scenario:** A penetration test reveals that users can read other users’ records by changing object identifiers.

**Question:** How would you assess exposure, contain the issue, fix the authorization boundary, and prevent the same defect across other operations?

- Include read, update, delete, export, and download paths; log and communicate the incident proportionately.

### Q18.2 [S] (Scenario) — Sensitive Cloud Storage Exposure
**Scenario:** A configuration change makes a storage location containing sensitive exports public.

**Question:** How would you contain access, determine what was exposed, assess evidence of access, and prevent recurrence through infrastructure policy and deployment controls?

### Q18.3 [S] (Scenario) — Compromised Supply Chain
**Scenario:** A malicious package or artifact enters production through a trusted package source or CI/CD pipeline.

**Question:** How would you establish the affected scope, contain publishing and deployments, preserve evidence, recover trustworthy artifacts, and prevent recurrence?

### Q18.4 [S] (Scenario) — Signing Key Exposure
**Scenario:** A production signing key is discovered in source-control history.

**Question:** How would you determine which trust relationships depend on it, invalidate or replace that trust, assess misuse, and coordinate the migration without creating a wider outage?

### Q18.5 [S] (Scenario) — Injection Despite an ORM
**Scenario:** A feature introduces SQL injection into an application that uses an ORM for most database operations.

**Question:** How would you locate the interpreter boundary, fix dynamic query construction, test exploitability and regression, and prevent similar use of raw queries?

### Q18.6 [S] (Scenario) — Concurrent Business-Rule Bypass
**Scenario:** A coupon or credit can be redeemed twice through concurrent requests, although each request passes validation.

**Question:** How would you identify the violated invariant, correct the atomicity or concurrency design, and verify behavior under retries and race conditions?

### Q18.7 [S] (Scenario) — Account Takeover Through Recovery
**Scenario:** An attacker takes over an account using a password-reset or account-recovery flow.

**Question:** How would you reconstruct the attack path, contain affected sessions and tokens, redesign recovery, and test the full account lifecycle?

### Q18.8 [S] (Scenario) — Compromised Third-Party Script
**Scenario:** A third-party script changes upstream and steals data available to the page.

**Question:** How would you determine the impact and affected users, contain further execution where possible, and choose integrity, isolation, minimization, and vendor-management controls?

### Q18.9 [S] (Scenario) — Intrusion Not Detected for Weeks
**Scenario:** An attacker maintains access for weeks before the incident is discovered.

**Question:** How would you investigate telemetry gaps, reconstruct activity from available evidence, prioritize new detection rules, and test that the detection and response process works end to end?

### Q18.10 [S] (Scenario) — Fail-Open Authorization Outage
**Scenario:** An authorization dependency outage causes an application to grant access rather than block requests.

**Question:** How would you contain unauthorized access, establish the failure path, redesign degraded-mode semantics, and test the system during dependency failures and recovery?

### Q18.11 [S] (Scenario) — Scanner Findings Ignored
**Scenario:** Teams ignore hundreds of scanner findings because they appear noisy and uniformly severe.

**Question:** How would you validate findings, prioritize risk, improve signal quality and ownership, and track whether the program is reducing exposure rather than merely closing tickets?

### Q18.12 [S] (Scenario) — Unpatchable Legacy Application
**Scenario:** A legacy application processes sensitive data but cannot be patched quickly.

**Question:** How would you assess risk, apply time-bounded compensating controls, monitor for exploitation, define risk acceptance, and build a modernization plan?

### Q18.13 [S] (Scenario) — Cross-Tenant Data Leakage
**Scenario:** A tenant-isolation defect exposes another tenant’s data only under certain filters, background jobs, or cache conditions.

**Question:** How would you trace the root cause, contain the impact, add structural defenses, and test isolation across synchronous, asynchronous, cached, and export paths?

### Q18.14 [S] (Scenario) — Cryptography Migration
**Scenario:** A system uses deprecated cryptographic algorithms and has encrypted data, signed artifacts, and active tokens that depend on them.

**Question:** How would you inventory dependencies, prioritize the migration, support key and format rotation, preserve legitimate access, and verify that weak paths are actually retired?

### Q18.15 [L] (Scenario) — Risk-Based Verification Program
**Scenario:** An enterprise wants measurable risk reduction rather than checklist compliance across its application portfolio.

**Question:** How would you define minimum verification evidence, tier systems by risk, sequence adoption, allocate ownership, and measure outcomes?

### Q18.16 [L] (Scenario) — Security Controls Add Latency
**Scenario:** Authorization, key access, and audit logging add noticeable latency to every request.

**Question:** How would you locate the actual bottlenecks and improve the architecture without weakening enforcement, auditability, freshness, or revocation guarantees?

### Q18.17 [L] (Scenario) — Authorization at Scale
**Scenario:** Hundreds of services implement authorization differently, and a central authorization platform may become unavailable.

**Question:** Which policy primitives and enforcement patterns belong in the platform, which decisions remain domain-owned, and how would you design caching, degraded operation, rollout, and drift detection?

### Q18.18 [L] (Scenario) — Pipeline Controls Bypassed
**Scenario:** Developers disable pipeline security checks because scans are slow, noisy, or block releases for accepted risks.

**Question:** How would you improve feedback time, finding quality, risk-tiered gates, exception ownership, and escalation while preserving non-negotiable controls?

### Q18.19 [L] (Scenario) — Portfolio-Wide Supply-Chain Incident
**Scenario:** A widely used dependency or build component is suspected of compromise across many services.

**Question:** How would inventory, ownership, evidence preservation, containment, artifact replacement, coordinated recovery, and stakeholder communication work across the portfolio?

### Q18.20 [A] (Scenario) — Secure Platform for Many Teams
**Scenario:** You must build a secure application platform used by many teams with different technology choices and delivery constraints.

**Question:** What safe defaults, paved-road capabilities, verification contracts, observability, and exception mechanisms would you establish, and how would you demonstrate that the platform changes security outcomes?

### Q18.21 [A] (Scenario) — Regulated Multi-Tenant Architecture
**Scenario:** A SaaS platform must provide stronger isolation and auditability for a regulated tenant without disrupting other tenants.

**Question:** How would you evaluate tenant identity, compute, network, data, encryption keys, backups, support access, monitoring, and disaster recovery boundaries, then sequence a defensible architecture and migration?

### Q18.22 [A] (Scenario) — Enterprise Security Governance
**Scenario:** An enterprise has many applications, teams, legacy systems, and regulatory requirements, with uneven security maturity.

**Question:** What should be centrally governed versus delegated, how should residual risk and exceptions be owned, and which measures would demonstrate sustained improvement without reducing security to a single score?
