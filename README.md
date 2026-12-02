# .github

Self-improving security layer for developers and AI agents

![PrismorSec](github-readme.jpg)

# Prismor

**Stop agents from going rogue**

Prismor secures AI agents with self-improving policy. It sits between agent reasoning and tool execution, checks each action against policy before it runs, then allows, blocks, escalates to humans or logs it.

- **Immune layer for every agent action:** local self-hosting for developers, central IAM and policy for enterprises
- **One platform for visibility and control:** watch agent actions in real time, then switch from observe to enforce when false positives look low
- **Open core:** runtime is Apache-2.0 and free. Managed console adds fleet visibility, audit trail and org policy

Docs and product info live at [prismor.dev](https://prismor.dev)


## Works with

**Coding agents:** Claude Code, Cursor, Windsurf, Codex, GitHub Copilot CLI, Gemini CLI, Kiro CLI, OpenCode, Goose, OpenHands, Qwen Code, Crush, Grok Build, Google Antigravity and more

**Agent frameworks:** OpenAI Agents SDK, LangChain and LangGraph, CrewAI, Pydantic AI, Google ADK, Microsoft Agent Framework, LlamaIndex, smolagents, AG2, Mastra, BeeAI, Claude Agent SDK and more

## Projects

| Repository | Description |
|---|---|
| [prismor](https://github.com/PrismorSec/prismor) | Core runtime security layer for AI agents. Blocks dangerous commands, prevents secret leaks, screens supply-chain installs and enforces runtime policy. Formerly `immunity-agent` |
| [product-sbom-vex](https://github.com/PrismorSec/product-sbom-vex) | Last-mile EU CRA compliance tooling. Generates product-level SBOMs and VEX documents based on CSAF 2.0 |
| [security-playbook](https://github.com/PrismorSec/security-playbook) | Security skill pack for AI coding agents: OWASP code and LLM rules, behavioral guardrails, static analysis guidance |
| [tagdiff](https://github.com/PrismorSec/tagdiff) | Aggregates changelogs across GitHub releases between two versions |

## Contributing

PRs are welcome across all repos. Contributions follow one rule: fewest lines fitting existing design. Prefer config over code, and write detection patterns in YAML policy files. Open one issue first when placement is unclear, and run `pytest` before opening PRs.

**Security issues in Prismor itself** go through private GitHub security advisories on affected repos. Code of Conduct concerns go to [contact@prismor.dev](mailto:contact@prismor.dev)

## Community

- [Discord](https://discord.gg/8rBwhz6T) for questions, ideas and discussion
- [X / Twitter](https://x.com/prismor_dev) for updates and announcements
- [prismor.dev](https://prismor.dev) for docs and product info
- [contact@prismor.dev](mailto:contact@prismor.dev) for everything else
