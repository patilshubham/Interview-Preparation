# OAuth 2.0, Authentication & Authorization — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Identity Fundamentals

- **(J)** What is identity?
  - What are credentials?
- **(J)** What is a principal?
  - What is a claim?
- **(J)** What is authentication?
  - How does it differ from authorization?
- **(J)** What is delegated authorization?
- **(M)** What is federation?
  - How does it differ from Single Sign-On?
- **(M)** What are knowledge, possession, and inherence factors?
  - How does multi-factor authentication combine them?
- **(M)** What is passwordless authentication?
  - What is step-up authentication?
- **(S)** What is the difference between authentication and authorization in a distributed system?
  - Where should each decision live?
- **(S)** What is the principle of least privilege?
  - What is deny by default?
- **(L)** How would you explain identity boundaries to a product team?
  - What would you standardize?

---

## 2. Authorization Models

- **(J)** What is Role-Based Access Control?
  - What are its limitations?
- **(M)** What is claims-based authorization?
  - How does it differ from roles?
- **(M)** What is Attribute-Based Access Control?
  - When would you use it?
- **(M)** What is resource-based authorization?
  - When is it needed?
- **(S)** What is the difference between RBAC, ABAC, and relationship-based authorization?
  - When would you choose each?
- **(S)** What is a Policy Decision Point?
  - What is a Policy Enforcement Point?
- **(S)** How would you centralize policy with local enforcement?
  - What are the trade-offs?
- **(S)** What is decision caching?
  - How would you invalidate it?
- **(S)** What is an explainable authorization decision?
  - Why does it matter?
- **(L)** How would you design an authorization model for a multi-tenant SaaS?
  - What would you centralize and what would you leave local?
- **(A)** How would you balance centralized policy against domain-owned rules?

---

## 3. OAuth 2.0 Purpose & Roles

- **(J)** What problem does OAuth 2.0 solve?
  - What is delegated access?
- **(J)** What are the OAuth roles?
  - Resource Owner, Client, Authorization Server, Resource Server?
- **(M)** Why is OAuth 2.0 an authorization framework, not an authentication protocol?
  - What does OpenID Connect add?
- **(M)** What is the difference between a public and confidential client?
  - How does client capability affect flow choice?
- **(M)** What are first-party and third-party clients?
  - How do their trust models differ?
- **(S)** What are browser, native, and server applications?
  - Which flows suit each?
- **(S)** What is an OAuth endpoint?
  - Name the common ones.
- **(S)** What is the discovery metadata endpoint?
  - What is the JWKS endpoint?
- **(L)** How would you classify clients for a platform?
  - What policies would you set per type?

---

## 4. OAuth Artifacts

- **(J)** What is an authorization code?
- **(J)** What is an access token?
- **(J)** What is a refresh token?
- **(M)** What are client credentials?
  - When are they used?
- **(M)** What is a scope?
  - What is consent?
- **(S)** What is the difference between a scope and an application permission?
  - How would you design scopes for least privilege?
- **(S)** What is incremental consent?
  - When would you use it?
- **(S)** What is user consent versus administrator consent?
  - How do they differ in multi-tenant systems?
- **(L)** How would you design a scope taxonomy for an API estate?
  - What would you avoid?

---

## 5. OAuth Flows

- **(J)** What is Authorization Code with PKCE?
  - Why is PKCE important?
- **(J)** What is Client Credentials?
  - When is it used?
- **(M)** What is Device Authorization?
  - When is it appropriate?
- **(M)** What is Refresh Token flow?
  - Why should refresh tokens be rotated?
- **(S)** How do you choose a flow by client capability?
  - What would you avoid?
- **(S)** Why are Implicit and Resource Owner Password Credentials grants avoided?
  - What replaced them?
- **(S)** What is the difference between `state`, `nonce`, and a PKCE verifier?
  - What does each protect against?
- **(S)** An SPA receives an authorization code, but the token endpoint rejects its exchange.
  - How would you diagnose redirect URI, PKCE, client, and code-lifetime issues?
- **(S)** Login intermittently fails with a `state` mismatch.
  - Which browser, cookie, proxy, and concurrent-login behaviors would you investigate?
- **(S)** A mobile application uses an embedded webview and stores a client secret in the package.
  - How would you redesign the flow?
- **(S)** A Device Authorization client polls too quickly and receives errors.
  - How should it respect interval, expiration, and user-decision responses?
- **(L)** How would you standardize OAuth flow selection across a platform?
  - What would you enforce?

---

## 6. OpenID Connect

- **(J)** What is OpenID Connect?
  - How does it relate to OAuth 2.0?
- **(J)** What is an ID token?
  - How does it differ from an access token?
- **(M)** What is the UserInfo endpoint?
  - When would you call it?
- **(M)** What are standard identity claims?
  - What do `sub`, `name`, `email` mean?
- **(M)** What are the `openid`, `profile`, and `email` scopes?
  - What does each request?
- **(S)** What is an authentication session?
  - How does it differ from an application session?
- **(S)** What is the Authorization Code flow response?
  - What is returned?
- **(S)** What is `acr` and `amr`?
  - When would you use them?
- **(S)** An ID token is valid, but the API rejects it.
  - Why should the client obtain and send an access token instead?
- **(S)** How do `state` and `nonce` differ in OpenID Connect?
  - What does each protect?
- **(L)** How would you integrate OpenID Connect across many applications?
  - What would you standardize?

---

## 7. Token Types & Intended Use

- **(M)** What is the difference between access, ID, and refresh tokens?
  - What is each for?
- **(M)** What is an authorization code?
  - Why is it short-lived and one-time?
- **(S)** Why should an ID token not be sent to an API?
  - What is token-type substitution?
- **(S)** What is a bearer token?
  - What are its risks?
- **(S)** What is an opaque token?
  - How does it differ from a JWT?
- **(S)** How would you decide between JWT and opaque access tokens?
  - What security, latency, and availability trade-offs matter?
- **(S)** What is audience restriction?
  - How does it reduce blast radius?
- **(S)** A token becomes too large for proxy headers after hundreds of roles are added.
  - How would you redesign permissions and claims?
- **(L)** How would you design a token architecture for a multi-service platform?
  - What would you standardize?

---

## 8. JWT Structure & Validation

- **(J)** What is a JWT?
  - What are its three parts?
- **(M)** What is a JOSE header?
  - What claims are in a JWT payload?
- **(M)** What is the signature?
  - How does it protect integrity?
- **(S)** What are registered claims?
  - What are custom claims?
- **(S)** What is the difference between a signed and encrypted token?
  - What is JWS?
  - What is JWE?
- **(S)** What claims must an API validate?
  - Why are issuer and audience both required?
- **(S)** What are `exp`, `nbf`, `iat`, `iss`, `aud`, `sub`, `jti`?
  - What does each mean?
- **(S)** How do you prevent algorithm confusion?
  - What is the `none` algorithm risk?
- **(S)** What is clock skew?
  - How would you configure it safely?
- **(S)** An API accepts a correctly signed token issued for another API.
  - Which validation check is missing?
- **(S)** An attacker changes a JWT algorithm or supplies an untrusted key reference.
  - How would strict algorithm and key-source configuration prevent acceptance?
- **(S)** Servers reject valid tokens for several minutes because their clocks differ.
  - How would you fix time synchronization without allowing excessive clock skew?
- **(L)** How would you standardize JWT validation across services?
  - What would you enforce?

---

## 9. Signing Keys & Rotation

- **(S)** What is asymmetric signing?
  - Why is it preferred for OAuth?
- **(S)** What is a key identifier?
  - Why is it important?
- **(S)** What is JWKS?
  - How is it retrieved and cached?
- **(S)** What is key rotation?
  - How would you handle overlapping validity?
- **(S)** What is unknown-key refresh?
  - Why is it needed?
- **(S)** What is fail-closed behavior?
  - Why does it matter?
- **(S)** All API requests fail immediately after an identity-provider signing-key rollover.
  - How should JWKS caching and unknown-key refresh work?
- **(S)** What is emergency key rollover?
  - What would you do?
- **(L)** How would you design a key lifecycle for a high-availability system?
- **(A)** How would you handle signing-key compromise across a multi-region deployment?

---

## 10. Opaque Token Validation

- **(S)** What is token introspection?
  - How does it work?
- **(S)** What is the `active` status?
  - What does it indicate?
- **(S)** How is introspection authenticated?
  - Why does it matter?
- **(S)** What are the caching trade-offs?
  - How would you balance freshness and availability?
- **(S)** What is the authorization-server dependency?
  - How would you mitigate it?
- **(S)** An opaque-token introspection endpoint slows down, causing every API request to stall.
  - How would you balance caching, revocation freshness, and availability?
- **(S)** How do local JWT validation and introspection differ?
  - When would you use each?
- **(L)** How would you design token validation for a high-throughput API?
  - What would you choose?

---

## 11. Refresh Token Security

- **(S)** What is refresh-token rotation?
  - Why is it important?
- **(S)** What is reuse detection?
  - What happens when reuse is detected?
- **(S)** What is revocation?
  - How does it work?
- **(S)** What are absolute and inactivity lifetimes?
  - How do they differ?
- **(S)** What is client binding?
  - Why does it matter?
- **(S)** How should refresh tokens be stored?
  - What would you avoid?
- **(S)** Refresh-token reuse is detected after rotation.
  - Which token family should be revoked, and what should the user experience be?
- **(S)** A leaked confidential-client secret is used from an unexpected region.
  - How would you contain the client without disrupting unrelated applications?
- **(L)** How would you design refresh-token security for a mobile application?
- **(A)** How would you handle refresh-token replay at scale?

---

## 12. Revocation & Logout

- **(S)** What is the token revocation endpoint?
  - How does it work?
- **(S)** Why is immediate JWT revocation difficult?
  - What strategies exist?
- **(S)** What is local application sign-out?
  - What is identity-provider session sign-out?
- **(S)** What is front-channel logout?
  - What is back-channel logout?
- **(S)** A user signs out of one application but remains signed in at the identity provider and other applications.
  - Which sessions and logout mechanisms are involved?
- **(S)** A JWT has not expired, but the user's access was revoked.
  - Which short-lifetime, introspection, event, or high-risk recheck strategies could apply?
- **(S)** An administrator permission must be removed immediately during an incident.
  - Which token, session, cache, and policy controls would you use?
- **(L)** How would you design a revocation strategy for a distributed system?
- **(A)** How would you balance revocation speed against availability and performance?

---

## 13. Consent & Scopes

- **(S)** How would you design scopes around delegated capabilities?
  - What would you avoid?
- **(S)** What is incremental consent?
  - When would you use it?
- **(S)** What is least-privilege scope request?
  - How would you enforce it?
- **(S)** What is user consent versus administrator consent?
  - How do they differ?
- **(S)** What is the difference between a scope and an application permission?
  - How would you map them?
- **(S)** What is consent phishing?
  - How would you prevent it?
- **(L)** How would you govern scopes across an API estate?
  - What would you standardize?

---

## 14. API Authorization

- **(M)** What is a scope check?
  - What is a role check?
- **(M)** What is a permission check?
  - How do they differ?
- **(S)** What is resource ownership?
  - Where should it be enforced?
- **(S)** What is policy-based authorization?
  - How does it work?
- **(S)** How do you separate coarse and fine-grained decisions?
  - Where does each belong?
- **(S)** A user can edit any invoice because the API checks only an `invoice.write` scope.
  - Where should resource ownership be enforced?
- **(S)** A user receives `403` despite having a valid access token.
  - How would you separate authentication, scope, role, tenant, and resource-policy failures?
- **(S)** A gateway validates tokens and authorizes routes, but internal services trust every forwarded request.
  - What bypass risk exists?
- **(S)** A relationship-based rule checks whether a user belongs to a document's owning team.
  - Where should the relationship data and decision logic live?
- **(L)** How would you design API authorization for a microservice estate?
- **(A)** How would you balance centralized policy against local enforcement?

---

## 15. Browser Application Patterns

- **(S)** What is Authorization Code with PKCE for SPAs?
  - How does it work?
- **(S)** What is Backend for Frontend?
  - What problem does it solve?
- **(S)** What is server-side token storage?
  - Why is it safer?
- **(S)** What are secure, HttpOnly, SameSite cookies?
  - How do they protect tokens?
- **(S)** What is CSRF protection for cookie-authenticated requests?
  - How would you implement it?
- **(S)** What is XSS risk for browser-held tokens?
  - How would you mitigate it?
- **(S)** An XSS vulnerability steals access and refresh tokens from browser storage.
  - Would a Backend for Frontend reduce the exposure, and what risks remain?
- **(S)** A BFF stores tokens server-side but cookie-authenticated POST requests are vulnerable to CSRF.
  - Which defenses are required?
- **(S)** A cookie works in development but is not sent in a cross-site production flow.
  - How would you reason about `SameSite`, `Secure`, domains, and browser rules?
- **(L)** How would you choose between SPA tokens, BFF, and server-side sessions?
- **(A)** How would you design browser identity architecture for a complex application?

---

## 16. Native & Mobile Applications

- **(S)** Why should native applications use the system browser?
  - What are the risks of embedded webviews?
- **(S)** What is a claimed HTTPS redirect URI?
  - How does it work?
- **(S)** What are custom URI scheme risks?
  - How would you mitigate them?
- **(S)** How does PKCE help native applications?
  - What does it protect?
- **(S)** What is platform secure storage?
  - How would you use it?
- **(S)** A native application's custom redirect URI can be claimed by another installed application.
  - Which redirect and PKCE protections reduce the risk?
- **(S)** A mobile application uses an embedded webview and stores a client secret in the package.
  - How would you redesign the flow?
- **(L)** How would you design authentication for a mobile application estate?
  - What would you standardize?

---

## 17. Service-to-Service Authentication

- **(S)** What is Client Credentials?
  - When would you use it?
- **(S)** What is workload identity?
  - How does it differ from static credentials?
- **(S)** What is managed identity?
  - When would you use it?
- **(S)** What are certificate or private-key credentials?
  - Why are they preferred over secrets?
- **(S)** Why does Client Credentials not represent a user?
  - What is missing?
- **(S)** A background worker needs to call an API with no signed-in user.
  - Which grant and identity should it use?
- **(S)** Static client secrets are copied into hundreds of deployments.
  - How would workload or managed identity change credential lifecycle?
- **(S)** A service uses Client Credentials but attempts to audit actions as the end user.
  - What identity information is missing?
- **(L)** How would you design service identity for a microservice estate?
- **(A)** How would you balance workload identity, certificate management, and operational complexity?

---

## 18. ASP.NET Core Authentication

- **(M)** How does authentication middleware work?
  - Where does it fit in the pipeline?
- **(M)** What is an authentication scheme?
  - How do multiple schemes work together?
- **(M)** What is the Cookie handler?
  - What is the OpenID Connect handler?
  - What is the JWT Bearer handler?
- **(S)** What are default authenticate, challenge, and forbid schemes?
  - How do they interact?
- **(S)** Why does authentication middleware order matter?
  - What happens if it is wrong?
- **(S)** How would you configure multiple authentication schemes?
  - When would you use them?
- **(S)** Authentication succeeds, but the callback loses its correlation cookie behind a load balancer.
  - Which HTTPS and forwarded-header settings would you inspect?
- **(S)** Users are redirected repeatedly between the application and identity provider.
  - How would you diagnose cookie policy, callback handling, proxy headers, and session state?
- **(L)** What is your standard ASP.NET Core authentication configuration?
  - What would you enforce?

---

## 19. ASP.NET Core Authorization

- **(M)** What is `[Authorize]`?
  - How do roles work?
- **(M)** How do policies work?
  - How do they differ from roles?
- **(S)** What are claims requirements?
  - How would you implement one?
- **(S)** What is a custom authorization requirement?
  - What is a handler?
- **(S)** What is resource-based authorization?
  - When is it needed?
- **(S)** What is a fallback authorization policy?
  - Why is it important?
- **(S)** What is the difference between `Challenge` and `Forbid`?
  - When would each occur?
- **(S)** A user receives `403` despite having a valid access token.
  - How would you separate authentication, scope, role, tenant, and resource-policy failures?
- **(S)** How would you test authorization policies?
  - What would you cover?
- **(L)** How would you design an authorization architecture for ASP.NET Core?
- **(A)** How would you govern authorization across many services?

---

## 20. OAuth 2.0 Threat Model

- **(S)** What is authorization-code interception?
  - How does PKCE prevent it?
- **(S)** What is redirect-URI manipulation?
  - How do exact matches prevent it?
- **(S)** What is login CSRF?
  - How does `state` prevent it?
- **(S)** What is authorization-response injection?
  - How would you prevent it?
- **(S)** What is a mix-up attack?
  - How would you prevent it?
- **(S)** What is access-token replay?
  - How do sender-constrained tokens help?
- **(S)** What is refresh-token theft?
  - How does rotation help?
- **(S)** What is an open redirector?
  - How does it enable attacks?
- **(S)** What is token leakage through URLs, logs, referrers, or telemetry?
  - How would you prevent it?
- **(S)** What is consent phishing?
  - How would you prevent it?
- **(S)** A login callback accepts an arbitrary return URL.
  - What attack is possible, and how would redirect validation change?
- **(L)** How would you threat-model an OAuth deployment?
  - What would you check?

---

## 21. OAuth 2.0 Security Best Current Practice

- **(S)** What is Authorization Code with PKCE?
  - Why is it required?
- **(S)** Why is exact redirect-URI matching required?
  - What attacks does it prevent?
- **(S)** What are sender-constrained tokens?
  - When are they justified?
- **(S)** What is refresh-token rotation or sender constraint?
  - Why is one required?
- **(S)** Why are deprecated grants avoided?
  - What replaced them?
- **(S)** What is audience restriction?
  - Why is it important?
- **(S)** How would you implement BCP across a platform?
  - What would you enforce?
- **(L)** How would you audit an OAuth deployment against BCP?
  - What would you check?

---

## 22. Sender-Constrained Tokens

- **(S)** What is Demonstrating Proof of Possession?
  - How does it work?
- **(S)** What is mutual TLS certificate binding?
  - When would you use it?
- **(S)** How does sender constraint reduce replay risk?
- **(S)** What are the key lifecycle and deployment trade-offs?
- **(S)** How do sender-constrained tokens differ from bearer tokens?
- **(S)** A certificate rotation breaks mutual-TLS-bound access tokens.
  - How would overlapping trust and coordinated rollout prevent the outage?
- **(L)** How would you design sender-constrained tokens for a high-risk API?
- **(A)** How would you choose between DPoP and mTLS for a platform?

---

## 23. Advanced Request Protection

- **(S)** What is Pushed Authorization Requests?
  - When would you use it?
- **(S)** What is a signed authorization request?
  - What does it protect?
- **(S)** What is request integrity and confidentiality?
  - How would you implement it?
- **(S)** What are high-assurance client use cases?
  - What would you require?
- **(L)** How would you design for high-assurance OAuth clients?
- **(A)** How would you balance security against usability and operational cost?

---

## 24. Token Exchange & Delegation

- **(S)** What is on-behalf-of access?
  - How does it work?
- **(S)** What is token exchange?
  - When would you use it?
- **(S)** What is delegation?
  - What is impersonation?
  - How do they differ?
- **(S)** What is audience downscoping?
  - Why is it important?
- **(S)** How do you preserve user and service identity?
  - What would you avoid?
- **(S)** Service A forwards the user's broad access token to every downstream service.
  - How would audience-specific token exchange reduce exposure?
- **(S)** Service and user identities are combined into one ambiguous claim set.
  - How would you preserve delegation and distinguish the actor from the subject?
- **(S)** A queue message triggers a privileged action hours after the user's token expires.
  - How should authorization context and business approval be represented?
- **(L)** How would you design delegation for a microservice architecture?
- **(A)** How would you prevent unrestricted token forwarding?

---

## 25. Claims & Authorization Design

- **(S)** What is a stable subject identifier?
  - Why is it important?
- **(S)** What is a pairwise subject identifier?
  - When would you use it?
- **(S)** What is the difference between roles and permissions?
  - When would you use each?
- **(S)** What are tenant and organization claims?
  - How would you use them?
- **(S)** What is claims transformation?
  - When would you use it?
- **(S)** What is dynamic policy data?
  - How would you incorporate it?
- **(S)** What is stale-claim risk?
  - How would you mitigate it?
- **(S)** What are token-size limits?
  - How would you stay within them?
- **(S)** Multiple services interpret the same role differently.
  - Would scopes, permissions, domain policies, or a central policy service create clearer boundaries?
- **(S)** Role changes take hours to affect active users because roles are embedded in long-lived JWTs.
  - How would you improve revocation freshness?
- **(L)** How would you design claims for a multi-tenant platform?
  - What would you include and exclude?

---

## 26. Fine-Grained Authorization

- **(S)** What is relationship-based authorization?
  - How does it work?
- **(S)** What is a Policy Decision Point?
  - What is a Policy Enforcement Point?
- **(S)** How would you centralize policy with local enforcement?
- **(S)** What is decision caching?
  - How would you invalidate it?
- **(S)** What is an explainable authorization decision?
- **(S)** An administrator permission must be removed immediately during an incident.
  - Which token, session, cache, and policy controls would you use?
- **(S)** A support engineer needs temporary elevated access to one tenant.
  - How would you design approval, expiration, step-up authentication, and audit?
- **(L)** How would you design fine-grained authorization for a complex domain?
- **(A)** How would you balance centralized policy against domain-owned rules?

---

## 27. Multi-Tenant Identity

- **(S)** What are tenant-specific issuers?
  - What are shared issuers?
  - What are the trade-offs?
- **(S)** How does issuer validation work in multi-tenant systems?
- **(S)** What are tenant membership and role boundaries?
- **(S)** What is cross-tenant access?
  - How would you control it?
- **(S)** What is home-realm discovery?
  - When would you use it?
- **(S)** What is tenant isolation beyond token claims?
- **(S)** A multi-tenant API accepts a token from an unapproved tenant.
  - How should issuer and tenant authorization be enforced?
- **(S)** A SaaS platform serves enterprise tenants with separate identity providers.
  - How would federation, tenant routing, issuer trust, and account linking work?
- **(L)** How would you design identity for a multi-tenant SaaS?
- **(A)** How would you handle tenant isolation across regions and data residency?

---

## 28. Federation

- **(S)** What is identity-provider brokering?
  - When would you use it?
- **(S)** What is SAML-to-OIDC federation?
  - How does it work?
- **(S)** What is account linking?
  - What are the risks?
- **(S)** What is just-in-time provisioning?
  - When would you use it?
- **(S)** What is federation trust lifecycle?
- **(S)** A merger introduces several identity providers and incompatible role models.
  - How would you phase federation and authorization migration?
- **(L)** How would you design a federation architecture?
- **(A)** How would you consolidate multiple identity providers?

---

## 29. Session Management

- **(S)** What is the difference between an application session and an identity-provider session?
- **(S)** What is session fixation prevention?
  - How would you implement it?
- **(S)** What are idle and absolute timeouts?
  - How do they differ?
- **(S)** What is reauthentication?
  - When would you require it?
- **(S)** What is step-up authentication?
  - When would you use it?
- **(S)** What is concurrent-session policy?
  - How would you enforce it?
- **(S)** What are global sign-out limitations?
- **(S)** A user signs out of one application but remains signed in at the identity provider and other applications.
  - Which sessions and logout mechanisms are involved?
- **(L)** How would you design session management for a multi-application platform?
- **(A)** How would you handle session consistency across regions?

---

## 30. Key & Secret Lifecycle

- **(S)** What are signing keys?
  - What are encryption keys?
- **(S)** What is client-secret rotation?
  - How would you implement it?
- **(S)** What is certificate rotation?
  - How would you handle overlapping validity?
- **(S)** What are hardware-backed keys?
  - When would you use them?
- **(S)** What is emergency key rollover?
  - What would you do?
- **(S)** What is trust-store and cache refresh?
- **(S)** A signing private key may have been exposed.
  - What must be rotated, revoked, investigated, and communicated?
- **(S)** A leaked confidential-client secret is used from an unexpected region.
  - How would you contain the client without disrupting unrelated applications?
- **(L)** How would you design a key lifecycle for a high-availability system?
- **(A)** How would you handle key compromise across a multi-region deployment?

---

## 31. API & Gateway Patterns

- **(S)** Should token validation happen at the gateway?
  - At the service?
  - Both?
- **(S)** What is gateway token exchange?
  - When would you use it?
- **(S)** What are external versus internal audiences?
  - How would you separate them?
- **(S)** How do you propagate user context?
  - How do you propagate service identity?
- **(S)** What is the risk of gateway-only authorization?
  - How would you prevent it?
- **(S)** A gateway validates tokens and authorizes routes, but internal services trust every forwarded request.
  - What bypass risk exists?
- **(S)** An internal API trusts network location instead of validating tokens.
  - How would a Zero Trust design change this boundary?
- **(S)** An API Gateway goes down whenever the identity provider is unavailable, even for requests with locally verifiable tokens.
  - Which runtime dependencies are unnecessary?
- **(L)** How would you design gateway and service authentication for a platform?
- **(A)** How would you balance centralized enforcement against service autonomy?

---

## 32. Performance & Reliability

- **(S)** What is local JWT validation?
  - What is introspection?
  - How do they differ in performance?
- **(S)** What is JWKS caching?
  - How would you handle refresh?
- **(S)** What is authorization-decision caching?
  - How would you invalidate it?
- **(S)** What is identity-provider outage behavior?
  - What would you design?
- **(S)** What are token endpoint rate limits?
  - How would you handle them?
- **(S)** What is a refresh storm?
  - How would you prevent it?
- **(S)** What are authentication dependency timeouts?
  - How would you set them?
- **(S)** The token endpoint receives a traffic spike when many access tokens expire simultaneously.
  - How would lifetime variation, refresh coordination, and caching help?
- **(S)** Authorization checks call a central policy service on every request and add unacceptable latency.
  - Which local enforcement and caching trade-offs would you evaluate?
- **(L)** How would you design identity for high availability?
- **(A)** How would you handle identity-provider regional failover?

---

## 33. Observability & Audit

- **(S)** What authentication and authorization events should be logged?
- **(S)** How would you correlate requests without logging tokens?
- **(S)** What are failed-validation reason categories?
  - How would you log them safely?
- **(S)** What consent and privilege changes should be audited?
- **(S)** What token issuance and revocation should be audited?
- **(S)** What is privacy-aware telemetry?
  - How would you implement it?
- **(S)** Identity logs contain email addresses, token claims, and client secrets.
  - How would you redesign telemetry for security and privacy?
- **(S)** Access tokens appear in application logs and tracing tags.
  - How would you contain the incident and prevent recurrence?
- **(L)** How would you design identity observability?
- **(A)** How would you balance audit requirements against privacy?

---

## 34. Testing

- **(S)** How would you test valid and invalid issuer or audience?
- **(S)** How would you test expired and not-yet-valid tokens?
- **(S)** How would you test missing and insufficient permissions?
- **(S)** How would you test signing-key rollover?
- **(S)** How would you test revocation and refresh-token reuse?
- **(S)** How would you test cross-tenant access?
- **(S)** How would you test authorization policies?
  - What would you cover?
- **(S)** How would you test browser redirect and CSRF?
- **(S)** How would you test token-validation failures?
- **(L)** What is your testing strategy for identity?
- **(A)** How would you automate identity testing across a platform?

---

## 35. Identity Boundary Design

- **(S)** What are workforce, customer, partner, and workload identities?
  - How do they differ?
- **(S)** What are identity domains and trust boundaries?
- **(S)** What is a centralized identity provider?
- **(S)** What are application-owned profiles versus identity data?
- **(S)** What are authoritative identity sources?
- **(S)** A company must choose JWT or opaque access tokens for high-risk APIs requiring rapid revocation.
  - Which security, latency, and availability trade-offs matter?
- **(L)** How would you design identity boundaries for an enterprise?
- **(A)** How would you separate workforce, customer, and machine identity?

---

## 36. Authorization Architecture

- **(S)** What is the difference between authentication provider and business authorization?
- **(S)** What are coarse-grained scopes at API boundaries?
- **(S)** What are fine-grained domain rules near protected resources?
- **(S)** When would you use a central policy service?
- **(S)** What is policy versioning and rollout?
- **(S)** What is authorization decision auditability?
- **(S)** Business permissions change frequently across dozens of services.
  - Which authorization decisions should be centralized, and which should remain local?
- **(L)** How would you design authorization architecture for a large system?
- **(A)** How would you balance central policy against domain autonomy?

---

## 37. Token Architecture

- **(S)** What are audience-specific tokens?
  - Why are they important?
- **(S)** What is token exchange between trust zones?
  - When would you use it?
- **(S)** What is sender constraint for high-risk APIs?
  - When would you use it?
- **(S)** How would you decide between JWT and opaque tokens?
  - What trade-offs matter?
- **(S)** An enterprise wants one access token valid for every internal API.
  - What blast-radius, audience, and least-privilege problems would you raise?
- **(L)** How would you design a token architecture for a platform?
- **(A)** How would you handle token exchange across trust zones?

---

## 38. Browser & Frontend Architecture

- **(S)** What is a SPA with public OAuth client?
  - What are its risks?
- **(S)** What is Backend for Frontend?
  - When would you use it?
- **(S)** What is a traditional server-side session?
  - How does it differ?
- **(S)** What are XSS versus CSRF trade-offs?
- **(S)** What are cross-domain application constraints?
- **(S)** What is token storage and renewal strategy?
- **(S)** A new browser application can use SPA tokens, a BFF, or a server-side session.
  - How would threat model and deployment constraints determine the choice?
- **(L)** How would you design browser identity architecture?
- **(A)** How would you standardize browser authentication across applications?

---

## 39. Service Identity Architecture

- **(S)** What are static client credentials versus workload identity?
- **(S)** What is certificate-based identity?
- **(S)** What is identity at workload, service, or environment level?
- **(S)** What are delegated user calls?
- **(S)** What is background processing without user context?
- **(S)** What are least-privilege service permissions?
- **(S)** A background worker needs to call an API with no signed-in user.
  - Which grant and identity should it use?
- **(S)** Static client secrets are copied into hundreds of deployments.
  - How would workload or managed identity change credential lifecycle?
- **(L)** How would you design service identity for a platform?
- **(A)** How would you balance workload identity against operational complexity?

---

## 40. Identity-Provider Resilience

- **(S)** What is runtime dependency mapping?
- **(S)** What are cached keys and local validation?
- **(S)** What is login versus API availability?
- **(S)** What are safe degradation boundaries?
- **(S)** What is regional failover?
- **(S)** What is recovery after key or configuration corruption?
- **(S)** An identity-provider regional outage prevents new logins.
  - Which existing sessions and API calls can safely continue?
- **(S)** Authentication latency increases only for federated customers.
  - How would distributed traces isolate the external identity-provider dependency?
- **(L)** How would you design for identity-provider resilience?
- **(A)** How would you handle active-active identity services?

---

## 41. Authorization Consistency

- **(S)** How would you achieve immediate privilege revocation?
- **(S)** What are stale tokens and cached decisions?
- **(S)** What are high-risk operation rechecks?
- **(S)** What is event-driven invalidation?
- **(S)** What is session and token termination?
- **(S)** What is emergency access revocation?
- **(S)** An administrator permission must be removed immediately during an incident.
  - Which token, session, cache, and policy controls would you use?
- **(S)** Role changes take hours to affect active users because roles are embedded in long-lived JWTs.
  - How would you improve revocation freshness?
- **(L)** How would you design for authorization consistency?
- **(A)** How would you balance revocation speed against availability?

---

## 42. Identity Security Operations

- **(S)** How would you respond to a compromised client?
- **(S)** How would you respond to a signing-key compromise?
- **(S)** How would you investigate refresh-token replay?
- **(S)** How would you handle credential rotation?
- **(S)** What detection and alerting would you implement?
- **(S)** What forensic audit trails would you keep?
- **(S)** A signing private key may have been exposed.
  - What must be rotated, revoked, investigated, and communicated?
- **(S)** A leaked confidential-client secret is used from an unexpected region.
  - How would you contain the client without disrupting unrelated applications?
- **(L)** How would you run an identity security incident?
- **(A)** How would you design identity security operations?

---

## 43. Protocol & Product Evaluation

- **(S)** What standards compliance would you check?
- **(S)** What security profiles are supported?
- **(S)** What key-management capabilities matter?
- **(S)** What is the multi-tenancy model?
- **(S)** What are extensibility boundaries?
- **(S)** What are portability and vendor lock-in concerns?
- **(S)** What operational maturity matters?
- **(S)** How would you evaluate an identity provider or authorization platform?
- **(L)** How would you choose an identity provider?
- **(A)** How would you balance standards compliance against vendor capabilities?

---

## 44. Legacy Modernization

- **(S)** How would you migrate basic or custom authentication to OIDC?
- **(S)** How would you migrate long-lived API keys to workload identity?
- **(S)** How would you migrate Implicit flow to Authorization Code with PKCE?
- **(S)** How would you migrate embedded login to system-browser redirect?
- **(S)** What is incremental application migration?
- **(S)** What is coexistence and rollback?
- **(S)** A merger introduces several identity providers and incompatible role models.
  - How would you phase federation and authorization migration?
- **(S)** How would you migrate a legacy application to OAuth 2.0 and OpenID Connect?
- **(L)** How would you plan a legacy authentication migration?
- **(A)** How would you modernize identity across an enterprise?

---

## 45. Enterprise Identity Architecture

- **(S)** What are identity domains and authorities?
- **(S)** What is federation topology?
- **(S)** What is customer, workforce, partner, and machine identity separation?
- **(S)** What are trust boundaries?
- **(S)** What is identity lifecycle ownership?
- **(S)** What is the tenant and organization model?
- **(S)** A company must choose between SPA tokens, BFF, and server-side sessions.
  - How would threat model and deployment constraints determine the choice?
- **(L)** How would you design enterprise identity architecture?
- **(A)** How would you govern identity across an enterprise?

---

## 46. Zero Trust Architecture

- **(S)** What is explicit authentication and authorization?
- **(S)** What are short-lived credentials?
- **(S)** What is workload identity?
- **(S)** What are continuous risk signals?
- **(S)** What is least privilege?
- **(S)** Why is network location insufficient trust?
- **(S)** An internal API trusts network location instead of validating tokens.
  - How would a Zero Trust design change this boundary?
- **(L)** How would you design Zero Trust identity?
- **(A)** How would you migrate to Zero Trust?

---

## 47. Authorization Platform Strategy

- **(S)** What is a shared policy language?
- **(S)** What is domain-owned authorization?
- **(S)** What are Policy Decision and Enforcement Points?
- **(S)** What is relationship and attribute data ownership?
- **(S)** What are decision latency and availability?
- **(S)** How would you govern without central bottlenecks?
- **(S)** Business permissions change frequently across dozens of services.
  - Which authorization decisions should be centralized, and which should remain local?
- **(L)** How would you design an authorization platform?
- **(A)** How would you balance central governance against domain autonomy?

---

## 48. Token & Trust-Zone Architecture

- **(S)** What are external and internal token audiences?
- **(S)** What is token exchange at boundaries?
- **(S)** What are sender-constrained tokens for high-value APIs?
- **(S)** What is key hierarchy and rotation?
- **(S)** What is data minimization?
- **(S)** What is trust-domain isolation?
- **(S)** An enterprise wants one access token valid for every internal API.
  - What blast-radius, audience, and least-privilege problems would you raise?
- **(L)** How would you design trust-zone architecture?
- **(A)** How would you isolate trust domains?

---

## 49. API & Microservices Architecture

- **(S)** What is gateway authentication?
- **(S)** What is service-level token validation?
- **(S)** What is end-user and workload identity propagation?
- **(S)** What are delegation chains?
- **(S)** What is asynchronous-message identity context?
- **(S)** How would you avoid bearer-token propagation everywhere?
- **(S)** Service A forwards the user's broad access token to every downstream service.
  - How would audience-specific token exchange reduce exposure?
- **(S)** A queue message triggers a privileged action hours after the user's token expires.
  - How should authorization context and business approval be represented?
- **(L)** How would you design identity for microservices?
- **(A)** How would you handle identity in event-driven architecture?

---

## 50. Multi-Region Identity

- **(S)** What is authorization-server availability?
- **(S)** What are globally distributed validation keys?
- **(S)** What is session and revocation consistency?
- **(S)** What is key rotation across regions?
- **(S)** What is regional data residency?
- **(S)** What is disaster recovery?
- **(S)** A global platform requires active-active identity services.
  - How would you handle keys, sessions, revocation, and data residency?
- **(L)** How would you design multi-region identity?
- **(A)** How would you handle identity data residency?

---

## 51. Security Governance

- **(S)** What are approved OAuth flows and client types?
- **(S)** What is redirect-URI registration?
- **(S)** What is client onboarding and ownership?
- **(S)** What is scope and permission governance?
- **(S)** What are key and secret standards?
- **(S)** What is threat modeling and security review?
- **(S)** What is incident-response ownership?
- **(S)** Teams use OAuth terminology inconsistently and deploy insecure flows.
  - Which platform defaults, policies, testing, and governance would you establish?
- **(L)** How would you govern identity security?
- **(A)** How would you build an identity security program?

---

## 52. Identity Observability

- **(S)** What authentication success and failure metrics matter?
- **(S)** What are authorization-denial trends?
- **(S)** What is token endpoint latency and errors?
- **(S)** What are refresh-token reuse alerts?
- **(S)** What is key-rotation health?
- **(S)** What is end-to-end audit correlation?
- **(S)** Identity logs contain email addresses, token claims, and client secrets.
  - How would you redesign telemetry for security and privacy?
- **(L)** How would you design identity observability?
- **(A)** How would you balance observability against privacy?

---

## 53. Scenario-Based Questions — Flow & Protocol Troubleshooting

**S1. Token Exchange Rejected**
An SPA receives an authorization code, but the token endpoint rejects its exchange.
- How would you diagnose redirect URI, PKCE, client, and code-lifetime issues?
- What would you fix?

**S2. `state` Mismatch**
Login intermittently fails with a `state` mismatch.
- Which browser, cookie, proxy, and concurrent-login behaviors would you investigate?
- What would you fix?

**S3. ID Token Rejected by API**
An ID token is valid, but the API rejects it.
- Why should the client obtain and send an access token instead?
- What would you change?

**S4. Mobile App with Embedded Webview**
A mobile application uses an embedded webview and stores a client secret in the package.
- How would you redesign the flow?
- What would you change?

**S5. Redirect Loop**
Users are redirected repeatedly between the application and identity provider.
- How would you diagnose cookie policy, callback handling, proxy headers, and session state?
- What would you fix?

**S6. Correlation Cookie Lost**
Authentication succeeds, but the callback loses its correlation cookie behind a load balancer.
- Which HTTPS and forwarded-header settings would you inspect?
- What would you fix?

**S7. Device Authorization Polling Too Fast**
A Device Authorization client polls too quickly and receives errors.
- How should it respect interval, expiration, and user-decision responses?
- What would you change?

**S8. Open Redirect in Callback**
A login callback accepts an arbitrary return URL.
- What attack is possible, and how would redirect validation change?
- What would you fix?

---

## 54. Scenario-Based Questions — Token Validation & Key Failures

**S9. Token for Another API Accepted**
An API accepts a correctly signed token issued for another API.
- Which validation check is missing?
- What would you fix?

**S10. Unapproved Tenant Token**
A multi-tenant API accepts a token from an unapproved tenant.
- How should issuer and tenant authorization be enforced?
- What would you change?

**S11. Signing-Key Rollover Fails**
All API requests fail immediately after an identity-provider signing-key rollover.
- How should JWKS caching and unknown-key refresh work?
- What would you fix?

**S12. Algorithm Confusion**
An attacker changes a JWT algorithm or supplies an untrusted key reference.
- How would strict algorithm and key-source configuration prevent acceptance?
- What would you change?

**S13. Clock Skew**
Servers reject valid tokens for several minutes because their clocks differ.
- How would you fix time synchronization without allowing excessive clock skew?
- What would you change?

**S14. Revoked User with Valid JWT**
A JWT has not expired, but the user's access was revoked.
- Which short-lifetime, introspection, event, or high-risk recheck strategies could apply?
- What would you change?

**S15. Token Too Large**
A token becomes too large for proxy headers after hundreds of roles are added.
- How would you redesign permissions and claims?
- What would you change?

**S16. Introspection Bottleneck**
An opaque-token introspection endpoint slows down, causing every API request to stall.
- How would you balance caching, revocation freshness, and availability?
- What would you fix?

---

## 55. Scenario-Based Questions — Browser, Session & Token Security

**S17. XSS Steals Tokens**
An XSS vulnerability steals access and refresh tokens from browser storage.
- Would a Backend for Frontend reduce the exposure, and what risks remain?
- What would you change?

**S18. BFF CSRF**
A BFF stores tokens server-side but cookie-authenticated POST requests are vulnerable to CSRF.
- Which defenses are required?
- What would you fix?

**S19. Partial Sign-Out**
A user signs out of one application but remains signed in at the identity provider and other applications.
- Which sessions and logout mechanisms are involved?
- What would you change?

**S20. Refresh-Token Reuse**
Refresh-token reuse is detected after rotation.
- Which token family should be revoked, and what should the user experience be?
- What would you fix?

**S21. Tokens in Logs**
Access tokens appear in application logs and tracing tags.
- How would you contain the incident and prevent recurrence?
- What would you change?

**S22. Shared Client Secret**
A public client uses a shared secret that has been extracted.
- Why can the secret not establish that application's identity?
- What would you change?

**S23. Native App Redirect Claim**
A native application's custom redirect URI can be claimed by another installed application.
- Which redirect and PKCE protections reduce the risk?
- What would you fix?

**S24. Cookie Not Sent Cross-Site**
A cookie works in development but is not sent in a cross-site production flow.
- How would you reason about `SameSite`, `Secure`, domains, and browser rules?
- What would you change?

---

## 56. Scenario-Based Questions — Authorization Decisions

**S25. Scope-Only Invoice Edit**
A user can edit any invoice because the API checks only an `invoice.write` scope.
- Where should resource ownership be enforced?
- What would you change?

**S26. 403 with Valid Token**
A user receives `403` despite having a valid access token.
- How would you separate authentication, scope, role, tenant, and resource-policy failures?
- What would you fix?

**S27. Stale Roles in JWT**
Role changes take hours to affect active users because roles are embedded in long-lived JWTs.
- How would you improve revocation freshness?
- What would you change?

**S28. Inconsistent Role Interpretation**
Multiple services interpret the same role differently.
- Would scopes, permissions, domain policies, or a central policy service create clearer boundaries?
- What would you change?

**S29. Gateway-Only Authorization**
A gateway validates tokens and authorizes routes, but internal services trust every forwarded request.
- What bypass risk exists?
- What would you fix?

**S30. Temporary Elevated Access**
A support engineer needs temporary elevated access to one tenant.
- How would you design approval, expiration, step-up authentication, and audit?
- What would you implement?

**S31. Relationship-Based Rule**
A relationship-based rule checks whether a user belongs to a document's owning team.
- Where should the relationship data and decision logic live?
- What would you design?

**S32. Emergency Permission Removal**
An administrator permission must be removed immediately during an incident.
- Which token, session, cache, and policy controls would you use?
- What would you change?

---

## 57. Scenario-Based Questions — Service-to-Service & Distributed Systems

**S33. Background Worker Without User**
A background worker needs to call an API with no signed-in user.
- Which grant and identity should it use?
- What would you implement?

**S34. Broad Token Forwarding**
Service A forwards the user's broad access token to every downstream service.
- How would audience-specific token exchange reduce exposure?
- What would you change?

**S35. Client Credentials Missing User**
A service uses Client Credentials but attempts to audit actions as the end user.
- What identity information is missing?
- What would you change?

**S36. Static Secrets Everywhere**
Static client secrets are copied into hundreds of deployments.
- How would workload or managed identity change credential lifecycle?
- What would you change?

**S37. Queue Message After Token Expiry**
A queue message triggers a privileged action hours after the user's token expires.
- How should authorization context and business approval be represented?
- What would you design?

**S38. Identity Provider Outage Blocks API**
An API Gateway goes down whenever the identity provider is unavailable, even for requests with locally verifiable tokens.
- Which runtime dependencies are unnecessary?
- What would you change?

**S39. Ambiguous Identity Claims**
Service and user identities are combined into one ambiguous claim set.
- How would you preserve delegation and distinguish the actor from the subject?
- What would you change?

**S40. Network Trust Instead of Tokens**
An internal API trusts network location instead of validating tokens.
- How would a Zero Trust design change this boundary?
- What would you change?

---

## 58. Scenario-Based Questions — Production, Performance & Incident Response

**S41. Token Expiry Spike**
The token endpoint receives a traffic spike when many access tokens expire simultaneously.
- How would lifetime variation, refresh coordination, and caching help?
- What would you change?

**S42. Federated Login Latency**
Authentication latency increases only for federated customers.
- How would distributed traces isolate the external identity-provider dependency?
- What would you fix?

**S43. Signing-Key Exposure**
A signing private key may have been exposed.
- What must be rotated, revoked, investigated, and communicated?
- What would you do?

**S44. Leaked Client Secret**
A leaked confidential-client secret is used from an unexpected region.
- How would you contain the client without disrupting unrelated applications?
- What would you change?

**S45. Authorization Latency**
Authorization checks call a central policy service on every request and add unacceptable latency.
- Which local enforcement and caching trade-offs would you evaluate?
- What would you change?

**S46. Sensitive Identity Logs**
Identity logs contain email addresses, token claims, and client secrets.
- How would you redesign telemetry for security and privacy?
- What would you change?

**S47. Regional Identity Outage**
An identity-provider regional outage prevents new logins.
- Which existing sessions and API calls can safely continue?
- What would you change?

**S48. mTLS Token Rotation**
A certificate rotation breaks mutual-TLS-bound access tokens.
- How would overlapping trust and coordinated rollout prevent the outage?
- What would you fix?

---

## 59. Scenario-Based Questions — Senior & Architect Decisions

**S49. JWT vs Opaque for High-Risk APIs**
A company must choose JWT or opaque access tokens for high-risk APIs requiring rapid revocation.
- Which security, latency, and availability trade-offs matter?
- What would you recommend?

**S50. Browser Application Token Strategy**
A new browser application can use SPA tokens, a BFF, or a server-side session.
- How would threat model and deployment constraints determine the choice?
- What would you choose?

**S51. Centralized vs Local Authorization**
Business permissions change frequently across dozens of services.
- Which authorization decisions should be centralized, and which should remain local?
- What would you design?

**S52. Multi-Tenant Federation**
A SaaS platform serves enterprise tenants with separate identity providers.
- How would federation, tenant routing, issuer trust, and account linking work?
- What would you design?

**S53. Merger Identity Consolidation**
A merger introduces several identity providers and incompatible role models.
- How would you phase federation and authorization migration?
- What would you do?

**S54. One Token for Every API**
An enterprise wants one access token valid for every internal API.
- What blast-radius, audience, and least-privilege problems would you raise?
- What would you propose instead?

**S55. Active-Active Identity**
A global platform requires active-active identity services.
- How would you handle keys, sessions, revocation, and data residency?
- What would you design?

**S56. Inconsistent OAuth Practices**
Teams use OAuth terminology inconsistently and deploy insecure flows.
- Which platform defaults, policies, testing, and governance would you establish?
- What would you do?

---

## 60. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Implicit flow in SPA
```javascript
// Implicit flow returns token in URL fragment
const token = window.location.hash.split("=")[1];
```

**(S)** Client secret in browser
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

**(S)** Missing PKCE
```javascript
// Authorization request without code_challenge
const url = `https://auth.example.com/authorize?response_type=code&client_id=spa&redirect_uri=${redirectUri}`;
```

**(S)** Missing `state`
```javascript
// No state parameter
const url = `https://auth.example.com/authorize?response_type=code&client_id=spa&redirect_uri=${redirectUri}&scope=openid`;
```

**(S)** ID token sent to API
```javascript
fetch("/api/data", {
    headers: { "Authorization": `Bearer ${idToken}` }
});
```

**(S)** JWT validation disabled
```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateIssuer = false,
    ValidateAudience = false,
    ValidateLifetime = false
};
```

**(S)** Algorithm not restricted
```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidAlgorithms = null // accept any
};
```

**(S)** Token in URL
```csharp
var url = $"/callback?access_token={token}";
```

**(S)** Long-lived access token
```csharp
var token = new JwtSecurityToken(
    expires: DateTime.UtcNow.AddYears(1)
);
```

**(S)** No refresh token rotation
```csharp
// Refresh token used repeatedly without rotation
var newToken = await RefreshAsync(refreshToken);
// refreshToken remains valid
```

**(S)** No audience check
```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateAudience = false // token for any API accepted
};
```

**(S)** Gateway-only authorization
```csharp
// Gateway validates token, but service trusts all requests
[HttpGet("/internal/data")]
public IActionResult GetData() => Ok(_data);
```

**(S)** Role in JWT forever
```csharp
// Roles embedded in token, valid for 24 hours
// No revocation mechanism
```

**(S)** CSRF missing on BFF
```csharp
[HttpPost("/transfer")]
public IActionResult Transfer(TransferRequest request)
{
    // cookie-authenticated, no antiforgery
    return Ok();
}
```

**(S)** Token logged
```csharp
_logger.LogInformation("Token: {Token}", accessToken);
```

**(S)** Client secret in source
```csharp
var clientSecret = "hardcoded-secret";
```

**(S)** Redirect URI wildcard
```csharp
RedirectUris = { "https://app.example.com/*" }
```

**(S)** No token binding
```csharp
// Bearer token used from any client
```

**(S)** Introspection on every request
```csharp
// Every API request calls introspection endpoint
var active = await IntrospectAsync(token);
```

---

## 61. Real-World Scenario Scripts

**S57. The Token Leak**
Access tokens appear in application logs.
- How would you contain the incident?
- What would you rotate?
- How would you prevent recurrence?

**S58. The Key Rotation Outage**
Signing-key rotation causes API failures.
- How would you recover?
- What would you change?
- How would you test?

**S59. The Refresh Storm**
A traffic spike occurs when tokens expire simultaneously.
- How would you diagnose?
- What would you change?
- How would you prevent it?

**S60. The Stale Permission**
A user retains access after role change.
- How would you investigate?
- What would you change?
- How would you test?

**S61. The Cross-Tenant Leak**
A user accesses another tenant's data.
- How would you investigate?
- What would you fix?
- How would you test?

**S62. The Open Redirect**
A login callback accepts arbitrary URLs.
- How would you detect?
- What would you fix?
- How would you prevent?

**S63. The Mobile Secret**
A mobile app embeds a client secret.
- How would you redesign?
- What would you change?
- How would you migrate?

**S64. The Identity Provider Outage**
An identity provider goes down.
- What continues working?
- What fails?
- How would you improve resilience?

**S65. The Federation Migration**
A company merges with another and must federate identities.
- How would you plan?
- What would you migrate first?
- How would you validate?

**S66. The Consent Phishing Attack**
Users grant access to a malicious application.
- How would you detect?
- What would you do?
- How would you prevent?

**S67. The Algorithm Confusion Attack**
An attacker exploits JWT validation.
- How would you detect?
- What would you fix?
- How would you test?

**S68. The Gateway Bypass**
Internal services trust all forwarded requests.
- How would you detect?
- What would you fix?
- How would you verify?

**S69. The Session Fixation**
An attacker fixes a session before login.
- How would you detect?
- What would you fix?
- How would you prevent?

**S70. The Identity Governance Gap**
Teams deploy inconsistent OAuth flows.
- How would you audit?
- What would you standardize?
- How would you enforce?

---