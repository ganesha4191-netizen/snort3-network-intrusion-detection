# Snort 3 – Network Intrusion Detection System (NIDS) Lab

![Snort](https://img.shields.io/badge/Snort-3-red)
![Platform](https://img.shields.io/badge/Platform-Ubuntu-orange)
![Security](https://img.shields.io/badge/Domain-Network%20Security-blue)
![Project](https://img.shields.io/badge/Project-Hands--On%20Lab-green)

## 📌 Project Overview

This project demonstrates the practical implementation of **Snort 3**, an open-source Network Intrusion Detection System (NIDS).

The objective is to understand how network traffic can be monitored, analyzed, and inspected to identify suspicious activities using custom Snort detection rules.

This repository documents the installation, configuration, rule development, attack simulation, and alert analysis process.

The project is intended for cybersecurity beginners, students, and aspiring SOC analysts.

## Verified offline ICMP test

On 29 December 2026, I validated the Snort 3 configuration and [local ICMP rule](rules/lab.rules) in a Kali Linux VM. I then replayed the [synthetic capture](pcap/snort-lab.pcap), which contains one IPv4 echo request and one echo reply.

From the repository root, set `CONF` to your installed Snort 3 configuration path and run:

```bash
CONF=/path/to/snort.lua
snort -T -c "$CONF" -R rules/lab.rules
snort -q -c "$CONF" -R rules/lab.rules -r pcap/snort-lab.pcap -A alert_fast
```

**Observed:** configuration and rule validation reported zero warnings. Snort analyzed 2 packets and produced 1 alert: `[1:1000001:1] LAB IPv4 echo request` (`192.0.2.10` to `192.0.2.20`). The rule matches ICMP type 8 (echo request), not the echo reply. This offline run verifies the rule match, not live capture, inline blocking, or a completed Ubuntu deployment. Load the lab rule separately from other rules that reuse SID `1000001`.


## 🎯 Project Objectives

- Understand the fundamentals of Network Intrusion Detection Systems.
- Install and configure Snort 3 on Ubuntu.
- Monitor network traffic in real time.
- Develop custom Snort detection rules.
- Detect ICMP, TCP, SSH, HTTP, and suspicious network activities.
- Simulate network reconnaissance in an isolated lab.
- Analyze generated security alerts.
- Document practical experiments with screenshots.

## 🏗️ Lab Architecture

The lab uses two virtual machines connected through an isolated virtual network.

| Component | Configuration |
|---|---|
| IDS Machine | Ubuntu Linux |
| IDS Software | Snort 3 |
| Attacker Machine | Kali Linux |
| Traffic Generation | Nmap, Ping, Curl |
| Virtualization | VirtualBox / VMware |
| Network | Host-only / Internal Network |

### Network Topology

```text
       Kali Linux
       (Attacker)
      192.168.56.10
            |
            |
    Isolated Lab Network
            |
            |
       Ubuntu Linux
       (Snort 3 NIDS)
      192.168.56.20
            |
            |
      Alert Monitoring
```

## 🛠️ Technologies Used

- Snort 3
- Ubuntu Linux
- Kali Linux
- Nmap
- Wireshark
- VirtualBox
- Bash
- Custom Snort Rules

## 📥 Installation and Configuration

### Step 1: Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2: Install dependencies

```bash
sudo apt install -y git build-essential cmake \
libpcap-dev libpcre2-dev libssl-dev \
zlib1g-dev pkg-config flex bison \
libhwloc-dev libluajit-5.1-dev \
libdumbnet-dev
```

### Step 3: Install Snort 3

Follow the official Snort 3 installation documentation:

https://docs.snort.org/

### Step 4: Verify installation

```bash
snort -V
```

### Step 5: Identify network interface

```bash
ip -br addr
```

## 🔍 Practical Experiments

| Experiment | Description | Status |
|---|---|---|
| 01 | Snort installation and verification | ⬜ |
| 02 | Packet sniffing and monitoring | ⬜ |
| 03 | Packet logging | ⬜ |
| 04 | Custom ICMP detection rule | ⬜ |
| 05 | TCP traffic detection | ⬜ |
| 06 | SSH connection detection | ⬜ |
| 07 | HTTP traffic detection | ⬜ |
| 08 | Nmap port scan detection | ⬜ |
| 09 | PCAP file analysis | ⬜ |
| 10 | Alert analysis and reporting | ⬜ |

## 📝 Custom Snort Detection Rules

### 1. ICMP Detection

```snort
alert icmp any any -> any any \
(msg:"ICMP Packet Detected"; sid:1000001; rev:1;)
```

### 2. SSH Traffic Detection

```snort
alert tcp any any -> any 22 \
(msg:"SSH Connection Detected"; sid:1000002; rev:1;)
```

### 3. HTTP Traffic Detection

```snort
alert tcp any any -> any 80 \
(msg:"HTTP Traffic Detected"; sid:1000003; rev:1;)
```

### 4. DNS Traffic Detection

```snort
alert udp any any -> any 53 \
(msg:"DNS Query Detected"; sid:1000004; rev:1;)
```

### 5. TCP SYN Scan Indicator

```snort
alert tcp any any -> any any \
(flags:S; threshold:type both, track by_src, \
count 10, seconds 5; \
msg:"Possible TCP SYN Scan"; sid:1000005; rev:1;)
```

## ⚙️ Running Snort

### Monitor network traffic

```bash
sudo snort -i enp0s3 -v
```

### Run Snort with custom rules

```bash
sudo snort -c /etc/snort/snort.lua \
-R /etc/snort/rules/local.rules \
-i enp0s3 -A alert_fast
```

Replace `enp0s3` with your actual network interface.

### Test configuration

```bash
sudo snort -T -c /etc/snort/snort.lua
```

## 📸 Project Screenshots

Screenshots of practical implementation and detection results will be maintained in the following directory.

| Screenshot | Description |
|---|---|
| 01-snort-installation.png | Snort installation verification |
| 02-network-interface.png | Network interface configuration |
| 03-snort-sniffer.png | Live packet monitoring |
| 04-icmp-rule.png | Custom ICMP detection rule |
| 05-icmp-alert.png | ICMP detection alert |
| 06-nmap-scan.png | Nmap scan simulation |
| 07-snort-alert.png | Snort detection output |
| 08-pcap-analysis.png | PCAP file analysis |

*Screenshots will be added as experiments are completed.*

## 📂 Repository Structure

```text
Snort3-NIDS-Lab/
│
├── README.md
│
├── rules/
│   └── local.rules
│
├── screenshots/
│   ├── 01-snort-installation.png
│   ├── 02-network-interface.png
│   ├── 03-snort-sniffer.png
│   ├── 04-icmp-rule.png
│   ├── 05-icmp-alert.png
│   ├── 06-nmap-scan.png
│   ├── 07-snort-alert.png
│   └── 08-pcap-analysis.png
│
├── pcap/
│   └── README.md
│
├── documentation/
│   └── lab-notes.md
│
└── LICENSE
```

## 📊 Expected Learning Outcomes

After completing this project, I aim to demonstrate the ability to:

- Deploy and configure a network-based IDS.
- Understand packet inspection and network traffic analysis.
- Develop and test custom Snort rules.
- Identify suspicious network activities.
- Interpret IDS alerts from a security monitoring perspective.
- Develop practical NIDS implementation skills relevant to SOC operations.

## 🔮 Future Enhancements

- Integrate Snort with a centralized SIEM platform.
- Forward Snort alerts to Splunk.
- Integrate Snort with Wazuh.
- Explore inline IPS deployment.
- Compare Snort and Suricata detection capabilities.
- Develop advanced detection rules for network threats.

## ⚠️ Disclaimer

This project is intended strictly for educational and authorized cybersecurity testing.

All traffic generation and security testing must
