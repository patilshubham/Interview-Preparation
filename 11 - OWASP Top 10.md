# OWASP Top 10:2025 — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Security Fundamentals

- **(J)** What is the CIA triad?
  - How does each property relate to web application security?
- **(J)** What is a threat?
  - What is a vulnerability?
  - What is an exploit?
- **(J)** What is attack surface?
  - What is a trust boundary?
- **(M)** What is the difference between likelihood and impact?
  - How do they combine into risk?
- **(M)** What is defense in depth?
  - Give an example across layers.
- **(M)** What is least privilege?
  - What is deny by default?
- **(S)** What is the difference between a risk category and an individual vulnerability?
  - Why does the distinction matter for remediation?
- **(S)** How does the OWASP Top 10 differ from a complete security standard?
  - What does it not cover?
- **(L)** How would you use the OWASP Top 10 in an engineering program?
  - What would you add beyond it?

---

## 2. OWASP Top 10 Overview

- **(J)** What is the OWASP Top 10?
  - Who maintains it?
- **(J)** Name the OWASP Top 10:2025 categories.
- **(M)** What is the difference between the 2021 and 2025 editions?
  - What changed and why?
- **(M)** How should a team use the Top 10?
  - What should it not be used for?
- **(S)** How does the OWASP Top 10 relate to ASVS?
  - What about the Web Security Testing Guide?
- **(S)** A team treats a clean Top 10 scan as proof of security.
  - How would you reframe the conversation?
- **(L)** How would you map Top 10 risks to application-specific threats?
  - What evidence would you require?

---

## 3. A01: Broken Access Control

- **(J)** What is Broken Access Control?
  - How does it differ from authentication?
- **(J)** What is Insecure Direct Object Reference?
  - Give an example.
- **(M)** What is horizontal privilege escalation?
  - What is vertical privilege escalation?
- **(M)** What is forced browsing?
  - How would you prevent it?
- **(M)** What is cross-tenant access?
  - How would you enforce tenant boundaries?
- **(M)** What is CSRF?
  - How does it relate to broken access control?
- **(M)** What is SSRF?
  - Why is it dangerous in cloud environments?
- **(S)** What is resource-level authorization?
  - Where should it be enforced?
- **(S)** What is deny by default?
  - How would you implement it in an API?
- **(S)** What is property-level authorization?
  - When is it needed?
- **(S)** A user changes `/api/orders/123` to `/api/orders/124` and reads another customer's order.
  - How would you fix and regression-test the authorization boundary?
- **(S)** An administrator endpoint is hidden from the UI but remains callable by ordinary users.
  - Which server-side control is missing?
- **(S)** A tenant identifier comes from a request header and is trusted by every query.
  - How would you prevent cross-tenant access?
- **(S)** A file-download endpoint validates the user but not ownership of the requested file.
  - Where should resource authorization occur?
- **(S)** An internal URL preview feature can request cloud metadata endpoints.
  - Which validation and network controls would mitigate SSRF?
- **(S)** What is Broken Function Level Authorization?
  - How does it differ from object-level?
- **(S)** What is a multi-step workflow bypass?
  - How would you prevent it?
- **(S)** What are HTTP method and alternate-route bypasses?
  - How would you test for them?
- **(S)** What are encoded path and canonicalization issues?
  - How do they enable access control bypass?
- **(S)** What is SSRF through redirects?
  - What about DNS rebinding?
- **(S)** How would you restrict access to cloud metadata endpoints?
  - What egress controls would you add?
- **(L)** How would you design authorization for a multi-tenant API?
  - What would you centralize?
- **(A)** How would you govern access control across a microservice estate?

---

## 4. A02: Security Misconfiguration

- **(J)** What is Security Misconfiguration?
  - Give common examples.
- **(J)** What are default accounts and credentials?
  - Why are they dangerous?
- **(M)** Why should debug features be disabled in production?
  - What information can detailed errors leak?
- **(M)** What are unnecessary services, ports, pages, and features?
  - How would you reduce them?
- **(M)** Which security headers should an application set?
  - What does each protect against?
- **(S)** What is overly permissive CORS?
  - Why is `Access-Control-Allow-Origin: *` with credentials dangerous?
- **(S)** What are insecure cookie settings?
  - What attributes should be set?
- **(S)** What are common cloud storage and IAM misconfigurations?
  - How would you detect them?
- **(S)** What are XML external entities?
  - How would you prevent XXE?
- **(S)** What is repeatable security hardening?
  - What is configuration drift detection?
- **(S)** Production returns stack traces and framework versions after an unhandled error.
  - Which configuration and exception controls would you change?
- **(S)** An API uses `Access-Control-Allow-Origin: *` with credentialed browser requests.
  - How would you assess and correct the exposure?
- **(S)** A cloud storage bucket containing exports becomes public after an infrastructure change.
  - How would prevention and drift detection work?
- **(S)** What is reverse-proxy and forwarded-header trust?
  - What misconfiguration risks exist?
- **(S)** What is cache-control for sensitive responses?
  - How would you prevent caching of personal data?
- **(S)** What is host-header validation?
  - What attack does it prevent?
- **(S)** How would you configure request-size and upload limits?
  - Why are they security controls?
- **(S)** What container and orchestrator security context settings matter?
  - How would you harden them?
- **(S)** How would you prevent development features from reaching production?
  - What automated checks would you add?
- **(L)** How would you define a security baseline for a platform?
  - How would you enforce it?
- **(A)** How would you manage configuration drift across many environments?

---

## 5. A03: Software Supply Chain Failures

- **(J)** What is a Software Supply Chain Failure?
  - Give examples.
- **(J)** What is a vulnerable component?
  - What is an unsupported component?
- **(M)** What are direct dependencies?
  - What are transitive dependencies?
- **(M)** What are untrusted package sources?
  - Why do they matter?
- **(M)** What is a Software Bill of Materials?
  - What does it contain?
- **(M)** What is software composition analysis?
  - How does it differ from static analysis?
- **(S)** What is dependency confusion?
  - How would you prevent it?
- **(S)** What is typosquatting?
  - How would you detect it?
- **(S)** What is a compromised build tool?
  - What is a compromised CI/CD pipeline?
- **(S)** How would you establish trusted repositories and immutable artifacts?
- **(S)** What is artifact signing?
  - What is provenance?
- **(S)** What is a hermetic build?
  - Why does it matter?
- **(S)** What is promotion instead of environment-specific rebuilds?
  - Why is rebuilding per environment risky?
- **(S)** A critical NuGet dependency vulnerability has no compatible patch.
  - How would you evaluate exploitability, compensating controls, and replacement?
- **(S)** A transitive package appears in production but no team knows why it is present.
  - How would an SBOM and dependency graph support the response?
- **(S)** A package with a familiar name is downloaded from a public feed instead of the internal registry.
  - How would source mapping and build policy prevent dependency confusion?
- **(S)** A CI token is used to publish a malicious artifact.
  - Which identity, approval, provenance, and signing controls would contain the attack?
- **(S)** A trusted vendor update may be compromised.
  - How would staged rollout and artifact verification limit blast radius?
- **(S)** What is patch prioritization?
  - What compensating controls would you use when patching is delayed?
- **(S)** What is canary rollout for vendor updates?
  - When would you use it?
- **(L)** How would you build a supply-chain security program?
  - What would you standardize?
- **(A)** How would you respond to a portfolio-wide supply-chain incident?

---

## 6. A04: Cryptographic Failures

- **(J)** What is a Cryptographic Failure?
  - Give examples.
- **(J)** What is sensitive-data classification?
  - Why does it matter?
- **(M)** What is data in transit?
  - What is data at rest?
- **(M)** What is plaintext transmission or storage?
  - Why is it dangerous?
- **(M)** What are weak or obsolete algorithms?
  - Give examples.
- **(M)** How should passwords be stored?
  - Why not encrypt them?
- **(S)** What are hard-coded or exposed keys?
  - How would you detect them?
- **(S)** What is secure randomness?
  - Why is `Random` unsuitable for security?
- **(S)** What is key generation, storage, rotation, and revocation?
  - How would you implement each?
- **(S)** What is authenticated encryption?
  - Why is it preferred over unauthenticated encryption?
- **(S)** What is TLS?
  - What does it protect?
- **(S)** What is a key hierarchy?
  - What is envelope encryption?
- **(S)** What is a nonce?
  - What happens if a nonce is reused?
- **(S)** What is constant-time comparison?
  - Why is it important?
- **(S)** What is certificate and trust-chain validation?
  - What can go wrong?
- **(S)** What is cryptographic deletion?
  - When would you use it?
- **(S)** Passwords are stored with reversible encryption so support staff can retrieve them.
  - How would you redesign storage and account recovery?
- **(S)** A database backup is encrypted, but the encryption key is stored beside it.
  - What trust boundary must change?
- **(S)** A production signing key is found in source control history.
  - What must be rotated, invalidated, investigated, and monitored?
- **(S)** Encryption uses a repeated nonce with an authenticated cipher.
  - What security property is at risk, and how should nonce generation change?
- **(S)** What is algorithm agility?
  - Why is it important?
- **(S)** What is a hardware security module?
  - When would you use one?
- **(S)** What is emergency key-compromise response?
  - What would you do?
- **(L)** How would you govern cryptography across an engineering organization?
- **(A)** How would you design a cryptographic architecture for a regulated system?

---

## 7. A05: Injection

- **(J)** What is injection?
  - Give examples.
- **(J)** What is SQL injection?
  - How does it work?
- **(J)** What is Cross-Site Scripting?
  - How does it differ from SQL injection?
- **(M)** What is NoSQL injection?
  - How does it differ from SQL injection?
- **(M)** What is command injection?
  - What is LDAP injection?
- **(M)** What is expression injection?
  - Where does it occur?
- **(M)** How do parameterized queries prevent SQL injection?
- **(M)** What is context-aware output encoding?
  - Why is context important?
- **(S)** What is second-order injection?
  - How does it differ from first-order?
- **(S)** What is stored XSS?
  - What is DOM-based XSS?
- **(S)** What is server-side template injection?
  - How would you prevent it?
- **(S)** What is header injection?
  - What is log injection?
- **(S)** What are Unicode and canonicalization bypasses?
  - How would you prevent them?
- **(S)** What are the limits of sanitization?
  - Why is encoding preferred?
- **(S)** How does Content Security Policy act as defense in depth?
  - What does it not replace?
- **(S)** A developer escapes single quotes before concatenating a SQL query.
  - Why is parameterization still required?
- **(S)** A reporting endpoint allows users to choose sort columns and directions.
  - How would you support dynamic queries safely?
- **(S)** Razor normally encodes output, but one page uses raw HTML rendering for user content.
  - How would you distinguish encoding from sanitization?
- **(S)** An API passes a user-supplied filename to a shell command.
  - How would you remove the command-injection boundary?
- **(S)** Stored user input is safe when written but becomes executable in a later HTML or JavaScript context.
  - How would contextual output handling prevent second-order injection?
- **(S)** A file upload uses the submitted filename as a storage path.
  - Which path, content, size, and execution controls are needed?
- **(S)** Validation rejects obvious payloads but Unicode normalization bypasses the allowlist.
  - Where should canonicalization occur?
- **(S)** A Content Security Policy blocks an XSS exploit in production.
  - Why must the underlying injection flaw still be fixed?
- **(S)** What is allowlist validation?
  - When is it appropriate?
- **(S)** How would you safely invoke an external process?
  - What APIs would you use?
- **(S)** How would you handle rich-text sanitization?
  - What libraries would you use?
- **(L)** How would you prevent injection across different interpreter contexts?
  - What would you standardize?
- **(A)** How would you build injection-resistant defaults into a platform?

---

## 8. A06: Insecure Design

- **(J)** What is Insecure Design?
  - How does it differ from an implementation defect?
- **(J)** What is missing security control?
  - Give an example.
- **(M)** What is business-logic abuse?
  - Give an example.
- **(M)** What are missing limits and abuse controls?
  - Why are they design concerns?
- **(M)** What is threat modeling?
  - When should it be done?
- **(M)** What are abuse and misuse cases?
  - How do they differ from use cases?
- **(M)** What is a secure design pattern?
  - Give an example.
- **(S)** What is trust-boundary review?
  - How would you conduct one?
- **(S)** What is defense in depth?
  - How would you apply it to a specific design?
- **(S)** What are security requirements?
  - How do they differ from functional requirements?
- **(S)** What are security invariants?
  - How would you express one?
- **(S)** What is a race condition?
  - What is time-of-check/time-of-use?
- **(S)** What is replay abuse?
  - How would you prevent duplicate transactions?
- **(S)** What is economic abuse?
  - What is resource-exhaustion abuse?
- **(S)** What is a multi-tenant isolation model?
  - What design decisions does it involve?
- **(S)** What is trust minimization?
  - How does it reduce attack surface?
- **(S)** What are secure state transitions?
  - How would you model them?
- **(S)** A coupon can be redeemed repeatedly through concurrent requests even though each request passes validation.
  - Which invariant and concurrency control are missing?
- **(S)** A password-reset code has high entropy but unlimited attempts.
  - Which design control is absent?
- **(S)** A payment workflow debits an account, then crashes before recording completion.
  - How should transaction and recovery semantics work?
- **(S)** An authorization service times out and the application grants access so users are not blocked.
  - When, if ever, is fail-open behavior acceptable?
- **(S)** Repeated malformed uploads leak file handles until the service stops responding.
  - How would cleanup, limits, and stress testing expose and prevent this?
- **(S)** An application accepts unlimited report complexity, causing CPU and database exhaustion.
  - Which resource and business limits belong in the design?
- **(S)** Retries repeat a non-idempotent transaction after an ambiguous timeout.
  - How would idempotency and reconciliation prevent duplicate effects?
- **(L)** How would you integrate threat modeling into a development lifecycle?
- **(A)** How would you design a secure architecture for a high-value system?

---

## 9. A07: Authentication Failures

- **(J)** What is an Authentication Failure?
  - Give examples.
- **(J)** What is a weak credential process?
  - What is a weak recovery process?
- **(M)** What is credential stuffing?
  - How does it differ from brute force?
- **(M)** What is user enumeration?
  - How would you prevent it?
- **(M)** Why is multi-factor authentication important?
  - What threats does it not eliminate?
- **(M)** What is a weak session identifier?
  - How would you generate strong ones?
- **(S)** What is session fixation?
  - How would you prevent it?
- **(S)** What is missing session invalidation?
  - When should sessions be invalidated?
- **(S)** What is secure password hashing?
  - Which algorithms are recommended?
- **(S)** What is rate limiting?
  - What is anomaly detection?
- **(S)** What is a proven identity framework?
  - Why use one instead of custom authentication?
- **(S)** What is credential-stuffing defense?
  - What is adaptive authentication?
- **(S)** What is MFA fatigue?
  - What are recovery risks?
- **(S)** What is token replay?
  - What is session replay?
- **(S)** What is refresh-token rotation?
  - Why is it important?
- **(S)** What are federated-login threats?
  - What are account-linking risks?
- **(S)** What is authentication dependency failure?
  - How would you handle it?
- **(S)** A password-reset endpoint reveals whether an email exists.
  - How would you preserve usability while reducing enumeration?
- **(S)** Credential-stuffing traffic is distributed across thousands of IP addresses.
  - Which identity-based, behavioral, and MFA controls would you combine?
- **(S)** A password change leaves existing sessions active.
  - How would you decide which sessions and tokens to revoke?
- **(S)** How should login throttling avoid becoming a denial-of-service tool?
- **(S)** What is step-up authentication?
  - When would you require it?
- **(S)** What is reauthentication for sensitive actions?
  - How would you implement it?
- **(S)** How would you design a secure password reset?
  - What controls would you add?
- **(L)** How would you design authentication for a high-security application?
- **(A)** How would you govern authentication across many applications?

---

## 10. A08: Software or Data Integrity Failures

- **(J)** What is a Software or Data Integrity Failure?
  - Give examples.
- **(J)** What is trusting code without integrity verification?
  - What is trusting data without integrity verification?
- **(M)** What are unsigned software and updates?
  - Why are they dangerous?
- **(M)** What is an untrusted script or plugin?
  - What is an untrusted CDN?
- **(M)** What is insecure deserialization?
  - Why is it dangerous?
- **(M)** What is client-controlled trusted state?
  - Give an example.
- **(S)** What is overposting?
  - What is mass assignment?
- **(S)** What is an artifact signature?
  - How does it protect integrity?
- **(S)** What is a trusted data source?
  - How would you establish trust?
- **(S)** What is a safe serialization format?
  - How would you handle type safety?
- **(S)** What is unsafe polymorphic deserialization?
  - How would you prevent it?
- **(S)** What is signed state?
  - What is replay protection?
- **(S)** What is build and deployment artifact verification?
  - How would you implement it?
- **(S)** What is a trusted update channel?
  - How would you verify updates?
- **(S)** What is third-party JavaScript trust?
  - How would you mitigate the risk?
- **(S)** What is client-side data tampering?
  - How would you detect it?
- **(S)** What is mass-assignment boundaries?
  - How would you enforce them?
- **(S)** What is the difference between integrity and confidentiality?
  - When does each matter more?
- **(S)** An application downloads and executes updates without checking a signature.
  - How would you establish update trust and rollback safety?
- **(S)** An API accepts serialized objects that specify arbitrary runtime types.
  - How would you remove the unsafe deserialization path?
- **(S)** A request DTO binds an `IsAdmin` property that the UI never displays.
  - How would explicit contracts and server-controlled fields prevent overposting?
- **(S)** A third-party script loaded by the application is modified upstream.
  - Which trust, integrity, and isolation decisions would you revisit?
- **(S)** What is Subresource Integrity?
  - How would you use it?
- **(S)** What is anti-replay protection?
  - How would you implement it?
- **(L)** How would you design integrity controls for a distributed system?
- **(A)** How would you establish trust in a multi-vendor supply chain?

---

## 11. A09: Security Logging and Alerting Failures

- **(J)** What is a Security Logging and Alerting Failure?
  - Give examples.
- **(J)** Why are authentication events important to log?
  - Why are authorization events important to log?
- **(M)** What is a high-value transaction audit?
  - What should it include?
- **(M)** What is log correlation?
  - What context is needed?
- **(M)** What is log tampering?
  - How would you protect logs?
- **(M)** What sensitive data should never be logged?
  - How would you prevent it?
- **(M)** Why is alerting important?
  - What makes an alert actionable?
- **(S)** What is a centralized log?
  - How would you protect it?
- **(S)** What is log retention?
  - What is time synchronization?
- **(S)** What is a security event taxonomy?
  - How would you define one?
- **(S)** What is a tamper-evident log?
  - How would you implement one?
- **(S)** What is cross-service event correlation?
  - How would you implement it?
- **(S)** What is alert quality?
  - How would you control false positives?
- **(S)** What is detection coverage?
  - What is response time?
- **(S)** What is log pipeline failure monitoring?
  - Why does it matter?
- **(S)** What is audit-log separation?
  - Why separate audit from operational logs?
- **(S)** What are privacy and retention constraints?
  - How do they affect logging?
- **(S)** Account takeover occurred, but logs contain only successful HTTP status codes.
  - Which security events and context were missing?
- **(S)** Logs contain bearer tokens, passwords, and personal data.
  - How would you contain exposure and redesign redaction?
- **(S)** Attackers inject line breaks into a username and forge log entries.
  - How should structured logging and encoding address this?
- **(S)** Authorization denials surge after a deployment.
  - How would you distinguish an attack from a policy regression?
- **(S)** A critical alert fires thousands of times and responders ignore it.
  - How would aggregation, thresholds, and runbooks improve actionability?
- **(S)** An attacker deletes local logs after compromising a server.
  - How should log transport, access control, and integrity change?
- **(S)** The logging platform is unavailable.
  - Should sensitive transactions continue, fail, or buffer audit records?
- **(S)** How would you log without leaking sensitive data?
  - What redaction strategies exist?
- **(L)** How would you design security logging for a platform?
- **(A)** How would you build a detection and response capability?

---

## 12. A10: Mishandling of Exceptional Conditions

- **(J)** What is Mishandling of Exceptional Conditions?
  - Give examples.
- **(J)** What is missing malformed-input handling?
  - Why is it dangerous?
- **(M)** What are unchecked errors and return values?
  - What problems do they cause?
- **(M)** What is an uncaught exception?
  - What is an ignored exception?
- **(M)** What is failing open?
  - Why is it dangerous?
- **(M)** What is partial transaction state?
  - How would you prevent it?
- **(M)** What is a resource cleanup failure?
  - What problems does it cause?
- **(S)** What are sensitive error details?
  - How would you avoid leaking them?
- **(S)** What is centralized exception handling?
  - How would you implement it?
- **(S)** What is fail-secure behavior?
  - How does it differ from fail-open?
- **(S)** What are resource limits and recovery?
  - Why are they security controls?
- **(S)** What is fail-open authorization?
  - When, if ever, is it acceptable?
- **(S)** What are partial distributed operations?
  - How would you handle them?
- **(S)** What are exception-driven resource leaks?
  - How would you prevent them?
- **(S)** What are error storms?
  - What is log amplification?
- **(S)** What is inconsistent retry and rollback behavior?
  - How would you standardize it?
- **(S)** What is cancellation and timeout propagation?
  - Why does it matter?
- **(S)** What are concurrency and race failures?
  - How would you test for them?
- **(S)** What is fault injection?
  - What is stress testing?
- **(S)** A global exception handler returns generic errors but silently swallows every exception.
  - How would you preserve safe responses, rollback, logging, and alerting?
- **(S)** How should transaction and recovery semantics work when a process crashes mid-operation?
- **(S)** When is fail-open behavior acceptable for security controls?
  - What compensating controls would you add?
- **(S)** How would resource limits, quotas, and timeouts prevent exceptional-condition abuse?
- **(S)** How would you aggregate repeated errors without losing actionable detail?
- **(S)** What alerts should fire on anomalous failure rates?
- **(L)** How would you design exceptional-condition handling for a distributed system?
- **(A)** How would you build resilient failure semantics into a platform?

---

## 13. Foundational Controls

- **(J)** What is server-side enforcement?
  - Why can't client-side controls be trusted?
- **(J)** What is input validation?
  - What is output encoding?
- **(M)** What is secure defaults?
  - Give an example.
- **(M)** What is least privilege?
  - How would you apply it?
- **(M)** What is defense in depth?
  - Give an example across layers.
- **(S)** What is safe failure?
  - How does it relate to exceptional conditions?
- **(S)** What is logging without sensitive data?
  - How would you enforce it?
- **(S)** How do validation and encoding complement each other?
  - When is each appropriate?
- **(L)** How would you establish foundational security controls for a platform?
- **(A)** How would you measure the effectiveness of foundational controls?

---

## 14. Access Control Implementation

- **(M)** What is role-based authorization?
  - What is claims-based authorization?
  - What is policy-based authorization?
- **(M)** What is resource-based authorization?
  - When is it needed?
- **(S)** How would you enforce authorization on every request path?
  - What would you check?
- **(S)** How would you deny unlisted actions?
  - What is the default behavior?
- **(S)** How would you avoid client-supplied authority?
  - What would you validate server-side?
- **(S)** How would you authorize file and URL path access?
- **(S)** What is outbound URL allowlisting?
  - What is egress restriction?
- **(S)** How would you test authorization across roles, resources, and tenants?
- **(L)** How would you design authorization for a large application?
- **(A)** How would you centralize authorization without creating a bottleneck?

---

## 15. Session & Browser Protection

- **(M)** What are secure, HttpOnly, and SameSite cookies?
  - How does each protect against attacks?
- **(M)** What is a CSRF token?
  - How does it work?
- **(S)** What is session rotation after authentication?
  - Why is it important?
- **(S)** What is session revocation?
  - How would you implement it?
- **(S)** What is Content Security Policy?
  - How would you deploy one safely?
- **(S)** What is safe redirect validation?
  - How would you prevent open redirects?
- **(S)** Why avoid sensitive data in browser storage?
  - What alternatives exist?
- **(S)** A cookie works in development but not in production.
  - How would you reason about `SameSite`, `Secure`, domains, and browser rules?
- **(S)** How would you test CSRF protection?
  - What would you cover?
- **(L)** What is your standard browser security configuration?
- **(A)** How would you govern browser security across applications?

---

## 16. Secure Configuration

- **(S)** What is environment-specific secrets and credentials?
  - How would you manage them?
- **(S)** What is configuration as code?
  - Why does it matter for security?
- **(S)** What is baseline hardening?
  - How would you maintain it?
- **(S)** What are minimal images and services?
  - How do they reduce attack surface?
- **(S)** What security headers would you set?
  - What does each protect against?
- **(S)** What is a CORS allowlist?
  - How would you configure it?
- **(S)** What is production error behavior?
  - How should it differ from development?
- **(S)** What automated configuration checks would you add?
  - What would they catch?
- **(L)** How would you define a secure configuration baseline?
- **(A)** How would you detect and remediate configuration drift?

---

## 17. Dependency & Build Security

- **(S)** What are lock files?
  - Why is reproducible dependency resolution important?
- **(S)** How would you gain visibility into direct and transitive dependencies?
- **(S)** What is vulnerability and malware scanning?
  - How often would you run it?
- **(S)** What is package-source mapping?
  - Why does it matter?
- **(S)** How would you test dependency updates?
  - What compatibility concerns exist?
- **(S)** What is repository and CI least privilege?
  - How would you implement it?
- **(S)** What are protected branches?
  - What is reviewed change?
- **(S)** What is build artifact provenance?
  - How would you verify it?
- **(S)** A dependency update breaks an application.
  - How would you handle it safely?
- **(S)** A malicious package is published under a trusted namespace.
  - How would you detect and contain it?
- **(L)** How would you build a dependency management program?
- **(A)** How would you respond to a supply-chain compromise across a portfolio?

---

## 18. Cryptographic Implementation

- **(S)** What is password hashing?
  - How does it differ from encryption?
- **(S)** What are salts?
  - What are work factors?
- **(S)** What is authenticated encryption?
  - When would you use it?
- **(S)** What is cryptographic random-number generation?
  - Why is it required?
- **(S)** What is key separation?
  - Why is it important?
- **(S)** What is a secret vault?
  - When would you use one?
- **(S)** What is certificate validation?
  - What checks are required?
- **(S)** What is rotation without outage?
  - How would you implement it?
- **(S)** Why avoid custom cryptography?
  - What alternatives exist?
- **(S)** A key is rotated but some instances still use the old key.
  - How would overlapping trust prevent failure?
- **(S)** How would you detect hard-coded keys in source control?
  - What tooling exists?
- **(L)** How would you govern cryptographic implementation?
- **(A)** How would you design a key management architecture?

---

## 19. Injection Prevention by Context

- **(S)** What is SQL parameterization?
  - How does it prevent injection?
- **(S)** What is safe dynamic query construction?
  - How would you build one?
- **(S)** What are the different encoding contexts?
  - HTML, attribute, URL, JavaScript, CSS?
- **(S)** What is template auto-escaping?
  - When does it fail?
- **(S)** How would you invoke a process safely?
  - What APIs would you use?
- **(S)** How would you handle file names and paths safely?
  - What is path traversal?
- **(S)** What is rich-text sanitization?
  - When is it required?
- **(S)** What is validation as a secondary defense?
  - Why is it not primary?
- **(S)** A query is parameterized except for a sort column.
  - How would you handle the exception safely?
- **(S)** A file upload uses the original filename as the storage path.
  - What attacks are possible?
- **(L)** How would you standardize injection prevention across a codebase?
- **(A)** How would you build injection resistance into a platform?

---

## 20. Secure Design Practices

- **(S)** What is a data-flow diagram?
  - How is it used in threat modeling?
- **(S)** What is trust-boundary identification?
  - Why is it important?
- **(S)** What is threat modeling?
  - When would you do it?
- **(S)** What is abuse-case analysis?
  - How does it differ from use-case analysis?
- **(S)** What are security acceptance criteria?
  - How would you write them?
- **(S)** What are rate and resource limits?
  - Why are they design controls?
- **(S)** What are transaction and workflow invariants?
  - How would you enforce them?
- **(S)** What is secure design review?
  - Who should participate?
- **(S)** A coupon can be reused through concurrent requests.
  - What design control is missing?
- **(S)** A multi-step workflow can be bypassed by skipping a step.
  - How would you redesign it?
- **(L)** How would you integrate secure design into a development lifecycle?
- **(A)** How would you scale threat modeling across an organization?

---

## 21. Authentication Controls

- **(S)** What is a password policy based on length and breach checks?
  - Why is length more important than complexity?
- **(S)** What is MFA?
  - What is step-up authentication?
- **(S)** Why use generic authentication errors?
  - What is user enumeration?
- **(S)** What is login throttling?
  - How would you avoid denial of service?
- **(S)** What is a secure password reset?
  - What controls would you add?
- **(S)** What is session expiration?
  - What is session revocation?
- **(S)** What is reauthentication for sensitive actions?
  - When would you require it?
- **(S)** What is identity-provider integration?
  - What risks exist?
- **(S)** A password-reset flow reveals whether an email exists.
  - How would you fix it without degrading usability?
- **(S)** Credential stuffing bypasses login throttling through distributed IPs.
  - What additional controls would you add?
- **(L)** How would you design authentication for a high-security application?
- **(A)** How would you govern authentication across many applications?

---

## 22. Integrity Controls

- **(S)** What is a digital signature?
  - How does it differ from a hash?
- **(S)** What is Subresource Integrity?
  - How would you use it?
- **(S)** What are signed updates and artifacts?
  - How would you verify them?
- **(S)** What is a deserialization allowlist?
  - Why is it safer than a denylist?
- **(S)** How would you avoid arbitrary type activation?
- **(S)** What is an explicit request DTO?
  - How does it prevent overposting?
- **(S)** What is a server-controlled sensitive property?
  - How would you enforce it?
- **(S)** What is an anti-replay control?
  - When would you use one?
- **(S)** A request includes a client-supplied `IsAdmin` field.
  - How would you prevent it from being trusted?
- **(S)** A signed token is replayed.
  - How would you prevent it?
- **(L)** How would you design integrity controls for a distributed system?
- **(A)** How would you establish trust across a multi-vendor supply chain?

---

## 23. Security Logging & Alerting

- **(S)** What authentication failures should be logged?
  - What lockouts should be logged?
- **(S)** What authorization denials should be logged?
- **(S)** What administrative and sensitive-data actions should be logged?
- **(S)** What input-validation and integrity failures should be logged?
- **(S)** What is a correlation identifier?
  - How would you use it?
- **(S)** What is log injection prevention?
  - How would you implement it?
- **(S)** What is redaction?
  - What should be redacted?
- **(S)** What are detection thresholds?
  - What are runbooks?
- **(S)** An attacker injects line breaks into a username to forge log entries.
  - How would you prevent it?
- **(S)** A critical alert fires thousands of times.
  - How would you improve it?
- **(L)** How would you design security logging for a platform?
- **(A)** How would you build a detection and response capability?

---

## 24. Exceptional Condition Handling

- **(S)** What is local handling?
  - What is global fallback handling?
- **(S)** What are generic client errors?
  - What are internal diagnostics?
- **(S)** What is transaction rollback?
  - When is it required?
- **(S)** What is cancellation?
  - What is timeout?
  - What is cleanup?
- **(S)** What are rate limits and quotas?
  - Why are they security controls?
- **(S)** What is bounded input?
  - How would you enforce it?
- **(S)** What is repeated-error aggregation?
  - Why does it matter?
- **(S)** What alerts should fire on anomalous failures?
- **(S)** A payment workflow crashes after debiting an account.
  - How should transaction and recovery semantics work?
- **(S)** Repeated malformed uploads leak file handles.
  - How would you prevent it?
- **(L)** How would you design exceptional-condition handling for a distributed system?
- **(A)** How would you build resilient failure semantics into a platform?

---

## 25. ASP.NET Core Controls

- **(S)** How does authentication middleware work?
  - Where does it fit in the pipeline?
- **(S)** How does authorization middleware work?
  - What is `[Authorize]`?
- **(S)** What is resource-based authorization?
  - When is it needed?
- **(S)** What is antiforgery protection?
  - How does it work?
- **(S)** What is model validation?
  - What are explicit DTOs?
- **(S)** How does EF Core parameterize queries?
  - When can raw SQL be unsafe?
- **(S)** How does Razor encode output?
  - How can developers bypass it?
- **(S)** What are Data Protection APIs?
  - When would you use them?
- **(S)** What is HTTPS redirection?
  - What is HSTS?
- **(S)** What is rate limiting middleware?
  - When would you use it?
- **(S)** What is `IExceptionHandler`?
  - What is `ProblemDetails`?
- **(S)** What is structured logging?
  - How would you redact sensitive data?
- **(S)** An ASP.NET Core controller uses `[Authorize]` but does not check resource ownership.
  - Which policy or handler design would you use?
- **(S)** An EF Core query is parameterized until a raw SQL fragment is added.
  - How would you preserve safe dynamic behavior?
- **(S)** Developer Exception Page is enabled in production.
  - Which environment and middleware configuration failed?
- **(S)** Model binding updates every property on an entity received from the client.
  - How would DTOs and explicit mapping prevent mass assignment?
- **(S)** A custom password hasher uses one SHA-256 operation.
  - Which framework abstraction should replace it?
- **(S)** A service catches `Exception`, returns success, and continues after a failed authorization dependency.
  - How would you redesign the failure path?
- **(S)** A Data Protection key ring is ephemeral across container restarts.
  - How should key persistence and protection work?
- **(S)** A rate limiter uses in-memory counters across many instances.
  - When is local limiting sufficient?
- **(L)** What is your standard ASP.NET Core security configuration?
- **(A)** How would you build a secure ASP.NET Core platform?

---

## 26. Security Testing

- **(S)** What is manual abuse-case testing?
  - How does it differ from functional testing?
- **(S)** How would you unit test authorization policies?
- **(S)** How would you integration test across roles and tenants?
- **(S)** What is static application security testing?
- **(S)** What is dynamic application security testing?
- **(S)** What is software composition analysis?
- **(S)** What is secret scanning?
  - What is infrastructure scanning?
- **(S)** What is dependency review?
  - What is configuration review?
- **(S)** A scanner reports hundreds of findings with identical severity.
  - How would you prioritize using reachability, exposure, and business impact?
- **(S)** How would you test signing-key or Data Protection key rotation?
- **(S)** How would you test for Broken Object Level Authorization?
- **(L)** How would you integrate security testing into a pipeline?
- **(A)** How would you build a security verification strategy?

---

## 27. Advanced Attack Paths (A01)

- **(S)** What is Broken Object Level Authorization?
  - How does it differ from function-level?
- **(S)** What is Broken Function Level Authorization?
- **(S)** What is property-level authorization?
- **(S)** What is a multi-step workflow bypass?
- **(S)** What is HTTP method bypass?
  - What is alternate-route bypass?
- **(S)** What are encoded path and canonicalization issues?
- **(S)** What is SSRF through redirects?
  - What is DNS rebinding?
- **(S)** How would you prevent cloud metadata access?
  - What is internal-service access?
- **(S)** A user changes an object ID in a URL and reads another user's data.
  - How would you fix it?
- **(S)** An admin endpoint is hidden but callable.
  - What server-side control is missing?
- **(L)** How would you design authorization to prevent these attacks?
- **(A)** How would you test for these attacks at scale?

---

## 28. Advanced Misconfiguration (A02)

- **(S)** What is reverse-proxy trust?
  - What misconfiguration risks exist?
- **(S)** What is forwarded-header trust?
  - How would you configure it safely?
- **(S)** What is cache-control for sensitive responses?
  - How would you prevent caching?
- **(S)** What is host-header validation?
  - What attack does it prevent?
- **(S)** What are request-size and upload limits?
  - Why are they security controls?
- **(S)** What container security context settings matter?
  - What orchestrator settings matter?
- **(S)** What are cloud IAM misconfigurations?
  - What is public-resource exposure?
- **(S)** How would you prevent development features from reaching production?
- **(S)** What is environment configuration drift?
  - How would you detect it?
- **(S)** A reverse proxy forwards requests with internal hostnames.
  - How would you fix it?
- **(S)** A cloud bucket is accidentally public.
  - How would you detect and prevent it?
- **(L)** How would you define a secure configuration baseline?
- **(A)** How would you govern configuration across a platform?

---

## 29. Advanced Supply Chain (A03)

- **(S)** What is dependency confusion?
  - How would you prevent it?
- **(S)** What is typosquatting?
- **(S)** What is a compromised maintainer?
  - What is a compromised build identity?
- **(S)** What is a build-agent compromise?
  - What is a developer-workstation compromise?
- **(S)** What is SBOM generation?
  - How does vulnerability correlation work?
- **(S)** What is artifact signing?
  - What is provenance verification?
- **(S)** What is a hermetic build?
  - Why does it matter?
- **(S)** What is promotion instead of rebuild?
  - Why is it safer?
- **(S)** What is patch prioritization?
  - What compensating controls exist?
- **(S)** What is canary rollout for vendor updates?
- **(S)** A malicious package is published under a trusted name.
  - How would you detect and contain it?
- **(S)** A CI token is stolen and used to publish a malicious artifact.
  - What controls would prevent it?
- **(L)** How would you build a supply-chain security program?
- **(A)** How would you respond to a portfolio-wide supply-chain incident?

---

## 30. Advanced Cryptography (A04)

- **(S)** What is algorithm agility?
  - Why is it important?
- **(S)** What is key hierarchy?
  - What is envelope encryption?
- **(S)** What is a key-management service?
  - What is a hardware security module?
- **(S)** What is nonce uniqueness?
  - What happens if a nonce is reused?
- **(S)** What is authenticated encryption with associated data?
- **(S)** What is constant-time comparison?
  - Why is it important?
- **(S)** What is certificate and trust-chain validation?
  - What can go wrong?
- **(S)** What is data retention?
  - What is cryptographic deletion?
- **(S)** What is emergency key-compromise response?
- **(S)** A nonce is reused in AES-GCM.
  - What security property is lost?
- **(S)** A signing key is exposed.
  - What must be rotated, invalidated, and investigated?
- **(L)** How would you govern cryptography across a platform?
- **(A)** How would you design a key management architecture?

---

## 31. Advanced Injection (A05)

- **(S)** What is second-order injection?
  - How does it differ from first-order?
- **(S)** What is stored XSS?
  - What is DOM-based XSS?
- **(S)** What is server-side template injection?
- **(S)** What is header injection?
  - What is log injection?
- **(S)** What is query-language injection?
  - What is expression injection?
- **(S)** What are Unicode and canonicalization bypasses?
- **(S)** What are the limits of sanitization?
  - Why is encoding preferred?
- **(S)** How does Content Security Policy act as defense in depth?
- **(S)** A stored value is safe when written but dangerous when rendered.
  - How would you prevent second-order injection?
- **(S)** A template engine evaluates user input.
  - How would you prevent SSTI?
- **(L)** How would you standardize injection prevention?
- **(A)** How would you build injection resistance into a platform?

---

## 32. Advanced Design (A06)

- **(S)** What are security invariants?
  - How would you express one?
- **(S)** What is a race condition?
  - What is time-of-check/time-of-use?
- **(S)** What is replay abuse?
  - How would you prevent duplicate transactions?
- **(S)** What is economic abuse?
  - What is resource-exhaustion abuse?
- **(S)** What is a multi-tenant isolation model?
- **(S)** What is trust minimization?
- **(S)** What are secure state transitions?
- **(S)** How would you threat model an architecture change?
- **(S)** A coupon can be reused through concurrent requests.
  - What invariant is missing?
- **(S)** A payment workflow debits an account and crashes.
  - How would you design recovery?
- **(L)** How would you integrate threat modeling into a lifecycle?
- **(A)** How would you design a secure architecture for a high-value system?

---

## 33. Advanced Authentication (A07)

- **(S)** What is credential-stuffing defense?
- **(S)** What is adaptive authentication?
  - What is risk-based authentication?
- **(S)** What is MFA fatigue?
  - What are recovery risks?
- **(S)** What is token replay?
  - What is session replay?
- **(S)** What is refresh-token rotation?
- **(S)** What are federated-login threats?
- **(S)** What are account-linking risks?
- **(S)** What is authentication dependency failure?
- **(S)** A credential-stuffing attack bypasses login throttling.
  - What additional controls would you add?
- **(S)** A user's MFA is bypassed through a recovery flow.
  - How would you harden recovery?
- **(L)** How would you design authentication for a high-security application?
- **(A)** How would you govern authentication across many applications?

---

## 34. Advanced Integrity (A08)

- **(S)** What is unsafe polymorphic deserialization?
  - How would you prevent it?
- **(S)** What is signed state?
  - What is replay protection?
- **(S)** What is build artifact verification?
  - What is deployment artifact verification?
- **(S)** What is a trusted update channel?
- **(S)** What is third-party JavaScript trust?
- **(S)** What is client-side data tampering?
- **(S)** What is mass-assignment boundary?
- **(S)** What is the difference between integrity and confidentiality?
- **(S)** A client submits a serialized object with an arbitrary type.
  - How would you prevent unsafe deserialization?
- **(S)** A signed token is replayed.
  - How would you prevent it?
- **(L)** How would you design integrity controls for a distributed system?
- **(A)** How would you establish trust across a multi-vendor supply chain?

---

## 35. Advanced Detection (A09)

- **(S)** What is a security event taxonomy?
- **(S)** What is a tamper-evident log?
- **(S)** What is cross-service event correlation?
- **(S)** What is alert quality?
  - How would you control false positives?
- **(S)** What is detection coverage?
  - What is response time?
- **(S)** What is log pipeline failure monitoring?
- **(S)** What is audit-log separation?
- **(S)** What are privacy and retention constraints?
- **(S)** An attacker deletes local logs after compromising a server.
  - How should log transport, access control, and integrity change?
- **(S)** A critical alert fires thousands of times.
  - How would you improve it?
- **(L)** How would you design security logging for a platform?
- **(A)** How would you build a detection and response capability?

---

## 36. Advanced Exceptional Conditions (A10)

- **(S)** What is fail-open authorization?
  - When is it acceptable?
- **(S)** What are partial distributed operations?
- **(S)** What are exception-driven resource leaks?
- **(S)** What are error storms?
  - What is log amplification?
- **(S)** What is inconsistent retry and rollback behavior?
- **(S)** What is cancellation propagation?
  - What is timeout propagation?
- **(S)** What are concurrency failures?
  - What are race failures?
- **(S)** What is fault injection?
  - What is stress testing?
- **(S)** An authorization service times out and access is granted.
  - Is fail-open acceptable?
- **(S)** A process crashes mid-operation leaving partial state.
  - How would you design recovery?
- **(L)** How would you design exceptional-condition handling?
- **(A)** How would you build resilient failure semantics into a platform?

---

## 37. API-Specific Security

- **(S)** What is object-level authorization?
  - What is function-level authorization?
  - What is property-level authorization?
- **(S)** What is mass assignment?
- **(S)** What is unrestricted resource consumption?
- **(S)** What are pagination limits?
  - What are query-complexity limits?
- **(S)** How would you handle file upload safely?
  - What about file download?
- **(S)** What is schema validation?
  - What is content-type validation?
- **(S)** What is rate limiting by identity?
  - What about rate limiting by resource?
- **(S)** What is API inventory?
  - What is version retirement?
- **(S)** An API accepts unlimited page size.
  - What attack is possible?
- **(S)** An API trusts a client-supplied role.
  - How would you fix it?
- **(L)** How would you secure an API estate?
- **(A)** How would you govern API security across teams?

---

## 38. Cloud-Native Security

- **(S)** What is workload identity?
  - How does it differ from static credentials?
- **(S)** What is least-privilege IAM?
- **(S)** What are network egress controls?
  - Why do they matter for SSRF?
- **(S)** What is secret injection?
  - What is secret rotation?
- **(S)** What is image scanning?
  - What is deployment scanning?
- **(S)** What are admission policies?
- **(S)** What is runtime detection?
- **(S)** What are tenant and namespace isolation?
- **(S)** A workload has broad cloud permissions.
  - How would you reduce them?
- **(S)** An SSRF attack reaches cloud metadata.
  - What controls would prevent it?
- **(L)** How would you design cloud-native security?
- **(A)** How would you govern cloud security across a platform?

---

## 39. Testing Depth

- **(S)** What is security-focused code review?
  - How does it differ from general review?
- **(S)** What is property-based testing?
  - What is fuzz testing?
- **(S)** What is dependency policy testing?
  - What is configuration policy testing?
- **(S)** What is penetration testing?
  - When would you use it?
- **(S)** What is red-team exercise?
  - How does it differ from penetration testing?
- **(S)** What is fault injection?
- **(S)** What is production control verification?
- **(S)** What is regression testing for disclosed vulnerabilities?
- **(S)** How would you test for Broken Object Level Authorization?
- **(S)** How would you test cross-tenant isolation?
- **(L)** How would you build a security testing program?
- **(A)** How would you measure security testing effectiveness?

---

## 40. Risk Prioritization

- **(S)** What is exploitability?
  - What is exposure?
- **(S)** What is business impact?
  - What is data impact?
- **(S)** What are compensating controls?
  - How do they affect priority?
- **(S)** What is internet-facing reachability?
  - How does it differ from internal reachability?
- **(S)** What is remediation cost?
  - What is urgency?
- **(S)** What is CVSS?
  - How does it differ from application context?
- **(S)** What is risk acceptance?
  - Who owns it?
  - When does it expire?
- **(S)** A critical vulnerability has no exploit in the wild.
  - How would you prioritize it?
- **(S)** A high-severity finding is in a non-reachable code path.
  - How would you prioritize it?
- **(L)** How would you build a risk-based vulnerability management program?
- **(A)** How would you balance security risk against delivery velocity?

---

## 41. Scenario-Based Questions — Broken Access Control & Authentication

**S1. IDOR in Order API**
A user changes `/api/orders/123` to `/api/orders/124` and reads another customer's order.
- How would you fix and regression-test the authorization boundary?
- What would you add to prevent recurrence?

**S2. Hidden Admin Endpoint**
An administrator endpoint is hidden from the UI but remains callable by ordinary users.
- Which server-side control is missing?
- How would you fix it?

**S3. Trusted Tenant Header**
A tenant identifier comes from a request header and is trusted by every query.
- How would you prevent cross-tenant access?
- What would you change?

**S4. File Ownership Not Checked**
A file-download endpoint validates the user but not ownership of the requested file.
- Where should resource authorization occur?
- How would you fix it?

**S5. SSRF Through URL Preview**
An internal URL preview feature can request cloud metadata endpoints.
- Which validation and network controls would mitigate SSRF?
- What would you add?

**S6. Email Enumeration**
A password-reset endpoint reveals whether an email exists.
- How would you preserve usability while reducing enumeration?
- What would you change?

**S7. Distributed Credential Stuffing**
Credential-stuffing traffic is distributed across thousands of IP addresses.
- Which identity-based, behavioral, and MFA controls would you combine?
- What would you implement?

**S8. Sessions Survive Password Change**
A password change leaves existing sessions active.
- How would you decide which sessions and tokens to revoke?
- What would you change?

---

## 42. Scenario-Based Questions — Misconfiguration & Supply Chain

**S9. Stack Traces in Production**
Production returns stack traces and framework versions after an unhandled error.
- Which configuration and exception controls would you change?
- What would you fix?

**S10. Wildcard CORS with Credentials**
An API uses `Access-Control-Allow-Origin: *` with credentialed browser requests.
- How would you assess and correct the exposure?
- What would you change?

**S11. Public Cloud Bucket**
A cloud storage bucket containing exports becomes public after an infrastructure change.
- How would prevention and drift detection work?
- What would you implement?

**S12. Unpatchable Dependency**
A critical NuGet dependency vulnerability has no compatible patch.
- How would you evaluate exploitability, compensating controls, and replacement?
- What would you do?

**S13. Unknown Transitive Package**
A transitive package appears in production but no team knows why it is present.
- How would an SBOM and dependency graph support the response?
- What would you do?

**S14. Dependency Confusion**
A package with a familiar name is downloaded from a public feed instead of the internal registry.
- How would source mapping and build policy prevent dependency confusion?
- What would you change?

**S15. Compromised CI Token**
A CI token is used to publish a malicious artifact.
- Which identity, approval, provenance, and signing controls would contain the attack?
- What would you implement?

**S16. Compromised Vendor Update**
A trusted vendor update may be compromised.
- How would staged rollout and artifact verification limit blast radius?
- What would you change?

---

## 43. Scenario-Based Questions — Cryptography & Integrity

**S17. Reversible Password Storage**
Passwords are stored with reversible encryption so support staff can retrieve them.
- How would you redesign storage and account recovery?
- What would you change?

**S18. Key Stored Beside Backup**
A database backup is encrypted, but the encryption key is stored beside it.
- What trust boundary must change?
- How would you fix it?

**S19. Signing Key in Source Control**
A production signing key is found in source control history.
- What must be rotated, invalidated, investigated, and monitored?
- What would you do?

**S20. Nonce Reuse**
Encryption uses a repeated nonce with an authenticated cipher.
- What security property is at risk, and how should nonce generation change?
- What would you fix?

**S21. Unsigned Update**
An application downloads and executes updates without checking a signature.
- How would you establish update trust and rollback safety?
- What would you change?

**S22. Unsafe Deserialization**
An API accepts serialized objects that specify arbitrary runtime types.
- How would you remove the unsafe deserialization path?
- What would you change?

**S23. Overposting IsAdmin**
A request DTO binds an `IsAdmin` property that the UI never displays.
- How would explicit contracts and server-controlled fields prevent overposting?
- What would you fix?

**S24. Compromised Third-Party Script**
A third-party script loaded by the application is modified upstream.
- Which trust, integrity, and isolation decisions would you revisit?
- What would you change?

---

## 44. Scenario-Based Questions — Injection & Input Handling

**S25. Escaped Quotes in SQL**
A developer escapes single quotes before concatenating a SQL query.
- Why is parameterization still required?
- How would you fix it?

**S26. Dynamic Sort Column**
A reporting endpoint allows users to choose sort columns and directions.
- How would you support dynamic queries safely?
- What would you change?

**S27. Raw HTML Rendering**
Razor normally encodes output, but one page uses raw HTML rendering for user content.
- How would you distinguish encoding from sanitization?
- What would you fix?

**S28. Filename in Shell Command**
An API passes a user-supplied filename to a shell command.
- How would you remove the command-injection boundary?
- What would you change?

**S29. Second-Order Injection**
Stored user input is safe when written but becomes executable in a later HTML or JavaScript context.
- How would contextual output handling prevent second-order injection?
- What would you change?

**S30. Unsafe File Upload Path**
A file upload uses the submitted filename as a storage path.
- Which path, content, size, and execution controls are needed?
- What would you implement?

**S31. Unicode Bypass**
Validation rejects obvious payloads but Unicode normalization bypasses the allowlist.
- Where should canonicalization occur?
- What would you change?

**S32. CSP Blocks Exploit but Flaw Remains**
A Content Security Policy blocks an XSS exploit in production.
- Why must the underlying injection flaw still be fixed?
- What would you do?

---

## 45. Scenario-Based Questions — Insecure Design & Exceptional Conditions

**S33. Coupon Reuse Race**
A coupon can be redeemed repeatedly through concurrent requests even though each request passes validation.
- Which invariant and concurrency control are missing?
- What would you fix?

**S34. Unlimited Reset Attempts**
A password-reset code has high entropy but unlimited attempts.
- Which design control is absent?
- What would you add?

**S35. Payment Crash Mid-Transaction**
A payment workflow debits an account, then crashes before recording completion.
- How should transaction and recovery semantics work?
- What would you change?

**S36. Fail-Open Authorization**
An authorization service times out and the application grants access so users are not blocked.
- When, if ever, is fail-open behavior acceptable?
- What would you do?

**S37. File Handle Leak**
Repeated malformed uploads leak file handles until the service stops responding.
- How would cleanup, limits, and stress testing expose and prevent this?
- What would you change?

**S38. Swallowed Exceptions**
A global exception handler returns generic errors but silently swallows every exception.
- How would you preserve safe responses, rollback, logging, and alerting?
- What would you fix?

**S39. Unlimited Report Complexity**
An application accepts unlimited report complexity, causing CPU and database exhaustion.
- Which resource and business limits belong in the design?
- What would you add?

**S40. Non-Idempotent Retry**
Retries repeat a non-idempotent transaction after an ambiguous timeout.
- How would idempotency and reconciliation prevent duplicate effects?
- What would you change?

---

## 46. Scenario-Based Questions — Logging, Detection & Production Response

**S41. Account Takeover Without Logs**
Account takeover occurred, but logs contain only successful HTTP status codes.
- Which security events and context were missing?
- What would you add?

**S42. Tokens in Logs**
Logs contain bearer tokens, passwords, and personal data.
- How would you contain exposure and redesign redaction?
- What would you change?

**S43. Log Injection**
Attackers inject line breaks into a username and forge log entries.
- How should structured logging and encoding address this?
- What would you fix?

**S44. Authorization Denial Surge**
Authorization denials surge after a deployment.
- How would you distinguish an attack from a policy regression?
- What would you do?

**S45. Alert Fatigue**
A critical alert fires thousands of times and responders ignore it.
- How would aggregation, thresholds, and runbooks improve actionability?
- What would you change?

**S46. Log Deletion**
An attacker deletes local logs after compromising a server.
- How should log transport, access control, and integrity change?
- What would you implement?

**S47. Logging Platform Outage**
The logging platform is unavailable.
- Should sensitive transactions continue, fail, or buffer audit records?
- What would you decide?

**S48. Noisy Scanner Findings**
A scanner reports hundreds of findings with identical severity.
- How would you prioritize using reachability, exposure, and business impact?
- What would you change?

---

## 47. Scenario-Based Questions — .NET Implementation

**S49. Authorize Without Ownership**
An ASP.NET Core controller uses `[Authorize]` but does not check whether the user owns the resource.
- Which policy or handler design would you use?
- What would you change?

**S50. Raw SQL Fragment**
An EF Core query is parameterized until a raw SQL fragment is added for filtering.
- How would you preserve safe dynamic behavior?
- What would you fix?

**S51. Developer Exception Page in Production**
An ASP.NET Core application exposes Developer Exception Page in production.
- Which environment and middleware configuration failed?
- What would you change?

**S52. Mass Assignment in Model Binding**
Model binding updates every property on an entity received from the client.
- How would DTOs and explicit mapping prevent mass assignment?
- What would you change?

**S53. Weak Custom Password Hasher**
A custom password hasher is fast but uses one SHA-256 operation.
- Which framework abstraction should replace it?
- What would you change?

**S54. Fail-Open on Authorization Dependency**
A service catches `Exception`, returns success, and continues after a failed authorization dependency.
- How would you redesign the failure path?
- What would you change?

**S55. Ephemeral Data Protection Keys**
A Data Protection key ring is ephemeral across container restarts, invalidating every authentication cookie.
- How should key persistence and protection work?
- What would you change?

**S56. In-Memory Rate Limiting**
A rate limiter uses in-memory counters across many instances.
- When is local limiting sufficient, and when is coordinated enforcement needed?
- What would you change?

---

## 48. Scenario-Based Questions — Senior & Architect

**S57. Top 10 Scan as Proof of Security**
An organization treats passing an OWASP Top 10 scan as proof that an application is secure.
- How would you build a risk-based verification program?
- What would you do?

**S58. Security Controls Add Latency**
Security controls add substantial latency to every request.
- How would you preserve enforcement while redesigning policy, key, and logging dependencies?
- What would you change?

**S59. Inconsistent Authorization**
Hundreds of services implement authorization differently.
- Which controls should become platform capabilities, and which decisions must remain domain-owned?
- What would you do?

**S60. Regulated Tenant Isolation**
A multi-tenant SaaS platform needs stronger isolation for a regulated customer.
- Which identity, data, key, compute, and audit boundaries would you evaluate?
- What would you design?

**S61. Supply Chain Incident**
A supply-chain incident affects a widely used package across the portfolio.
- How would inventory, ownership, containment, and coordinated recovery operate?
- What would you do?

**S62. Disabled Security Checks**
Teams disable pipeline security checks because they are slow and noisy.
- How would you improve signal, feedback speed, exception handling, and ownership?
- What would you change?

**S63. Unpatchable Legacy Application**
A legacy application cannot be patched quickly and processes sensitive data.
- How would you combine segmentation, virtual patching, monitoring, and modernization?
- What would you do?

**S64. Central Authorization Outage**
A central authorization platform becomes unavailable.
- Which decisions can be cached or enforced locally without creating unsafe fail-open behavior?
- What would you design?

---

## 49. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Missing resource ownership check
```csharp
[Authorize]
[HttpGet("/orders/{id}")]
public IActionResult GetOrder(int id)
{
    return Ok(_db.Orders.Find(id));
}
```

**(S)** SQL string concatenation
```csharp
var sql = "SELECT * FROM Users WHERE Email = '" + email + "'";
var users = _db.Users.FromSqlRaw(sql).ToList();
```

**(S)** Overposting
```csharp
[HttpPost]
public IActionResult Update(User user)
{
    _db.Users.Update(user);
    _db.SaveChanges();
    return Ok();
}
```

**(S)** Weak password hashing
```csharp
var hash = Convert.ToBase64String(
    SHA256.HashData(Encoding.UTF8.GetBytes(password)));
```

**(S)** Wildcard CORS with credentials
```csharp
app.UseCors(policy => policy
    .AllowAnyOrigin()
    .AllowCredentials()
    .AllowAnyHeader()
    .AllowAnyMethod());
```

**(S)** Developer exception page in all environments
```csharp
app.UseDeveloperExceptionPage();
```

**(S)** Fail-open authorization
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

**(S)** Cookie missing Secure and HttpOnly
```csharp
Response.Cookies.Append("session", token, new CookieOptions
{
    SameSite = SameSiteMode.Lax
});
```

**(S)** Token logged
```csharp
_logger.LogInformation("Auth header: {Header}",
    Request.Headers.Authorization);
```

**(S)** Redirect without validation
```csharp
return Redirect(Request.Query["returnUrl"]);
```

**(S)** Deserialization of arbitrary type
```csharp
var obj = JsonSerializer.Deserialize<object>(payload);
```

**(S)** Unsafe file path
```csharp
var path = Path.Combine(uploadDir, file.FileName);
await using var stream = File.Create(path);
await file.CopyToAsync(stream);
```

**(S)** No rate limiting on login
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

**(S)** Session not rotated after login
```csharp
HttpContext.Session.SetString("userId", user.Id);
return Ok();
```

**(S)** Catch-all swallowing exceptions
```csharp
try { await _service.ProcessAsync(); }
catch { /* ignore */ }
return Ok();
```

**(S)** Missing antiforgery
```csharp
[HttpPost("/transfer")]
public IActionResult Transfer(TransferRequest request)
{
    return Ok();
}
```

**(S)** Hardcoded encryption key
```csharp
var key = Encoding.UTF8.GetBytes("MySuperSecretKey1234567890");
```

**(S)** SSRF through user URL
```csharp
var content = await _httpClient.GetStringAsync(request.Url);
```

**(S)** Trusting client-supplied tenant
```csharp
var tenantId = Request.Headers["X-Tenant-Id"];
var orders = _db.Orders.Where(o => o.TenantId == tenantId).ToList();
```

---

## 50. Real-World Scenario Scripts

**S65. The IDOR Outbreak**
A penetration test reveals users can access other users' records.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S66. The Misconfigured Cloud Bucket**
An S3 bucket with sensitive exports becomes public.
- How would you detect?
- What would you contain?
- How would you prevent?

**S67. The Supply Chain Attack**
A malicious package is published under a trusted name.
- How would you detect?
- What would you contain?
- How would you prevent?

**S68. The Key Exposure**
A signing key is found in source control.
- What would you rotate?
- What would you investigate?
- How would you communicate?

**S69. The Injection Flaw**
A new feature introduces SQL injection.
- How would you detect?
- What would you fix?
- How would you test?

**S70. The Design Flaw**
A coupon can be reused through concurrent requests.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S71. The Authentication Bypass**
A password-reset flow allows account takeover.
- How would you investigate?
- What would you fix?
- How would you test?

**S72. The Integrity Failure**
A CDN-hosted script is compromised.
- How would you detect?
- What would you contain?
- How would you prevent?

**S73. The Detection Gap**
An attacker operates for weeks without detection.
- How would you investigate?
- What logging would you add?
- How would you improve detection?

**S74. The Fail-Open Incident**
An authorization service outage grants unauthorized access.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S75. The Scanner Noise Problem**
Security scanners produce hundreds of findings.
- How would you prioritize?
- What would you fix first?
- How would you reduce noise?

**S76. The Legacy Application**
A legacy application cannot be patched quickly.
- How would you mitigate?
- What compensating controls would you add?
- How would you modernize?

**S77. The Multi-Tenant Leak**
A query returns another tenant's data.
- How would you investigate?
- What controls would you add?
- How would you test?

**S78. The CI/CD Compromise**
An attacker publishes a malicious artifact through the pipeline.
- How would you detect?
- What would you contain?
- How would you prevent?

**S79. The Cryptography Migration**
A system uses deprecated algorithms.
- How would you plan the migration?
- What would you change first?
- How would you validate?

**S80. The Security Program**
An organization wants to move beyond checklist security.
- How would you measure risk reduction?
- What would you prioritize?
- How would you build a sustainable program?

---