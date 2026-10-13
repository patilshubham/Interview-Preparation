# OAuth 2.0, Authentication & Authorization — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering identity fundamentals, OAuth 2.0, OpenID Connect, token validation, authorization models, session management, and identity architecture for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on identity and access management; ASP.NET Core hosting, .NET runtime, and general web platform topics have separate banks.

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

**Q1.1 [J]** What is identity, and what are credentials?

**Q1.2 [J]** What is a principal, and what is a claim?

**Q1.3 [J]** What is authentication, and how does it differ from authorization?

**Q1.4 [J]** What is delegated authorization?

**Q1.5 [M]** What is federation, and how does it differ from Single Sign-On?

**Q1.6 [M]** What are knowledge, possession, and inherence factors, and how does multi-factor authentication combine them?

**Q1.7 [M]** What is passwordless authentication, and what is step-up authentication?

**Q1.8 [S]** What is the difference between authentication and authorization in a distributed system?

- **Q1.8.1:** Where should each decision live?

**Q1.9 [S]** What is the principle of least privilege, and what is deny by default?

**Q1.10 [L] (Scenario)** You need to explain identity boundaries to a product team that assumes authentication and authorization are the same thing.

- **Q1.10.1:** How would you draw the boundary between what the identity provider owns and what each application owns?
- **Q1.10.2:** What would you standardize to keep the boundary consistent across teams?

---

## 2. Authorization Models

**Q2.1 [J]** What is Role-Based Access Control, and what are its limitations?

**Q2.2 [M]** What is claims-based authorization, and how does it differ from roles?

**Q2.3 [M]** What is Attribute-Based Access Control, and when would you use it?

**Q2.4 [M]** What is resource-based authorization, and when is it needed?

**Q2.5 [S]** What is the difference between RBAC, ABAC, and relationship-based authorization, and when would you choose each?

**Q2.6 [S]** What is a Policy Decision Point, and what is a Policy Enforcement Point?

**Q2.7 [S]** How would you centralize policy while enforcing it locally?

- **Q2.7.1:** What are the trade-offs of centralizing policy versus keeping it domain-owned?

**Q2.8 [S]** What is decision caching, and how would you invalidate it?

**Q2.9 [S]** What is an explainable authorization decision, and why does it matter?

**Q2.10 [L] (Scenario)** You are designing an authorization model for a multi-tenant SaaS application.

- **Q2.10.1:** What would you centralize, and what would you leave to each service?
- **Q2.10.2:** How would you handle permissions that change frequently without redeploying every service?

**Q2.11 [A] (Scenario)** You must balance centralized policy against domain-owned authorization rules across many teams.

- **Q2.11.1:** What governance would you put around shared policy?
- **Q2.11.2:** How would you keep domain teams able to move independently?

---

## 3. OAuth 2.0 Purpose, Roles & Clients

**Q3.1 [J]** What problem does OAuth 2.0 solve, and what is delegated access?

**Q3.2 [J]** What are the OAuth roles — resource owner, client, authorization server, resource server?

**Q3.3 [M]** Why is OAuth 2.0 an authorization framework rather than an authentication protocol?

- **Q3.3.1:** What does OpenID Connect add on top of OAuth 2.0?

**Q3.4 [M]** What is the difference between a public and a confidential client, and how does client capability affect flow choice?

**Q3.5 [M]** What are first-party and third-party clients, and how do their trust models differ?

**Q3.6 [S]** What are browser, native, and server applications, and which OAuth flows suit each?

**Q3.7 [S]** What is an OAuth endpoint, and what are the common ones?

**Q3.8 [S]** What is the discovery metadata endpoint, and what is the JWKS endpoint?

**Q3.9 [L] (Scenario)** You are classifying clients for a new platform.

- **Q3.9.1:** What policies would you set per client type?
- **Q3.9.2:** How would you handle exceptions for partners or legacy clients?

---

## 4. OAuth Artifacts & Scopes

**Q4.1 [J]** What is an authorization code?

**Q4.2 [J]** What is an access token?

**Q4.3 [J]** What is a refresh token?

**Q4.4 [M]** What are client credentials, and when are they used?

**Q4.5 [M]** What is a scope, and what is consent?

**Q4.6 [S]** What is the difference between a scope and an application permission, and how would you design scopes for least privilege?

**Q4.7 [S]** What is incremental consent, and when would you use it?

**Q4.8 [S]** What is user consent versus administrator consent, and how do they differ in multi-tenant systems?

**Q4.9 [S] (Scenario)** You need to design a scope taxonomy for a large API estate.

- **Q4.9.1:** What would you avoid in the taxonomy?
- **Q4.9.2:** How would you govern scope additions?

---

## 5. OAuth 2.0 Flows

**Q5.1 [J]** What is Authorization Code with PKCE, and why is PKCE important?

**Q5.2 [J]** What is Client Credentials, and when is it used?

**Q5.3 [M]** What is Device Authorization, and when is it appropriate?

**Q5.4 [M]** What is the Refresh Token flow, and why should refresh tokens be rotated?

**Q5.5 [S]** How do you choose a flow by client capability, and what would you avoid?

**Q5.6 [S]** Why are the Implicit and Resource Owner Password Credentials grants avoided, and what replaced them?

**Q5.7 [S]** What is the difference between `state`, `nonce`, and a PKCE verifier, and what does each protect against?

**Q5.8 [S] (Scenario)** An SPA receives an authorization code, but the token endpoint rejects its exchange.

- **Q5.8.1:** How would you diagnose redirect URI, PKCE, client, and code-lifetime issues?

**Q5.9 [S] (Scenario)** Login intermittently fails with a `state` mismatch.

- **Q5.9.1:** Which browser, cookie, proxy, and concurrent-login behaviors would you investigate?

**Q5.10 [S] (Scenario)** A mobile application uses an embedded webview and stores a client secret in the package.

- **Q5.10.1:** How would you redesign the flow?
- **Q5.10.2:** What would you migrate to first?

**Q5.11 [S] (Scenario)** A Device Authorization client polls too quickly and receives errors.

- **Q5.11.1:** How should it respect interval, expiration, and user-decision responses?

**Q5.12 [L] (Scenario)** You are standardizing OAuth flow selection across a platform.

- **Q5.12.1:** What flows would you allow, and what would you enforce?
- **Q5.12.2:** How would you handle legacy clients on discouraged flows?

---

## 6. OpenID Connect

**Q6.1 [J]** What is OpenID Connect, and how does it relate to OAuth 2.0?

**Q6.2 [J]** What is an ID token, and how does it differ from an access token?

**Q6.3 [M]** What is the UserInfo endpoint, and when would you call it?

**Q6.4 [M]** What are standard identity claims, and what do `sub`, `name`, and `email` mean?

**Q6.5 [M]** What are the `openid`, `profile`, and `email` scopes, and what does each request?

**Q6.6 [S]** What is an authentication session, and how does it differ from an application session?

**Q6.7 [S]** What is `acr` and `amr`, and when would you use them?

**Q6.8 [S] (Scenario)** An ID token is valid, but the API rejects it.

- **Q6.8.1:** Why should the client obtain and send an access token instead?
- **Q6.8.2:** How would you prevent this pattern across the platform?

**Q6.9 [S]** How do `state` and `nonce` differ in OpenID Connect, and what does each protect?

**Q6.10 [L] (Scenario)** You are integrating OpenID Connect across many applications.

- **Q6.10.1:** What would you standardize?
- **Q6.10.2:** How would you keep configuration consistent across environments?

---

## 7. Token Types & Intended Use

**Q7.1 [M]** What is the difference between access, ID, and refresh tokens, and what is each for?

**Q7.2 [M]** What is an authorization code, and why is it short-lived and one-time?

**Q7.3 [S]** Why should an ID token not be sent to an API, and what is token-type substitution?

**Q7.4 [S]** What is a bearer token, and what are its risks?

**Q7.5 [S]** What is an opaque token, and how does it differ from a JWT?

**Q7.6 [S]** How would you decide between JWT and opaque access tokens, and what security, latency, and availability trade-offs matter?

**Q7.7 [S]** What is audience restriction, and how does it reduce blast radius?

**Q7.8 [S] (Scenario)** A token becomes too large for proxy headers after hundreds of roles are added.

- **Q7.8.1:** How would you redesign permissions and claims to bring the token back under size limits?

**Q7.9 [L] (Scenario)** You are designing a token architecture for a multi-service platform.

- **Q7.9.1:** What would you standardize?
- **Q7.9.2:** How would you handle services with conflicting token requirements?

---

## 8. JWT Structure & Validation

**Q8.1 [J]** What is a JWT, and what are its three parts?

**Q8.2 [M]** What is a JOSE header, and what claims are in a JWT payload?

**Q8.3 [M]** What is the signature, and how does it protect integrity?

**Q8.4 [S]** What are registered claims, and what are custom claims?

**Q8.5 [S]** What is the difference between a signed and encrypted token?

- **Q8.5.1:** What is JWS, and what is JWE?

**Q8.6 [S]** What claims must an API validate, and why are issuer and audience both required?

**Q8.7 [S]** What are `exp`, `nbf`, `iat`, `iss`, `aud`, `sub`, and `jti`, and what does each mean?

**Q8.8 [S]** How do you prevent algorithm confusion, and what is the `none` algorithm risk?

**Q8.9 [S]** What is clock skew, and how would you configure it safely?

**Q8.10 [S] (Scenario)** An API accepts a correctly signed token issued for another API.

- **Q8.10.1:** Which validation check is missing?
- **Q8.10.2:** How would you audit other services for the same gap?

**Q8.11 [S] (Scenario)** An attacker changes a JWT algorithm or supplies an untrusted key reference.

- **Q8.11.1:** How would strict algorithm and key-source configuration prevent acceptance?

**Q8.12 [S] (Scenario)** Servers reject valid tokens for several minutes because their clocks differ.

- **Q8.12.1:** How would you fix time synchronization without allowing excessive clock skew?

**Q8.13 [L] (Scenario)** You are standardizing JWT validation across a fleet of services.

- **Q8.13.1:** What validation settings would you enforce uniformly?
- **Q8.13.2:** How would you catch a service that has drifted from the standard?

---

## 9. Signing Keys, Rotation & Trust

**Q9.1 [S]** What is asymmetric signing, and why is it preferred for OAuth?

**Q9.2 [S]** What is a key identifier, and why is it important?

**Q9.3 [S]** What is JWKS, and how is it retrieved and cached?

**Q9.4 [S]** What is key rotation, and how would you handle overlapping validity?

**Q9.5 [S]** What is unknown-key refresh, and why is it needed?

**Q9.6 [S]** What is fail-closed behavior, and why does it matter in key handling?

**Q9.7 [S] (Scenario)** All API requests fail immediately after an identity-provider signing-key rollover.

- **Q9.7.1:** How should JWKS caching and unknown-key refresh work to avoid this class of failure?
- **Q9.7.2:** What would you change to make the next rollover safe?

**Q9.8 [S]** What is emergency key rollover, and what would you do if it were needed?

**Q9.9 [L] (Scenario)** You are designing a key lifecycle for a high-availability identity system.

- **Q9.9.1:** How would you coordinate rotation across regions and cached keys?
- **Q9.9.2:** How would you test rotation without disrupting production?

**Q9.10 [A] (Scenario)** A signing key may have been compromised.

- **Q9.10.1:** How would you handle rotation, revocation, and communication across a multi-region deployment?
- **Q9.10.2:** What would you change about the key lifecycle to limit future blast radius?

---

## 10. Opaque Token Validation

**Q10.1 [S]** What is token introspection, and how does it work?

**Q10.2 [S]** What is the `active` status, and what does it indicate?

**Q10.3 [S]** How is introspection authenticated, and why does it matter?

**Q10.4 [S]** What are the caching trade-offs for introspection?

- **Q10.4.1:** How would you balance freshness and availability?

**Q10.5 [S]** What is the authorization-server dependency, and how would you mitigate it?

**Q10.6 [S] (Scenario)** An opaque-token introspection endpoint slows down, causing every API request to stall.

- **Q10.6.1:** How would you balance caching, revocation freshness, and availability?
- **Q10.6.2:** What would you change about the validation path?

**Q10.7 [S]** How do local JWT validation and introspection differ, and when would you use each?

**Q10.8 [L] (Scenario)** You are designing token validation for a high-throughput API.

- **Q10.8.1:** What would you choose, and why?
- **Q10.8.2:** How would you test revocation behavior under load?

---

## 11. Refresh Token Security

**Q11.1 [S]** What is refresh-token rotation, and why is it important?

**Q11.2 [S]** What is reuse detection, and what happens when reuse is detected?

**Q11.3 [S]** What is revocation, and how does it work?

**Q11.4 [S]** What are absolute and inactivity lifetimes, and how do they differ?

**Q11.5 [S]** What is client binding, and why does it matter?

**Q11.6 [S]** How should refresh tokens be stored, and what would you avoid?

**Q11.7 [S] (Scenario)** Refresh-token reuse is detected after rotation.

- **Q11.7.1:** Which token family should be revoked?
- **Q11.7.2:** What should the user experience be, and how would you communicate the security event?

**Q11.8 [S] (Scenario)** A leaked confidential-client secret is used from an unexpected region.

- **Q11.8.1:** How would you contain the client without disrupting unrelated applications?

**Q11.9 [L] (Scenario)** You are designing refresh-token security for a mobile application.

- **Q11.9.1:** What storage and binding protections would you require?
- **Q11.9.2:** How would you handle replay at scale without blocking legitimate users?

**Q11.10 [A] (Scenario)** You must handle refresh-token replay at scale across a global deployment.

- **Q11.10.1:** How would you coordinate detection across regions?
- **Q11.10.2:** How would you minimize false positives that disrupt real users?

---

## 12. Revocation, Logout & Session Termination

**Q12.1 [S]** What is the token revocation endpoint, and how does it work?

**Q12.2 [S]** Why is immediate JWT revocation difficult, and what strategies exist?

**Q12.3 [S]** What is local application sign-out, and what is identity-provider session sign-out?

**Q12.4 [S]** What is front-channel logout, and what is back-channel logout?

**Q12.5 [S] (Scenario)** A user signs out of one application but remains signed in at the identity provider and other applications.

- **Q12.5.1:** Which sessions and logout mechanisms are involved?
- **Q12.5.2:** What would you change to make sign-out behave as users expect?

**Q12.6 [S] (Scenario)** A JWT has not expired, but the user's access was revoked.

- **Q12.6.1:** Which short-lifetime, introspection, event, or high-risk recheck strategies could apply?

**Q12.7 [S] (Scenario)** An administrator permission must be removed immediately during an incident.

- **Q12.7.1:** Which token, session, cache, and policy controls would you use?
- **Q12.7.2:** How would you verify the revocation took effect everywhere?

**Q12.8 [L] (Scenario)** You are designing a revocation strategy for a distributed system.

- **Q12.8.1:** What revocation latency would you target, and what would you sacrifice to hit it?

**Q12.9 [A] (Scenario)** You must balance revocation speed against availability and performance.

- **Q12.9.1:** How would you explain the trade-off to security and product stakeholders?
- **Q12.9.2:** Where would you apply stricter or looser policies based on risk?

---

## 13. Consent & Scope Governance

**Q13.1 [S]** How would you design scopes around delegated capabilities, and what would you avoid?

**Q13.2 [S]** What is incremental consent, and when would you use it?

**Q13.3 [S]** What is least-privilege scope request, and how would you enforce it?

**Q13.4 [S]** What is user consent versus administrator consent, and how do they differ?

**Q13.5 [S]** What is the difference between a scope and an application permission, and how would you map them?

**Q13.6 [S]** What is consent phishing, and how would you prevent it?

**Q13.7 [L] (Scenario)** You are governing scopes across a large API estate.

- **Q13.7.1:** What would you standardize in scope naming and granularity?
- **Q13.7.2:** How would you prevent scope sprawl over time?

---

## 14. API Authorization

**Q14.1 [M]** What is a scope check, and what is a role check?

**Q14.2 [M]** What is a permission check, and how does it differ from scope and role checks?

**Q14.3 [S]** What is resource ownership, and where should it be enforced?

**Q14.4 [S]** What is policy-based authorization, and how does it work?

**Q14.5 [S]** How do you separate coarse and fine-grained decisions, and where does each belong?

**Q14.6 [S] (Scenario)** A user can edit any invoice because the API checks only an `invoice.write` scope.

- **Q14.6.1:** Where should resource ownership be enforced?
- **Q14.6.2:** How would you audit other endpoints for the same gap?

**Q14.7 [S] (Scenario)** A user receives `403` despite having a valid access token.

- **Q14.7.1:** How would you separate authentication, scope, role, tenant, and resource-policy failures?

**Q14.8 [S] (Scenario)** A gateway validates tokens and authorizes routes, but internal services trust every forwarded request.

- **Q14.8.1:** What bypass risk exists?
- **Q14.8.2:** How would you fix it without duplicating every authorization decision?

**Q14.9 [S] (Scenario)** A relationship-based rule checks whether a user belongs to a document's owning team.

- **Q14.9.1:** Where should the relationship data and decision logic live?
- **Q14.9.2:** How would you keep the decision explainable during an audit?

**Q14.10 [L] (Scenario)** You are designing API authorization for a microservice estate.

- **Q14.10.1:** How would you divide responsibility between the gateway, services, and a policy service?
- **Q14.10.2:** What would you standardize so teams do not diverge?

**Q14.11 [A] (Scenario)** You must balance centralized policy against local enforcement across many teams.

- **Q14.11.1:** What governance would you put around shared policy decisions?
- **Q14.11.2:** How would you keep domain teams able to move independently?

---

## 15. Browser Application Patterns

**Q15.1 [S]** What is Authorization Code with PKCE for SPAs, and how does it work?

**Q15.2 [S]** What is Backend for Frontend, and what problem does it solve?

**Q15.3 [S]** What is server-side token storage, and why is it safer?

**Q15.4 [S]** What are secure, HttpOnly, SameSite cookies, and how do they protect tokens?

**Q15.5 [S]** What is CSRF protection for cookie-authenticated requests, and how would you implement it?

**Q15.6 [S]** What is XSS risk for browser-held tokens, and how would you mitigate it?

**Q15.7 [S] (Scenario)** An XSS vulnerability steals access and refresh tokens from browser storage.

- **Q15.7.1:** Would a Backend for Frontend reduce the exposure, and what risks remain?
- **Q15.7.2:** How would you migrate without forcing every user to re-authenticate?

**Q15.8 [S] (Scenario)** A BFF stores tokens server-side, but cookie-authenticated POST requests are vulnerable to CSRF.

- **Q15.8.1:** Which defenses are required?
- **Q15.8.2:** How would you verify they are correctly applied?

**Q15.9 [S] (Scenario)** A cookie works in development but is not sent in a cross-site production flow.

- **Q15.9.1:** How would you reason about `SameSite`, `Secure`, domains, and browser rules?

**Q15.10 [L] (Scenario)** You are choosing between SPA tokens, BFF, and server-side sessions.

- **Q15.10.1:** How would threat model and deployment constraints determine the choice?
- **Q15.10.2:** What would you choose for a regulated environment?

**Q15.11 [A] (Scenario)** You are designing browser identity architecture for a complex application.

- **Q15.11.1:** How would you standardize the pattern across applications?
- **Q15.11.2:** How would you handle applications with different risk profiles?

---

## 16. Native & Mobile Applications

**Q16.1 [S]** Why should native applications use the system browser, and what are the risks of embedded webviews?

**Q16.2 [S]** What is a claimed HTTPS redirect URI, and how does it work?

**Q16.3 [S]** What are custom URI scheme risks, and how would you mitigate them?

**Q16.4 [S]** How does PKCE help native applications, and what does it protect?

**Q16.5 [S]** What is platform secure storage, and how would you use it?

**Q16.6 [S] (Scenario)** A native application's custom redirect URI can be claimed by another installed application.

- **Q16.6.1:** Which redirect and PKCE protections reduce the risk?
- **Q16.6.2:** What would you migrate the app to if the custom scheme cannot be retired?

**Q16.7 [S] (Scenario)** A mobile application uses an embedded webview and stores a client secret in the package.

- **Q16.7.1:** How would you redesign the flow?
- **Q16.7.2:** What would you do about existing installs?

**Q16.8 [L] (Scenario)** You are designing authentication for a mobile application estate.

- **Q16.8.1:** What would you standardize across apps?
- **Q16.8.2:** How would you handle platform differences between iOS and Android?

---

## 17. Service-to-Service Authentication

**Q17.1 [S]** What is Client Credentials, and when would you use it?

**Q17.2 [S]** What is workload identity, and how does it differ from static credentials?

**Q17.3 [S]** What is managed identity, and when would you use it?

**Q17.4 [S]** What are certificate or private-key credentials, and why are they preferred over secrets?

**Q17.5 [S]** Why does Client Credentials not represent a user, and what is missing?

**Q17.6 [S] (Scenario)** A background worker needs to call an API with no signed-in user.

- **Q17.6.1:** Which grant and identity should it use?
- **Q17.6.2:** How would you keep it auditable when the originating user is not present?

**Q17.7 [S] (Scenario)** Static client secrets are copied into hundreds of deployments.

- **Q17.7.1:** How would workload or managed identity change the credential lifecycle?
- **Q17.7.2:** How would you migrate without breaking every deployment at once?

**Q17.8 [S] (Scenario)** A service uses Client Credentials but attempts to audit actions as the end user.

- **Q17.8.1:** What identity information is missing, and how would you add it?

**Q17.9 [L] (Scenario)** You are designing service identity for a microservice estate.

- **Q17.9.1:** What identity model would you standardize?
- **Q17.9.2:** How would you handle legacy services that cannot use workload identity?

**Q17.10 [A] (Scenario)** You must balance workload identity, certificate management, and operational complexity.

- **Q17.10.1:** Where would you accept higher operational cost for stronger security?
- **Q17.10.2:** How would you evaluate the trade-off across teams?

---

## 18. ASP.NET Core Authentication & Authorization

**Q18.1 [M]** How does authentication middleware work, and where does it fit in the pipeline?

**Q18.2 [M]** What is an authentication scheme, and how do multiple schemes work together?

**Q18.3 [M]** What is the Cookie handler, the OpenID Connect handler, and the JWT Bearer handler?

**Q18.4 [S]** What are default authenticate, challenge, and forbid schemes, and how do they interact?

**Q18.5 [S]** Why does authentication middleware order matter, and what happens if it is wrong?

**Q18.6 [S]** How would you configure multiple authentication schemes, and when would you use them?

**Q18.7 [S] (Scenario)** Authentication succeeds, but the callback loses its correlation cookie behind a load balancer.

- **Q18.7.1:** Which HTTPS and forwarded-header settings would you inspect?

**Q18.8 [S] (Scenario)** Users are redirected repeatedly between the application and identity provider.

- **Q18.8.1:** How would you diagnose cookie policy, callback handling, proxy headers, and session state?

**Q18.9 [M]** What is `[Authorize]`, and how do roles work with it?

**Q18.10 [M]** How do policies work, and how do they differ from roles?

**Q18.11 [S]** What are claims requirements, and how would you implement one?

**Q18.12 [S]** What is a custom authorization requirement, and what is a handler?

**Q18.13 [S]** What is resource-based authorization in ASP.NET Core, and when is it needed?

**Q18.14 [S]** What is a fallback authorization policy, and why is it important?

**Q18.15 [S]** What is the difference between `Challenge` and `Forbid`, and when would each occur?

**Q18.16 [S] (Scenario)** A user receives `403` despite having a valid access token.

- **Q18.16.1:** How would you separate authentication, scope, role, tenant, and resource-policy failures?

**Q18.17 [S]** How would you test authorization policies, and what would you cover?

**Q18.18 [L] (Scenario)** You are designing an authorization architecture for ASP.NET Core.

- **Q18.18.1:** What would you standardize across services?
- **Q18.18.2:** How would you keep authorization consistent with the identity platform?

**Q18.19 [A] (Scenario)** You must govern authorization across many ASP.NET Core services.

- **Q18.19.1:** What would you enforce centrally, and what would you leave to each service?
- **Q18.19.2:** How would you measure whether the governance is working?

---

## 19. OAuth 2.0 Threat Model

**Q19.1 [S]** What is authorization-code interception, and how does PKCE prevent it?

**Q19.2 [S]** What is redirect-URI manipulation, and how do exact matches prevent it?

**Q19.3 [S]** What is login CSRF, and how does `state` prevent it?

**Q19.4 [S]** What is authorization-response injection, and how would you prevent it?

**Q19.5 [S]** What is a mix-up attack, and how would you prevent it?

**Q19.6 [S]** What is access-token replay, and how do sender-constrained tokens help?

**Q19.7 [S]** What is refresh-token theft, and how does rotation help?

**Q19.8 [S]** What is an open redirector, and how does it enable attacks?

**Q19.9 [S]** What is token leakage through URLs, logs, referrers, or telemetry, and how would you prevent it?

**Q19.10 [S]** What is consent phishing, and how would you prevent it?

**Q19.11 [S] (Scenario)** A login callback accepts an arbitrary return URL.

- **Q19.11.1:** What attack is possible, and how would redirect validation change?

**Q19.12 [L] (Scenario)** You are threat-modeling an OAuth deployment.

- **Q19.12.1:** What would you check across each client type?
- **Q19.12.2:** How would you prioritize remediation?

---

## 20. Security Best Current Practice

**Q20.1 [S]** What is Authorization Code with PKCE, and why is it required?

**Q20.2 [S]** Why is exact redirect-URI matching required, and what attacks does it prevent?

**Q20.3 [S]** What are sender-constrained tokens, and when are they justified?

**Q20.4 [S]** What is refresh-token rotation or sender constraint, and why is one required?

**Q20.5 [S]** Why are deprecated grants avoided, and what replaced them?

**Q20.6 [S]** What is audience restriction, and why is it important?

**Q20.7 [S] (Scenario)** You are implementing Security Best Current Practice across a platform.

- **Q20.7.1:** What would you enforce, and how would you roll it out?

**Q20.8 [L] (Scenario)** You need to audit an OAuth deployment against best current practice.

- **Q20.8.1:** What would you check across clients, tokens, and endpoints?
- **Q20.8.2:** How would you prioritize the findings?

---

## 21. Sender-Constrained Tokens & Advanced Request Protection

**Q21.1 [S]** What is Demonstrating Proof of Possession, and how does it work?

**Q21.2 [S]** What is mutual TLS certificate binding, and when would you use it?

**Q21.3 [S]** How does sender constraint reduce replay risk?

**Q21.4 [S]** What are the key lifecycle and deployment trade-offs of sender-constrained tokens?

**Q21.5 [S]** How do sender-constrained tokens differ from bearer tokens?

**Q21.6 [S] (Scenario)** A certificate rotation breaks mutual-TLS-bound access tokens.

- **Q21.6.1:** How would overlapping trust and coordinated rollout prevent the outage?
- **Q21.6.2:** How would you test the next rotation?

**Q21.7 [S]** What is Pushed Authorization Requests, and when would you use it?

**Q21.8 [S]** What is a signed authorization request, and what does it protect?

**Q21.9 [S]** What is request integrity and confidentiality, and how would you implement it?

**Q21.10 [L] (Scenario)** You are designing for high-assurance OAuth clients.

- **Q21.10.1:** What would you require beyond standard flows?
- **Q21.10.2:** How would you phase the requirements in for clients that cannot adopt them immediately?

**Q21.11 [A] (Scenario)** You must balance security against usability and operational cost for high-assurance clients.

- **Q21.11.1:** Where would you accept more friction in exchange for stronger protection?
- **Q21.11.2:** How would you decide between DPoP and mTLS for the platform?

---

## 22. Token Exchange & Delegation

**Q22.1 [S]** What is on-behalf-of access, and how does it work?

**Q22.2 [S]** What is token exchange, and when would you use it?

**Q22.3 [S]** What is delegation, and what is impersonation, and how do they differ?

**Q22.4 [S]** What is audience downscoping, and why is it important?

**Q22.5 [S]** How do you preserve user and service identity, and what would you avoid?

**Q22.6 [S] (Scenario)** Service A forwards the user's broad access token to every downstream service.

- **Q22.6.1:** How would audience-specific token exchange reduce exposure?
- **Q22.6.2:** What would you change about the service-to-service contract?

**Q22.7 [S] (Scenario)** Service and user identities are combined into one ambiguous claim set.

- **Q22.7.1:** How would you preserve delegation and distinguish the actor from the subject?

**Q22.8 [S] (Scenario)** A queue message triggers a privileged action hours after the user's token expires.

- **Q22.8.1:** How should authorization context and business approval be represented?
- **Q22.8.2:** How would you audit the action when the originating user is not present?

**Q22.9 [L] (Scenario)** You are designing delegation for a microservice architecture.

- **Q22.9.1:** What delegation model would you standardize?
- **Q22.9.2:** How would you prevent unrestricted token forwarding?

**Q22.10 [A] (Scenario)** You must prevent unrestricted token forwarding across a service estate.

- **Q22.10.1:** What enforcement would you put at the platform level?
- **Q22.10.2:** How would you handle services that need broader access for legitimate reasons?

---

## 23. Claims & Authorization Design

**Q23.1 [S]** What is a stable subject identifier, and why is it important?

**Q23.2 [S]** What is a pairwise subject identifier, and when would you use it?

**Q23.3 [S]** What is the difference between roles and permissions, and when would you use each?

**Q23.4 [S]** What are tenant and organization claims, and how would you use them?

**Q23.5 [S]** What is claims transformation, and when would you use it?

**Q23.6 [S]** What is dynamic policy data, and how would you incorporate it?

**Q23.7 [S]** What is stale-claim risk, and how would you mitigate it?

**Q23.8 [S]** What are token-size limits, and how would you stay within them?

**Q23.9 [S] (Scenario)** Multiple services interpret the same role differently.

- **Q23.9.1:** Would scopes, permissions, domain policies, or a central policy service create clearer boundaries?
- **Q23.9.2:** How would you reconcile the definitions across teams?

**Q23.10 [S] (Scenario)** Role changes take hours to affect active users because roles are embedded in long-lived JWTs.

- **Q23.10.1:** How would you improve revocation freshness without forcing re-authentication on every change?

**Q23.11 [L] (Scenario)** You are designing claims for a multi-tenant platform.

- **Q23.11.1:** What would you include in tokens, and what would you fetch separately?
- **Q23.11.2:** How would you keep tokens small as the platform grows?

---

## 24. Fine-Grained Authorization

**Q24.1 [S]** What is relationship-based authorization, and how does it work?

**Q24.2 [S]** What is a Policy Decision Point, and what is a Policy Enforcement Point?

**Q24.3 [S]** How would you centralize policy while enforcing it locally?

**Q24.4 [S]** What is decision caching, and how would you invalidate it?

**Q24.5 [S]** What is an explainable authorization decision?

**Q24.6 [S] (Scenario)** An administrator permission must be removed immediately during an incident.

- **Q24.6.1:** Which token, session, cache, and policy controls would you use?
- **Q24.6.2:** How would you verify the removal took effect everywhere?

**Q24.7 [S] (Scenario)** A support engineer needs temporary elevated access to one tenant.

- **Q24.7.1:** How would you design approval, expiration, step-up authentication, and audit?
- **Q24.7.2:** How would you revoke the access if the support engineer's session is lost?

**Q24.8 [L] (Scenario)** You are designing fine-grained authorization for a complex domain.

- **Q24.8.1:** What would you centralize, and what would stay domain-owned?
- **Q24.8.2:** How would you measure decision latency and correctness?

**Q24.9 [A] (Scenario)** You must balance centralized policy against domain-owned rules.

- **Q24.9.1:** What governance would you put around shared policy decisions?
- **Q24.9.2:** How would you handle a domain team that wants to diverge?

---

## 25. Multi-Tenant Identity

**Q25.1 [S]** What are tenant-specific issuers and shared issuers, and what are the trade-offs?

**Q25.2 [S]** How does issuer validation work in multi-tenant systems?

**Q25.3 [S]** What are tenant membership and role boundaries?

**Q25.4 [S]** What is cross-tenant access, and how would you control it?

**Q25.5 [S]** What is home-realm discovery, and when would you use it?

**Q25.6 [S]** What is tenant isolation beyond token claims?

**Q25.7 [S] (Scenario)** A multi-tenant API accepts a token from an unapproved tenant.

- **Q25.7.1:** How should issuer and tenant authorization be enforced?
- **Q25.7.2:** How would you test that this cannot happen again?

**Q25.8 [S] (Scenario)** A SaaS platform serves enterprise tenants with separate identity providers.

- **Q25.8.1:** How would federation, tenant routing, issuer trust, and account linking work?
- **Q25.8.2:** What would you do when a tenant's identity provider is unavailable?

**Q25.9 [L] (Scenario)** You are designing identity for a multi-tenant SaaS platform.

- **Q25.9.1:** What tenancy model would you choose for identity, and why?
- **Q25.9.2:** How would you handle tenants that require their own identity provider?

**Q25.10 [A] (Scenario)** You must handle tenant isolation across regions and data residency requirements.

- **Q25.10.1:** How would you align identity data residency with the rest of the platform?
- **Q25.10.2:** What would you do about tenants whose residency requirements conflict with the platform design?

---

## 26. Federation

**Q26.1 [S]** What is identity-provider brokering, and when would you use it?

**Q26.2 [S]** What is SAML-to-OIDC federation, and how does it work?

**Q26.3 [S]** What is account linking, and what are the risks?

**Q26.4 [S]** What is just-in-time provisioning, and when would you use it?

**Q26.5 [S]** What is federation trust lifecycle?

**Q26.6 [S] (Scenario)** A merger introduces several identity providers and incompatible role models.

- **Q26.6.1:** How would you phase federation and authorization migration?
- **Q26.6.2:** What would you standardize before integrating the first new identity provider?

**Q26.7 [L] (Scenario)** You are designing a federation architecture across multiple identity providers.

- **Q26.7.1:** How would you handle trust, provisioning, and role mapping?
- **Q26.7.2:** How would you sequence adoption across business units?

**Q26.8 [A] (Scenario)** You must consolidate multiple identity providers into a single platform.

- **Q26.8.1:** What would you keep separate, and what would you merge?
- **Q26.8.2:** How would you migrate users without disrupting their sessions?

---

## 27. Session Management

**Q27.1 [S]** What is the difference between an application session and an identity-provider session?

**Q27.2 [S]** What is session fixation prevention, and how would you implement it?

**Q27.3 [S]** What are idle and absolute timeouts, and how do they differ?

**Q27.4 [S]** What is reauthentication, and when would you require it?

**Q27.5 [S]** What is step-up authentication, and when would you use it?

**Q27.6 [S]** What is concurrent-session policy, and how would you enforce it?

**Q27.7 [S]** What are global sign-out limitations?

**Q27.8 [S] (Scenario)** A user signs out of one application but remains signed in at the identity provider and other applications.

- **Q27.8.1:** Which sessions and logout mechanisms are involved?
- **Q27.8.2:** What would you change to make sign-out behave as users expect?

**Q27.9 [L] (Scenario)** You are designing session management for a multi-application platform.

- **Q27.9.1:** What session policies would you standardize?
- **Q27.9.2:** How would you balance session continuity with security?

**Q27.10 [A] (Scenario)** You must handle session consistency across regions.

- **Q27.10.1:** How would you design session replication or failover?
- **Q27.10.2:** What consistency trade-offs would you explain to stakeholders?

---

## 28. Key & Secret Lifecycle

**Q28.1 [S]** What are signing keys, and what are encryption keys?

**Q28.2 [S]** What is client-secret rotation, and how would you implement it?

**Q28.3 [S]** What is certificate rotation, and how would you handle overlapping validity?

**Q28.4 [S]** What are hardware-backed keys, and when would you use them?

**Q28.5 [S]** What is emergency key rollover, and what would you do?

**Q28.6 [S]** What is trust-store and cache refresh?

**Q28.7 [S] (Scenario)** A signing private key may have been exposed.

- **Q28.7.1:** What must be rotated, revoked, investigated, and communicated?
- **Q28.7.2:** How would you minimize user disruption while rotating?

**Q28.8 [S] (Scenario)** A leaked confidential-client secret is used from an unexpected region.

- **Q28.8.1:** How would you contain the client without disrupting unrelated applications?
- **Q28.8.2:** How would you prevent the leaked secret from being reused elsewhere?

**Q28.9 [L] (Scenario)** You are designing a key lifecycle for a high-availability system.

- **Q28.9.1:** How would you coordinate rotation across regions and cached keys?
- **Q28.9.2:** How would you test rotation without disrupting production?

**Q28.10 [A] (Scenario)** You must handle key compromise across a multi-region deployment.

- **Q28.10.1:** How would you coordinate emergency rotation across regions?
- **Q28.10.2:** How would you limit the blast radius of a future compromise?

---

## 29. API Gateway & Service Authentication Patterns

**Q29.1 [S]** Should token validation happen at the gateway, at the service, or both?

**Q29.2 [S]** What is gateway token exchange, and when would you use it?

**Q29.3 [S]** What are external versus internal audiences, and how would you separate them?

**Q29.4 [S]** How do you propagate user context, and how do you propagate service identity?

**Q29.5 [S]** What is the risk of gateway-only authorization, and how would you prevent it?

**Q29.6 [S] (Scenario)** A gateway validates tokens and authorizes routes, but internal services trust every forwarded request.

- **Q29.6.1:** What bypass risk exists?
- **Q29.6.2:** How would you fix it without requiring every service to duplicate the gateway's policy?

**Q29.7 [S] (Scenario)** An internal API trusts network location instead of validating tokens.

- **Q29.7.1:** How would a Zero Trust design change this boundary?
- **Q29.7.2:** What would you migrate first?

**Q29.8 [S] (Scenario)** An API Gateway goes down whenever the identity provider is unavailable, even for requests with locally verifiable tokens.

- **Q29.8.1:** Which runtime dependencies are unnecessary?
- **Q29.8.2:** How would you redesign so that locally verifiable requests continue during an identity-provider outage?

**Q29.9 [L] (Scenario)** You are designing gateway and service authentication for a platform.

- **Q29.9.1:** What would you enforce at the gateway, and what would you require of each service?
- **Q29.9.2:** How would you make this verifiable during deployment?

**Q29.10 [A] (Scenario)** You must balance centralized enforcement against service autonomy.

- **Q29.10.1:** What would you standardize, and what would you leave to services?
- **Q29.10.2:** How would you measure whether the balance is working?

---

## 30. Performance, Reliability & Observability

**Q30.1 [S]** What is local JWT validation versus introspection, and how do they differ in performance?

**Q30.2 [S]** What is JWKS caching, and how would you handle refresh?

**Q30.3 [S]** What is authorization-decision caching, and how would you invalidate it?

**Q30.4 [S]** What is identity-provider outage behavior, and what would you design?

**Q30.5 [S]** What are token endpoint rate limits, and how would you handle them?

**Q30.6 [S]** What is a refresh storm, and how would you prevent it?

**Q30.7 [S]** What are authentication dependency timeouts, and how would you set them?

**Q30.8 [S] (Scenario)** The token endpoint receives a traffic spike when many access tokens expire simultaneously.

- **Q30.8.1:** How would lifetime variation, refresh coordination, and caching help?
- **Q30.8.2:** What would you change about token lifetimes going forward?

**Q30.9 [S] (Scenario)** Authorization checks call a central policy service on every request and add unacceptable latency.

- **Q30.9.1:** Which local enforcement and caching trade-offs would you evaluate?
- **Q30.9.2:** How would you keep decisions consistent despite caching?

**Q30.10 [S]** What authentication and authorization events should be logged?

**Q30.11 [S]** How would you correlate requests without logging tokens?

**Q30.12 [S]** What are failed-validation reason categories, and how would you log them safely?

**Q30.13 [S]** What consent and privilege changes should be audited?

**Q30.14 [S]** What token issuance and revocation should be audited?

**Q30.15 [S]** What is privacy-aware telemetry, and how would you implement it?

**Q30.16 [S] (Scenario)** Identity logs contain email addresses, token claims, and client secrets.

- **Q30.16.1:** How would you redesign telemetry for security and privacy?
- **Q30.16.2:** What would you do about logs already stored?

**Q30.17 [S] (Scenario)** Access tokens appear in application logs and tracing tags.

- **Q30.17.1:** How would you contain the incident and prevent recurrence?
- **Q30.17.2:** How would you communicate the incident internally?

**Q30.18 [L] (Scenario)** You are designing identity observability for a platform.

- **Q30.18.1:** What would you standardize across services?
- **Q30.18.2:** How would you balance observability against privacy requirements?

**Q30.19 [A] (Scenario)** You must balance audit requirements against privacy across the platform.

- **Q30.19.1:** What data would you retain, for how long, and where?
- **Q30.19.2:** How would you prove compliance without retaining unnecessary sensitive data?

**Q30.20 [L] (Scenario)** You are designing identity for high availability.

- **Q30.20.1:** What failure modes would you plan for?
- **Q30.20.2:** How would you test the design?

**Q30.21 [A] (Scenario)** You must handle identity-provider regional failover.

- **Q30.21.1:** How would you design active-active or active-passive identity services?
- **Q30.21.2:** How would you handle sessions and revocation across regions?

---

## 31. Identity Boundary & Authorization Architecture

**Q31.1 [S]** What are workforce, customer, partner, and workload identities, and how do they differ?

**Q31.2 [S]** What are identity domains and trust boundaries?

**Q31.3 [S]** What is a centralized identity provider, and what does it own versus each application?

**Q31.4 [S]** What are application-owned profiles versus identity data?

**Q31.5 [S]** What are authoritative identity sources?

**Q31.6 [S]** What is the difference between the authentication provider and business authorization?

**Q31.7 [S]** What are coarse-grained scopes at API boundaries?

**Q31.8 [S]** What are fine-grained domain rules near protected resources?

**Q31.9 [S]** When would you use a central policy service, and what is policy versioning and rollout?

**Q31.10 [S]** What is authorization decision auditability?

**Q31.11 [S] (Scenario)** A company must choose JWT or opaque access tokens for high-risk APIs that require rapid revocation.

- **Q31.11.1:** Which security, latency, and availability trade-offs matter?
- **Q31.11.2:** What would you recommend, and how would you explain the trade-off?

**Q31.12 [S] (Scenario)** Business permissions change frequently across dozens of services.

- **Q31.12.1:** Which authorization decisions should be centralized, and which should remain local?
- **Q31.12.2:** How would you keep policy changes auditable?

**Q31.13 [L] (Scenario)** You are designing identity boundaries for an enterprise.

- **Q31.13.1:** How would you separate workforce, customer, and machine identity?
- **Q31.13.2:** What trust boundaries would you draw?

**Q31.14 [L] (Scenario)** You are designing authorization architecture for a large system.

- **Q31.14.1:** What would you centralize, and what would you leave to each service?
- **Q31.14.2:** How would you keep decision latency acceptable?

**Q31.15 [A] (Scenario)** You must balance central policy against domain autonomy.

- **Q31.15.1:** What governance would you put around shared policy?
- **Q31.15.2:** How would you handle a domain team that wants to bypass central policy?

---

## 32. Zero Trust & Enterprise Identity

**Q32.1 [S]** What is explicit authentication and authorization in Zero Trust?

**Q32.2 [S]** What are short-lived credentials, and why do they matter?

**Q32.3 [S]** What is workload identity, and why does network location not establish trust?

**Q32.4 [S]** What are continuous risk signals, and how do they affect authorization?

**Q32.5 [S]** What is least privilege in Zero Trust?

**Q32.6 [S] (Scenario)** An internal API trusts network location instead of validating tokens.

- **Q32.6.1:** How would a Zero Trust design change this boundary?
- **Q32.6.2:** What would you migrate first?

**Q32.7 [L] (Scenario)** You are designing Zero Trust identity for an enterprise.

- **Q32.7.1:** What would you standardize across identity, workload, and authorization?
- **Q32.7.2:** How would you phase the transition from a network-trust model?

**Q32.8 [A] (Scenario)** You must migrate an enterprise to Zero Trust without disrupting existing services.

- **Q32.8.1:** How would you sequence the migration?
- **Q32.8.2:** What would you measure to know the migration is succeeding?

**Q32.9 [S]** What are identity domains and authorities in an enterprise?

**Q32.10 [S]** What is federation topology, and what are the trade-offs of different topologies?

**Q32.11 [S]** What is identity lifecycle ownership?

**Q32.12 [S]** What is the tenant and organization model, and how does it map to identity?

**Q32.13 [L] (Scenario)** You are designing enterprise identity architecture.

- **Q32.13.1:** How would you separate workforce, customer, partner, and machine identity?
- **Q32.13.2:** How would you govern identity lifecycle across those domains?

**Q32.14 [A] (Scenario)** You must govern identity across an enterprise with many business units.

- **Q32.14.1:** What central standards would you enforce?
- **Q32.14.2:** How would you handle business units with legitimate local requirements?

---

## 33. Identity Provider Evaluation & Governance

**Q33.1 [S]** What standards compliance would you check when evaluating an identity provider?

**Q33.2 [S]** What security profiles are supported?

**Q33.3 [S]** What key-management capabilities matter?

**Q33.4 [S]** What is the multi-tenancy model?

**Q33.5 [S]** What are extensibility boundaries?

**Q33.6 [S]** What are portability and vendor lock-in concerns?

**Q33.7 [S]** What operational maturity matters?

**Q33.8 [S] (Scenario)** You are evaluating an identity provider or authorization platform for a platform-wide rollout.

- **Q33.8.1:** What would you test in a proof of concept?
- **Q33.8.2:** What exit costs would you evaluate before committing?

**Q33.9 [L] (Scenario)** You must choose an identity provider.

- **Q33.9.1:** How would you balance standards compliance against vendor capabilities?
- **Q33.9.2:** How would you handle a business unit that already uses a different provider?

**Q33.10 [A] (Scenario)** You must balance standards compliance against vendor capabilities across an enterprise.

- **Q33.10.1:** Where would you accept proprietary features, and where would you insist on standards?
- **Q33.10.2:** How would you govern changes to the standard over time?

**Q33.11 [S]** What are approved OAuth flows and client types?

**Q33.12 [S]** What is redirect-URI registration, and what policies would you set?

**Q33.13 [S]** What is client onboarding and ownership?

**Q33.14 [S]** What is scope and permission governance?

**Q33.15 [S]** What are key and secret standards?

**Q33.16 [S]** What is threat modeling and security review for identity?

**Q33.17 [S]** What is incident-response ownership for identity?

**Q33.18 [S] (Scenario)** Teams use OAuth terminology inconsistently and deploy insecure flows.

- **Q33.18.1:** Which platform defaults, policies, testing, and governance would you establish?
- **Q33.18.2:** How would you detect a team that has drifted?

**Q33.19 [L] (Scenario)** You must govern identity security across many teams.

- **Q33.19.1:** What would you standardize, and what would you leave to teams?
- **Q33.19.2:** How would you handle a team that resists the standard?

**Q33.20 [A] (Scenario)** You must build an identity security program across an enterprise.

- **Q33.20.1:** What would the program own, and what would it delegate?
- **Q33.20.2:** How would you measure the program's effectiveness?

---

## 34. Legacy Modernization

**Q34.1 [S]** How would you migrate basic or custom authentication to OpenID Connect?

**Q34.2 [S]** How would you migrate long-lived API keys to workload identity?

**Q34.3 [S]** How would you migrate the Implicit flow to Authorization Code with PKCE?

**Q34.4 [S]** How would you migrate embedded login to system-browser redirect?

**Q34.5 [S]** What is incremental application migration, and how would you sequence it?

**Q34.6 [S]** What is coexistence and rollback during an identity migration?

**Q34.7 [S] (Scenario)** A merger introduces several identity providers and incompatible role models.

- **Q34.7.1:** How would you phase federation and authorization migration?
- **Q34.7.2:** What would you do about users who belong to both organizations?

**Q34.8 [S] (Scenario)** A legacy application must migrate to OAuth 2.0 and OpenID Connect.

- **Q34.8.1:** How would you sequence the migration?
- **Q34.8.2:** How would you run old and new authentication side by side?

**Q34.9 [L] (Scenario)** You are planning a legacy authentication migration across many applications.

- **Q34.9.1:** How would you prioritize which applications to migrate first?
- **Q34.9.2:** How would you manage the risk of a broken migration in a critical application?

**Q34.10 [A] (Scenario)** You must modernize identity across an enterprise with hundreds of applications.

- **Q34.10.1:** What would you standardize, and what would you leave to application teams?
- **Q34.10.2:** How would you measure progress?

---

## 35. Testing

**Q35.1 [S]** How would you test valid and invalid issuer or audience?

**Q35.2 [S]** How would you test expired and not-yet-valid tokens?

**Q35.3 [S]** How would you test missing and insufficient permissions?

**Q35.4 [S]** How would you test signing-key rollover?

**Q35.5 [S]** How would you test revocation and refresh-token reuse?

**Q35.6 [S]** How would you test cross-tenant access?

**Q35.7 [S]** How would you test authorization policies, and what would you cover?

**Q35.8 [S]** How would you test browser redirect and CSRF?

**Q35.9 [S]** How would you test token-validation failures?

**Q35.10 [L] (Scenario)** You are defining a testing strategy for identity across a platform.

- **Q35.10.1:** What would you require of each service?
- **Q35.10.2:** How would you automate identity testing?

**Q35.11 [A] (Scenario)** You must automate identity testing across a large service estate.

- **Q35.11.1:** What would you standardize in the test harness?
- **Q35.11.2:** How would you handle identity providers that cannot be exercised in test environments?

---

## 36. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q36.1 [S] (Code)** What is wrong with this SPA authorization request?

```javascript
// No state parameter
const url = `https://auth.example.com/authorize?response_type=code&client_id=spa&redirect_uri=${redirectUri}&scope=openid`;
```

- **Q36.1.1:** What attack does the missing parameter enable?

**Q36.2 [S] (Code)** What is wrong with this authorization request, and how would you fix it?

```javascript
// Authorization request without code_challenge
const url = `https://auth.example.com/authorize?response_type=code&client_id=spa&redirect_uri=${redirectUri}`;
```

- **Q36.2.1:** What attack does PKCE prevent?

**Q36.3 [S] (Code)** What is wrong with this token exchange?

```javascript
const response = await fetch("https://auth.example.com/token", {
    method: "POST",
    body: JSON.stringify({
        grant_type: "authorization_code",
        code: code,
        client_id: "spa-client",
        client_secret: "secret-in-browser"
    })
});
```

- **Q36.3.1:** Why can the client secret not establish the SPA's identity?

**Q36.4 [S] (Code)** What is wrong with this token usage?

```javascript
fetch("/api/data", {
    headers: { "Authorization": `Bearer ${idToken}` }
});
```

- **Q36.4.1:** Why should the API reject this, and what should be sent instead?

**Q36.5 [S] (Code)** What is wrong with this JWT validation configuration?

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateIssuer = false,
    ValidateAudience = false,
    ValidateLifetime = false
};
```

- **Q36.5.1:** What attacks does each disabled check enable?

**Q36.6 [S] (Code)** What is wrong with this algorithm configuration, and how would you fix it?

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidAlgorithms = null // accept any
};
```

- **Q36.6.1:** What is the algorithm confusion attack?

**Q36.7 [S] (Code)** What is wrong with this response?

```csharp
var url = $"/callback?access_token={token}";
```

- **Q36.7.1:** How do tokens leak through URLs, and how would you redesign the flow?

**Q36.8 [S] (Code)** What is wrong with this token lifetime?

```csharp
var token = new JwtSecurityToken(
    expires: DateTime.UtcNow.AddYears(1)
);
```

- **Q36.8.1:** What blast radius does the lifetime create?

**Q36.9 [S] (Code)** What is wrong with this audience validation?

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateAudience = false // token for any API accepted
};
```

- **Q36.9.1:** What attack does the missing check enable?

**Q36.10 [S] (Code)** What is wrong with this service endpoint, and how would you fix it?

```csharp
// Gateway validates token, but service trusts all requests
[HttpGet("/internal/data")]
public IActionResult GetData() => Ok(_data);
```

- **Q36.10.1:** What bypass is possible if the network is compromised?

**Q36.11 [S] (Code)** What is wrong with this BFF endpoint?

```csharp
[HttpPost("/transfer")]
public IActionResult Transfer(TransferRequest request)
{
    // cookie-authenticated, no antiforgery
    return Ok();
}
```

- **Q36.11.1:** What attack is possible, and how would you fix it?

**Q36.12 [S] (Code)** What is wrong with this refresh-token flow?

```csharp
// Refresh token used repeatedly without rotation
var newToken = await RefreshAsync(refreshToken);
// refreshToken remains valid
```

- **Q36.12.1:** What detection and containment would you add?

**Q36.13 [S] (Code)** What is wrong with this logging statement?

```csharp
_logger.LogInformation("Token: {Token}", accessToken);
```

- **Q36.13.1:** How would you contain the incident and prevent recurrence?

**Q36.14 [S] (Code)** What is wrong with this client secret handling?

```csharp
var clientSecret = "hardcoded-secret";
```

- **Q36.14.1:** What migration path would you recommend?

**Q36.15 [S] (Code)** What is wrong with this redirect URI registration?

```csharp
RedirectUris = { "https://app.example.com/*" }
```

- **Q36.15.1:** What attacks does the wildcard enable?

**Q36.16 [S] (Code)** What is wrong with this introspection pattern?

```csharp
// Every API request calls introspection endpoint
var active = await IntrospectAsync(token);
```

- **Q36.16.1:** What is the availability risk, and how would you mitigate it?

---

## 37. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q37.1 [S] (Scenario)** Access tokens appear in application logs and tracing tags across several services.

*Short alternative (optional):* "Tell me how you'd handle discovering tokens in your logs."

- **Q37.1.1:** How would you contain the incident?
- **Q37.1.2:** What would you rotate?
- **Q37.1.3:** How would you prevent recurrence across the team?

**Q37.2 [S] (Scenario)** All API requests fail immediately after an identity-provider signing-key rollover.

- **Q37.2.1:** How would you recover immediately?
- **Q37.2.2:** What would you change about JWKS caching and unknown-key refresh?
- **Q37.2.3:** How would you test the next rotation?

**Q37.3 [S] (Scenario)** The token endpoint receives a traffic spike when many access tokens expire simultaneously.

- **Q37.3.1:** How would you diagnose the cause?
- **Q37.3.2:** What would you change about token lifetimes and refresh coordination?
- **Q37.3.3:** How would you prevent this class of stampede?

**Q37.4 [S] (Scenario)** A user retains access after a role change.

- **Q37.4.1:** How would you investigate where the stale permission is coming from?
- **Q37.4.2:** What would you change to improve revocation freshness?
- **Q37.4.3:** How would you test the fix?

**Q37.5 [S] (Scenario)** A user can access another tenant's data.

- **Q37.5.1:** How would you investigate how the token was accepted?
- **Q37.5.2:** What would you fix in issuer validation and tenant authorization?
- **Q37.5.3:** How would you test for cross-tenant leakage across the platform?

**Q37.6 [S] (Scenario)** A login callback accepts arbitrary URLs.

- **Q37.6.1:** How would you detect the vulnerability?
- **Q37.6.2:** What would you fix?
- **Q37.6.3:** How would you audit other callbacks for the same issue?

**Q37.7 [S] (Scenario)** A mobile app embeds a client secret in the package.

- **Q37.7.1:** How would you redesign the flow?
- **Q37.7.2:** What would you change first?
- **Q37.7.3:** How would you migrate existing installs?

**Q37.8 [S] (Scenario)** An identity provider goes down regionally.

- **Q37.8.1:** What continues working for existing sessions?
- **Q37.8.2:** What fails, and how would you communicate that?
- **Q37.8.3:** How would you improve resilience?

**Q37.9 [S] (Scenario)** A company merges with another and must federate identities.

- **Q37.9.1:** How would you plan the federation?
- **Q37.9.2:** What would you migrate first?
- **Q37.9.3:** How would you validate the result for users in both organizations?

**Q37.10 [S] (Scenario)** Users grant access to a malicious application through consent.

- **Q37.10.1:** How would you detect the consent phishing attack?
- **Q37.10.2:** What would you do about granted consents?
- **Q37.10.3:** How would you prevent future consent phishing?

**Q37.11 [S] (Scenario)** An attacker exploits JWT validation to bypass authentication.

- **Q37.11.1:** How would you detect the attack?
- **Q37.11.2:** What would you fix immediately?
- **Q37.11.3:** How would you test that no other services have the same gap?

**Q37.12 [S] (Scenario)** Internal services trust all forwarded requests because the gateway already validated the token.

- **Q37.12.1:** How would you detect the bypass risk?
- **Q37.12.2:** What would you fix at the service level?
- **Q37.12.3:** How would you verify the fix without disrupting legitimate traffic?

**Q37.13 [S] (Scenario)** An attacker fixes a session before login.

- **Q37.13.1:** How would you detect session fixation?
- **Q37.13.2:** What would you fix?
- **Q37.13.3:** How would you prevent it in the future?

**Q37.14 [S] (Scenario)** Teams deploy inconsistent OAuth flows across the platform.

- **Q37.14.1:** How would you audit the current state?
- **Q37.14.2:** What would you standardize?
- **Q37.14.3:** How would you enforce the standard without blocking teams?

**Q37.15 [S] (Scenario)** A background worker needs to call an API with no signed-in user, and there is no clear identity model.

- **Q37.15.1:** Which grant and identity should it use?
- **Q37.15.2:** How would you audit actions when the originating user is not present?
- **Q37.15.3:** How would you migrate from the current approach to the new one?

**Q37.16 [S] (Scenario)** A public API needs to be consumed by first-party apps, partners, and internal services with different trust levels.

- **Q37.16.1:** How would you classify the clients?
- **Q37.16.2:** What flow and identity would you require for each class?
- **Q37.16.3:** How would you keep the platform standards consistent across them?

**Q37.17 [L] (Scenario)** A new browser application can use SPA tokens, a BFF, or a server-side session.

- **Q37.17.1:** How would threat model and deployment constraints determine the choice?
- **Q37.17.2:** What would you choose for a high-risk application, and why?
- **Q37.17.3:** How would you migrate if the initial choice proves wrong?

**Q37.18 [L] (Scenario)** A company must choose JWT or opaque access tokens for high-risk APIs that require rapid revocation.

- **Q37.18.1:** Which security, latency, and availability trade-offs matter?
- **Q37.18.2:** What would you recommend?
- **Q37.18.3:** How would you test that revocation works within the required window?

**Q37.19 [L] (Scenario)** Business permissions change frequently across dozens of services.

- **Q37.19.1:** Which authorization decisions should be centralized, and which should remain local?
- **Q37.19.2:** What would you centralize, and how would you keep local enforcement simple?
- **Q37.19.3:** How would you measure the impact of the change?

**Q37.20 [L] (Scenario)** A SaaS platform serves enterprise tenants with separate identity providers.

- **Q37.20.1:** How would federation, tenant routing, issuer trust, and account linking work?
- **Q37.20.2:** How would you handle tenants that require their own identity provider but also single sign-on across a suite of applications?
- **Q37.20.3:** What would you do when a tenant's identity provider is unavailable?

**Q37.21 [L] (Scenario)** A merger introduces several identity providers and incompatible role models.

- **Q37.21.1:** How would you phase federation and authorization migration?
- **Q37.21.2:** What would you standardize before integrating the first new identity provider?
- **Q37.21.3:** How would you communicate the migration to users?

**Q37.22 [L] (Scenario)** An enterprise wants one access token valid for every internal API.

- **Q37.22.1:** What blast-radius, audience, and least-privilege problems would you raise?
- **Q37.22.2:** What would you propose instead?
- **Q37.22.3:** How would you handle services that legitimately need to call many APIs?

**Q37.23 [L] (Scenario)** A global platform requires active-active identity services.

- **Q37.23.1:** How would you handle keys, sessions, revocation, and data residency?
- **Q37.23.2:** What would you test before going active-active?
- **Q37.23.3:** How would you handle a regional failure during a key rotation?

**Q37.24 [L] (Scenario)** Teams use OAuth terminology inconsistently and deploy insecure flows, and the platform team is asked to fix it.

- **Q37.24.1:** Which platform defaults, policies, testing, and governance would you establish?
- **Q37.24.2:** How would you bring teams onto the standard without blocking them?
- **Q37.24.3:** How would you measure whether the standards are being applied in practice?

**Q37.25 [A] (Scenario)** You must modernize identity across an enterprise with hundreds of applications, multiple business units, and a mix of on-premises and cloud systems.

- **Q37.25.1:** What would you standardize, and what would you leave to application teams?
- **Q37.25.2:** How would you sequence the migration across business units?
- **Q37.25.3:** How would you handle business units that already have strong local identity solutions?
- **Q37.25.4:** How would you measure progress and reduce risk throughout?

---

*End of question bank.*