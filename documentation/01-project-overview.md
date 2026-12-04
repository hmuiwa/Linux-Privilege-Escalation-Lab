# 01. Project Overview

## 1. Introduction

The Linux Privilege Escalation Lab is a practical cybersecurity project designed to demonstrate common Linux security misconfigurations and their potential exploitation.

The project involves building an intentionally vulnerable Ubuntu Server environment using Oracle VirtualBox. Kali Linux is used as the attacking machine to perform reconnaissance, service enumeration, vulnerability identification and privilege escalation exercises.

The lab provides a controlled environment for practising offensive security techniques while exploring defensive monitoring and incident detection.

## 2. Project Objectives

The primary objectives are:

- Build an isolated Linux cybersecurity laboratory.
- Configure an Ubuntu Server virtual machine as the target.
- Identify and introduce common Linux security misconfigurations.
- Simulate initial access through exposed services.
- Practise Linux privilege escalation techniques.
- Monitor attacker activities and suspicious system events.
- Understand how to detect and remediate Linux security weaknesses.

## 3. Lab Architecture

The laboratory consists of two virtual machines:

### Kali Linux – Attacker Machine

Kali Linux serves as the attacking environment.

It will be used for:

- Network reconnaissance.
- Port and service scanning.
- Web enumeration.
- SSH access testing.
- Linux privilege escalation enumeration.
- Security assessment.

### Ubuntu Server – Target Machine

Ubuntu Server acts as the intentionally vulnerable machine.

It will host services and configurations used to simulate common Linux security weaknesses.

These include:

- SSH.
- Apache HTTP Server.
- NFS.
- Cron jobs.
- SUID binaries.
- Sudo permissions.
- Weak file permissions.

## 4. Technologies and Tools

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtual machine management |
| Ubuntu Server | Vulnerable target |
| Kali Linux | Attacker environment |
| Nmap | Network reconnaissance |
| Gobuster | Web enumeration |
| Netcat | Network testing |
| LinPEAS | Linux enumeration |
| GCC | Compiling custom programs |
| auditd | System activity auditing |
| Wazuh | Security monitoring (planned) |

## 5. Vulnerability Categories

The lab will cover:

1. SUID binary misconfigurations.
2. Insecure cron jobs.
3. Excessive sudo privileges.
4. PATH hijacking.
5. NFS misconfigurations.
6. Weak file permissions.
7. Kernel vulnerability assessment.

## 6. Red Team and Blue Team Objectives

### Red Team

The red team will attempt to identify exposed services, obtain initial access, enumerate the Linux system and identify opportunities for privilege escalation.

### Blue Team

The blue team will monitor authentication attempts, process execution, file modifications and suspicious system activities.

The objective is to understand how offensive activities can be detected and investigated.

## 7. Project Scope

This project focuses on Linux security testing and privilege escalation within an isolated virtual environment.

Windows privilege escalation, advanced SIEM deployment and additional attack scenarios may be introduced in future project phases.

## 8. Safety and Authorization

All testing is conducted within an isolated virtual laboratory under authorized conditions.

The intentionally vulnerable configurations are created exclusively for educational purposes and must not be deployed on production systems or exposed to public networks.

## 9. Project Status

**Current status:** In Progress

Additional implementation details, testing results, screenshots, security findings and remediation procedures will be documented as the laboratory develops.

---

**Author:** Haron Muiwa  
**Project:** Linux Privilege Escalation Lab  
**Focus:** Linux Security | Red Team | Blue Team
