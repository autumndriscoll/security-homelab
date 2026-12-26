# Security Home Lab

I use this lab to practice authorization and assessment work: build a system, monitor it, assess it against a standard, document the findings and explain the reasoning behind each control. It holds lab data only.

**Focus:** NIST SP 800-53, the Risk Management Framework (RMF) and DISA STIGs, with the aim of translating that work to NIST CSF 2.0, ISO 27001, SOC 2 and PCI DSS.

*Last updated: December 26, 2026*

## Environment

Proxmox VE 9 on a Minisforum UM870 Slim (8 cores, about 62 GiB RAM). Lab VMs sit in their own resource pool, and I snapshot each one before changing it.

| Role | Platform |
| --- | --- |
| STIG practice target | RHEL 9.9 |
| Domain controller (Active Directory) | Windows Server 2025 (evaluation) |
| Monitoring | Wazuh 5.0.0 on Ubuntu 24.04 |
| Remote access | Tailscale on Ubuntu 24.04 |
| AI workspace | Claude Code on Ubuntu 24.04 |

## Work completed

| Area | What I did | NIST 800-53 controls |
| --- | --- | --- |
| STIG assessment | Ran baseline scans with SCAP Compliance Checker 5.16 on Ubuntu 24.04 and RHEL 9, and reviewed results in STIG Viewer 3 | |
| Remediation | Fixed an SSH message authentication finding on RHEL 9 and studied it in depth | SC-8, SC-13, CM-6 |
| Identity | Built an Active Directory domain with OUs, a security group and a standard test user | AC-2 |
| Monitoring | Deployed Wazuh with agents on the domain controller and RHEL VM, and reviewed its configuration assessment and vulnerability views | AU-2, AU-6, RA-5, SI-4 |
| Remote access | Set up private access through Tailscale with multi-factor authentication and no ports forwarded on the router | AC-17, SC-7 |
| AI workspace | Built a dedicated VM and installed Claude Code after checking the repository signing key fingerprint | AC-6, IA-5, SA-11, SC-7 |

The first Ubuntu 24.04 STIG baseline scored 27.33%. I have since retired that practice VM.
