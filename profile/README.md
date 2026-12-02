## Hi there 👋

![Prismor](Prismor-air.png)

# Prismor

Prismor builds independent control plane for AI agents. It controls agent identity, access and runtime actions by intercepting each tool call before execution, enforcing policy, protecting secrets and recording full audit trails across coding agents, SDKs and MCP workflows

```bash
pip install prismor
```

---

## Mission

Make AI agents safe to deploy in any organization, without slowing developers down

Agents reach production faster than security teams can track them. Prismor closes this gap by answering three questions:

- **How many agents exist?** Inventory across machines, MCP servers and provider keys
- **What can each agent do?** Identity and least-privilege permissions
- **Is each action safe?** Policy checked before execution, with allow, block, mask or human approval

## Goals

- **Block with context.** Contextual judgment keeps false positives low, so developers keep shipping. Teams watch first, then enforce where results hold up
- **Stay open and independent.** Runtime core remains open source under Apache-2.0, with no tie to any model vendor or cloud
- **Cover each place agents act.** Coding agents, agent frameworks, MCP workflows and inference hooks, all under one policy engine
- **Improve with use.** Session history proposes new rules and flags false positives, so policy gets sharper as agents run
- **Give regulated teams evidence.** Signed audit receipts map to OWASP, NIST AI RMF, EU AI Act, SOC 2 and ISO/IEC 42001 controls

---

## Projects

| Repository | Description |
|---|---|
| [prismor](https://github.com/PrismorSec/prismor) | Open-source runtime control plane for AI agents. Intercepts tool calls before execution to allow, block, mask or request approval, with policy-as-code and full audit trail |
| [patchbot](https://github.com/PrismorSec/patchbot) | Vulnerability scanning with customer-supplied scanners and threat feeds, plus coding agents opening fix PRs. Runs as CLI, GitHub Action or scheduled managed-agent deployment |
| [product-sbom-vex](https://github.com/PrismorSec/product-sbom-vex) | Last-mile EU CRA compliance tooling. Generates product-level SBOMs and VEX documents based on CSAF 2.0 |
| [security-playbook](https://github.com/PrismorSec/security-playbook) | Security skill pack for AI coding agents: OWASP code and LLM rules, behavioral guardrails, static analysis guidance |
| [tagdiff](https://github.com/PrismorSec/tagdiff) | Aggregates changelogs across GitHub releases between two versions |

## Contributing

PRs are welcome across all repos. See each repository's README for setup and contribution guidance. Open one issue first when placement is unclear, and run relevant test suites before opening PRs.

Security issues in Prismor itself go through private GitHub security advisories on affected repos

## Community

- [Discord](https://discord.gg/8rBwhz6T) for questions, ideas and discussion
- [X / Twitter](https://x.com/prismor_dev) for updates and announcements
- [prismor.dev](https://www.prismor.dev) for docs and product info
- [contact@prismor.dev](mailto:contact@prismor.dev) for everything else
