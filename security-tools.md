# List of essential security tools on Linux

## Lynis

Security auditing tool for Unix systems. Performs in-depth system scans, checks for vulnerabilities, misconfigurations, and provides hardening suggestions.

## AppArmor

Mandatory access control system for Linux. Restricts program capabilities with per-application profiles, limiting the damage that can be done by compromised software.

## RKHunter (Rootkit Hunter)

Scans the system for rootkits, backdoors, and local exploits. Checks for known signatures, suspicious files, and hidden processes.

## ClamAV

Open-source antivirus engine for detecting trojans, viruses, malware, and other malicious threats. Can be used for on-demand and scheduled scans.

## Strace

Diagnostic, debugging, and instructional tool. Traces system calls and signals, useful for analyzing how programs interact with the kernel and identifying suspicious behavior.

## Wipe

Securely erases files from disk by overwriting data, making recovery difficult. Useful for cleaning up sensitive data, though less critical if full disk encryption is enabled.

## Network Visibility (ss, lsof):

- ss: Utility to investigate sockets and network connections.
- lsof: Lists open files and network connections, useful for detecting unexpected activity.

## Suricata (NIDS/IPS):

Network Intrusion Detection and Prevention System. Monitors network traffic for suspicious patterns and can block or alert on threats.

## Firewall

Linux firewalls help control incoming and outgoing network traffic based on defined rules. Several tools and frameworks are available:

### nftables

Modern Linux firewall framework. Controls network traffic with flexible rule sets. Recommended for advanced setups and servers.

### UFW (Uncomplicated Firewall)

Simple frontend for iptables, designed to make managing a firewall easier. Ideal for desktops and simple servers. UFW is a good choice for users who want basic firewall management without complex configuration.

### iptables

Legacy firewall tool, still widely used. UFW acts as a frontend for iptables. For most users, nftables or UFW are preferred.

### Fail2Ban

Monitors log files for suspicious activity (e.g., failed login attempts) and automatically bans offending IPs by updating firewall rules (usually via iptables or nftables). Mainly used to protect SSH and other exposed services.

## LUKS Encryption:

Linux Unified Key Setup. Provides full disk encryption to protect data at rest.

## PAM (Pluggable Authentication Modules)

Framework for authentication and account management. Used for enforcing password policies, 2FA, and login restrictions.

## SELinux

Security-Enhanced Linux. Another mandatory access control system, more granular and complex than AppArmor. Used mainly on Red Hat-based systems. **Note:** Not compatible with AppArmor; only one can be active at a time.

## Secure Boot / mokutil

Secure Boot ensures only signed bootloaders and kernels are loaded. `mokutil` is used to manage Machine Owner Keys (MOK) for custom kernel/module signing. Important for protecting against boot-level malware.

Layer 8 ┌────────────────────┐ Network Visibility (ss, lsof)
│ Suricata (NIDS/IPS)│ ← sees all traffic
Layer 7 ├────────────────────┤
│ Firewall (nftables)│
Layer 6 ├────────────────────┤
│ Fail2Ban │ ← reacts to Suricata + logs
Layer 5 ├────────────────────┤
│ RKHunter + ClamAV │
Layer 4 │ Lynis (audits 1-7) │
├────────────────────┤
│ strace + AppArmor │
Layer 3 ├────────────────────┤
│ wipe/shred │
Layer 2 ├────────────────────┤
│ Kernel + AppArmor │
Layer 1 ├────────────────────┤
│ LUKS Encryption │
Layer 0 └────────────────────┘

## Usage Recommendations & Compatibility

- **Desktop Systems:**

  - UFW is recommended for simple firewall management.
  - AppArmor is easier to use and available on Ubuntu, Debian, SUSE.
  - SELinux is rarely used on desktops, mostly on Fedora/Red Hat.
  - Secure Boot is recommended if supported by hardware.
  - PAM is always active for login/authentication.
  - Fail2Ban is usually not needed unless running exposed services (e.g., SSH).

- **Servers:**

  - Use nftables or UFW for firewalling.
  - SELinux is standard on Red Hat/CentOS/Fedora; AppArmor on Ubuntu/SUSE.
  - Only one MAC system (AppArmor or SELinux) can be active at a time.
  - Secure Boot is highly recommended for physical servers.
  - PAM can be configured for stricter policies (2FA, password rules).
  - Fail2Ban is useful for SSH and other exposed services.

- **Compatibility Notes:**
  - **AppArmor and SELinux cannot run simultaneously.** Choose based on your distribution and needs.
  - UFW is a frontend for iptables, not nftables. Use nftables for advanced setups.
  - Secure Boot may require custom key management (mokutil) for custom kernels/modules.
  - Wipe is redundant if full disk encryption (LUKS) is used, except for erasing unencrypted external drives.
