# SOC Analyst Home Lab — Sushan

> A self-built Security Operations Center lab where I designed, broke, fixed, and documented a working detection pipeline: Splunk SIEM, Splunk SOAR, Wazuh, Sysmon telemetry, original YARA/Sigma detection rules, and incident investigations run against my own simulated attacks using Atomic Red Team. This repository is both my build log and my case files.

I built this to practice the actual job of a SOC analyst, not just the tools. Every incident report in `incidents/` follows NIST SP 800-61 Rev. 2, and I wrote the analysis myself after running the attack blind against my own detections — I did not know in advance whether my rule would fire.

---

## Table of Contents

1. [Why I built this](#1-why-i-built-this)
2. [What I'm demonstrating](#2-what-im-demonstrating)
3. [Architecture](#3-architecture)
4. [Build log summary](#4-build-log-summary)
5. [Detection engineering](#5-detection-engineering)
6. [Incident response methodology (NIST SP 800-61)](#6-incident-response-methodology)
7. [Incident case files](#7-incident-case-files)
8. [Skills checklist, honestly assessed](#8-skills-checklist-honestly-assessed)
9. [What I'd do differently](#9-what-id-do-differently)
10. [Repository structure](#10-repository-structure)

---

## 1. Why I built this

[**Your words here.** A couple of sentences on what drew you to SOC work and why you built a lab instead of just doing certifications or courses. This is the first thing a recruiter reads — it should sound like you, not like a template. Example angle to react to or replace: "I wanted to understand the full path from a log line to a closed incident, not just memorize MITRE technique IDs."]

---

## 2. What I'm demonstrating

| Skill area | Evidence in this repo |
|---|---|
| SIEM administration | Splunk Enterprise + SOAR installed from scratch on Oracle Linux, indexes, receivers, service accounts — see `docs/build-log.md` |
| Multi-tool detection | Splunk and Wazuh running in parallel, compared on the same attacker behavior |
| Detection engineering | Original YARA rules (file-based) and Sigma rules (log-based), converted to SPL, mapped to MITRE ATT&CK — `detections/` |
| Adversary emulation | Atomic Red Team tests run against my own endpoint to generate real (not simulated-on-paper) attacker telemetry |
| Incident investigation | NIST-aligned case files in `incidents/`, written from my own triage, including false positives I actually hit |
| Automation | Splunk-to-SOAR and SOAR-to-Splunk integration, bidirectional data flow |
| Troubleshooting | Documented root-cause investigations — see `docs/troubleshooting.md` |

---

## 3. Architecture

```mermaid
flowchart LR
  subgraph Endpoints
    W["Windows 10 Pro<br/>Sysmon + Splunk UF + Wazuh agent<br/>+ Atomic Red Team"]
    U["Ubuntu<br/>Splunk UF + Wazuh agent"]
  end
  subgraph OL["Oracle Linux 9 — SIEM/SOAR"]
    S["Splunk Enterprise"]
    SOAR["Splunk SOAR"]
  end
  WZ["Wazuh server"]
  W -->|logs: TCP 9997| S
  U -->|logs: TCP 9997| S
  W -->|events: TCP 1514| WZ
  U -->|events: TCP 1514| WZ
  S <-->|alerts / forwarded SOAR data| SOAR
```

Full network details, IP plan, and port list: `docs/architecture.md`.

---

## 4. Build log summary

I documented the full install (Oracle Linux partitioning, Splunk Enterprise, Splunk SOAR unprivileged install, Wazuh, Sysmon, endpoint onboarding) in `docs/build-log.md`. Highlights worth a recruiter's time:

- Diagnosed a **silent firewall drop** on port 9997 using packet capture when `Test-NetConnection` only told me *that* it failed, not *why* — full writeup in `docs/troubleshooting.md#case-1`.
- Found and fixed a **DHCP address collision** that caused Wazuh agents to silently point at the wrong server.
- Caught a **forwarding configuration gap** where other data sources masked the fact that SOAR wasn't actually sending anything to Splunk — the dashboard looked populated, but the thing I'd configured wasn't working.

---

## 5. Detection engineering

### YARA (file-based detection)

| Rule | What it looks for | MITRE |
|---|---|---|
| `PS_Downloader_Pattern` | Combination of download + execute + obfuscation terms in a file | T1059.001 |
| `PE_Injection_API_Strings` | Windows executable referencing `VirtualAllocEx`/`WriteProcessMemory`/`CreateRemoteThread` | T1055 |

[**Your understanding, in your own words:** why does `PS_Downloader_Pattern` require matches from *three separate categories* (download, execute, obfuscation) instead of just one string? What would happen to the false-positive rate if I only required the download term? Write 2–3 sentences — this goes directly into the repo as your reasoning, not mine.]

### Sigma (log-based detection)

| Rule | Detects | MITRE | Converted SPL location |
|---|---|---|---|
| `ps_encoded.yml` | PowerShell with `-enc`/`-EncodedCommand` | T1059.001 | `detections/splunk/ps_encoded.spl` |
| `new_user.yml` | Local account created (4720) | T1136.001 | `detections/splunk/new_user.spl` |
| `schtasks_create.yml` | `schtasks /create` | T1053.005 | `detections/splunk/schtasks_create.spl` |
| `net_user_add.yml` | `net user ... /add` | T1136.001 | `detections/splunk/net_user_add.spl` |

**A real lesson from this build, not a textbook one:** `sigma-cli` converted my Sigma rules into detection *logic* only — no index, no source, no EventCode filter. I had to add those myself based on what fields actually existed in my Splunk data. This is worth stating plainly in interviews: **Sigma gives you portable logic, not a finished detection** — you still need to know your own data.

[**Your understanding:** in `ps_encoded.yml`, why did I write the condition as `selection_img and selection_cmd` (two separate blocks) instead of putting the `Image` and `CommandLine` conditions in one block? Think about what happens if a non-PowerShell process happened to contain the string `-enc` somewhere in unrelated output. One or two sentences.]

---

## 6. Incident response methodology

I follow **NIST SP 800-61 Revision 2**, the standard most SOCs reference for incident handling. I'm not using a vendor's custom template — I'm using NIST's four phases directly, because that's what translates across employers.

| Phase | What it means in my process |
|---|---|
| **1. Preparation** | Detection capability built *before* the incident: Sysmon config, Sigma rule, Splunk alert, baseline of normal host behavior. This is reference material, not written per-incident. |
| **2. Detection & Analysis** | The alert fires. I determine: is this a precursor (something *might* happen) or an indicator (something *did* happen)? I scope it — how many hosts, how do I know? I prioritize based on functional impact, information impact, and recoverability — not a severity label copied from a tool. |
| **3. Containment, Eradication & Recovery** | I choose a containment strategy and document *why* that one (NIST's criteria: potential damage, evidence preservation, service availability, time/resources, effectiveness, duration). Eradication removes the cause. Recovery restores service **and I verify the fix actually worked** — not just that I took an action. |
| **4. Post-Incident Activity** | The phase almost every junior analyst skips. What worked, what didn't, what detection gap existed, what rule change closes it, rough time-to-detect. |

[**Your understanding:** in your own words, what's the difference between a *precursor* and an *indicator*, and why does that distinction matter for how urgently you respond? This is a real NIST concept interviewers ask about — write your own explanation, don't just restate mine.]

Full incident report template, with every field explained: `docs/incident-report-template.md`.

---

## 7. Incident case files

| # | Technique | Status | Report |
|---|---|---|---|
| 1 | T1059.001 — PowerShell Encoded Command (Atomic Red Team) | In progress | `incidents/001-t1059-001-encoded-powershell.md` |

[More case files will be added as I run more Atomic Red Team tests against my detections.]

**What makes these different from a platform walkthrough (LetsDefend, TryHackMe, etc.):** I generated the attacker telemetry myself, against my own detection rule, without knowing in advance whether it would fire. Case file #1 documents a real investigation gap I hit — [**fill this in once we run the test**: what did you expect vs. what actually happened? One honest sentence here is worth more than a clean report.]

---

## 8. Skills checklist, honestly assessed

I'm listing what I can **actually do**, not what I've read about. This table gets updated as the lab grows.

| Skill | Can I do this unassisted? | Evidence |
|---|---|---|
| Write a Sigma rule from a MITRE technique description | [Your honest answer] | |
| Convert Sigma to SPL and adapt it to real data | [Your honest answer] | |
| Diagnose a silent network drop with packet capture | [Your honest answer] | |
| Write an incident report following NIST phases without a template | [Your honest answer] | |
| Explain containment strategy trade-offs | [Your honest answer] | |

[**I'm leaving this table mostly to you.** A recruiter trusts a self-assessed "not yet confident, here's what I'd need to learn" far more than a wall of green checkmarks. Fill in 2–3 rows honestly — I can help you phrase them professionally, but the assessment should be yours.]

---

## 9. What I'd do differently

[**Your words.** If you rebuilt this lab tomorrow, what would you change first? Static IPs from day one? A separate isolated VM for malware analysis before starting? This section signals maturity to a recruiter more than almost anything else in the repo — it shows you reflect on your own work.]

---

## 10. Repository structure

```text
soc-home-lab/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── build-log.md
│   ├── troubleshooting.md
│   └── incident-report-template.md
├── detections/
│   ├── yara/
│   ├── sigma/
│   └── splunk/
├── incidents/
│   └── 001-t1059-001-encoded-powershell.md
└── .gitignore
```

---

## A note on honesty

Everything in `incidents/` reflects what actually happened when I ran the test — including anything that didn't work the first time. I'm not editing out the false positives or the rule that needed tuning. If a technique didn't trigger on the first attempt, that's in the report, along with what I changed and why. That's the part of this repo I'd want an interviewer to read first.