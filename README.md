# Azeem | IT Support Engineer

IT Support Engineer with hands-on Level 1/2 technical support experience and a strong interest in infrastructure, PowerShell automation, cloud technologies and defensive cybersecurity. Actively building and testing practical technical solutions through continuous learning and AI-assisted engineering.

My public projects focus on support diagnostics, networking, defensive security and safe use of local AI. Each project states what was tested and what was not. · [LinkedIn](https://www.linkedin.com/in/azeemsaim/)

## Featured projects

| Project | What it shows | Evidence |
| --- | --- | --- |
| [Help Desk PowerShell Toolkit](https://github.com/azeemsaim/HelpDesk-PowerShell-Toolkit) | Read-only Windows, network and Entra/Intune device diagnostics, with nine support runbooks (sign-in and Conditional Access, Autopilot, BitLocker, lockouts, Outlook, VPN) | CI on Windows, Ubuntu and macOS. Directory and tenant steps are clearly marked as untested reference procedures |
| [Network Troubleshooting Lab](https://github.com/azeemsaim/network-troubleshooting-lab) | Subnet planning, DHCP/gateway/VPN-overlap checks, ping and traceroute interpretation, firewall rule-order audit, and a container lab proving segmentation with a bastion | Unit tests plus a live isolated Docker run |
| [Defensive Log Triage](https://github.com/azeemsaim/defensive-log-triage) | Windows 4625/4624/4740 and Linux sshd analysis, password-spray and distributed-guessing detection, with a worked investigation that separates a false positive from a compromise | Synthetic logs and unit tests. A learning lab, not SOC employment |
| [Workflow Recovery Lab](https://github.com/azeemsaim/workflow-recovery-lab) | Replay-safe intake, SQLite backup and verified restore | Unit tests. Cloud design is proposed, not deployed |
| [Local AI Ticket Triage](https://github.com/azeemsaim/local-ai-ticket-triage) | Local LLM (Ollama) with schema-constrained output, prompt-injection test cases and a measured evaluation on a labelled fictional set | Real local model runs. Results apply to that fictional set only |

## How I troubleshoot

Collect evidence before changing anything. Isolate one layer at a time (device, network, identity, service). Prefer read-only checks. Escalate with the evidence and document the fix so the next person doesn't start from zero. Each runbook follows those steps.

## How I use AI in engineering

I use Claude, Codex and ChatGPT as engineering assistants. I set the requirements and boundaries, direct the design, run the tests myself, have a separate AI reviewer challenge the work, and decide which findings to act on.

```text
Requirements → Design → AI-assisted implementation → Tests I run → Independent review → Fixes → Release
```

Code in these repositories was written with AI assistance and is labelled that way. My contribution is the problem selection, the decisions, the verification and the evidence. Each README says what was tested and what was not.

## Currently learning

Active Directory and Group Policy (home lab planned) · Microsoft 365 and Intune administration · Linux administration · Defensive security fundamentals
