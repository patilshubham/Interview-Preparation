# OAuth 2.0, Authentication & Authorization — Interview Question Bank

**Purpose:** An interview-ready question bank covering identity fundamentals, OAuth 2.0, OpenID Connect, token validation, authorization models, session management, client and workload identity, and identity architecture. Questions progress from foundational concepts to senior, lead, and architect-level reasoning. They emphasize accurate protocol understanding, practical engineering judgment, trade-offs, and production failure modes.

**How to use:** Difficulty markers indicate expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation; **(Code)** asks the candidate to inspect a snippet. Discussion bullets are prompts, not mandatory sub-questions. The bank focuses on identity and access management; general .NET runtime, ASP.NET Core hosting, and web-platform fundamentals belong in their respective banks.

---

## Table of Contents

1. [Identity Fundamentals](#1-identity-fundamentals)
2. [Authorization Models](#2-authorization-models)
3. [OAuth 2.0 Purpose, Roles & Clients](#3-oauth-20-purpose-roles--clients)
4. [OAuth Artifacts & Scopes](#4-oauth-artifacts--scopes)
5. [OAuth 2.0 Flows](#5-oauth-20-flows)
6. [OpenID Connect](#6-openid-connect)
7. [Token Types & Intended Use](#7-token-types--intended-use)
8. [JWT Structure & Validation](#8-jwt-structure--validation)
9. [Signing Keys, Rotation & Trust](#9-signing-keys-rotation--trust)
10. [Opaque Token Validation](#10-opaque-token-validation)
11. [Refresh Token Security](#11-refresh-token-security)
12. [Revocation, Logout & Session Termination](#12-revocation-logout--session-termination)
13. [Consent & Scope Governance](#13-consent--scope-governance)
14. [API Authorization](#14-api-authorization)
15. [Browser Application Patterns](#15-browser-application-patterns)
16. [Native & Mobile Applications](#16-native--mobile-applications)
17. [Service-to-Service Authentication](#17-service-to-service-authentication)
18. [ASP.NET Core Authentication & Authorization](#18-aspnet-core-authentication--authorization)
19. [OAuth 2.0 Threat Model](#19-oauth-20-threat-model)
20. [Security Best Current Practice](#20-security-best-current-practice)
21. [Sender-Constrained Tokens & Advanced Request Protection](#21-sender-constrained-tokens--advanced-request-protection)
22. [Token Exchange & Delegation](#22-token-exchange--delegation)
23. [Claims & Authorization Design](#23-claims--authorization-design)
24. [Fine-Grained Authorization](#24-fine-grained-authorization)
25. [Multi-Tenant Identity](#25-multi-tenant-identity)
26. [Federation](#26-federation)
27. [Session Management](#27-session-management)
28. [Key & Secret Lifecycle](#28-key--secret-lifecycle)
29. [API Gateway & Service Authentication Patterns](#29-api-gateway--service-authentication-patterns)
30. [Performance, Reliability & Observability](#30-performance-reliability--observability)
31. [Identity Boundary & Authorization Architecture](#31-identity-boundary--authorization-architecture)
32. [Zero Trust & Enterprise Identity](#32-zero-trust--enterprise-identity)
33. [Identity Provider Evaluation & Governance](#33-identity-provider-evaluation--governance)
34. [Legacy Modernization](#34-legacy-modernization)
35. [Testing](#35-testing)
36. [Code Reading & Debugging](#36-code-reading--debugging)
37. [Scenario-Based Interviews](#37-scenario-based-interviews)

---

## 1. Identity Fundamentals

### Q1.1 [J] — Identity and Credentials
**What is a digital identity, and how do credentials help establish control of that identity?**
- Distinguish an identity record from the evidence used to authenticate a subject.

### Q1.2 [J] — Principals and Claims
**What are a principal and a claim, and how can an application use them after authentication?**
- Explain why a claim is an assertion with an issuer and context, not automatically a trustworthy authorization decision.

### Q1.3 [J] — Authentication vs. Authorization
**How does authentication differ from authorization?**
- Give an example in which authentication succeeds but authorization fails.

### Q1.4 [J] — Delegated Authorization
**What does delegated authorization allow a client to do, and how is it different from giving the client the user's credentials?**

### Q1.5 [M] — Federation and SSO
**What are identity federation and Single Sign-On (SSO), and how are they related without being the same thing?**
- Describe how federation establishes trust between identity domains and how SSO depends on session and application behavior.

### Q1.6 [M] — Authentication Factors
**What are knowledge, possession, and inherence factors, and what makes an authentication process multi-factor?**
- Explain why two methods from the same factor category do not automatically constitute MFA.

### Q1.7 [M] — Passwordless and Step-Up Authentication
**What is passwordless authentication, and how does step-up authentication address higher-risk actions?**
- Discuss phishing resistance, user experience, and risk-based triggers.

### Q1.8 [S] — Identity Boundaries in Distributed Systems
**In a distributed system, which responsibilities normally belong to the identity provider, the API, and the business domain?**
- Distinguish proof of identity, token issuance, coarse-grained access, and resource-specific business rules.

### Q1.9 [S] — Least Privilege and Default Deny
**How do least privilege and deny-by-default shape an authorization design?**
- Discuss explicit exceptions, safe failure behavior, and how to avoid accidentally granting access when policy evaluation fails.

### Q1.10 [L] (Scenario) — Explaining Identity Boundaries
**Scenario:** A product team treats successful login as proof that a user can perform every action in the application.

**Question:** How would you explain and document the boundary between authentication, identity data, and application authorization?
- What responsibilities should be standardized platform-wide, and what should remain domain-owned?

---

## 2. Authorization Models

### Q2.1 [J] — Role-Based Access Control
**What is Role-Based Access Control (RBAC), and what kinds of authorization problems does it handle poorly?**
- Consider role explosion, resource-specific conditions, and separation of duties.

### Q2.2 [M] — Claims, Roles, and Permissions
**How do claims, roles, and permissions differ, and how should an application avoid treating them as interchangeable?**

### Q2.3 [M] — Attribute-Based Access Control
**What is Attribute-Based Access Control (ABAC), and when are attributes a better fit than fixed roles?**
- Consider attribute provenance, freshness, policy complexity, and auditability.

### Q2.4 [M] — Resource-Based Authorization
**What is resource-based authorization, and why may a decision need to inspect the specific resource being accessed?**

### Q2.5 [S] — RBAC, ABAC, and Relationship-Based Authorization
**Compare RBAC, ABAC, and relationship-based access control. What characteristics of the domain would lead you to choose or combine them?**

### Q2.6 [S] — Policy Decision and Enforcement Points
**What are a Policy Decision Point (PDP) and a Policy Enforcement Point (PEP), and how do they cooperate?**
- Explain what happens when the decision service is unavailable and how the enforcement point should fail for high-risk operations.

### Q2.7 [S] — Central Policy, Local Enforcement
**How can policy be centrally governed while authorization is enforced close to the protected resource?**
- Discuss versioning, distribution, caching, domain ownership, and safe rollout.

### Q2.8 [S] — Authorization Decision Caching
**When is it safe to cache authorization decisions, and how would you control staleness after a permission or relationship changes?**

### Q2.9 [S] — Explainable Decisions
**What evidence should an authorization decision expose for troubleshooting and audit without leaking sensitive policy data?**

### Q2.10 [L] (Scenario) — Multi-Tenant Authorization Design
**Scenario:** A multi-tenant SaaS platform has common platform permissions, tenant-specific rules, and resource-level ownership constraints.

**Question:** Design an authorization model that preserves tenant isolation while allowing domain teams to evolve independently.
- Which policies and attributes would be centrally governed?
- How would you roll out policy changes and prove that the right resources remain protected?

### Q2.11 [A] (Scenario) — Authorization Governance at Scale
**Scenario:** Several domain teams want independent authorization rules, but duplicated rules have begun to diverge.

**Question:** How would you establish shared guardrails without turning the policy platform into a delivery bottleneck?
- Define ownership, review, versioning, exception handling, and measurable governance outcomes.

---

## 3. OAuth 2.0 Purpose, Roles & Clients

### Q3.1 [J] — OAuth's Purpose
**What problem does OAuth 2.0 solve, and what does delegated access mean in practice?**

### Q3.2 [J] — OAuth Roles
**What are the resource owner, client, authorization server, and resource server, and how do they interact in a typical authorization-code flow?**

### Q3.3 [M] — OAuth vs. Authentication
**Why is OAuth 2.0 an authorization framework rather than, by itself, an end-user authentication protocol?**
- What standardized identity information and login semantics does OpenID Connect add?

### Q3.4 [M] — Public and Confidential Clients
**What distinguishes a public client from a confidential client, and why is the distinction based on the ability to protect credentials rather than on whether the software is trusted?**
- Explain why a secret embedded in an SPA or mobile package cannot be treated as confidential.

### Q3.5 [M] — First-Party and Third-Party Clients
**How do first-party and third-party clients differ in ownership, trust, consent, and governance, and why does neither label replace a threat model?**

### Q3.6 [S] — Client Types and Flow Selection
**How should flow selection differ for browser-based, native, server-side, and machine clients?**
- Base the decision on client capability and threat model, not merely on organizational ownership.

### Q3.7 [S] — OAuth Endpoints and Discovery
**What are the main OAuth/OIDC endpoints, and how should a client discover the correct endpoints and signing keys?**
- Distinguish authorization-server metadata from the JWKS URI and explain why endpoint URLs should not be guessed or accepted from an untrusted token.

### Q3.8 [L] (Scenario) — Client Registration Standards
**Scenario:** A platform contains SPAs, server-rendered applications, mobile apps, partner integrations, and scheduled workers.

**Question:** What registration policies would you establish for each client category, and how would you govern exceptions for legacy or partner clients?
- Consider redirect URIs, grant types, authentication methods, scopes, ownership, and credential rotation.

---

## 4. OAuth Artifacts & Scopes

### Q4.1 [J] — Authorization Code
**What is an authorization code, and why should it be short-lived, bound to the client and redirect URI, and usable only once?**

### Q4.2 [J] — Access Token
**What does an access token represent, and how does a resource server use it to determine whether a request may proceed?**

### Q4.3 [J] — Refresh Token
**What does a refresh token allow a client to do, and why should it be protected more carefully than a short-lived access token?**

### Q4.4 [M] — Client Credentials
**What credentials or client assertions can authenticate a confidential client, and how does that differ from the access token issued to it?**

### Q4.5 [M] — Scope and Consent
**What is a scope, and how does it relate to the permissions a client requests and the authorization server grants?**
- Explain why requesting a scope does not guarantee that consent is granted or that every operation is authorized.

### Q4.6 [S] — Scopes vs. Application Permissions
**How do delegated scopes differ from application permissions or roles assigned to a workload?**
- Design examples for both user-delegated access and app-only access.

### Q4.7 [S] — Least-Privilege Scope Taxonomy
**How would you design scopes for a large API estate so that they express useful capabilities without becoming excessively broad or fragmented?**

### Q4.8 [S] — Incremental and Administrator Consent
**How do incremental consent, user consent, and administrator consent differ, and what controls are important in a multi-tenant product?**

### Q4.9 [L] (Scenario) — Governing Scope Growth
**Scenario:** Teams keep adding overlapping scopes, and client registrations accumulate permissions that their applications no longer use.

**Question:** How would you govern scope additions, detect over-privileged clients, and retire obsolete permissions safely?

---

## 5. OAuth 2.0 Flows

### Q5.1 [J] — Authorization Code with PKCE
**Walk through Authorization Code with PKCE from authorization request to token exchange. What does the code challenge bind together?**
- Explain why PKCE is important for public clients and beneficial beyond only one client category.

### Q5.2 [J] — Client Credentials Grant
**How does the Client Credentials grant work, and when is it appropriate?**
- What should the API use to authorize the client, and what user context is absent?

### Q5.3 [M] — Device Authorization Grant
**How does the Device Authorization grant work, and which devices or interaction constraints make it appropriate?**
- Explain polling interval, expiry, user denial, and the `slow_down` response.

### Q5.4 [M] — Refresh Token Grant
**How does a refresh-token grant obtain a new access token, and what security controls are needed around rotation, sender constraint, and reuse detection?**

### Q5.5 [S] — Flow Selection and Deprecated Grants
**How would you choose a grant for a given client capability, and why are the Implicit and Resource Owner Password Credentials grants not appropriate for new designs?**
- Explain the role of Authorization Code with PKCE and client credentials where applicable; avoid implying that one flow fits every client.

### Q5.6 [S] — `state`, `nonce`, and PKCE
**What do `state`, OIDC `nonce`, and the PKCE verifier each protect, and at what point is each value validated?**
- Distinguish client-side authorization-response correlation/CSRF protection, ID-token request binding, and authorization-code interception or injection mitigation.

### Q5.7 [S] (Scenario) — Authorization-Code Exchange Fails
**Scenario:** A SPA receives an authorization code, but the token endpoint rejects the exchange.

**Question:** How would you diagnose the failure systematically?
- Check redirect URI equality, verifier/challenge pairing, code expiry or reuse, client registration, issuer/endpoint configuration, and the actual protocol error without logging secrets.

### Q5.8 [S] (Scenario) — Intermittent `state` Mismatch
**Scenario:** Login fails intermittently with a `state` mismatch, especially with multiple tabs or behind a reverse proxy.

**Question:** How would you isolate whether the problem is correlation storage, concurrent transactions, cookies, callback routing, or proxy configuration?

### Q5.9 [S] (Scenario) — Unsafe Mobile OAuth Client
**Scenario:** A mobile app uses an embedded webview and ships a client secret in its package.

**Question:** How would you redesign authentication and phase out existing versions?
- Address system-browser authentication, Authorization Code with PKCE, redirect handling, telemetry, and forced-upgrade constraints.

### Q5.10 [L] (Scenario) — Platform Flow Standards
**Scenario:** Multiple teams use different OAuth grants, including flows no longer recommended for new deployments.

**Question:** How would you define the approved flow matrix and migrate exceptions without creating an uncontrolled long-term exemption process?

---

## 6. OpenID Connect

### Q6.1 [J] — OpenID Connect
**What is OpenID Connect (OIDC), and how does it use OAuth 2.0 to provide an interoperable authentication layer?**

### Q6.2 [J] — ID Token vs. Access Token
**What is an ID token, who is its intended audience, and why should an API normally require an access token instead?**

### Q6.3 [M] — UserInfo Endpoint
**What is the OIDC UserInfo endpoint, how is it called, and when might an application use it rather than rely only on ID-token claims?**

### Q6.4 [M] — Standard Identity Claims and Scopes
**What do `sub`, `name`, and `email` represent, and what do the `openid`, `profile`, and `email` scopes request?**
- Do not assume every requested optional claim will be returned or that email is a permanent, globally unique identifier.

### Q6.5 [S] — Authentication Context
**What do the OIDC `acr` and `amr` claims communicate, and what limitations should an application consider when using them for step-up or risk decisions?**

### Q6.6 [S] — Identity Provider and Application Sessions
**How does an identity-provider session differ from an application's local session, and why can ending one leave the other active?**

### Q6.7 [S] — OIDC Request Binding
**How do `state` and `nonce` differ in an OIDC authorization-code flow, and what should a client verify when the response returns?**

### Q6.8 [L] (Scenario) — OIDC Integration Standardization
**Scenario:** Dozens of applications use OIDC with inconsistent issuer, callback, claim-mapping, and environment settings.

**Question:** Which configuration and validation behaviors would you standardize, and how would you detect drift without assuming every application has the same session architecture?

---

## 7. Token Types & Intended Use

### Q7.1 [M] — Token Purpose
**Compare authorization codes, access tokens, ID tokens, and refresh tokens by purpose, intended consumer, sensitivity, and lifetime.**

### Q7.2 [S] — Bearer Tokens and Replay
**What makes a token a bearer credential, and what happens if an attacker obtains a copy?**
- Discuss TLS, secure storage, audience restriction, short lifetimes, and sender-constrained alternatives.

### Q7.3 [S] — JWT and Opaque Access Tokens
**How do JWT and opaque access tokens differ, and what security, latency, availability, and revocation trade-offs influence the choice?**

### Q7.4 [S] — Audience Restriction
**What is token audience restriction, and how does it reduce the impact of a token leaked to an unintended API?**

### Q7.5 [S] (Scenario) — Oversized Access Token
**Scenario:** An access token exceeds proxy or HTTP-header limits after hundreds of roles and group memberships are added.

**Question:** How would you reduce token size without weakening authorization?
- Evaluate compact permission representations, resource-specific claims, lookup or policy services, and the freshness and availability implications of each option.

### Q7.6 [L] (Scenario) — Token Architecture Across Services
**Scenario:** Several internal services demand incompatible token formats, audiences, and revocation guarantees.

**Question:** How would you define a common token contract while allowing legitimate differences for high-risk or legacy resources?

---

## 8. JWT Structure & Validation

### Q8.1 [J] — JWT Structure
**What is a JWT, and what are its compact serialization components?**
- Explain that a signed JWT is generally readable by anyone holding it unless it is separately encrypted; Base64url encoding is not encryption.

### Q8.2 [M] — JOSE Header, Payload, and Signature
**What information can appear in a JOSE header and payload, and what security property does a JWS signature provide?**
- Explain why header values such as `kid`, `jku`, or `x5u` must not be treated as trusted merely because they appear in a token.

### Q8.3 [M] — Signed vs. Encrypted Tokens
**How do a signed JWT/JWS and an encrypted JWT/JWE differ in integrity, authenticity, and confidentiality?**

### Q8.4 [S] — Registered and Application Claims
**What are registered JWT claims, and how should application-specific claims be named, sourced, and interpreted?**

### Q8.5 [S] — Resource-Server Validation
**Which checks should a resource server perform on an access token, and why are signature, issuer, audience, lifetime, and token-purpose checks distinct?**
- Include authorization after token validation; a valid token is not by itself proof that a particular operation is permitted.

### Q8.6 [S] — Time and Identifier Claims
**What do `exp`, `nbf`, `iat`, `iss`, `aud`, `sub`, and `jti` mean, and which of them must or should be checked for a given token profile?**
- Avoid treating every registered claim as universally required in every JWT profile; validate the requirements of the issuer and protocol being used.

### Q8.7 [S] — Algorithm and Key-Source Restrictions
**How should a JWT validator constrain acceptable signing algorithms and trusted keys, and how can algorithm-confusion or key-substitution vulnerabilities arise?**

### Q8.8 [S] — Clock Skew
**What is clock skew in token validation, and how would you set a narrow, justified tolerance while diagnosing clock-synchronization defects?**

### Q8.9 [S] (Scenario) — Token for the Wrong API
**Scenario:** An API accepts a cryptographically valid token issued for a different API.

**Question:** Which validation boundary failed, and how would you assess every service for the same defect?

### Q8.10 [S] (Scenario) — JWT Key Reference Manipulation
**Scenario:** A request contains a signed-token-like value with an unfamiliar `kid` and a key URL supplied in its header.

**Question:** How should the validator handle unknown key identifiers and key-source metadata without fetching keys from attacker-controlled locations?

### Q8.11 [L] (Scenario) — Fleet-Wide JWT Validation Standard
**Scenario:** Teams have independently configured token validation, and some services have relaxed issuer or audience checks.

**Question:** What settings, approved exceptions, automated checks, and deployment controls would you enforce across the fleet?

---

## 9. Signing Keys, Rotation & Trust

### Q9.1 [S] — Symmetric and Asymmetric Signing
**How do symmetric and asymmetric token-signing approaches differ, and why is asymmetric signing often useful when many independent APIs validate tokens?**
- Discuss trust distribution and private-key custody without claiming that one algorithm family is universally mandatory for OAuth.

### Q9.2 [S] — `kid` and JWKS
**What is `kid`, what is a JWKS document, and how should a validator use trusted discovery metadata and cache signing keys?**

### Q9.3 [S] — Planned Key Rotation
**How would you rotate an identity provider's signing key while allowing old and new tokens to validate during a controlled overlap?**
- Consider publication timing, token lifetime, cache refresh, and removal of the old key.

### Q9.4 [S] — Unknown-Key Refresh and Fail-Closed Behavior
**What should happen when a token references an unknown `kid`, and how can a validator refresh keys without enabling a request-triggered fetch storm or trusting arbitrary key material?**

### Q9.5 [S] (Scenario) — Signing-Key Rollover Outage
**Scenario:** API requests begin failing immediately after a planned signing-key rollover.

**Question:** How would you restore service safely and prevent recurrence?
- Inspect metadata, JWKS publication, cache behavior, clock and deployment timing, and validation errors before bypassing signature verification.

### Q9.6 [S] — Emergency Key Rollover
**What differs between a planned key rotation and an emergency response to a suspected signing-key compromise?**
- Discuss trust removal, affected-token exposure, investigation, communication, and whether old tokens can safely remain accepted.

### Q9.7 [L] (Scenario) — Multi-Region Key Lifecycle
**Scenario:** An identity platform serves APIs from multiple regions with independent caches and staggered deployments.

**Question:** Design key distribution and rotation so that normal rollover is reliable and emergency revocation can be executed with a known maximum propagation delay.

### Q9.8 [A] (Scenario) — Suspected Signing-Key Compromise
**Scenario:** A signing private key may have been exposed, and the identity service operates across several regions.

**Question:** How would you contain the incident, decide what to distrust, coordinate recovery, and reduce the future blast radius?

---

## 10. Opaque Token Validation

### Q10.1 [S] — Token Introspection
**What is OAuth token introspection, and what information can a resource server obtain from the authorization server?**

### Q10.2 [S] — Meaning of `active`
**What does an introspection response with `active: true` indicate, and what additional checks may still be required by the resource server?**
- Treat the precise meaning of `active` as dependent on the authorization server's implementation and contract.

### Q10.3 [S] — Securing Introspection
**How should an introspection endpoint authenticate and authorize its callers, and why should it avoid leaking information about arbitrary tokens?**

### Q10.4 [S] — Introspection Caching
**How would you choose an introspection cache lifetime based on revocation freshness, latency, authorization-server availability, and token risk?**

### Q10.5 [S] (Scenario) — Introspection Dependency Failure
**Scenario:** Every API request performs remote introspection, and the endpoint becomes slow or unavailable.

**Question:** How would you preserve the required security posture while controlling latency and failure propagation?
- Compare bounded caching, timeouts, concurrency limits, circuit breaking, and a change to the token-validation model.

### Q10.6 [L] (Scenario) — High-Throughput Token Validation
**Scenario:** An API processes high request volume but has a strict revocation objective.

**Question:** Would you choose local JWT validation, introspection, or a hybrid design, and how would you verify the real revocation window under load?

---

## 11. Refresh Token Security

### Q11.1 [S] — Rotation and Reuse Detection
**How does refresh-token rotation work, and how can reuse detection indicate replay or theft?**
- Explain token-family handling, atomic updates, and the possibility of legitimate parallel-refresh races.

### Q11.2 [S] — Revocation and Lifetime
**How do absolute and inactivity lifetimes differ, and how should refresh-token revocation interact with user sign-out, account disablement, and risk events?**

### Q11.3 [S] — Client and Sender Binding
**What does binding a refresh token to a client or cryptographic key mean, and when does it provide meaningful protection?**

### Q11.4 [S] — Secure Storage
**How should browser, mobile, and server applications store refresh tokens, and what storage or logging patterns should be prohibited?**

### Q11.5 [S] (Scenario) — Refresh-Token Reuse
**Scenario:** A rotated refresh token is presented again, but the client reports that multiple tabs or requests may have refreshed concurrently.

**Question:** How would you distinguish a replay attack from a client race, and what containment behavior is appropriate?
- Consider revoking the affected token family, forcing reauthentication, recording the event, and preventing repeated legitimate races.

### Q11.6 [L] (Scenario) — Mobile Refresh-Token Security
**Scenario:** A mobile application must remain signed in for long periods while limiting damage from a compromised device.

**Question:** Design refresh-token storage, lifetime, rotation or sender constraint, and recovery policies that balance risk and usability.

### Q11.7 [A] (Scenario) — Global Replay Detection
**Scenario:** Refresh-token use is distributed across multiple regions, and replay detection must work consistently without frequently locking out legitimate users.

**Question:** How would you coordinate token-family state, handle concurrent requests, and set an explicit consistency and response-time objective?

---

## 12. Revocation, Logout & Session Termination

### Q12.1 [S] — Token Revocation Endpoint
**What does the OAuth token revocation endpoint do, and what guarantees does a client have about how quickly a resource server stops accepting a revoked token?**

### Q12.2 [S] — Revoking JWT Access
**Why does revoking a self-contained JWT not automatically invalidate copies already held by APIs, and which patterns can reduce that window?**
- Consider shorter lifetimes, introspection, revocation events, deny lists for selected high-risk tokens, and live policy checks.

### Q12.3 [S] — Sign-Out Boundaries
**How do local application sign-out, identity-provider sign-out, and token revocation differ?**

### Q12.4 [S] — Front-Channel and Back-Channel Logout
**How do front-channel and back-channel logout differ, and what delivery, browser, and application-session limitations should be considered?**

### Q12.5 [S] (Scenario) — Access Persists After Logout
**Scenario:** A user signs out of one application but remains signed in to the identity provider and continues to use another application.

**Question:** Trace the relevant application sessions, identity-provider session, and tokens, then define the logout experience the system can reliably promise.

### Q12.6 [S] (Scenario) — Immediate Privilege Removal
**Scenario:** An administrator's privileges must be removed during an incident, but the administrator already has valid JWTs and active sessions.

**Question:** Which session, token, policy, and cache controls would you use, and how would you verify the maximum time until access is denied?

### Q12.7 [L] (Scenario) — Distributed Revocation Strategy
**Scenario:** Security requires fast revocation while product availability and API latency have strict objectives.

**Question:** Define different revocation guarantees for different risk levels and explain the resulting consistency, performance, and availability trade-offs.

---

## 13. Consent & Scope Governance

### Q13.1 [S] — Consent Phishing
**What is consent phishing, how can an attacker exploit legitimate OAuth consent screens, and which preventive and detective controls are effective?**
- Cover publisher verification, permission-risk review, administrator consent policies, consent auditing, and revocation of malicious grants.

### Q13.2 [S] — Permission Review and Least Privilege
**How would you identify clients whose granted permissions exceed their current needs, and how would you remove those grants safely?**

### Q13.3 [S] — Scope Governance
**What standards should govern scope ownership, naming, granularity, documentation, deprecation, and compatibility?**

### Q13.4 [L] (Scenario) — Consent at Enterprise Scale
**Scenario:** Different business units have different consent practices, and a third-party integration requests broad permissions without a clear business owner.

**Question:** Design an approval and ongoing-review model that distinguishes delegated consent from app-only privilege and provides an auditable exception path.

---

## 14. API Authorization

### Q14.1 [M] — Scope, Role, and Permission Checks
**How do scope, role, and permission checks differ at an API boundary?**
- Explain why scope validation alone may not authorize access to a particular resource instance.

### Q14.2 [S] — Resource Ownership
**How should an API enforce ownership, tenant membership, and other resource-specific rules after validating an access token?**

### Q14.3 [S] — Policy-Based Authorization
**How does policy-based authorization work, and when should a policy invoke resource- or domain-specific checks?**

### Q14.4 [S] — Coarse- and Fine-Grained Decisions
**How would you divide authorization between the gateway, service boundary, and domain logic without relying on a single coarse decision for every operation?**

### Q14.5 [S] (Scenario) — Scope Check Allows Cross-Resource Access
**Scenario:** An API checks for `invoice.write`, but any user with that scope can edit invoices belonging to other customers.

**Question:** Where should resource authorization occur, and how would you identify similar object-level access-control gaps across the API?

### Q14.6 [S] (Scenario) — Valid Token, `403` Response
**Scenario:** A request has a valid access token but receives `403 Forbidden`.

**Question:** How would you distinguish scope, role, tenant, resource-policy, and business-rule failures without confusing authentication failure with authorization denial?

### Q14.7 [S] (Scenario) — Gateway-Only Authorization
**Scenario:** A gateway validates tokens and applies route rules, while internal services trust any request that reaches them.

**Question:** What happens if an internal service is reachable through another path, and how can you enforce a real service security boundary without centralizing every domain rule?

### Q14.8 [S] — Relationship-Based Resource Access
**How would you model a rule such as “a user can read a document if they belong to its owning team,” and how would you keep the relationship data and decision auditable?**

### Q14.9 [L] (Scenario) — Microservice Authorization Architecture
**Scenario:** A platform has a gateway, many domain services, and a shared policy engine.

**Question:** Define which checks belong at each layer, how services prove that the correct enforcement occurred, and how policy changes can be rolled out safely.

---

## 15. Browser Application Patterns

### Q15.1 [S] — SPA Authorization Code with PKCE
**How does a single-page application use Authorization Code with PKCE, and what risks remain when access tokens are available to browser JavaScript?**

### Q15.2 [S] — Backend for Frontend
**What is a Backend for Frontend (BFF), and how does it change where OAuth tokens are held and where browser requests are authenticated?**
- Include the residual risks of XSS, CSRF, session theft, and compromise of the BFF itself.

### Q15.3 [S] — Cookie Security and CSRF
**How do `Secure`, `HttpOnly`, and `SameSite` cookie attributes help, and why do they not by themselves eliminate every CSRF risk?**
- Explain when an antiforgery token, origin validation, or additional request controls are appropriate.

### Q15.4 [S] — Browser Token Exposure
**How can XSS expose browser-held tokens, and which preventive controls reduce the likelihood and impact of token theft?**

### Q15.5 [S] (Scenario) — BFF Has CSRF Exposure
**Scenario:** A BFF keeps OAuth tokens server-side, but a cookie-authenticated transfer endpoint accepts cross-site POST requests.

**Question:** How would you redesign the endpoint's request protections, and how would you test that legitimate and malicious cross-site requests behave correctly?

### Q15.6 [S] (Scenario) — Cookie Fails Across Sites
**Scenario:** Authentication works locally, but a production callback no longer carries the expected cookie.

**Question:** How would you diagnose `SameSite`, `Secure`, domain/path scope, HTTPS termination, browser restrictions, and proxy forwarding without weakening cookie protections indiscriminately?

### Q15.7 [L] (Scenario) — Choosing a Browser Architecture
**Scenario:** A new application could use browser-held OAuth tokens, a BFF, or a server-side session.

**Question:** Choose a pattern based on the threat model, application topology, scale, operational constraints, and user experience; identify what evidence would cause you to revisit the decision.

---

## 16. Native & Mobile Applications

### Q16.1 [S] — System Browser vs. Embedded WebView
**Why do native OAuth clients generally use an external system browser rather than an embedded webview?**
- Consider credential exposure, SSO, browser security controls, and the ability of an app to inspect or manipulate login interaction.

### Q16.2 [S] — Native Redirect URIs
**Compare claimed HTTPS redirects, private-use URI schemes, and loopback redirects where applicable. What interception or redirect-collision risks does each have?**

### Q16.3 [S] — PKCE for Native Clients
**What does PKCE protect in a native-app authorization flow, and what does it not protect if the device or application is fully compromised?**

### Q16.4 [S] — Secure Token Storage
**How should a mobile application store refresh tokens and other sensitive credentials using platform capabilities, and what must the application do when a device is lost or compromised?**

### Q16.5 [S] (Scenario) — Custom Scheme Can Be Claimed by Another App
**Scenario:** Another installed app can register the same private URI scheme as your OAuth client.

**Question:** How would you reduce the risk, and what redirect strategy would you migrate to where platform support permits?

### Q16.6 [L] (Scenario) — Mobile Identity Standards
**Scenario:** A company operates iOS and Android applications with different release cadences and identity-provider integrations.

**Question:** What would you standardize across applications, and where would platform-specific behavior or staged client migration be necessary?

---

## 17. Service-to-Service Authentication

### Q17.1 [S] — Workload Identity
**What is workload identity, and how does it reduce the risks associated with static client secrets?**
- Distinguish workload authentication from the permissions granted to that workload.

### Q17.2 [S] — Client Authentication Methods
**Compare client secrets, mutual TLS, private-key JWT, and platform-provided workload or managed identity. What determines the appropriate choice?**

### Q17.3 [S] — App-Only vs. User-Delegated Access
**Why does a Client Credentials token normally represent a client or workload rather than a signed-in user?**
- How should an API audit workload actions and represent an originating user when a separate, valid delegation mechanism exists?

### Q17.4 [S] (Scenario) — Background Worker Without a User
**Scenario:** A scheduled worker must call a protected API, but no user is signed in when the job runs.

**Question:** Choose the identity and grant, define its least-privilege permissions, and design audit records that distinguish the workload from any business initiator.

### Q17.5 [S] (Scenario) — Secrets Duplicated Across Deployments
**Scenario:** A client secret has been copied to hundreds of workloads and cannot be rotated without a coordinated deployment.

**Question:** Design a migration to workload identity or asymmetric client authentication, including staged cutover, fallback constraints, and verification that the old secret is no longer accepted.

### Q17.6 [L] (Scenario) — Service Identity Standards
**Scenario:** A microservice estate contains managed cloud workloads, on-premises services, and legacy jobs that cannot yet use workload federation.

**Question:** Define the target identity standard and the time-bounded exception process for systems that cannot meet it immediately.

---

## 18. ASP.NET Core Authentication & Authorization

### Q18.1 [M] — Authentication Middleware
**Where do authentication and authorization middleware fit in an ASP.NET Core request pipeline, and what can go wrong if their order is inappropriate?**
- Relate the explanation to the application's actual endpoint-routing and middleware configuration.

### Q18.2 [M] — Authentication Schemes and Handlers
**What are authentication schemes, and how do cookie, OpenID Connect, and JWT Bearer handlers serve different purposes?**

### Q18.3 [S] — Authenticate, Challenge, and Forbid
**How do the default authenticate, challenge, and forbid schemes affect requests, and how can multiple schemes be selected intentionally?**

### Q18.4 [S] — Policies and Custom Requirements
**How do authorization policies, claims requirements, and custom authorization handlers fit together?**
- When should a requirement use resource-based authorization rather than only the authenticated principal?

### Q18.5 [S] — Fallback Policy and Default Deny
**What is a fallback authorization policy, and how can it help protect endpoints by default without accidentally breaking intended anonymous endpoints?**

### Q18.6 [S] (Scenario) — Authentication Callback Behind a Proxy
**Scenario:** OIDC login intermittently fails because a correlation cookie is missing behind a load balancer.

**Question:** How would you inspect callback routing, HTTPS termination, forwarded headers, cookie attributes, data protection keys, and multi-instance session behavior?

### Q18.7 [S] — Policy Testing
**How would you test ASP.NET Core authorization policies across anonymous, authenticated, insufficiently privileged, cross-tenant, and resource-owner cases?**

### Q18.8 [L] (Scenario) — Standardizing ASP.NET Core Security
**Scenario:** Many ASP.NET Core APIs have inconsistent authentication defaults, authorization attributes, and token validation.

**Question:** Which parts should be standardized in shared packages or templates, which must remain service-specific, and how would you measure adoption and detect insecure drift?

---

## 19. OAuth 2.0 Threat Model

### Q19.1 [S] — Code Interception and PKCE
**How can an attacker intercept or inject an authorization code, and how does PKCE limit the value of a stolen code?**

### Q19.2 [S] — Redirect URI Manipulation and Open Redirects
**Why must registered redirect URIs be validated precisely, and how can an open redirect in an otherwise trusted application undermine that protection?**

### Q19.3 [S] — Login CSRF and Response Injection
**What are login CSRF and authorization-response injection, and how should a client bind a response to the authentication transaction it initiated?**

### Q19.4 [S] — Mix-Up Attacks
**What is an OAuth/OIDC mix-up attack, and what checks or protocol mechanisms help a client avoid accepting a response from the wrong authorization server?**

### Q19.5 [S] — Token Replay and Leakage
**How can tokens leak through URLs, logs, browser storage, referrers, crash reports, or tracing systems, and how would you reduce both exposure and replay risk?**

### Q19.6 [S] — Refresh-Token Theft and Consent Phishing
**How do refresh-token rotation or sender constraint, consent governance, and monitoring address different stages of an OAuth compromise?**

### Q19.7 [S] (Scenario) — Untrusted Return URL
**Scenario:** A login callback redirects to a caller-supplied `returnUrl` without validating the destination.

**Question:** What attacks are possible, and how would you redesign return-path handling and audit comparable callbacks?

### Q19.8 [L] (Scenario) — Threat Modeling a Platform
**Scenario:** A platform supports browser, mobile, partner, and service clients, each with different trust assumptions.

**Question:** How would you build a threat model for each client type and prioritize mitigations by exploitability, impact, and exposure?

---

## 20. Security Best Current Practice

### Q20.1 [S] — Current OAuth Security Baseline
**What security requirements would you establish for new OAuth clients and resource servers, and how would you distinguish protocol requirements from organization-specific policy?**
- Consider Authorization Code with PKCE where appropriate, redirect validation, audience restriction, secure client authentication, and elimination of obsolete flows.

### Q20.2 [S] — Refresh-Token Protection Choice
**For public clients, under what conditions would you use refresh-token rotation with reuse detection, sender-constrained refresh tokens, or both?**
- Explain that the appropriate requirement depends on the authorization server, client capability, and current security profile; do not assume both controls are universally mandatory.

### Q20.3 [S] — Security Profiles and Exceptions
**How would you translate OAuth security guidance into enforceable client-registration defaults, resource-server checks, and exception policies?**

### Q20.4 [L] (Scenario) — Platform-Wide Security Audit
**Scenario:** An enterprise needs to assess a large OAuth deployment against current security best practice.

**Question:** How would you inventory clients and grants, evaluate token validation and redirect settings, prioritize findings, and roll out remediation with measurable risk reduction?

---

## 21. Sender-Constrained Tokens & Advanced Request Protection

### Q21.1 [S] — Proof of Possession and DPoP
**What is a sender-constrained access token, and how does Demonstrating Proof of Possession (DPoP) differ from a bearer-token design?**
- Explain the binding between the token and proof key, and the remaining risks if the client or key is compromised.

### Q21.2 [S] — Mutual-TLS-Bound Tokens
**How does OAuth mutual TLS client authentication and certificate-bound access tokens work, and what infrastructure constraints influence their suitability?**

### Q21.3 [S] — Operational Trade-Offs
**What key lifecycle, proxy, client-library, certificate, and recovery concerns must be considered before adopting sender-constrained tokens?**

### Q21.4 [S] — PAR and Signed Authorization Requests
**What are Pushed Authorization Requests (PAR) and JWT-secured authorization requests (JAR), and what distinct problems do they address?**
- Explain that PAR sends request parameters directly to the authorization server and returns a reference; JAR protects the request object cryptographically.

### Q21.5 [S] (Scenario) — Certificate Rotation Breaks Bound Tokens
**Scenario:** A certificate rotation causes requests using certificate-bound access tokens to fail.

**Question:** How would you diagnose the mismatch and design overlapping trust, coordinated rollout, and rollback for the next rotation?

### Q21.6 [L] (Scenario) — High-Assurance Client Profile
**Scenario:** Some clients handle high-value transactions, while others have lower risk and limited capacity to adopt stronger protections.

**Question:** Define a risk-based profile for sender constraint, PAR/JAR, client authentication, and rollout; identify where additional friction is justified.

### Q21.7 [A] (Scenario) — Choosing DPoP or mTLS
**Scenario:** An organization wants sender-constrained tokens for browser-adjacent, mobile, and machine-to-machine clients.

**Question:** How would you choose between DPoP and mTLS by client capability, key custody, TLS termination, deployment complexity, and threat model?

---

## 22. Token Exchange & Delegation

### Q22.1 [S] — Token Exchange and On-Behalf-Of
**What is OAuth token exchange, and how does an on-behalf-of pattern use it to obtain a token for a downstream audience?**
- Distinguish the general token-exchange standard from vendor-specific on-behalf-of implementations.

### Q22.2 [S] — Delegation vs. Impersonation
**How do delegation and impersonation differ, and how should a downstream service identify both the subject and the acting client or service?**

### Q22.3 [S] — Audience Downscoping
**Why should a service avoid forwarding a broad inbound access token to every downstream API, and how can audience-specific tokens reduce exposure?**

### Q22.4 [S] — Asynchronous Delegated Work
**How should a system represent authorization context for a queued operation that executes after the user's access token has expired?**
- Separate durable business approval and audit context from blindly persisting and replaying the original bearer token.

### Q22.5 [S] (Scenario) — Broad Token Forwarding
**Scenario:** Service A forwards a user's broad access token to every downstream service, even when each service needs a different audience or capability.

**Question:** Design a safer delegation contract, including token exchange where supported, least privilege, actor/subject semantics, and auditability.

### Q22.6 [L] (Scenario) — Delegation Across Microservices
**Scenario:** A workflow crosses several services, and each hop needs to retain end-user context without granting every service the user's full privileges.

**Question:** Define the delegation model and controls that prevent unrestricted forwarding while preserving accountability.

### Q22.7 [A] (Scenario) — Enforcing Delegation Policy
**Scenario:** Teams request broader delegated access for legitimate cases, but existing platform rules permit unrestricted token forwarding.

**Question:** What platform-level constraints and exception processes would you introduce, and how would you validate that the resulting chains of delegation remain bounded?

---

## 23. Claims & Authorization Design

### Q23.1 [S] — Stable Subject Identifiers
**What makes a subject identifier stable within its intended identity domain, and why should applications avoid using mutable email addresses as the primary identity key?**

### Q23.2 [S] — Pairwise Subject Identifiers
**What is a pairwise subject identifier in OIDC, and how can it reduce cross-client correlation while complicating account linking?**

### Q23.3 [S] — Roles and Permission Semantics
**How would you define the boundaries between identity claims, application roles, API permissions, and domain policy so different services interpret them consistently?**

### Q23.4 [S] — Tenant Claims and Trust
**How should tenant or organization information be represented and validated, and why is a tenant claim not by itself proof that the caller may access that tenant's resources?**

### Q23.5 [S] — Claims Transformation and Dynamic Data
**When is claims transformation appropriate, and when should authorization use fresh domain data or a policy decision instead of enriching the principal?**

### Q23.6 [S] — Stale Claims and Token Size
**How do long-lived or oversized claims create security and operational problems, and which information should be embedded in a token versus looked up separately?**

### Q23.7 [S] (Scenario) — Role Change Does Not Take Effect
**Scenario:** A user's role is removed, but a long-lived JWT continues to authorize the action.

**Question:** Trace the stale authorization state and propose a proportionate fix that improves revocation freshness without requiring reauthentication or a remote database lookup for every low-risk request.

### Q23.8 [L] (Scenario) — Shared Role Means Different Things
**Scenario:** Several services interpret a role such as `Administrator` differently, leading to inconsistent privileges.

**Question:** How would you establish stable permission semantics, migrate existing callers, and retain domain-specific rules where a global role is too coarse?

---

## 24. Fine-Grained Authorization

### Q24.1 [S] — Relationship-Based Authorization
**How does relationship-based authorization represent access through relationships among users, teams, and resources, and what are its main scaling and consistency challenges?**

### Q24.2 [S] — Temporary Privileged Access
**How would you design temporary elevated access for a support engineer working on a single tenant?**
- Include approval, scope limitation, step-up authentication where appropriate, expiration, session/device considerations, and immutable audit history.

### Q24.3 [S] — Policy Cache Correctness
**How would you invalidate cached fine-grained authorization decisions when resource relationships or policy versions change?**

### Q24.4 [S] (Scenario) — Emergency Privilege Removal
**Scenario:** An administrator permission must be removed immediately, but the privilege appears in tokens, application caches, and a central policy service.

**Question:** Design the containment path and define how you would verify that enforcement points have stopped granting access.

### Q24.5 [L] (Scenario) — Fine-Grained Authorization at Scale
**Scenario:** A complex domain needs ownership, team relationships, contextual attributes, and a shared policy service, but teams are concerned about latency and unclear denials.

**Question:** Design an approach that balances domain ownership, centralized governance, explainability, decision latency, and measurable correctness.

### Q24.6 [A] (Scenario) — Policy Governance and Domain Autonomy
**Scenario:** A domain team wants to bypass a shared policy because its rules are unusual.

**Question:** How would you determine whether the exception is justified, constrain its blast radius, and prevent the exception from becoming an undocumented second policy system?

---

## 25. Multi-Tenant Identity

### Q25.1 [S] — Issuers and Tenant Validation
**How do tenant-specific and shared issuer models differ, and how should issuer validation work when an API accepts tokens from several tenants?**
- Validate against an explicit trust policy; do not accept any token merely because its issuer belongs to a broad provider family.

### Q25.2 [S] — Membership and Tenant Isolation
**How do identity-provider tenant, application tenant, organization membership, and resource ownership differ, and where should each be enforced?**

### Q25.3 [S] — Cross-Tenant Access
**How would you support legitimate cross-tenant collaboration without allowing a valid token for one tenant to authorize access to another tenant's data?**

### Q25.4 [S] — Home-Realm Discovery and Tenant Routing
**What is home-realm discovery, and what security and user-experience risks arise when choosing an identity provider based on a tenant or email hint?**

### Q25.5 [S] (Scenario) — Unapproved Tenant Token
**Scenario:** A multi-tenant API accepts a token issued by a tenant that has not been approved to use the service.

**Question:** Trace issuer trust, tenant allow-listing, audience, membership, and resource authorization; design tests that prevent recurrence.

### Q25.6 [S] (Scenario) — Enterprise Tenants Bring Their Own IdP
**Scenario:** A SaaS platform serves enterprise customers with separate identity providers and requires SSO across a suite of applications.

**Question:** Design tenant routing, federation trust, account linking, provisioning, and behavior when a tenant's provider is unavailable.

### Q25.7 [L] (Scenario) — Tenant Identity Architecture
**Scenario:** New customers expect easy onboarding, while some require a dedicated identity provider, strict separation, or custom authentication policies.

**Question:** Choose a tenant identity model and define which capabilities are shared, configurable, or isolated.

### Q25.8 [A] (Scenario) — Residency and Regional Isolation
**Scenario:** Tenant identity data and sessions must comply with different regional residency requirements.

**Question:** Align identity storage, keys, logs, session state, recovery, and failover with the residency boundary; identify conflicts the platform cannot safely abstract away.

---

## 26. Federation

### Q26.1 [S] — Identity-Provider Brokering
**What is identity-provider brokering, and when does it simplify an application estate compared with integrating every application directly with every external provider?**

### Q26.2 [S] — SAML-to-OIDC Federation
**How can an identity broker accept SAML assertions from an upstream provider and issue OIDC tokens to downstream applications?**
- Explain trust validation and protocol translation; do not assume claims or assurance levels map one-to-one.

### Q26.3 [S] — Account Linking and Provisioning
**What are account linking and just-in-time provisioning, and how can unsafe linking create account-takeover or privilege-assignment risks?**

### Q26.4 [S] — Federation Trust Lifecycle
**What must be managed over the lifecycle of a federation relationship, including metadata, certificates, claims, subject identifiers, account disablement, and offboarding?**

### Q26.5 [L] (Scenario) — Merger and Identity Consolidation
**Scenario:** A merger introduces multiple identity providers and incompatible role models.

**Question:** Plan the federation and authorization migration, including user matching, duplicate identities, provisioning, cutover, rollback, and communication.

### Q26.6 [A] (Scenario) — Consolidation Without Disruption
**Scenario:** An enterprise wants to consolidate several identity providers but cannot force all applications or users to migrate simultaneously.

**Question:** Decide what to centralize, what must remain federated, and how to manage coexistence and session continuity without weakening account-linking controls.

---

## 27. Session Management

### Q27.1 [S] — Session Fixation
**What is session fixation, and what must an application do to prevent a pre-authentication session identifier from remaining valid after login?**

### Q27.2 [S] — Idle and Absolute Timeouts
**How do idle and absolute session timeouts differ, and how should risk, reauthentication cost, and session renewal influence their values?**

### Q27.3 [S] — Reauthentication and Step-Up
**When should an application require reauthentication or step-up authentication for a sensitive action, and which signals can drive that decision?**

### Q27.4 [S] — Concurrent Sessions and Global Sign-Out
**How would you enforce concurrent-session policies and explain the limitations of global sign-out across applications, browsers, devices, and already-issued access tokens?**

### Q27.5 [L] (Scenario) — Multi-Application Session Policy
**Scenario:** A platform needs SSO, consistent inactivity controls, and rapid termination for compromised accounts across many applications.

**Question:** Define the common session policy and explain which guarantees depend on the identity provider, each application's session implementation, and token-validation design.

### Q27.6 [A] (Scenario) — Regional Session Failover
**Scenario:** An identity platform must fail over between regions while keeping sessions secure and revocation behavior predictable.

**Question:** Compare session replication, reauthentication, and regional isolation; make the consistency and availability trade-offs explicit.

---

## 28. Key & Secret Lifecycle

### Q28.1 [S] — Signing and Encryption Keys
**How do signing keys differ from encryption keys, and why should key purpose, access policy, storage, rotation, and audit be separated?**

### Q28.2 [S] — Client-Secret Rotation
**How would you rotate a confidential-client secret when the identity provider and client deployment cannot be updated at exactly the same time?**

### Q28.3 [S] — Certificate and Hardware-Backed Keys
**When are certificate-based credentials or hardware-backed keys justified, and what operational capabilities must exist before adopting them?**

### Q28.4 [S] — Trust-Store and Cache Refresh
**How do trust stores, certificate chains, metadata, and cached public keys affect credential rotation, and how should they be updated safely?**

### Q28.5 [S] (Scenario) — Client Secret Misuse
**Scenario:** A confidential-client secret is used from an unexpected region, and several applications depend on the same credential.

**Question:** Contain the compromised client, identify impacted resources, rotate credentials with minimal collateral disruption, and prevent credential sharing across applications.

### Q28.6 [L] (Scenario) — High-Availability Key Lifecycle
**Scenario:** Key and credential rotation must continue during rolling deployments and regional failures.

**Question:** Design ownership, overlapping validity, automated checks, emergency procedures, and production-safe rotation tests.

---

## 29. API Gateway & Service Authentication Patterns

### Q29.1 [S] — Token Validation at Gateway and Service
**When should a token be validated at the API gateway, at the backend service, or at both layers?**
- Consider direct service reachability, identity propagation, defense in depth, and whether the gateway-to-service channel has a separate authenticated identity.

### Q29.2 [S] — External and Internal Audiences
**How would you separate token audiences for external clients and internal APIs, and what are the trade-offs of issuing audience-specific downstream tokens?**

### Q29.3 [S] — User Context vs. Service Identity
**How should a service propagate delegated user context while proving its own workload identity to downstream services?**

### Q29.4 [S] (Scenario) — Internal API Trusts Network Location
**Scenario:** An internal API accepts any request from a trusted subnet without authenticating the caller.

**Question:** How would you introduce workload authentication and authorization, and how would you migrate without breaking legitimate callers?

### Q29.5 [S] (Scenario) — Gateway Depends on the IdP for Every Request
**Scenario:** The identity provider is unavailable, and the gateway fails requests even though presented JWTs could be validated locally with cached trusted keys.

**Question:** Which runtime dependency can be removed, and what security, key-refresh, and revocation limitations should remain explicit during the outage?

### Q29.6 [L] (Scenario) — Gateway and Service Boundary Standards
**Scenario:** Teams depend on gateway authorization but have inconsistent backend protections.

**Question:** Define responsibilities at the gateway and service, then explain how deployment checks can prove that services are not reachable through an unprotected path.

### Q29.7 [A] (Scenario) — Central Enforcement vs. Service Autonomy
**Scenario:** Central enforcement reduces inconsistency but risks making a shared gateway or policy service a bottleneck.

**Question:** Design a boundary model with explicit ownership, failure behavior, observability, and measurable limits on central dependencies.

---

## 30. Performance, Reliability & Observability

### Q30.1 [S] — Validation Cost and Dependency
**Compare local JWT validation and remote introspection in terms of latency, dependency availability, revocation freshness, and key distribution.**

### Q30.2 [S] — JWKS and Authorization Caching
**How would you cache signing keys and authorization decisions while preventing refresh storms and unacceptable stale permissions?**

### Q30.3 [S] — Identity-Provider Outage Behavior
**Which identity operations should continue during an identity-provider outage, which should fail, and how should that depend on token type and operation risk?**

### Q30.4 [S] — Token Endpoint Capacity and Refresh Storms
**What causes a refresh storm, and how can expiry distribution, refresh coordination, backoff, and client-side concurrency controls reduce it?**

### Q30.5 [S] — Timeouts and Rate Limits
**How would you set timeout, retry, concurrency, and rate-limit behavior for calls to token, discovery, JWKS, introspection, and policy endpoints?**
- Explain why indiscriminate retries can amplify an outage.

### Q30.6 [S] — Security Logging and Correlation
**Which identity and authorization events should be logged, and how can requests be correlated without recording access tokens, refresh tokens, client secrets, or unnecessary personal data?**

### Q30.7 [S] — Safe Failure Telemetry
**How would you classify token-validation and authorization failures for diagnosis while avoiding sensitive token contents and attacker-controlled log injection?**

### Q30.8 [S] (Scenario) — Sensitive Data in Identity Logs
**Scenario:** Logs and traces contain email addresses, token claims, and client secrets; some of the data has already been exported to a third-party telemetry service.

**Question:** Contain the exposure, remediate stored copies where possible, assess credential impact, and redesign telemetry retention and redaction.

### Q30.9 [L] (Scenario) — Identity High Availability
**Scenario:** Identity and authorization dependencies have strict availability targets, but a regional outage or central-policy outage can affect many services.

**Question:** Define failure-mode behavior, recovery objectives, observability, and fault-injection tests; state which security guarantees may not be relaxed during an outage.

### Q30.10 [A] (Scenario) — Regional Failover and Audit
**Scenario:** A global identity platform requires regional failover while preserving revocation behavior, data residency, and audit evidence.

**Question:** Design the operating model and measurements that demonstrate both resilience and compliance without retaining unnecessary sensitive data.

---

## 31. Identity Boundary & Authorization Architecture

### Q31.1 [S] — Identity Domains and Authorities
**How do workforce, customer, partner, and workload identities differ, and when should they share or separate identity authorities?**

### Q31.2 [S] — Authoritative Identity Sources
**What is an authoritative identity source, and how should identity attributes be divided between the identity provider, application profile, and business system?**

### Q31.3 [S] — Authentication Provider vs. Business Authorization
**Which responsibilities belong to the authentication provider, and which should remain with the business domain that owns the protected resource?**

### Q31.4 [S] — Authorization at Architecture Boundaries
**Where should coarse-grained API permissions, tenant checks, and fine-grained domain rules be enforced in a distributed architecture?**

### Q31.5 [S] — Policy Versioning and Auditability
**How should a central policy service version, distribute, explain, and audit decisions without owning every domain's data model?**

### Q31.6 [L] (Scenario) — Enterprise Identity Boundaries
**Scenario:** An enterprise is introducing shared identity services across workforce, customer, partner, and machine workloads.

**Question:** Draw the trust boundaries and define shared standards, domain-owned responsibilities, and migration constraints.

### Q31.7 [A] (Scenario) — Central Policy vs. Domain Autonomy
**Scenario:** A central security team wants common policy enforcement while domain teams need to release independently and retain resource-specific logic.

**Question:** Propose a governance and enforcement model, including exceptions, latency targets, audit evidence, and how bypass attempts would be detected.

---

## 32. Zero Trust & Enterprise Identity

### Q32.1 [S] — Zero Trust Identity Principles
**How does Zero Trust change the way an application evaluates identity, device or workload context, and authorization instead of trusting network location?**

### Q32.2 [S] — Short-Lived Credentials and Risk Signals
**How do short-lived credentials, workload identity, and continuous risk signals contribute to Zero Trust, and what limitations do they have?**

### Q32.3 [S] — Identity Lifecycle Ownership
**How should provisioning, role changes, deprovisioning, and access reviews be owned and reconciled across an enterprise with several identity domains?**

### Q32.4 [S] — Federation Topology
**What are the trade-offs among hub-and-spoke, direct federation, and brokered federation topologies?**

### Q32.5 [L] (Scenario) — Transition from Network Trust
**Scenario:** An enterprise has internal APIs that trust subnet location and shared credentials, and a full migration cannot happen at once.

**Question:** Sequence the shift toward workload identity and explicit authorization, prioritizing high-risk paths and measuring both adoption and exposure reduction.

### Q32.6 [A] (Scenario) — Enterprise Zero Trust Program
**Scenario:** Multiple business units have different applications, regulatory requirements, and existing identity controls.

**Question:** Define central guardrails, local flexibility, exception expiry, assurance measures, and a migration plan that avoids treating a product purchase as proof of Zero Trust.

---

## 33. Identity Provider Evaluation & Governance

### Q33.1 [S] — Identity Provider Evaluation Criteria
**What standards, security, federation, lifecycle, key-management, multi-tenancy, extensibility, availability, and operational capabilities would you assess when selecting an identity provider?**

### Q33.2 [S] — Portability and Lock-In
**How would you distinguish portable protocol behavior from vendor-specific identity features, and what exit costs should be tested before selecting a provider?**

### Q33.3 [S] — Proof of Concept
**How would you design an identity-provider proof of concept that tests failure behavior and operational constraints, not just a successful login demonstration?**

### Q33.4 [S] — Client Onboarding Governance
**What should an identity platform govern for client ownership, flow approval, redirect URIs, scopes, permissions, credential lifecycle, and security review?**

### Q33.5 [S] (Scenario) — Inconsistent OAuth Usage
**Scenario:** Teams use OAuth terminology inconsistently, and client registrations reveal insecure or undocumented configurations.

**Question:** Establish safe defaults, automated policy checks, onboarding guidance, exception ownership, and drift detection without making every routine change a central-team ticket.

### Q33.6 [L] (Scenario) — Competing Identity Providers
**Scenario:** An enterprise wants one common identity standard, but a business unit has a provider with strong existing integrations and contractual constraints.

**Question:** Decide where standards are mandatory, where federation is sufficient, and how to compare total cost, risk, portability, and migration impact.

### Q33.7 [A] (Scenario) — Enterprise Identity Security Program
**Scenario:** An organization needs a sustainable identity-security program across many business units and application teams.

**Question:** Define program ownership, delegated responsibilities, exception governance, incident response, and outcome measures such as insecure-client reduction and time to revoke access.

---

## 34. Legacy Modernization

### Q34.1 [S] — Migrating Custom Authentication to OIDC
**How would you migrate a legacy application from basic or custom authentication to OIDC while preserving account identity, authorization semantics, and recovery options?**

### Q34.2 [S] — Migrating Long-Lived API Keys
**How would you migrate long-lived API keys to workload identity or stronger client authentication when consumers cannot all be upgraded at once?**

### Q34.3 [S] — Migrating Implicit Flow and Embedded Login
**How would you migrate an SPA using the Implicit flow or a native app using embedded login to a safer pattern, and what compatibility or release constraints affect the plan?**

### Q34.4 [S] — Coexistence and Rollback
**How would you run old and new authentication paths side by side during migration without creating a permanent weaker fallback?**

### Q34.5 [S] (Scenario) — Legacy Application Migration
**Scenario:** A critical application must migrate to OAuth/OIDC while retaining a legacy session and several downstream integrations.

**Question:** Define migration phases, identity mapping, coexistence controls, acceptance criteria, rollback triggers, and the point at which the old route must be disabled.

### Q34.6 [L] (Scenario) — Prioritizing an Application Portfolio
**Scenario:** Hundreds of applications use a mixture of custom authentication, shared secrets, old OAuth flows, and different identity providers.

**Question:** How would you prioritize migration by risk and business impact, create repeatable migration patterns, and manage exceptions for critical applications?

### Q34.7 [A] (Scenario) — Enterprise Identity Modernization
**Scenario:** An enterprise must modernize identity across on-premises and cloud applications owned by business units with different maturity levels.

**Question:** Define the target standards, migration waves, coexistence limits, local responsibilities, and metrics for risk reduction and adoption.

---

## 35. Testing

### Q35.1 [S] — Token Validation Test Matrix
**How would you test token validation for valid and invalid issuer, audience, signature, algorithm, lifetime, key identifier, and token purpose?**

### Q35.2 [S] — Permission and Tenant Boundaries
**How would you test missing or insufficient permissions, resource ownership, tenant membership, cross-tenant access, and deny-by-default behavior?**

### Q35.3 [S] — Rotation and Revocation
**How would you test signing-key rollover, unknown-key refresh, token revocation, refresh-token reuse, and the promised time-to-effect under concurrency?**

### Q35.4 [S] — Browser and Native Flow Security
**How would you test redirect handling, `state`, `nonce`, PKCE, cookie policy, CSRF, and native redirect interception?**

### Q35.5 [S] — Failure and Resilience Testing
**How would you test discovery, JWKS, introspection, token, and policy-service outages, including timeout and retry behavior?**

### Q35.6 [L] (Scenario) — Platform Identity Test Strategy
**Scenario:** Each service writes its own identity tests, leaving gaps and duplicated setup across a large platform.

**Question:** Design a shared test harness and conformance suite while allowing provider-specific behavior and service-specific domain rules to be tested separately.

### Q35.7 [A] (Scenario) — Testing Against Unavailable External IdPs
**Scenario:** Production tenants use external identity providers that cannot be called reliably from automated test environments.

**Question:** Decide which tests should use contract fixtures, simulators, dedicated test tenants, or limited live tests, and explain how you would avoid treating mocked identity behavior as proof of end-to-end security.

---

## 36. Code Reading & Debugging

For each snippet, ask the candidate to explain what the code does, identify the security or correctness issue, and propose a repair. Snippets are deliberately small; where a snippet omits surrounding configuration, candidates should state what additional context they need rather than infer guarantees from incomplete code.

### Q36.1 [S] (Code) — Missing Authorization-Response Correlation
**What security and correctness concerns arise in this authorization request, and what else must a production client do?**

```javascript
const url = `https://auth.example.com/authorize?response_type=code&client_id=spa&redirect_uri=${encodeURIComponent(redirectUri)}&scope=openid`;
```

- Discuss unpredictable transaction-bound `state`, safe construction of request parameters, PKCE, and the client's callback validation.

### Q36.2 [S] (Code) — Missing PKCE
**What protection is missing from this authorization-code request, and what must be retained and checked during token exchange?**

```javascript
const url = new URL("https://auth.example.com/authorize");
url.search = new URLSearchParams({
  response_type: "code",
  client_id: "spa-client",
  redirect_uri: redirectUri
});
```

- Discuss generation and storage of a high-entropy verifier, sending its challenge, and submitting the matching verifier to the token endpoint.

### Q36.3 [S] (Code) — Secret Embedded in a Public Client
**What is wrong with this token exchange, and how should a public SPA identify itself?**

```javascript
const response = await fetch("https://auth.example.com/token", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded" },
  body: new URLSearchParams({
    grant_type: "authorization_code",
    code,
    client_id: "spa-client",
    client_secret: "secret-in-browser",
    redirect_uri: redirectUri,
    code_verifier: codeVerifier
  })
});
```

- Explain why a distributed client secret is not confidential and why the server must validate the grant's required parameters.

### Q36.4 [S] (Code) — ID Token Sent to an API
**Why should a resource server reject this token when it is an OIDC ID token rather than an access token?**

```javascript
fetch("/api/data", {
  headers: { Authorization: `Bearer ${idToken}` }
});
```

- Discuss intended audience and token purpose; do not rely only on whether the token happens to be a JWT.

### Q36.5 [S] (Code) — Disabled Token Validation
**Which security guarantees are lost or weakened by this configuration, and what issuer-, audience-, lifetime-, and signature-validation settings should be defined for the API's token profile?**

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateIssuer = false,
    ValidateAudience = false,
    ValidateLifetime = false
};
```

### Q36.6 [S] (Code) — Unconstrained Algorithm or Key Source
**Why is this configuration insufficient as a security policy, and how should acceptable algorithms and trusted signing keys be configured?**

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    // No explicit algorithm allow-list or issuer-specific key policy is shown.
};
```

- Candidates should distinguish library defaults from an explicit security contract and avoid claiming that a null property always means every algorithm is accepted.

### Q36.7 [S] (Code) — Token in a URL
**What exposure risks arise from putting an access token in a URL, and how would you redesign the flow?**

```csharp
var url = $"/callback?access_token={Uri.EscapeDataString(token)}";
```

- Consider browser history, proxy and server logs, analytics, referrer leakage, and the intended OAuth response mode.

### Q36.8 [S] (Code) — Long Token Lifetime
**What concerns would you raise about this token-issuance code, and what additional context is required to assess the token's security?**

```csharp
var token = new JwtSecurityToken(
    expires: DateTime.UtcNow.AddYears(1));
```

- Discuss the unusually long expiry, but do not assume this snippet alone demonstrates a signed, correctly issued, or otherwise valid access token.

### Q36.9 [S] (Code) — Audience Validation Disabled
**Why is disabling audience validation unsafe for a resource server, and how would you configure the expected audience?**

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateAudience = false
};
```

### Q36.10 [S] (Code) — Unprotected Internal Endpoint
**What security boundary is missing here, and what must be verified if the endpoint is meant to be internal-only?**

```csharp
[HttpGet("/internal/data")]
public IActionResult GetData() => Ok(_data);
```

- Consider service authentication, authorization, network reachability, and whether the gateway is the only possible route.

### Q36.11 [S] (Code) — Cookie-Authenticated State Change
**What attack could affect this endpoint, and what protections should surround a state-changing cookie-authenticated request?**

```csharp
[HttpPost("/transfer")]
public IActionResult Transfer(TransferRequest request)
{
    return Ok();
}
```

- Address antiforgery protections appropriate to the framework, origin checks where applicable, authentication, and business authorization.

### Q36.12 [S] (Code) — Reusable Refresh Token
**What security weakness might this refresh-token flow create, and which server-side controls would you expect?**

```csharp
var newToken = await RefreshAsync(refreshToken);
// No rotation, sender constraint, or reuse handling is shown here.
```

### Q36.13 [S] (Code) — Token Logging
**What incident can this logging statement create, and how would you prevent and respond to token exposure?**

```csharp
_logger.LogInformation("Token: {Token}", accessToken);
```

### Q36.14 [S] (Code) — Hardcoded Client Secret
**Why is this secret-handling pattern unsafe, and how would you migrate the application to a managed secret or stronger client-authentication mechanism?**

```csharp
var clientSecret = "hardcoded-secret";
```

### Q36.15 [S] (Code) — Wildcard Redirect URI
**Why can a wildcard redirect registration be dangerous, and what exact registration policy would you enforce?**

```csharp
RedirectUris = { "https://app.example.com/*" }
```

### Q36.16 [S] (Code) — Introspection on Every Request
**What availability and latency risks does this validation pattern create, and how would you set caching and failure behavior based on the required revocation window?**

```csharp
var result = await IntrospectAsync(token);
if (!result.Active) return Unauthorized();
```

- Explain that an `active` result is not automatically equivalent to authorization for the requested resource or operation.

---

## 37. Scenario-Based Interviews

These scenarios are intended for a 20–40 minute discussion. Each should test diagnosis, containment, design choices, and verification rather than reward memorization of protocol terminology. Avoid reusing a scenario already covered in a topical section unless the interview deliberately assesses the candidate's ability to synthesize across topics.

### Q37.1 [S] (Scenario) — Identity Incident: Tokens in Telemetry
**Scenario:** Access tokens appear in logs and tracing tags across multiple services, and the telemetry data has been exported to a third party.

**Question:** Lead the incident response from containment through remediation.
- How would you assess which credentials are exposed and whether revocation or rotation is needed?
- How would you remove or restrict stored data and prevent recurrence across the engineering organization?

### Q37.2 [S] (Scenario) — Authentication Outage After Key Rotation
**Scenario:** API authentication fails across several services shortly after a signing-key rollover.

**Question:** Restore service without disabling token validation, identify the root cause, and design a repeatable rotation test.
- How would you distinguish a JWKS publication or cache problem from issuer misconfiguration or a genuinely untrusted token?

### Q37.3 [S] (Scenario) — Refresh Storm
**Scenario:** The token endpoint is overwhelmed after a large population of access tokens expires within a short period.

**Question:** Diagnose and mitigate the event, then redesign the refresh behavior so the same failure is less likely.
- Consider synchronized expiry, duplicate refresh requests, retry amplification, and client coordination.

### Q37.4 [S] (Scenario) — Cross-Tenant Data Exposure
**Scenario:** A customer discovers that a user from another tenant can read its data.

**Question:** Contain the incident and find the authorization boundary that failed.
- How would you inspect issuer trust, tenant membership, resource-level authorization, caches, and direct service access?
- What automated tests and deployment checks would prevent similar defects?

### Q37.5 [S] (Scenario) — Malicious OAuth Consent
**Scenario:** Several users have granted a third-party application permission to access sensitive organizational data.

**Question:** Investigate and contain the consent-phishing incident, then address the process failures that allowed it.
- How would you identify affected grants, assess the permissions and actual use, revoke access, and communicate impact?

### Q37.6 [S] (Scenario) — Mobile Client Compromise
**Scenario:** A mobile app embeds a client secret and uses an embedded webview; the current version is installed on a large number of devices.

**Question:** Define immediate containment and a migration to a safer native-app flow without assuming every device can upgrade at once.

### Q37.7 [S] (Scenario) — Role Change Is Not Effective
**Scenario:** A user's access remains after a role is removed, and different services stop accepting the privilege at different times.

**Question:** Trace token claims, local caches, policy decisions, sessions, and data replication to find every source of stale authorization; define a measurable revocation objective.

### Q37.8 [S] (Scenario) — Identity Provider Regional Outage
**Scenario:** One identity-provider region becomes unavailable, while APIs in other regions still receive requests carrying existing tokens.

**Question:** Decide which operations may continue, which must stop, and how to preserve security guarantees during recovery.
- Discuss local signature validation, metadata/key availability, introspection, refresh, new logins, session consistency, and communication.

### Q37.9 [L] (Scenario) — Inconsistent OAuth Adoption
**Scenario:** Teams register clients and implement authorization independently, resulting in insecure exceptions and inconsistent audit evidence.

**Question:** Design paved-road templates, conformance tests, exception governance, and drift detection while preserving team autonomy.

### Q37.10 [L] (Scenario) — One Token for Every Internal API
**Scenario:** An enterprise wants one access token to be accepted by every internal API to simplify integration.

**Question:** Explain the audience and blast-radius risks, then propose a design that supports legitimate multi-service workflows without turning one token into a platform-wide credential.

### Q37.11 [L] (Scenario) — Choosing JWT or Opaque Tokens for a High-Risk API
**Scenario:** A high-risk API needs rapid permission revocation, low latency, and resilience when the authorization server is unavailable.

**Question:** Recommend a token-validation approach and make the security and availability trade-offs explicit.
- Define how you would load-test the design and prove that revocation meets the required objective.

### Q37.12 [L] (Scenario) — SaaS Federation for Enterprise Tenants
**Scenario:** A SaaS platform must support many enterprise identity providers, SSO across products, tenant-specific policies, and reliable offboarding.

**Question:** Design tenant routing, federation trust, account linking, provisioning, and authorization mapping, including failure behavior when an upstream provider is unavailable.

### Q37.13 [L] (Scenario) — Identity Modernization After a Merger
**Scenario:** Hundreds of applications across two organizations depend on different identity providers and role models.

**Question:** Plan the target architecture and migration waves, accounting for duplicate users, business-critical applications, coexistence, rollback, and user communications.

### Q37.14 [L] (Scenario) — Active-Active Global Identity
**Scenario:** A global platform requires active-active identity services across regions, with different data-residency rules and emergency key-rotation requirements.

**Question:** Design key distribution, session behavior, revocation state, regional failure handling, and tests for a region failing during a security incident.

### Q37.15 [A] (Scenario) — Enterprise Identity Architecture Review
**Scenario:** An enterprise has hundreds of applications, on-premises and cloud systems, multiple business units, and a mixture of workforce, customer, partner, and workload identities.

**Question:** Present a target architecture and governance model that establishes consistent security boundaries without centralizing every business decision.
- What would be mandatory platform-wide, and what would remain domain- or business-unit-owned?
- How would you sequence migration, manage exceptions, measure risk reduction, and prove that the controls work in production?
