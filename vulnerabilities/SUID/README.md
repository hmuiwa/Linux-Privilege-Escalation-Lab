# SUID Misconfiguration – Linux Privilege Escalation

## 1. Overview

SUID (Set User ID) is a special Linux file permission that allows an executable to run with the privileges of its file owner rather than the privileges of the user executing it.

When an executable is owned by root and has the SUID permission enabled, it may execute with root privileges.

Incorrectly configured SUID binaries can create privilege escalation vulnerabilities, allowing a low-privileged user to gain elevated access.

This exercise demonstrates how a deliberately vulnerable SUID executable can expose a Linux system to privilege escalation.

**Environment:** Isolated Ubuntu Server virtual machine  
**Attacker:** Kali Linux  
**Target user:** bob  
**Vulnerability:** Insecure SUID executable  
**Privilege escalation objective:** Demonstrate unintended root-level access

## 2. Learning Objectives

- Understand Linux SUID permissions.
- Identify SUID-enabled executables.
- Understand the security risks of root-owned SUID binaries.
- Demonstrate privilege escalation in an isolated lab.
- Identify and monitor suspicious SUID files.
- Apply appropriate remediation techniques.

## 3. Understanding SUID Permissions

Linux file permissions normally determine what a user can do with a file.

The SUID permission changes how an executable runs by allowing it to use the file owner's effective privileges.

For example:

```bash
-rwsr-xr-x 1 root root 12345 /usr/local/bin/suid-demo
```

The `s` in the owner's execute position indicates that SUID is enabled.

To identify SUID files across the system, use:

```bash
find / -type f -perm -4000 2>/dev/null
```

## 4. Lab Configuration

For this exercise, a deliberately vulnerable executable will be created on the Ubuntu target.

**Important:** Perform this configuration only inside your isolated lab VM. The executable intentionally provides a root shell for demonstration purposes.

Create a source file:

```bash
nano suid-demo.c
```

Add the following code:

```c
#include <unistd.h>

int main() {
    char *args[] = {"/bin/bash", "-p", NULL};
    execve("/bin/bash", args, NULL);
    return 0;
}
```

Compile the program:

```bash
gcc suid-demo.c -o suid-demo
```

Move it into the system:

```bash
sudo mv suid-demo /usr/local/bin/suid-demo
```

Set root ownership:

```bash
sudo chown root:root /usr/local/bin/suid-demo
```

Enable the SUID permission:

```bash
sudo chmod 4755 /usr/local/bin/suid-demo
```

Verify the permissions:

```bash
ls -l /usr/local/bin/suid-demo
```

Expected permission format:

```text
-rwsr-xr-x
```

## 5. Vulnerability Discovery

Connect to the Ubuntu target using the low-privileged account.

Enumerate SUID-enabled files:

```bash
find / -type f -perm -4000 2>/dev/null
```

Look for:

```text
/usr/local/bin/suid-demo
```

Inspect the executable:

```bash
ls -l /usr/local/bin/suid-demo
file /usr/local/bin/suid-demo
```

Check the current account:

```bash
id
whoami
```

## 6. Exploitation Demonstration

Execute the intentionally vulnerable binary:

```bash
/usr/local/bin/suid-demo
```

Check the resulting privileges:

```bash
id
whoami
```

Expected result in this controlled demonstration:

```text
uid=1000(trainee) euid=0(root)
```

The effective user ID indicates that the process is running with root privileges.

The `-p` option preserves the elevated effective privileges when Bash starts.

Exit the elevated shell:

```bash
exit
```

## 7. Security Impact

An improperly configured root-owned SUID executable can allow an attacker with local access to obtain elevated privileges.

Potential consequences include:

- Unauthorized root-level access.
- Modification of system files.
- Access to sensitive information.
- Installation of malicious software.
- Compromise of system integrity.

## 8. Detection and Monitoring

System administrators should regularly identify unexpected SUID-enabled files.

Run:

```bash
find / -type f -perm -4000 -ls 2>/dev/null
```

Check the executable's ownership and permissions:

```bash
stat /usr/local/bin/suid-demo
```

Review authentication and system logs:

```bash
sudo journalctl
```

Investigate newly created or modified SUID executables.

## 9. Remediation

Remove the unnecessary SUID permission:

```bash
sudo chmod u-s /usr/local/bin/suid-demo
```

Alternatively, remove the demonstration executable:

```bash
sudo rm /usr/local/bin/suid-demo
```

Verify that the SUID permission is no longer present:

```bash
ls -l /usr/local/bin/suid-demo
```

Administrators should:

- Avoid unnecessary SUID permissions.
- Restrict ownership and write permissions.
- Audit SUID-enabled executables regularly.
- Remove vulnerable or unnecessary binaries.
- Monitor changes to privileged executables.

## 10. Evidence and Screenshots

Add screenshots demonstrating the following:

| Screenshot | Description |
|---|---|
| `suid-enumeration.png` | Discovery of SUID-enabled files |
| `suid-permissions.png` | Root ownership and SUID permissions |
| `suid-exploitation.png` | Controlled privilege escalation |
| `suid-verification.png` | Effective UID verification |
| `suid-remediation.png` | Removal of the SUID permission |

Store screenshots in:

```text
screenshots/exploitation/
```

Only include screenshots after performing and verifying the corresponding steps.

## 11. Conclusion

This exercise demonstrates how incorrectly configured SUID executables can introduce local privilege escalation vulnerabilities in Linux systems.

It also highlights the importance of auditing privileged files, monitoring permission changes, and applying least-privilege principles.

Understanding these weaknesses helps cybersecurity professionals identify privilege escalation opportunities and implement appropriate defensive controls.

---

**Project:** Linux Privilege Escalation Lab  
**Category:** Linux Security  
**Focus:** SUID Misconfiguration  
**Author:** Haron Muiwa
