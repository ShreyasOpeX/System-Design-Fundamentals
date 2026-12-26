# DNS, TLS and HTTP request lifecycle

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- When you open a website, the browser first finds an address, establishes a secure connection, and then sends an HTTP request.
- **DNS:** name-to-record resolution.
- **TTL:** how long a DNS answer may normally be cached.
- **TCP/UDP:** transport protocols.
- **QUIC:** secure transport over UDP used by HTTP/3.
- **TLS:** encrypts traffic and authenticates peers.
- **HTTP:** defines application methods, headers and responses.
- **ALPN:** negotiation of the application protocol during TLS.

### What, why and where

- DNS resolves human-readable names to records; TLS establishes encrypted authenticated transport; HTTP expresses application requests and responses.
- These are distinct layers: a successful DNS lookup does not prove that TCP is reachable, a valid TLS handshake does not prove authorization, and a 200 response does not prove the business operation was correct.
- Understand these before diagnosing LB/gateway failures.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- The stub resolver checks caches and asks a recursive resolver.
- On miss the resolver follows root, TLD and authoritative referrals, obtains A/AAAA or alias records and caches for TTL (negative caching may apply).
- Client connects to the address; TCP establishes a stream for HTTP/1.1 or HTTP/2, whereas HTTP/3 uses QUIC over UDP.
- TLS authenticates the peer with certificate-chain and hostname validation, negotiates keys and application protocol using ALPN (where applicable).
- HTTP/2 multiplexes streams over one TCP connection; TCP packet loss can delay them together.
- HTTP/3 uses QUIC streams to reduce cross-stream transport head-of-line blocking, not eliminate all application delays.

```mermaid
sequenceDiagram
 participant C as Client
 participant R as Recursive DNS
 participant D as Authoritative DNS
 participant E as Edge
 C->>R: Lookup api.example.com
 R->>D: Resolve via DNS hierarchy on miss
 D-->>R: Address and TTL
 R-->>C: Cached answer
 C->>E: Transport connection and TLS
 E-->>C: Authenticated encrypted channel
 C->>E: HTTP request
 E-->>C: HTTP response
```

### Algorithms, design choices and worked example

**DNS steering:** weighted responses distribute answers rather than per-request load; resolver caching means results are approximate. Low TTL improves agility but increases DNS lookups; real client caches and existing connections delay migration. **TLS:** terminate and re-encrypt where needed; use certificate automation and expiry alerts; mTLS authenticates both parties, not business authorization. **HTTP:** GET is intended safe and idempotent, PUT and DELETE idempotent by intended semantics, POST generally not; transport failure leaves outcome unknown. Reuse connections; tune keepalive and establish end-to-end deadlines. For a 300 ms request budget, 30 DNS + 40 connect/TLS + 180 processing + 50 response leaves no retry headroom; caches and connection reuse avoid some setup for subsequent requests.

### Production failures and recovery

| Failure | Detection and remediation |
|---|---|
| NXDOMAIN or SERVFAIL | Inspect resolver and authoritative answers, delegation and record change; restore record, allow negative cache expiry. |
| Connect refused/timeout | Verify target health, routes, firewall and listener; distinguish no listener from dropped traffic. |
| Certificate expired / wrong hostname | Inspect presented chain, SNI and clock; renew correct certificate, never bypass verification in production. |
| HTTP/2 unexpected resets | Inspect GOAWAY, stream limits and proxy compatibility; retry safe, unprocessed streams under deadline. |
| DNS failover slow | Existing connections/cached records remain; provision redundant endpoints, use appropriate TTL and connection recovery. |

### Interview questions and answers

**Q: Does DNS perform perfect round robin?** No, resolver caching, client selection and existing connections skew distribution.

**Q: TLS termination vs passthrough?** Termination allows L7 inspection; passthrough preserves end-to-end TLS to backend but limits HTTP-level routing at that hop.

**Q: HTTP/2 vs HTTP/3?** Both support multiplexing; HTTP/2 is generally TCP-based, HTTP/3 QUIC-based.

**Q: What does 504 prove?** Only a gateway timed out waiting for upstream, not that the upstream operation failed or rolled back.

### Related concepts and further reading

[Load balancing](load-balancing.md) · [Reverse proxy](reverse-proxy.md) · [HTTP semantics RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) · [TLS 1.3 RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)
