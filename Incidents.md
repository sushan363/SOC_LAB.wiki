# Incident #003 — Brute Force Attack (T1110.001)

**Date:** 2026-10-29
**Analyst:** Sushan
**Status:** Closed
**Severity:** Medium

---

## Simulating Brute Force Attacks

### Creating numerous accounts in Windows and Ubuntu for spray attacks, generating one failed attempt per account

<img width="860" height="325" alt="Account creation" src="https://github.com/user-attachments/assets/c4133d0b-459a-4a5b-b93a-3ec3fb88baf1" />
<img width="813" height="284" alt="Account creation" src="https://github.com/user-attachments/assets/94cb85b0-4c85-4051-bf39-0a1759af6ff7" />

### Verifying login attempts

<img width="1436" height="942" alt="Login attempt verification" src="https://github.com/user-attachments/assets/55562828-98ef-4c94-8e67-105130538b97" />

This SPL query detects failed login attempts and helps identify potential brute-force attacks, password guessing, or unauthorized login attempts. It does **not** pick up password spray attacks — see below.

### Verifying password spray detection

<img width="1436" height="913" alt="Spray detection" src="https://github.com/user-attachments/assets/b1545473-5bbc-4b24-b1da-fcbc61fa9575" />

### Creating the brute-force attack

<img width="797" height="955" alt="Brute force setup" src="https://github.com/user-attachments/assets/bb1fbca4-fb8c-49ff-9a4c-2436bb190e95" />
<img width="1155" height="450" alt="Brute force execution" src="https://github.com/user-attachments/assets/0c417e85-a74c-4252-8c85-dae9c4704843" />

### Simulating brute-force attacks and creating alerts using Hydra in Kali

Created a password list file to run against accounts across endpoints on the same network.

<img width="921" height="562" alt="Hydra password list" src="https://github.com/user-attachments/assets/39a848ca-51ac-4508-9e23-345c633aec30" />

**Search query and logs:**

<img width="1243" height="549" alt="Search results" src="https://github.com/user-attachments/assets/7eca5d2a-96d4-49a0-96fa-ec0eba02f51c" />

**Alert created:**

<img width="801" height="1023" alt="Alert configuration" src="https://github.com/user-attachments/assets/b9ef15bc-f917-4a7c-98bd-f606ba38d2a7" />

---

## Investigation

### 1. Preparation

**Detection rule:**

```spl
(index=main source="WinEventLog:Security" EventCode=4625)
OR (index=main host=ubuntu source="/var/log/auth.log")
earliest=-5m@m latest=@m
| eval win_user=mvindex(Account_Name,-1)
| rex "for (invalid user )?(?<lin_user>\S+) from (?<lin_src>\d+\.\d+\.\d+\.\d+)"
| eval user=coalesce(win_user, lin_user)
| eval src=coalesce(Source_Network_Address, lin_src)
| where isnotnull(user) AND isnotnull(src)
| stats count AS attempts BY user, src
| where attempts>=5
```

**Telemetry:** `WinEventLog:Security` + `/var/log/auth.log`

**Baseline:** Not established — this is the first brute-force test run against these hosts, so there is no prior "normal failed-login volume" to compare against. Noting this as a gap: in a real environment, at least a week of baseline would be needed before trusting a static threshold.

### 2. Detection & Analysis

**Trigger:** Alert `BRUTEFORCE - Multiple Failed Attempts, Single Account` fired at **2026-10-31 11:10:00 AEST**, on `user=bfuser`, `src=<Kali IP>`.

**Precursor or indicator?** Indicator — the failed logon events had already occurred; this is not a sign something might happen, it is evidence an authentication attack was actively in progress.

**Initial triage (in order):**

1. Confirmed the alert's search actually matched raw events (did not trust the alert blindly) — ran the base query filtered to `user=bfuser`.
2. Checked timing between attempts to judge human vs. automated activity.
3. Checked whether any attempt *succeeded*, since that would change everything downstream.
4. Checked whether other accounts were touched (scope), to rule out this being wider than one targeted user.

**Evidence reviewed:**

<img width="1911" height="971" alt="Evidence table" src="https://github.com/user-attachments/assets/fcc31e3c-7138-4d70-8cfb-e7535cdd4416" />

**Timing analysis:** attempts were spaced roughly 50ms apart, consistent with an automated tool (Hydra) rather than manual entry — a human cannot type and submit credentials in sub-second intervals.

**False positives / dead ends:** `mvindex(Account_Name,-1)` extraction returned blank on the first run; nothing was extracted.

**Scope:** Ran the distinct-account query across both hosts — confirmed only `bfuser` was targeted; no evidence of lateral spread to other accounts.

**Severity justification:**

| Factor | Assessment |
|---|---|
| Functional impact | Low — single test account, no production service disrupted |
| Information impact | Moderate — if the final attempt succeeded, attacker credentials are valid; any data `bfuser` can access is exposed |
| Recoverability | Regular — single account, straightforward to disable/reset |
| **Priority** | **Medium** — failed-only brute-force, no successful login |

### 3. Containment, Eradication & Recovery

**3.1 Containment strategy**

No containment action was required to stop an active threat, since no login succeeded — this was a detection-validation exercise rather than a live compromise. The `bfuser` account was disabled as a precautionary step despite the Medium severity, to practice the full containment workflow.

**Why this strategy was chosen:** per NIST's containment criteria (potential damage, evidence preservation, service availability, resources required, effectiveness, duration), a failed-only brute-force against a single throwaway account presents minimal potential damage and no ongoing threat once the attack burst ended.

**3.2 Evidence preserved**

Splunk search results and timestamps captured in this report; alert's `fired_alerts` entry retained as the authoritative trigger record.

**3.3 Eradication**

Account access removed via the containment step above. No other artifacts (files, scheduled tasks, new accounts) were found during the scope check in section 2, so no further eradication was necessary.

**3.4 Recovery**

In a real environment, the account would be re-enabled only after a password reset. In this lab, it was re-enabled without a reset, since `bfuser` is a throwaway test account with no real access to protect.

### 4. Post-Incident Activity

The unified cross-platform detection (`stats count BY user, src`, threshold ≥5) correctly identified the attack and fired on the scheduled alert without requiring any manual search. The field-merging logic (`coalesce()` across Windows and Linux account fields) worked as designed once the extraction issue below was resolved.

**Tuning action:** _[not yet filled in — state what, if anything, was changed as a result of this finding]_

**Extraction issue, resolved:** the `mvindex(Account_Name,-1)` field came back blank on the first run. _[one sentence on what was found/changed to fix it]_

**Time to detect:** _[needs confirmation — see note below]_

### 5. Indicators of Compromise

| Type | Value |
|---|---|
| Target account | 'bob' 'ubuntu' |
| Source | _[Kali VM IP — pull from evidence table]_ |
| Tool signature | Hydra (inferred from ~50ms inter-attempt timing; not confirmed via process/banner evidence) |
| Platforms affected | Windows (RDP) and Linux (SSH) |

### 6. MITRE ATT&CK Mapping

| Tactic | Technique |
|---|---|
| Credential Access | T1110.001 — Brute Force: Password Guessing |