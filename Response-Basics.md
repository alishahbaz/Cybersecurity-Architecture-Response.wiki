# Response Basics

Response is what happens after an incident is detected.

The goal is simple:
- understand the problem
- stop the damage
- remove the attacker
- restore normal operations

The problem is that in the real world, response is often slow.

---

## The Timing Problem

A common issue in security operations is that there is a long gap between:
- when the attacker actually gets in
- when the organization realizes it
- when the organization contains the incident

A simplified view:

```text
Time -->

[Reconnaissance]  [Attack begins]  ................  [We become aware]  ..........  [We contain incident]
                    |---------------------- MTTI ----------------------|----------- MTTC --------------|
```

Two important metrics:

| Metric | Meaning | Approximate value mentioned |
|--------|---------|-----------------------------|
| **MTTI** | Mean Time To Identify | about **200 days** |
| **MTTC** | Mean Time To Contain | about **70 days** |

Those numbers are meant to show a major operational challenge:
- attackers may be present for a long time
- even after detection, containment can take weeks

---

## What Response Looks Like in Practice

Response usually involves a centralized team, often the **SOC** — the Security Operations Center.

```text
Security domains send data upward
Identity / Endpoint / Network / App / Data
                          |
                          v
                   Centralized SOC
                          |
        +-----------------+-----------------+
        |                 |                 |
    Monitor          Detect anomalies     Respond
```

The SOC’s job is to:
- collect security information
- monitor for unusual behavior
- correlate alerts
- decide what needs response
- coordinate containment and remediation

---

## Incident Response (IR)

The traditional name for this activity is **Incident Response**, or **IR**.

A good incident response capability can significantly reduce the cost and damage of a breach.

But traditional IR often has weaknesses:
- it can be very manual
- it can depend heavily on individual experts
- it can be hard to scale
- it can be hard to make repeatable

---

## The Two Main Response Activities

### 1. Triage
Triage means deciding:
- Is this alert real?
- How serious is it?
- Which incidents should we handle first?

This term comes from healthcare: figuring out which patients need help first.

```text
Many alerts come in
        |
        v
Are they real?
   |          |
 No           Yes
  |            |
 Ignore      Prioritize
                   |
                   v
            Handle in order
```

### 2. Remediation
Remediation is fixing the problem.

Examples:
- block a malicious IP
- isolate an infected host
- disable compromised accounts
- patch a vulnerability
- stop a data leak
- restore services safely

---

## The Modern Goal

The modern goal of response is not just “react.”

It is to **shrink the time between detection and containment**.

```text
Old model:
Detect --> slow manual response --> contain after a long time

Better model:
Detect --> guided + assisted response --> contain faster
```

That is where modern tools and processes come in, especially **SOAR**.

---

## Next Page

[Cases & Investigations](Cases-and-Investigations)
