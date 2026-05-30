# My Cybersecurity Home Lab Setup Documentation

## Overview
This document covers the setup and structure of my personal cybersecurity home lab environment built with Oracle VirtualBox.

The lab was created to help me gain practical experience in different areas of cybersecurity through hands-on learning rather than relying only on theory. The environment allows me to safely practice:
* **SOC Operations**
* **Penetration Testing**
* **Log Monitoring**
* **Vulnerability Assessments**
* **Threat Detection**
* **Network Analysis**
* **Windows and Linux Administration**

All systems are isolated inside a virtualized environment, making it safe to test tools, simulate attacks, and monitor activities without affecting my main machine.

---

<img width="1243" height="990" alt="Screenshot 2026-05-11 150713" src="https://github.com/user-attachments/assets/d926635a-ed1d-41b7-ad7c-0216ae285f16" />

## System Requirements
Before building the lab environment, I ensured my system could handle multiple virtual machines running simultaneously without performance issues.

### Hardware Requirements
* **Processor:** A processor with virtualization support enabled (Intel VT-x or AMD-V).
  * *Recommended:* Intel Core i5 / i7 or AMD Ryzen equivalent.
* **Memory (RAM):** Running multiple virtual machines requires a good amount of memory allocation.
  * *Minimum:* 16GB RAM
  * *Preferred for larger labs:* 32GB RAM
* **Storage:** Virtual machines consume significant disk space, especially when running multiple operating systems and security tools.
  * *Minimum:* 200GB available storage (SSD highly recommended for better performance and faster boot times).
* **Network Connection:** A stable internet connection is important for downloading operating systems, installing updates, pulling security tools/packages, and lab testing.


<img width="1919" height="952" alt="Screenshot 2026-05-30 005605" src="https://github.com/user-attachments/assets/36b222c0-b668-47df-a8f8-857a837f8d04" />

### Hypervisor Used
* **Platform:** Oracle VirtualBox
* **Why VirtualBox?** It serves as the foundation of the entire lab because it is free, lightweight, beginner-friendly, easy to manage, and supports multiple operating systems.

---

## Virtual Machines in the Lab
The following machines currently make up my deployment environment.

<img width="1919" height="907" alt="Screenshot 2026-05-14 234405" src="https://github.com/user-attachments/assets/befa5f7d-f836-4897-966c-2f0d38b91f1c" />

### 1. Kali Linux Machine
* **Machine Name:** `kali-linux-2026.1-virtualbox-amd64`
* **Purpose:** Primary attacking and security testing system.
* **Usage:** Penetration testing, enumeration, vulnerability scanning, network reconnaissance, and security tool practice.
* **Resource Configuration (Recommended):** 1-4 Cores CPU | 1GB - 8GB RAM | 40GB+ Storage


<img width="1919" height="951" alt="Screenshot 2026-05-30 010906" src="https://github.com/user-attachments/assets/f60b9638-3504-490e-a2eb-72c1614700fd" />

### 2. Metasploitable Machine
* **Machine Name:** `Metasploitable 2`
* **Purpose:** Intentionally vulnerable target for practicing attacks in a controlled environment.
* **Usage:** Exploitation practice, vulnerability discovery, service enumeration, and Metasploit framework testing to simulate real-world targets.
* **Resource Configuration (Recommended):** 1-4 Cores CPU | 1GB - 8GB RAM | 40GB+ Storage


<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/230e7869-2a5e-4261-8f6e-3be131aaa6b2" />

### 3. Ubuntu Lab Machine
* **Machine Name:** `Ubuntu Lab`
* **Purpose:** Linux administration and server-related practice.
* **Usage:** Linux command-line practice, server configuration, user management, networking practice, and hosting test services to build solid Linux fundamentals.
* **Resource Configuration (Recommended):** 1-4 Cores CPU | 1GB - 8GB RAM | 40GB+ Storage


<img width="1919" height="1029" alt="Screenshot 2026-05-30 011309" src="https://github.com/user-attachments/assets/0e5f5883-c4f8-45f0-8507-fed8c7ed455c" />

### 4. Parrot OS Lab
* **Machine Name:** `Parrot OS Lab`
* **Purpose:** Additional security-focused Linux environment.
* **Usage:** Security testing, privacy-focused tasks, lightweight penetration testing, and research activities to provide an alternative workflow alongside Kali Linux.
* **Resource Configuration (Recommended):** 1-4 Cores CPU | 1GB - 8GB RAM | 40GB+ Storage


<img width="1919" height="991" alt="Screenshot 2026-05-30 011411" src="https://github.com/user-attachments/assets/9fe74290-a874-4540-9aea-6888829067bf" />

### 5. Wazuh SIEM Machine
* **Machine Name:** `Wazuh v4.14.5 OVA`
* **Purpose:** Defensive security operations, monitoring, and blue team workflows.
* **Usage:** SIEM practice, log collection, threat detection, security monitoring, and alert analysis to simulate Security Operations Center (SOC) activities.
* **Resource Configuration (Recommended):** 1-4 Cores CPU | 1GB - 8GB RAM | 40GB+ Storage


<img width="1919" height="1031" alt="Screenshot 2026-05-14 120730" src="https://github.com/user-attachments/assets/761b56e1-283d-41ac-899f-bd6a07ce448e" />

### 6. Windows Server Machine
* **Machine Name:** `Windows ServerM`
* **Operating System:** Windows Server 2022 (64-bit)
* **Purpose:** Enterprise environment simulation and corporate infrastructure administration.
* **Usage:** Windows Server administration, Active Directory practice, user/policy management, and network services testing.

  <img width="2000" height="1125" alt="1 (3)" src="https://github.com/user-attachments/assets/b076e044-5246-4022-a2f7-a124b130d8d5" />

* **Active Configuration:**
  * **Base Memory:** 4096MB
  * **Video Memory:** 128MB
  * **Storage:** 25GB - 50GB Virtual Disk
  * **Network Mode:** NAT Network (`SOC LAB`)


<img width="2000" height="1125" alt="1 (1)" src="https://github.com/user-attachments/assets/448f05b7-0bc5-4f36-b599-53d0328eb024" />

### 7. Windows 10 SOC Machine
* **Machine Name:** `SOC 101 Windows 10 (Basic-Install)`
* **Purpose:** Monitored endpoint target inside the SOC environment.
* **Usage:** Endpoint monitoring, Windows event analysis, security log generation, detection testing, and incident investigation practice.
* **Resource Configuration (Recommended):** 1-4 Cores CPU | 1GB - 8GB RAM | 40GB+ Storage

---

## Network Configuration

### Network Type Used: NAT Network (Recommended)
The virtual machines are connected together using a dedicated **NAT Network** named `SOC LAB`.

<blockquote>
<strong>Why this network layout?</strong> It allows all the lab environments to maintain baseline outbound internet connectivity for necessary updates while keeping the entire infrastructure completely isolated from my physical host machine and home network. This creates a much safer sandbox environment for testing tools and simulating internal communication paths.
</blockquote>

### Networking Best Practices Applied:
* **Predictability:** Assign Static IPs to the virtual infrastructure elements.
* **Documentation:** Keep a clear inventory of all lab IP addresses for future testing cycles.
* **Hardening:** Disable unwanted communication paths between segments to maintain environment integrity.

---

## Conclusion
Building this home lab has helped me move beyond purely theoretical learning into practical, tactical cybersecurity experience. The environment gives me a safe place to experiment, practice tools, break things, troubleshoot configuration errors, and truly understand how systems behave in real-world operational scenarios. 

This setup will continue to evolve and scale out as I expand my technical skills and explore more advanced domains within cybersecurity.
