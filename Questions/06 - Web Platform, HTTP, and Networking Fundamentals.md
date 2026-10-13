# Web Platform, HTTP & Networking — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering the web platform, HTTP semantics, networking, browser security, and production networking behavior for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic.

---

## Table of Contents

1. [End-to-End Request Path & Network Stack](#1-end-to-end-request-path--network-stack)
2. [IP, Ports, Sockets & NAT](#2-ip-ports-sockets--nat)
3. [DNS](#3-dns)
4. [TCP & UDP](#4-tcp--udp)
5. [TLS & Certificates](#5-tls--certificates)
6. [URLs & HTTP Message Model](#6-urls--http-message-model)
7. [HTTP Methods & Semantics](#7-http-methods--semantics)
8. [Status Codes](#8-status-codes)
9. [HTTP Headers](#9-http-headers)
10. [Content, Encoding & Compression](#10-content-encoding--compression)
11. [Cookies & Session Security](#11-cookies--session-security)
12. [Caching: HTTP & CDN](#12-caching-http--cdn)
13. [Browser Security](#13-browser-security)
14. [Browser Storage & Service Workers](#14-browser-storage--service-workers)
15. [HTTP Versions: 1.1, 2 & 3](#15-http-versions-11-2--3)
16. [Intermediaries: Proxies, Load Balancers, Gateways & CDNs](#16-intermediaries-proxies-load-balancers-gateways--cdns)
17. [Real-Time Communication](#17-real-time-communication)
18. [ASP.NET Core Networking](#18-aspnet-core-networking)
19. [.NET HTTP Clients](#19-net-http-clients)
20. [Performance & Observability](#20-performance--observability)
21. [Resilience & Failure Semantics](#21-resilience--failure-semantics)
22. [Proxy Trust & Request Security](#22-proxy-trust--request-security)
23. [CDN & Edge Architecture](#23-cdn--edge-architecture)
24. [Advanced DNS & Global Routing](#24-advanced-dns--global-routing)
25. [Browser Loading & Rendering](#25-browser-loading--rendering)
26. [Code Reading & Debugging](#26-code-reading--debugging)
27. [Scenario-Based Interviews](#27-scenario-based-interviews)

---

## 1. End-to-End Request Path & Network Stack

**Q1.1 [J]** What happens, end to end, from typing a URL in the browser to seeing the rendered page?

- **Q1.1.1:** Where does DNS resolution fit in that path?
- **Q1.1.2:** Where does the TLS handshake fit?
- **Q1.1.3:** Where does a CDN fit, and how does it change the rest of the path?

**Q1.2 [J]** What are the layers of the network stack, and what does each layer do?

**Q1.3 [M]** What is encapsulation, and how does a packet travel through the stack?

**Q1.4 [M]** What is the difference between end-to-end and hop-by-hop behavior?

- **Q1.4.1:** Give an example of each in a real request path.

**Q1.5 [S] (Scenario)** A request is slow, and you need to determine which hop is responsible. Which hops would you measure first, and what tools would you use at each?

**Q1.6 [S]** What are the common failure points in a request path, and which ones are most common in production?

**Q1.7 [L] (Scenario)** You need to map a request as it flows through every service it touches in production. What correlation mechanisms would you need, and how would you ensure they survive across async and fire-and-forget work?

---

## 2. IP, Ports, Sockets & NAT

**Q2.1 [J]** What is an IP address, and how does IPv4 differ from IPv6?

**Q2.2 [J]** What is a port, and what is the difference between a well-known port and an ephemeral port?

**Q2.3 [M]** What is a socket, and what is a socket endpoint?

**Q2.4 [M]** What is NAT, why does it exist, and what problems does it create?

**Q2.5 [M]** What is a private IP address, and what about a loopback address?

**Q2.6 [S] (Scenario)** A service creates a new HTTP client per request and eventually cannot open new connections. How would connection pooling and ephemeral port exhaustion explain the failure?

- **Q2.6.1:** How would you detect the problem in production?
- **Q2.6.2:** How would you fix it, and what would you change in the client-creation pattern?

**Q2.7 [S] (Scenario)** IPv4 clients work, but IPv6-capable clients fail to reach the same service. Which DNS, routing, listener, and firewall paths differ between the two?

- **Q2.7.1:** How would you diagnose the difference methodically?

**Q2.8 [S]** What is ephemeral port exhaustion, and how would you detect and prevent it?

**Q2.9 [L] (Scenario)** You need to design a service that must handle both IPv4 and IPv6 at scale. What operational challenges would you need to address?

---

## 3. DNS

**Q3.1 [J]** What is DNS, and what does it resolve?

**Q3.2 [J]** What is a resolver, and what is the difference between a stub resolver and a recursive resolver?

**Q3.3 [M]** What are the steps of a DNS lookup, including root, TLD, and authoritative servers?

**Q3.4 [M]** What is a DNS record, and what are the common record types?

**Q3.5 [M]** What is TTL, and what does it affect?

**Q3.6 [S]** What is the difference between an A record and a CNAME?

- **Q3.6.1:** What about AAAA?
- **Q3.6.2:** What about an ALIAS record or CNAME flattening?

**Q3.7 [S]** What is split-horizon DNS, and when would you use it?

**Q3.8 [S] (Scenario)** A DNS record was changed, but some users still reach the old endpoint hours later.

- **Q3.8.1:** How do TTLs and resolver caches explain the delay?
- **Q3.8.2:** How would you reduce the impact of a future DNS change?

**Q3.9 [S] (Scenario)** A new deployment works when accessed by IP but fails when accessed by hostname.

- **Q3.9.1:** Which DNS record, resolver, certificate, and virtual-host checks would you perform?

**Q3.10 [S] (Scenario)** One region resolves a private service to its public address instead of its private address.

- **Q3.10.1:** Which split-DNS and resolver paths should be inspected?
- **Q3.10.2:** How would you fix it?

**Q3.11 [S]** What is negative caching, and what problems can it cause?

**Q3.12 [S]** What are MX, TXT, SRV, CAA, NS, and PTR records used for?

- **Q3.12.1:** Give a realistic use case for each.

**Q3.13 [L] (Scenario)** You need to migrate a service from one DNS provider to another with zero downtime. What is your sequence?

- **Q3.13.1:** How do you handle TTLs, verification of propagation, and rollback?

**Q3.14 [A] (Scenario)** How does DNS fit into a global failover strategy, and what are its limitations when fast failover is required?

---

## 4. TCP & UDP

**Q4.1 [J]** What is TCP, and what guarantees does it provide?

**Q4.2 [J]** What is UDP, and what guarantees does it not provide?

**Q4.3 [M]** How does the TCP three-way handshake work, and why does it exist?

**Q4.4 [M]** What is retransmission, and what triggers it?

**Q4.5 [M]** What is flow control, and what is congestion control?

**Q4.6 [S]** What is the difference between a TCP reset and an orderly close, and what causes each?

**Q4.7 [S]** What is TCP keep-alive, and when would you use it?

**Q4.8 [S]** What is a half-open connection, and why is it dangerous?

**Q4.9 [S]** What is head-of-line blocking, and how does it affect HTTP/1.1?

- **Q4.9.1:** What about HTTP/2?

**Q4.10 [S] (Scenario)** TCP connects successfully, but the request times out before receiving response headers.

- **Q4.10.1:** Which later layers remain suspect?
- **Q4.10.2:** How would you diagnose each layer in order?

**Q4.11 [S]** What is RTT, and how does it affect request latency?

**Q4.12 [S]** What is the difference between a receive window and a send window?

**Q4.13 [L] (Scenario)** When would you choose UDP over TCP for an application, and what would you need to implement on top of UDP to replace TCP's guarantees?

**Q4.14 [A]** How does QUIC change the transport model, and what problems does it solve?

---

## 5. TLS & Certificates

**Q5.1 [J]** What security properties does TLS provide — confidentiality, integrity, and authentication?

**Q5.2 [M]** What is a certificate, and what does it contain?

**Q5.3 [M]** What is a certificate authority, and what is a certificate chain?

**Q5.4 [M]** How is a server certificate validated, including hostname validation and chain validation?

**Q5.5 [S]** What is the TLS handshake, and what happens at each step?

**Q5.6 [S]** What is SNI, and why does it matter for virtual hosting?

**Q5.7 [S]** What is ALPN, and how does it relate to HTTP/2 and HTTP/3?

**Q5.8 [S]** What is TLS session resumption, and what are its trade-offs?

**Q5.9 [S]** What is mutual TLS, and when would you use it?

**Q5.10 [S]** What is TLS termination, and what about re-encryption?

- **Q5.10.1:** What are the trade-offs of terminating at the edge versus re-encrypting to the origin?

**Q5.11 [S] (Scenario)** A certificate is valid in a browser but rejected by a backend service.

- **Q5.11.1:** Which trust chain, hostname, SNI, and clock issues would you inspect?
- **Q5.11.2:** How would you fix it?

**Q5.12 [S] (Scenario)** Certificate rotation causes intermittent failures that affect only some instances.

- **Q5.12.1:** How would overlapping trust and rollout sequencing prevent it?
- **Q5.12.2:** What would you test before and after?

**Q5.13 [S]** What is perfect forward secrecy, and why does it matter?

**Q5.14 [S]** What is certificate pinning, and what are the risks?

**Q5.15 [S]** What is OCSP, and what are its limitations?

**Q5.16 [L] (Scenario)** You need to rotate TLS certificates across a large fleet without downtime. What is your sequence, and what would you automate?

**Q5.17 [A] (Scenario)** How would you design a mutual-TLS identity lifecycle for a large system with many services?

---

## 6. URLs & HTTP Message Model

**Q6.1 [J]** What are the parts of a URL — scheme, host, port, path, query, and fragment?

**Q6.2 [J]** What is an origin, and why does it matter?

**Q6.3 [M]** What is percent encoding, and when is it required?

**Q6.4 [M]** What is the structure of an HTTP request — request line, headers, body?

**Q6.5 [M]** What is the structure of an HTTP response — status line, headers, body?

**Q6.6 [S]** What is the difference between a resource and a representation, and why does it matter?

**Q6.7 [S]** What is content negotiation, and how does it work?

**Q6.8 [S]** What are pseudo-headers in HTTP/2, and how do they differ from HTTP/1.1?

**Q6.9 [S]** What is the fragment in a URL for, and does it go to the server?

**Q6.10 [S] (Scenario)** A generated link contains an encoded `%2F` in the path, and it behaves inconsistently across proxies.

- **Q6.10.1:** What could go wrong with `%2F` handling?
- **Q6.10.2:** How would you handle it consistently across the platform?

---

## 7. HTTP Methods & Semantics

**Q7.1 [J]** What is the difference between GET and POST?

**Q7.2 [M]** What does it mean for a method to be safe, and what does it mean to be idempotent?

**Q7.3 [M]** Which HTTP methods are safe, and which are idempotent?

**Q7.4 [M]** What is the difference between PUT and PATCH, and when would you use each?

**Q7.5 [S]** What is the difference between POST and PUT for creating a resource, and when would you use each?

**Q7.6 [S] (Scenario)** A PUT endpoint performs a partial update and behaves differently when the same request is repeated.

- **Q7.6.1:** Which contract confusion exists?
- **Q7.6.2:** How would you fix it — semantics, method choice, or documentation?

**Q7.7 [S] (Scenario)** A retry after a timeout creates two orders in production.

- **Q7.7.1:** Which method semantics and idempotency mechanisms were missing?
- **Q7.7.2:** How would you fix it, and how would you test it?

**Q7.8 [S]** What does HEAD do, and when would you use it?

**Q7.9 [S]** What does OPTIONS do, and how does it relate to CORS?

**Q7.10 [L]** How would you design an API's method semantics for consistency across a team?

---

## 8. Status Codes

**Q8.1 [J]** What is the difference between 2xx, 3xx, 4xx, and 5xx?

**Q8.2 [M]** What is the difference between 200, 201, 202, and 204?

- **Q8.2.1:** When would you return each?

**Q8.3 [M]** What is the difference between 301, 302, 303, 307, and 308?

- **Q8.3.1:** Which of these preserve the request method?

**Q8.4 [M]** What is the difference between 400, 401, 403, and 404?

- **Q8.4.1:** When would you use each?

**Q8.5 [M]** What is the difference between 409, 412, 415, and 422?

**Q8.6 [S]** What is the difference between 500, 502, 503, and 504?

- **Q8.6.1:** Which indicates a proxy problem, and which indicates an origin problem?

**Q8.7 [S]** What is 429, and what header should accompany it?

**Q8.8 [S]** When would you return 202 instead of 200?

- **Q8.8.1:** What does the client do next?

**Q8.9 [S]** When would you return 412, and how does it relate to conditional requests?

**Q8.10 [S] (Scenario)** A proxy returns 502, 503, or 504.

- **Q8.10.1:** How would you distinguish a bad upstream response from an unavailable upstream versus a timeout?
- **Q8.10.2:** What would you check at each layer?

**Q8.11 [S]** What is the difference between 404 and 410, and when would you return 410?

**Q8.12 [L]** How would you define a consistent error-response format across an API estate?

---

## 9. HTTP Headers

**Q9.1 [J]** What is the `Host` header, and why does it matter?

**Q9.2 [M]** What is `Content-Type`, and what is `Accept`?

**Q9.3 [M]** What is the `Authorization` header, and what are the common schemes?

**Q9.4 [M]** What is `Location`, and when would you return it?

**Q9.5 [S]** What is `Cache-Control`, and what are the common directives?

**Q9.6 [S]** What is `ETag`, and how does it differ from `Last-Modified`?

**Q9.7 [S]** What is `Vary`, and what problem does it solve?

**Q9.8 [S]** What is `Content-Encoding`, and how does it differ from `Content-Type`?

**Q9.9 [S]** What is `traceparent`, and how does distributed tracing propagation work across HTTP?

**Q9.10 [S]** What is `Retry-After`, and when would you use it?

**Q9.11 [S]** What are rate-limit headers, and what do they tell the client?

**Q9.12 [S]** What is `Forwarded`, and how does it differ from `X-Forwarded-For`?

**Q9.13 [S]** What is the `Referrer-Policy` header, and what does it control?

**Q9.14 [S]** What is the `Origin` header, and when does the browser send it?

**Q9.15 [L]** What headers would you standardize across an API estate, and how would you enforce them?

---

## 10. Content, Encoding & Compression

**Q10.1 [J]** What is a media type, and what are common examples?

**Q10.2 [M]** What is character encoding, and what is UTF-8?

**Q10.3 [M]** What is JSON, and what are its limitations?

**Q10.4 [M]** What is form data, and how does it differ from JSON?

**Q10.5 [S]** What is `Content-Length`, and what happens if it is wrong?

**Q10.6 [S]** What is chunked transfer encoding, and when would you use it?

**Q10.7 [S]** What is gzip, and what about Brotli?

- **Q10.7.1:** How does the client negotiate compression with the server?

**Q10.8 [S] (Scenario)** A response is compressed locally but not behind a reverse proxy.

- **Q10.8.1:** Which negotiation or proxy behavior should be inspected?
- **Q10.8.2:** How would you fix it?

**Q10.9 [S] (Scenario)** Compression reduces bandwidth but raises CPU and creates a security concern for responses containing secrets.

- **Q10.9.1:** Where should compression be disabled or tuned?
- **Q10.9.2:** What is the security concern, and how would you mitigate it?

**Q10.10 [S] (Scenario)** A large download consumes server memory because every layer in the pipeline buffers it.

- **Q10.10.1:** Where should streaming be enabled?
- **Q10.10.2:** What would you change in the request-response pipeline?

**Q10.11 [L]** How would you define compression standards across a platform?

---

## 11. Cookies & Session Security

**Q11.1 [J]** What is a cookie, and how does it differ from browser storage?

**Q11.2 [M]** What are the `Domain` and `Path` attributes on a cookie?

**Q11.3 [M]** What is the `Secure` attribute?

**Q11.4 [M]** What is the `HttpOnly` attribute?

**Q11.5 [S]** What is the `SameSite` attribute, and what are its values?

- **Q11.5.1:** What is the difference between `Lax`, `Strict`, and `None`?

**Q11.6 [S]** What is a session cookie versus a persistent cookie?

**Q11.7 [S] (Scenario)** Cookies work on localhost but disappear in production.

- **Q11.7.1:** Which scheme, domain, SameSite, and proxy settings differ between the two environments?
- **Q11.7.2:** How would you fix it?

**Q11.8 [S] (Scenario)** A cross-site login callback loses its cookie.

- **Q11.8.1:** Which SameSite, Secure, domain, and redirect behaviors matter?
- **Q11.8.2:** How would you fix it?

**Q11.9 [S] (Scenario)** Logout succeeds, but the browser Back button displays sensitive cached content.

- **Q11.9.1:** Which cache directives are required on sensitive responses?
- **Q11.9.2:** How would you fix it consistently across the application?

**Q11.10 [S]** What is a CSRF attack, and how do cookies and SameSite relate to it?

- **Q11.10.1:** How does a CSRF token help?

**Q11.11 [S]** What is session rotation, and when should it happen?

**Q11.12 [S]** How would you revoke a session, and what are the challenges in doing so reliably?

**Q11.13 [L]** What is your cookie policy for a production web application?

---

## 12. Caching: HTTP & CDN

**Q12.1 [J]** What is caching, and why is it important?

**Q12.2 [M]** What is the difference between a browser cache and a shared cache?

**Q12.3 [M]** What is freshness, and what is validation?

**Q12.4 [S]** What is `Cache-Control`, and what do the common directives do?

**Q12.5 [S]** What is `max-age`, and what is `s-maxage`?

- **Q12.5.1:** What is the difference between the two?

**Q12.6 [S]** What is the difference between `no-cache` and `no-store`, and when would you use each?

**Q12.7 [S]** What is the difference between `public` and `private` in cache directives?

**Q12.8 [S]** What is `must-revalidate`, and what is `stale-while-revalidate`?

**Q12.9 [S]** What is an ETag, and what is the difference between a strong and weak ETag?

**Q12.10 [S]** What is a conditional request, and how does it work?

- **Q12.10.1:** What is the difference between `If-None-Match` and `If-Modified-Since`?

**Q12.11 [S] (Scenario)** A CDN caches one user's personalized response and serves it to another user.

- **Q12.11.1:** Which cache-control and cache-key error caused it?
- **Q12.11.2:** How would you fix it and prevent recurrence?

**Q12.12 [S] (Scenario)** An API returns 304, but the client displays stale incompatible data.

- **Q12.12.1:** Which validator or representation-version assumption is wrong?
- **Q12.12.2:** How would you fix it?

**Q12.13 [S] (Scenario)** Static assets remain stale after a rollback and redeployment.

- **Q12.13.1:** How would content-addressed filenames change release behavior?
- **Q12.13.2:** What would you change about the build or deploy process?

**Q12.14 [S] (Scenario)** Edge caching lowers origin load but serves stale authorization decisions.

- **Q12.14.1:** Which data should never use shared caching?
- **Q12.14.2:** How would you prevent it structurally?

**Q12.15 [S]** What is cache poisoning, and how would you prevent it?

**Q12.16 [S]** What is a cache stampede, and how would you prevent it?

**Q12.17 [S]** What is negative caching, and when would you use it?

**Q12.18 [L] (Scenario)** How would you design a caching strategy for a global application with multiple tiers?

**Q12.19 [A] (Scenario)** How do you handle cache invalidation across a distributed system without breaking correctness?

---

## 13. Browser Security

**Q13.1 [J]** What is the same-origin policy, and why does it exist?

**Q13.2 [M]** What is CORS, and how does it work?

**Q13.3 [M]** What is a preflight request, and what triggers it?

**Q13.4 [S]** Why is CORS not authorization, and what does it actually protect against?

**Q13.5 [S] (Scenario)** A browser sends a preflight that fails even though the API accepts the actual request method.

- **Q13.5.1:** Which CORS response is incomplete?
- **Q13.5.2:** How would you fix it?

**Q13.6 [S]** What is XSS, and how does it differ from CSRF?

- **Q13.6.1:** How would you prevent each?

**Q13.7 [S]** What is Content Security Policy, and what problem does it solve?

- **Q13.7.1:** What is a common misconfiguration?

**Q13.8 [S]** What is Subresource Integrity, and when would you use it?

**Q13.9 [S]** What is mixed content, and why is it dangerous?

**Q13.10 [S]** What is clickjacking, and how would you prevent it?

**Q13.11 [S]** What is Trusted Types, and what problem does it address?

**Q13.12 [S]** What are Cross-Origin Resource Policy, Cross-Origin Opener Policy, and Cross-Origin Embedder Policy?

**Q13.13 [S]** What are Fetch Metadata headers, and how do they help defend against cross-site attacks?

**Q13.14 [L]** What security headers would you standardize across a platform?

**Q13.15 [A] (Scenario)** How do you enforce browser security policy across many teams without suppressing local improvements?

---

## 14. Browser Storage & Service Workers

**Q14.1 [M]** What are cookies, `localStorage`, `sessionStorage`, and IndexedDB?

- **Q14.1.1:** When would you use each?

**Q14.2 [S]** What is a Service Worker, what can it do, and what are its limitations?

**Q14.3 [S]** What is Cache Storage, and how does it differ from the HTTP cache?

**Q14.4 [S] (Scenario)** A Service Worker serves incompatible cached API data after an application upgrade.

- **Q14.4.1:** How should cache versioning and activation work?
- **Q14.4.2:** How would you fix it and prevent recurrence?

**Q14.5 [S] (Scenario)** Browser storage contains long-lived tokens that are stolen through XSS.

- **Q14.5.1:** Would HttpOnly cookies and a Backend for Frontend reduce exposure?
- **Q14.5.2:** What would you change about the authentication architecture?

**Q14.6 [S]** What data should never be stored in browser-accessible storage, and why?

**Q14.7 [S]** What is offline consistency, and how would you handle conflicting changes when the client reconnects?

**Q14.8 [L]** What is your browser storage policy for a production application?

---

## 15. HTTP Versions: 1.1, 2 & 3

**Q15.1 [J]** What is HTTP, and what is the request-response model?

**Q15.2 [M]** What is HTTP/1.1, and what are persistent connections?

**Q15.3 [M]** What is HTTP/2, and what is multiplexing?

- **Q15.3.1:** What is header compression, and how does it work?

**Q15.4 [S]** What is HTTP/3, and what is QUIC?

- **Q15.4.1:** Why does HTTP/3 use QUIC instead of TCP?

**Q15.5 [S]** What is head-of-line blocking, and how does HTTP/1.1 suffer from it?

- **Q15.5.1:** How does HTTP/2 address it at the application layer?
- **Q15.5.2:** What about at the transport layer?

**Q15.6 [S] (Scenario)** HTTP/2 multiplexes requests over one connection, yet packet loss increases the latency of every request on that connection.

- **Q15.6.1:** Would more connections or HTTP/3 help?
- **Q15.6.2:** What are the trade-offs of each?

**Q15.7 [S]** How does HTTP version negotiation work, and what is ALPN's role?

**Q15.8 [S]** What are the operational trade-offs of HTTP/2 versus HTTP/3?

**Q15.9 [L]** When would you require HTTP/2 or HTTP/3 across a platform?

---

## 16. Intermediaries: Proxies, Load Balancers, Gateways & CDNs

**Q16.1 [J]** What is a proxy, and what is the difference between a forward and a reverse proxy?

**Q16.2 [M]** What is a load balancer, and how does it differ from a reverse proxy?

**Q16.3 [M]** What is an API Gateway, and what does it do?

**Q16.4 [M]** What is a CDN, and what does it cache?

**Q16.5 [S]** What is a WAF, and what does it protect against?

**Q16.6 [S]** What is the difference between a Layer 4 and a Layer 7 load balancer, and when would you use each?

**Q16.7 [S]** What are sticky sessions, and why can they be problematic?

**Q16.8 [S]** What is connection draining, and why does it matter during deployment?

**Q16.9 [S] (Scenario)** Clients intermittently receive connection resets during a deployment.

- **Q16.9.1:** How should load-balancer draining and application shutdown coordinate?
- **Q16.9.2:** What would you fix?

**Q16.10 [S]** What are forwarded headers, and which ones are common?

- **Q16.10.1:** What are the trust issues with forwarded headers?

**Q16.11 [S]** What is the difference between `X-Forwarded-For` and `Forwarded`?

**Q16.12 [S] (Scenario)** A client IP header can be spoofed by direct callers.

- **Q16.12.1:** Where should trusted proxies overwrite or sanitize it?
- **Q16.12.2:** How would you fix it at the edge?

**Q16.13 [S] (Scenario)** An application behind a proxy enters an HTTPS redirect loop.

- **Q16.13.1:** Which scheme and forwarded-header trust configuration is wrong?
- **Q16.13.2:** How would you fix it?

**Q16.14 [S] (Scenario)** Generated links use an internal hostname instead of the public one.

- **Q16.14.1:** Which Host and forwarded-host behavior should be corrected?

**Q16.15 [S] (Scenario)** A WebSocket works locally but disconnects every minute in production.

- **Q16.15.1:** Which proxy idle timeout and heartbeat settings would you inspect?
- **Q16.15.2:** How would you fix it?

**Q16.16 [S] (Scenario)** A streaming endpoint works in Kestrel but arrives as one buffered response through the gateway.

- **Q16.16.1:** Which intermediary setting is responsible?
- **Q16.16.2:** How would you fix it?

**Q16.17 [L] (Scenario)** How would you design an edge architecture for a global application?

**Q16.18 [A] (Scenario)** How do you choose between a load balancer, API gateway, CDN, and WAF for a given system?

---

## 17. Real-Time Communication

**Q17.1 [M]** What is polling, and what are its limitations?

**Q17.2 [M]** What is long polling, and how does it differ from polling?

**Q17.3 [S]** What is Server-Sent Events, and when would you use it?

**Q17.4 [S]** What is a WebSocket, and how does it differ from HTTP?

**Q17.5 [S]** What is HTTP streaming, and how does it work?

**Q17.6 [S] (Scenario)** A team wants WebSockets for every live update.

- **Q17.6.1:** Which scale, ordering, fallback, and operational requirements would justify them?
- **Q17.6.2:** What would you use instead for updates that do not need bidirectional communication?

**Q17.7 [S]** How do heartbeats work for real-time connections, and why are they needed?

**Q17.8 [S]** How does reconnection work, and what are resume tokens?

**Q17.9 [S]** What is message ordering, and how would you handle duplicates?

**Q17.10 [S] (Scenario)** Millions of WebSocket connections must survive regional traffic shifts.

- **Q17.10.1:** Which connection-state and reconnection strategy is needed?
- **Q17.10.2:** How would you coordinate connection draining with regional failover?

**Q17.11 [L] (Scenario)** How would you choose between SSE, WebSockets, and gRPC for a real-time feature?

---

## 18. ASP.NET Core Networking

**Q18.1 [M]** What is Kestrel, and why is it commonly placed behind a reverse proxy?

**Q18.2 [S]** How should ASP.NET Core trust forwarded headers?

- **Q18.2.1:** What is the Forwarded Headers Middleware, and what does it do?
- **Q18.2.2:** What is the security risk of trusting all proxies?

**Q18.3 [S] (Scenario)** Kestrel records the proxy address instead of the client address.

- **Q18.3.1:** How should Forwarded Headers Middleware be configured safely?
- **Q18.3.2:** What verification would you require before trusting forwarded headers?

**Q18.4 [S]** How does HTTPS redirection work, and what is HSTS?

- **Q18.4.1:** When would you enable HSTS, and what are the risks of enabling it too aggressively?

**Q18.5 [S]** How do you limit request body size, and why does it matter?

**Q18.6 [S]** How does response compression work in ASP.NET Core, and when would you enable it?

**Q18.7 [S]** What is output caching, and how does it differ from response caching?

**Q18.8 [S] (Scenario)** A controller ignores `RequestAborted`, so expensive work continues after clients disconnect.

- **Q18.8.1:** How should cancellation propagate from `RequestAborted` into the domain?
- **Q18.8.2:** How would you fix it across the codebase?

**Q18.9 [S] (Scenario)** Large uploads exhaust application memory.

- **Q18.9.1:** Which request limits and streaming APIs should replace buffering?
- **Q18.9.2:** What would you change about the upload pipeline?

**Q18.10 [S] (Scenario)** Outbound requests hang longer than the endpoint's total latency budget.

- **Q18.10.1:** How should timeout layers be composed?
- **Q18.10.2:** What would you change?

**Q18.11 [L]** What is your standard configuration for Kestrel behind a reverse proxy?

---

## 19. .NET HTTP Clients

**Q19.1 [M]** Why should `HttpClient` normally be reused, and what happens if it is not?

**Q19.2 [M]** What is `IHttpClientFactory`, and how does it manage handlers?

**Q19.3 [S]** What is the handler lifetime, and why does it matter?

**Q19.4 [S]** How does connection pooling work in `HttpClient`, and how does DNS refresh relate?

**Q19.5 [S] (Scenario)** A long-lived connection continues using an obsolete endpoint after DNS changes.

- **Q19.5.1:** Which pool lifetime should be bounded?
- **Q19.5.2:** How would you fix it in a way that respects DNS updates without churning connections?

**Q19.6 [S] (Scenario)** `HttpClient` requests keep using an old service address after failover.

- **Q19.6.1:** Which handler or pooled-connection lifetime needs review?
- **Q19.6.2:** How would you fix it?

**Q19.7 [S]** How do you handle timeouts and cancellation, and what is the difference between them?

**Q19.8 [S]** What is streaming versus buffering in `HttpClient`, and when would you use each?

**Q19.9 [S]** How do you avoid socket exhaustion, and what patterns cause it?

**Q19.10 [S]** How do you handle retries safely, and what about idempotency?

**Q19.11 [S]** How do you propagate correlation headers across outgoing requests?

**Q19.12 [L]** What is your standard for HTTP client usage across a codebase?

---

## 20. Performance & Observability

**Q20.1 [M]** What contributes to end-to-end web latency — DNS, connection, TLS, server, and transfer?

**Q20.2 [S]** What is Time to First Byte, and why does it matter?

**Q20.3 [S]** What is Server Timing, and what does it expose?

**Q20.4 [S]** How does distributed tracing work across HTTP?

- **Q20.4.1:** What headers are used to propagate trace context?

**Q20.5 [S]** What is a network waterfall, and how would you read one?

**Q20.6 [S]** What is Navigation Timing, and what about Resource Timing?

**Q20.7 [S]** What are Core Web Vitals, and what does each measure?

**Q20.8 [S]** What is synthetic monitoring, and what is Real User Monitoring?

- **Q20.8.1:** When would you use each?

**Q20.9 [S] (Scenario)** A page has a fast backend response but poor Largest Contentful Paint.

- **Q20.9.1:** Which resource, rendering, and main-thread work would you inspect?
- **Q20.9.2:** What would you fix first?

**Q20.10 [S] (Scenario)** A global API has good average latency but poor P99 in one geography.

- **Q20.10.1:** Which DNS, edge, network, and origin timings would you compare?
- **Q20.10.2:** How would you fix it?

**Q20.11 [S]** How would you segment performance data by region and device to make it actionable?

**Q20.12 [L]** How would you set a latency budget for a web application?

**Q20.13 [A]** How do you measure and improve user-perceived performance as a system property?

---

## 21. Resilience & Failure Semantics

**Q21.1 [S]** What is a connect timeout, and how does it differ from a request timeout or a read timeout?

**Q21.2 [S]** What is a connection reset, and what causes it?

**Q21.3 [S]** What is a partial response, and how should the client handle it?

**Q21.4 [S]** What is an ambiguous write outcome, and how would you handle it in an API?

**Q21.5 [S]** What makes a failure retryable, and what makes it non-retryable?

**Q21.6 [S] (Scenario)** Retry policies exist in the browser, CDN, gateway, and service, and during an outage this produces a retry storm.

- **Q21.6.1:** Which layer should own each retry?
- **Q21.6.2:** How would you fix it without removing resilience entirely?

**Q21.7 [S] (Scenario)** A slow downstream consumes every outbound connection and causes unrelated requests to fail.

- **Q21.7.1:** Which timeout, bulkhead, and pool controls apply?
- **Q21.7.2:** How would you fix it?

**Q21.8 [S] (Scenario)** A rate-limited client retries immediately and worsens overload.

- **Q21.8.1:** Which status, headers, and backoff behaviors should coordinate between server and client?
- **Q21.8.2:** How would you fix it?

**Q21.9 [S] (Scenario)** DNS failover points traffic to a healthy region, but cached records delay recovery.

- **Q21.9.1:** How should failover expectations reflect TTL behavior?
- **Q21.9.2:** How would you improve failover time within the constraints of DNS?

**Q21.10 [S]** What is a layered timeout budget, and why does each layer need its own?

**Q21.11 [S]** How do you avoid zombie work when a client disconnects mid-request?

**Q21.12 [L]** How would you design a retry policy across a platform?

**Q21.13 [A] (Scenario)** How do you handle multi-region failover safely, including data consistency and client behavior during failover?

---

## 22. Proxy Trust & Request Security

**Q22.1 [S]** What is a trusted proxy boundary, and why does it matter?

**Q22.2 [S]** What is host-header injection, and how would you prevent it?

**Q22.3 [S]** What is request smuggling, and how would you detect and prevent it?

**Q22.4 [S] (Scenario)** Requests with conflicting length headers behave differently across proxy and origin.

- **Q22.4.1:** Which request-smuggling risk exists?
- **Q22.4.2:** How would you fix it consistently across the request pipeline?

**Q22.5 [S]** What is response splitting, and how does it relate to header injection?

**Q22.6 [S]** What is an open redirect, and how would you prevent it?

**Q22.7 [S]** What are header-size limits, and why do they matter for security and availability?

**Q22.8 [S]** What is canonicalization, and why does it matter for security?

**Q22.9 [S] (Scenario)** A client IP header can be spoofed by direct callers.

- **Q22.9.1:** Where should the trusted proxy overwrite it?
- **Q22.9.2:** How would you fix it while preserving legitimate forwarded IPs?

**Q22.10 [S] (Scenario)** Mutual TLS works at the load balancer, but the application cannot identify the client.

- **Q22.10.1:** How should verified identity be propagated safely to the origin?
- **Q22.10.2:** What would you change about the trust boundary?

**Q22.11 [L]** How would you define a trusted proxy policy for a platform?

---

## 23. CDN & Edge Architecture

**Q23.1 [S]** What is a point of presence, and how does it help?

**Q23.2 [S]** What is origin shielding?

**Q23.3 [S]** What is a cache hierarchy, and how does it affect latency and origin load?

**Q23.4 [S]** What are signed URLs or signed cookies, and when would you use them?

**Q23.5 [S]** What is dynamic-content acceleration?

**Q23.6 [S]** How does purge propagation work, and what are the delays involved?

**Q23.7 [S]** What happens when the origin is unavailable — would the CDN serve stale content?

**Q23.8 [S]** What is regional origin selection?

**Q23.9 [S]** What are surrogate keys, and how do they help with invalidation?

**Q23.10 [S] (Scenario)** A company uses one global CDN configuration for static, public API, and personalized content.

- **Q23.10.1:** How would cache policy be separated between these content types?
- **Q23.10.2:** What would you change?

**Q23.11 [S] (Scenario)** Edge services reduce latency but create provider dependence.

- **Q23.11.1:** Which capabilities and exit costs should guide the design?
- **Q23.11.2:** How would you mitigate lock-in?

**Q23.12 [L]** How would you design a global CDN strategy?

**Q23.13 [A]** How do you balance edge performance against operational complexity?

---

## 24. Advanced DNS & Global Routing

**Q24.1 [S]** What is anycast, and how does it work?

**Q24.2 [S]** What is global load balancing, and how does it differ from regional load balancing?

**Q24.3 [S]** What is traffic steering, and what policies can it use?

**Q24.4 [S] (Scenario)** DNS failover points traffic to a healthy region, but cached records delay recovery.

- **Q24.4.1:** How would you improve failover time?
- **Q24.4.2:** What are the trade-offs of the improvement?

**Q24.5 [S]** What is the difference between active-passive and active-active, and what consistency issues arise with each?

**Q24.6 [S] (Scenario)** Active-active regions accept writes, and clients can move between them.

- **Q24.6.1:** Which routing and consistency behaviors must be explicit?
- **Q24.6.2:** How would you handle conflicts?

**Q24.7 [S]** What is a health model, and how does it relate to DNS-based failover?

**Q24.8 [L]** How would you design a multi-region failover strategy?

**Q24.9 [A] (Scenario)** How do you handle data consistency in an active-active setup when clients move between regions?

---

## 25. Browser Loading & Rendering

**Q25.1 [S]** What is the critical rendering path, and what blocks it?

**Q25.2 [S]** What is the DOM, and what is the CSSOM?

**Q25.3 [S]** What is the render tree, and how do layout and paint follow from it?

**Q25.4 [S]** What is compositing, and how does it relate to GPU-accelerated rendering?

**Q25.5 [S]** What are parser-blocking scripts, and how would you avoid them?

**Q25.6 [S]** What is the difference between `async` and `defer` on a script tag?

- **Q25.6.1:** When would you use each?

**Q25.7 [S] (Scenario)** A script marked `async` executes before a dependency and breaks initialization.

- **Q25.7.1:** Would `defer`, modules, or bundling fit better?
- **Q25.7.2:** How would you fix it?

**Q25.8 [S]** What are resource hints — preload, prefetch, preconnect, and DNS prefetch?

**Q25.9 [S] (Scenario)** Adding many preloads makes the page slower.

- **Q25.9.1:** How can resource priority and bandwidth contention explain it?
- **Q25.9.2:** How would you fix it?

**Q25.10 [S] (Scenario)** A page has a fast backend response but poor Largest Contentful Paint.

- **Q25.10.1:** Which resource, rendering, and main-thread work would you inspect?
- **Q25.10.2:** What would you fix first?

**Q25.11 [L]** How would you set a performance budget for a web application?

---

## 26. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q26.1 [S] (Code)** What is wrong with this HTTP client usage, and how would you fix it?

```csharp
public async Task<string> GetAsync(string url) {
    using var client = new HttpClient();
    return await client.GetStringAsync(url);
}
```

- **Q26.1.1:** What are the two failure modes this causes?
- **Q26.1.2:** How would you restructure it using `IHttpClientFactory`?

**Q26.2 [S] (Code)** What is missing from this controller action, and how would you fix it?

```csharp
[HttpGet]
public async Task<IActionResult> Get() {
    var data = await _service.GetDataAsync(); // no RequestAborted
    return Ok(data);
}
```

- **Q26.2.1:** Why does this matter under load or when clients disconnect?

**Q26.3 [S] (Code)** What is wrong with this startup configuration?

```csharp
// Startup.cs
app.UseForwardedHeaders(); // no options configured
app.UseHttpsRedirection();
```

- **Q26.3.1:** What is the security risk of the default configuration?
- **Q26.3.2:** How would you configure it safely?

**Q26.4 [S] (Code)** What is wrong with this caching attribute, and how would you fix it?

```csharp
[HttpGet]
[ResponseCache(Duration = 3600, Location = ResponseCacheLocation.Any)]
public IActionResult GetUserProfile() {
    return Ok(_userService.GetCurrent());
}
```

- **Q26.4.1:** What is the risk of `ResponseCacheLocation.Any` on a per-user response?

**Q26.5 [S] (Code)** Why does this configuration produce an HTTPS redirect loop behind a proxy?

```csharp
app.UseHttpsRedirection();
// Behind a proxy that terminates TLS and forwards HTTP
```

- **Q26.5.1:** How would you fix it without disabling HTTPS enforcement?

**Q26.6 [S] (Code)** What is wrong with this cookie configuration, and how would you fix it?

```csharp
Response.Cookies.Append("session", token, new CookieOptions {
    HttpOnly = true,
    SameSite = SameSiteMode.Lax
    // no Secure
});
```

- **Q26.6.1:** What risk does the missing attribute introduce?

**Q26.7 [S] (Code)** What is missing from this CORS configuration, and how would you fix it?

```csharp
app.UseCors(policy => policy
    .WithOrigins("https://app.example.com")
    .AllowAnyMethod());
    // no AllowCredentials, no AllowHeaders
```

- **Q26.7.1:** What browser behavior would fail because of the missing configuration?

**Q26.8 [S] (Code)** What is missing from this WebSocket client, and what problem will it cause?

```csharp
// Client connects and listens; no ping/pong
var ws = new WebSocket("wss://api.example.com/live");
ws.onmessage = (e) => handle(e.data);
```

- **Q26.8.1:** How would you add heartbeats and reconnection?

**Q26.9 [S] (Code)** What is wrong with this retry implementation, and how would you fix it?

```csharp
public async Task<Order> CreateOrder(OrderRequest req) {
    for (int i = 0; i < 3; i++) {
        try { return await _http.PostAsJsonAsync("/orders", req); }
        catch { /* retry */ }
    }
}
```

- **Q26.9.1:** What idempotency mechanism is missing?
- **Q26.9.2:** How would you distinguish retryable from non-retryable failures?

**Q26.10 [S] (Code)** What is wrong with this response compression configuration?

```csharp
// Response compression middleware not registered
app.UseRouting();
app.UseEndpoints(...);
```

- **Q26.10.1:** What would you add, and where would you place it in the middleware pipeline?

---

## 27. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q27.1 [L] (Scenario)** You need to migrate a service from one DNS provider to another with zero downtime.

*Short alternative (optional):* "Walk me through how you'd run a DNS provider migration safely."

- **Q27.1.1:** What is your sequence?
- **Q27.1.2:** How do you handle TTLs across the cutover?
- **Q27.1.3:** How do you verify propagation across resolvers globally?
- **Q27.1.4:** What is your rollback plan if the new provider misbehaves?

**Q27.2 [L] (Scenario)** You need to rotate TLS certificates across a large fleet without downtime.

- **Q27.2.1:** What is your sequence?
- **Q27.2.2:** How do you handle overlapping trust between old and new CAs?
- **Q27.2.3:** How do you verify each instance picked up the new certificate?
- **Q27.2.4:** How would you automate the rotation?

**Q27.3 [S] (Scenario)** A CDN starts serving one user's personalized content to another user.

- **Q27.3.1:** How would you detect it?
- **Q27.3.2:** What is the root cause?
- **Q27.3.3:** How would you fix it, and how would you prevent recurrence?

**Q27.4 [S] (Scenario)** A brief downstream outage triggers a retry storm that makes everything worse.

- **Q27.4.1:** Where are retries happening across the stack?
- **Q27.4.2:** Which layer should own them?
- **Q27.4.3:** How would you fix it without losing resilience?

**Q27.5 [S] (Scenario)** P99 latency in one region is much worse than in every other region.

- **Q27.5.1:** How would you investigate?
- **Q27.5.2:** What would you measure across DNS, edge, network, and origin?
- **Q27.5.3:** What would you fix?

**Q27.6 [S] (Scenario)** A service cannot open new connections after running for a while.

- **Q27.6.1:** How would you diagnose it?
- **Q27.6.2:** What is the root cause?
- **Q27.6.3:** How would you fix it and prevent recurrence?

**Q27.7 [S] (Scenario)** A user logs out, but their session remains valid on another device.

- **Q27.7.1:** How would you design session revocation?
- **Q27.7.2:** What are the trade-offs between server-side and token-based revocation?

**Q27.8 [S] (Scenario)** A large file upload causes memory spikes and timeouts at the edge and origin.

- **Q27.8.1:** How would you fix it?
- **Q27.8.2:** What would you change in the upload pipeline?

**Q27.9 [S] (Scenario)** You need to support millions of WebSocket connections across regions.

- **Q27.9.1:** What is your architecture?
- **Q27.9.2:** How do you handle reconnection after a regional failover?
- **Q27.9.3:** How do you preserve message ordering across reconnections?

**Q27.10 [S] (Scenario)** A global API has good average latency but poor P99 in one geography.

- **Q27.10.1:** What would you investigate first?
- **Q27.10.2:** How would you improve it within reasonable cost?

**Q27.11 [S] (Scenario)** Different services on the platform return different error formats.

- **Q27.11.1:** How would you standardize error responses?
- **Q27.11.2:** How would you enforce the standard across teams?

**Q27.12 [S] (Scenario)** You cannot trace a request across services, and incident investigation is slow.

- **Q27.12.1:** What would you add?
- **Q27.12.2:** How would you propagate context across synchronous calls, async work, and fire-and-forget tasks?
- **Q27.12.3:** How would you visualize the result?

**Q27.13 [S] (Scenario)** A CDN serves stale content after an update.

- **Q27.13.1:** How would you diagnose it?
- **Q27.13.2:** How would you fix it and reduce future occurrences?

**Q27.14 [S] (Scenario)** Compression is leaking sensitive data through side channels on authenticated responses.

- **Q27.14.1:** What is the attack?
- **Q27.14.2:** How would you prevent it?

**Q27.15 [S] (Scenario)** An attacker manipulates the Host header to redirect users to an attacker-controlled domain.

- **Q27.15.1:** How would you detect it?
- **Q27.15.2:** How would you fix it, and how would you audit other endpoints for the same vulnerability?

**Q27.16 [L] (Scenario)** A security team wants mutual TLS for every browser-facing connection.

- **Q27.16.1:** Which trust and usability boundaries make this unsuitable for browsers?
- **Q27.16.2:** What would you propose instead?

**Q27.17 [L] (Scenario)** A legacy application assumes direct client connectivity but must move behind several proxies and a CDN.

- **Q27.17.1:** Which host, scheme, IP, and timeout assumptions need testing?
- **Q27.17.2:** How would you migrate it without breaking existing clients?

**Q27.18 [L] (Scenario)** A company uses one global CDN configuration for static, public API, and personalized content.

- **Q27.18.1:** How would cache policy be separated across these content types?
- **Q27.18.2:** What would you change about the current configuration?

**Q27.19 [L] (Scenario)** An API estate has inconsistent timeout, retry, and error semantics across teams.

- **Q27.19.1:** Which platform standards should be introduced?
- **Q27.19.2:** How would you enforce them without suppressing justified local choices?

**Q27.20 [L] (Scenario)** Active-active regions accept writes, and clients can move between them.

- **Q27.20.1:** Which routing and consistency behaviors must be explicit?
- **Q27.20.2:** How would you handle conflicts when the same logical entity is edited in both regions?

**Q27.21 [L] (Scenario)** Edge services reduce latency but create provider dependence.

- **Q27.21.1:** Which capabilities and exit costs should guide the design?
- **Q27.21.2:** How would you mitigate lock-in?

**Q27.22 [A] (Scenario)** You must choose between a load balancer, an API gateway, a CDN, and a WAF for a new global system.

- **Q27.22.1:** Which problem is each solving?
- **Q27.22.2:** How do they compose without duplicating behavior?
- **Q27.22.3:** How would you decide what belongs at the edge versus in the origin?

---

*End of question bank.*