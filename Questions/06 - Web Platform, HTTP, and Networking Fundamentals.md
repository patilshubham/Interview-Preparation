# Web Platform, HTTP & Networking — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. End-to-End Request Path

- **(J)** What happens from typing a URL in the browser to seeing the rendered page?
  - Where does DNS fit?
  - Where does TLS fit?
  - Where does the CDN fit?
- **(J)** What are the layers of the network stack?
  - What does each layer do?
- **(M)** What is encapsulation?
  - How does a packet travel through the stack?
- **(M)** What's the difference between end-to-end and hop-by-hop behavior?
  - Give an example of each.
- **(S)** A request is slow. Which hops would you measure first?
  - What tools would you use at each hop?
- **(S)** What are the common failure points in a request path?
  - Which are most common in production?
- **(L)** How would you map a request across all the services it touches in production?
  - What correlation mechanisms would you need?

---

## 2. IP, Ports & Sockets

- **(J)** What is an IP address?
  - What's the difference between IPv4 and IPv6?
- **(J)** What is a port?
  - What's the difference between a well-known port and an ephemeral port?
- **(M)** What is a socket?
  - What is a socket endpoint?
- **(M)** What is NAT?
  - Why does it exist?
  - What problems does it create?
- **(M)** What is a private IP address?
  - What about a loopback address?
- **(S)** What is ephemeral port exhaustion?
  - How would you detect it?
  - How would you prevent it?
- **(S)** A service creates a new HTTP client per request and eventually cannot open connections.
  - How would pooling and ephemeral ports explain it?
  - How would you fix it?
- **(S)** IPv4 clients work, but IPv6-capable clients fail.
  - Which DNS, routing, listener, and firewall paths differ?
  - How would you diagnose the difference?
- **(L)** How would you design a service that must handle both IPv4 and IPv6 at scale?
  - What are the operational challenges?

---

## 3. DNS

- **(J)** What is DNS?
  - What does it resolve?
- **(J)** What is a resolver?
  - What's the difference between a stub and a recursive resolver?
- **(M)** What are the steps of a DNS lookup?
  - Root, TLD, authoritative?
- **(M)** What is a DNS record?
  - Name the common types.
- **(M)** What is TTL?
  - What does it affect?
- **(S)** What's the difference between an A record and a CNAME?
  - What about AAAA?
  - What about an ALIAS or CNAME flattening?
- **(S)** What is split-horizon DNS?
  - When would you use it?
- **(S)** A DNS record was changed, but some users still reach the old endpoint.
  - How do TTLs and resolver caches explain it?
  - How would you reduce the impact of a future change?
- **(S)** A new deployment works by IP but fails by hostname.
  - Which DNS record, resolver, certificate, and virtual-host checks would you perform?
- **(S)** One region resolves a private service to its public address.
  - Which split-DNS and resolver path should be inspected?
  - How would you fix it?
- **(S)** What is negative caching?
  - What problems can it cause?
- **(S)** What are MX, TXT, SRV, CAA, NS, and PTR records for?
  - Give a use case for each.
- **(L)** How would you plan a DNS migration with zero downtime?
  - What would you do first?
- **(A)** How does DNS fit into a global failover strategy?
  - What are its limitations?

---

## 4. TCP & UDP

- **(J)** What is TCP?
  - What guarantees does it provide?
- **(J)** What is UDP?
  - What guarantees does it not provide?
- **(M)** How does the TCP three-way handshake work?
  - Why does it exist?
- **(M)** What is retransmission?
  - What triggers it?
- **(M)** What is flow control?
  - What is congestion control?
- **(S)** What is the difference between a TCP reset and an orderly close?
  - What causes each?
- **(S)** What is TCP keep-alive?
  - When would you use it?
- **(S)** What is a half-open connection?
  - Why is it dangerous?
- **(S)** What is head-of-line blocking?
  - How does it affect HTTP/1.1?
  - What about HTTP/2?
- **(S)** TCP connects successfully, but the request times out before receiving headers.
  - Which later layers remain suspect?
  - How would you diagnose each?
- **(S)** What is RTT?
  - How does it affect request latency?
- **(S)** What's the difference between a receive window and a send window?
- **(L)** When would you choose UDP over TCP for an application?
  - What would you need to implement on top?
- **(A)** How does QUIC change the transport model?
  - What problems does it solve?

---

## 5. TLS

- **(J)** What security properties does TLS provide?
  - Confidentiality? Integrity? Authentication?
- **(M)** What is a certificate?
  - What does it contain?
- **(M)** What is a certificate authority?
  - What is a certificate chain?
- **(M)** How is a server certificate validated?
  - Hostname validation?
  - Chain validation?
- **(S)** What is the TLS handshake?
  - What happens at each step?
- **(S)** What is SNI?
  - Why does it matter for virtual hosting?
- **(S)** What is ALPN?
  - How does it relate to HTTP/2 and HTTP/3?
- **(S)** What is TLS session resumption?
  - What are the trade-offs?
- **(S)** What is mutual TLS?
  - When would you use it?
- **(S)** What is TLS termination?
  - What about re-encryption?
  - What are the trade-offs?
- **(S)** A certificate is valid in a browser but rejected by a backend service.
  - Which trust chain, hostname, SNI, and clock issues would you inspect?
  - How would you fix it?
- **(S)** Certificate rotation causes intermittent failures only on some instances.
  - How would overlapping trust and rollout sequencing prevent it?
  - What would you test?
- **(S)** What is perfect forward secrecy?
  - Why does it matter?
- **(S)** What is certificate pinning?
  - What are the risks?
- **(S)** What is OCSP?
  - What are its limitations?
- **(L)** How would you rotate certificates without downtime?
  - What would you automate?
- **(A)** How do you design a mutual-TLS identity lifecycle for a large system?

---

## 6. URLs & HTTP Message Model

- **(J)** What are the parts of a URL?
  - Scheme, host, port, path, query, fragment?
- **(J)** What is an origin?
  - Why does it matter?
- **(M)** What is percent encoding?
  - When is it required?
- **(M)** What is the structure of an HTTP request?
  - Request line, headers, body?
- **(M)** What is the structure of an HTTP response?
  - Status line, headers, body?
- **(S)** What is the difference between a resource and a representation?
  - Why does it matter?
- **(S)** What is content negotiation?
  - How does it work?
- **(S)** What are pseudo-headers in HTTP/2?
  - How do they differ from HTTP/1.1?
- **(S)** What is the fragment for?
  - Does it go to the server?
- **(S)** A generated link contains an encoded `%2F` in the path.
  - What could go wrong?
  - How would you handle it?

---

## 7. HTTP Methods

- **(J)** What is the difference between GET and POST?
- **(M)** What does it mean for a method to be safe?
  - Idempotent?
- **(M)** Which methods are safe? Which are idempotent?
- **(M)** What is the difference between PUT and PATCH?
  - When would you use each?
- **(S)** What is the difference between POST and PUT for creating a resource?
  - When would you use each?
- **(S)** A PUT endpoint performs a partial update and behaves differently on repetition.
  - Which contract confusion exists?
  - How would you fix it?
- **(S)** A retry after timeout creates two orders.
  - Which method semantics and idempotency mechanism were missing?
  - How would you fix it?
- **(S)** What does HEAD do?
  - When would you use it?
- **(S)** What does OPTIONS do?
  - How does it relate to CORS?
- **(L)** How would you design an API's method semantics for consistency across a team?

---

## 8. Status Codes

- **(J)** What's the difference between 2xx, 3xx, 4xx, and 5xx?
- **(M)** What's the difference between 200, 201, 202, and 204?
  - When would you return each?
- **(M)** What's the difference between 301, 302, 303, 307, and 308?
  - Which preserve the method?
- **(M)** What's the difference between 400, 401, 403, and 404?
  - When would you use each?
- **(M)** What's the difference between 409, 412, 415, and 422?
- **(S)** What's the difference between 500, 502, 503, and 504?
  - Which indicates a proxy problem?
  - Which indicates an origin problem?
- **(S)** What is 429?
  - What header should accompany it?
- **(S)** When would you return 202 instead of 200?
  - What does the client do next?
- **(S)** When would you return 412?
  - How does it relate to conditional requests?
- **(S)** A proxy returns 502, 503, or 504.
  - How would you distinguish bad upstream response, unavailable upstream, and timeout?
- **(S)** What is the difference between 401 and 403?
  - When would each be correct?
- **(S)** What is the difference between 404 and 410?
  - When would you return 410?
- **(L)** How would you define a consistent error-response format across an API?

---

## 9. Headers

- **(J)** What is the `Host` header?
  - Why does it matter?
- **(M)** What is `Content-Type`?
  - What is `Accept`?
- **(M)** What is the `Authorization` header?
  - What are the common schemes?
- **(M)** What is `Location`?
  - When would you return it?
- **(S)** What is `Cache-Control`?
  - Name the common directives.
- **(S)** What is `ETag`?
  - How does it differ from `Last-Modified`?
- **(S)** What is `Vary`?
  - What problem does it solve?
- **(S)** What is `Content-Encoding`?
  - What's the difference from `Content-Type`?
- **(S)** What is `traceparent`?
  - How does distributed tracing propagation work?
- **(S)** What is `Retry-After`?
  - When would you use it?
- **(S)** What are rate-limit headers?
  - What do they tell the client?
- **(S)** What is `Forwarded`?
  - What's the difference from `X-Forwarded-For`?
- **(S)** What is the `Referrer-Policy` header?
- **(S)** What is the `Origin` header?
  - When does the browser send it?
- **(L)** What headers would you standardize across an API estate?

---

## 10. Content, Encoding & Compression

- **(J)** What is a media type?
  - Give examples.
- **(M)** What is character encoding?
  - What is UTF-8?
- **(M)** What is JSON?
  - What are its limitations?
- **(M)** What is form data?
  - How does it differ from JSON?
- **(S)** What is `Content-Length`?
  - What happens if it's wrong?
- **(S)** What is chunked transfer encoding?
  - When would you use it?
- **(S)** What is gzip? What about Brotli?
  - How does the client negotiate compression?
- **(S)** A response is compressed locally but not behind a reverse proxy.
  - Which negotiation or proxy behavior should be inspected?
- **(S)** Compression reduces bandwidth but raises CPU and creates risk for secret-bearing responses.
  - Where should it be disabled or tuned?
  - What's the security concern?
- **(S)** A large download consumes server memory because every layer buffers it.
  - Where should streaming be enabled?
  - What would you change?
- **(L)** How would you define compression standards across a platform?

---

## 11. Cookies

- **(J)** What is a cookie?
  - How does it differ from browser storage?
- **(M)** What are the Domain and Path attributes?
- **(M)** What is the Secure attribute?
- **(M)** What is the HttpOnly attribute?
- **(S)** What is the SameSite attribute?
  - What are the values?
  - What's the difference between `Lax`, `Strict`, and `None`?
- **(S)** What is a session cookie vs a persistent cookie?
- **(S)** Cookies work on localhost but disappear in production.
  - Which scheme, domain, SameSite, and proxy settings differ?
  - How would you fix it?
- **(S)** A cross-site login callback loses its cookie.
  - Which SameSite, Secure, domain, and redirect behavior matters?
  - How would you fix it?
- **(S)** Logout succeeds, but the Back button displays sensitive cached content.
  - Which browser cache directives are required?
  - How would you fix it?
- **(S)** What is a CSRF attack?
  - How do cookies and SameSite relate to it?
  - How does a CSRF token help?
- **(S)** What is session rotation?
  - When should it happen?
- **(S)** How would you revoke a session?
  - What are the challenges?
- **(L)** What's your cookie policy for a production web application?

---

## 12. Caching

- **(J)** What is caching?
  - Why is it important?
- **(M)** What is the difference between a browser cache and a shared cache?
- **(M)** What is freshness?
  - What is validation?
- **(S)** What is `Cache-Control`?
  - Name the directives and what each does.
- **(S)** What is `max-age`?
  - What is `s-maxage`?
  - What's the difference?
- **(S)** What's the difference between `no-cache` and `no-store`?
  - When would you use each?
- **(S)** What's the difference between `public` and `private`?
- **(S)** What is `must-revalidate`?
- **(S)** What is `stale-while-revalidate`?
- **(S)** What is an ETag?
  - What's the difference between a strong and weak ETag?
- **(S)** What is a conditional request?
  - How does it work?
  - What's the difference between `If-None-Match` and `If-Modified-Since`?
- **(S)** A CDN caches one user's personalized response and serves it to another.
  - Which cache-control and cache-key error caused it?
  - How would you fix it?
- **(S)** An API returns 304, but the client displays stale incompatible data.
  - Which validator or representation-version assumption is wrong?
  - How would you fix it?
- **(S)** Static assets remain stale after rollback and redeployment.
  - How would content-addressed filenames change release behavior?
- **(S)** Edge caching lowers origin load but serves stale authorization decisions.
  - Which data should never use shared caching?
  - How would you prevent it?
- **(S)** What is cache poisoning?
  - How would you prevent it?
- **(S)** What is a cache stampede?
  - How would you prevent it?
- **(S)** What is negative caching?
  - When would you use it?
- **(L)** How would you design a caching strategy for a global application?
- **(A)** How do you handle cache invalidation across a distributed system?

---

## 13. Browser Security

- **(J)** What is the same-origin policy?
  - Why does it exist?
- **(M)** What is CORS?
  - How does it work?
- **(M)** What is a preflight request?
  - What triggers it?
- **(S)** Why is CORS not authorization?
  - What does it actually protect against?
- **(S)** A browser sends a preflight that fails although the API accepts the actual method.
  - Which CORS response is incomplete?
  - How would you fix it?
- **(S)** What is XSS?
  - How does it differ from CSRF?
  - How would you prevent each?
- **(S)** What is Content Security Policy?
  - What problem does it solve?
  - What's a common misconfiguration?
- **(S)** What is Subresource Integrity?
  - When would you use it?
- **(S)** What is mixed content?
  - Why is it dangerous?
- **(S)** What is clickjacking?
  - How would you prevent it?
- **(S)** What is Trusted Types?
- **(S)** What is Cross-Origin Resource Policy?
  - What about Cross-Origin Opener Policy and Cross-Origin Embedder Policy?
- **(S)** What are Fetch Metadata headers?
  - How do they help?
- **(L)** What security headers would you standardize across a platform?
- **(A)** How do you enforce browser security policy across many teams?

---

## 14. Browser Storage & Offline

- **(M)** What are cookies, `localStorage`, `sessionStorage`, and IndexedDB?
  - When would you use each?
- **(S)** What is a Service Worker?
  - What can it do?
  - What are its limitations?
- **(S)** What is Cache Storage?
  - How does it differ from the HTTP cache?
- **(S)** A Service Worker serves incompatible cached API data after an application upgrade.
  - How should cache versioning and activation work?
  - How would you fix it?
- **(S)** Browser storage contains long-lived tokens stolen through XSS.
  - Would HttpOnly cookies and a Backend for Frontend reduce exposure?
  - What would you change?
- **(S)** What data should never be stored in browser-accessible storage?
  - Why?
- **(S)** What is offline consistency?
  - How would you handle conflicting changes?
- **(L)** What's your browser storage policy for a production application?

---

## 15. HTTP Versions

- **(J)** What is HTTP?
  - What is the request-response model?
- **(M)** What is HTTP/1.1?
  - What are persistent connections?
- **(M)** What is HTTP/2?
  - What is multiplexing?
  - What is header compression?
- **(S)** What is HTTP/3?
  - What is QUIC?
  - Why does HTTP/3 use it?
- **(S)** What is head-of-line blocking?
  - How does HTTP/1.1 suffer from it?
  - How does HTTP/2 address it at the application layer?
  - What about at the transport layer?
- **(S)** HTTP/2 multiplexes requests over one connection, yet packet loss increases all request latency.
  - Would more connections or HTTP/3 help?
  - What are the trade-offs?
- **(S)** How does version negotiation work?
  - What is ALPN's role?
- **(S)** What are the operational trade-offs of HTTP/2 vs HTTP/3?
- **(L)** When would you require HTTP/2 or HTTP/3 across a platform?

---

## 16. Intermediaries

- **(J)** What is a proxy?
  - What is the difference between a forward and a reverse proxy?
- **(M)** What is a load balancer?
  - How does it differ from a reverse proxy?
- **(M)** What is an API Gateway?
  - What does it do?
- **(M)** What is a CDN?
  - What does it cache?
- **(S)** What is a WAF?
  - What does it protect against?
- **(S)** What's the difference between a Layer 4 and Layer 7 load balancer?
  - When would you use each?
- **(S)** What are sticky sessions?
  - Why can they be problematic?
- **(S)** What is connection draining?
  - Why does it matter during deployment?
- **(S)** Clients intermittently receive connection resets during deployment.
  - How should load-balancer draining and application shutdown coordinate?
  - What would you fix?
- **(S)** What are forwarded headers?
  - Which ones are common?
  - What are the trust issues?
- **(S)** What is the difference between `X-Forwarded-For` and `Forwarded`?
- **(S)** A client IP header can be spoofed by direct callers.
  - Where should trusted proxies overwrite or sanitize it?
- **(S)** An application behind a proxy enters an HTTPS redirect loop.
  - Which scheme and forwarded-header trust configuration is wrong?
  - How would you fix it?
- **(S)** Generated links use an internal hostname.
  - Which Host and forwarded-host behavior should be corrected?
- **(S)** A WebSocket works locally but disconnects every minute in production.
  - Which proxy idle timeout and heartbeat settings would you inspect?
- **(S)** A streaming endpoint works in Kestrel but arrives as one buffered response through the gateway.
  - Which intermediary setting is responsible?
- **(L)** How would you design an edge architecture for a global application?
- **(A)** How do you choose between a load balancer, API gateway, CDN, and WAF?

---

## 17. Real-Time Communication

- **(M)** What is polling?
  - What are its limitations?
- **(M)** What is long polling?
  - How does it differ from polling?
- **(S)** What is Server-Sent Events?
  - When would you use it?
- **(S)** What is a WebSocket?
  - How does it differ from HTTP?
- **(S)** What is HTTP streaming?
  - How does it work?
- **(S)** A team wants WebSockets for every live update.
  - Which scale, ordering, fallback, and operational requirements would justify them?
  - What would you use instead?
- **(S)** How do heartbeats work for real-time connections?
  - Why are they needed?
- **(S)** How does reconnection work?
  - What about resume tokens?
- **(S)** What is message ordering?
  - How would you handle duplicates?
- **(S)** Millions of WebSocket connections must survive regional traffic shifts.
  - Which connection-state and reconnection strategy is needed?
- **(L)** How would you choose between SSE, WebSockets, and gRPC for a real-time feature?

---

## 18. ASP.NET Core Networking

- **(M)** What is Kestrel?
  - Why is it commonly placed behind a reverse proxy?
- **(S)** How should ASP.NET Core trust forwarded headers?
  - What is the Forwarded Headers Middleware?
  - What's the security risk of trusting all proxies?
- **(S)** Kestrel records the proxy address instead of the client address.
  - How should Forwarded Headers Middleware be configured safely?
- **(S)** How does HTTPS redirection work?
  - What is HSTS?
  - When would you enable it?
- **(S)** How do you limit request body size?
  - Why does it matter?
- **(S)** How does response compression work?
  - When would you enable it?
- **(S)** What is output caching?
  - How does it differ from response caching?
- **(S)** A controller ignores `RequestAborted`, so expensive work continues after clients disconnect.
  - How should cancellation propagate?
  - How would you fix it?
- **(S)** Large uploads exhaust application memory.
  - Which request limits and streaming APIs should replace buffering?
- **(S)** Outbound requests hang longer than the endpoint's total latency budget.
  - How should timeout layers be composed?
  - What would you change?
- **(L)** What's your standard configuration for Kestrel behind a reverse proxy?

---

## 19. .NET HTTP Clients

- **(M)** Why should `HttpClient` normally be reused?
  - What happens if you don't?
- **(M)** What is `IHttpClientFactory`?
  - How does it manage handlers?
- **(S)** What is the handler lifetime?
  - Why does it matter?
- **(S)** How does connection pooling work in `HttpClient`?
  - How does DNS refresh relate?
- **(S)** A long-lived connection continues using an obsolete endpoint after DNS changes.
  - Which pool lifetime should be bounded?
  - How would you fix it?
- **(S)** `HttpClient` requests keep using an old service address after failover.
  - Which handler or pooled-connection lifetime needs review?
- **(S)** How do you handle timeouts and cancellation?
  - What's the difference between them?
- **(S)** What is streaming vs buffering in `HttpClient`?
  - When would you use each?
- **(S)** How do you avoid socket exhaustion?
  - What patterns cause it?
- **(S)** How do you handle retries safely?
  - What about idempotency?
- **(S)** How do you propagate correlation headers?
- **(L)** What's your standard for HTTP client usage across a codebase?

---

## 20. Performance & Observability

- **(M)** What contributes to end-to-end web latency?
  - DNS, connection, TLS, server, transfer?
- **(S)** What is Time to First Byte?
  - Why does it matter?
- **(S)** What is Server Timing?
- **(S)** How does distributed tracing work across HTTP?
  - What headers are used?
- **(S)** What is a network waterfall?
  - How would you read one?
- **(S)** What is Navigation Timing?
  - What about Resource Timing?
- **(S)** What are Core Web Vitals?
  - What does each measure?
- **(S)** What is synthetic monitoring?
  - What is Real User Monitoring?
  - When would you use each?
- **(S)** A page has a fast backend response but poor Largest Contentful Paint.
  - Which resource, rendering, and main-thread work would you inspect?
- **(S)** A global API has good average latency but poor P99 in one geography.
  - Which DNS, edge, network, and origin timings would you compare?
- **(S)** How would you segment performance data by region and device?
- **(L)** How would you set a latency budget for a web application?
- **(A)** How do you measure and improve user-perceived performance?

---

## 21. Resilience & Failure Semantics

- **(S)** What is a connect timeout?
  - What about a request timeout and a read timeout?
- **(S)** What is a connection reset?
  - What causes it?
- **(S)** What is a partial response?
  - How should the client handle it?
- **(S)** What is an ambiguous write outcome?
  - How would you handle it?
- **(S)** What makes a failure retryable?
  - What makes it non-retryable?
- **(S)** Retry policies exist in the browser, CDN, gateway, and service, producing a retry storm.
  - Which layer should own each retry?
  - How would you fix it?
- **(S)** A slow downstream consumes every outbound connection and causes unrelated requests to fail.
  - Which timeout, bulkhead, and pool controls apply?
  - How would you fix it?
- **(S)** A rate-limited client retries immediately and worsens overload.
  - Which status, headers, and backoff behavior should coordinate?
- **(S)** DNS failover points traffic to a healthy region, but cached records delay recovery.
  - How should failover expectations reflect TTL behavior?
- **(S)** What is a layered timeout budget?
  - Why does each layer need its own?
- **(S)** How do you avoid zombie work when a client disconnects?
- **(L)** How would you design a retry policy across a platform?
- **(A)** How do you handle multi-region failover safely?

---

## 22. Proxy Trust & Security

- **(S)** What is a trusted proxy boundary?
  - Why does it matter?
- **(S)** What is host-header injection?
  - How would you prevent it?
- **(S)** What is request smuggling?
  - How would you detect and prevent it?
- **(S)** Requests with conflicting length headers behave differently across proxy and origin.
  - Which request-smuggling risk exists?
  - How would you fix it?
- **(S)** What is response splitting?
- **(S)** What is an open redirect?
  - How would you prevent it?
- **(S)** What are header-size limits?
  - Why do they matter?
- **(S)** What is canonicalization?
  - Why does it matter for security?
- **(S)** A client IP header can be spoofed.
  - Where should the trusted proxy overwrite it?
- **(S)** Mutual TLS works at the load balancer, but the application cannot identify the client.
  - How should verified identity be propagated safely?
- **(L)** How would you define a trusted proxy policy for a platform?

---

## 23. CDN & Edge

- **(S)** What is a point of presence?
  - How does it help?
- **(S)** What is origin shielding?
- **(S)** What is a cache hierarchy?
- **(S)** What are signed URLs or cookies?
  - When would you use them?
- **(S)** What is dynamic-content acceleration?
- **(S)** How does purge propagation work?
  - What are the delays?
- **(S)** What happens when the origin is unavailable?
  - Would the CDN serve stale content?
- **(S)** What is regional origin selection?
- **(S)** What are surrogate keys?
  - How do they help with invalidation?
- **(S)** A company uses one global CDN configuration for static, public API, and personalized content.
  - How would cache policy be separated?
- **(S)** Edge services reduce latency but create provider dependence.
  - Which capabilities and exit costs should guide the design?
- **(L)** How would you design a global CDN strategy?
- **(A)** How do you balance edge performance against operational complexity?

---

## 24. Advanced DNS & Global Routing

- **(S)** What is anycast?
  - How does it work?
- **(S)** What is global load balancing?
  - How does it differ from regional?
- **(S)** What is traffic steering?
  - What policies can it use?
- **(S)** DNS failover points traffic to a healthy region, but cached records delay recovery.
  - How would you improve failover time?
  - What are the trade-offs?
- **(S)** What is the difference between active-passive and active-active?
  - What consistency issues arise?
- **(S)** Active-active regions accept writes but clients can move between them.
  - Which routing and consistency behavior must be explicit?
- **(S)** What is a health model?
  - How does it relate to DNS?
- **(L)** How would you design a multi-region failover strategy?
- **(A)** How do you handle data consistency in an active-active setup?

---

## 25. Browser Loading & Rendering

- **(S)** What is the critical rendering path?
  - What blocks it?
- **(S)** What is the DOM?
  - What is the CSSOM?
- **(S)** What is the render tree?
  - What is layout?
  - What is paint?
- **(S)** What is compositing?
- **(S)** What are parser-blocking scripts?
  - How would you avoid them?
- **(S)** What is the difference between `async` and `defer`?
  - When would you use each?
- **(S)** A script marked `async` executes before a dependency and breaks initialization.
  - Would `defer`, modules, or bundling fit better?
  - How would you fix it?
- **(S)** What are resource hints?
  - Preload? Prefetch? Preconnect? DNS prefetch?
- **(S)** Adding many preloads makes the page slower.
  - How can resource priority and bandwidth contention explain it?
- **(S)** A page has a fast backend response but poor Largest Contentful Paint.
  - Which resource, rendering, and main-thread work would you inspect?
- **(L)** How would you set a performance budget for a web application?

---

## 26. Scenario-Based Questions — DNS & Connection

**S1. Works by IP, Fails by Hostname**
A new deployment works by IP but fails by hostname.
- Which DNS record, resolver, certificate, and virtual-host checks would you perform?
- How would you isolate the problem?

**S2. DNS Change Doesn't Take Effect**
A DNS record was changed, but some users still reach the old endpoint.
- How do TTLs and resolver caches explain it?
- How would you reduce the impact of a future change?

**S3. Split-DNS Leak**
One region resolves a private service to its public address.
- Which split-DNS and resolver path should be inspected?
- How would you fix it?

**S4. Connection Resets During Deployment**
Clients intermittently receive connection resets during deployment.
- How should load-balancer draining and application shutdown coordinate?
- What would you fix?

**S5. Socket Exhaustion**
A service creates a new HTTP client per request and eventually cannot open connections.
- How would pooling and ephemeral ports explain it?
- How would you fix it?

**S6. Stale Endpoint After DNS Change**
A long-lived connection continues using an obsolete endpoint after DNS changes.
- Which pool lifetime should be bounded?
- How would you fix it?

**S7. IPv6 Fails**
IPv4 clients work, but IPv6-capable clients fail.
- Which DNS, routing, listener, and firewall paths differ?
- How would you diagnose the difference?

**S8. TCP Connects, Request Times Out**
TCP connects successfully, but the request times out before receiving headers.
- Which later layers remain suspect?
- How would you diagnose each?

---

## 27. Scenario-Based Questions — TLS & Proxy

**S9. Certificate Valid in Browser, Rejected by Backend**
A certificate is valid in a browser but rejected by a backend service.
- Which trust chain, hostname, SNI, and clock issues would you inspect?
- How would you fix it?

**S10. Intermittent Certificate Rotation Failures**
Certificate rotation causes intermittent failures only on some instances.
- How would overlapping trust and rollout sequencing prevent it?
- What would you test?

**S11. HTTPS Redirect Loop**
An application behind a proxy enters an HTTPS redirect loop.
- Which scheme and forwarded-header trust configuration is wrong?
- How would you fix it?

**S12. Internal Hostname in Links**
Generated links use an internal hostname.
- Which Host and forwarded-host behavior should be corrected?
- How would you fix it?

**S13. Spoofable Client IP**
A client IP header can be spoofed by direct callers.
- Where should trusted proxies overwrite or sanitize it?
- How would you fix it?

**S14. Mutual TLS Identity Lost**
Mutual TLS works at the load balancer, but the application cannot identify the client.
- How should verified identity be propagated safely?
- What would you change?

**S15. Request Smuggling Risk**
Requests with conflicting length headers behave differently across proxy and origin.
- Which request-smuggling risk exists?
- How would you fix it?

**S16. 502 vs 503 vs 504**
A proxy returns 502, 503, or 504.
- How would you distinguish bad upstream response, unavailable upstream, and timeout?
- What would you check at each?

---

## 28. Scenario-Based Questions — HTTP Semantics & Caching

**S17. Duplicate Orders on Retry**
A retry after timeout creates two orders.
- Which method semantics and idempotency mechanism were missing?
- How would you fix it?

**S18. PUT Behaves Differently on Repetition**
A PUT endpoint performs a partial update and behaves differently on repetition.
- Which contract confusion exists?
- How would you fix it?

**S19. CDN Leaks Personalized Data**
A CDN caches one user's personalized response and serves it to another.
- Which cache-control and cache-key error caused it?
- How would you fix it?

**S20. 304 Returns Stale Incompatible Data**
An API returns 304, but the client displays stale incompatible data.
- Which validator or representation-version assumption is wrong?
- How would you fix it?

**S21. Preflight Fails**
A browser sends a preflight that fails although the API accepts the actual method.
- Which CORS response is incomplete?
- How would you fix it?

**S22. Back Button Shows Sensitive Data**
Logout succeeds, but the Back button displays sensitive cached content.
- Which browser cache directives are required?
- How would you fix it?

**S23. Static Assets Stale After Rollback**
Static assets remain stale after rollback and redeployment.
- How would content-addressed filenames change release behavior?
- What would you change?

**S24. Rate-Limited Client Retries Immediately**
A rate-limited client retries immediately and worsens overload.
- Which status, headers, and backoff behavior should coordinate?
- How would you fix it?

---

## 29. Scenario-Based Questions — Browser & Frontend

**S25. Slow LCP**
A page has a fast backend response but poor Largest Contentful Paint.
- Which resource, rendering, and main-thread work would you inspect?
- What would you fix?

**S26. Async Script Breaks Dependency**
A script marked `async` executes before a dependency and breaks initialization.
- Would `defer`, modules, or bundling fit better?
- How would you fix it?

**S27. Preloads Make It Slower**
Adding many preloads makes the page slower.
- How can resource priority and bandwidth contention explain it?
- How would you fix it?

**S28. Service Worker Serves Incompatible Data**
A service worker serves incompatible cached API data after an application upgrade.
- How should cache versioning and activation work?
- How would you fix it?

**S29. Cross-Site Login Loses Cookie**
A cross-site login callback loses its cookie.
- Which SameSite, Secure, domain, and redirect behavior matters?
- How would you fix it?

**S30. Token Stolen Through XSS**
Browser storage contains long-lived tokens stolen through XSS.
- Would HttpOnly cookies and a Backend for Frontend reduce exposure?
- What would you change?

**S31. WebSocket Disconnects Every Minute**
A WebSocket works locally but disconnects every minute in production.
- Which proxy idle timeout and heartbeat settings would you inspect?
- How would you fix it?

**S32. Large Download Consumes Memory**
A large download consumes server memory because every layer buffers it.
- Where should streaming be enabled?
- What would you change?

---

## 30. Scenario-Based Questions — Resilience & Scale

**S33. Retry Storm**
Retry policies exist in the browser, CDN, gateway, and service, producing a retry storm.
- Which layer should own each retry?
- How would you fix it?

**S34. Slow Downstream Consumes Connections**
A slow downstream consumes every outbound connection and causes unrelated requests to fail.
- Which timeout, bulkhead, and pool controls apply?
- How would you fix it?

**S35. Millions of WebSocket Connections**
Millions of WebSocket connections must survive regional traffic shifts.
- Which connection-state and reconnection strategy is needed?
- What would you change?

**S36. DNS Failover Delayed**
DNS failover points traffic to a healthy region, but cached records delay recovery.
- How should failover expectations reflect TTL behavior?
- How would you improve it?

**S37. Stale Authorization from Edge Cache**
Edge caching lowers origin load but serves stale authorization decisions.
- Which data should never use shared caching?
- How would you prevent it?

**S38. HTTP/2 Packet Loss**
HTTP/2 multiplexes requests over one connection, yet packet loss increases all request latency.
- Would more connections or HTTP/3 help?
- What are the trade-offs?

**S39. Compression Costs and Security**
Compression reduces bandwidth but raises CPU and creates risk for secret-bearing responses.
- Where should it be disabled or tuned?
- What's the security concern?

**S40. P99 Latency in One Region**
A global API has good average latency but poor P99 in one geography.
- Which DNS, edge, network, and origin timings would you compare?
- How would you fix it?

---

## 31. Scenario-Based Questions — ASP.NET Core & .NET

**S41. Kestrel Records Proxy Address**
Kestrel records the proxy address instead of the client address.
- How should Forwarded Headers Middleware be configured safely?
- What's the security risk?

**S42. HttpClient Uses Old Address After Failover**
`HttpClient` requests keep using an old service address after failover.
- Which handler or pooled-connection lifetime needs review?
- How would you fix it?

**S43. Cancellation Ignored**
A controller ignores `RequestAborted`, so expensive work continues after clients disconnect.
- How should cancellation propagate?
- How would you fix it?

**S44. Large Uploads Exhaust Memory**
Large uploads exhaust application memory.
- Which request limits and streaming APIs should replace buffering?
- What would you change?

**S45. Compression Missing Behind Proxy**
An API returns compressed responses locally but not behind a reverse proxy.
- Which negotiation or proxy behavior should be inspected?
- How would you fix it?

**S46. Cookies Disappear in Production**
Cookies work on localhost but disappear in production.
- Which scheme, domain, SameSite, and proxy settings differ?
- How would you fix it?

**S47. Streaming Buffered by Gateway**
A streaming endpoint works in Kestrel but arrives as one buffered response through the gateway.
- Which intermediary setting is responsible?
- How would you fix it?

**S48. Outbound Requests Hang**
Outbound requests hang longer than the endpoint's total latency budget.
- How should timeout layers be composed?
- What would you change?

---

## 32. Scenario-Based Questions — Senior & Architect

**S49. WebSockets for Everything**
A team wants WebSockets for every live update.
- Which scale, ordering, fallback, and operational requirements would justify them?
- What would you use instead?

**S50. One CDN for All Content**
A company uses one global CDN configuration for static, public API, and personalized content.
- How would cache policy be separated?
- What would you change?

**S51. Inconsistent API Standards**
An API estate has inconsistent timeout, retry, and error semantics.
- Which platform standards should be introduced?
- How would you enforce them?

**S52. Active-Active Regions**
Active-active regions accept writes but clients can move between them.
- Which routing and consistency behavior must be explicit?
- How would you handle conflicts?

**S53. Mutual TLS for Browsers**
A security team wants mutual TLS for every browser-facing connection.
- Which trust and usability boundaries make that unsuitable?
- What would you propose instead?

**S54. Legacy Behind Proxies**
A legacy application assumes direct client connectivity but must move behind several proxies.
- Which host, scheme, IP, and timeout assumptions need testing?
- How would you migrate it?

**S55. Edge Provider Dependence**
Edge services reduce latency but create provider dependence.
- Which capabilities and exit costs should guide the design?
- How would you mitigate it?

---

## 33. Code Reading & Debugging

Read each snippet. What's wrong, and how would you fix it?

**(S)** HTTP client per request
```csharp
public async Task<string> GetAsync(string url) {
    using var client = new HttpClient();
    return await client.GetStringAsync(url);
}
```

**(S)** Missing cancellation
```csharp
[HttpGet]
public async Task<IActionResult> Get() {
    var data = await _service.GetDataAsync(); // no RequestAborted
    return Ok(data);
}
```

**(S)** Missing forwarded headers
```csharp
// Startup.cs
app.UseForwardedHeaders(); // no options configured
app.UseHttpsRedirection();
```

**(S)** Incorrect caching
```csharp
[HttpGet]
[ResponseCache(Duration = 3600, Location = ResponseCacheLocation.Any)]
public IActionResult GetUserProfile() {
    return Ok(_userService.GetCurrent());
}
```

**(S)** Redirect loop
```csharp
app.UseHttpsRedirection();
// Behind a proxy that terminates TLS and forwards HTTP
```

**(S)** Cookie missing Secure
```csharp
Response.Cookies.Append("session", token, new CookieOptions {
    HttpOnly = true,
    SameSite = SameSiteMode.Lax
    // no Secure
});
```

**(S)** CORS incomplete
```csharp
app.UseCors(policy => policy
    .WithOrigins("https://app.example.com")
    .AllowAnyMethod());
    // no AllowCredentials, no AllowHeaders
```

**(S)** Missing compression negotiation
```csharp
// Response compression middleware not registered
app.UseRouting();
app.UseEndpoints(...);
```

**(S)** WebSocket without heartbeat
```csharp
// Client connects and listens; no ping/pong
var ws = new WebSocket("wss://api.example.com/live");
ws.onmessage = (e) => handle(e.data);
```

**(S)** Retry without idempotency
```csharp
public async Task<Order> CreateOrder(OrderRequest req) {
    for (int i = 0; i < 3; i++) {
        try { return await _http.PostAsJsonAsync("/orders", req); }
        catch { /* retry */ }
    }
}
```

---

## 34. Real-World Scenario Scripts

**S56. The DNS Migration**
You need to migrate a service from one DNS provider to another with zero downtime.
- What's your sequence?
- How do you handle TTL?
- How do you verify propagation?
- What's your rollback plan?

**S57. The Certificate Rotation**
You need to rotate TLS certificates across a large fleet without downtime.
- What's your sequence?
- How do you handle overlapping trust?
- How do you verify?

**S58. The CDN Cache Poisoning**
A CDN starts serving one user's content to another.
- How would you detect it?
- What's the root cause?
- How would you fix it?
- How would you prevent it?

**S59. The Retry Storm**
A brief outage causes a retry storm that makes everything worse.
- Where are retries happening?
- Which layer should own them?
- How would you fix it?

**S60. The Slow P99**
P99 latency is much worse than average in one region.
- How would you investigate?
- What would you measure?
- What would you fix?

**S61. The Socket Exhaustion**
A service can't open new connections after running for a while.
- How would you diagnose?
- What's the root cause?
- How would you fix it?

**S62. The Stale Session**
A user logs out, but the session remains valid on another device.
- How would you design session revocation?
- What are the trade-offs?

**S63. The Large Upload**
A large file upload causes memory spikes and timeouts.
- How would you fix it?
- What would you change in the pipeline?

**S64. The WebSocket Scale Problem**
You need to support millions of WebSocket connections.
- What's your architecture?
- How do you handle reconnection?
- How do you handle regional failover?

**S65. The Global API Latency**
A global API has good average latency but poor P99 in one region.
- What would you investigate?
- How would you improve it?

**S66. The Inconsistent Error Format**
Different services return different error formats.
- How would you standardize?
- How would you enforce it?

**S67. The Missing Correlation**
You can't trace a request across services.
- What would you add?
- How would you propagate it?
- How would you visualize it?

**S68. The Stale CDN Cache**
A CDN serves stale content after an update.
- How would you diagnose?
- How would you fix it?
- How would you prevent it?

**S69. The Compression Security Issue**
Compression leaks sensitive data through side channels.
- What's the attack?
- How would you prevent it?

**S70. The Host Header Injection**
An attacker manipulates the Host header to redirect users.
- How would you detect it?
- How would you fix it?

---
