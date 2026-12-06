# 🛡️ Wazuh-Based Mini SOC Lab
### Endpoint Monitoring | Threat Detection | Vulnerability Management | Automated Incident Response

A hands-on Security Operations Center (SOC) project built using **Wazuh SIEM**, integrating Suricata IDS, Auditd, VirusTotal, and Kali Linux to monitor endpoints, detect security threats, investigate suspicious activities, and automate incident response.

The lab monitors Windows and Ubuntu endpoints while Kali Linux is used to simulate controlled attacks and generate security events.

---

## 📌 Project Overview

The primary objective of this project is to build a mini Security Operations Center (SOC) environment that demonstrates real-world Blue Team operations.

The project implements six major security use cases:

1. File Integrity Monitoring (FIM)
2. Network Intrusion Detection using Suricata IDS
3. Vulnerability Detection and CVE Analysis
4. Malicious Command Execution Detection using Auditd
5. SSH Brute Force Detection and Automated IP Blocking
6. Malicious File Detection using VirusTotal Integration

---

## 🏗️ Lab Architecture

![Project Architecture](Architecture/Project_Implementation.png)

### Lab Environment

| Machine | Operating System | Role |
|---|---|---|
| Wazuh Server | Wazuh OVA | Centralised SIEM and security monitoring |
| Ubuntu Endpoint | Ubuntu Linux | Monitored endpoint |
| Windows Endpoint | Windows | Monitored host machine |
| Attacker Machine | Kali Linux | Security attack simulation |

### Architecture Workflow

1. Wazuh Server is deployed using a VirtualBox OVA.
2. Ubuntu and Windows machines are connected to the Wazuh Manager using Wazuh Agents.
3. Kali Linux is used to simulate attacks against Ubuntu and Windows.
4. Ubuntu collects security events through Wazuh Agent, Suricata, and Auditd.
5. Windows forwards endpoint security events through its Wazuh Agent.
6. Wazuh Manager processes the collected events using detection rules.
7. Wazuh Indexer stores the security alerts.
8. Wazuh Dashboard provides centralised security visibility.
9. Active Response automatically blocks suspicious IP addresses when configured detection conditions are met.

---

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| SIEM | Wazuh |
| Network IDS | Suricata |
| Threat Intelligence | VirusTotal |
| Linux Auditing | Auditd |
| Attack Simulation | Kali Linux |
| Network Scanning | Nmap |
| Brute Force Simulation | Hydra |
| Malware Testing | EICAR Test File |
| Virtualisation | Oracle VirtualBox |
| Operating Systems | Ubuntu, Windows, Kali Linux |
| Detection Rules | Wazuh XML Rules |

---

# 🔍 Implementation Details

## 1. File Integrity Monitoring (FIM)

**Objective:** Monitor critical files and directories for unauthorised creation, modification, and deletion.

### Implementation

Configured Wazuh File Integrity Monitoring on the Ubuntu endpoint to monitor the `/root` directory.

Configuration in:

`/var/ossec/etc/ossec.conf`

```xml
<syscheck>
    <directories check_all="yes"
                 report_changes="yes"
                 realtime="yes">/root</directories>
</syscheck>
```

Restarted the Wazuh agent after configuration.

### Testing

Created a sample file:

```bash
sudo touch /root/sample.txt
```

### Detection Result

Wazuh successfully detected the newly created file.

**Detection Rule:**

| Rule ID | Description |
|---|---|
| 550 | File modified |
| 554 | File added |
| 553 | File deleted |

**Result:** Successfully detected file creation in the monitored directory.

---

## 2. Network Intrusion Detection Using Suricata IDS

**Objective:** Detect suspicious network traffic and reconnaissance activities using Suricata IDS.

### Implementation

Installed Suricata on the Ubuntu endpoint.

```bash
sudo add-apt-repository ppa:oisf/suricata-stable

sudo apt-get update

sudo apt-get install suricata -y
```

Downloaded Emerging Threats rules:

```bash
cd /tmp/

curl -LO https://rules.emergingthreats.net/open/suricata-6.0.8/emerging.rules.tar.gz

sudo tar -xvzf emerging.rules.tar.gz

sudo mv rules/*.rules /etc/suricata/rules/

sudo chmod 640 /etc/suricata/rules/*.rules
```

Configured Suricata to monitor the Ubuntu network interface and analyse suspicious traffic.

Suricata generates security events in:

```text
/var/log/suricata/eve.json
```

### Wazuh Integration

Configured the Ubuntu Wazuh Agent to collect Suricata JSON logs.

```xml
<localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
</localfile>
```

Restarted the Wazuh Agent.

### Attack Simulation

Performed network scanning from Kali Linux against the Ubuntu endpoint using Nmap.

```bash
nmap -sS <UBUNTU_IP>
```

### Detection Results

Suricata identified suspicious network activities.

**Detection 1:**

```text
ET SCAN Suspicious inbound to MSSQL port 1433
```

**Detection 2:**

```text
Rule ID: 86601

Description:
Suricata: Alert - ET SCAN Potential VNC Scan 5800-5820

Log Source:
/var/log/suricata/eve.json
```

**Result:** Successfully integrated Suricata IDS with Wazuh and detected suspicious network scanning activities.

---

## 3. Vulnerability Detection and CVE Analysis

**Objective:** Identify vulnerable software packages installed on monitored endpoints and associate them with known CVEs.

### Implementation

Enabled Vulnerability Detection in the Wazuh Manager configuration.

```xml
<vulnerability-detection>
    <enabled>yes</enabled>
    <index-status>yes</index-status>
    <feed-update-interval>60m</feed-update-interval>
</vulnerability-detection>
```

Restarted the Wazuh Manager.

### Detection Workflow

1. Wazuh collects installed software inventory from endpoints.
2. Vulnerability Detection analyses the inventory.
3. Vulnerability intelligence feeds are used to identify affected packages.
4. Vulnerabilities are associated with their corresponding CVE identifiers.
5. Results are available through the Wazuh Dashboard.

### Information Analysed

- CVE ID
- Affected Software
- Installed Package Version
- Vulnerability Severity
- CVSS Score
- Affected Endpoint

**Result:** Enabled vulnerability monitoring to identify potentially vulnerable software and investigate associated CVEs.

---

## 4. Detecting Malicious Command Execution Using Auditd

**Objective:** Monitor privileged command execution and security-related activities on the Ubuntu endpoint.

### What is Auditd?

Auditd is the userspace component of the Linux Auditing System. It records security-relevant activities, including system calls, command execution, and privileged operations.

### Installation

```bash
sudo apt install auditd audispd-plugins -y

sudo systemctl enable auditd

sudo systemctl start auditd

sudo systemctl status auditd
```

### Wazuh Integration

Configured Wazuh Agent to collect Auditd logs.

```xml
<localfile>
    <log_format>audit</log_format>
    <location>/var/log/audit/audit.log</location>
</localfile>
```

### Audit Rules

Added rules to monitor command execution by processes running with root privileges.

```text
-a always,exit -F arch=b64 -S execve -F euid=0 -k audit-wazuh-c

-a always,exit -F arch=b32 -S execve -F euid=0 -k audit-wazuh-c
```

Reloaded the audit rules.

```bash
sudo auditctl -R /etc/audit/audit.rules
```

### Testing

Executed commands with root privileges.

Example:

```bash
sudo netstat
```

### Detection Result

Wazuh collected the corresponding Auditd events and displayed command execution information.

**Result:** Successfully integrated Auditd with Wazuh to monitor privileged command execution.

---

## 5. SSH Brute Force Detection and Automated IP Blocking

**Objective:** Detect repeated SSH authentication failures and automatically block suspicious source IP addresses using Wazuh Active Response.

### Detection Mechanism

Wazuh uses authentication-related detection rules to identify repeated failed SSH login attempts.

**Rule ID: 5763**

```xml
<rule id="5763" level="10"
      frequency="8"
      timeframe="120"
      ignore="60">

    <if_matched_sid>5760</if_matched_sid>

    <same_source_ip/>

    <description>
        sshd: brute force trying to get access to the system.
        Authentication failed.
    </description>

</rule>
```

### Active Response Configuration

Configured the existing `firewall-drop` response mechanism in the Wazuh Manager.

```xml
<command>
    <name>firewall-drop</name>
    <executable>firewall-drop</executable>
    <timeout_allowed>yes</timeout_allowed>
</command>
```

Added the Active Response configuration:

```xml
<active-response>
    <command>firewall-drop</command>
    <location>local</location>
    <rules_id>5763</rules_id>
    <timeout>180</timeout>
</active-response>
```

### Attack Simulation

Used Hydra from Kali Linux to simulate repeated SSH authentication failures against Ubuntu.

```bash
hydra -l root -P password.txt -t 4 ssh://<UBUNTU_IP>
```

### Detection and Response Workflow

1. Kali Linux generates repeated SSH authentication failures.
2. Ubuntu records the authentication events.
3. Wazuh Agent forwards the events to the Manager.
4. Wazuh detects repeated failures using Rule 5763.
5. Active Response executes `firewall-drop`.
6. The source IP is blocked locally on the affected endpoint.

**Result:** Implemented SSH brute-force detection and configured automated IP blocking through Wazuh Active Response.

---

## 6. Malicious File Detection Using VirusTotal Integration

**Objective:** Identify potentially malicious files by integrating Wazuh File Integrity Monitoring with VirusTotal threat intelligence.

### Step 1: File Integrity Monitoring

Configured Wazuh FIM to monitor:

```text
/root
```

### Step 2: Custom Detection Rules

Created custom rules to detect file creation and modification events.

```xml
<group name="syscheck,">

    <rule id="10200" level="7">
        <if_sid>550</if_sid>
        <field name="file">/root</field>
        <description>
            File modified in /root directory
        </description>
    </rule>

    <rule id="10201" level="7">
        <if_sid>554</if_sid>
        <field name="file">/root</field>
        <description>
            File added in /root directory
        </description>
    </rule>

</group>
```

### Step 3: VirusTotal Integration

Obtained a VirusTotal API key and configured the integration in the Wazuh Manager.

```xml
<integration>
    <name>virustotal</name>
    <api_key>YOUR_VIRUSTOTAL_API_KEY</api_key>
    <rule_id>10200,10201</rule_id>
    <alert_format>json</alert_format>
</integration>
```

### Step 4: Testing Using EICAR

Used the EICAR Anti-Malware Test File to validate the integration.

Official website:

https://www.eicar.org/download-anti-malware-testfile/

Placed the EICAR test file inside the monitored `/root` directory.

### Detection Result

Wazuh detected the file and generated VirusTotal-related information.

Example event:

```text
File:
/root/eicar.com

VirusTotal:
Detection information available

Source:
VirusTotal Integration
```

The VirusTotal permalink and detection results were available through the Wazuh Dashboard.

**Result:** Successfully demonstrated file monitoring and VirusTotal-based file reputation checking using the EICAR test file.

---

# 📊 Detection Summary

| No. | Security Use Case | Technology | Result |
|---|---|---|---|
| 1 | File Integrity Monitoring | Wazuh FIM | File creation detected |
| 2 | Network Intrusion Detection | Suricata + Wazuh | Nmap scanning alerts detected |
| 3 | Vulnerability Detection | Wazuh | Vulnerability monitoring enabled |
| 4 | Command Execution Monitoring | Auditd + Wazuh | Privileged command events collected |
| 5 | Brute Force Detection | Hydra + Wazuh | SSH authentication failures detected |
| 6 | Automated IP Blocking | Wazuh Active Response | Firewall blocking configured |
| 7 | Malicious File Detection | Wazuh + VirusTotal | EICAR file reputation checked |

---

# 📁 Repository Structure

```text
Wazuh-SOC-Lab/
│
├── README.md
│
├── Architecture/
│   ├── Project_Implementation.png
│   └── Wazuh-architecture.png
│
├── configuration/
│   ├── ubuntu-agent-ossec.conf.example
│   ├── manager-vulnerability-detection.example.xml
│   ├── audit-wazuh.rules.example
│   ├── active-response.example.xml
│   ├── virustotal-integration.example.xml
│   └── local-rules.example.xml
│
├── documentation/
│   └── testing-and-validation.md
│
├── screenshots/
│   └── README.md
│
├── .gitignore
└── LICENSE
```

---

# 🎯 Skills Demonstrated

- Security Information and Event Management (SIEM)
- Endpoint Detection and Monitoring
- File Integrity Monitoring
- Network Intrusion Detection
- Vulnerability Management
- CVE Investigation
- Linux Security Auditing
- SSH Brute Force Detection
- Automated Incident Response
- Threat Intelligence Integration
- Security Event Investigation
- Attack Simulation
- Security Log Analysis

---

# 🔮 Future Enhancements

- Integrate Sysmon for advanced Windows endpoint monitoring.
- Implement custom Wazuh detection rules.
- Add MITRE ATT&CK technique mapping.
- Implement YARA-based malware detection.
- Develop custom security dashboards.
- Integrate Shuffle SOAR for automated incident response.
- Implement Windows PowerShell attack detection.
- Develop automated incident investigation workflows.

---

# 📚 References

- [Wazuh Official Documentation](https://documentation.wazuh.com/current/)
- [Wazuh File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/)
- [Wazuh Vulnerability Detection](https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/)
- [Wazuh Active Response](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/)
- [Suricata Documentation](https://docs.suricata.io/)
- [VirusTotal](https://www.virustotal.com/)
- [EICAR Test File](https://www.eicar.org/download-anti-malware-testfile/)

---

# ⚠️ Disclaimer

This project is developed for educational purposes and defensive cybersecurity learning.

All attack simulations using Nmap and Hydra were intended for controlled lab environments and systems for which permission was available.

Do not perform security testing against systems without proper authorisation.

Never publish API keys, passwords, private keys, or sensitive configuration details in this repository.

---

**If you find this project useful, consider giving the repository a ⭐!**
