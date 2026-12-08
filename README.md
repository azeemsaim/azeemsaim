# Azeem | IT Support Engineer

IT Support Engineer with hands-on Level 1/2 technical support experience and a strong interest in infrastructure, PowerShell automation, cloud technologies and defensive cybersecurity. Actively building and testing practical technical solutions through continuous learning and AI-assisted engineering.

**Focus areas:** Windows and Microsoft 365 support · Entra ID and Intune device troubleshooting · TCP/IP, DNS and firewall diagnostics · PowerShell and Bash automation · authentication log analysis · local AI with human review

[LinkedIn](https://www.linkedin.com/in/azeemsaim/)

## Featured projects

| Project | What it does | Evidence |
| --- | --- | --- |
| [HelpDesk PowerShell Toolkit](https://github.com/azeemsaim/HelpDesk-PowerShell-Toolkit) | Read-only Windows, network and Entra/Intune device-join diagnostics, BitLocker and pending-restart checks, and nine support runbooks | Pester suite on Windows, Ubuntu and macOS CI. Tenant and directory steps marked as untested reference |
| [Network Troubleshooting Lab](https://github.com/azeemsaim/network-troubleshooting-lab) | Subnet planning, DHCP/gateway/VPN-overlap checks, ping and traceroute interpretation, firewall rule-order audit | Unit tests plus seven observed checks in an isolated Docker lab |
| [Defensive Log Triage](https://github.com/azeemsaim/defensive-log-triage) | Windows 4624/4625/4740 and Linux sshd analysis for password spraying, distributed guessing and success-after-failure, with a worked investigation | Synthetic logs and unit tests. A learning lab, not SOC work |
| [Workflow Recovery Lab](https://github.com/azeemsaim/workflow-recovery-lab) | Replay-safe intake, SQLite backup and checksum-verified restore | Unit tests. Cloud design proposed, not deployed |
| [Local AI Ticket Triage](https://github.com/azeemsaim/local-ai-ticket-triage) | Ticket queue suggestions from a local model, with strict output validation and mandatory human review | 40-ticket fictional evaluation: 32/40 and 30/40, both 0/5 on prompt injection |
| [Engineering Notes](https://github.com/azeemsaim/engineering-notes) | Short notes on real bugs and decisions from these projects, plus a dated learning journal | Each note labelled tested or conceptual |

## How I work

Collect evidence before changing anything. Isolate one layer at a time (device, network, identity, service). Prefer read-only checks. Escalate with the evidence, and document the fix.

## How these projects are built

AI engineering agents (Claude Code and Codex) write the code and run the tests. A second agent reviews the work independently. I define the requirements and boundaries, direct the work, review the test evidence and review findings, decide what gets fixed, and approve every release. Each repository states what was tested, what was mocked and what was not validated.

## Currently learning

Active Directory and Group Policy · Microsoft 365 and Intune administration · Linux administration · defensive security fundamentals
