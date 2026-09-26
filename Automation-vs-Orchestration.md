# Automation vs Orchestration

A common question in modern security response is:

> Why not just automate everything?

The short answer is:

**Because you can only automate what you already expect.**

---

## The Spectrum

Security response usually falls on a spectrum between fully manual and fully automated.

```text
100% Manual                    Orchestration                     100% Automated
     |                                |                                |
Expert judgment            Human directs automated           Repeatable known
and gut feel               or semi-automated workflow        tasks handled
     |                                |                                |
     +--------------------------------+--------------------------------+
```

---

## Manual Response

Manual response looks like:
- analyst investigates by hand
- analyst decides each step
- actions are executed manually
- success depends heavily on individual expertise

This is necessary for:
- novel attacks
- ambiguous situations
- high-stakes decisions
- incidents that do not match known patterns

---

## Orchestration

Orchestration is not full automation.

It is more like:
- a human directing a sequence of actions
- a system carrying out the steps
- the human staying in control of the flow

A good analogy is an orchestra conductor:
- the conductor does not play every instrument
- the conductor decides what happens when
- the overall performance becomes coordinated

In security:
- the analyst or system decides the next phase
- orchestrated tasks are executed
- the process is more coordinated than fully manual work

```text
Human / system decides:
  - what to do next
  - which tool to use
  - which workflow to run
         |
         v
System executes orchestrated steps
         |
         v
Results come back
         |
         v
Next decision is made
```

---

## Full Automation

Full automation works best when:
- the event is known
- the response is repeatable
- the risk of acting automatically is acceptable

Examples:
- block a known malicious IP
- block a known-bad domain
- quarantine a file with a known malware hash
- auto-enrich an alert with reputation data

---

## Why We Can’t Automate Everything

In security, there are events we do not expect.

The video mentions two useful concepts:
- **black swan events** — rare, unexpected, hard-to-predict events
- **first-of-a-kind events** — things that have not been seen before

For those events:
- you may not have a playbook
- you may not have a script
- you may not know the correct response yet

So those situations often require:
- human judgment
- investigation
- improvisation
- post-incident learning to build future automation

---

## Practical Rule of Thumb

```text
Known and repeatable  --> automate
Known but controlled --> orchestrate
Unknown and novel     --> manual investigation, then document for future automation
```

---

## The Goal

The goal of modern SOAR-based response is not necessarily “100% automation.”

The goal is to move as much as safely possible toward automation, while keeping humans in control where judgment is required.

```text
Manual-heavy
   |
   v
Orchestrated
   |
   v
Partially automated
   |
   v
Highly automated for known patterns
```

---

## Next Page

[Breach Notification](Breach-Notification)