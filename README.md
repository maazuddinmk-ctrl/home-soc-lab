# Home-SOC-Lab

A home Security Operations Center (SOC) lab where I build a small Windows Active Directory environment, attack it from Kali Linux, and detect the attacks with the Wazuh SIEM, then harden the environment and test again.

**Status:** 🚧 In progress (started December 2026)

## Lab architecture

| Host | Role | VMs |
|---|---|---|
| HP laptop (VirtualBox) | "Company network" | Windows Server 2022 (domain controller), Windows 11 (domain workstation) |
| MacBook Air M4 (UTM) | Security team + attacker | Ubuntu Server (Wazuh SIEM), Kali Linux |

## Goals
- Build an Active Directory domain with a domain-joined workstation
- Forward Windows and Sysmon logs into Wazuh
- Simulate common attacks (brute force, password spraying, Kerberoasting, persistence, suspicious PowerShell)
- Detect each attack, map it to MITRE ATT&CK, write an incident report, harden, and retest

## Progress
- [x] Phase 1: VirtualBox installed; Windows Server 2022 VM (DC01) built
- [ ] Phase 1: Active Directory domain + Windows 11 joined
- [ ] Phase 2: Wazuh SIEM + log forwarding
- [ ] Phase 3: Attack simulation and detection
- [ ] Phase 4: Write-ups and lessons learned

## Lessons learned so far
- **VirtualBox slow mode on Windows 11:** VMs ran in "Native API" mode (the turtle icon) and froze because Memory Integrity and Virtual Machine Platform were running Hyper-V underneath Windows. Turning both off on the dedicated lab host let VirtualBox use Intel VT-x directly.
