# Reliability

## What Is Reliability?

Reliability is the ability of a system to **work correctly** — performing its required function under stated conditions for a specified period of time. A reliable system:

- Does what it's supposed to do
- Tolerates user mistakes
- Handles unexpected load
- Prevents unauthorized access

> "Reliability is about being correct. Availability is about being up."
> A system can be available (up) but unreliable (giving wrong answers).

---

## Fault vs Error vs Failure

These three terms are often confused:

| Term | Definition | Example |
|------|------------|---------|
| **Fault** | A component deviating from its spec | A disk has bad sectors |
| **Error** | A discrepancy in the system state | Data corruption in memory |
| **Failure** | The system stops providing its required service | The database returns wrong data |

**Fault tolerance** means handling faults before they become errors or failures.

---

## Types of Faults

### Hardware Faults
- Disk failures (MTBF of HDDs is 10,000–50,000 hours)
- RAM bit flips (cosmic rays can flip memory bits!)
- Network cable failures
- Power outages

**Mitigation:** RAID, redundant power supplies, hot-swap hardware, cloud VMs

### Software Faults (Systematic Errors)
- A bug that crashes under specific input conditions
- Memory leaks
- A process that becomes unresponsive
- Cascading failures triggered by unexpected input

**Mitigation:** Testing, canary deployments, circuit breakers, timeouts, restart policies

### Human Errors
The leading cause of outages. Configuration errors, bad deployments, wrong commands.

**Mitigation:**
- Infrastructure as Code (IaC) — fewer manual changes
- Code review + automated testing
- Staged rollouts with canary/blue-green deployments
- Easy rollback mechanisms
- Read-only production access by default
- Runbooks and incident playbooks

---

## Fault Tolerance Techniques

### Redundancy
Run multiple copies of a component so that if one fails, others continue.

**Types:**
- **Active-Active**: All instances handle traffic simultaneously. Most efficient use of resources.
- **Active-Passive**: Primary handles traffic; standby is idle waiting. Faster failover, but wastes resources.
- **N+1 Redundancy**: Have one extra instance beyond what's needed. If N instances are needed, run N+1.

### Isolation (Blast Radius Reduction)
Contain failures so they don't spread.

```
Monolith failure:    Everything goes down 💥
Microservices:       Only the failing service is down ✅
```

**Bulkhead pattern**: Separate thread pools / connection pools for different services. If one saturates, others are unaffected.

### Idempotency
Operations that can be safely retried without side effects. Critical for reliability with retries.

```
Non-idempotent: POST /payments → charges credit card
                Retrying this twice = two charges! ❌

Idempotent:     POST /payments with idempotency-key=abc123
                Retrying returns same result, no double charge ✅
```

All write operations in a reliable system should be idempotent.

### Checkpointing and Recovery
Save progress periodically so that failures don't require starting over.

```
Long-running job: Process 10M records
Without checkpointing: Fails at record 9M → start over from 0
With checkpointing:    Fails at record 9M → restart from 8M checkpoint
```

### Graceful Degradation
The system continues with reduced functionality when components fail.

```
Normal state:   Product page shows: description + reviews + recommendations + inventory
Degraded state: Recommendation service is down →
                Product page shows: description + reviews + "Out of service" banner
                (Still usable, checkout still works)
```

---

## Chaos Engineering

**The practice of deliberately introducing failures to test a system's resilience.**

> "If it hurts, do it more often" — Netflix

### Chaos Monkey (Netflix)
Randomly terminates EC2 instances in production during business hours. Forces engineers to build resilient services.

### Principles
1. **Hypothesize about steady-state behavior**: "The system will continue serving requests normally"
2. **Vary real-world events**: Terminate instances, inject network latency, exhaust CPU
3. **Run experiments in production**: Staging doesn't capture all failure modes
4. **Minimize blast radius**: Start small, expand scope as confidence grows

### Tools
- Netflix Chaos Monkey
- Gremlin
- AWS Fault Injection Simulator (FIS)
- Chaos Mesh (Kubernetes)

---

## Failure Detection

Before you can handle failures, you need to detect them quickly.

### Health Checks
```
GET /health → 200 OK {"status": "healthy"}
             → 503 Service Unavailable (failing)
```

**Shallow health check**: Service is running (process alive)
**Deep health check**: Service and its dependencies are working (DB connected, cache connected)

### Heartbeats
Nodes periodically send "I'm alive" signals to a coordinator. If heartbeat stops, the node is presumed dead.

```
Node → Leader: heartbeat every 1 second
Leader: No heartbeat for 5 seconds → node is dead → trigger failover
```

Used by: Zookeeper, Kubernetes, distributed databases

### Circuit Breaker (see Microservices section for full coverage)
Tracks failure rate of outgoing calls. Opens circuit (fail fast) if failure rate exceeds threshold.

---

## The Reliability Engineering Role (SRE)

Google pioneered **Site Reliability Engineering (SRE)** as an engineering approach to operations.

Key SRE concepts:
- **Error budgets**: Defined by `100% - SLO`. Teams spend error budget on risk (deploys), not on failures.
- **Toil**: Repetitive operational work that should be automated
- **Postmortems**: Blameless analysis of incidents to prevent recurrence
- **Runbooks**: Step-by-step guides for handling common incidents

---

## Designing for Failure

> "Everything fails all the time" — Werner Vogels (CTO, Amazon)

Principles for designing reliable distributed systems:

1. **Assume failure will happen** — design for recovery, not prevention
2. **Fail fast** — detect failures quickly, don't let them linger
3. **Fail safely** — prefer unavailability over incorrect behavior
4. **Design for operability** — easy to monitor, debug, and fix
5. **Test your failure modes** — know what happens when DB goes down, network is slow, disk fills up

---

## Key Takeaways

1. **Reliability ≠ Availability** — a system can be up but wrong, or down but trustworthy when up
2. **Human error** is the leading cause of outages — reduce manual operations
3. **Idempotency** is essential for safe retries
4. **Redundancy + isolation** prevent single failures from becoming total failures
5. **Chaos engineering** proves reliability rather than assuming it
