# Incident Report Template (NIST SP 800-61 Rev. 2)

This is the template I use for every case file in `incidents/`. Each field has a short note on *why* it's there — not just what to type, so the template teaches the method instead of just collecting data.

Copy this file, rename it `incidents/00X-<technique-id>-<short-name>.md`, and fill it in **as you investigate**, not after. Writing it afterward from memory loses the false starts, which are the most valuable part.

---

```markdown
# Incident #00X — [Technique Name] ([MITRE ID])

**Date:** 
**Analyst:** Sushan
**Status:** Open / Contained / Closed
**Severity:** [Justify this in section 2 — don't just assign a label]

---

## 1. Preparation (reference)

What detection capability existed *before* this test ran? This isn't written fresh each time — it points back to what's already documented.

- Detection rule(s) in place: 
- Telemetry source(s): [e.g. Sysmon EventCode 1 via Splunk UF]
- Baseline / what "normal" looks like on this host: [If you don't know your baseline, say so — that's itself a finding]

---

## 2. Detection & Analysis

**This is the section that separates a real investigation from a copied template. Write your actual reasoning, in the order you actually thought it, including dead ends.**

### 2.1 Trigger
- What fired, exact timestamp: 
- How did you first notice it: [alert fired / you were watching the dashboard / you ran the search manually]

### 2.2 Precursor or indicator?
A precursor means something *might* happen (e.g. a scan, a suspicious download that hasn't executed). An indicator means something *has already* happened (e.g. a process already ran).
- Which is this, and why: 

### 2.3 Initial triage — show your work
List what you checked, **in the order you checked it**, and why you checked it in that order. This is the part most reports skip, and it's the part that proves you can think, not just read an alert.

1. 
2. 
3. 

### 2.4 Evidence reviewed
Paste or reference the actual raw events, not just "the alert." Screenshot paths go in `incidents/evidence/`.

- Raw Sysmon event: 
- Relevant fields (`Image`, `CommandLine`, `ParentImage`, `User`): 

### 2.5 False positives / dead ends
What did you initially suspect that turned out to be wrong, or what didn't fire that you expected to? **If nothing went wrong, say that explicitly** — don't just omit this section, because its absence reads as "I didn't actually investigate."

### 2.6 Scope
How many hosts/users/accounts are affected, and **how did you confirm that** (not just assume it)?

### 2.7 Severity / priority justification
Rate this using NIST's three factors, not a single gut-feel label:
- **Functional impact:** [none / minimal / significant / etc.]
- **Information impact:** [none / privacy breach / proprietary breach / integrity loss]
- **Recoverability:** [regular / supplemented / extended / not recoverable]
- **Resulting priority and why:**

---

## 3. Containment, Eradication & Recovery

### 3.1 Containment strategy
- Strategy chosen: 
- **Why this strategy over alternatives** (NIST criteria: potential damage, evidence preservation, service availability, resources/time needed, effectiveness, duration):

### 3.2 Evidence preserved
- What was collected, and how (hash, export, screenshot): 
- Where it's stored: 

### 3.3 Eradication
- Steps taken to remove the cause: 

### 3.4 Recovery
- Steps taken to restore normal state: 
- **How you verified the fix actually worked** — not just that you took the action:

---

## 4. Post-Incident Activity

**Almost everyone skips this phase. Don't.**

- What worked well in detection: 
- What detection gap did this reveal, if any: 
- Rule/config change made as a result (link to the diff/commit if applicable): 
- Rough time-to-detect / time-to-respond: 
- What I'd do differently next time: 

---

## 5. Indicators of Compromise (IOCs)

| Type | Value |
|---|---|
| Process | |
| Hash | |
| Other | |

---

## 6. MITRE ATT&CK Mapping

| Tactic | Technique |
|---|---|
| | |
```

---

## Why this template looks different from a platform walkthrough

Sections 2.3, 2.5, and 4 don't exist in most SOC-training-platform case templates, because those platforms already tell you the answer — you're filling in facts they revealed to you. This template forces you to document the **search path**, not just the destination, because that's what an employer is actually paying an analyst to do: figure out what happened when nobody tells you in advance.
