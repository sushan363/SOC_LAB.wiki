# Incident #02 — Phishing Simulation and Endpoint Investigation (T1566.002)

**Date:** 2026-11-02
**Analyst:** Sushan
**Status:** Closed — Simulation Completed
**Severity:** Informational

---

## Simulating a Phishing Attack

### Preparing the isolated lab infrastructure

Configured an isolated lab environment consisting of Windows 10 Pro, Kali Linux and Ubuntu.

| Machine | Role | IP Address |
|---|---|---|
| Windows 10 Pro | Victim endpoint | `192.168.237.130` |
| Kali Linux | SMTP receiver and HTTP server | `192.168.237.131` |
| Ubuntu Linux | SIEM and monitoring | Lab network |

**Tools used:** Kali Linux, Windows 10 Pro, Python, aiosmtpd, Python HTTP server, Splunk Enterprise, Sysmon, Wazuh.

### Configuring the SMTP receiver

Configured a local SMTP receiver using Python's `aiosmtpd`.

**Listening port:** TCP 1025

The receiver was configured to accept the simulated email and save it as an `.eml` file.

| Field | Value |
|---|---|
| Sender | `it-security-lab@example.test` |
| Recipient | `bob@lab.test` |
| Subject | `[LAB] IT Security Notification` |

### Creating the phishing landing page

Hosted a harmless security-awareness landing page on Kali Linux.

**URL:** `http://192.168.237.131:8080/landing.html`

The page displayed:

```text
Security Awareness Simulation

This is a controlled phishing simulation.
No credentials have been collected.
```

The purpose was to generate and investigate user-interaction telemetry without collecting credentials or executing malicious code.

### Email retrieval and user interaction

The Windows endpoint retrieved the `.eml` file from the Kali HTTP server.

**Kali HTTP logs:**

```text
GET /inbox/message.eml HTTP/1.1 200
GET /inbox/message.eml HTTP/1.1 304
```

New Outlook subsequently opened:

```text
C:\Users\bob\Downloads\message.eml
```

Sysmon Event ID 1 was used to identify the Outlook process and its command-line arguments.

### Landing page access

Microsoft Edge accessed the simulated landing page.

**Kali HTTP log:**

```text
GET /landing.html HTTP/1.1 304
```

The HTTP 304 response indicates the browser used a cached copy of the resource. The server log confirms the Windows endpoint requested the landing page.

---

## Investigation

### 1. Preparation

**Telemetry sources:**

| Source | Purpose |
|---|---|
| Sysmon Event ID 1 | Process creation |
| Sysmon Event ID 3 | Network connections |
| Kali HTTP access logs | Requested resources and HTTP status |
| Splunk | SIEM investigation and correlation |
| Windows process command lines | Process execution context |

**Investigation objectives:**

1. Establish whether the email was retrieved and opened.
2. Identify whether the landing page was accessed.
3. Identify the process responsible for network connections.
4. Investigate PowerShell execution.
5. Identify unexpected outbound connections.
6. Determine whether there was evidence of malware execution or C2 communication.

### 2. Detection & Analysis

**2.1 Email retrieval and opening**

**Evidence:** Sysmon Event ID 1 identified:

```text
olk.exe "C:\Users\bob\Downloads\message.eml"
```

**Assessment:** The downloaded email was opened using New Outlook.

**2.2 Browser activity**

Sysmon Event ID 3 identified network connections:

| Field | Value |
|---|---|
| Host | `DESKTOP-LCCT0FP` |
| User | `bob` |
| Process | `msedge.exe` |
| Source IP | `192.168.237.130` |
| Destination IP | `192.168.237.131` |
| Destination Port | `8080` |
| Protocol | TCP |
| Initiated | `true` |

Ten Edge-to-Kali connections were identified in the grouped results.

**Assessment:** Consistent with the browser accessing the simulated landing page and associated HTTP resources.

**2.3 PowerShell investigation**

Reviewed Sysmon Event ID 1 for PowerShell execution. Commands identified:

```powershell
secedit /export
Get-Content
Select-String
Remove-Item
```

These commands were used to export and inspect local Windows security policy settings. The identified activity occurred before the landing-page access window.

No confirmed malicious PowerShell execution was established from the supplied evidence.

**2.4 Network investigation**

Reviewed Sysmon Event ID 3 to identify outbound connections during the investigation window.

**Observed network activity:**

| Process | Destination | Port | Assessment |
|---|---|---|---|
| `msedge.exe` | `192.168.237.131` | 8080 | Expected lab HTTP activity |
| `powershell.exe` | `192.168.237.131` | 1025 | Requires process-context verification |
| `svchost.exe` | `224.0.0.251` | 5353 | Consistent with mDNS |
| `svchost.exe` | `ff02::fb` | 5353 | Consistent with mDNS |
| `svchost.exe` | Link-local IPv6 | 5353 | Consistent with local discovery |

The PowerShell connection to TCP 1025 matched the lab SMTP receiver's listening port, but the exact process command line and parent process were not available to conclusively attribute it to the email submission.

No unexpected external destination or confirmed C2 communication was identified in the supplied results.

**2.5 False positives / dead ends**

- UDP 5353 multicast traffic was identified as normal mDNS activity.
- Multiple Edge connections were consistent with browser resource requests and caching.
- HTTP 304 responses were not treated as failed requests.
- A 404 response for `/inbox/message.email` resulted from requesting a non-existent filename.
- Earlier PowerShell security-policy queries were not linked to the phishing interaction.
- Cross-system timestamps were not fully reconciled. Kali and Windows/Splunk clocks must be verified before producing a definitive unified timeline.

### 3. Scope and Impact Assessment

| Factor | Assessment |
|---|---|
| Email retrieval | Confirmed |
| Email opened | Confirmed |
| Landing page accessed | Confirmed |
| Malicious executable | Not identified |
| Malicious PowerShell | Not established |
| Credential theft | No evidence |
| C2 communication | No evidence identified |
| Lateral movement | No evidence reviewed |
| Endpoint compromise | Not demonstrated |
| **Severity** | **Informational** |

**Severity justification:** This was an authorised simulation using benign content. User interaction was demonstrated, but no successful compromise was established.

### 4. Containment, Eradication & Recovery

**4.1 Containment strategy**

No production containment was required, as this was a controlled lab exercise. The Windows and Kali systems remained within the isolated lab network.

**4.2 Evidence preserved**

- Sysmon Event ID 1 results
- Sysmon Event ID 3 results
- Splunk search results
- Kali HTTP access logs
- Outlook process command line
- Network connection summaries

**4.3 Eradication**

No malicious executable or persistence mechanism was identified in the supplied evidence, so no malware eradication was required.

**4.4 Recovery**

The simulated environment remained available for further detection and investigation exercises.

### 5. Post-Incident Activity

The exercise successfully demonstrated the ability to:

- Generate and deliver a simulated phishing email
- Retrieve and open an `.eml` file
- Host a benign landing page
- Monitor user interaction
- Identify process creation through Sysmon
- Investigate outbound connections
- Correlate endpoint and server-side telemetry
- Document findings and assess potential compromise

**Detection improvements identified:**

1. Improve correlation between email retrieval, Outlook process creation and browser network activity.
2. Capture and retain full process command lines and parent-child relationships.
3. Verify PowerShell connections to unusual or unexpected ports.
4. Improve timestamp synchronisation across all VMs.
5. Expand monitoring for suspicious file creation and DNS activity.

### 6. Indicators of Compromise

No confirmed malicious indicators were identified.

| Type | Value | Classification |
|---|---|---|
| Test email sender | `it-security-lab@example.test` | Simulation |
| Test recipient | `bob@lab.test` | Simulation |
| Victim IP | `192.168.237.130` | Lab endpoint |
| Kali IP | `192.168.237.131` | Lab server |
| HTTP port | `8080` | Lab service |
| SMTP port | `1025` | Lab service |
| Process | `msedge.exe` | Expected browser activity |
| Process | `olk.exe` | Expected email application |

These are lab indicators and infrastructure details, not confirmed malicious IOCs.

### 7. MITRE ATT&CK Mapping

| Tactic | Technique |
|---|---|
| Initial Access | T1566.002 — Phishing: Spearphishing Link |
| Execution | T1204.001 — User Execution: Malicious Link |

**Note:** These techniques describe the simulated email and user interaction. No malicious payload execution was demonstrated.

### 8. Final Assessment

**Outcome:** Phishing simulation completed successfully.

The investigation confirmed email retrieval, email opening, browser communication and access to the controlled landing page. Sysmon and Splunk provided endpoint and network visibility, while Kali HTTP logs provided supporting evidence of the requested resources.

No successful compromise, credential theft, malware execution or C2 activity was demonstrated by the evidence reviewed.

**Final disposition:** Closed — Controlled simulation, no confirmed compromise.