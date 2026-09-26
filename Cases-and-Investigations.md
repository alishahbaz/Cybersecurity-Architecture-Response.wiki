# Cases & Investigations

When an attack or suspicious event is detected, the next step is often to turn it into a **case**.

A case gives the security team a structured way to track, investigate, and remediate an issue.

---

## How an Incident Becomes a Case

```text
Attack happens
      |
      v
Alarm / event generated
      |
      v
SIEM or XDR receives and analyzes data
      |
      v
If a real issue is suspected
      |
      v
Case is opened in case management / SOAR
      |
      v
Case is enriched with artifacts and indicators
      |
      v
Case is assigned to an analyst
      |
      v
Investigation begins
      |
      v
Remediation is performed
```

---

## Key Systems Involved

### SIEM
A **SIEM** (Security Information and Event Management) system:
- collects logs and events
- correlates data
- helps detect suspicious activity

### XDR
**XDR** (Extended Detection and Response) can:
- detect threats across multiple domains
- provide more context than a standalone SIEM
- sometimes feed into case management systems

### SOAR
**SOAR** (Security Orchestration, Automation and Response) can:
- create cases
- assign cases
- enrich cases
- support investigation workflows
- trigger automated response actions

---

## What Is a Case?

A case is a structured record of an incident.

A good case usually includes:
- what happened
- when it was detected
- which systems are affected
- what evidence exists
- who is responsible
- what priority it has
- what steps have been taken

---

## Case Management and Enrichment

Modern systems can create the case automatically and also enrich it.

```text
SIEM / XDR detects issue
        |
        v
SOAR creates case
        |
        +--> adds artifacts
        +--> adds indicators of compromise
        +--> adds related events
        +--> adds affected systems
        |
        v
Analyst starts with useful context
```

This is important because it prevents the analyst from starting from zero.

Instead of:
> “We have a problem, figure it out”

They get:
> “We have a problem, here is what we already know”

---

## What Is Triage in This Context?

Before deep investigation begins, the team needs to decide:
- Is this valid?
- Is it severe?
- Does it need immediate action?
- Which case should come first?

This is the triage step.

---

## Why Dynamic Playbooks Matter

Analysts need guidance.

A **playbook** is a set of steps to follow for a given type of incident.

But a good modern playbook is not always fully static.

### Static playbook
```text
Step 1
Step 2
Step 3
Step 4
```
Every time, the same steps.

### Dynamic playbook
```text
Start here
   |
   +--> If condition A is true, do task X
   +--> If condition B is true, do task Y
   +--> Based on result, choose next path
```

That flexibility is important because incidents rarely follow exactly the same pattern every time.

---

## Dynamic Playbooks in Practice

A dynamic playbook helps guide the analyst:
- what to check first
- what commands or procedures to run
- what results mean
- what to do next

This is especially useful when:
- the analyst is less experienced
- the incident is unfamiliar
- the response needs to be consistent
- the organization wants to reduce dependence on one “hero” expert

---

## Investigation Outcome

The investigation should lead to:
- root cause or source of the problem
- scope of the incident
- necessary remediation steps

Examples:
- stop a data exfiltration channel
- isolate a compromised endpoint
- revoke stolen credentials
- patch a vulnerability
- recover services safely

```text
Investigation
      |
      v
Source identified
      |
      v
Remediation steps determined
      |
      v
Actions executed
      |
      v
Environment restored and protected
```

---

## Next Page

[SOAR](SOAR)
