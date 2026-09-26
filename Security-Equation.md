# Security Equation

The core model in this series is simple:

```text
Security = Prevention + Detection + Response
```

This is not just a slogan. It describes how security really works in practice.

---

## The Three Parts

```text
+-------------------+     +-------------------+     +-------------------+
|    Prevention     |  +  |     Detection     |  +  |     Response      |
+-------------------+     +-------------------+     +-------------------+
```

### 1. Prevention
Prevention is about making it harder for attackers to succeed.

This includes controls such as:
- identity and access management
- endpoint protection
- network segmentation
- application security
- data protection

Most prevention controls try to stop the attacker from getting in or causing damage.

---

### 2. Detection
Detection is about understanding that something bad has happened.

This includes:
- monitoring
- alerting
- log correlation
- anomaly detection
- threat hunting

Detection tells you: “Something is wrong. Look deeper.”

---

### 3. Response
Response is what you do after detection.

This includes:
- triage
- investigation
- containment
- remediation
- recovery
- notification, if required

That is the focus of this Wiki.

---

## Where Response Fits

```text
Attack starts
      |
      v
Detection notices something
      |
      v
Response begins
      |
      +--> Triage
      +--> Investigation
      +--> Containment
      +--> Remediation
      +--> Recovery
```

If you only focus on prevention, you will still eventually face incidents.
If you only focus on detection, you still need a strong response process.

---

## Why This Matters

A strong security program does not try to rely on one part only.

It uses:
- **Prevention** to reduce likelihood
- **Detection** to reduce time to discovery
- **Response** to reduce damage and recovery time

---

## Next Page

[Response Basics](Response-Basics)
