# Linux System Hardening & Security Auditing

A hands-on security project demonstrating how to audit and harden a default Kali Linux installation using the **Lynis** open-source auditing tool. The project covers baseline assessment, manual remediation, and post-hardening verification.

---

## Overview

Default Linux installations often leave critical security controls disabled or misconfigured. This project identifies those gaps and fixes them step by step — improving the system's Lynis Hardening Index from **60 to 70**.

---

## Auditing Tool

**Lynis 3.1.6** by [CISOfy](https://cisofy.com/lynis/)

Lynis is a free, open-source security auditing tool for Linux systems. It performs:
- Host-based security audits
- System hardening analysis
- Vulnerability scanning
- Compliance checking (300+ tests)

---

## What Was Done

| Step |                        Action                        |
|------|------------------------------------------------------|
| 1    | System package upgrade                               |
| 2    | UFW Firewall installation & configuration            |
| 3    | Rootkit scanners installed (rkhunter, chkrootkit)    |
| 4    | Audit daemon installed (auditd)                      |
| 5    | Kernel hardening via sysctl parameters               |
| 6    | Password hashing rounds increased in /etc/login.defs |

---

## Results

|         Metric        |   Before   |       After       |
|-----------------------|------------|-------------------|
| Lynis Hardening Index | 60         | 70                |
| Firewall (UFW)        | Missing    | Active            |
| Malware Scanner       | Missing    | Installed         |
| Audit Daemon (auditd) | Inactive   | Running           |
| Kernel Parameters     | Default    | Hardened          |
| Password Hashing      | Default    | 5000–10000 rounds |

---

## Key Commands Used

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install and configure firewall
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable

# Install rootkit scanners and audit daemon
sudo apt install rkhunter chkrootkit auditd -y
sudo systemctl enable auditd --now

# Apply kernel hardening parameters
sudo nano /etc/sysctl.conf
sudo sysctl -p

# Strengthen password hashing
sudo nano /etc/login.defs
# Set: SHA_CRYPT_MIN_ROUNDS 5000
#      SHA_CRYPT_MAX_ROUNDS 10000

# Run Lynis audit
sudo lynis audit system
```

---

## System Info

- **OS:** Kali Linux (Rolling Release)
- **Kernel:** 6.19.14+kali x86_64
- **Lynis Version:** 3.1.6

---

## Screenshots

All terminal screenshots are included in the repository showing each hardening step from initial scan to final verification.

---

## Author

**Muhammad Muneeb Khan**
