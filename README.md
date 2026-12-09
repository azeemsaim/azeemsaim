# Azeem | IT Support Engineer

IT Support Engineer with hands-on Level 1/2 technical support experience and a strong interest in infrastructure, PowerShell automation, cloud technologies and defensive cybersecurity. Actively building and testing practical technical solutions through continuous learning and AI-assisted engineering.

**Focus areas:** Windows and Microsoft 365 support · Entra ID and Intune device troubleshooting · TCP/IP, DNS and firewall diagnostics · PowerShell and Bash automation · authentication log analysis · local AI with human review

[LinkedIn](https://www.linkedin.com/in/azeemsaim/)

## Featured projects

**[HelpDesk PowerShell Toolkit](https://github.com/azeemsaim/HelpDesk-PowerShell-Toolkit)**\
Read-only Windows, network and Entra/Intune device-join diagnostics, BitLocker and pending-restart checks, and nine support runbooks.\
*Evidence:* Pester suite passing in hosted CI on Windows, Ubuntu and macOS. Tenant and directory steps are marked as untested reference.

**[Network Troubleshooting Lab](https://github.com/azeemsaim/network-troubleshooting-lab)**\
Subnet planning, DHCP, gateway and VPN-overlap checks, ping and traceroute interpretation, and a firewall rule-order audit.\
*Evidence:* Unit tests passing in hosted CI, plus seven observed checks in an isolated Docker lab.

**[Defensive Log Triage](https://github.com/azeemsaim/defensive-log-triage)**\
Windows 4624/4625/4740 and Linux sshd analysis for password spraying, distributed guessing and success-after-failure, with a worked investigation.\
*Evidence:* Synthetic logs, with unit tests passing in hosted CI. A learning lab, not SOC work.

**[Workflow Recovery Lab](https://github.com/azeemsaim/workflow-recovery-lab)**\
Replay-safe intake, SQLite backup and checksum-verified restore.\
*Evidence:* Unit tests. Cloud design proposed, not deployed.

**[Local AI Ticket Triage](https://github.com/azeemsaim/local-ai-ticket-triage)**\
Ticket queue suggestions from a local model, with strict output validation and mandatory human review.\
*Evidence:* 40-ticket fictional evaluation: 32/40 and 30/40. Both models got 0/5 on prompt-injection tickets.

**[Engineering Notes](https://github.com/azeemsaim/engineering-notes)**\
Short notes on real bugs and decisions from these projects, plus a dated learning journal.\
*Evidence:* Each note is labelled tested or conceptual.

## How I work

- Collect evidence before changing anything.
- Isolate one layer at a time: device, network, identity, service.
- Prefer read-only checks.
- Escalate with the evidence, and document the fix.

## My role in these projects

I lead these projects. AI engineering agents (Claude Code and Codex) write the code and run the tests.

- **Requirements and scope.** I decide what each project covers, and set its boundaries: read-only checks, fictional or synthetic data, no cloud spend, nothing published without my approval.
- **Technical direction.** I direct the implementation and decide the key trade-offs, such as licensing, release order and what stays private.
- **Evidence review.** A second agent reviews each release independently. I review the test results and findings and decide what must be fixed. Before this release, I had every review finding corrected and re-verified.
- **Release decisions.** I approve the exact commit that goes public. Each repository states what was tested, what was mocked and what was not validated.

## Currently learning

Active Directory and Group Policy · Microsoft 365 and Intune administration · Linux administration · defensive security fundamentals
