Welcome to the Splunk-SOAR-Lab wiki!

🏗️ 1. Infrastructure Architecture & Baseline Strategy


System Profile Matrix

• Target Operating System: Oracle Linux 9.8 (Application Binary Compatible with Red Hat Enterprise Linux 9)
• Kernel Baseline: Red Hat Compatible Kernel (RHCK 5.14.x) / Unbreakable Enterprise Kernel Release 8 (UEK R8)
• Host Hypervisor Deployment Platform: Type-1 Bare-Metal Hypervisor (Proxmox VE / VMware ESXi) or High-RAM Physical Workstation
• Primary Target Block Device ID: nvme0n1 (PCIe Gen4 Solid-State Drive)

Custom Sizing Strategy & Hardening Choices

The primary constraint of deploying Splunk SOAR on-premises as an unprivileged user is its rigid installation criteria. It requires strict directory permissions (umask 0022), heavily isolates execution contexts, and requires high background file-handle/process limits.
Initially, the lab was architected with a restrictive 14.99 GiB root disk footprint and a separated /u01 database mount partition. However, during runtime deployment tests, this layout threw disk-capacity exhaustion errors (No space left on device) during massive 2.2 GB compressed package extractions.
To solve this permanently, the design was optimized to pool all remaining physical drive capacity directly into a unified LVM root disk layout. This grants all shared directories (/opt, /tmp, /home) access to a massive shared storage array.

🎛️ 2. Step-by-Step Manual Disk Partitioning Blueprint

During the interactive Oracle Linux 9.8 Graphical Installer phase, the automated installation wizard was overridden in favor of a Custom LVM Partitioning Layout Engine.
1. Navigate to System > Installation Destination.
2. Select the target NVMe Standard disk (nvme0n1) ensuring a verification checkmark is present.
3. Under Storage Configuration, toggle the radio option from Automatic to Custom, then click Done.
4. In the Manual Partitioning UI screen, change the drop-down menu selection for New Mount Points Will Use to Standard Partition.
5. Add the Non-LVM Boot Layer:
	• Click + → Mount Point: /boot → Desired Capacity: 1024 MiB
	• Select the volume on the left pane and set the File System Type directly to xfs or ext4.
6. Switch the drop-down menu configuration selection over to LVM.
7. Deploy the core LVM Virtual Volume Group Layer (ol Volume Group):
	• Click + → Mount Point: swap → Desired Capacity: 8 GiB (Modify Name input on the right to: ol-swap).
	• Click + → Mount Point: / → Desired Capacity: Leave Completely Blank. (The installer engine will automatically vacuum all remaining unallocated hardware capacity—roughly 45.00+ GiB—and feed it to the system root array). Modify Name input on the right to: ol-root.
8. Ensure the File System Type drop-down menu for all logical LVM entries is set explicitly to xfs.
9. Click Done and confirm changes inside the Summary of Changes window pop-up box by selecting Accept Changes.

🚀 3. Post-Boot Base Operating System Preparations

Once the server image extraction routine finishes and boots into the terminal workspace shell, the underlying network, firewall boundaries, and software repositories must be tuned. Log into the console as the root user (su -) and execute the following configuration adjustments.

A. Apply Modern Static Network Architecture (NetworkManager CLI)

Because enterprise indexing tools and forwarders rely on a single, resilient endpoint address matrix to establish continuous log ingestion streams, dynamic DHCP leases are dropped:
bash
# Verify the precise physical network device descriptor name
nmcli device status

# Apply the strict laboratory networking parameters (Assumed interface: ens160)
sudo nmcli connection modify ens160 ipv4.addresses 192.168.1.250/24
sudo nmcli connection modify ens160 ipv4.gateway 192.168.1.1
sudo nmcli connection modify ens160 ipv4.dns "1.1.1.1,8.8.8.8"
sudo nmcli connection modify ens160 ipv4.method manual

# Force the physical device to recycle and mount the updated parameters
sudo nmcli connection up ens160
Use code with caution.

B. Harden Local System Firewall Boundary Interfaces

Open the network access ports required for Splunk dashboards, ingestion pipelines, and REST API syncs:
bash
# Open Splunk Enterprise Web Dashboard UI (8000) and API Ingestion Listener (8089)
sudo firewall-cmd --zone=public --add-port=8000/tcp --permanent
sudo firewall-cmd --zone=public --add-port=8089/tcp --permanent

# Open Splunk SOAR HTTPS Web UI Interface Port (Custom Lab Target: 8443)
sudo firewall-cmd --zone=public --add-port=8443/tcp --permanent

# Flush and cycle the configuration settings to enforce entries immediately
sudo firewall-cmd --reload
Use code with caution.

C. Activate Developer Channels and Threat Hunting Dependency Streams

Unlock the standard developer repositories to gather compiler packages and security tools (yara, tshark, sigma-cli):
bash
# Enable the integrated CodeReady Builder repository channel stream
sudo dnf config-manager --set-enabled ol9_codeready_builder

# Download and load the Enterprise Packages for Enterprise Linux (EPEL 9) release templates
sudo dnf install -y https://fedoraproject.org

# Synchronize the underlying package manager database index cache
sudo dnf clean all
sudo dnf makecache

# Extract core analysis toolsets, compiler suites, and packet-slicing packages
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y python3-devel gcc gcc-c++ make git tcpdump tshark wireshark-cli nmap yara python3-yara
Use code with caution.

🛡️ 4. Splunk SOAR File System & Security Matrix Configuration

Splunk SOAR documentation strictly enforces that on unprivileged deployments, only a single operating system user account—phantom—is created and used. Furthermore, the environment enforces a creation profile mask of umask 0022.

A. Establish Accounts and Create the Directory Architecture Tree

Run these commands as root to build out the precise structural profile required by the platform:
bash
# Set your active terminal session creation shell profile mask strictly to 0022
umask 0022

# Provision the isolated unprivileged system group and user account parameters
groupadd phantom
useradd -g phantom -d /opt/phantom/home -m phantom
passwd phantom

# Move to the unified high-capacity array workspace target directory
cd /opt

# Build out the exact directory structures required by the application
mkdir -p /opt/phantom/apps
mkdir -p /opt/phantom/local_data/app_states
mkdir -p /opt/phantom/scm
mkdir -p /opt/phantom/spool
mkdir -p /opt/phantom/tmp
mkdir -p /opt/phantom/vault
mkdir -p /opt/phantom/var/log/phantom

# Create critical diagnostic tracking files to prevent runtime internal proxy errors
touch /opt/phantom/var/log/phantom/app_install.log
touch /opt/phantom/var/log/phantom/app_interface.log
Use code with caution.

B. Enforce Exact Granular Permission Layout Values

bash
# Apply numeric permissions exactly mapping to the official system matrix documentation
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

# Recursively strip away any hidden or inherited POSIX Access Control Lists (ACLs)
setfacl -b -R /opt/phantom

# Grant full ownership of the entire directory tree over to the phantom profile
chown -R phantom:phantom /opt/phantom
Use code with caution.

📥 5. Running Pre-Flight Checks & Performing the Installation


A. Retrieve and Extract the Installer Archive Bundle

Still acting as the root profile inside the high-capacity /opt workspace directory, run the download and extraction pipeline:
bash
cd /opt

# Pull down the massive 2.2 GB unprivileged installation tarball binary package
wget -O splunk_soar-unpriv.tgz "https://splunk.com"

# Unpack the compressed archive (extracts automatically into a sub-folder named 'splunk-soar')
tar -xvzf splunk_soar-unpriv.tgz

# Ensure all newly extracted utility tools are owned and executable by the phantom group
chown -R phantom:phantom /opt/phantom
Use code with caution.

B. Run the Kernel Limitation Preparation Tool

The background automation engine spawns hundreds of internal python worker subprocesses. The default Linux system boundaries limit user actions and must be adjusted:
bash
# Navigate directly into the extracted folder location
cd /opt/phantom/splunk-soar

# Mark the system preparation installation scripts as executable
chmod +x soar-prepare-system
chmod +x soar-install

# Fire off the automated tuning utility to override ulimit bounds in /etc/security/
./soar-prepare-system --splunk-soar-home /opt/phantom --https-port 8443
Use code with caution.

C. Shift User Context and Execute the Installation Run

Splunk SOAR prevents root profile accounts from launching the primary install tool to safeguard your operating system configuration layer. Drop out of your superuser console shell session and run the script as the phantom account profile out of the verified subdirectory path:
bash
# Transition into your unprivileged system account context profile
su - phantom

# Target the exact extraction subdirectory structure path where the installer lives
cd /opt/phantom/splunk-soar

# Launch the interactive unprivileged orchestration setup script engine
./soar-install --splunk-soar-home /opt/phantom --https-port 8443
Use code with caution.
Action Requirement: Type y to accept the legal license frameworks when prompted. The utility will compile the internal PostgreSQL tracking models, spin up local web proxy routers, and deploy Splunk Universal Forwarder version 10.4.1 inside your <$PHANTOM_HOME> tree.

📊 6. Splunk Enterprise (SIEM) Side-by-Side Co-Location

To achieve complete self-contained monitoring and detection visibility, Splunk Enterprise is layered directly on top of the same host to act as the centralized Security Information and Event Management (SIEM) collector.

A. Prepare Directory Layer and Privileges

Switch to your superuser context (su -) and establish the isolated permissions matrix:
bash
# Provision the unprivileged daemon execution profile for the SIEM instance
groupadd splunk
useradd -g splunk -d /opt/splunk/home -m splunk

# Configure target file system anchors inside the root pool
mkdir -p /opt/splunk
chown -R splunk:splunk /opt/splunk
chmod 755 /opt/splunk
Use code with caution.

B. Extract and Install the SIEM Framework

Log into your unprivileged splunk terminal space to execute the buildout steps:
bash
# Shift your terminal session into the unprivileged SIEM context
su - splunk
cd /opt/splunk

# Pull down the Splunk Enterprise compressed software bundle archive package
wget -O splunk-enterprise.tgz "https://splunk.com"

# Unpack the binary structure path
tar -xvzf splunk-enterprise.tgz

# Navigate to the executable binary layer and run first-time boot processes
cd /opt/splunk/splunk/bin
./splunk start --accept-license
Use code with caution.
Action Requirement: Manually create your administrative UI credentials (admin / password) when prompted.

C. Enable Automated System Persistence

Drop your unprivileged splunk context shell tool by typing exit, returning you back to the system root command screen to link the processes into systemd:
bash
# Force the systemd service layer to orchestrate Splunk startup flags automatically
/opt/splunk/splunk/bin/splunk enable boot-start -user splunk
Use code with caution.

🏁 7. Laboratory Verification & Deployment State Baseline

The finalized, production-ready environment properties are detailed in the comparison summary table below.

Lab Component	Real Directory Path	Default Network Port	Service Account Context	Primary Lab Responsibility
Splunk Enterprise	/opt/splunk/splunk	8000 / TCP (HTTP)	splunk	Log collection, parsing custom SIGMA definitions, alert generation, and reporting dashboards.
Splunk SOAR	/opt/phantom	8443 / TCP (HTTPS)	phantom	Case management, REST API ingestion, app connectivity, and automated Python response playbooks.
Data Ingestion Loop	Shared Virtual Link	8089 / TCP (HTTPS)	Multi-Account API	Secure communication bridge allowing Splunk SOAR to pull active alerts out of the SIEM.

Now that the documentation is completely prepared for your project wiki, let me know:
• Do you want the configuration steps to link the two engines via an API service account token?
• Or would you like to explore adding YARA parsing scripts to your new local tools?
I can provide the step-by-step setup guides to advance your lab.

use markdown


Splunk SOAR & SIEM Security Operations Lab


Enterprise Security & Automated Threat Hunting Infrastructure on Oracle Linux 9.8

This wiki page documents the complete architectural design, manual disk partitioning, kernel optimization, and unprivileged dual-engine software installation blueprint utilized to deploy a high-performance, co-located Splunk Enterprise (SIEM) and Splunk SOAR (On-Premises) Security Operations home laboratory.

🏗️ 1. Infrastructure Architecture & Baseline Strategy


System Profile Matrix

• Target Operating System: Oracle Linux 9.8 (Application Binary Compatible with Red Hat Enterprise Linux 9)
• Kernel Baseline: Red Hat Compatible Kernel (RHCK 5.14.x) / Unbreakable Enterprise Kernel Release 8 (UEK R8)
• Host Hypervisor Deployment Platform: Type-1 Bare-Metal Hypervisor (Proxmox VE / VMware ESXi) or High-RAM Physical Workstation
• Primary Target Block Device ID: nvme0n1 (PCIe Gen4 Solid-State Drive)

Custom Sizing Strategy & Hardening Choices

The primary constraint of deploying Splunk SOAR on-premises as an unprivileged user is its rigid installation criteria. It requires strict directory permissions (umask 0022), heavily isolates execution contexts, and requires high background file-handle/process limits.
Initially, the lab was architected with a restrictive 14.99 GiB root disk footprint and a separated /u01 database mount partition. However, during runtime deployment tests, this layout threw disk-capacity exhaustion errors (No space left on device) during massive 2.2 GB compressed package extractions.
To solve this permanently, the design was optimized to pool all remaining physical drive capacity directly into a unified LVM root disk layout. This grants all shared directories (/opt, /tmp, /home) access to a massive shared storage array.

🎛️ 2. Step-by-Step Manual Disk Partitioning Blueprint

During the interactive Oracle Linux 9.8 Graphical Installer phase, the automated installation wizard was overridden in favor of a Custom LVM Partitioning Layout Engine.
1. Navigate to System > Installation Destination.
2. Select the target NVMe Standard disk (nvme0n1) ensuring a verification checkmark is present.
3. Under Storage Configuration, toggle the radio option from Automatic to Custom, then click Done.
4. In the Manual Partitioning UI screen, change the drop-down menu selection for New Mount Points Will Use to Standard Partition.
5. Add the Non-LVM Boot Layer:
	• Click + → Mount Point: /boot → Desired Capacity: 1024 MiB
	• Select the volume on the left pane and set the File System Type directly to xfs or ext4.
6. Switch the drop-down menu configuration selection over to LVM.
7. Deploy the core LVM Virtual Volume Group Layer (ol Volume Group):
	• Click + → Mount Point: swap → Desired Capacity: 8 GiB (Modify Name input on the right to: ol-swap).
	• Click + → Mount Point: / → Desired Capacity: Leave Completely Blank. (The installer engine will automatically vacuum all remaining unallocated hardware capacity—roughly 45.00+ GiB—and feed it to the system root array). Modify Name input on the right to: ol-root.
8. Ensure the File System Type drop-down menu for all logical LVM entries is set explicitly to xfs.
9. Click Done and confirm changes inside the Summary of Changes window pop-up box by selecting Accept Changes.

🚀 3. Post-Boot Base Operating System Preparations

Once the server image extraction routine finishes and boots into the terminal workspace shell, the underlying network, firewall boundaries, and software repositories must be tuned. Log into the console as the root user (su -) and execute the following configuration adjustments.

A. Apply Modern Static Network Architecture (NetworkManager CLI)

Because enterprise indexing tools and forwarders rely on a single, resilient endpoint address matrix to establish continuous log ingestion streams, dynamic DHCP leases are dropped:
bash
# Verify the precise physical network device descriptor name
nmcli device status

# Apply the strict laboratory networking parameters (Assumed interface: ens160)
sudo nmcli connection modify ens160 ipv4.addresses 192.168.1.250/24
sudo nmcli connection modify ens160 ipv4.gateway 192.168.1.1
sudo nmcli connection modify ens160 ipv4.dns "1.1.1.1,8.8.8.8"
sudo nmcli connection modify ens160 ipv4.method manual

# Force the physical device to recycle and mount the updated parameters
sudo nmcli connection up ens160
Use code with caution.

B. Harden Local System Firewall Boundary Interfaces

Open the network access ports required for Splunk dashboards, ingestion pipelines, and REST API syncs:
bash
# Open Splunk Enterprise Web Dashboard UI (8000) and API Ingestion Listener (8089)
sudo firewall-cmd --zone=public --add-port=8000/tcp --permanent
sudo firewall-cmd --zone=public --add-port=8089/tcp --permanent

# Open Splunk SOAR HTTPS Web UI Interface Port (Custom Lab Target: 8443)
sudo firewall-cmd --zone=public --add-port=8443/tcp --permanent

# Flush and cycle the configuration settings to enforce entries immediately
sudo firewall-cmd --reload
Use code with caution.

C. Activate Developer Channels and Threat Hunting Dependency Streams

Unlock the standard developer repositories to gather compiler packages and security tools (yara, tshark, sigma-cli):
bash
# Enable the integrated CodeReady Builder repository channel stream
sudo dnf config-manager --set-enabled ol9_codeready_builder

# Download and load the Enterprise Packages for Enterprise Linux (EPEL 9) release templates
sudo dnf install -y https://fedoraproject.org

# Synchronize the underlying package manager database index cache
sudo dnf clean all
sudo dnf makecache

# Extract core analysis toolsets, compiler suites, and packet-slicing packages
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y python3-devel gcc gcc-c++ make git tcpdump tshark wireshark-cli nmap yara python3-yara
Use code with caution.

🛡️ 4. Splunk SOAR File System & Security Matrix Configuration

Splunk SOAR documentation strictly enforces that on unprivileged deployments, only a single operating system user account—phantom—is created and used. Furthermore, the environment enforces a creation profile mask of umask 0022.

A. Establish Accounts and Create the Directory Architecture Tree

Run these commands as root to build out the precise structural profile required by the platform:
bash
# Set your active terminal session creation shell profile mask strictly to 0022
umask 0022

# Provision the isolated unprivileged system group and user account parameters
groupadd phantom
useradd -g phantom -d /opt/phantom/home -m phantom
passwd phantom

# Move to the unified high-capacity array workspace target directory
cd /opt

# Build out the exact directory structures required by the application
mkdir -p /opt/phantom/apps
mkdir -p /opt/phantom/local_data/app_states
mkdir -p /opt/phantom/scm
mkdir -p /opt/phantom/spool
mkdir -p /opt/phantom/tmp
mkdir -p /opt/phantom/vault
mkdir -p /opt/phantom/var/log/phantom

# Create critical diagnostic tracking files to prevent runtime internal proxy errors
touch /opt/phantom/var/log/phantom/app_install.log
touch /opt/phantom/var/log/phantom/app_interface.log
Use code with caution.

B. Enforce Exact Granular Permission Layout Values

bash
# Apply numeric permissions exactly mapping to the official system matrix documentation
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

# Recursively strip away any hidden or inherited POSIX Access Control Lists (ACLs)
setfacl -b -R /opt/phantom

# Grant full ownership of the entire directory tree over to the phantom profile
chown -R phantom:phantom /opt/phantom
Use code with caution.

📥 5. Running Pre-Flight Checks & Performing the Installation


A. Retrieve and Extract the Installer Archive Bundle

Still acting as the root profile inside the high-capacity /opt workspace directory, run the download and extraction pipeline:
bash
cd /opt

# Pull down the massive 2.2 GB unprivileged installation tarball binary package
wget -O splunk_soar-unpriv.tgz "https://splunk.com"

# Unpack the compressed archive (extracts automatically into a sub-folder named 'splunk-soar')
tar -xvzf splunk_soar-unpriv.tgz

# Ensure all newly extracted utility tools are owned and executable by the phantom group
chown -R phantom:phantom /opt/phantom
Use code with caution.

B. Run the Kernel Limitation Preparation Tool

The background automation engine spawns hundreds of internal python worker subprocesses. The default Linux system boundaries limit user actions and must be adjusted:
bash
# Navigate directly into the extracted folder location
cd /opt/phantom/splunk-soar

# Mark the system preparation installation scripts as executable
chmod +x soar-prepare-system
chmod +x soar-install

# Fire off the automated tuning utility to override ulimit bounds in /etc/security/
./soar-prepare-system --splunk-soar-home /opt/phantom --https-port 8443
Use code with caution.

C. Shift User Context and Execute the Installation Run

Splunk SOAR prevents root profile accounts from launching the primary install tool to safeguard your operating system configuration layer. Drop out of your superuser console shell session and run the script as the phantom account profile out of the verified subdirectory path:
bash
# Transition into your unprivileged system account context profile
su - phantom

# Target the exact extraction subdirectory structure path where the installer lives
cd /opt/phantom/splunk-soar

# Launch the interactive unprivileged orchestration setup script engine
./soar-install --splunk-soar-home /opt/phantom --https-port 8443
Use code with caution.
Action Requirement: Type y to accept the legal license frameworks when prompted. The utility will compile the internal PostgreSQL tracking models, spin up local web proxy routers, and deploy Splunk Universal Forwarder version 10.4.1 inside your <$PHANTOM_HOME> tree.

📊 6. Splunk Enterprise (SIEM) Side-by-Side Co-Location

To achieve complete self-contained monitoring and detection visibility, Splunk Enterprise is layered directly on top of the same host to act as the centralized Security Information and Event Management (SIEM) collector.

A. Prepare Directory Layer and Privileges

Switch to your superuser context (su -) and establish the isolated permissions matrix:
bash
# Provision the unprivileged daemon execution profile for the SIEM instance
groupadd splunk
useradd -g splunk -d /opt/splunk/home -m splunk

# Configure target file system anchors inside the root pool
mkdir -p /opt/splunk
chown -R splunk:splunk /opt/splunk
chmod 755 /opt/splunk
Use code with caution.

B. Extract and Install the SIEM Framework

Log into your unprivileged splunk terminal space to execute the buildout steps:
bash
# Shift your terminal session into the unprivileged SIEM context
su - splunk
cd /opt/splunk

# Pull down the Splunk Enterprise compressed software bundle archive package
wget -O splunk-enterprise.tgz "https://splunk.com"

# Unpack the binary structure path
tar -xvzf splunk-enterprise.tgz

# Navigate to the executable binary layer and run first-time boot processes
cd /opt/splunk/splunk/bin
./splunk start --accept-license
Use code with caution.
Action Requirement: Manually create your administrative UI credentials (admin / password) when prompted.

C. Enable Automated System Persistence

Drop your unprivileged splunk context shell tool by typing exit, returning you back to the system root command screen to link the processes into systemd:
bash
# Force the systemd service layer to orchestrate Splunk startup flags automatically
/opt/splunk/splunk/bin/splunk enable boot-start -user splunk
Use code with caution.

🏁 7. Laboratory Verification & Deployment State Baseline

The finalized, production-ready environment properties are detailed in the comparison summary table below.

Lab Component	Real Directory Path	Default Network Port	Service Account Context	Primary Lab Responsibility
Splunk Enterprise	/opt/splunk/splunk	8000 / TCP (HTTP)	splunk	Log collection, parsing custom SIGMA definitions, alert generation, and reporting dashboards.
Splunk SOAR	/opt/phantom	8443 / TCP (HTTPS)	phantom	Case management, REST API ingestion, app connectivity, and automated Python response playbooks.
Data Ingestion Loop	Shared Virtual Link	8089 / TCP (HTTPS)	Multi-Account API	Secure communication bridge allowing Splunk SOAR to pull active alerts out of the SIEM.
