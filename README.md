Welcome to the Splunk-soar- wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Splunk SOAR &amp; SIEM Security Operations Lab</h1>
<blockquote>
<p>Enterprise security and automated threat hunting infrastructure on Oracle Linux 9.8</p>
</blockquote>
<p>This wiki documents the architecture, disk layout, OS preparation, and installation steps for a co-located <strong>Splunk Enterprise (SIEM)</strong> and <strong>Splunk SOAR (On-Premises, unprivileged)</strong> home lab, plus the integration between the two.</p>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#1-infrastructure-architecture">Infrastructure Architecture</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#2-disk-partitioning-blueprint">Disk Partitioning Blueprint</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#3-base-os-preparation">Base OS Preparation</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#4-splunk-soar-accounts-and-filesystem">Splunk SOAR: Accounts and Filesystem</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#5-splunk-soar-installation">Splunk SOAR: Installation</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#6-splunk-enterprise-siem-installation">Splunk Enterprise (SIEM) Installation</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#7-service-management-cheat-sheet">Service Management Cheat Sheet</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#8-integrating-splunk-with-soar">Integrating Splunk with SOAR</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#9-loading-apps-in-soar">Loading Apps in SOAR</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#10-lab-baseline-summary">Lab Baseline Summary</a></li>
<li><a href="https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#11-troubleshooting-and-gotchas">Troubleshooting and Gotchas</a></li>
</ol>
<hr>
<h2>1. Infrastructure Architecture</h2>
<h3>System Profile</h3>

Item | Value
-- | --
Operating system | Oracle Linux 9.8 (binary compatible with RHEL 9)
Kernel | RHCK 5.14.x or UEK R8
Host platform | Type-1 hypervisor (Proxmox VE / VMware ESXi) or high-RAM physical workstation
Target block device | nvme0n1 (PCIe Gen4 SSD)
Static IP | 192.168.1.250/24


<hr>
<h2>11. Troubleshooting and Gotchas</h2>
<ul>
<li><strong><code>No space left on device</code> during extraction:</strong> the root volume is too small. Use the single large LVM root layout from section 2.</li>
<li><strong>Installer refuses to run:</strong> SOAR will not install as root. Run <code>soar-install</code> as <code>phantom</code>.</li>
<li><strong>Permission errors in SOAR:</strong> confirm <code>umask 0022</code> was set when creating the tree and that ownership is <code>phantom:phantom</code>.</li>
<li><strong>Port 8089 conflicts:</strong> Splunk Enterprise and the Universal Forwarder bundled with SOAR can both want the management port 8089 on one host. If either fails to start, check with <code>ss -tlnp | grep 8089</code> and move one instance to another port.</li>
<li><strong>Apps not showing after install:</strong> restart Splunk (<code>./splunk restart</code>).</li>
<li><strong>Connectivity test fails:</strong> verify the SOAR token, firewall ports (8443/8089), and that the automation user has the right roles.</li>
<li><strong>Don't commit secrets:</strong> keep admin passwords and API tokens (SOAR, VirusTotal) out of this repo.</li>
</ul>
<h2>Next Steps</h2>
<ul>
<li>[ ] Add YARA parsing scripts using the locally installed <code>yara</code> / <code>python3-yara</code></li>
<li>[ ] Build detections from Sigma rules converted with <code>sigma-cli</code></li>
<li>[ ] Write a first SOAR playbook (e.g., enrich <code>src_ip</code> with VirusTotal)</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Splunk SOAR & SIEM Security Operations Lab

> Enterprise security and automated threat hunting infrastructure on Oracle Linux 9.8

This wiki documents the architecture, disk layout, OS preparation, and installation steps for a co-located **Splunk Enterprise (SIEM)** and **Splunk SOAR (On-Premises, unprivileged)** home lab, plus the integration between the two.

## Table of Contents

1. [[Infrastructure Architecture](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#1-infrastructure-architecture)](#1-infrastructure-architecture)
2. [[Disk Partitioning Blueprint](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#2-disk-partitioning-blueprint)](#2-disk-partitioning-blueprint)
3. [[Base OS Preparation](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#3-base-os-preparation)](#3-base-os-preparation)
4. [[Splunk SOAR: Accounts and Filesystem](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#4-splunk-soar-accounts-and-filesystem)](#4-splunk-soar-accounts-and-filesystem)
5. [[Splunk SOAR: Installation](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#5-splunk-soar-installation)](#5-splunk-soar-installation)
6. [[Splunk Enterprise (SIEM) Installation](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#6-splunk-enterprise-siem-installation)](#6-splunk-enterprise-siem-installation)
7. [[Service Management Cheat Sheet](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#7-service-management-cheat-sheet)](#7-service-management-cheat-sheet)
8. [[Integrating Splunk with SOAR](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#8-integrating-splunk-with-soar)](#8-integrating-splunk-with-soar)
9. [[Loading Apps in SOAR](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#9-loading-apps-in-soar)](#9-loading-apps-in-soar)
10. [[Lab Baseline Summary](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#10-lab-baseline-summary)](#10-lab-baseline-summary)
11. [[Troubleshooting and Gotchas](https://claude.ai/chat/6876ed51-4a56-497f-9173-440d7b6fb90b#11-troubleshooting-and-gotchas)](#11-troubleshooting-and-gotchas)

---

## 1. Infrastructure Architecture

### System Profile

| Item | Value |
|---|---|
| Operating system | Oracle Linux 9.8 (binary compatible with RHEL 9) |
| Kernel | RHCK 5.14.x or UEK R8 |
| Host platform | Type-1 hypervisor (Proxmox VE / VMware ESXi) or high-RAM physical workstation |
| Target block device | `nvme0n1` (PCIe Gen4 SSD) |
| Static IP | `192.168.1.250/24` |

### Sizing Strategy

Splunk SOAR's unprivileged install is strict: it requires `umask 0022`, isolated execution contexts, and high file-handle/process limits.

The lab originally used a small **14.99 GiB root** with a separate `/u01` partition. During testing this failed with `No space left on device` while extracting the **~2.2 GB** SOAR tarball.

**Fix:** pool all remaining capacity into a single LVM root volume so `/opt`, `/tmp`, and `/home` share one large pool.

---

## 2. Disk Partitioning Blueprint

During the Oracle Linux 9.8 graphical installer, override automatic partitioning:

1. Go to **System > Installation Destination**.
2. Select `nvme0n1` (confirm the checkmark).
3. Under **Storage Configuration**, choose **Custom**, then click **Done**.
4. In Manual Partitioning, set *New mount points will use* to **Standard Partition**.
5. Add the boot partition:
   - Click **+** > Mount point `/boot` > Capacity `1024 MiB`
   - Set file system type to `xfs` (or `ext4`).
6. Switch the drop-down to **LVM**.
7. Create the `ol` volume group layout:
   - **+** > `swap` > `8 GiB` > name it `ol-swap`
   - **+** > `/` > capacity **blank** (uses all remaining space, roughly 45+ GiB) > name it `ol-root`
8. Set the file system type for all logical volumes to `xfs`.
9. Click **Done**, then **Accept Changes**.

---

## 3. Base OS Preparation

Log in as root (`su -`) after first boot.

### 3.1 Static Networking (NetworkManager)

Forwarders and indexers need a stable endpoint, so DHCP is replaced with a static address.

```bash
# Confirm the interface name
nmcli device status

# Apply static settings (assumed interface: ens160)
nmcli connection modify ens160 ipv4.addresses 192.168.1.250/24
nmcli connection modify ens160 ipv4.gateway 192.168.1.1
nmcli connection modify ens160 ipv4.dns "1.1.1.1,8.8.8.8"
nmcli connection modify ens160 ipv4.method manual

# Apply
nmcli connection up ens160
```

### 3.2 Firewall

```bash
# Splunk Web (8000) and management/API port (8089)
firewall-cmd --zone=public --add-port=8000/tcp --permanent
firewall-cmd --zone=public --add-port=8089/tcp --permanent

# Splunk SOAR HTTPS UI (lab choice: 8443)
firewall-cmd --zone=public --add-port=8443/tcp --permanent

firewall-cmd --reload
```

### 3.3 Developer Repositories and Tooling

```bash
# CodeReady Builder repo
dnf config-manager --set-enabled ol9_codeready_builder

# EPEL for Oracle Linux 9
dnf install -y oracle-epel-release-el9

dnf clean all
dnf makecache

# Build tools and analysis packages
dnf groupinstall -y "Development Tools"
dnf install -y python3-devel gcc gcc-c++ make git tcpdump wireshark-cli nmap yara python3-yara
```

> `sigma-cli` is a Python tool, so install it with `pip install sigma-cli` rather than `dnf`.

---

## 4. Splunk SOAR: Accounts and Filesystem

SOAR's unprivileged install uses a single OS account, `phantom`, and requires `umask 0022`.

### 4.1 Create the User and Directory Tree

Run as root:

```bash
umask 0022

groupadd phantom
useradd -g phantom -d /opt/phantom/home -m phantom
passwd phantom

mkdir -p /opt/phantom/apps
mkdir -p /opt/phantom/local_data/app_states
mkdir -p /opt/phantom/scm
mkdir -p /opt/phantom/spool
mkdir -p /opt/phantom/tmp
mkdir -p /opt/phantom/vault
mkdir -p /opt/phantom/var/log/phantom

# Log files required to avoid runtime errors
touch /opt/phantom/var/log/phantom/app_install.log
touch /opt/phantom/var/log/phantom/app_interface.log
```

### 4.2 Permissions

```bash
chmod 755 /opt/phantom
chmod 775 /opt/phantom/apps
chmod 775 /opt/phantom/local_data
chmod 775 /opt/phantom/local_data/app_states
chmod 770 /opt/phantom/scm
chmod 775 /opt/phantom/spool
chmod 770 /opt/phantom/tmp
chmod 775 /opt/phantom/vault
chmod 755 /opt/phantom/var/log
chmod 664 /opt/phantom/var/log/phantom/app_install.log
chmod 660 /opt/phantom/var/log/phantom/app_interface.log

# Remove inherited ACLs, then hand ownership to phantom
setfacl -b -R /opt/phantom
chown -R phantom:phantom /opt/phantom
```

---

## 5. Splunk SOAR: Installation

### 5.1 Download and Extract

As root:

```bash
cd /opt

# Get the download URL from the Splunk SOAR download page (unprivileged .tgz, ~2.2 GB)
wget -O splunk_soar-unpriv.tgz "<SOAR_DOWNLOAD_URL>"

# Extracts into ./splunk-soar
tar -xvzf splunk_soar-unpriv.tgz
chown -R phantom:phantom /opt/phantom
```

> The installer extracts to a `splunk-soar` folder. The commands below assume it ends up at `/opt/phantom/splunk-soar`. Adjust the path to match where yours lands.

### 5.2 Prepare Kernel and Limit Settings

SOAR spawns many Python worker processes, so default `ulimit` values must be raised:

```bash
cd /opt/phantom/splunk-soar

chmod +x soar-prepare-system soar-install

./soar-prepare-system --splunk-soar-home /opt/phantom --https-port 8443
```

### 5.3 Run the Installer as `phantom`

SOAR refuses to install as root:

```bash
su - phantom
cd /opt/phantom/splunk-soar

./soar-install --splunk-soar-home /opt/phantom --https-port 8443
```

Type `y` to accept the license. The installer sets up PostgreSQL, the web proxy, and a bundled Splunk Universal Forwarder inside `$PHANTOM_HOME`.

---

## 6. Splunk Enterprise (SIEM) Installation

Splunk Enterprise is co-located on the same host as the central log collector.

### 6.1 Get the Download Link

1. Go to <https://www.splunk.com/en_us/download/splunk-enterprise.html>.
2. Select **Linux** (64-bit, 4.x+/5.x+/6.x+ kernels).
3. Choose **`.tgz`** (about 1.7 GB).
4. Click the **wget** option and copy the command.

| Package | Size |
|---|---|
| `.tgz` | ~1711.85 MB (chosen) |
| `.rpm` | ~1629.01 MB |
| `.deb` | ~1354.36 MB |

### 6.2 Create the Service Account and Directory

As root:

```bash
groupadd splunk
useradd -g splunk -d /opt/splunk/home -m splunk
```

### 6.3 Download and Extract

```bash
cd /opt

# Paste the wget command from the Splunk download page
wget -O splunk-10.6.1.1-b2ae2962645c-linux-amd64.tgz "<SPLUNK_ENTERPRISE_DOWNLOAD_URL>"

# Extract into /opt (creates /opt/splunk)
tar -xvzf splunk-10.6.1.1-b2ae2962645c-linux-amd64.tgz -C /opt

chown -R splunk:splunk /opt/splunk
```

### 6.4 First Start

```bash
su - splunk
cd /opt/splunk/bin
./splunk start --accept-license
```

On first run you are prompted to create the admin account. **Nothing is echoed while you type the password.**

```text
Enter new administrator username: admin
Enter new password: ********
Confirm password: ********
```

When startup completes:

```text
Splunk Web interface is available at http://localhost:8000
```

From another machine browse to `http://192.168.1.250:8000`.

### 6.5 Enable Start on Boot

As root:

```bash
/opt/splunk/bin/splunk enable boot-start -user splunk
```

> **Lab alternative:** if you run Splunk as root instead of the `splunk` user, add `--run-as-root` to commands (see the cheat sheet). The dedicated `splunk` user is the better practice.

---

## 7. Service Management Cheat Sheet

| Action | Splunk SIEM (Enterprise) in `/opt/splunk/bin` | Splunk SOAR (via `phenv`) |
|---|---|---|
| Check status | `./splunk status --run-as-root` | `phenv splunk status` |
| Start | `./splunk start --accept-license --run-as-root` | `phenv splunk start` |
| Stop | `./splunk stop --run-as-root` | `phenv splunk stop` |
| Restart | `./splunk restart --run-as-root` | `phenv splunk restart` |

Without `--run-as-root` (when running as the `splunk` user), use the plain commands, for example `./splunk status`.

> **Note:** the SOAR column controls the Splunk instance bundled with SOAR via `phenv`. Verify the exact commands for the SOAR platform services against your installed version's documentation.

---

## 8. Integrating Splunk with SOAR

### 8.1 Install the Splunk Apps

From <https://splunkbase.splunk.com/> download and install on Splunk Enterprise:

- **Splunk App for SOAR**
- **Splunk App for SOAR Export**

Then **restart the SIEM** so the apps load:

```bash
cd /opt/splunk/bin
./splunk restart
```

### 8.2 Config Files Reference

The app's default configs live here:

```bash
cd /opt/splunk/etc/apps/phantom/default/
ls
```

```text
alert_actions.conf  collections.conf  inputs.conf   restmap.conf  transforms.conf
app.conf            data              phantom.conf  server.conf   web.conf
authorize.conf      eventtypes.conf   props.conf    tags.conf
```

### 8.3 Create the Automation Account in SOAR

1. In SOAR, create a dedicated **automation** user.
2. Assign the roles **Automation** and **Observer**.
3. Generate an **authentication token** for this user and copy it.

### 8.4 Add SOAR as a Server in Splunk

1. In Splunk, open the **Splunk App for SOAR** server configuration.
2. Add a new server (named `Main_SOAR` in this lab) using the SOAR address and the token from the automation user.
3. Set it as the **default/main server**.
4. Run **Test Connectivity**. Expected result:

```text
Splunk has tested connectivity for the following servers:
    Main_SOAR   Success
```

If the default server change succeeds you will see: *Splunk has updated the default server to SOAR.*

### 8.5 Send a Test Alert

Run this search in Splunk:

```spl
| makeresults
| eval foo="Hello Phantom"
| eval src_ip="1.1.1.1"
| table _time, foo, src_ip
```

Then:

1. Click **Save As > Alert**.
2. Add the trigger action to send to SOAR, using the **Default Server**.
3. Save, trigger it, and confirm a new event appears in SOAR.

### 8.6 Sync Severities and Playbooks

In the Splunk App for SOAR configuration, sync **severities** and **playbooks** from SOAR so they appear as options on alert actions.

### 8.7 Install the Splunk App in SOAR (Reverse Direction)

So SOAR can query Splunk and ingest events, install the **Splunk** app inside SOAR:

- **Publisher:** Splunk, **Vendor:** Splunk Inc.
- **App version:** 4.0.6, **Python version:** 3.13
- **Purpose:** update data on the device, plus investigate and ingestion actions

**Asset settings:**

| Field | Value |
|---|---|
| Asset Name | Choose carefully (cannot be changed later) |
| Device IP/Hostname | `192.168.1.250` |
| Port | `8089` (Splunk management port) |
| Username / Password | Splunk service account credentials |
| Verify Server Certificate | **Unticked** (lab uses a self-signed cert) |
| Ingest | `events` |

---

## 9. Loading Apps in SOAR

### VirusTotal

- Install the VirusTotal app from the SOAR app catalog.
- You need to **sign up for a VirusTotal account** to obtain an **API key**, then add it to the asset configuration.

---

## 10. Lab Baseline Summary

| Component | Directory | Port | Service account | Responsibility |
|---|---|---|---|---|
| Splunk Enterprise | `/opt/splunk` | 8000/TCP (Web) | `splunk` | Log collection, Sigma-based detections, alerting, dashboards |
| Splunk SOAR | `/opt/phantom` | 8443/TCP (HTTPS) | `phantom` | Case management, REST API ingestion, app connectivity, Python playbooks |
| Integration link | Local | 8089/TCP (HTTPS) | Automation/API accounts | Lets SOAR pull alerts from Splunk and Splunk push to SOAR |

---

## 11. Troubleshooting and Gotchas

- **`No space left on device` during extraction:** the root volume is too small. Use the single large LVM root layout from section 2.
- **Installer refuses to run:** SOAR will not install as root. Run `soar-install` as `phantom`.
- **Permission errors in SOAR:** confirm `umask 0022` was set when creating the tree and that ownership is `phantom:phantom`.
- **Port 8089 conflicts:** Splunk Enterprise and the Universal Forwarder bundled with SOAR can both want the management port 8089 on one host. If either fails to start, check with `ss -tlnp | grep 8089` and move one instance to another port.
- **Apps not showing after install:** restart Splunk (`./splunk restart`).
- **Connectivity test fails:** verify the SOAR token, firewall ports (8443/8089), and that the automation user has the right roles.
- **Don't commit secrets:** keep admin passwords and API tokens (SOAR, VirusTotal) out of this repo.

## Next Steps

- [ ] Add YARA parsing scripts using the locally installed `yara` / `python3-yara`
- [ ] Build detections from Sigma rules converted with `sigma-cli`
- [ ] Write a first SOAR playbook (e.g., enrich `src_ip` with VirusTotal)
