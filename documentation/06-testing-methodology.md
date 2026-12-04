# 06. Testing Methodology

## 1. Overview

This section describes the methodology used to assess the intentionally vulnerable Ubuntu Server.

The testing process follows a structured penetration testing approach covering reconnaissance, enumeration, initial access, Linux privilege escalation assessment and defensive monitoring.

All testing activities are performed within the isolated virtual laboratory.

## 2. Testing Environment

| Component | Role |
|---|---|
| Kali Linux | Attacker |
| Ubuntu Server | Target |
| VirtualBox | Virtualization |
| Host-only Adapter | Isolated networking |

## 3. Phase One: Reconnaissance

The first phase involves identifying the target machine and confirming network connectivity.

### Commands

Identify the Kali IP address:```bash
ip a
```

Test connectivity:

```bash
ping -c 4 TARGET_IP
```

### Objective

Confirm that the attacker machine can communicate with the target.

## 4. Phase Two: Port Scanning

Nmap is used to identify open ports and running services.

### Commands

```bash
nmap -sC -sV TARGET_IP
```

For a broader TCP port assessment:

```bash
nmap -p- TARGET_IP
```

### Objective

- Identify exposed services.
- Determine service versions.
- Identify potential attack surfaces.
- Record discovered ports.

## 5. Phase Three: Service Enumeration

Each discovered service is investigated to understand its configuration and potential weaknesses.

Tools include:

- Nmap.
- Gobuster.
- Netcat.
- SSH client.
- NFS enumeration utilities.

### Objective

Identify service misconfigurations and potential initial access opportunities.

## 6. Phase Four: Initial Access

The initial access phase examines whether an attacker can obtain a low-privileged shell through the services exposed by the target.

For this lab, SSH provides a controlled starting point using the designated `trainee` account.

### Testing Command

```bash
ssh trainee@TARGET_IP
```

### Objective

Establish a low-privileged session and document the initial access conditions.

## 7. Phase Five: Linux Enumeration

Once access is established, the target is examined for security weaknesses.

### System Information

```bash
whoami
id
hostname
uname -a
```

### Sudo Permissions

```bash
sudo -l
```

### SUID Files

```bash
find / -type f -perm -4000 2>/dev/null
```

### Cron Jobs

```bash
cat /etc/crontab
```

### Writable Files

```bash
find / -writable -type f 2>/dev/null
```

### Objective

Identify insecure permissions, privileged executables, scheduled tasks and other possible escalation paths.

## 8. Phase Six: Privilege Escalation Assessment

The identified misconfigurations are evaluated to determine whether they can result in elevated privileges.

Areas of assessment include:

- SUID binary misconfiguration.
- Insecure cron jobs.
- Excessive sudo permissions.
- PATH hijacking.
- NFS misconfiguration.
- Weak file permissions.
- Kernel vulnerability exposure.

Each finding will be documented with its discovery method, security impact, evidence and remediation.

## 9. Phase Seven: Blue Team Monitoring

System activities are monitored to identify potentially suspicious behaviour.

Monitoring areas include:

- Authentication attempts.
- User account activity.
- Process execution.
- File permission changes.
- Privileged command execution.
- Cron modifications.
- Network activity.

Tools include auditd, journalctl and Wazuh (planned).

## 10. Phase Eight: Remediation and Verification

Each identified weakness will be assessed and appropriate security controls recommended.

After remediation, testing will be repeated to verify that the original weakness has been addressed.

## 11.  Reporting

The final assessment report will contain:

Vulnerability description.

Affected service or component.

Discovery methodology.

Evidence.

Security impact.

Detection opportunities.

Remediation recommendations.

Verification results

## 12. Conclusion

This methodology provides a structured approach to evaluating Linux security weaknesses from both offensive and defensive perspectives.

It ensures that the lab exercises demonstrate not only how misconfigurations can be exploited but also how they can be identified, monitored and remediated.
