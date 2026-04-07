# DNS — Domain Name System

## What Is DNS?

DNS translates human-readable domain names into IP addresses that computers use to communicate.

```
Browser types: www.google.com
DNS resolves:  www.google.com → 142.250.80.46
Browser connects: TCP to 142.250.80.46:443
```

DNS is the "phone book" of the internet. Without it, you'd have to remember IP addresses for every website.

---

## DNS Resolution Process

### Full Resolution (Cold Start)

```
User types: www.example.com

1. Browser checks its own cache
2. OS checks /etc/hosts file
3. OS queries Recursive Resolver (usually your ISP or 8.8.8.8)
4. Recursive Resolver checks its cache
5. If not cached:
   a. Resolver → Root Nameserver: "Who knows about .com?"
   b. Root → Resolver: "Ask TLD nameserver: 192.5.6.30"
   c. Resolver → TLD Nameserver (.com): "Who knows about example.com?"
   d. TLD → Resolver: "Ask authoritative NS: 205.251.196.1"
   e. Resolver → Authoritative Nameserver: "What's www.example.com?"
   f. Authoritative → Resolver: "142.250.80.46, TTL=300"
6. Resolver caches the answer and returns it to the user
```

### Hierarchy

```
. (root)
├── .com (TLD - Top Level Domain)
│   ├── example.com (Second Level Domain, managed by you)
│   │   ├── www.example.com (subdomain)
│   │   ├── api.example.com (subdomain)
│   │   └── mail.example.com (subdomain)
│   └── google.com
├── .org
├── .io
└── .uk
    └── .co.uk (country TLD)
```

---

## DNS Record Types

| Type | Purpose | Example |
|------|---------|---------|
| **A** | Maps domain to IPv4 | `www.example.com → 93.184.216.34` |
| **AAAA** | Maps domain to IPv6 | `www.example.com → 2606:2800:220:1::` |
| **CNAME** | Alias to another domain | `api.example.com → lb.example.com` |
| **MX** | Mail server | `example.com → mail.example.com (priority 10)` |
| **TXT** | Text data | SPF, DKIM, domain verification |
| **NS** | Authoritative nameservers | `example.com NS ns1.cloudflare.com` |
| **PTR** | Reverse DNS (IP → domain) | `34.216.184.93 → www.example.com` |
| **SOA** | Start of Authority | Zone metadata |
| **SRV** | Service location | `_http._tcp.example.com → host:port` |
| **CAA** | Certificate authority authorization | Which CAs can issue certs for this domain |

---

## TTL (Time To Live)

TTL controls how long DNS records are cached (in seconds).

```
www.example.com A 93.184.216.34 TTL=3600
                                     ↑
                              Cached for 1 hour
```

**Short TTL (60s):**
- Changes propagate quickly
- Useful before planned IP changes (lower TTL days before migration)
- More DNS queries = higher cost + load

**Long TTL (86400s = 24 hours):**
- Faster resolution (more cache hits)
- Less DNS load
- Changes take up to 24 hours to propagate globally

**Best practice:** Use long TTLs normally. Before a migration, lower TTL to 60s, wait for propagation, make the change, then increase TTL again.

---

## Authoritative vs Recursive DNS

### Authoritative DNS
Holds the actual DNS records for a domain. It's the final authority.

```
You own example.com → you configure records on:
  Cloudflare DNS, Route53 (AWS), Google Cloud DNS, etc.
These are your authoritative nameservers.
```

### Recursive DNS Resolver
Does the work of looking up records by querying the hierarchy. Caches results.

```
Common resolvers:
  8.8.8.8     → Google Public DNS
  1.1.1.1     → Cloudflare DNS (fastest public resolver)
  9.9.9.9     → Quad9
  Your ISP's  → Usually slower, may log queries
```

---

## GeoDNS

Returns different IP addresses based on the user's geographic location. Used for:
- Routing users to the nearest datacenter
- Geo-blocking (serving different content by country)
- Disaster recovery (route away from failing region)

```
User in Tokyo   → api.example.com → 203.0.113.1 (Tokyo DC)
User in London  → api.example.com → 198.51.100.1 (London DC)
User in NYC     → api.example.com → 192.0.2.1 (US-East DC)
```

**How it works:** DNS resolver's IP address is used to infer location (EDNS Client Subnet provides actual client IP).

**Providers:** AWS Route53 (Geolocation Routing), Cloudflare, NS1, Dyn

---

## DNS Load Balancing

Return multiple IP addresses for one name. Browser picks one (usually the first).

```
www.example.com → 1.2.3.4
               → 1.2.3.5
               → 1.2.3.6
```

**Weighted routing:** Different percentage of traffic to different IPs.

**Failover routing:** Return primary IP; if health check fails, return secondary.

**Latency-based routing (AWS Route53):** Measure latency from user's DNS resolver to each region and route to the fastest.

---

## DNS Security

### DNSSEC (DNS Security Extensions)
Adds cryptographic signatures to DNS records. Prevents DNS spoofing/poisoning.

```
Without DNSSEC: Attacker can inject fake DNS responses
With DNSSEC:    Records are signed; invalid signatures are rejected
```

**Problem:** Complex to deploy, not universally supported, adds overhead.

### DNS over HTTPS (DoH)
Encrypts DNS queries inside HTTPS, preventing ISPs or attackers from snooping on what domains you look up.

```
Traditional DNS: Queries sent in plaintext on UDP port 53 (visible to ISP)
DoH: Queries sent via HTTPS to 1.1.1.1 (encrypted, looks like normal HTTPS traffic)
```

Supported by: Chrome, Firefox, Cloudflare 1.1.1.1, Google 8.8.8.8

### DNS over TLS (DoT)
Similar to DoH but uses TLS on port 853 instead of HTTPS port 443.

---

## DNS in System Design: Common Patterns

### Service Discovery via DNS
In Kubernetes and microservices, DNS is used for service discovery:

```
service-a.default.svc.cluster.local → ClusterIP of Service A
```

This abstracts away changing pod IPs.

### DNS Failover Pattern
```
Primary DC healthy: api.example.com → 1.2.3.4
Primary DC down:    api.example.com → 5.6.7.8 (DR site, auto-switched by health check)
```

AWS Route53 supports health-check-based failover routing.

### Blue-Green Deployments
Use DNS to switch between environments:
```
api.example.com CNAME → blue.api.internal  (current production)
Switch to green:
api.example.com CNAME → green.api.internal (new version)
```

---

## DNS Propagation Time

When you update a DNS record:
1. Update propagates to authoritative nameservers instantly
2. But cached records in recursive resolvers expire based on TTL
3. Full propagation takes up to 48 hours (for long TTL records)

**This is why you must lower TTL before planned changes!**

---

## Key Takeaways

1. **DNS resolution is hierarchical**: Root → TLD → Authoritative → User
2. **TTL controls cache duration** — lower it before changes, raise it after
3. **GeoDNS** enables routing users to their nearest datacenter
4. **DNS is often overlooked as a bottleneck** — choose a fast authoritative provider (Cloudflare, Route53)
5. **DoH/DoT** provide privacy for DNS queries — increasingly used by browsers by default
