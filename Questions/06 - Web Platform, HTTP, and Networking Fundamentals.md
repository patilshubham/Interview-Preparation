# Web Platform, HTTP & Networking — Interview Preparation Guide

## Purpose

This guide prepares engineers to explain how web requests move through browsers, networks, transport protocols, HTTP intermediaries, and application services; implement robust client/server behavior; diagnose production failures; and make security, performance, and architecture decisions. It combines foundational questions, practical implementation, code review, and senior- through architect-level scenarios.

## How to use this guide

Study a chapter in sequence. First answer each bold question aloud without reading the answer, then compare your response with the explanation. Use follow-ups to practice moving from definition to mechanism, edge cases, verification, and trade-offs. For scenarios, state what is known, list plausible hypotheses, identify measurements that distinguish them, and recommend a change only after the evidence supports it.

## Organization and mock-interview mode

The five parts move from request fundamentals through HTTP/browser behavior and into server operations, global delivery, and applied practice. Each numbered chapter has one main technical theme; scenario prompts in Chapter 27 connect several themes without replacing the concept explanations earlier in the book. For cold practice, hide the question title and difficulty marker and ask a partner to read only the bold prompt. Explain assumptions before choosing a solution, then use follow-ups to probe limitations and verification.

### Difficulty markers

- **[J] Junior:** vocabulary, core mental models, and straightforward behavior.
- **[M] Mid-level:** correct implementation, common edge cases, and ordinary trade-offs.
- **[S] Senior:** invariants, failure modes, debugging, security, performance, and production behavior.
- **[L] Lead:** platform standards, rollout, maintainability, team alignment, and measurable outcomes.
- **[A] Architect:** system constraints, competing goals, global behavior, and long-term design choices.

These markers describe expected reasoning depth, not years of experience.

### Entry formats

Conceptual questions include a direct answer and selected follow-ups. Scenario questions include investigation, likely causes, mitigations, and verification. Code-review questions identify concrete defects under stated assumptions and show a safer pattern. HTTP and browser behavior can vary by protocol version, browser policy, proxy configuration, and framework release; version-dependent claims are qualified and sources are linked in the final appendix.

## Table of Contents

### Part I — Request Foundations
1. [End-to-End Request Path & Network Stack](#1-end-to-end-request-path--network-stack)
2. [IP, Ports, Sockets & NAT](#2-ip-ports-sockets--nat)
3. [DNS](#3-dns)
4. [TCP & UDP](#4-tcp--udp)
5. [TLS & Certificates](#5-tls--certificates)

### Part II — HTTP Semantics and Data Transfer
6. [URLs & HTTP Message Model](#6-urls--http-message-model)
7. [HTTP Methods & Semantics](#7-http-methods--semantics)
8. [Status Codes](#8-status-codes)
9. [HTTP Headers](#9-http-headers)
10. [Content, Encoding & Compression](#10-content-encoding--compression)
11. [Cookies & Session Security](#11-cookies--session-security)
12. [Caching: HTTP & CDN](#12-caching-http--cdn)

### Part III — Browser Platform and Protocol Evolution
13. [Browser Security](#13-browser-security)
14. [Browser Storage & Service Workers](#14-browser-storage--service-workers)
15. [HTTP Versions: 1.1, 2 & 3](#15-http-versions-11-2--3)
16. [Intermediaries: Proxies, Load Balancers, Gateways & CDNs](#16-intermediaries-proxies-load-balancers-gateways--cdns)
17. [Real-Time Communication](#17-real-time-communication)

### Part IV — Server Engineering and Operations
18. [ASP.NET Core Networking](#18-aspnet-core-networking)
19. [.NET HTTP Clients](#19-net-http-clients)
20. [Performance & Observability](#20-performance--observability)
21. [Resilience & Failure Semantics](#21-resilience--failure-semantics)
22. [Proxy Trust & Request Security](#22-proxy-trust--request-security)

### Part V — Global Delivery, Rendering, and Practice
23. [CDN & Edge Architecture](#23-cdn--edge-architecture)
24. [Advanced DNS & Global Routing](#24-advanced-dns--global-routing)
25. [Browser Loading & Rendering](#25-browser-loading--rendering)
26. [Code Reading & Debugging](#26-code-reading--debugging)
27. [Scenario-Based Interviews](#27-scenario-based-interviews)


---

## Part I — Request Foundations

### 1. End-to-End Request Path & Network Stack

**Q1.1 [J] — From URL to rendered page**

**What happens, end to end, from typing a URL into a browser to seeing the rendered page?**

**Answer**

The browser parses the URL, applies browser policies, and may consult memory, disk, or service-worker caches. If network access is needed, it resolves the hostname (unless a usable DNS result is cached), chooses an address and route, establishes transport connectivity, negotiates TLS for HTTPS, then sends an HTTP request. The request may pass through a CDN, WAF, load balancer, reverse proxy, and application server. The response travels back through the path. The browser parses HTML, discovers and fetches subresources, builds the DOM and CSSOM, runs scripts, calculates layout, paints, and composites pixels. This sequence overlaps: discovery and downloading do not wait for every earlier step to finish.

- **Where does DNS resolution fit?** After the browser determines that it needs a network connection and before connecting to the selected destination IP. Browser, OS, and recursive-resolver caches may avoid a fresh lookup.
- **Where does TLS fit?** For HTTPS, after transport connectivity has been established for TCP-based HTTP/1.1 or HTTP/2. For HTTP/3, QUIC integrates transport establishment with TLS 1.3 handshake mechanisms. Certificate validation and ALPN negotiation occur during the secure setup.
- **Where does a CDN fit?** The hostname may resolve to an edge address. The edge can answer from cache, apply security rules, or forward to an origin. A cache hit may avoid an origin round trip; a miss adds edge-to-origin work.

**Q1.2 [J] — Network stack layers**

**What are the layers of the network stack, and what does each do?**

**Answer**

A useful conceptual model is the Internet stack: application (HTTP, DNS, TLS as commonly deployed), transport (TCP or UDP/QUIC), Internet (IP addressing and routing), and link (Ethernet, Wi-Fi, cellular access). The OSI seven-layer model further separates session and presentation functions, but actual implementations do not map perfectly to seven independent modules. Each layer offers services to the layer above and uses the layer below. Troubleshooting should follow evidence, not assume a failure must occur at one layer just because another layer is familiar.

**Q1.3 [M] — Encapsulation**

**What is encapsulation, and how does a packet travel through the stack?**

**Answer**

Each layer wraps payload data with its own metadata. HTTP bytes are carried by a transport segment or datagram; that is carried in an IP packet; the IP packet is carried in a link-layer frame. Routers generally inspect and replace link-layer framing at each hop while forwarding the IP packet; NAT devices may also rewrite addresses or ports. At the destination, the process is reversed. Tunnels add another outer header, so packet size and path MTU can become important.

**Q1.4 [M] — End-to-end versus hop-by-hop behavior**

**What is the difference between end-to-end and hop-by-hop behavior?**

**Answer**

End-to-end behavior is implemented or guaranteed between the communicating endpoints, such as TLS authentication of the endpoint named by a client or application-level idempotency. Hop-by-hop behavior applies on one transport or intermediary leg, such as a proxy's connection pool or an HTTP/1.1 `Connection` option. A reverse proxy usually creates two connections: client-to-proxy and proxy-to-origin. TCP reliability on the first connection does not guarantee that the origin completed the application operation.

- **Give one example of each.** TCP retransmission protects bytes on a single TCP connection; an idempotency key can protect a logical operation across a retry that uses a new connection or passes through several proxies.

**Q1.5 [S] (Scenario) — Find the slow hop**

**A request is slow and you must determine which hop is responsible. Which measurements and tools should you use first?**

**Answer**

Start with a reproducible request, an explicit time window, and end-to-end latency percentiles—not averages alone. Compare client timing phases (DNS, connect, TLS, request-to-first-byte, download), edge and gateway timings, distributed traces, application spans, and downstream dependency timings. Use browser DevTools or Resource Timing for browser requests; `curl -w` for phase timings; `dig`/`nslookup` for DNS; `openssl s_client` for TLS; `ss`, `netstat`, packet capture, and OS telemetry for connection symptoms; and logs/metrics/traces at proxies and services. Check whether the slow requests share a region, endpoint, resolver, connection reuse pattern, payload size, or dependency.

Do not infer root cause from one total-duration number. Clock skew can make cross-host timestamps misleading; prefer trace durations measured locally and synchronized clocks. Validate a suspected fix with before/after percentiles and error rates.

**Q1.6 [S] — Common request-path failures**

**What are common failure points in a web request path?**

**Answer**

Typical causes include stale or incorrect DNS, route/firewall/security-group errors, connection exhaustion, packet loss, TLS certificate or protocol mismatch, proxy timeout mismatches, unhealthy upstreams, overloaded application threads, slow database or downstream calls, large payloads, cache-key errors, browser policy failures, and response parsing/rendering bottlenecks. No list establishes universal production frequency; use incident history and telemetry to prioritize. Separate connection-establishment failures from requests that connect but stall after sending data.

**Q1.7 [L] (Scenario) — Correlate a request across services**

**How would you trace one logical request through synchronous services, queues, and fire-and-forget work?**

**Answer**

Propagate W3C Trace Context (`traceparent`, and optionally `tracestate`) through instrumented HTTP clients and supported messaging integrations. Create spans for server requests, outbound calls, queue publish/consume, and background processing. Carry a correlation or operation ID when useful for business-level support, but do not use it as a substitute for trace/span IDs. For detached asynchronous work, explicitly create or link the appropriate context and include trace metadata in the message; a fire-and-forget task that loses context should not silently become untraceable. Avoid putting secrets or personal data in trace baggage. Sample thoughtfully, retain error traces, and provide service maps and searchable attributes.

---

### 2. IP, Ports, Sockets & NAT

**Q2.1 [J] — IP addressing**

**What is an IP address, and how does IPv4 differ from IPv6?**

**Answer**

An IP address identifies a network-layer interface or endpoint for routing. IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses and a different packet header and neighbor-discovery model. IPv6 is not simply a larger IPv4 address: broadcast is replaced by multicast and other mechanisms; address configuration, fragmentation, ICMP handling, and security policy also differ. Dual-stack systems may publish A (IPv4) and AAAA (IPv6) records and need both paths tested.

**Q2.2 [J] — Ports**

**What is a port, and how does a well-known port differ from an ephemeral port?**

**Answer**

A TCP or UDP port is a 16-bit transport-layer value used to multiplex traffic to applications. Server services commonly listen on registered or well-known ports such as TCP 443 for HTTPS. A client usually chooses an ephemeral source port for an outbound flow; the available range is OS-configurable and the allocation lifecycle depends on the transport and platform. A port number alone is not a globally unique endpoint: protocol, IP address, and connection state also matter.

**Q2.3 [M] — Sockets and endpoints**

**What is a socket, and what is a socket endpoint?**

**Answer**

A socket is an OS networking abstraction that applications use to send or receive data. A TCP connection is commonly identified by its protocol and local/remote IP and port tuple. A listening socket accepts inbound connection attempts; an established socket represents a connection. UDP sockets usually send and receive independent datagrams and do not imply a connected, reliable byte stream, even though an API can associate a default peer with a UDP socket.

**Q2.4 [M] — NAT**

**What is Network Address Translation, why is it used, and what problems can it create?**

**Answer**

NAT rewrites IP addresses and sometimes ports as packets cross a boundary. IPv4 private-address translation allows many internal hosts to share public addresses and is common at network edges. It complicates inbound connectivity, peer-to-peer protocols, source-address interpretation, logging, and troubleshooting; mappings may expire and source ports can be exhausted. NAT is not itself a firewall or a complete security control.

**Q2.5 [M] — Private and loopback addresses**

**What are private IP addresses and loopback addresses?**

**Answer**

Private IPv4 ranges defined by RFC 1918 include `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`; these are not globally routed on the public Internet. IPv6 has unique-local and link-local ranges with different scopes. Loopback (`127.0.0.1` in IPv4 and `::1` in IPv6) routes traffic back to the local host; a container's loopback refers to that container's network namespace, not automatically to the host or another container.

**Q2.6 [S] (Scenario) — Client creation and connection exhaustion**

**A service creates a new HTTP client per request and eventually cannot open connections. How can pooling and ephemeral-port exhaustion explain the failure?**

**Answer**

In .NET, repeatedly creating and disposing `HttpClient` instances also tends to create short-lived handlers and independent connection pools. Connections can remain in TCP cleanup states after disposal, while new requests repeatedly allocate sockets and ephemeral ports. The result can be socket/port exhaustion and latency spikes. The direct remediation is to reuse managed handlers and connection pools—typically via `IHttpClientFactory`, or a long-lived client with a bounded `PooledConnectionLifetime`—rather than increasing the port range as the first response.

- **How do you detect it?** Inspect socket states and counts by destination (`ss -s`, `ss -tan`, platform equivalents), ephemeral-port usage, outbound connection rates, TIME_WAIT counts, errors such as address/port allocation failures, and connection-pool metrics. Correlate with deployment and traffic patterns.
- **How do you fix the client pattern?** Register named or typed clients using `AddHttpClient`, or use a long-lived client with `SocketsHttpHandler.PooledConnectionLifetime`. Avoid per-request construction of raw `HttpClient` objects. Also bound concurrency and downstream timeouts; pooling alone will not fix a service that creates unlimited concurrent work.

**Q2.7 [S] (Scenario) — IPv4 succeeds; IPv6 fails**

**Which DNS, route, listener, and firewall paths may differ between IPv4 and IPv6?**

**Answer**

Compare A and AAAA results from the affected resolver, verify that the selected AAAA address is assigned and routed, check whether the service listener is dual-stack or IPv4-only, and inspect IPv6 firewall/security-group rules and return routes. A host may be reachable over IPv4 while no IPv6 route exists, or a load balancer may have IPv4 enabled but an incomplete IPv6 frontend/backend configuration. Test with `curl -4` and `curl -6`, inspect `dig A` and `dig AAAA`, and test from the same network as the failing client.

- **How should diagnosis proceed?** Compare resolver answer, chosen destination, TCP reachability, TLS/SNI, and HTTP response independently for each family. A hostname-only test can hide which address family was tried first. Do not fix this solely by removing AAAA records before understanding whether IPv6 is meant to be supported.

**Q2.8 [S] — Ephemeral-port exhaustion**

**What is ephemeral-port exhaustion, and how would you detect and prevent it?**

**Answer**

The OS cannot allocate another usable local port for a new connection in the relevant address/protocol tuple and lifecycle. Causes include excessive short-lived outbound connections, high concurrency, long-lived connections to many destinations, or NAT translation limits. Confirm with socket/port counters and OS logs, then reuse connection pools, cap concurrency, use appropriate keep-alive and timeout policies, and remove unnecessary connection churn. Port-range tuning is a capacity measure, not a substitute for correct lifecycle management.

**Q2.9 [L] (Scenario) — IPv4/IPv6 at scale**

**What operational challenges arise when a service must support both IPv4 and IPv6 at scale?**

**Answer**

Maintain equivalent DNS records, listeners, routing, firewall policy, observability, allowlists, health checks, load-balancer behavior, and incident runbooks. Ensure logging parses IPv6 literals correctly, avoid assumptions that addresses fit IPv4 formats, and test client address selection and fallback behavior. Stage dual-stack rollout by region, measure success and latency by address family, and verify dependencies (including external APIs) also support the intended path.

---

### 3. DNS

**Q3.1 [J] — DNS purpose**

**What is DNS, and what does it resolve?**

**Answer**

The Domain Name System is a distributed, hierarchical naming system. It can return addresses (A/AAAA), aliases (CNAME), mail-routing information (MX), service locations (SRV), text data (TXT), nameserver delegations (NS), and other record types. A successful DNS lookup gives data, not proof that the destination is reachable, healthy, or serving the expected TLS certificate.

**Q3.2 [J] — Stub and recursive resolvers**

**What is a resolver, and how does a stub resolver differ from a recursive resolver?**

**Answer**

A stub resolver on a client typically sends a query to a configured recursive resolver and returns the result to the application. A recursive resolver performs or retrieves the lookup on the client's behalf, follows delegations, and caches responses subject to TTL and policy. Some operating systems, browsers, VPN clients, and enterprise systems introduce additional caches or proxy DNS behavior, so `dig` on one machine may not represent the browser's actual resolver path.

**Q3.3 [M] — Lookup path**

**What are the steps of a DNS lookup involving root, TLD, and authoritative servers?**

**Answer**

For an uncached recursive lookup, the resolver asks a root server where to find the relevant top-level domain, asks a TLD server for the domain's authoritative nameservers, then asks an authoritative server for the requested record. Referrals are followed until an answer is obtained. Real lookups commonly stop at caches, use delegation and glue records, or use encrypted DNS transports, but the logical hierarchy is the same.

**Q3.4 [M] — DNS record types**

**What are DNS records, and which types are common?**

**Answer**

A record stores typed data with a name, class, TTL, and type-specific value. A maps a name to an IPv4 address; AAAA maps it to IPv6; CNAME aliases one name to another; MX identifies mail exchangers; TXT stores text often used for verification and email policy; NS identifies authoritative nameservers; PTR supports reverse lookup; SRV advertises a service endpoint and parameters; CAA constrains which certificate authorities may issue certificates for a name.

**Q3.5 [M] — TTL**

**What is DNS TTL, and what does it affect?**

**Answer**

The time to live is the period a DNS response may be cached. Lower TTLs can allow cached data to expire sooner but increase resolver queries and do not guarantee instant global propagation. Stub caches, application caches, provider-specific alias behavior, serve-stale policies, and negative caching can influence observed change times. Changing the authoritative record does not erase cached old answers.

**Q3.6 [S] — A, AAAA, CNAME, and alias flattening**

**How does an A record differ from a CNAME, and what are AAAA and ALIAS/flattening?**

**Answer**

A record contains an IPv4 address; AAAA contains an IPv6 address. CNAME aliases a name to another DNS name and generally cannot coexist with other ordinary record data at the same owner name. At a zone apex, where NS and SOA records already exist, providers may offer ALIAS/ANAME-like records or CNAME flattening: the provider resolves the target and synthesizes address answers. Those are provider features, not a universal DNS record type with identical behavior everywhere.

- **What do you check?** Inspect the authoritative provider's semantics, returned answer and TTL, alias target health, and whether apex behavior differs by resolver.

**Q3.7 [S] — Split-horizon DNS**

**What is split-horizon DNS, and when is it useful?**

**Answer**

Split-horizon DNS returns different answers depending on the querying network, resolver view, or policy. Internal clients may receive private addresses while external clients receive public endpoints. It is useful for private services and hybrid networks, but the rules must be consistent across VPNs, cloud VPCs, regions, and forwarding resolvers. An incorrect view can cause traffic hairpinning, exposure of unintended endpoints, or failures in only one region.

**Q3.8 [S] (Scenario) — Some clients still see the old endpoint**

**A DNS record changed hours ago, but some users still reach the old endpoint. Why, and how do you make the next cutover safer?**

**Answer**

Investigate recursive-resolver caches, the old record's TTL at the time it was cached, application/browser caches, multiple authoritative nameservers, stale-serving behavior, and clients using different resolver paths. Check each authoritative nameserver directly and query independent public resolvers and affected enterprise resolvers. A zone may have been updated incompletely or delegation may point to an old provider.

- **How do TTLs explain delay?** A resolver may retain a previously cached answer until its TTL expires; lowering the TTL after the old answer was cached does not retroactively shorten that cache entry.
- **How do you reduce future impact?** Lower TTL well before the cutover, wait at least the prior TTL plus operational margin, verify the new endpoint from multiple vantage points, make both old and new targets safe during overlap, shift traffic gradually where possible, and keep rollback targets alive. DNS changes alone are not a reliable instant failover mechanism.

**Q3.9 [S] (Scenario) — IP works, hostname fails**

**A new deployment works by IP address but fails by hostname. What do you check?**

**Answer**

Check the client's resolver answer and TTL, whether the hostname maps to the correct IPv4/IPv6 addresses, TLS certificate SANs and SNI selection, and HTTP virtual-host routing (`Host` or `:authority`). Accessing by IP can select a different certificate and default virtual host, so it is not a conclusive test of the named endpoint. Compare `curl -v https://name`, `curl --resolve name:443:IP https://name`, DNS queries, and TLS inspection while preserving the intended hostname.

**Q3.10 [S] (Scenario) — One region resolves to a public address**

**One region resolves a private service to its public address. Which paths do you inspect, and how do you fix it?**

**Answer**

Inspect private-zone association, resolver forwarding rules, VPC/VNet DNS settings, conditional forwarders, peering, VPN paths, cache state, and authoritative ownership. Verify which resolver the application actually queries. Correct the zone association or forwarding rule, then flush only caches that are under your control and verify the response from the workload's network namespace. If the public endpoint remains reachable, enforce network policy rather than treating private DNS as the security boundary.

**Q3.11 [S] — Negative caching**

**What is negative caching, and what problems can it cause?**

**Answer**

Resolvers can cache certain negative answers such as NXDOMAIN for a period based on the zone's SOA-related negative TTL rules. If a hostname is queried before it is created, clients may continue seeing the negative result after the record is added. Avoid racing record creation with deployment; create and verify records first, understand authoritative negative TTLs, and check for misspelled names or incorrect delegation before assuming the cache is the only cause.

**Q3.12 [S] — MX, TXT, SRV, CAA, NS, and PTR**

**What are these DNS records used for?**

**Answer**

- **MX:** mail delivery targets, with preference values.
- **TXT:** arbitrary text used by systems such as SPF, domain verification, and DKIM-related records (the exact record name and format depend on the mechanism).
- **SRV:** service discovery including target, port, priority, and weight.
- **CAA:** identifies which CAs may issue certificates for a domain, subject to the CAA processing rules.
- **NS:** authoritative nameserver delegation.
- **PTR:** reverse mapping from an IP address to a name; it is commonly used as one input in diagnostics and mail reputation checks, not as proof of identity.

**Q3.13 [L] (Scenario) — DNS provider migration**

**How would you migrate authoritative DNS providers with minimal downtime?**

**Answer**

Inventory the zone and provider-specific records, export and validate the zone, recreate all required records and DNSSEC settings, and test the new provider directly. At the registrar, change delegation only after the new authoritative service answers correctly. Respect the TTLs on parent-zone NS/delegation data, not only the TTLs of A/AAAA records. Keep both providers serving equivalent data during transition, monitor multiple resolvers and regions, and maintain a rollback plan. If DNSSEC is enabled, carefully sequence DS/DNSKEY changes; an inconsistent chain can make a domain fail validation rather than merely return an old address.

- **How do you verify and roll back?** Query every new authoritative server, use independent resolvers, check DNSSEC validation, measure application health through the new route, and retain the old service/zone until cached delegations have aged out. Roll back delegation only with a known-good zone and awareness that caches delay the reversal too.

**Q3.14 [A] (Scenario) — DNS-based global failover**

**How does DNS support global failover, and what limits it when fast recovery is required?**

**Answer**

DNS can steer clients by geography, latency, weighted policy, or health signals. It does not forcibly replace cached answers, and recursive resolvers and clients can cache beyond an operator's expectations. Health-check convergence and authoritative update time also add delay; existing TCP/QUIC connections do not move to the new region. For aggressive RTOs, combine DNS with global load balancing/anycast, short but reasonable TTLs, resilient clients, connection draining, and pre-provisioned capacity. The failover design must also state what happens to in-flight requests and replicated writes.

---

### 4. TCP & UDP

**Q4.1 [J] — TCP**

**What is TCP, and what guarantees does it provide?**

**Answer**

TCP provides a reliable, ordered byte stream between endpoints, using acknowledgments, retransmission, flow control, and congestion control. It does not preserve application message boundaries, guarantee a maximum delivery time, or guarantee that a remote application processed the bytes. Applications must frame messages and define their own operation semantics.

**Q4.2 [J] — UDP**

**What is UDP, and which guarantees does it not provide?**

**Answer**

UDP sends independent datagrams with minimal transport semantics. It does not provide reliable delivery, ordering, duplicate suppression, connection setup, or congestion control guarantees at the transport layer. Applications can add selected mechanisms, but should not ignore congestion control or create an unsafe protocol. QUIC is an example of a protocol built over UDP that implements reliable streams and modern transport behavior.

**Q4.3 [M] — Three-way handshake**

**How does the TCP three-way handshake work, and why is it needed?**

**Answer**

The client sends SYN with its initial sequence number; the server responds with SYN-ACK acknowledging the client's sequence and advertising its own; the client sends ACK. The exchange synchronizes sequence spaces and confirms bidirectional reachability sufficiently to establish connection state. It also helps avoid confusion with delayed segments from old connections. Firewalls, SYN cookies, and middleboxes may influence how attempts are handled under load.

**Q4.4 [M] — Retransmission**

**What is TCP retransmission, and what triggers it?**

**Answer**

When acknowledgments do not arrive within a retransmission timeout, TCP retransmits data. Duplicate ACKs or selective acknowledgments can indicate loss earlier. Retransmission can result from congestion, wireless loss, route changes, receiver overload, or filtering; it is not proof that the remote server is slow. Excessive retransmissions increase latency and can trigger application timeouts even if the connection eventually recovers.

**Q4.5 [M] — Flow and congestion control**

**What is the difference between flow control and congestion control?**

**Answer**

Flow control protects the receiver from being overwhelmed, using the advertised receive window. Congestion control protects the network from excessive offered traffic by adjusting the sender's congestion window based on feedback. Effective throughput is constrained by both, along with path capacity, RTT, and application behavior. A large receive window does not prove the network path has available capacity.

**Q4.6 [S] — Reset versus orderly close**

**What is the difference between a TCP reset and an orderly close?**

**Answer**

An orderly close usually uses FIN/ACK exchanges to signal that a direction's byte stream has ended, allowing buffered data to be delivered according to TCP semantics. RST abruptly aborts a connection. A reset may come from an endpoint, a proxy, a firewall, or a load balancer; packet evidence and correlated logs are needed to locate it. Application code should not assume that a reset means the server did not perform the operation.

**Q4.7 [S] — TCP keep-alive**

**What is TCP keep-alive, and when is it useful?**

**Answer**

TCP keep-alive probes can detect some dead or unreachable peers on otherwise idle connections. System defaults may be long, and keep-alive is not equivalent to an application heartbeat or a request timeout. Application-level heartbeats are often needed for WebSockets or other protocols to detect peer/application health and keep intermediary idle timers satisfied. Tune both ends with awareness of network devices' timeout policies.

**Q4.8 [S] — Half-open connection**

**What is a half-open TCP connection, and why can it matter operationally?**

**Answer**

The term is used for different states: a connection may be established on one side while the other side has lost state, or a handshake may be incomplete. Such state can consume resources, create asymmetric failures, or make one endpoint believe a connection remains usable until traffic reveals otherwise. Timeouts, keep-alives, retransmissions, connection limits, SYN protection, and cleanup behavior help bound impact.

**Q4.9 [S] — Head-of-line blocking**

**What is head-of-line blocking, and how does it affect HTTP/1.1 and HTTP/2?**

**Answer**

In HTTP/1.1, responses on one persistent connection are ordered; if a response is delayed, later responses on that connection cannot overtake it. Browsers often use multiple connections to mitigate that, at the cost of more sockets and congestion interactions. HTTP/2 multiplexes streams at the application protocol layer, so one slow response does not inherently prevent another stream's frames from being scheduled. However, all streams on a single TCP connection still depend on ordered TCP delivery: a lost TCP segment can delay delivery of subsequent bytes for multiple streams.

**Q4.10 [S] (Scenario) — TCP connects, response headers time out**

**TCP connects successfully, but no response headers arrive before the request times out. What layers remain suspect and how do you diagnose them?**

**Answer**

DNS and TCP establishment have completed for that connection, but TLS (if not yet completed), HTTP request transmission, proxy routing, server request processing, downstream calls, and response-header generation can still fail. Confirm the timing phase, then inspect TLS handshake completion, request bytes and server receipt, proxy upstream timing, application spans, thread/queue saturation, and downstream dependency latency. A packet capture can show whether bytes are moving, but encrypted traffic does not reveal application payloads. Correlate using a request ID/trace ID and compare a known-good request on the same path.

**Q4.11 [S] — RTT**

**What is round-trip time (RTT), and how does it affect latency?**

**Answer**

RTT is the time for a signal to travel to a peer and for the response to return. DNS lookups, TCP setup, TLS handshakes, and sequential request dependencies can each add one or more round trips. Connection reuse, TLS resumption, multiplexing, caching, and co-locating dependent services can reduce round trips, but they do not eliminate server processing or data-transfer time.

**Q4.12 [S] — Send and receive windows**

**What is the difference between TCP send and receive windows?**

**Answer**

The receiver advertises how much data it can accept without acknowledgment of additional data, which constrains the sender through flow control. The sender also maintains congestion-control state that limits in-flight data according to network conditions. The effective amount in flight is constrained by the relevant windows; terminology can vary by textbook and implementation, so distinguish the advertised receive window from the sender's congestion window.

**Q4.13 [L] (Scenario) — Choosing UDP**

**When would you choose UDP, and what must an application add if it needs TCP-like guarantees?**

**Answer**

UDP may suit latency-sensitive request/response protocols, real-time media, discovery, or a protocol such as QUIC that implements its own transport. If an application requires reliable ordered delivery, it must design sequence numbers, acknowledgments, retransmission, congestion control, flow control, duplicate handling, message boundaries, loss recovery, security, and connection lifecycle. Reimplementing TCP casually is usually a poor choice; use a well-reviewed protocol unless there is a compelling requirement.

**Q4.14 [A] — QUIC transport model**

**How does QUIC change the transport model, and what problems does it address?**

**Answer**

QUIC runs over UDP but provides reliable streams, congestion control, encryption integrated with TLS 1.3, connection IDs, and stream-level loss isolation. Because independent streams do not share TCP's ordered byte stream, packet loss that affects one stream need not block delivery of data on unrelated streams, though congestion and shared path capacity still affect them. QUIC can support connection migration across changes in IP address, but NATs, firewalls, and load balancers must permit it. Operational debugging and infrastructure support differ from TCP.

---

### 5. TLS & Certificates

**Q5.1 [J] — TLS security properties**

**What security properties does TLS provide?**

**Answer**

TLS encrypts application data for confidentiality, authenticates data integrity, and can authenticate the server using certificates. Standard HTTPS authenticates the server to the client; client identity is not automatically established unless another mechanism is used, such as mutual TLS. TLS does not make a vulnerable application secure, prevent all traffic analysis, or ensure that the intended business operation completed.

**Q5.2 [M] — Certificates**

**What is a server certificate, and what does it contain?**

**Answer**

A certificate binds an identity (commonly DNS names in Subject Alternative Name) to a public key and includes issuer, validity period, serial number, signature algorithm, key usage and extended key usage information, and a CA signature. Clients validate the chain and hostname and apply local trust policy. A certificate is public information; its private key must remain protected.

**Q5.3 [M] — CAs and chains**

**What are a certificate authority and a certificate chain?**

**Answer**

A certificate authority signs certificates, either directly as a root or through intermediate CAs. A server usually presents its leaf certificate plus the necessary intermediates. The client builds a path to a trust anchor it trusts and validates signatures, validity, identity, and relevant constraints. Trust stores differ between browsers, operating systems, containers, language runtimes, and enterprise-managed systems, explaining why one client may accept a certificate while another rejects it.

**Q5.4 [M] — Certificate validation**

**How does a client validate an HTTPS server certificate?**

**Answer**

The client verifies that the certificate chain links to a trusted root, validity dates include the current time, the requested hostname matches a valid SAN entry, certificate usage and algorithm policy are acceptable, and revocation policy is satisfied as implemented. It also needs the correct SNI to receive the intended certificate from a virtual host. Skipping certificate validation to “fix” a connection removes protection against man-in-the-middle attacks and is not an acceptable production remedy.

**Q5.5 [S] — TLS handshake**

**What happens during a TLS handshake?**

**Answer**

In a typical TLS 1.3 handshake, the client sends `ClientHello` with supported versions, cipher suites, key shares, extensions, and possibly SNI and ALPN. The server selects parameters, sends its key-exchange material and certificate, and proves possession of the corresponding private key; the client validates the certificate and sends the required handshake response. Both derive traffic keys and then exchange encrypted application data. Details differ with resumption, PSK modes, client authentication, and protocol versions. TLS 1.3 encrypts more handshake messages than older versions and removed legacy key-exchange modes.

**Q5.6 [S] — SNI**

**What is Server Name Indication, and why does it matter?**

**Answer**

SNI lets a client indicate the hostname during TLS setup so one IP address can serve different certificates and configurations for multiple names. If SNI is missing or wrong, a server may present a default certificate that fails hostname validation. SNI is not the same as the HTTP `Host` header: it is sent before encrypted HTTP headers can be read. Encrypted ClientHello can protect more ClientHello details in supported deployments, but support and infrastructure behavior vary.

**Q5.7 [S] — ALPN**

**What is ALPN, and how does it relate to HTTP/2 and HTTP/3?**

**Answer**

Application-Layer Protocol Negotiation allows peers to agree on an application protocol during TLS negotiation. For TLS-over-TCP deployments, ALPN commonly negotiates `h2` or `http/1.1`. HTTP/3 uses QUIC and negotiates an HTTP/3 application protocol through QUIC/TLS mechanisms; it is not simply HTTP/2 over UDP. Proxies must advertise and support the protocols they claim to serve.

**Q5.8 [S] — Session resumption**

**What is TLS session resumption, and what are its trade-offs?**

**Answer**

TLS 1.3 can resume sessions using tickets/PSKs, reducing handshake cost and often latency. The server must protect ticket keys and manage their lifetime. Resumption modes have different forward-secrecy properties; early data (0-RTT) can be replayed, so it must not carry non-idempotent operations unless the application has replay defenses. Resumption also makes some certificate changes less immediately visible to existing resumed sessions, so operational policy should account for ticket lifetime and rotation.

**Q5.9 [S] — Mutual TLS**

**What is mutual TLS (mTLS), and when is it useful?**

**Answer**

In mTLS, the client also presents a certificate and proves possession of its private key, allowing the server to authenticate the client at the TLS layer. It is useful for service-to-service identity, workload authentication, and certain managed-device environments. Certificate identity must be mapped to an authorization policy; certificate possession alone should not grant unrestricted access. Rotation, revocation, trust bundles, workload identity, and handling proxy termination must be designed explicitly.

**Q5.10 [S] — TLS termination and re-encryption**

**What is TLS termination, and when would you re-encrypt to the origin?**

**Answer**

Termination is where a TLS connection is decrypted, commonly at a CDN, WAF, or load balancer. Re-encryption establishes a separate TLS connection to the origin. Edge termination simplifies centralized certificate management and can support content inspection, but the edge-to-origin path is no longer end-to-end TLS from the browser. Re-encryption protects that leg and can authenticate the origin, at the cost of certificates, trust configuration, and more handshake/resource work. mTLS on the origin leg can authenticate the edge.

- **Edge versus origin trade-offs:** Decide based on threat model, regulatory boundaries, inspectability, network isolation, latency, certificate operations, and whether client identity must be cryptographically carried to the service. Forwarded headers are not a replacement for cryptographic identity unless they are protected by a clearly defined trusted boundary.

**Q5.11 [S] (Scenario) — Browser accepts, backend rejects**

**A certificate works in a browser but is rejected by a backend service. What do you inspect?**

**Answer**

Compare the exact hostname and SNI, certificate SAN, chain transmitted by the server, trust store used by the backend runtime/container, certificate expiration/not-yet-valid dates, system clock, supported TLS versions/ciphers, revocation policy, and TLS interception by corporate proxies. Browsers may use a different trust store or have cached intermediates; .NET may use OS trust while another runtime uses its own. Fix the trust chain or server configuration; never disable validation as a general workaround.

**Q5.12 [S] (Scenario) — Intermittent failure during certificate rotation**

**Why can certificate rotation affect only some instances, and how do you prevent it?**

**Answer**

Instances may load certificates at startup, have inconsistent secret mounts, use different trust stores, or serve different chains during a rolling deployment. New certificates may be signed by a CA that clients do not yet trust. Use staged rotation: distribute the new trust anchor before using new leaf certificates, deploy and verify the new certificate on canary instances, overlap old/new trust during transition, rotate all endpoints, then remove old trust only after telemetry proves it is no longer needed. Verify hostname, chain, expiry, key match, and handshake from representative client environments.

**Q5.13 [S] — Perfect forward secrecy**

**What is perfect forward secrecy, and why does it matter?**

**Answer**

Forward secrecy aims to prevent compromise of a long-term authentication key from decrypting previously recorded sessions. Ephemeral Diffie–Hellman key exchange provides this property when implemented correctly and ephemeral secrets are erased. It limits the impact of later key compromise, although it does not protect sessions whose traffic keys or endpoints were compromised at the time.

**Q5.14 [S] — Certificate pinning**

**What is certificate pinning, and what are its risks?**

**Answer**

Pinning restricts acceptable certificates or public keys beyond ordinary CA validation. It may reduce exposure to a compromised or misissued CA, but incorrect pins can lock users out during routine certificate or CA rotation and create difficult recovery scenarios. Browser HPKP is deprecated; application-managed pinning should be used only with a realistic update/backup-pin strategy and a clear threat model. Prefer modern platform trust and managed private trust where they meet the requirement.

**Q5.15 [S] — OCSP**

**What is OCSP, and what are its limitations?**

**Answer**

Online Certificate Status Protocol lets a client query certificate revocation status from a responder. Network availability, privacy leakage, caching, soft-fail policy, and inconsistent client support limit its effectiveness. OCSP stapling lets the server supply a signed status response, reducing client queries. Revocation is not instantaneous or universally enforced, so short certificate lifetimes, key protection, monitoring, and rotation remain important.

**Q5.16 [L] (Scenario) — Fleet-wide certificate rotation**

**How would you rotate certificates across a large fleet without downtime?**

**Answer**

Inventory names, endpoints, key ownership, issuers, trust stores, expiry, and renewal method. Automate issuance and alerting well before expiration. Deploy trust changes first when the CA changes; install and validate a new leaf certificate without removing the old working path; canary and probe actual handshakes from browsers, services, and edge locations; roll gradually; track served serial numbers and expiry; and remove legacy trust after a measured overlap. Include rollback, emergency private-key revocation, and tests for missed instances.

**Q5.17 [A] (Scenario) — mTLS identity lifecycle**

**How would you design mTLS identity lifecycle management for many services?**

**Answer**

Use automated workload identity issuance with short-lived certificates, centrally governed trust domains, least-privilege identity-to-authorization mapping, automated renewals, and telemetry for expiry and handshake failures. Separate trust roots by environment or trust boundary where justified, protect issuer keys, and use a safe overlap for CA rotation. Define how proxies convey identity: either the application terminates mTLS itself, or a trusted proxy authenticates clients and communicates identity over a protected channel while stripping untrusted client-supplied identity headers. Plan for compromised workloads, revoked identities, partial control-plane outages, and offline verification behavior.

---

## Part II — HTTP Semantics and Data Transfer

### 6. URLs & HTTP Message Model

**Q6.1 [J] — URL components**

**What are the main parts of a URL?**

**Answer**

For `https://api.example.com:8443/orders/42?expand=items#summary`, the scheme is `https`, host is `api.example.com`, port is `8443`, path is `/orders/42`, query is `expand=items`, and fragment is `summary`. The default port is generally 443 for HTTPS and 80 for HTTP. User-info syntax exists but should be avoided in generated links because credentials can leak into logs and history.

**Q6.2 [J] — Origin**

**What is an origin, and why does it matter?**

**Answer**

A web origin is the tuple of scheme, host, and port. Thus `https://app.example.com` and `https://api.example.com` are different origins, as are HTTP and HTTPS on the same host. The same-origin policy and CORS use origins to constrain how browser scripts access resources. “Same-site” is a different concept, based on scheme and registrable domain in modern browser cookie contexts, and should not be confused with same-origin.

**Q6.3 [M] — Percent encoding**

**What is percent encoding, and when is it required?**

**Answer**

Percent encoding represents a byte as `%HH` in a URI component when the byte cannot be used literally or has reserved meaning there. It is component-specific: a character safe in a query value may be a delimiter in a path. Encode individual path segments or query values with appropriate APIs rather than encoding a whole URL indiscriminately. Double encoding (`%252F` becoming `%2F` after one decode) and inconsistent decoding across proxies can cause routing and security bugs.

**Q6.4 [M] — HTTP request structure**

**What is the structure of an HTTP request?**

**Answer**

In HTTP/1.1 the request line contains method, request-target, and version, followed by header fields, an empty line, and an optional message body. HTTP/2 and HTTP/3 do not transmit this textual start line and header block in the same form; they use framed protocol messages and pseudo-headers such as `:method`, `:scheme`, `:authority`, and `:path`. Message framing rules are protocol-specific and should not be reconstructed by naïvely concatenating textual headers.

**Q6.5 [M] — HTTP response structure**

**What is the structure of an HTTP response?**

**Answer**

An HTTP/1.1 response has a status line, headers, a blank line, and an optional body. HTTP/2 and HTTP/3 encode status in `:status` and frame data separately. Whether a response has a body depends on method and status semantics—for example, HEAD has no response content, and 204 responses have no content. Correct framing prevents truncation and request/response desynchronization.

**Q6.6 [S] — Resource versus representation**

**What is the difference between a resource and its representation?**

**Answer**

A resource is the conceptual target identified by the URI; a representation is a particular form of information about that resource (for example JSON, HTML, or a language variant). Content negotiation and validators apply to representations. The same resource may have different representations by media type or language, so cache keys and ETags must reflect the selected representation as appropriate.

**Q6.7 [S] — Content negotiation**

**What is content negotiation, and how does it work?**

**Answer**

The client advertises preferences with headers such as `Accept`, `Accept-Language`, and `Accept-Encoding`; the server chooses a supported representation or rejects the request when negotiation is required and no acceptable option exists. The response can include `Vary` so caches distinguish requests that select different representations. `Content-Type` describes the actual representation; it is not the client's preference.

**Q6.8 [S] — HTTP/2 pseudo-headers**

**What are HTTP/2 pseudo-headers, and how do they differ from HTTP/1.1 headers?**

**Answer**

HTTP/2 pseudo-headers begin with `:` and carry control data that HTTP/1.1 places in the request line or status line: `:method`, `:scheme`, `:authority`, `:path`, and response `:status`. They must precede regular header fields and follow protocol constraints. Gateways translating between versions must validate these fields and not let inconsistent authority or framing values produce a different interpretation at the next hop.

**Q6.9 [S] — URL fragment**

**What is a URL fragment, and does it reach the server?**

**Answer**

The fragment (after `#`) is processed client-side, commonly to navigate to a document section or represent client-side application state. Browsers do not include the fragment in the HTTP request target. If a backend needs a value, it must be placed in the path or query or sent in another request field; placing secrets in fragments is not a universal protection because browser scripts and extensions may access them.

**Q6.10 [S] (Scenario) — Encoded slash**

**A path contains `%2F` and behaves differently across proxies. What can go wrong, and how should it be handled?**

**Answer**

`%2F` encodes `/`, but a router or proxy may decode it before path segmentation while another component may preserve it. One layer can therefore interpret one segment while another interprets two, causing routing errors or access-control bypasses. Define a canonical path policy across edge, server, and application; reject ambiguous encodings if they are not required; decode exactly once at a documented boundary; and test encoded slash, backslash, dot-segment, double-encoding, and Unicode normalization cases through the real proxy chain. Do not blindly normalize after authorization has already used a different representation.

---

### 7. HTTP Methods & Semantics

**Q7.1 [J] — GET versus POST**

**What is the difference between GET and POST?**

**Answer**

GET requests a representation of a target resource and is defined as safe and idempotent. POST asks the target resource to process the representation enclosed in the request according to the resource's semantics; it is not inherently idempotent. A request body is technically possible for GET in some protocol contexts but has no generally defined semantics and may be rejected or mishandled by intermediaries. Do not use GET for state-changing actions.

**Q7.2 [M] — Safe and idempotent**

**What do safe and idempotent mean in HTTP?**

**Answer**

A safe method does not request a state change in the target resource; idempotence means repeating an identical request has the same intended effect as sending it once. These are semantic guarantees, not claims that no logs, metrics, or incidental side effects occur. Safety enables crawlers and prefetching; idempotence enables retries after ambiguous network failures. The normative definitions are in [RFC 9110, Section 9.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2).

**Q7.3 [M] — Method properties**

**Which standard methods are safe and which are idempotent?**

**Answer**

GET, HEAD, OPTIONS, and TRACE are defined as safe; safe methods are also idempotent. PUT and DELETE are idempotent but not safe. POST is not defined as idempotent, although a particular endpoint may implement idempotent behavior with an explicit contract or idempotency key. PATCH has no universal idempotence guarantee; its behavior depends on the patch format and operation.

**Q7.4 [M] — PUT versus PATCH**

**What is the difference between PUT and PATCH?**

**Answer**

PUT requests creation or replacement of the target resource state with the supplied representation (subject to the resource contract) and is idempotent by definition. PATCH applies a patch document to an existing resource; RFC 5789 does not make every PATCH idempotent. Use PUT when the client supplies the desired full replacement, and PATCH for partial modifications with clearly defined patch semantics. Specify concurrency behavior, such as ETag preconditions, when simultaneous edits matter.

**Q7.5 [S] — POST versus PUT for creation**

**When should an API use POST versus PUT to create a resource?**

**Answer**

Use POST when the server chooses the new resource identifier or performs an action defined by a collection/resource. Use PUT when the client knows the target URI and supplies the desired state there, such as `PUT /users/123`. A successful creation commonly returns 201 Created and a `Location` header; updates may return 200 or 204 according to the response contract. Method choice should describe the intended operation rather than the implementation detail of which SQL statement runs.

**Q7.6 [S] (Scenario) — Non-idempotent PUT**

**A PUT endpoint performs a partial update and behaves differently on a repeat request. What contract problem exists and how would you fix it?**

**Answer**

The endpoint's behavior may contradict PUT's replacement/idempotence expectations. Determine whether it is actually applying a patch, incrementing a value, appending an item, or triggering side effects. Use PUT for a repeatable replacement contract, or PATCH/POST when those semantics better fit. Document omitted fields, nulls, defaults, and concurrent update behavior; add tests that send the same request twice and compare resulting resource state. If an external side effect is required, give it explicit idempotency handling.

**Q7.7 [S] (Scenario) — Duplicate order after timeout**

**A retry after a timeout creates two orders. What was missing, and how should it be fixed?**

**Answer**

The client cannot know whether the first POST committed before its response was lost. Add an idempotency key scoped to the authenticated caller and operation. Persist the key, request hash, and final result atomically with the order (or use a transaction/outbox design that preserves the equivalent invariant); a repeat with the same key and same payload returns the original outcome, while a conflicting payload is rejected. Retain keys for a documented period and make behavior consistent across replicas.

- **How do you test it?** Submit the same key concurrently, simulate a timeout after commit but before response, retry through different service instances, and verify exactly one order and stable response semantics. Also test a reused key with a different payload.

**Q7.8 [S] — HEAD**

**What does HEAD do, and when is it useful?**

**Answer**

HEAD is semantically equivalent to GET but the server does not send response content. It is useful to inspect metadata such as validators, content type, or content length when meaningful. The response should generally carry the headers that a corresponding GET would have returned, though details can depend on the resource implementation.

**Q7.9 [S] — OPTIONS and CORS**

**What does OPTIONS do, and how does it relate to CORS?**

**Answer**

OPTIONS asks for communication options supported by a target. Browsers use an OPTIONS preflight for certain cross-origin requests to ask whether the intended method and headers are permitted. This preflight is a browser security protocol, not API authorization. The server must respond with the appropriate `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, and `Access-Control-Allow-Headers`; credentialed requests need explicit origins and compatible credentials policy.

**Q7.10 [L] — Consistent method semantics**

**How would you standardize API method semantics across a team?**

**Answer**

Publish resource-oriented conventions for GET/HEAD, POST, PUT, PATCH, and DELETE; define idempotency and retry behavior; specify status codes, concurrency validators, error formats, and pagination; and enforce conventions with API linting, contract tests, and code review. Exceptions should have an explicit rationale. Measure breaking changes and duplicate side effects in production rather than treating style consistency as the only goal.

---

### 8. Status Codes

**Q8.1 [J] — Status-code classes**

**What do the 2xx, 3xx, 4xx, and 5xx classes mean?**

**Answer**

2xx indicates success; 3xx directs the client to take additional action, often a redirect or cache validation; 4xx indicates a request problem or a condition the server will not fulfill; 5xx means the server or a server-side intermediary failed to fulfill a seemingly valid request. The class matters even when the client does not recognize a particular code. A 4xx/5xx distinction is not enough by itself to decide whether retrying is safe.

**Q8.2 [M] — 200, 201, 202, 204**

**How do 200, 201, 202, and 204 differ?**

**Answer**

- **200 OK:** request succeeded; the response typically carries a representation.
- **201 Created:** one or more resources were created; `Location` commonly identifies the primary new resource.
- **202 Accepted:** processing was accepted but is not complete. Include a way to inspect status when asynchronous completion matters.
- **204 No Content:** request succeeded and the response has no content.

- **When should a client do next after 202?** Poll the documented operation/status URI, subscribe to a callback/event, or await another defined completion signal. Do not infer that the business operation has completed merely because it was accepted.

**Q8.3 [M] — Redirect codes**

**How do 301, 302, 303, 307, and 308 differ?**

**Answer**

301 and 308 indicate permanent redirection; 302 and 307 indicate temporary redirection. 303 directs the client to retrieve a representation of another resource, commonly using GET. 307 and 308 preserve the method and body across redirection; 301/302 have historical user-agent behavior that may change POST to GET. Use 307/308 when preserving method semantics is required and ensure redirect targets are trusted.

**Q8.4 [M] — 400, 401, 403, 404**

**How do 400, 401, 403, and 404 differ?**

**Answer**

400 means the request is malformed or cannot be processed as sent; 401 means valid authentication credentials are missing or invalid and normally includes `WWW-Authenticate`; 403 means the server understood but refuses the request; 404 means the target resource was not found or the server is unwilling to disclose that it exists. Use concealment policy consistently where resource existence is sensitive.

**Q8.5 [M] — 409, 412, 415, 422**

**How do 409, 412, 415, and 422 differ?**

**Answer**

409 Conflict indicates conflict with the current resource state (for example, a duplicate business identifier). 412 Precondition Failed means a request precondition such as `If-Match` did not hold. 415 Unsupported Media Type indicates an unsupported request representation format or content coding. 422 Unprocessable Content indicates syntactically understood content whose instructions cannot be processed semantically. Exact API conventions should be documented; avoid using these codes interchangeably for all validation failures.

**Q8.6 [S] — 500, 502, 503, 504**

**How do 500, 502, 503, and 504 differ?**

**Answer**

500 indicates an unexpected server failure; 502 indicates a gateway/proxy received an invalid response from an upstream; 503 indicates temporary unavailability or overload; 504 indicates a gateway/proxy did not receive a timely upstream response. These codes do not perfectly identify the component at fault: an origin application can return 502 itself, and a proxy can synthesize 503 or 504. Inspect the responding layer's logs and upstream timing.

**Q8.7 [S] — 429**

**What is 429, and which header can accompany it?**

**Answer**

429 Too Many Requests signals rate limiting. `Retry-After` may indicate when a client should retry, either as delay seconds or an HTTP date. Rate-limit-specific headers vary by API standard/provider. Clients should back off, honor the server's guidance where sensible, and avoid retrying non-idempotent operations without an idempotency mechanism.

**Q8.8 [S] — 202 versus 200**

**When should an API return 202 rather than 200?**

**Answer**

Return 202 when the request has been accepted for processing but the outcome is not yet known or complete, such as a long-running export. Return 200 when the requested operation is complete and the response represents the result. An accepted job needs durable state, defined terminal states, authorization on status lookup, expiry behavior, and a client strategy for completion or failure.

**Q8.9 [S] — 412 and conditional requests**

**When would you return 412, and how does it prevent lost updates?**

**Answer**

A request containing a failed precondition—commonly `If-Match` against an ETag—can receive 412. The client first reads the resource and its validator, then submits an update with that validator. If another writer changed the resource, the ETag no longer matches and the server rejects the stale update rather than silently overwriting newer data.

**Q8.10 [S] (Scenario) — Proxy errors**

**A proxy returns 502, 503, or 504. How do you distinguish the causes and investigate?**

**Answer**

Check proxy access/error logs for upstream connection refusal, DNS failure, invalid protocol/framing, TLS handshake failure, connection reset, timeout, or health-check exclusion. Compare upstream connect time, response-header time, and total time; inspect origin logs and metrics with a trace/request identifier. A 502 often reflects a failed/invalid upstream exchange; 503 often reflects no usable capacity; 504 often reflects an upstream deadline. These are clues, not guarantees. Check whether the origin received the request before deciding whether a retry is safe.

**Q8.11 [S] — 404 versus 410**

**What is the difference between 404 and 410?**

**Answer**

404 says the resource is not found or its existence is not disclosed. 410 Gone indicates the resource is intentionally and likely permanently unavailable. Use 410 when the removal is known and the stronger signal helps clients, crawlers, or caches; do not use it when the system cannot establish whether the resource ever existed.

**Q8.12 [L] — Standard API errors**

**How would you standardize error responses across an API estate?**

**Answer**

Adopt a stable schema, preferably compatible with Problem Details (`application/problem+json`), with fields for type/title/status/detail/instance and carefully controlled extension fields such as a correlation ID or field-level validation errors. Do not expose stack traces, secrets, internal hostnames, or raw downstream messages. Standardize status mapping, localization, retry hints, and observability. Enforce with shared libraries, API contracts, conformance tests, and gateway policies where they do not obscure domain-specific information.

---

### 9. HTTP Headers

**Q9.1 [J] — Host**

**What is the `Host` header, and why does it matter?**

**Answer**

In HTTP/1.1, `Host` identifies the target authority and enables virtual hosting when many hostnames share an IP. HTTP/2 and HTTP/3 use `:authority`. Servers must validate allowed hostnames, because blindly trusting host values can enable poisoned links, cache confusion, and redirects to attacker-controlled domains.

**Q9.2 [M] — Content-Type and Accept**

**What do `Content-Type` and `Accept` mean?**

**Answer**

`Content-Type` describes the representation in the message body; `Accept` describes media types the client can receive. A server returning JSON generally uses `Content-Type: application/json`; a client sending JSON should identify it similarly. Incorrect values can cause 415 responses or misinterpretation. Never assume that JSON input is trusted just because it parses correctly.

**Q9.3 [M] — Authorization**

**What is the `Authorization` header, and what schemes are common?**

**Answer**

It carries credentials for HTTP authentication. Common schemes include Basic, Bearer, and Digest in some legacy contexts; APIs often use bearer tokens. Basic must be protected by TLS and is base64-encoded, not encrypted. Bearer tokens are usable by anyone who possesses them, so redact them from logs and avoid placing them in URLs. Authentication and authorization remain separate checks.

**Q9.4 [M] — Location**

**What is the `Location` header used for?**

**Answer**

`Location` identifies a redirect target for 3xx responses and commonly identifies a newly created resource in a 201 response. Validate redirect destinations and do not derive absolute URLs from untrusted Host/forwarded-host values. Relative references can be valid, depending on the response contract.

**Q9.5 [S] — Cache-Control**

**What does `Cache-Control` do, and which directives matter most?**

**Answer**

It instructs caches how a response may be stored and reused. `max-age` controls freshness for private/browser caches; `s-maxage` applies to shared caches; `private` prevents shared-cache storage; `public` explicitly permits shared caching in contexts that otherwise restrict it; `no-cache` permits storage but requires revalidation before reuse; `no-store` instructs caches not to store; `must-revalidate` restricts stale reuse; and `stale-while-revalidate` allows bounded stale responses while updating in the background where supported. Correct behavior depends on all headers, method/status semantics, and cache implementation.

**Q9.6 [S] — ETag versus Last-Modified**

**What is an ETag, and how does it differ from `Last-Modified`?**

**Answer**

An ETag is an opaque validator selected by the origin, often derived from a representation version or hash. `Last-Modified` is a timestamp validator with one-second HTTP-date granularity and potential clock/metadata limitations. ETags can represent variants and content changes more precisely. A strong ETag means byte-level representation equivalence; a weak ETag (`W/`) allows semantic equivalence despite some byte differences.

**Q9.7 [S] — Vary**

**What is `Vary`, and what problem does it solve?**

**Answer**

`Vary` names request headers that affect representation selection, instructing caches to distinguish entries by those fields. For example, `Vary: Accept-Encoding` separates compressed and uncompressed variants. Incorrect or omitted `Vary` can serve the wrong representation; excessive variation fragments the cache. It is not a safe substitute for correct private/personalized-cache policy.

**Q9.8 [S] — Content-Encoding**

**How does `Content-Encoding` differ from `Content-Type`?**

**Answer**

`Content-Type` says what the representation is (such as JSON); `Content-Encoding` describes a transformation applied to that representation (such as gzip or br). `Accept-Encoding` is the client's capability preference. The receiver decodes content coding before parsing the media type. Confusing transfer framing, content coding, and media type is a common source of corrupted responses.

**Q9.9 [S] — Trace context**

**What is `traceparent`, and how is distributed tracing propagated over HTTP?**

**Answer**

W3C Trace Context defines `traceparent` to carry a trace ID, parent span ID, and flags; `tracestate` carries vendor-specific state. Instrumentation extracts context from inbound requests and injects it into outbound calls to create a connected trace. Validate and bound incoming data, avoid personal data in trace context, and do not trust a client-provided trace ID for authorization or as an anti-abuse token.

**Q9.10 [S] — Retry-After**

**What is `Retry-After`, and when should it be used?**

**Answer**

It can provide either a delay in seconds or a date after which retrying is appropriate. It is used with responses such as 429 and 503, and in some redirect cases. Clients should combine it with a bounded retry policy, jitter where appropriate, a total deadline, and idempotency checks; a very large server-supplied delay must be handled within client policy.

**Q9.11 [S] — Rate-limit headers**

**What do rate-limit headers tell a client?**

**Answer**

Depending on the API's chosen standard, headers may convey remaining quota, reset time, policy limits, or a recommended retry period. There is no guarantee that every API uses the same names or units. Document the contract, account for concurrent requests that consume quota after the header is generated, and use server-side enforcement as the source of truth.

**Q9.12 [S] — Forwarded versus X-Forwarded-For**

**How does standardized `Forwarded` differ from `X-Forwarded-For`?**

**Answer**

`Forwarded` is standardized by RFC 7239 and can express `for`, `by`, `host`, and `proto` parameters, including quoted values. `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` are widely used de facto headers with variable behavior. Neither is trustworthy merely because it exists; accept forwarded identity only from known proxy hops that sanitize or append values according to a defined policy.

**Q9.13 [S] — Referrer-Policy**

**What does `Referrer-Policy` control?**

**Answer**

It controls how much referrer information the browser sends on outgoing requests. A modern common policy is `strict-origin-when-cross-origin`, which sends full path information for same-origin requests, only the origin for cross-origin HTTPS requests, and omits it on downgrade to less secure transport. Applications handling sensitive URLs may choose stricter behavior; URL secrets should be removed rather than relying on this header alone.

**Q9.14 [S] — Origin header**

**What is the `Origin` header, and when is it sent?**

**Answer**

It identifies the origin initiating certain requests, including CORS fetches and many state-changing browser requests. Its exact presence depends on request type and user agent. Servers can use it as part of CSRF defenses and CORS policy, but non-browser clients can forge it, so it is not authentication. Treat `null` origins carefully and avoid broad wildcard policies.

**Q9.15 [L] — Header standards across services**

**Which headers would you standardize across an API platform, and how?**

**Answer**

Standardize content type, cache policy, auth challenges, request/trace identifiers, error formats, security headers, rate-limit/retry semantics, and forwarding rules as relevant. Define ownership and precedence: gateways may set edge-specific headers, services own domain validators and cache semantics, and untrusted client-supplied internal headers must be stripped or overwritten. Enforce with shared middleware, contract tests, conformance checks, and dashboards for violations.

---

### 10. Content, Encoding & Compression

**Q10.1 [J] — Media types**

**What is a media type?**

**Answer**

A media type identifies the format of a representation, usually as `type/subtype` with optional parameters, such as `application/json` or `text/html; charset=utf-8`. It helps the recipient choose a parser. A server should emit the correct type and avoid content-sniffing ambiguities, especially for user-controlled files.

**Q10.2 [M] — Character encoding**

**What is character encoding, and what is UTF-8?**

**Answer**

A character encoding maps characters or code points to bytes. UTF-8 is a variable-width encoding for Unicode, using one to four bytes per code point and preserving ASCII byte values. JSON exchanged over the web is expected to use UTF-8. A byte length is not the same as a character count; this matters for `Content-Length`, validation, and truncation.

**Q10.3 [M] — JSON limitations**

**What is JSON, and what limitations should API designers understand?**

**Answer**

JSON represents objects, arrays, strings, numbers, booleans, and null. It has no native date, binary, decimal, reference, or schema semantics; conventions must define dates and numeric ranges. Large integers can exceed JavaScript's exact integer range, duplicate object member handling can vary, and untrusted JSON must be size-limited and validated. Parsing does not replace authorization or business validation.

**Q10.4 [M] — Form data versus JSON**

**What is form data, and when is it preferable to JSON?**

**Answer**

`application/x-www-form-urlencoded` represents key/value form fields and percent-encodes values. `multipart/form-data` uses boundaries to carry fields and files. JSON is well suited to structured API objects. Multipart is generally useful for file upload, but server code should stream large files and enforce size, type, count, and resource limits rather than buffer arbitrary uploads into memory.

**Q10.5 [S] — Content-Length**

**What is `Content-Length`, and what happens if it is wrong?**

**Answer**

It gives the number of message-body octets for applicable HTTP framing. A length smaller or larger than the actual body can cause truncation, connection desynchronization, or request-smuggling vulnerabilities when intermediaries disagree. HTTP/2 and HTTP/3 use their own framing, but inconsistent length metadata is still invalid and should be rejected where specified. Generate it from the actual bytes or let the client/server library frame the message.

**Q10.6 [S] — Chunked transfer coding**

**What is chunked transfer encoding, and when is it used?**

**Answer**

In HTTP/1.1, `Transfer-Encoding: chunked` frames a body as chunks terminated by a final zero-length chunk, allowing transmission without a precomputed content length. It is message transfer framing, not compression. HTTP/2 and HTTP/3 do not use HTTP/1.1 chunked transfer coding; they have native frame-based streams. Proxies must translate framing correctly and reject ambiguous combinations such as conflicting `Content-Length` and `Transfer-Encoding` rather than forward them inconsistently.

**Q10.7 [S] — gzip and Brotli**

**What are gzip and Brotli, and how is compression negotiated?**

**Answer**

Both are content-coding algorithms that reduce payload size; Brotli often compresses web text more effectively, but CPU cost and compatibility depend on content and implementation. The client advertises supported codings in `Accept-Encoding`; the response uses `Content-Encoding` and should use `Vary: Accept-Encoding` when a cacheable representation changes based on negotiation. Do not compress data already compressed or small enough that framing overhead dominates.

**Q10.8 [S] (Scenario) — Compression missing behind proxy**

**A response is compressed locally but not through a reverse proxy. What should you inspect?**

**Answer**

Check the client's `Accept-Encoding`, origin compression configuration, proxy settings for compression/decompression, upstream and downstream headers, response content type and size thresholds, and whether the proxy buffers or transforms the body. The proxy might remove `Accept-Encoding`, decompress responses, recompress them, or bypass compression for an excluded MIME type. Compare wire-level response headers and compressed byte size end to end; avoid assuming the application middleware is at fault simply because the browser receives an uncompressed response.

**Q10.9 [S] (Scenario) — Compression, CPU, and secrets**

**Compression improves bandwidth but increases CPU and may expose secrets through a side channel. What should change?**

**Answer**

Benchmark CPU, bytes, latency, and concurrency under representative content; tune compression level, minimum body size, and which MIME types are compressed. For secrets, assess BREACH-like risks where attacker-controlled text and secret-dependent data share a compressed response whose length can be observed repeatedly. Mitigate by avoiding secret reflection, separating secrets from attacker-controlled content, reducing compression in affected response contexts, applying appropriate response design and rate controls, and evaluating the actual threat model. TLS alone does not hide ciphertext length.

**Q10.10 [S] (Scenario) — Buffering a large download**

**A large download causes memory growth because multiple pipeline layers buffer the entire body. Where should streaming be enabled?**

**Answer**

Stream at the data source, application response, reverse proxy, and client. In ASP.NET Core, avoid materializing the full file as a byte array when it can be streamed from storage; propagate cancellation and dispose streams correctly. Verify that the gateway/CDN has response buffering disabled where streaming is required, and account for compression, checksums, retries, and range requests. Test memory under concurrent downloads; streaming reduces per-request body memory but does not eliminate buffers, socket limits, or the need for backpressure.

**Q10.11 [L] — Compression policy**

**How would you set compression standards across a platform?**

**Answer**

Define supported codings, MIME types, minimum size, level/CPU trade-offs, proxy ownership, `Vary` behavior, and exclusions for already-compressed media or security-sensitive mixed content. Benchmark at realistic traffic and check that caches do not mix variants. Provide safe defaults, service-specific exceptions with an owner, and dashboards for compression ratio, CPU, errors, and tail latency.

---

### 11. Cookies & Session Security

**Q11.1 [J] — Cookies versus browser storage**

**What is a cookie, and how does it differ from browser storage?**

**Answer**

Cookies are small name/value pairs that the browser can attach automatically to matching HTTP requests according to domain, path, expiry, Secure, and SameSite rules. `localStorage`, `sessionStorage`, and IndexedDB are browser APIs generally read by scripts for the current origin and are not automatically sent as HTTP headers. Automatic cookie attachment is useful for sessions but creates CSRF risk; script-readable storage increases token exposure under XSS.

**Q11.2 [M] — Domain and Path**

**What do cookie `Domain` and `Path` control?**

**Answer**

`Domain` controls which hosts may receive a cookie; omitting it produces a host-only cookie. `Path` limits which URL paths trigger sending the cookie, but it is not a strong security boundary. Share cookies across subdomains only when necessary; broader domains increase the impact of a compromised sibling subdomain.

**Q11.3 [M] — Secure**

**What does the `Secure` cookie attribute do?**

**Answer**

The browser sends a Secure cookie only over secure transport (normally HTTPS, with localhost-related exceptions in some browsers). It protects against sending the cookie over cleartext HTTP but does not stop script access, server-side logging, or theft after endpoint compromise. Use it for session cookies in production.

**Q11.4 [M] — HttpOnly**

**What does `HttpOnly` do?**

**Answer**

It prevents ordinary JavaScript APIs such as `document.cookie` from reading the cookie. The browser still attaches the cookie to eligible requests, so HttpOnly mitigates cookie exfiltration by XSS but does not prevent XSS from making authenticated requests as the user. Combine it with output encoding, CSP, CSRF defenses, secure session design, and authorization.

**Q11.5 [S] — SameSite**

**What does `SameSite` do, and how do Lax, Strict, and None differ?**

**Answer**

SameSite controls whether a cookie is sent in cross-site request contexts. `Strict` is restrictive and usually excludes cookies on cross-site navigations; `Lax` allows cookies in many same-site contexts and top-level safe navigations from another site; `None` permits cross-site sending and requires `Secure` in modern browsers. Browser behavior and third-party-cookie restrictions can affect embedded flows, so set attributes explicitly and test the actual identity-provider callback pattern.

**Q11.6 [S] — Session versus persistent cookie**

**What is a session cookie versus a persistent cookie?**

**Answer**

A session cookie has no explicit `Expires` or `Max-Age` and is generally removed when the browser session ends, although session restoration can preserve it. A persistent cookie has an expiry or maximum age. Browser persistence is not an authentication session policy: the server should enforce absolute and idle session expiry independently.

**Q11.7 [S] (Scenario) — Cookie works locally only**

**Cookies work on localhost but disappear in production. What do you inspect?**

**Answer**

Inspect the `Set-Cookie` response in browser DevTools and the browser's rejection reason. Check HTTPS and Secure, SameSite, cookie Domain/Path, public hostname versus internal hostname, expiration, duplicate cookie names, reverse-proxy scheme forwarding, and whether the browser context is cross-site. Localhost often receives special treatment and may not reproduce production rules. Fix the underlying scheme/domain/SameSite mismatch rather than weakening cookie protection globally.

**Q11.8 [S] (Scenario) — Cross-site login callback loses cookie**

**Why can a cross-site authentication callback lose its correlation/session cookie, and how do you fix it?**

**Answer**

An identity flow may use a top-level GET callback or a cross-site POST, and SameSite behavior differs between them. `Lax` may allow a top-level safe navigation but block a cross-site POST; `None` generally requires Secure. Also verify exact callback host, Domain/Path, HTTPS termination and forwarded scheme, cookie expiration, state/correlation validation, and browser third-party restrictions. Set attributes specifically for the protocol's callback requirements and test across supported browsers; never remove CSRF/state validation to make login work. Browser rules are summarized in the [MDN Set-Cookie reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).

**Q11.9 [S] (Scenario) — Back button after logout**

**After logout, the Back button displays sensitive content. What cache behavior should change?**

**Answer**

The browser may restore a prior document from memory/back-forward cache or display a cached response. For highly sensitive authenticated responses, set appropriate `Cache-Control` such as `private, no-store` where the threat model justifies it, clear client-side sensitive state, and enforce authorization on every server request. `no-store` can affect back/forward cache optimizations, so apply it deliberately and test navigation behavior. Hiding a page client-side is not access control; a restored document must not enable new protected actions with a revoked session.

**Q11.10 [S] — CSRF**

**What is CSRF, how do cookies and SameSite affect it, and how does a CSRF token help?**

**Answer**

Cross-site request forgery exploits the browser's automatic inclusion of ambient credentials to induce an authenticated state-changing request. SameSite cookies reduce some cross-site sends but should not be the only defense where compatibility or threat model demands stronger controls. Anti-CSRF tokens bind a request to a value an attacking site cannot ordinarily read, and origin checks/Fetch Metadata can provide defense in depth. Validate tokens server-side and protect all relevant state-changing operations; CORS alone is not a CSRF defense.

**Q11.11 [S] — Session rotation**

**What is session rotation, and when should it occur?**

**Answer**

Session rotation replaces the session identifier to prevent an attacker from keeping a known pre-authentication or lower-privilege identifier after authentication or privilege elevation. Rotate after login, account/role changes, and other security-sensitive transitions; invalidate the old ID and avoid preserving attacker-controlled identifiers. Coordinate with concurrent tabs and session stores so rotation does not create confusing race conditions.

**Q11.12 [S] — Session revocation**

**How can sessions be revoked, and what makes revocation difficult?**

**Answer**

A server-side session store supports immediate deletion or revocation checks, at the cost of centralized availability and lookup overhead. Self-contained tokens are easy to validate locally but remain valid until expiry unless checked against a revocation list, version, introspection endpoint, or key policy. Refresh-token rotation and reuse detection can reduce replay risk. Define revocation latency, logout semantics across devices, cache propagation, and behavior during revocation-store outages.

**Q11.13 [L] — Production cookie policy**

**What cookie policy would you recommend for a production application?**

**Answer**

Use HTTPS and Secure by default; HttpOnly for session credentials; explicit SameSite chosen for the user flow; host-only scope and `Path=/` where possible; short and deliberate lifetimes; server-side expiry and rotation; no session secrets in URLs or browser-readable storage; narrow Domain sharing; and CSRF controls for cookie-authenticated state-changing actions. Consider the `__Host-` prefix when its constraints fit. Audit duplicate names, subdomain ownership, consent requirements, and all identity-provider redirects.

---

### 12. Caching: HTTP & CDN

**Q12.1 [J] — Why cache?**

**What is caching, and why does it matter?**

**Answer**

Caching stores prior results so later equivalent requests can be served with less latency, bandwidth, and origin work. It can occur in the browser, service worker, reverse proxy, CDN, application, or database. A cache is correct only if its key and freshness/validation rules distinguish requests whose responses differ. Cacheability must be designed alongside personalization, authorization, and consistency requirements.

**Q12.2 [M] — Browser versus shared cache**

**How does a browser cache differ from a shared cache?**

**Answer**

A private browser cache is associated with one user agent; a shared cache such as a CDN or proxy can serve a stored response to multiple users. Shared caching can dramatically increase hit rate but creates a greater privacy risk if personalized content is stored or cache keys omit relevant variation. `private` disallows shared-cache storage; it does not mean the response cannot be stored in a browser cache.

**Q12.3 [M] — Freshness versus validation**

**What are freshness and validation?**

**Answer**

A fresh response may be reused without contacting the origin until its freshness lifetime expires. A stale response may be revalidated with a validator such as ETag or Last-Modified. If unchanged, the origin returns 304 and the cache reuses its stored body; if changed, it returns a new representation. Revalidation saves bytes, but still incurs a network round trip.

**Q12.4 [S] — Cache-Control directives**

**Which Cache-Control directives should an engineer understand?**

**Answer**

`max-age` defines freshness for private caches; `s-maxage` overrides shared-cache freshness; `public` permits shared caching where otherwise restricted; `private` prohibits shared-cache storage; `no-cache` requires validation before reuse; `no-store` prohibits storage; `must-revalidate` restricts stale reuse; `immutable` can signal that a fresh resource will not change (support varies); and `stale-while-revalidate` permits a bounded stale response during revalidation where implemented. The absence of a directive does not universally mean “never cache.” See [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html) for the normative rules.

**Q12.5 [S] — max-age versus s-maxage**

**What is the difference between `max-age` and `s-maxage`?**

**Answer**

`max-age` sets freshness for caches generally; `s-maxage` applies to shared caches and overrides `max-age` there. This allows a response to have a short browser lifetime and longer CDN lifetime, but only when sharing is safe. Do not use longer shared freshness for personalized data merely to improve hit ratio.

**Q12.6 [S] — no-cache versus no-store**

**What is the difference between `no-cache` and `no-store`?**

**Answer**

`no-cache` means a response may be stored but must be validated before reuse. `no-store` says the response should not be stored by caches. `no-store` does not erase old entries already stored under the same URL. Choose directives based on the need to avoid persistence versus the need to always revalidate; use `private` too when the primary concern is shared-cache isolation.

**Q12.7 [S] — public versus private**

**What is the difference between `public` and `private`?**

**Answer**

`public` explicitly permits shared caches to store a response in circumstances where restrictions might otherwise apply. `private` tells shared caches not to store it. Neither directive alone establishes user authorization or invalidation semantics. Treat bearer-token or cookie-dependent responses as non-shareable unless an explicit, safe caching design proves otherwise.

**Q12.8 [S] — must-revalidate and stale-while-revalidate**

**What do `must-revalidate` and `stale-while-revalidate` do?**

**Answer**

`must-revalidate` restricts a cache from serving stale content once it becomes stale under the directive's conditions. `stale-while-revalidate=N` allows a cache to serve a stale response for a bounded period while asynchronously revalidating it, where supported. This improves availability and latency for content where bounded staleness is acceptable; it is not appropriate for authorization, account balances, or other decisions requiring immediate correctness.

**Q12.9 [S] — Strong and weak ETags**

**How does a strong ETag differ from a weak ETag?**

**Answer**

A strong ETag identifies a representation byte-for-byte for relevant validation/range semantics. A weak ETag prefixed with `W/` indicates semantic equivalence even if bytes differ. Strong validators matter for byte ranges and precise representation comparison; weak validators can be useful when generated output varies in inconsequential ways. An ETag need not be a cryptographic hash, but it must remain consistent with the server's chosen validator semantics.

**Q12.10 [S] — Conditional requests**

**What is a conditional request, and how do `If-None-Match` and `If-Modified-Since` differ?**

**Answer**

A conditional request includes a validator or precondition to avoid transferring unchanged content or overwriting changed state. `If-None-Match` compares ETags and is generally preferred when both validators are available; `If-Modified-Since` uses a timestamp and has lower precision. GET/HEAD requests can receive 304 when the representation is unchanged. For writes, `If-Match` is commonly used to prevent lost updates and can fail with 412.

**Q12.11 [S] (Scenario) — CDN leaks personalized content**

**A CDN serves one user's private response to another. What likely failed and how do you fix it?**

**Answer**

Potential causes include a shared-cache policy applied to personalized content, a cache key that excludes the session/authorization dimension, an untrusted header used inconsistently for user selection, or cache-rule overrides that ignore origin headers. Immediately disable or bypass the unsafe cache path, purge affected entries, investigate scope using cache logs, and assess data exposure. Set `private` or `no-store` where appropriate; configure explicit cache behavior by route/content class; never use raw credentials as a casually exposed cache-key component. Add cross-user cache-isolation tests and configuration review gates.

- **How do you prevent recurrence?** Separate public immutable content from personalized routes, require an explicit allowlist for shared caching, test identity separation, alert on unexpected cache hits for authenticated responses, and validate edge configuration in deployment pipelines.

**Q12.12 [S] (Scenario) — 304 with incompatible stale data**

**An API returns 304 but the client displays stale incompatible content. What might be wrong?**

**Answer**

The ETag may not change when a representation changes, may be computed only from one underlying row while dependencies differ, or may not include the negotiated variant. The client may also associate a validator with the wrong cache key or ignore `Vary`. Ensure validators cover the selected representation and all relevant variant dimensions, verify cache-key construction, and test a content change that must invalidate the validator. A 304 does not contain a replacement body; the client reuses its previously stored representation.

**Q12.13 [S] (Scenario) — Stale static assets after rollback**

**Why can assets remain stale after rollback, and how do content-addressed names help?**

**Answer**

A browser/CDN can retain a URL whose contents changed between releases. If the name is immutable, a cached old response may be served after a rollback. Content-hashed filenames make different content use different URLs, allowing long freshness for assets while HTML/manifest references are revalidated. Publish assets before referencing them, deploy HTML last, keep old assets available while cached HTML may reference them, and avoid overwriting hashed objects.

**Q12.14 [S] (Scenario) — Edge cache serves stale authorization**

**How should edge caching be separated from authorization decisions?**

**Answer**

Do not share-cache user-specific authorization decisions or protected representations unless the authorization state is part of a rigorously designed, bounded, trustworthy cache key and staleness is acceptable. Prefer caching public or invariant data while evaluating authorization on each request, or use short-lived signed URLs/tokens with clear revocation behavior for specific delivery cases. Treat cache invalidation as part of the security model, not merely a performance setting.

**Q12.15 [S] — Cache poisoning**

**What is cache poisoning, and how can it be prevented?**

**Answer**

Cache poisoning occurs when an attacker causes a cache to store a response influenced by request data that later affects other users, often because the cache key omits a header or because origin and cache normalize requests differently. Minimize unkeyed inputs that influence output, validate Host and forwarding headers, align cache/origin normalization, separate authenticated routes, and test adversarial variations. Purging fixes existing entries but not the underlying key flaw.

**Q12.16 [S] — Cache stampede**

**What is a cache stampede, and how can it be prevented?**

**Answer**

When a popular cache entry expires, many requests simultaneously recompute it and overload the origin. Mitigations include request coalescing/single-flight, randomized TTL jitter, stale-while-revalidate, background refresh, bounded concurrency, and prewarming. Choose based on how stale the data may be and whether the cache is per-process or distributed; a local lock does not coalesce work across instances.

**Q12.17 [S] — Negative caching**

**What is negative caching in an HTTP/application cache, and when is it useful?**

**Answer**

A cache may temporarily store a not-found response or known absence to avoid repeated expensive misses, when the status and explicit policy permit it. Ensure the negative entry expires or is invalidated when the resource is created; otherwise newly created data appears missing. Negative caching is useful for high-volume lookups of nonexistent resources but can be harmful for frequently changing identifiers or authorization-sensitive responses.

**Q12.18 [L] (Scenario) — Global multi-tier cache**

**How would you design a caching strategy for a global application?**

**Answer**

Classify content by sensitivity, update rate, request variability, and acceptable staleness. Use content-hashed public assets for long edge/browser freshness; revalidate HTML and mutable public content; cache safe public API representations with correct validators and `Vary`; keep personalized responses private or uncacheable; and use application/data caches with explicit invalidation contracts. Add origin shielding, stampede protection, regional cache metrics, purge controls, and a rollback plan. Define cache keys before TTLs: a fast but incorrect cache is a correctness and security defect.

**Q12.19 [A] (Scenario) — Distributed invalidation**

**How do you handle cache invalidation across a distributed system without breaking correctness?**

**Answer**

Prefer immutable/versioned keys where possible. For mutable entities, publish invalidation events through a durable channel, make consumers idempotent, define maximum stale windows, and ensure deletion/update events survive failures. Use version tags or surrogate keys to purge related objects, and consider read-through validation when missing an invalidation is unacceptable. Distinguish eventual invalidation from hard correctness requirements; authorization should not depend on a purge message arriving on time. Monitor invalidation lag, replay failures, and stale-read incidents, and test region partitions and event loss.

---

## Part III — Browser Platform and Protocol Evolution

### 13. Browser Security

**Q13.1 [J] — Same-origin policy**

**What is the same-origin policy, and why does it exist?**

**Answer**

The same-origin policy restricts how a document or script from one origin can read data from another origin. It limits the ability of a malicious page to inspect a victim's authenticated data. It does not block all cross-origin requests: HTML forms, images, navigations, and other resource loads may still initiate requests, while CORS selectively permits script access to responses. Server authorization remains essential.

**Q13.2 [M] — CORS**

**What is CORS, and how does it work?**

**Answer**

Cross-Origin Resource Sharing is a browser-enforced protocol using response headers that allows JavaScript on one origin to access selected resources from another. The server returns `Access-Control-Allow-Origin` for an allowed origin, and may advertise methods, headers, and credentials. CORS controls browser access to the response; it does not authenticate the caller or prevent non-browser clients from sending requests. See the [MDN CORS guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) for browser behavior and credential rules.

**Q13.3 [M] — Preflight**

**What triggers a CORS preflight?**

**Answer**

For a cross-origin fetch, the browser sends an OPTIONS preflight when the request does not meet the CORS “simple request” conditions—for example, certain methods, non-safelisted request headers, or content types. The preflight asks whether the method and headers are allowed. Preflight is a browser decision, and not every cross-origin request is preflighted. Credentialed preflight requests themselves do not carry credentials under the standard Fetch behavior.

**Q13.4 [S] — CORS is not authorization**

**Why is CORS not authorization?**

**Answer**

CORS controls whether browser JavaScript can read a cross-origin response. It does not protect an API from command-line tools, backend callers, or attackers who can send requests independently. A simple cross-origin request can reach the server even when the browser prevents calling script from reading its response. Authenticate and authorize every protected operation, and use CSRF defenses for ambient credentials.

**Q13.5 [S] (Scenario) — Failed preflight**

**The API accepts the actual method, but the browser preflight fails. What response is incomplete?**

**Answer**

The OPTIONS response must permit the requesting origin and the intended method, plus any non-safelisted request headers. If the actual request uses credentials, the response policy must also allow credentials and specify the concrete origin rather than `*`. Check redirects on OPTIONS, gateway rules, middleware order, allowed header casing/values, and whether a cache has reused a response for the wrong Origin. Test the preflight itself in DevTools or with an explicit OPTIONS request, then verify browser enforcement.

**Q13.6 [S] — XSS versus CSRF**

**What is XSS, how does it differ from CSRF, and how do you prevent each?**

**Answer**

Cross-site scripting lets attacker-controlled script execute in a trusted origin, often through unsafe HTML insertion or injection. CSRF causes a victim's browser to make an authenticated action the victim did not intend, leveraging ambient credentials. Prevent XSS with contextual output encoding, safe DOM APIs, sanitization where rich HTML is intended, CSP/Trusted Types, and secure dependency practices. Prevent CSRF with tokens, SameSite policy, Origin/Fetch Metadata checks, and re-authentication for high-risk actions. HttpOnly cookies limit token reading but do not stop XSS from issuing authenticated requests.

**Q13.7 [S] — Content Security Policy**

**What is CSP, and what is a common misconfiguration?**

**Answer**

Content Security Policy tells browsers which script, style, image, connection, frame, and other sources are permitted. A strong script policy uses nonces or hashes and avoids broad `unsafe-inline`/`unsafe-eval` allowances where feasible. Common failures include allowing every source with `*`, leaving unsafe-inline enabled, generating a nonce that is reusable across responses, or deploying a report-only policy but assuming it blocks violations. Start in report-only mode when necessary, review violations, then enforce incrementally.

**Q13.8 [S] — Subresource Integrity**

**What is Subresource Integrity, and when would you use it?**

**Answer**

SRI lets the browser verify a fetched script or stylesheet against a cryptographic hash specified in the element's `integrity` attribute. It can protect static cross-origin dependencies against unexpected content changes, subject to CORS requirements and update practices. The hash must be updated intentionally when content changes; it does not replace vendor review, CSP, or dependency pinning.

**Q13.9 [S] — Mixed content**

**What is mixed content, and why is it dangerous?**

**Answer**

Mixed content occurs when a secure HTTPS page loads or communicates with insecure HTTP resources. Active content such as scripts can undermine page integrity; browsers block or upgrade some mixed content types, but behavior depends on resource category and browser. Serve all application resources over HTTPS, use secure redirect and HSTS policies, and avoid hard-coded HTTP URLs.

**Q13.10 [S] — Clickjacking**

**What is clickjacking, and how is it prevented?**

**Answer**

Clickjacking tricks a user into interacting with a framed page, often by overlaying invisible or misleading UI. Use CSP `frame-ancestors` to define permitted embedding and `X-Frame-Options` for legacy compatibility; choose the policy based on legitimate framing needs. Important actions may also need explicit confirmation and anti-CSRF protection.

**Q13.11 [S] — Trusted Types**

**What are Trusted Types, and what problem do they address?**

**Answer**

Trusted Types can restrict assignment to dangerous DOM injection sinks (such as `innerHTML`) so code must pass values created by an approved policy. They help large applications prevent accidental unsafe string-to-DOM flows and complement CSP. They do not sanitize automatically: the policy itself must be safe, and unsupported browsers need defense in depth.

**Q13.12 [S] — CORP, COOP, and COEP**

**What do Cross-Origin Resource Policy, Cross-Origin Opener Policy, and Cross-Origin Embedder Policy do?**

**Answer**

CORP lets a resource owner restrict cross-origin no-CORS embedding of that resource. COOP separates a document's browsing-context group from cross-origin opener relationships, reducing cross-origin interactions. COEP requires a document to opt into controlled loading of cross-origin resources, often using CORS or CORP. Together, compatible COOP/COEP settings can enable cross-origin isolation for features such as `SharedArrayBuffer`, but they can break third-party embeds, popups, and resources that do not provide the needed headers.

**Q13.13 [S] — Fetch Metadata**

**What are Fetch Metadata headers, and how can they help defend against cross-site attacks?**

**Answer**

Headers such as `Sec-Fetch-Site`, `Sec-Fetch-Mode`, `Sec-Fetch-Dest`, and `Sec-Fetch-User` describe the context of a browser request. A server can reject suspicious cross-site state-changing requests or limit which request contexts may access sensitive endpoints. Use these headers as defense in depth with CSRF tokens and authorization; clients outside browsers can forge them, and older clients may omit them.

**Q13.14 [L] — Standard browser security headers**

**Which security headers would you standardize across a platform?**

**Answer**

A baseline may include HSTS, CSP, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, clickjacking control (`frame-ancestors` and/or X-Frame-Options), and a restrictive Permissions Policy. Add CORP/COOP/COEP and cache policy when requirements justify them. Header policy should vary by application behavior: a strict CSP that breaks an application without a migration plan is not a useful platform standard. Test in report-only/canary stages, measure violations, and give teams a controlled exception process.

**Q13.15 [A] (Scenario) — Security policy across many teams**

**How do you enforce browser security across many teams while allowing local improvements?**

**Answer**

Define a secure default baseline and risk-based policy tiers, offer shared middleware/build tooling, validate response headers in integration tests and continuous scans, and expose violation metrics. Use report-only rollout and migration windows for policies that can break legitimate functionality. Exceptions should be time-bounded, owned, and reviewed. Keep security policy separate from business behavior when possible, but allow narrowly justified application-specific CSP sources or framing requirements.

---

### 14. Browser Storage & Service Workers

**Q14.1 [M] — Browser storage choices**

**How do cookies, `localStorage`, `sessionStorage`, and IndexedDB differ?**

**Answer**

Cookies are automatically included with matching HTTP requests and have attributes for transport and cross-site behavior. `localStorage` persists key/value strings for an origin across sessions; `sessionStorage` is scoped to a tab/page session; IndexedDB is an asynchronous database for larger structured data and transactions. Use cookies for appropriately protected server sessions, local/session storage for non-sensitive UI preferences, and IndexedDB for offline datasets or structured client state. Storage quotas, eviction, private-browsing behavior, and partitioning vary by browser.

- **When would you use each?** Use a Secure, HttpOnly cookie for a session identifier; localStorage for a theme preference; sessionStorage for temporary tab-specific UI state; IndexedDB for offline drafts or substantial structured data. Do not put long-lived bearer tokens in script-readable storage without carefully assessing XSS exposure.

**Q14.2 [S] — Service Workers**

**What is a Service Worker, what can it do, and what are its limitations?**

**Answer**

A Service Worker is a script that can intercept eligible requests, manage offline responses and Cache Storage, receive certain events, and coordinate background behavior subject to browser support. It normally requires a secure context and has a lifecycle separate from a page; it may be terminated when idle and restarted for events. It is not a permanently running process, cannot bypass same-origin/security rules, and can serve stale or incompatible content if update and cache cleanup are poorly designed.

**Q14.3 [S] — Cache Storage versus HTTP cache**

**What is Cache Storage, and how does it differ from the HTTP cache?**

**Answer**

Cache Storage is an explicit JavaScript API, often used by service workers, where code selects keys and response objects. The HTTP cache is managed by browser HTTP caching semantics such as freshness and validators. A service worker can return a Cache Storage entry even when normal HTTP cache behavior would have revalidated it; therefore the application owns cache versioning, purge, and compatibility rules for service-worker caches.

**Q14.4 [S] (Scenario) — Incompatible service-worker cache**

**A service worker serves incompatible API data after an upgrade. How should activation and cache versioning work?**

**Answer**

Use versioned cache names and deliberate install/activate phases. Populate required assets before activating; during activation delete obsolete caches only when safe; account for old pages and new workers briefly coexisting; and design API schema changes to be backward compatible across the rollout window. Avoid blindly calling `skipWaiting`/`clientsClaim` if that can mix versions. Add a recovery path for cache corruption and test an upgrade with multiple tabs and offline state.

**Q14.5 [S] (Scenario) — XSS steals browser tokens**

**Would HttpOnly cookies and a Backend for Frontend reduce token theft, and what changes would you make?**

**Answer**

A Backend for Frontend (BFF) can keep OAuth access/refresh tokens server-side and expose only an HttpOnly session cookie to the browser. This reduces direct token exfiltration from `localStorage`, but XSS can still perform actions through the victim's live session. Protect the BFF session with Secure/SameSite settings, CSRF defenses where needed, short session lifetime, and server-side token storage/rotation. Also fix the XSS root cause and ensure the BFF cannot become an open proxy.

**Q14.6 [S] — Sensitive browser data**

**What data should not be stored in browser-accessible storage?**

**Answer**

Avoid long-lived bearer/refresh tokens, passwords, private keys, session secrets, and sensitive personal or regulated data unless a specific design demonstrates a compelling need and appropriate controls. Any script executing in the origin may access script-readable storage. Encrypting data with a key also available to the same script usually does not solve XSS theft. Prefer server-side storage and minimize retention.

**Q14.7 [S] — Offline consistency**

**What is offline consistency, and how would you resolve conflicting offline edits?**

**Answer**

Offline clients can make local changes without seeing other writers' updates. On reconnection, the system needs version identifiers, conflict detection, and a policy: last-write-wins (simple but can lose edits), field-level merge, operational transforms/CRDTs for suitable data, or user-assisted resolution. Make writes idempotent, preserve an operation log when needed, and never treat client timestamps as a reliable global order without a clock/consistency model.

**Q14.8 [L] — Storage policy**

**What is a sensible storage policy for a production browser app?**

**Answer**

Classify data by sensitivity and lifetime, minimize stored secrets, use HttpOnly cookies for server-managed sessions where appropriate, encrypt server-side sensitive state, version and expire offline caches, handle logout and account switching, test eviction/recovery, and document how service workers update. Provide a clear cache reset path and avoid assuming that browser storage is durable or isolated from XSS.

---

### 15. HTTP Versions: 1.1, 2 & 3

**Q15.1 [J] — HTTP request-response model**

**What is HTTP?**

**Answer**

HTTP is an application protocol for exchanging requests and responses with defined methods, status codes, fields, and representation semantics. It is stateless at the protocol level, although applications can implement sessions using cookies, tokens, or server-side state. HTTP/1.1, HTTP/2, and HTTP/3 share core semantics while differing in framing and transport.

**Q15.2 [M] — HTTP/1.1 persistent connections**

**What is HTTP/1.1, and what are persistent connections?**

**Answer**

HTTP/1.1 commonly reuses a TCP connection for multiple requests/responses, reducing connection setup overhead. Responses on one connection remain ordered, and clients commonly use multiple connections for parallel fetches. Correct message framing is crucial because HTTP/1.1 is a byte stream. The `Connection` header has hop-by-hop semantics and is not used as an ordinary end-to-end application header.

**Q15.3 [M] — HTTP/2 multiplexing and header compression**

**What is HTTP/2, and how does multiplexing work?**

**Answer**

HTTP/2 maps multiple concurrent streams onto one connection using frames, permitting interleaving of request and response data. HPACK compresses header fields using a static/dynamic table and Huffman coding where applicable, reducing repeated metadata. Multiplexing reduces the need for many TCP connections but does not remove TCP-level loss blocking. Header compression state must be handled correctly and is distinct from body compression.

**Q15.4 [S] — HTTP/3 and QUIC**

**What is HTTP/3, and why does it use QUIC instead of TCP?**

**Answer**

HTTP/3 maps HTTP semantics onto QUIC streams. QUIC integrates TLS 1.3, provides reliable streams, congestion control, and connection migration while avoiding TCP's single ordered byte stream across independent HTTP streams. It still experiences congestion and retransmission delay for lost data affecting a stream, and UDP may be blocked or shaped by some networks. HTTP/3 is not simply HTTP/2 frames sent over UDP; see [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114.html) and [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000.html).

**Q15.5 [S] — Head-of-line blocking by version**

**How does HTTP/2 address head-of-line blocking, and what remains?**

**Answer**

HTTP/2 prevents an application-level delayed response from forcing later streams to wait behind its complete response; frames from streams can interleave. Yet TCP delivers one ordered byte stream, so loss of a TCP segment can delay bytes from multiple streams on that connection. HTTP/3 uses independent QUIC streams, reducing cross-stream transport HOL blocking, although streams still compete for shared congestion capacity.

**Q15.6 [S] (Scenario) — HTTP/2 packet loss**

**HTTP/2 multiplexes requests over one connection, but packet loss increases latency for every request on it. Would more connections or HTTP/3 help?**

**Answer**

First confirm loss, retransmissions, and whether latency tracks one TCP connection. A limited number of parallel TCP connections can reduce shared HOL exposure but increases socket, congestion, and server costs and may worsen fairness. HTTP/3 can isolate stream delivery from loss on unrelated streams, but requires client/server/edge support and allowed UDP paths. Measure by network/region, test fallback, and compare end-to-end p95/p99 under actual loss rather than assuming protocol upgrade always wins.

**Q15.7 [S] — Version negotiation**

**How is HTTP version negotiation performed, and what role does ALPN play?**

**Answer**

For HTTPS over TCP, TLS ALPN commonly negotiates HTTP/1.1 or HTTP/2. HTTP/3 is advertised/discovered using mechanisms such as `Alt-Svc` and is negotiated over QUIC with its TLS integration. Clients can fall back when HTTP/3 is blocked or unavailable. Proxies may terminate one protocol and use another upstream, so a browser's HTTP/3 connection does not mean the origin itself speaks HTTP/3.

**Q15.8 [S] — HTTP/2 versus HTTP/3 operations**

**What are operational trade-offs between HTTP/2 and HTTP/3?**

**Answer**

HTTP/2 works over TCP and is supported by mature network tooling and many proxies. HTTP/3 can improve performance on lossy/mobile paths and support connection migration, but needs UDP reachability, compatible edge infrastructure, different observability and debugging, and capacity planning for a separate transport. Evaluate measured user benefit, network support, security review, provider cost, and fallback health.

**Q15.9 [L] — Requiring protocol versions**

**When would you require HTTP/2 or HTTP/3 across a platform?**

**Answer**

Set requirements from client compatibility, security policy, performance evidence, and infrastructure capability. Requiring a version globally can exclude legacy clients or fail on restrictive networks; application correctness should not rely on transport-specific ordering beyond the protocol contract. Prefer broad support and safe negotiation unless a protocol feature is a genuine requirement, and monitor negotiated versions and fallback rates.

---

### 16. Intermediaries: Proxies, Load Balancers, Gateways & CDNs

**Q16.1 [J] — Forward and reverse proxies**

**What is a proxy, and how do forward and reverse proxies differ?**

**Answer**

A forward proxy acts on behalf of clients going to external destinations, often for egress control or privacy. A reverse proxy sits in front of servers and accepts client traffic on their behalf, commonly providing TLS termination, routing, load balancing, caching, and security controls. Both can alter headers and create separate connection legs, so each trust boundary must be explicit.

**Q16.2 [M] — Load balancer versus reverse proxy**

**What is a load balancer, and how does it differ from a reverse proxy?**

**Answer**

A load balancer distributes connections or requests across backend instances according to health and policy. A reverse proxy is a broader role that forwards client requests and can perform additional HTTP functions. A product may do both. Layer 4 balancers generally operate on transport flows; Layer 7 balancers understand HTTP and can route by host/path/header, apply policies, and manage protocol translation.

**Q16.3 [M] — API Gateway**

**What is an API Gateway, and what should it do?**

**Answer**

An API gateway is an API-facing entry point that can centralize routing, authentication integration, quotas, transformations, versioning, and observability. It should not absorb all domain logic or become a hidden bottleneck. Keep authorization responsibilities clear, avoid duplicating conflicting retries/timeouts across layers, and ensure gateway policy failure modes are understood.

**Q16.4 [M] — CDN**

**What is a CDN, and what can it cache?**

**Answer**

A content delivery network serves content from edge locations closer to users, reducing latency and origin load. It commonly caches static assets and can cache public API or dynamic responses when cache keys and freshness policies are safe. Personalized responses should not be shared-cached by default. A CDN may also provide WAF, TLS, routing, compression, and DDoS capabilities, but those features depend on the provider and configuration.

**Q16.5 [S] — WAF**

**What is a Web Application Firewall, and what does it protect against?**

**Answer**

A WAF inspects HTTP traffic using managed or custom rules to identify suspicious patterns such as injection attempts, protocol anomalies, bots, or known exploit signatures. It is defense in depth, not proof that an application is secure. False positives, rule bypasses, payload limits, and encrypted paths matter; maintain application-level validation and logging and use staged rollout for new rules.

**Q16.6 [S] — Layer 4 versus Layer 7 load balancing**

**When would you use Layer 4 versus Layer 7 balancing?**

**Answer**

Layer 4 balancing operates primarily on TCP/UDP flows and is useful for protocol-agnostic forwarding, high-throughput pass-through, or preserving end-to-end TLS. Layer 7 balancing understands HTTP semantics and can route by hostname/path, terminate TLS, inspect headers, and enforce HTTP policies. Layer 7 provides richer control but adds parsing, resource use, protocol compatibility, and another termination/trust point.

**Q16.7 [S] — Sticky sessions**

**What are sticky sessions, and why can they be problematic?**

**Answer**

Sticky sessions route one client repeatedly to the same backend, often by a cookie or source address. They can help legacy in-memory state but create uneven load, reduce resilience, and complicate failover. Prefer external/shared session state or stateless application design where feasible; if affinity is required, measure skew and define behavior when an instance disappears.

**Q16.8 [S] — Connection draining**

**What is connection draining, and why does it matter during deployment?**

**Answer**

Draining removes an instance from new traffic while allowing existing requests/connections to finish for a bounded grace period. It must coordinate readiness, load-balancer health, server shutdown, long requests, WebSockets, and the orchestrator's termination deadline. If the grace period is too short, requests reset; if too long, rollouts and capacity recovery slow down.

**Q16.9 [S] (Scenario) — Resets during deployment**

**Clients receive connection resets during deployment. How should draining and shutdown coordinate?**

**Answer**

Make the instance unready before shutdown so new requests stop arriving, signal the load balancer to drain, and allow active requests their configured grace period. The application should stop accepting new work, propagate cancellation appropriately, flush critical output, and close persistent connections according to protocol support. Compare reset timestamps with readiness removal, termination signals, proxy connection timeout, and orchestration grace periods; test long requests and WebSockets under rolling deployment.

**Q16.10 [S] — Forwarded headers**

**What are forwarded headers, and what trust risks exist?**

**Answer**

Headers such as `Forwarded`, `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` convey information about the original client connection as proxies forward a request. A caller can forge these unless the edge strips/overwrites them and the origin trusts only known proxy hops. Incorrectly trusting them can bypass IP-based controls, generate poisoned links, or cause HTTPS redirect loops.

**Q16.11 [S] — X-Forwarded-For versus Forwarded**

**What is the practical difference between `X-Forwarded-For` and `Forwarded`?**

**Answer**

`Forwarded` is standardized syntax with parameters, while X-Forwarded headers are widespread conventions. Both may contain multiple proxy values, but formats and sanitization differ. Parsing must follow the actual proxy chain and trust boundary; never just take the leftmost or rightmost address without knowing which proxies append or replace values.

**Q16.12 [S] (Scenario) — Spoofed client IP**

**A client can spoof its forwarded IP header. Where should it be sanitized?**

**Answer**

At the trusted ingress, remove client-supplied forwarding fields and generate a trusted chain based on the observed connection. Restrict origin connectivity so callers cannot bypass the ingress, then configure the application to trust only known proxy addresses/networks and the expected number of hops. Verify with direct-origin requests and forged multi-value headers. IP-based security controls should include proxy-chain logic and should not be the only authorization factor.

**Q16.13 [S] (Scenario) — HTTPS redirect loop**

**An application behind a TLS-terminating proxy enters an HTTPS redirect loop. Why?**

**Answer**

The proxy receives HTTPS but forwards HTTP to the application. If the application does not process a trusted forwarded scheme, it sees the request as HTTP and redirects to HTTPS; the proxy repeats the same internal HTTP forwarding, causing a loop. Configure the proxy to set `X-Forwarded-Proto`, enable forwarded-header middleware before redirect/HSTS middleware, and trust only known proxies. Validate that direct untrusted clients cannot spoof the scheme header.

**Q16.14 [S] (Scenario) — Internal hostname in generated links**

**How do you fix generated URLs that expose an internal hostname?**

**Answer**

Check whether the edge overwrites or forwards the public Host, whether `X-Forwarded-Host` is emitted, and whether the application is configured to trust it from the proxy. Prefer an explicit canonical public origin for security-sensitive link generation when the environment permits. Allowlist hostnames and test password reset, OAuth redirect, email links, and absolute URLs; never trust an arbitrary Host header.

**Q16.15 [S] (Scenario) — WebSocket disconnects every minute**

**What would you inspect when a WebSocket disconnects every minute in production?**

**Answer**

Compare load balancer, CDN, NAT, and proxy idle timeout settings with application heartbeat cadence. Inspect ping/pong behavior, intermediary support for WebSocket upgrade or HTTP/2 extended CONNECT where relevant, server keep-alive policy, connection lifetime limits, and network resets. Choose heartbeat intervals shorter than the smallest relevant idle timeout with margin, handle failed pongs, and ensure reconnect/resume semantics are safe. Do not simply disable all timeouts; stale connections need eventual cleanup.

**Q16.16 [S] (Scenario) — Streaming becomes buffered**

**A streaming endpoint works in Kestrel but arrives as one response through a gateway. What might be wrong?**

**Answer**

A reverse proxy, gateway, CDN, middleware, compression layer, or application handler may buffer the whole response before forwarding it. Inspect proxy buffering configuration, flush behavior, response compression, `Content-Length` generation, and any transformation requiring complete content. Use a streaming-compatible configuration and verify with a client that records incremental arrival, not merely total duration. Ensure backpressure and cancellation remain effective.

**Q16.17 [L] (Scenario) — Global edge architecture**

**How would you design an edge architecture for a global application?**

**Answer**

Place DNS/global steering, DDoS controls, WAF, TLS, and CDN caching at the edge according to need; use regional load balancing and health checks to reach stateless origins; and keep authorization/business rules in a well-defined trust boundary. Separate static, public, and personalized routes. Define origin access restrictions, certificate rotation, cache purge, failover behavior, logs/traces, provider outage procedures, and cost/egress budgets. Keep the design testable rather than scattering policy across multiple opaque layers.

**Q16.18 [A] — Choose LB, gateway, CDN, WAF**

**How do you choose between a load balancer, API gateway, CDN, and WAF?**

**Answer**

Choose each for a distinct need: load balancer for distribution and health; API gateway for API-specific routing and policy; CDN for edge delivery and safe caching; WAF for HTTP threat filtering. They can compose, but assign ownership of TLS, retries, timeouts, auth checks, cache rules, rate limits, and request IDs to avoid contradictory behavior. Decide placement using latency, trust boundaries, threat model, protocol needs, provider capability, operational complexity, and cost.

---

### 17. Real-Time Communication

**Q17.1 [M] — Polling**

**What is polling, and what are its limitations?**

**Answer**

Polling sends requests at fixed intervals to check for updates. It is simple and robust but introduces detection delay and repeated request overhead even when nothing changes. Tune intervals according to freshness needs, use conditional requests/backoff, and avoid synchronized polling from large client populations.

**Q17.2 [M] — Long polling**

**What is long polling, and how does it differ from polling?**

**Answer**

In long polling, the server holds a request until an event or timeout, then responds; the client opens the next request. This reduces empty polling traffic but consumes connection and server resources and can face intermediary timeouts. It remains useful where simpler HTTP infrastructure matters more than the most efficient streaming model.

**Q17.3 [S] — Server-Sent Events**

**What is SSE, and when is it a good fit?**

**Answer**

Server-Sent Events provide a unidirectional server-to-browser event stream over HTTP using `text/event-stream`, with browser reconnection behavior and event IDs. SSE fits notifications, progress updates, and dashboards when the client does not need a bidirectional socket. Check proxy buffering, connection limits, heartbeat behavior, authentication, and replay/`Last-Event-ID` semantics. It is text-oriented and browser EventSource has constraints compared with a general WebSocket client.

**Q17.4 [S] — WebSockets**

**What is a WebSocket, and how does it differ from ordinary HTTP request/response?**

**Answer**

WebSocket begins with an HTTP-based handshake (details vary by HTTP version and extensions) and then provides framed, bidirectional messages on a persistent connection. It suits interactive features requiring low-latency two-way communication. The application must design heartbeat, authorization refresh, message size limits, ordering, duplicate handling, reconnect, and backpressure. WebSockets do not automatically provide durable delivery or global broadcast.

**Q17.5 [S] — HTTP streaming**

**What is HTTP streaming, and how does it work?**

**Answer**

HTTP streaming sends a response incrementally rather than waiting to build the complete body. Applications can use chunked HTTP/1.1 responses or native HTTP/2/3 data frames; formats include SSE, NDJSON, and streamed file content. Gateways, compression, and clients may buffer, so validate incremental delivery end to end. Define framing and error signaling because a stream may terminate after partial content.

**Q17.6 [S] (Scenario) — WebSockets for every update**

**A team wants WebSockets for every live update. Which requirements justify them, and what alternatives fit one-way updates?**

**Answer**

Choose WebSockets when clients need frequent bidirectional messages, low latency, custom framing, or interactive session behavior. For server-only updates, SSE can be simpler; for low-frequency updates, polling or long polling may suffice. Consider expected connections, messages per second, broadcast topology, reconnect spikes, ordering, authorization expiry, fallback, and operational expertise. The simplest mechanism meeting freshness and interaction needs is usually preferable.

**Q17.7 [S] — Heartbeats**

**How do heartbeats work, and why are they needed?**

**Answer**

Heartbeats detect broken or idle connections and may keep intermediary state alive. WebSocket defines ping/pong control frames; an application protocol may also use heartbeats. Set intervals below the shortest relevant idle timeout, bound heartbeat overhead at scale, and close connections when liveness checks fail. A heartbeat proves recent protocol-level reachability, not that all backend dependencies are healthy.

**Q17.8 [S] — Reconnection and resume tokens**

**How should reconnect and resume work?**

**Answer**

Reconnect with exponential backoff and jitter to avoid thundering herds, refresh credentials when necessary, and use a cursor/resume token to request events after the last committed event. Resume tokens should be opaque or integrity-protected and scoped to the user/stream. The server must define retention expiry and behavior when a gap cannot be replayed; the client may need a full resynchronization.

**Q17.9 [S] — Ordering and duplicates**

**How do you handle message ordering and duplicate delivery?**

**Answer**

Define ordering scope—per connection, entity, partition, or global—and assign sequence numbers where needed. Reconnects and retries can produce duplicates; consumers should use stable message IDs and idempotent processing. Global ordering across regions is expensive and may conflict with availability, so do not promise it without a concrete sequencing/consensus strategy. Detect gaps and define replay or resync behavior.

**Q17.10 [S] (Scenario) — Millions of connections during regional shift**

**How should millions of WebSocket connections survive regional traffic shifts?**

**Answer**

Treat each established connection as state tied to one serving region; DNS change alone cannot migrate it. Capacity-plan for reconnect bursts, add jitter/backoff, use geographically distributed frontends, and keep subscriptions/session state external or reconstructible. During planned shifts, stop new connections on the old region and drain existing connections with a grace period. For unplanned failure, clients reconnect elsewhere and resume from durable cursors; message ordering and duplicate delivery must be explicitly handled.

**Q17.11 [L] (Scenario) — SSE, WebSockets, or gRPC**

**How would you choose between SSE, WebSockets, and gRPC for real-time communication?**

**Answer**

Use SSE for server-to-browser streaming over ordinary HTTP, WebSockets for bidirectional browser/client messaging, and gRPC streaming for service-to-service contracts and generated typed APIs where client/runtime support fits. Compare directionality, browser support, binary framing, load-balancer behavior, per-connection scale, flow control, auth model, observability, and reconnect/replay requirements. gRPC-Web and gateways can bridge browser limitations but introduce constraints. Select from measured requirements rather than choosing the most feature-rich protocol by default.

---

## Part IV — Server Engineering and Operations

### 18. ASP.NET Core Networking

**Q18.1 [M] — Kestrel and reverse proxies**

**What is Kestrel, and why is it commonly placed behind a reverse proxy?**

**Answer**

Kestrel is ASP.NET Core's cross-platform web server. A reverse proxy or managed ingress may provide public TLS, load balancing, DDoS/WAF integration, certificate management, and central traffic policy. Kestrel can also be internet-facing when appropriately configured. When a proxy terminates TLS or rewrites paths, the application must know which external scheme, host, and client address are trustworthy.

**Q18.2 [S] — Trust forwarded headers**

**How should ASP.NET Core trust forwarded headers?**

**Answer**

Configure `ForwardedHeadersOptions` for the exact headers used and restrict accepted senders through `KnownProxies` or `KnownNetworks`, with a correct `ForwardLimit`. Run `UseForwardedHeaders` early, before middleware that uses scheme, host, or remote IP (including HTTPS redirection and authentication). The edge should sanitize inbound forwarding headers. Trusting every source allows clients to spoof IP/scheme/host and may compromise redirects, IP policies, or security logging.

- **What does the middleware do?** It updates `HttpContext.Connection.RemoteIpAddress`, `Request.Scheme`, and optionally `Request.Host`/`PathBase` from configured forwarded headers, while preserving prior values in `X-Original-*` as configured.
- **Why not trust all proxies?** A direct caller could send a forged `X-Forwarded-For: 127.0.0.1` or `X-Forwarded-Proto: https`, affecting access control, audit records, redirects, cookies, and generated URLs.

**Q18.3 [S] (Scenario) — Kestrel sees proxy IP**

**Kestrel logs the proxy IP instead of the client IP. How do you configure forwarded headers safely?**

**Answer**

First verify that the proxy emits the expected client-IP header and that the origin can only be reached through known paths. Configure `ForwardedHeaders.XForwardedFor` (and `XForwardedProto` if needed), add the actual proxy address/network to the trusted list, and set the hop limit based on the real chain. Put middleware before logging that records the canonical client IP and before authorization logic that depends on it. Verify with direct-origin attempts, forged headers, and a real request through each proxy chain.

**Q18.4 [S] — HTTPS redirection and HSTS**

**How do HTTPS redirection and HSTS work, and what are the risks of enabling HSTS too aggressively?**

**Answer**

HTTPS redirection sends an HTTP client to HTTPS. HSTS tells a browser to use HTTPS for future visits to the host for a specified period. In a TLS-terminating proxy setup, correct forwarded-scheme processing must occur before the redirect middleware or the app can loop. Enable HSTS in production only when HTTPS is consistently available; a long max-age, `includeSubDomains`, or preload commitment can make misconfigured subdomains inaccessible until policy expires or is removed from preload lists.

**Q18.5 [S] — Request-body limits**

**How do you limit request body size, and why does it matter?**

**Answer**

Set suitable limits at the CDN/gateway, server, framework endpoint, and multipart parser. Limits protect memory, disk, CPU, and downstream systems from oversized bodies and abuse. Choose per-route limits for uploads versus normal JSON APIs, return a clear 413 response, and ensure limits agree across layers so an upstream does not cut a request differently from the application. Also enforce streaming, timeouts, quotas, and file-type/content validation.

**Q18.6 [S] — ASP.NET Core response compression**

**How does response compression work in ASP.NET Core, and when should it be enabled?**

**Answer**

Response Compression Middleware compresses eligible response bodies based on client `Accept-Encoding`, configured providers, MIME types, and thresholds. Register the service and middleware and place it so that it sees the responses it should compress. Verify reverse-proxy behavior to avoid double compression or automatic decompression/recompression. Avoid compressing already compressed media and evaluate BREACH-like risks for secret-bearing responses mixed with attacker-controlled content.

**Q18.7 [S] — Output caching versus response caching**

**How does output caching differ from response caching?**

**Answer**

Response caching middleware follows HTTP caching semantics and request/response headers, while output caching stores server-generated endpoint output under an application-defined policy, including server-specific variation controls. Output caching can be more directly controlled by server policies but may cache data incorrectly if the cache key ignores user identity or relevant inputs. Neither feature should cache personalized or authorization-dependent output unless the design explicitly ensures isolation and invalidation.

**Q18.8 [S] (Scenario) — RequestAborted ignored**

**An action ignores `HttpContext.RequestAborted`, so costly work continues after clients disconnect. How should cancellation propagate?**

**Answer**

Pass the request cancellation token through repository, HTTP, database, and other async APIs that support cancellation. For example, accept a `CancellationToken` argument in the service method and pass `HttpContext.RequestAborted` to it. Do not treat cancellation as proof that an operation did not commit: writes may have completed before cancellation was observed, so use idempotency and transaction semantics where required. For work that must continue after the response, enqueue it durably rather than leaving it as an untracked request task.

**Q18.9 [S] (Scenario) — Uploads exhaust memory**

**Large uploads exhaust ASP.NET Core memory. What should change in request limits and the upload pipeline?**

**Answer**

Avoid binding the entire upload into memory or calling `ReadToEnd`/`ToArray` on large content. Stream the request body or multipart file sections, enforce body/file/field limits, write incrementally to controlled storage, and propagate cancellation. Align edge, Kestrel, multipart, and storage limits; use temporary-object lifecycle cleanup and malware/content validation as required. Test concurrent uploads and slow-client behavior to verify bounded memory and connections.

**Q18.10 [S] (Scenario) — Outbound calls exceed request budget**

**How should timeout layers be composed when outbound requests exceed the endpoint's total latency budget?**

**Answer**

Set an overall deadline for the incoming operation, then assign each downstream call a smaller bounded timeout that leaves time for response mapping and cleanup. Include connection establishment, response headers, body read, and cancellation semantics. Avoid a downstream timeout longer than the upstream's total deadline, which causes work to outlive the caller. Propagate cancellation and use bulkheads for dependencies that can stall. Do not mechanically set every timeout to the same number; budget based on critical path and measured distributions.

**Q18.11 [L] — Standard Kestrel deployment**

**What would you standardize for Kestrel behind a reverse proxy?**

**Answer**

Use explicit trusted forwarded-header settings; correct middleware order; consistent external host/scheme handling; request-size and timeout limits; graceful shutdown/readiness/draining; structured logs and trace propagation; TLS policy at the chosen termination point; and clear ownership of compression, caching, and rate limiting. Test redirect and authentication callbacks, not only simple GET endpoints. Keep direct origin access restricted if the proxy is intended to enforce security policy.

---

### 19. .NET HTTP Clients

**Q19.1 [M] — Reusing HttpClient**

**Why should `HttpClient` normally be reused, and what happens if it is not?**

**Answer**

`HttpClient` uses an underlying handler that owns connection pools. Creating and disposing a raw client/handler for every request loses pooling and may cause connection churn, port exhaustion, TLS overhead, and latency spikes. Reuse a long-lived client with an appropriate `SocketsHttpHandler.PooledConnectionLifetime`, or create short-lived clients through `IHttpClientFactory`, which pools handlers.

**Q19.2 [M] — IHttpClientFactory**

**What is `IHttpClientFactory`, and how does it manage handlers?**

**Answer**

`IHttpClientFactory` creates configured clients while pooling `HttpMessageHandler` instances so their connection pools can be reused and recycled. Named and typed clients centralize base addresses, timeouts, handlers, and policies. Disposing a client created by the factory is generally safe; the factory manages handler lifetimes. Be aware that handler pooling also means cookie containers may be shared within a pooled handler, making the factory a poor fit for some workflows that require isolated mutable cookies.

**Q19.3 [S] — Handler lifetime**

**What is handler lifetime, and why does it matter?**

**Answer**

The factory's handler lifetime determines when a handler is eligible for recycling. Recycled handlers allow new clients to build pools that can observe DNS changes; existing clients remain bound to their handler until no longer used. A lifetime that is too long may delay endpoint changes, while one too short can churn connections and increase handshake load. Configure and measure it based on service behavior rather than blindly applying one value globally.

**Q19.4 [S] — Connection pooling and DNS**

**How does connection pooling relate to DNS refresh in `HttpClient`?**

**Answer**

DNS resolution typically occurs when a new connection is established, not for every request. A long-lived pooled connection can continue using an old endpoint even after DNS changes. `SocketsHttpHandler.PooledConnectionLifetime` bounds how long a connection is reused before a new one is created; `IHttpClientFactory` handler lifetime is a different control. The right choice depends on DNS TTLs, endpoint change tolerance, load-balancer behavior, and connection churn.

**Q19.5 [S] (Scenario) — Obsolete endpoint after DNS change**

**A long-lived connection continues using an obsolete endpoint after DNS changes. What should be bounded?**

**Answer**

Bound the pooled connection lifetime or recycle handlers through `IHttpClientFactory` so new connections eventually resolve the new address. Do not set lifetimes so short that all traffic constantly reconnects. Account for long-running requests, DNS TTL/cache behavior, TLS/session resumption, and whether the old endpoint remains able to serve clients during transition. Test a controlled DNS/failover change and measure reconnection and error rates.

**Q19.6 [S] (Scenario) — Old address after failover**

**Requests keep using an old address after service failover. How do you fix it?**

**Answer**

Check whether the application has a long-lived handler, a connection pool with very long lifetime, a custom DNS cache, service-discovery caching, or a persistent connection to the old endpoint. Establish which layer owns endpoint selection. Bound pooled connection lifetime or refresh the handler/service-discovery client, verify the new DNS answer from the workload environment, and ensure the old instance drains gracefully. Shortening DNS TTL alone will not terminate an existing connection.

**Q19.7 [S] — Timeouts and cancellation**

**How do timeouts and cancellation differ in .NET HTTP requests?**

**Answer**

A timeout is a policy that ends an operation after a deadline; cancellation is a cooperative signal that asks the operation to stop. `HttpClient.Timeout` applies a broad timeout to an operation, while a `CancellationToken` can represent a request deadline or caller cancellation. Use explicit per-call cancellation/deadlines where needed, understand exception types and runtime behavior, and propagate cancellation through response-body reads. A timeout does not guarantee the remote server stopped processing.

**Q19.8 [S] — Streaming versus buffering**

**How do streaming and buffering differ in `HttpClient`?**

**Answer**

Buffering reads the content into memory before the caller processes it, which simplifies access but can increase memory proportional to payload and concurrency. `HttpCompletionOption.ResponseHeadersRead` allows the method to complete once headers arrive so the body can be consumed incrementally from the response stream. Dispose the response/stream, enforce body limits, and keep the cancellation token active during body reads. Streaming is useful for large files or NDJSON feeds but requires explicit partial-response handling.

**Q19.9 [S] — Socket exhaustion**

**How do you avoid socket exhaustion in .NET?**

**Answer**

Avoid per-request handler construction, use `IHttpClientFactory` or long-lived clients with bounded connection lifetime, constrain concurrency, and set appropriate timeouts. Also inspect too many distinct destination pools, long-lived idle connections, proxy behavior, and response/stream leaks that hold connections. Increasing ephemeral port range may add headroom but does not correct excess connection churn or unlimited concurrency.

**Q19.10 [S] — Safe retries and idempotency**

**How should an HTTP client retry safely?**

**Answer**

Retry only when the failure is plausibly transient and the operation's semantics permit it. Respect an overall deadline, cap attempts, use exponential backoff with jitter, honor `Retry-After` when appropriate, and avoid retrying validation/authentication failures. For writes with ambiguous outcomes, use idempotency keys or a query/reconciliation mechanism. A connection reset may occur after the server committed the operation; “no response” does not mean “no effect.” Avoid multiplying retries independently across every layer.

**Q19.11 [S] — Correlation headers**

**How should correlation and trace context be propagated across outgoing requests?**

**Answer**

Prefer OpenTelemetry/.NET distributed tracing and W3C Trace Context instrumentation rather than manually creating inconsistent trace headers. Use delegating handlers for stable application-specific correlation headers when required, sanitize inbound values, and avoid logging credentials. For messages and detached tasks, carry context explicitly and link spans appropriately.

**Q19.12 [L] — HTTP client standard**

**What standard would you define for HTTP clients across a codebase?**

**Answer**

Provide named/typed clients per dependency, explicit base addresses and handler lifetimes, centrally configured telemetry, bounded timeouts, cancellation propagation, safe retry rules, concurrency limits, certificate validation, and consistent error handling. Do not make all downstream services share identical timeouts or retries without considering their contracts. Add tests for cancellation, error mapping, connection rotation, and idempotent replay, plus dashboards for latency and connection failures.

---

### 20. Performance & Observability

**Q20.1 [M] — Latency components**

**What contributes to end-to-end web latency?**

**Answer**

Components include cache lookup, DNS, connection establishment, TLS, request transmission, edge/proxy processing, application queueing and execution, downstream calls, response transmission, client parsing, and rendering. Some phases overlap or are skipped through cache hits and connection reuse. The total is a critical path, not necessarily the sum of every timing shown by a browser waterfall.

**Q20.2 [S] — Time to First Byte**

**What is Time to First Byte (TTFB), and why does it matter?**

**Answer**

TTFB measures elapsed time from a navigation/request start to receiving the first response byte under the relevant browser timing definition. It includes some combination of redirects, DNS, connect, TLS, network, edge, and server processing. A low TTFB does not ensure fast rendering; a page can still be delayed by CSS, JavaScript, image discovery, or main-thread work.

**Q20.3 [S] — Server-Timing**

**What is `Server-Timing`, and what does it expose?**

**Answer**

The `Server-Timing` response header exposes named server-side timing metrics to browser tooling, such as database or application duration. Keep metric names bounded and values free of sensitive internals. Use it alongside traces and server telemetry; the header can help correlate user-visible timing with selected server phases but should not become a dump of infrastructure details.

**Q20.4 [S] — Distributed tracing**

**How does distributed tracing work over HTTP?**

**Answer**

Instrumentation creates spans for inbound requests and outbound dependencies, then propagates trace context across service calls. W3C Trace Context primarily uses `traceparent` and optionally `tracestate`. Traces show parent-child or linked work across services, while metrics provide aggregate distributions and logs provide event detail. Ensure sampling retains important error/slow traces and that async message consumers propagate or link context.

- **Which headers propagate it?** `traceparent` and `tracestate` for W3C Trace Context; baggage may carry bounded cross-service metadata when explicitly configured. Do not place secrets or high-cardinality sensitive fields in baggage.

**Q20.5 [S] — Network waterfall**

**What is a network waterfall, and how do you read it?**

**Answer**

A waterfall plots resource requests and timing phases over time. Look for discovery delays, queued/stalled connections, DNS or TLS cost, slow TTFB, large transfer size, blocking dependencies, and requests that begin only after scripts execute. Check cache status, protocol, priority, initiator, and connection reuse. A visually long bar does not automatically identify server latency; compare phase timings and repeat under realistic cache/device/network conditions.

**Q20.6 [S] — Navigation and Resource Timing**

**What do Navigation Timing and Resource Timing provide?**

**Answer**

The Performance APIs expose high-resolution browser timing milestones for document navigation and individual resources, subject to cross-origin timing restrictions and privacy precision. They can identify connection setup, response start, download duration, and render-related milestones. Use `Timing-Allow-Origin` where safe for cross-origin resource details, and aggregate responsibly to avoid exposing sensitive browsing data.

**Q20.7 [S] — Core Web Vitals**

**What are Core Web Vitals?**

**Answer**

The current Core Web Vitals are Largest Contentful Paint (LCP, loading), Interaction to Next Paint (INP, responsiveness), and Cumulative Layout Shift (CLS, visual stability). Common “good” thresholds measured at the 75th percentile are LCP ≤ 2.5 seconds, INP ≤ 200 milliseconds, and CLS ≤ 0.1, evaluated by device class where appropriate. Check the current [web.dev Core Web Vitals guidance](https://web.dev/articles/vitals) because definitions and thresholds are maintained over time. These metrics capture different user experiences and should not be collapsed into one average.

**Q20.8 [S] — Synthetic monitoring versus RUM**

**What is synthetic monitoring, and how does it differ from Real User Monitoring?**

**Answer**

Synthetic monitoring runs scripted probes from controlled locations/devices to detect availability and regressions consistently. RUM captures performance from actual users and reveals geography, device, browser, and real network variation. Synthetic tests are repeatable but may miss real-user conditions; RUM is representative but may be sampled, biased, and affected by privacy/consent policy. Use both where justified.

**Q20.9 [S] (Scenario) — Fast backend, poor LCP**

**A page has a fast backend response but poor LCP. What do you inspect first?**

**Answer**

Identify the LCP element and whether its delay comes from resource discovery, load duration, render delay, CSS/JS blocking, client-side rendering, or main-thread contention. Inspect image dimensions/format and preload priority, CSS delivery, font loading, long tasks, hydration, and whether the LCP resource is discoverable in initial HTML. Fix the dominant phase supported by trace and field data, then verify LCP by percentile and device/connection segment rather than assuming a backend optimization helps.

**Q20.10 [S] (Scenario) — Poor regional P99**

**An API's average latency is good but P99 is poor in one geography. What would you compare?**

**Answer**

Segment by route, client network, address family, DNS answer, edge POP, cache hit, TLS/connection reuse, upstream region, load balancer, and downstream dependencies. Compare latency distributions, packet loss, retries, queueing, and origin saturation—not only mean values. Fix routing or capacity if evidenced, remove slow dependencies from the critical path, tune connection reuse, or add a regional edge/origin when it meets the business case. Validate cost, correctness, and tail latency after the change.

**Q20.11 [S] — Segment performance data**

**How would you segment performance data so it is actionable?**

**Answer**

Break down latency/errors by route, region, browser/device class, network type, protocol, cache status, release version, and relevant dependency. Use bounded dimensions and sampling to avoid telemetry cardinality explosions. Protect user privacy and do not collect URL query strings or identifiers indiscriminately. Build alerts on user-impacting percentiles and SLOs rather than vanity averages.

**Q20.12 [L] — Latency budget**

**How would you set a latency budget for a web application?**

**Answer**

Start from a user-facing SLO and percentile, split the critical path into client, edge/network, service, and dependency budgets, and include queueing and variance margin. Define budgets for different operations rather than one global timeout. Use traces to validate whether allocation matches reality, and set alerts on budget burn and dependency saturation. A budget is a prioritization tool, not a reason to truncate work that cannot safely be cancelled.

**Q20.13 [A] — User-perceived performance as a system property**

**How do you improve user-perceived performance across a system?**

**Answer**

Combine field metrics (LCP, INP, CLS), synthetic journeys, server/edge traces, and business outcomes. Prioritize the slowest user journeys and their critical path; reduce avoidable round trips, cache safe representations, streamline payloads and render-blocking work, and isolate slow dependencies. Design graceful loading and failure states, make performance budgets part of release gates, and verify changes by cohort and percentile. System performance includes perceived responsiveness, not just endpoint throughput.

---

### 21. Resilience & Failure Semantics

**Q21.1 [S] — Timeout types**

**How do connect, request, and read timeouts differ?**

**Answer**

A connect timeout bounds establishing a connection; a request/overall timeout bounds the operation end to end; a read/response timeout bounds waiting for response data or progress, depending on the client API. Some frameworks offer one timeout rather than independent phases. Set these in layers under a total deadline so work does not outlive the caller. A timeout is a local observation, not proof the remote action failed.

**Q21.2 [S] — Connection reset**

**What can cause a connection reset?**

**Answer**

An endpoint or intermediary can abort a connection due to process shutdown, idle timeout, resource pressure, protocol mismatch, policy enforcement, network state loss, or a peer sending unexpected data. Identify which leg reset by inspecting client errors, proxy logs, packet traces, and server telemetry. Retrying depends on operation semantics and whether the request may have reached the application.

**Q21.3 [S] — Partial response**

**What is a partial response, and how should a client handle it?**

**Answer**

A connection may fail after some response bytes arrive, leaving incomplete JSON, a truncated file, or a stream without a terminal marker. Treat incomplete content as failure unless the application protocol explicitly supports resumable partial results. Validate length/checksum or stream framing, support HTTP Range when appropriate, and make retried operations idempotent. Do not parse a partial document as a complete success.

**Q21.4 [S] — Ambiguous write outcome**

**What is an ambiguous write outcome, and how should an API handle it?**

**Answer**

The client times out or loses the connection after sending a write, but does not know whether the server committed it. Retrying a non-idempotent operation can duplicate effects. Use idempotency keys with durable deduplication, conditional writes, an operation-status endpoint, or reconciliation by business key. Define key scope/retention and ensure deduplication state and side effect are committed atomically or through an outbox/inbox design.

**Q21.5 [S] — Retryability**

**What makes a failure retryable?**

**Answer**

A failure is retryable only when it is plausibly transient and another attempt is safe within the overall deadline. Examples may include selected connection errors, 429, or 503, depending on contract. Validation failures, authentication errors, and deterministic 4xx responses generally should not be retried unchanged. A 5xx from a write does not guarantee the server performed no side effect. Use bounded attempts, exponential backoff, jitter, `Retry-After`, and idempotency protections.

**Q21.6 [S] (Scenario) — Retry storm**

**Retries in the browser, CDN, gateway, and service create a retry storm during an outage. How do you fix it?**

**Answer**

Map attempts across the whole call chain and count the maximum amplification: three attempts at several layers multiply rather than add. Assign retry ownership to the layer with the best semantic knowledge; other layers should often fail fast or pass through the result. Use a shared deadline, bounded attempts, exponential backoff with jitter, retry budgets, circuit breaking or load shedding where justified, and idempotency for writes. Preserve retries for genuinely transient, safe operations and verify recovery traffic does not overwhelm the restored dependency.

**Q21.7 [S] (Scenario) — Slow dependency exhausts connections**

**A slow downstream consumes all outbound connections and unrelated requests fail. What controls apply?**

**Answer**

Inspect pool queues, open connections, active requests, downstream latency, and concurrency. Add per-dependency bulkheads/concurrency limits, request deadlines, cancellation, appropriate connection limits where applicable, and circuit breaking/load shedding if sustained failure warrants it. Avoid allowing every inbound request to start unbounded downstream work. A larger connection pool may improve concurrency briefly but can overload the dependency further.

**Q21.8 [S] (Scenario) — Rate-limit retry loop**

**A client retries immediately after rate limiting. What should server and client do?**

**Answer**

Return 429 and, when possible, `Retry-After` plus documented quota information. The client should honor the delay within its deadline, add jitter to prevent synchronized retries, and stop when the operation is no longer worthwhile. Server limits should be keyed by the right principal/resource, and overload protection should not depend on well-behaved clients alone. Test with many synchronized callers.

**Q21.9 [S] (Scenario) — DNS failover delay**

**DNS failover chooses a healthy region but cached records delay recovery. What should change?**

**Answer**

Set realistic RTO expectations based on cached TTLs, resolver policies, health-check detection, and authoritative update time. Lower TTL before a planned event, pre-warm the backup region, make both endpoints functional during overlap, and improve health check convergence. For faster failover, consider global load balancing/anycast or client endpoint discovery, but existing connections still require reconnection and data consistency remains a separate problem.

**Q21.10 [S] — Layered timeout budget**

**What is a layered timeout budget, and why does each layer need one?**

**Answer**

The caller's overall deadline bounds the entire operation; each internal call needs a shorter budget so the caller has time to finish or return a controlled response. The budget includes queue waiting, connection establishment, processing, downstream calls, and serialization. Align proxy idle/request limits and application timeouts so an upstream does not give up far before a downstream is configured to stop. Propagate cancellation but account for non-cancellable operations and ambiguous writes.

**Q21.11 [S] — Zombie work**

**How do you avoid zombie work after a client disconnects?**

**Answer**

Propagate cancellation to work that has no value after disconnection, stop queued-but-not-started tasks where safe, and bound concurrency so abandoned work cannot accumulate. Some operations should complete despite client disconnect—for example, a payment may require durable processing—so put them on a durable queue and return an operation identifier instead of tying them to a request task. Measure cancellations, abandoned work, and downstream calls continuing after request completion.

**Q21.12 [L] — Platform retry standard**

**How would you standardize retry policy across a platform?**

**Answer**

Define retryable error classes per dependency contract, max attempts, backoff/jitter, total deadline, retry budget, `Retry-After` behavior, idempotency requirement, and telemetry. Keep default retries conservative and allow reviewed exceptions based on idempotency and failure modes. Ensure gateway and client retries do not multiply uncontrolled, and load-test dependency recovery as well as steady-state behavior.

**Q21.13 [A] (Scenario) — Safe multi-region failover**

**How do you design multi-region failover including consistency and client behavior?**

**Answer**

Define RTO/RPO, authoritative write ownership, replication lag, conflict policy, and which failures trigger failover. Active-passive can simplify writes but requires tested promotion and fencing to avoid split-brain; active-active needs explicit conflict handling and data model support. Route new requests to healthy capacity, drain or terminate old connections, make clients retry safely, and use operation IDs for ambiguous writes. Test region loss and recovery, not only health-check switching. DNS/load balancing moves traffic; it does not solve data replication or duplicate-write semantics.

---

### 22. Proxy Trust & Request Security

**Q22.1 [S] — Trusted proxy boundary**

**What is a trusted proxy boundary, and why does it matter?**

**Answer**

It identifies which intermediary is permitted to make authoritative claims about the original client IP, scheme, host, or authenticated identity. At the boundary, strip untrusted client-supplied forwarding values and set trusted ones. Restrict origin network access and configure applications to accept values only from known hops. Otherwise a caller may spoof security logs, bypass allowlists, poison links, or change redirect behavior.

**Q22.2 [S] — Host-header injection**

**What is Host-header injection, and how do you prevent it?**

**Answer**

Host-header injection occurs when an application trusts an attacker-controlled Host or forwarded-host value to build redirects, password-reset URLs, absolute links, cache keys, or tenant selection. Enforce an allowlist of public hosts at the edge and application, use configured canonical origins for sensitive links, sanitize forwarding headers, and test alternate ports/host syntax. Host validation at only one layer may not be enough if a downstream component uses another authority source.

**Q22.3 [S] — HTTP request smuggling**

**What is HTTP request smuggling, and how can it be detected and prevented?**

**Answer**

Request smuggling exploits inconsistent parsing/framing between intermediaries and origin servers, commonly when different components disagree about message length or request boundaries. An attacker can cause one request's bytes to be interpreted as another request or another user's traffic. Normalize and validate HTTP framing, reject conflicting or malformed length/transfer fields, keep proxy/server components patched, avoid dangerous protocol translation, and test the exact deployed chain with authorized security tools. Alert on desynchronization symptoms and unexpected request counts.

**Q22.4 [S] (Scenario) — Conflicting length headers**

**Requests with conflicting length headers behave differently across proxy and origin. What risk exists and how do you fix it?**

**Answer**

This is a classic request-smuggling precondition: one layer may honor `Content-Length` while another honors `Transfer-Encoding` or parses duplicates differently. At ingress, reject ambiguous framing rather than guessing, normalize valid requests using a well-tested parser, and ensure downstream components agree on the selected protocol/framing. Patch proxies and origin servers, avoid forwarding malformed raw framing, and regression-test the complete path after configuration changes.

**Q22.5 [S] — Response splitting**

**What is HTTP response splitting, and how does it relate to header injection?**

**Answer**

If untrusted input containing CR/LF can enter a response header, an attacker may inject additional headers or split response framing in vulnerable systems. Modern frameworks reject many invalid header values, but applications should validate inputs and never concatenate raw input into headers. Use framework APIs, allowlist redirect values, encode output for the relevant context, and test headers such as Location and Set-Cookie.

**Q22.6 [S] — Open redirect**

**What is an open redirect, and how is it prevented?**

**Answer**

An open redirect lets an attacker supply a destination URL that a trusted site redirects to, enabling phishing or OAuth/token-flow abuse. Prefer relative/local destinations, validate against an explicit host allowlist, normalize before validation, and use framework local-URL helpers where available. Do not validate only a string prefix: deceptive hostnames and encoded delimiters can bypass naïve checks.

**Q22.7 [S] — Header-size limits**

**Why do request-header size limits matter?**

**Answer**

Oversized headers can consume memory, parser resources, and connection capacity; excessive cookies can cause 400/431 errors at browsers, proxies, and servers. Set compatible limits at each layer and return controlled errors. Monitor cookie growth, avoid storing large state in headers, and consider that limit mismatches can make only some routes or authentication states fail.

**Q22.8 [S] — Canonicalization**

**What is canonicalization, and why is it important for request security?**

**Answer**

Canonicalization converts equivalent or alternate encodings into a consistent representation. Security bugs arise when authorization validates one form while routing or filesystem access uses another—for example encoded slashes, dot segments, Unicode normalization, duplicate headers, or case variants. Define one normalization boundary and ensure routing, cache keys, authorization, logging, and downstream interpretation use compatible forms. Reject ambiguous input rather than normalize it differently in each layer.

**Q22.9 [S] (Scenario) — Spoofed client IP across proxies**

**How do you preserve legitimate client IPs while preventing spoofing?**

**Answer**

The first trusted edge should discard inbound forwarding fields from the public client and derive the observed source address from the connection. Trusted proxies may append or replace known entries according to a documented rule. Restrict origin reachability, configure application trust lists and hop count, and test requests with multiple forged values from both public and trusted networks. Log raw and canonical values only as needed and avoid treating IP address alone as a strong identity.

**Q22.10 [S] (Scenario) — mTLS identity lost at load balancer**

**mTLS authenticates the client at the load balancer, but the application cannot identify it. How should identity be propagated?**

**Answer**

Prefer end-to-end mTLS where the application must validate the client certificate itself. If the trusted load balancer terminates mTLS, it must strip client-supplied identity headers, set an authenticated identity assertion, and send it to the origin over a protected and access-restricted channel (often TLS/mTLS). The application must trust that assertion only from the known proxy, validate its integrity and freshness as designed, and apply its own authorization policy. Never accept a certificate subject header from arbitrary callers.

**Q22.11 [L] — Platform proxy trust policy**

**How would you define a trusted proxy policy for a platform?**

**Answer**

Document the ingress path, trusted source ranges, allowed forwarded fields, overwrite/append behavior, hop limits, origin network restrictions, host allowlists, and identity propagation contract. Provide shared framework configuration and conformance tests. Audit services that bypass the standard ingress, define emergency direct access, and monitor unknown-proxy warnings or disagreement between edge and application client IPs.

---

## Part V — Global Delivery, Rendering, and Practice

### 23. CDN & Edge Architecture

**Q23.1 [S] — Point of presence**

**What is a CDN point of presence (PoP), and how does it help?**

**Answer**

A PoP is an edge site containing CDN networking and delivery infrastructure. Serving from a nearby PoP can reduce network distance and cache-hit latency and absorb traffic away from the origin. A nearby PoP does not guarantee a low-latency route, and a cache miss still needs to reach an origin or shield. Measure by geography and route rather than assuming geographic proximity equals network proximity.

**Q23.2 [S] — Origin shielding**

**What is origin shielding?**

**Answer**

An origin shield is an additional shared cache/proxy layer between edge PoPs and the origin. It can collapse simultaneous misses, increase cache hit rate at the origin-facing tier, and reduce origin connection count. It adds a hop and may increase latency on some misses, so compare origin load reduction against the extra round trip and shield-region placement.

**Q23.3 [S] — Cache hierarchy**

**What is a cache hierarchy, and how does it affect latency and origin load?**

**Answer**

A hierarchy may include browser cache, service-worker Cache Storage, edge PoP, regional shield, reverse-proxy cache, and application/data cache. Hits at earlier/closer layers reduce latency and downstream work; misses flow to later tiers. Every tier needs compatible keys, freshness, validation, invalidation, and privacy policy. A cache hierarchy can amplify staleness if one layer's validator or purge is incorrect.

**Q23.4 [S] — Signed URLs and cookies**

**What are signed URLs or signed cookies, and when would you use them?**

**Answer**

A signed URL or cookie carries an integrity-protected authorization token and often expiry/route constraints that allow controlled access to content without checking a full user session at every edge request. Signed URLs are easy to scope to one object but can leak via logs/history/referrers; signed cookies can cover a set of paths. Use short lifetimes, key rotation, narrow path/expiry permissions, TLS, and revocation-aware design. A signature does not encrypt the parameters.

**Q23.5 [S] — Dynamic-content acceleration**

**What is dynamic-content acceleration?**

**Answer**

It improves uncached requests using optimized routing, connection reuse, TCP/QUIC/TLS tuning, compression, edge request processing, or persistent origin connections. It may help round-trip-sensitive dynamic traffic even when the response cannot be cached. Validate with regional latency data and ensure acceleration does not break authentication, request integrity, origin affinity, or privacy.

**Q23.6 [S] — Purge propagation**

**How does CDN purge propagation work, and what delays can occur?**

**Answer**

A purge/invalidation request instructs cache nodes to remove or revalidate selected objects, often by URL, tag/surrogate key, or wildcard. Propagation time depends on provider architecture, object count, key scope, and edge connectivity. Clients and other cache tiers may still retain objects. Versioned asset URLs are generally more deterministic than a global purge; monitor purge completion and verify responses from multiple PoPs.

**Q23.7 [S] — Origin outage and stale content**

**Can a CDN serve stale content when the origin is unavailable?**

**Answer**

Some cache policies and products can serve stale objects during origin failure, but behavior depends on headers, configuration, status, and provider features. This improves availability for content where staleness is acceptable. It must not silently extend stale authorization, account, or other sensitive state. Define which routes permit stale-if-error/serve-stale, measure stale age, and provide a clear policy for misses that cannot be served.

**Q23.8 [S] — Regional origin selection**

**What is regional origin selection?**

**Answer**

The edge or global routing layer chooses an origin region based on health, geography, load, or policy. Selection must account for data locality, consistency, session/connection state, and failover fencing. Routing to the nearest region is not always correct if the resource has a single write owner or the region's replica is behind.

**Q23.9 [S] — Surrogate keys**

**What are surrogate keys, and how do they help invalidation?**

**Answer**

A surrogate key is a cache tag associated with one or more responses, such as `product-42` or `category-7`. Purging a tag can invalidate every object affected by a resource change without enumerating every URL. Tags need ownership, bounded cardinality, and tested propagation; they are provider-specific conventions and should not replace correctness-critical authorization checks.

**Q23.10 [S] (Scenario) — One CDN policy for all content**

**A company uses one CDN configuration for static assets, public APIs, and personalized responses. How would you separate policy?**

**Answer**

Create route/content classes. Immutable, content-hashed static assets can receive long TTLs. Public API responses can be cached only when the key includes relevant query/negotiation dimensions and freshness is documented. Authenticated/personalized responses should bypass shared cache or use an explicitly reviewed, isolation-safe design. Set origin response headers and edge rules consistently, prohibit generic override rules on protected paths, and test same-URL requests under different identities.

**Q23.11 [S] (Scenario) — Edge provider dependence**

**Edge services reduce latency but create provider dependence. What should guide design and how can lock-in be mitigated?**

**Answer**

Assess provider-specific scripting, cache tag/invalidation, WAF rules, image transformation, TLS/certificate automation, logging, bot features, and origin-routing APIs. Keep portable core behavior in standard HTTP, infrastructure-as-code, documented origin contracts, and tested configuration abstractions where practical. Maintain exported configuration, logs and cache purge interfaces, and an alternate-origin/proxy runbook. Avoid dual-CDN complexity unless the resilience or negotiating leverage justifies its cost and inconsistent cache behavior.

**Q23.12 [L] — Global CDN strategy**

**How would you design a global CDN strategy?**

**Answer**

Classify routes, choose origin/shield regions, define caching/validation and bypass rules, enforce TLS/WAF policy, protect origins from direct access, and instrument hit ratio, origin offload, tail latency, egress cost, purge delay, and errors by region. Design failover for origin and provider incidents, and test cache behavior across deployments and identity states. Include an explicit owner for cache invalidation and a way to safely disable risky rules.

**Q23.13 [A] — Edge performance versus complexity**

**How do you balance edge performance with operational complexity?**

**Answer**

Move only functions that produce measured benefit or enforce a required security boundary. Edge compute can reduce round trips but duplicates code and complicates debugging, testing, secrets, rollout, and consistency. Compare total latency and cost against added failure modes, keep the origin contract simple, and make edge behavior observable and reproducible. Prefer a simpler architecture until measurement supports another layer.

---

### 24. Advanced DNS & Global Routing

**Q24.1 [S] — Anycast**

**What is anycast, and how does it work?**

**Answer**

Anycast advertises the same IP prefix from multiple locations and routing selects a path based on network routing policy. It is common for DNS and edge services. Routing does not necessarily select the geographically closest or least-loaded site, and route changes can move new connections while existing connections fail. Anycast requires careful operational control, health advertisement, and regional capacity.

**Q24.2 [S] — Global versus regional load balancing**

**How does global load balancing differ from regional load balancing?**

**Answer**

Global load balancing selects a region/edge destination using DNS, anycast, or a global proxy; regional balancing distributes requests among local instances. Global selection handles geography and region health, while regional balancing handles instance health and capacity. Failover requires spare capacity and data readiness in the target region; global traffic movement does not itself reconcile state.

**Q24.3 [S] — Traffic steering**

**What is traffic steering, and which policies can it use?**

**Answer**

Traffic steering chooses a destination based on latency, geography, weights, health, client/network attributes, or data-locality policy. Weighted rollout can support canaries, while latency/geo policies improve proximity. Ensure health checks test the actual service dependency set, hysteresis prevents route flapping, and policy does not send authenticated or stateful traffic to an incompatible region. Validate behavior from clients in each intended geography.

**Q24.4 [S] (Scenario) — DNS failover and cached answers**

**How would you improve DNS failover time and what are the trade-offs?**

**Answer**

Reduce TTL in advance, use reliable health detection, pre-provision target-region capacity, and consider a global proxy/anycast layer when the RTO cannot tolerate resolver caching. A lower TTL increases query volume and may still be ignored or extended by some resolver behavior. Existing connections require reconnect, and cached application-level answers may persist. Set an evidence-based RTO that includes detection, routing convergence, client reconnect, and service warm-up.

**Q24.5 [S] — Active-passive versus active-active**

**How do active-passive and active-active deployments differ?**

**Answer**

Active-passive directs writes to a primary region and promotes a standby after failure, simplifying ownership but requiring failover/fencing and accepting possible replication lag/data loss. Active-active accepts traffic or writes in multiple regions for lower latency and availability but requires conflict resolution, data locality, replication, and consistency choices. Neither is inherently better; workload and RPO/RTO determine the fit.

**Q24.6 [S] (Scenario) — Active-active writes**

**Active-active regions accept writes while clients move between them. Which routing and consistency behavior must be explicit?**

**Answer**

Specify write ownership by entity/key, replication guarantees, read-your-writes expectations, ordering, conflict policy, idempotency, and behavior during partition. Options include single-writer routing per shard/entity, last-writer-wins where acceptable, version-vector/merge policies, or consensus-based coordination. A client can move regions without losing logical identity, but the system must not assume its previous write has replicated instantly. Add version tokens and conflict responses so stale updates do not silently overwrite newer state.

**Q24.7 [S] — Health models**

**What is a health model, and how does it relate to DNS failover?**

**Answer**

A health model defines which dependencies and signals determine whether a region can serve a class of traffic. A shallow TCP check may succeed while the database or authentication dependency is unusable; an overly deep check may flap due to a transient dependency. Use layered readiness and synthetic checks, thresholds, hysteresis, and manual override. DNS failover acts only after the health decision is reflected in authoritative answers and caches converge.

**Q24.8 [L] — Multi-region failover design**

**How would you design a multi-region failover strategy?**

**Answer**

Define service-level RTO/RPO, region failure classes, write ownership, replication lag thresholds, traffic-shift mechanism, target capacity, and rollback criteria. Exercise failure scenarios regularly. Ensure secrets, certificates, DNS/routing, observability, queues, and dependencies are available in the standby. Use fencing or leases to prevent two primaries from accepting conflicting writes and define how in-flight requests are recovered.

**Q24.9 [A] (Scenario) — Consistency when clients move regions**

**How would you maintain data consistency in active-active regions when clients can move between them?**

**Answer**

Use a consistency model matched to the domain. Strongly ordered writes may need a single leader or consensus; less critical data may tolerate eventual convergence. Carry operation IDs and version/ETag preconditions, route related writes consistently where practical, and define conflict merging or explicit 409/412 responses. Measure replication lag, expose stale-read limitations, and test partitions, duplicate retries, reordering, and region recovery. No routing policy can compensate for an undefined data consistency contract.

---

### 25. Browser Loading & Rendering

**Q25.1 [S] — Critical rendering path**

**What is the critical rendering path, and what blocks it?**

**Answer**

The critical rendering path is the set of steps/resources needed to render meaningful content. HTML parsing builds the DOM; CSS parsing builds the CSSOM; the browser combines style/layout information to paint. Render-blocking stylesheets, parser-blocking scripts, fonts, images needed for LCP, and long main-thread tasks can delay visible output. Optimize discovery, priority, resource size, and execution—not just server response time.

**Q25.2 [S] — DOM and CSSOM**

**What are DOM and CSSOM?**

**Answer**

The DOM is the browser's object representation of the document structure; the CSS Object Model represents parsed styles and rules. Styles are matched against DOM nodes to determine computed style. Excessive DOM size and complex selector/style recalculation can increase CPU work, but impacts should be profiled rather than inferred from node count alone.

**Q25.3 [S] — Render tree, layout, paint**

**What are the render tree, layout, and paint stages?**

**Answer**

The browser determines which rendered elements and styles contribute to output, computes geometry during layout, then paints visual properties into drawing operations. Changes to geometry often trigger layout; changes to color may only require paint; compositable transforms/opacity can sometimes update without layout/paint. Exact behavior varies by browser and page state. Avoid repeated read/write patterns that force synchronous layout.

**Q25.4 [S] — Compositing**

**What is compositing, and how does GPU acceleration relate to it?**

**Answer**

Compositing combines painted layers into the final frame, often using GPU resources. Some transforms and opacity changes can be handled efficiently by compositor layers, but creating too many layers consumes memory and does not automatically make an animation faster. Profile rendering and avoid cargo-cult `will-change` on every element.

**Q25.5 [S] — Parser-blocking scripts**

**What are parser-blocking scripts, and how can they be avoided?**

**Answer**

A classic script without `async` or `defer` can pause HTML parsing while it is fetched and executed, because it may modify the document. Place scripts where dependencies permit, use `defer` for ordered scripts that can execute after parsing, use modules when appropriate, and keep critical inline code small. Do not mark dependency-sensitive scripts async without making execution order safe.

**Q25.6 [S] — async versus defer**

**How do `async` and `defer` differ on script elements?**

**Answer**

For classic external scripts, `async` executes as soon as the script is available, with no ordering guarantee relative to other async scripts; `defer` executes after HTML parsing and preserves document order among deferred classic scripts. Module scripts are deferred by default, subject to module semantics. Use async for independent scripts and defer/modules for scripts with ordered dependencies or DOM-dependent initialization.

- **When would you use each?** Analytics that is independent may use async; application entry scripts with dependencies often fit defer or modules. Always test actual build output and dependency graph.

**Q25.7 [S] (Scenario) — async dependency race**

**An async script executes before a dependency and breaks initialization. What fits better?**

**Answer**

Use `defer` when classic scripts need ordered execution after parsing, or use ES modules with explicit imports so the dependency graph defines ordering. Bundling can reduce separate fetches but is not inherently required if modules are organized correctly. If independent async loading remains, make initialization await the dependency explicitly. Test slow-network permutations; cached runs can hide race conditions.

**Q25.8 [S] — Resource hints**

**What are preload, prefetch, preconnect, and DNS prefetch?**

**Answer**

`preload` fetches a known current-page resource early and should be used for critical resources with correct `as`/credentials attributes. `prefetch` hints that a resource may be needed for future navigation. `preconnect` warms connection setup to a known origin; `dns-prefetch` only resolves the name. These hints consume network/CPU resources and should be guided by measured bottlenecks.

**Q25.9 [S] (Scenario) — Too many preloads**

**Why can many preloads make a page slower, and how should they be corrected?**

**Answer**

Preloads can compete for bandwidth and connection slots with the true LCP resource, CSS, or scripts needed for first render. They may fetch unused assets or duplicate requests if the `as`, CORS, or URL does not match the later request. Keep hints for high-confidence critical resources, inspect priority/waterfall and unused-preload warnings, and compare field and lab performance after each change.

**Q25.10 [S] (Scenario) — Fast backend, poor LCP**

**A page responds quickly but has poor LCP. What do you inspect and fix first?**

**Answer**

Determine the LCP element and split its delay into TTFB, resource load delay, resource duration, and render delay using browser tooling. Inspect render-blocking CSS, JavaScript execution/hydration, image discovery/priority/format, font behavior, and main-thread long tasks. Fix the largest evidenced phase. The same diagnosis appears in Q20.9 from the user-experience measurement perspective; this entry focuses on rendering mechanics and resource priority.

**Q25.11 [L] — Performance budget**

**How would you set a performance budget for a web app?**

**Answer**

Choose user-centered goals (Core Web Vitals and key interaction times), then set budgets for critical routes by percentile/device cohort. Add budgets for JavaScript bytes/execution, image weight, requests, and main-thread long tasks as leading indicators. Measure in lab and field, block or flag regressions proportionately, and require explicit justification for increases. A proxy metric such as total bundle size helps only if it correlates with actual user outcomes.

---

### 26. Code Reading & Debugging

For each exercise, explain the actual behavior under the stated assumptions before proposing a fix. Some snippets contain more than one issue; do not assume every omission is automatically a vulnerability without considering the endpoint contract.

**Q26.1 [S] (Code) — `HttpClient` per request**

**What is wrong with this HTTP client usage, and how should it be restructured?**

```csharp
public async Task<string> GetAsync(string url)
{
    using var client = new HttpClient();
    return await client.GetStringAsync(url);
}
```

**Answer**

The code creates and disposes a new handler/client for each call, preventing effective connection-pool reuse and potentially causing socket/port exhaustion and excess connection/TLS setup. It also has no explicit caller cancellation or domain-specific error handling. A simple preferred pattern is a typed or named `IHttpClientFactory` client:

```csharp
public sealed class CatalogClient(HttpClient httpClient)
{
    public async Task<string> GetAsync(
        string url,
        CancellationToken cancellationToken = default)
    {
        using var response = await httpClient.GetAsync(
            url,
            HttpCompletionOption.ResponseContentRead,
            cancellationToken);

        response.EnsureSuccessStatusCode();
        return await response.Content.ReadAsStringAsync(cancellationToken);
    }
}
```

Register it with `services.AddHttpClient<CatalogClient>()`. In production, constrain the allowed destination/base address instead of accepting arbitrary URLs if this is not explicitly a URL-fetching service; unrestricted user-supplied URLs can create SSRF. For large bodies, use `ResponseHeadersRead` and consume the stream.

- **What are the two common failure modes?** Connection churn can contribute to socket/ephemeral-port exhaustion; lack of pooling also adds latency and handshake overhead. DNS changes can also be handled poorly by the chosen client/handler lifetime.
- **What is the alternative to the factory?** A long-lived client backed by `SocketsHttpHandler` with an intentional `PooledConnectionLifetime` can work well. Choose one lifetime strategy and test DNS/failover behavior. See [Microsoft's `IHttpClientFactory` guidance](https://learn.microsoft.com/en-us/dotnet/core/extensions/http-client) for handler and connection-pool lifecycle trade-offs.

**Q26.2 [S] (Code) — Missing request cancellation**

**What is missing from this action, and why does it matter under load?**

```csharp
[HttpGet]
public async Task<IActionResult> Get()
{
    var data = await _service.GetDataAsync(); // no RequestAborted
    return Ok(data);
}
```

**Answer**

The request's cancellation token is not propagated, so expensive database or outbound HTTP work may continue after the caller disconnects or the server cancels the request. A better contract is:

```csharp
[HttpGet]
public async Task<IActionResult> Get(CancellationToken cancellationToken)
{
    var data = await _service.GetDataAsync(cancellationToken);
    return Ok(data);
}
```

ASP.NET Core binds the action token to request cancellation. Pass it through service and repository APIs to supported downstream operations. Do not assume cancellation rolls back an already committed write; design writes for ambiguous outcomes and idempotency.

**Q26.3 [S] (Code) — Forwarded headers without explicit trust**

**What is risky about this startup configuration, and how would you configure it?**

```csharp
app.UseForwardedHeaders(); // no options configured
app.UseHttpsRedirection();
```

**Answer**

A comment saying “no options” is not by itself enough to conclude that all headers are trusted. In current ASP.NET Core, `ForwardedHeadersOptions.ForwardedHeaders` defaults to `None` unless the hosting integration or configuration sets it. The code may therefore ignore forwarded headers and loop on HTTPS redirects; enabling broad/untrusted forwarding would instead create spoofing risk. Configure the exact headers, trusted proxies/networks and hop count:

```csharp
using Microsoft.AspNetCore.HttpOverrides;
using System.Net;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders =
        ForwardedHeaders.XForwardedFor |
        ForwardedHeaders.XForwardedProto;
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.10"));
    options.ForwardLimit = 1;
});

var app = builder.Build();
app.UseForwardedHeaders(); // before HSTS, redirects, auth, and scheme-dependent logic
app.UseHttpsRedirection();
```

Replace the example proxy IP and hop limit with the real topology. If forwarded host is used, allowlist public hosts and configure that header deliberately. Restrict direct origin access and ensure the edge strips untrusted forwarding headers.

- **What is the security risk of trusting all proxies?** Attackers may forge client IP, original scheme, or host values and influence authorization, audit data, redirects, or generated links. Trust only addresses/networks that actually control the headers. Microsoft documents the framework-specific behavior in [ASP.NET Core proxy and load-balancer guidance](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer?view=aspnetcore-10.0).

**Q26.4 [S] (Code) — Caching a user profile**

**What is wrong with this cache attribute?**

```csharp
[HttpGet]
[ResponseCache(Duration = 3600, Location = ResponseCacheLocation.Any)]
public IActionResult GetUserProfile()
{
    return Ok(_userService.GetCurrent());
}
```

**Answer**

`ResponseCacheLocation.Any` can allow a shared cache to store a personalized response, while the URL may be identical for different users. A cache misconfiguration could leak one user's profile to another. For sensitive profile data, remove shared caching and use an explicit private/no-store policy according to the requirements:

```csharp
[HttpGet]
[ResponseCache(NoStore = true, Location = ResponseCacheLocation.None)]
public IActionResult GetUserProfile() => Ok(_userService.GetCurrent());
```

Also emit/verify suitable `Cache-Control` headers at proxies and CDNs and ensure edge rules do not override them. `Vary: Cookie` is not a universal substitute for preventing shared caching of private data.

**Q26.5 [S] (Code) — HTTPS redirect behind TLS termination**

**Why can this configuration loop, and how can you keep HTTPS enforcement?**

```csharp
app.UseHttpsRedirection();
// The proxy terminates TLS and forwards HTTP to Kestrel.
```

**Answer**

Kestrel sees HTTP and redirects to HTTPS unless the app first consumes a trusted forwarded `https` scheme. The client reconnects to the HTTPS edge, which again forwards HTTP, creating a loop. Configure the proxy to send `X-Forwarded-Proto: https`, configure trusted forwarded-header processing, and execute it before `UseHttpsRedirection`. Do not disable public HTTPS enforcement; instead ensure the application correctly understands the external scheme and the trust boundary.

**Q26.6 [S] (Code) — Insecure cookie configuration**

**What is wrong with this cookie configuration?**

```csharp
Response.Cookies.Append("session", token, new CookieOptions
{
    HttpOnly = true,
    SameSite = SameSiteMode.Lax
    // no Secure
});
```

**Answer**

As written, the initializer is syntactically valid because the final property does not require a comma, but the cookie lacks `Secure`. A production session cookie should normally be sent only over HTTPS. Configure it according to the login flow:

```csharp
Response.Cookies.Append("session", token, new CookieOptions
{
    HttpOnly = true,
    Secure = true,
    SameSite = SameSiteMode.Lax,
    Path = "/",
    IsEssential = true // only if this matches the application's consent policy
});
```

For cross-site flows that truly require cookie transmission, `SameSite=None` also requires `Secure` and should be paired with CSRF defenses. Avoid broad Domain scope unless needed. Prefer framework-managed authentication cookies when they cover the use case.

**Q26.7 [S] (Code) — Incomplete CORS configuration**

**What could be missing from this CORS policy, and which browser requests would fail?**

```csharp
app.UseCors(policy => policy
    .WithOrigins("https://app.example.com")
    .AllowAnyMethod());
```

**Answer**

The policy allows the listed origin and methods but does not allow non-safelisted request headers or credentials. A request with `Authorization` or custom headers may fail preflight unless those headers are allowed. Credentialed fetches also require a deliberate credential policy; do not add `.AllowCredentials()` automatically unless the application needs cookies or other browser credentials, and never combine credentials with a wildcard origin.

A more complete policy, only if required by the contract, is:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("Spa", policy => policy
        .WithOrigins("https://app.example.com")
        .WithMethods("GET", "POST", "PUT", "PATCH", "DELETE")
        .WithHeaders("Content-Type", "Authorization", "X-Correlation-ID")
        .AllowCredentials());
});

// Middleware order depends on the app; a common arrangement is:
app.UseRouting();
app.UseCors("Spa");
app.UseAuthentication();
app.UseAuthorization();
```

Validate only the methods/headers that clients need. CORS does not replace authentication or CSRF protection.

**Q26.8 [S] (Code) — WebSocket heartbeat and reconnect**

**What is missing from this browser WebSocket client?**

```javascript
const ws = new WebSocket("wss://api.example.com/live");
ws.onmessage = (event) => handle(event.data);
```

**Answer**

The snippet has no open/error/close lifecycle handling, reconnect policy, authorization refresh strategy, application heartbeat, or message resume contract. Browser JavaScript does not expose direct control frames for WebSocket ping; use an application-level heartbeat message if the server/application protocol requires it, while a server may also send protocol ping frames. Reconnect with capped exponential backoff and jitter and avoid reconnecting permanently on authentication/policy failures.

```javascript
let socket;
let reconnectAttempt = 0;
let stopped = false;

function connect() {
  if (stopped) return;
  socket = new WebSocket("wss://api.example.com/live");

  socket.addEventListener("open", () => {
    reconnectAttempt = 0;
    socket.send(JSON.stringify({ type: "resume", cursor: loadLastCursor() }));
  });
  socket.addEventListener("message", (event) => {
    const message = JSON.parse(event.data);
    handle(message);
    if (message.cursor) saveLastCursor(message.cursor);
  });
  socket.addEventListener("close", () => {
    if (stopped) return;
    const capMs = 30_000;
    const baseMs = Math.min(capMs, 500 * 2 ** reconnectAttempt++);
    const delayMs = Math.random() * baseMs; // full jitter
    setTimeout(connect, delayMs);
  });
  socket.addEventListener("error", () => socket.close());
}

connect();
// On application shutdown/logout: stopped = true; socket?.close();
```

Production code should validate messages, avoid treating a client-supplied cursor as authorization, bound reconnect attempts when policy requires it, and ensure resume tokens are scoped to the authenticated user. A timeout/heartbeat scheduler is omitted here because it depends on the server's message contract.

**Q26.9 [S] (Code) — Unsafe order retry**

**What is wrong with this retry implementation, and how should it be fixed?**

```csharp
public async Task<Order> CreateOrder(OrderRequest req)
{
    for (int i = 0; i < 3; i++)
    {
        try { return await _http.PostAsJsonAsync("/orders", req); }
        catch { /* retry */ }
    }
}
```

**Answer**

It does not compile as declared: `PostAsJsonAsync` returns `HttpResponseMessage`, not `Order`, and the method has a path with no return. It catches every exception, including non-retryable failures and cancellation, with no delay or logging, and it can create duplicate orders if the first POST succeeded but the response was lost. Add an idempotency key supported by the server, bounded retries for known transient failures, cancellation, backoff, and response/status parsing. Do not blindly retry arbitrary POST operations.

```csharp
public async Task<Order> CreateOrderAsync(
    OrderRequest request,
    string idempotencyKey,
    CancellationToken cancellationToken)
{
    using var message = new HttpRequestMessage(HttpMethod.Post, "/orders")
    {
        Content = JsonContent.Create(request)
    };
    message.Headers.Add("Idempotency-Key", idempotencyKey);

    using var response = await _http.SendAsync(message, cancellationToken);
    response.EnsureSuccessStatusCode();
    var order = await response.Content.ReadFromJsonAsync<Order>(
        cancellationToken: cancellationToken);
    return order ?? throw new InvalidOperationException("Empty order response.");
}
```

This shows the idempotency contract but does not implement retries by itself. If the client retries, it must send the same key for the same logical operation and the server must persist deduplication state. Generate the key once per business operation, not once per attempt.

- **What makes a failure retryable?** A known transient connection/timeout/429/503 condition may be retryable if the operation is idempotent; 400/401/403 and domain-validation errors generally are not retryable without changing the request/credentials. A timeout does not prove the server did not commit.

**Q26.10 [S] (Code) — Compression middleware not registered**

**What is missing from this pipeline, and where should compression be placed?**

```csharp
app.UseRouting();
app.UseEndpoints(...);
```

**Answer**

If ASP.NET Core response compression is intended, register the service before building the app and add the middleware before endpoint execution so it can wrap eligible responses. For example:

```csharp
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true; // review security implications before enabling broadly
});

var app = builder.Build();
app.UseResponseCompression();
app.UseRouting();
app.MapControllers();
```

Middleware placement relative to routing and other response-mutating components should follow the application's actual pipeline. Compression over HTTPS can create side-channel risks for mixed secret/attacker-controlled responses; enabling it requires content-specific review. Validate `Accept-Encoding`, resulting `Content-Encoding`, `Vary`, proxy behavior, and CPU impact.

---

### 27. Scenario-Based Interviews

These are longer interview prompts intended for a 20–40 minute discussion. Use a disciplined approach: restate the goal, clarify constraints, identify evidence, explain competing hypotheses, select a bounded mitigation, and define how success will be measured. Several scenarios intentionally revisit concepts introduced in earlier chapters, but they focus on cross-system execution and trade-offs rather than repeating definitions.

**Q27.1 [L] (Scenario) — Zero-downtime DNS provider migration**

**You need to migrate authoritative DNS providers with zero downtime. How would you plan and execute the migration?**

**Answer**

1. Inventory all records, TTLs, delegation, DNSSEC/DS state, email records, verification TXT values, and provider-specific alias/flattening features.
2. Export the current zone and validate an equivalent zone at the new provider; test each new authoritative server directly.
3. Lower relevant TTLs well in advance, remembering that already cached answers retain the previous TTL.
4. If DNSSEC is enabled, follow a provider-supported key/delegation transition plan; an invalid DS/DNSKEY chain can make answers fail validation.
5. Change registrar delegation, monitor responses through independent resolvers and affected networks, and keep both providers' zones synchronized until old delegation caches expire.
6. Test application traffic, mail flow, certificate validation, and service discovery. Maintain a rollback plan that accounts for delegation caching; rollback is not instantaneous either.

- **How do you verify propagation?** Query each authoritative server and independent recursive resolvers in multiple regions, confirm expected A/AAAA/CNAME and DNSSEC behavior, then probe the service through those answers. “Propagation checker” screenshots alone are not sufficient evidence.
- **What is the rollback trigger?** Widespread validation failures, incorrect answers, or measurable application impact that cannot be fixed within the agreed window. Preserve old zone operation and record the exact old delegation values.

**Q27.2 [L] (Scenario) — Fleet-wide TLS certificate rotation**

**You must rotate TLS certificates across a large fleet without downtime. What sequence and automation would you use?**

**Answer**

Inventory endpoints, certificate SANs, expiry, key ownership, issuer chain, TLS termination points, and clients with private trust stores. Automate renewal well before expiration and alert on both imminent expiry and renewal failures. If the CA changes, distribute trust first, then deploy new leaf certificates in canaries, verify real handshakes and served serial numbers, roll gradually, and retain a safe overlap before removing old trust. Include rollback, key compromise response, and validation from browser and service clients. Use control-plane reconciliation and audit logs so a manual change cannot silently drift.

- **How do you handle overlapping CA trust?** Add the new root/intermediate trust before leaf deployment, verify all client environments, rotate server leaves, then remove old trust only after old certificates are gone and cached/restarted clients are accounted for.
- **How would automation be tested?** Test failed issuance, partial rollout, expired credentials, broken chain, wrong SAN, unhealthy instance, and rollback—not just the successful renewal path.

**Q27.3 [S] (Scenario) — CDN cross-user data leak**

**A CDN serves one user's personalized response to another. How do you detect, contain, and prevent recurrence?**

**Answer**

Immediately disable shared caching for the affected route or bypass the edge cache, purge known affected objects, and assess the scope of exposure. Compare request identity, cache key, origin response headers, edge overrides, and cache logs. Ensure authenticated data is marked private or non-storable according to requirements, and create an allowlist for shared caching rather than caching every successful GET by default. Test the same URL as two users, anonymous and authenticated, and different roles; automate edge rule checks. Review logs for access to exposed content and follow incident/privacy notification procedures if necessary.

**Q27.4 [S] (Scenario) — Downstream outage triggers retry storm**

**A brief downstream outage triggers retries that make the outage worse. How do you recover resilience without removing retries entirely?**

**Answer**

Map retries across clients, gateways, services, queues, and SDKs. Calculate amplification from nested attempts and check whether work is duplicated. Set one retry owner per operation layer with semantic knowledge, enforce a total deadline and retry budget, use exponential backoff/jitter and `Retry-After`, and introduce concurrency limits/circuit breaking or load shedding where sustained overload exists. Preserve retries for safe transient operations and require idempotency protection for writes. Test brownouts and recovery load, not just full outages.

**Q27.5 [S] (Scenario) — P99 latency worse in one region**

**P99 latency is significantly worse in one region. How would you investigate and choose a fix?**

**Answer**

Break down the regional distribution by DNS result, IPv4/IPv6, edge PoP, cache hit, TLS/connection reuse, gateway upstream timing, origin region, service queue time, and downstream dependencies. Check packet loss, retransmissions, connection pool queues, resource saturation, retry count, and release skew. Use synthetic probes and actual request traces from the affected geography. Fix the proven bottleneck—routing, regional capacity, DNS, dependency locality, pool saturation, or payload/render behavior—and compare P50/P95/P99 and error rates after rollout. Averages can hide tail latency and retry amplification.

**Q27.6 [S] (Scenario) — Cannot open new connections after runtime**

**A service can open connections initially but fails after running for hours. How do you diagnose and prevent it?**

**Answer**

Determine whether the failure is local socket/ephemeral-port exhaustion, file-descriptor exhaustion, connection-pool saturation, DNS failure, remote connection limits, or ephemeral NAT capacity. Inspect socket states, FD usage, pool wait time, active requests, outbound connection creation rate, exceptions, and target distribution. Look for per-request `HttpClient`/handler creation, undisposed responses/streams, unbounded concurrency, and long calls. Correct lifecycle and pool settings, add explicit timeouts and bulkheads, load-test realistic concurrency, and alert on resource exhaustion before users see failures.

**Q27.7 [S] (Scenario) — Logout does not revoke another device**

**A user logs out but the same session remains valid on another device. How should revocation work?**

**Answer**

First clarify whether logout means ending the current browser session, invalidating all sessions, or revoking refresh/access tokens. For server-side sessions, revoke the targeted session in the shared store and invalidate dependent caches. For token-based access, short-lived access tokens plus refresh-token rotation/revocation reduce exposure; immediate access-token revocation requires introspection, a denylist/version check, or key-wide revocation with broader impact. Expose per-device session management where required and define propagation delay, offline behavior, and auditability. Deleting one browser's cookie does not revoke a token copied elsewhere.

- **Server-side versus token revocation:** Server-side state offers prompt revocation but adds availability/latency dependence; self-contained tokens scale well but are valid until expiry absent a central check. Pick based on revocation requirements and risk, not ideology.

**Q27.8 [S] (Scenario) — Large upload has memory spikes and timeouts**

**A large upload creates memory spikes and timeouts at both the edge and origin. How would you redesign it?**

**Answer**

Trace the bytes across browser, CDN/gateway, Kestrel, application, and storage; locate buffering and timeout boundaries. Stream request content, align size limits at every layer, set upload-specific timeout/rate limits, and avoid deserializing or buffering the whole body when not required. For very large files, consider direct-to-object-storage uploads using short-lived scoped signed URLs, followed by a metadata/finalization request. Validate size, type, checksum, and authorization; quarantine content where needed. Test slow clients, concurrency, partial transfer, and cleanup of abandoned uploads.

**Q27.9 [S] (Scenario) — Millions of WebSocket connections across regions**

**You need to support millions of WebSocket connections across regions. What architecture and recovery behavior would you design?**

**Answer**

Plan connection capacity per edge/region and server, file descriptors, memory per connection, network egress, fan-out rates, and reconnect surge. Use stateless or reconstructible connection gateways while storing subscriptions and durable events in appropriate shared systems. Add admission controls, heartbeat policy, backpressure, payload limits, and regional isolation. On failover, clients reconnect with jitter and credentials, resume from a durable cursor, and deduplicate messages by stable ID. Do not promise global total ordering unless the backing messaging/data system implements it. Load-test one-region loss and mass reconnection.

- **How do you preserve ordering?** Define the ordering domain (entity/partition versus global), attach sequence/version information, and reject or reconcile gaps. A reconnect may replay duplicates, so clients and consumers must be idempotent.

**Q27.10 [S] (Scenario) — Good average, poor regional P99**

**A global API has good average latency but poor P99 in one geography. How do you improve it at reasonable cost?**

**Answer**

Use the same diagnostic path as Q27.5 but evaluate economics explicitly: edge caching for safe public reads, connection reuse, request coalescing, dependency localization, capacity scaling, better routing, and removal of sequential round trips. Avoid deploying a full new region if the tail is caused by one downstream timeout or client retry policy. Test with a representative regional load and compare latency/error/cost by operation class. Roll out the least complex change that addresses the measured cause.

**Q27.11 [S] (Scenario) — Inconsistent API error formats**

**Different services return different error formats. How would you standardize errors and enforce the contract?**

**Answer**

Create a platform contract for media type, stable fields, status mapping, validation errors, correlation IDs, and disclosure restrictions. Problem Details is a useful base, but extensions should be documented. Provide shared exception-to-response middleware, API schema examples, contract tests, and linting; the gateway can add correlation metadata but should not rewrite domain failures blindly. Migrate versioned APIs with a compatibility window and dashboard conformance. Never return raw stack traces or sensitive downstream payloads.

**Q27.12 [S] (Scenario) — Requests cannot be traced across services**

**A request cannot be traced across services, slowing incident response. What would you add?**

**Answer**

Instrument inbound/outbound HTTP and supported database/messaging spans using OpenTelemetry, propagate W3C trace context, and include a business correlation ID where needed. For queues, embed trace context in message metadata and create consumer spans; for fire-and-forget work, explicitly propagate/link context and handle background work as a first-class operation. Ensure proxies preserve or correctly regenerate tracing headers, configure sampling and retention, and avoid high-cardinality sensitive attributes. Visualize a service dependency map and latency waterfall while keeping logs and trace IDs searchable.

- **How should it be visualized?** Show the request span tree, time spent in each service/dependency, errors, retries, and queue wait. A topology graph complements rather than replaces per-request traces.

**Q27.13 [S] (Scenario) — CDN serves stale content**

**A CDN continues serving old content after an update. How do you diagnose and reduce recurrence?**

**Answer**

Inspect response `Cache-Control`, Age, ETag, `Vary`, cache key, surrogate tags, purge result, browser cache, service-worker cache, and stale-serving policy. Determine whether the asset URL is reused with new bytes. Prefer hashed filenames for immutable assets, revalidate HTML/manifests, and issue a scoped purge for mutable data. Check all regional PoPs and downstream caches. Add deployment tests that verify the new version through a cold cache and warm cache and keep old hashed assets accessible while cached HTML may refer to them.

**Q27.14 [S] (Scenario) — Compression side channel**

**An attacker can infer secrets from compressed authenticated responses. What is the attack and how would you mitigate it?**

**Answer**

A BREACH-like attack exploits observable compressed response length when a secret and attacker-influenced values appear together. Repeated chosen inputs may reveal information bit by bit. Confirm whether the attacker can cause repeated requests and observe response sizes; remove secret reflection and attacker-controlled content from the same compression context, disable compression for affected response types if necessary, add rate/response controls, and keep secrets out of URLs. TLS does not hide ciphertext length. Mitigation should be based on a threat model and regression-tested across proxy compression layers.

**Q27.15 [S] (Scenario) — Host manipulation redirects users**

**An attacker manipulates Host so a password reset link points to an attacker-controlled domain. How do you detect and fix it?**

**Answer**

Search all absolute URL generation paths—password reset, account activation, OAuth/OIDC redirects, email links, canonical URLs, cache keys, and redirects—for use of `Request.Host` or forwarded host. Reproduce with an unrecognized Host at ingress and directly against the origin where possible. Enforce host allowlists, use configured canonical public origins for security-sensitive links, and sanitize forwarded headers at the trusted edge. Audit for open redirects and cache poisoning that share the same authority confusion. Add automated Host-header tests and log rejected hosts without reflecting them into responses.

**Q27.16 [L] (Scenario) — mTLS for every browser connection**

**Security proposes requiring mTLS for all browser-facing connections. What makes this difficult, and what would you propose?**

**Answer**

mTLS in browsers requires client certificates to be provisioned and selected by the user's OS/browser, which is difficult for unmanaged devices, public users, mobile clients, and certificate renewal/revocation. It can fit managed enterprise devices or high-assurance B2B access, but is not a universal substitute for user authentication. Propose standard server TLS plus OIDC/OAuth user authentication, phishing-resistant MFA/passkeys, risk-based controls, and optionally device certificates/mTLS on managed-device or service-to-service paths. Be clear which identity each control proves.

**Q27.17 [L] (Scenario) — Legacy app behind CDN and proxies**

**A legacy app assumes direct client connectivity but must move behind several proxies and a CDN. What do you test and how do you migrate safely?**

**Answer**

Inventory assumptions about Host, scheme, client IP, request body limits, connection persistence, timeout, redirects, absolute URL generation, cacheability, WebSocket/streaming, header size, and TLS client identity. Route a canary slice through the new chain, verify proxy trust and request normalization, and compare logs/traces and client-visible behavior. Restrict direct origin access after validating the edge path; maintain rollback and compatibility for existing clients. Introduce layers incrementally rather than changing DNS, TLS, caching, and routing simultaneously.

**Q27.18 [L] (Scenario) — Separate CDN policies**

**How would you separate CDN policy for static, public API, and personalized content?**

**Answer**

Static content with content-hashed URLs can use long immutable caching. Public API responses need route-specific freshness, validators, explicit variant keys, and limits on query/header variance. Personalized/authenticated routes should bypass shared caching or use a purpose-built signed-object scheme with explicit authorization lifetime. Enforce route classes in configuration and CI, test two identities against the same key, monitor authenticated cache hits, and ensure fallback/error pages do not accidentally become shared cache entries.

**Q27.19 [L] (Scenario) — Inconsistent timeout and retry standards**

**Services have inconsistent timeout, retry, and error semantics. Which platform standards would you introduce without suppressing valid local choices?**

**Answer**

Define baseline deadline propagation, retry eligibility, max attempts/backoff, idempotency, circuit/bulkhead conventions, status/error schema, trace propagation, and telemetry. Supply reviewed client libraries and templates but allow exceptions where the dependency contract, workload, or latency goal requires them. Require an explicit rationale and tests for exceptions. Audit nested retry amplification and enforce standards through static checks and runtime dashboards rather than a single inflexible global timeout.

**Q27.20 [L] (Scenario) — Active-active conflict**

**Two regions accept writes to the same logical entity and clients can move between regions. How do you handle conflicts?**

**Answer**

First state the consistency requirement and whether concurrent writes must be serialized. Options include routing writes for an entity to one leader, using optimistic concurrency (`ETag`/`If-Match`), serializable/consensus-backed coordination, or domain-specific merge rules. Last-write-wins is acceptable only when losing a concurrent update is explicitly acceptable and ordering metadata is trustworthy. Track operation IDs, versions, replication lag, duplicate retries, and conflict rates; expose 409/412 or a merge workflow rather than silently overwriting data.

**Q27.21 [L] (Scenario) — Edge provider lock-in**

**Edge services reduce latency but create provider dependence. Which exit costs matter, and how do you mitigate them?**

**Answer**

List proprietary edge code, security rules, cache keys/tags, image processing, identity integration, certificate automation, logs, routing, and purge interfaces. Keep portable request semantics and origin APIs, version configuration as code, export logs and policies, and test a fallback hostname/origin periodically. Consider multi-provider operation only if failover or resilience requirements justify duplicated configuration, inconsistent caching, and extra testing cost. The goal is a credible exit path, not abstract portability at any price.

**Q27.22 [A] (Scenario) — Choose the global ingress stack**

**For a new global system, how would you choose between a load balancer, API gateway, CDN, and WAF, and decide what belongs at the edge versus origin?**

**Answer**

Start from requirements rather than products:

- **CDN:** cacheable content delivery and edge proximity.
- **WAF/DDoS controls:** filtering and absorbing malicious traffic near ingress.
- **Global/regional load balancer:** health-based traffic distribution and instance/region selection.
- **API gateway:** API-specific routing, authentication integration, quotas, and contract policy.
- **Origin application:** domain authorization, business rules, durable operations, and data consistency.

Some products combine these capabilities. Assign ownership for TLS termination/re-encryption, request normalization, forwarded headers, rate limits, timeouts, retries, cache policy, tracing, and error mapping. Keep security enforcement at the edge as defense in depth but do not rely on an edge check alone if origin access can bypass it. Choose based on latency, threat model, compliance, protocol needs, region behavior, provider resilience, operational skills, and cost. Validate the design with threat modeling, chaos/failover tests, and a traceable request from client to data store.
