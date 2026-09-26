# SOAR

**SOAR** stands for:

**Security Orchestration, Automation and Response**

SOAR is a modern approach to making security response:
- faster
- more repeatable
- more consistent
- less dependent on manual heroics

---

## Why SOAR Exists

Traditional incident response often works like this:
- an alert comes in
- an expert looks at it
- they manually investigate
- they manually take action
- experience and gut feel matter a lot

That model has problems:
- it does not scale well
- it is hard to repeat
- it depends heavily on individual skill

SOAR tries to improve that model by adding:
- **orchestration**
- **automation**
- **case management**
- **playbooks**

---

## What SOAR Does

```text
Alerts from SIEM / XDR / SOC
                  |
                  v
             +-----------+
             |   SOAR    |
             | Case Mgmt |
             | Playbooks |
             | Workflow  |
             +-----------+
                  |
      +-----------+-----------+
      |                       |
      v                       v
Human review           Automated actions
      |                       |
      v                       v
Guided response      Block / isolate / query / contain
```

---

## Main SOAR Capabilities

### 1. Case Management
SOAR can:
- create cases
- assign owners
- track status
- prioritize incidents
- store investigation context

### 2. Orchestration
SOAR can guide a sequence of actions:
- what happens next
- who or what system acts
- in what order
- with what conditions

### 3. Automation
SOAR can automatically perform repetitive tasks:
- query a threat intelligence feed
- isolate a host
- block a malicious IP
- enrich an alert with context
- update a case with findings

### 4. Playbooks
Playbooks encode known response workflows:
- for phishing
- for malicious file detection
- for compromised credentials
- for network anomalies
- for ransomware indicators

---

## Why SOAR Helps Reduce Response Time

```text
Manual response:
Detect --> analyst investigates slowly --> manual action --> contain

SOAR-assisted response:
Detect --> case auto-created --> context auto-added --> playbook guides analyst --> automated actions --> faster containment
```

The goal is not necessarily to remove humans completely.

The goal is to:
- reduce manual busywork
- give analysts better guidance
- speed up routine actions
- preserve human judgment for complex situations

---

## What SOAR Is Not

SOAR is **not** magic.

It does not automatically solve every incident.

It is best used for:
- known patterns
- repeatable workflows
- context enrichment
- coordination across tools
- faster initial response

---

## Next Page

[Automation vs Orchestration](Automation-vs-Orchestration)
