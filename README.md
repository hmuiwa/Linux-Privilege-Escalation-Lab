# Linux Privilege Escalation Lab

## Overview

This project focuses on building an intentionally vulnerable Linux environment for hands-on cybersecurity training, with particular emphasis on Linux privilege escalation.

The lab uses Ubuntu Server as the vulnerable target and Kali Linux as the attacking machine. It is designed to simulate common Linux security misconfigurations that attackers can identify and exploit in a controlled environment.

The project also incorporates blue-team monitoring to help participants understand how privilege escalation attempts and suspicious system activities can be detected.

## Lab Environment

| Component | Description |
|---|---|
| Attacker | Kali Linux |
| Target | Ubuntu Server 24.04 LTS |
| Hypervisor | Oracle VirtualBox |
| Network | Host-only Adapter |
| Monitoring | Linux auditd, journalctl |
| Enumeration | Nmap, LinPEAS, Gobuster |

## Learning Objectives

- Understand Linux system administration and security.
- Perform network reconnaissance and service enumeration.
- Identify common Linux security misconfigurations.
- Practise Linux privilege escalation.
- Understand SUID, sudo, cron and PATH vulnerabilities.
- Investigate insecure NFS configurations.
- Monitor suspicious activities and system events.
- Apply security hardening and remediation techniques.

## Vulnerabilities Covered

| Vulnerability | Category |
|---|---|
| SUID misconfiguration | Privilege Escalation |
| Writable cron jobs | Privilege Escalation |
| Sudo misconfiguration | Privilege Escalation |
| PATH hijacking | Privilege Escalation |
| NFS no_root_squash | Privilege Escalation |
| Weak file permissions | Information Disclosure |
| Kernel vulnerability assessment | Privilege Escalation Research |

## Tools Used

- Kali Linux
- Nmap
- Gobuster
- Netcat
- LinPEAS
- GCC
- SSH
- auditd
- Wazuh (planned)

## Project Structure

```text
Linux-Privilege-Escalation-Lab/
├── README.md
├── documentation/
├── vulnerabilities/
│   ├── SUID/
│   ├── Cron-Jobs/
│   ├── Sudo/
│   ├── PATH-Hijacking/
│   ├── NFS/
│   ├── File-Permissions/
│   └── Kernel/
├── screenshots/
├── monitoring/
└── remediation/
```

## Testing Methodology

1. Lab environment deployment.
2. Network discovery and reconnaissance.
3. Service enumeration.
4. Initial access.
5. Linux system enumeration.
6. Privilege escalation assessment.
7. Blue-team monitoring and investigation.
8. Vulnerability remediation.
9. Verification and documentation.

## Defensive Security

Each vulnerability is examined from both offensive and defensive perspectives.

The blue-team component focuses on identifying suspicious authentication attempts, unusual process execution, insecure permissions, privileged command execution and other potentially malicious activities.

## Disclaimer

This laboratory is designed strictly for educational purposes and authorized security testing.

All intentionally vulnerable configurations should remain within an isolated virtual environment. Do not expose this lab to public networks or use the configurations on production systems.

## Author

**Haron Muiwa**

Cybersecurity Enthusiast | CTF Player | Aspiring Security Analyst

---

*This project is a continuous learning exercise. Additional vulnerabilities, testing evidence, monitoring techniques and remediation procedures will be documented as development progresses.*
