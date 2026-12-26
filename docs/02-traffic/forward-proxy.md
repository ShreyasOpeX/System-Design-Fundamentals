# Forward proxy and egress traffic

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A company can require its internal applications to contact outside APIs through an egress proxy, enforcing destination policy centrally.
- **Ingress:** incoming traffic.
- **egress:** outgoing traffic.
- **CONNECT:** an HTTP method commonly used to create a tunnel for HTTPS.
- A forward proxy represents clients; a reverse proxy represents servers. Do not assume a tunnel decrypts encrypted content.

### What, why and where

- A forward proxy represents clients to external destinations, unlike a reverse proxy which represents origin servers.
- Enterprises use egress proxies for destination policy, audit, network access and caching, while applications use them to centralize outbound routing.
- A proxy is not automatically a VPN; its scope and protocols depend on configuration.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Client explicitly configures proxy or traffic is transparently intercepted according to network policy.
- For plaintext HTTP a forward proxy processes absolute URI and forwards.
- HTTPS commonly uses CONNECT to establish a tunnel to destination host:port; without TLS interception the proxy cannot inspect encrypted HTTP content.
- Inspection requires deliberately trusted enterprise certificates and appropriate privacy/security controls.
- Egress authorization should check approved destination, avoid trusting arbitrary DNS resolution and restrict private/link-local access where appropriate.

```mermaid
flowchart LR
 A[Internal app / employee client] --> P[Forward proxy / egress policy]
 P -->|allowed destination| X[External API]
 P -->|denied| D[Policy rejection]
 X --> P
 P --> A
```

### Algorithms, design choices and worked example

**CONNECT:** establish TCP tunnel after policy check; client performs TLS handshake with external destination through tunnel. **Direct HTTP:** proxy may rewrite hop-by-hop headers and cache policy-permitted responses. **Routing:** allowlist host/port and enforce DNS/IP policy to reduce SSRF; validate redirects or disallow uncontrolled ones. **Pooling and limits:** outbound connection limits and per-host quotas avoid one external dependency saturating egress. Example: 100 Spring Boot replicas each open 20 sockets to provider →2,000 outbound connections; apply shared provider quota and per-replica pool headroom, not only outbound proxy connection count.

### Production failures and recovery

| Failure | Response |
|---|---|
| All outbound calls fail | Check proxy availability, authentication, DNS, routes and certificate chain; use redundant egress infrastructure not uncontrolled direct bypass. |
| CONNECT denied | Review destination policy and port; authorized allowlist changes, not blanket permit. |
| Egress saturation | Observe open sockets, per-host latency and queue; bound concurrency, scale proxy and enforce provider quotas. |
| TLS errors | Verify external certificate and corporate trust chain if inspection is authorized; never disable TLS validation. |
| Sensitive data in logs | Redact credentials/payloads, restrict logs and retention. |

### Interview questions and answers

**Q: Forward vs reverse proxy?** Forward represents clients and controls egress; reverse represents origins and controls ingress.

**Q: Does CONNECT decrypt traffic?** Not ordinarily; TLS remains between client and destination within tunnel.

**Q: Can this help SSRF prevention?** Central egress policy is one layer; application URL validation and network restrictions still needed.

### Related concepts and further reading

[Reverse proxy](reverse-proxy.md) · [DNS, TLS and HTTP](dns-tls-http.md) · [HTTP semantics RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
