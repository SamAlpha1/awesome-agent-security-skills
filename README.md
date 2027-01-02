# Awesome Agent Security Skills

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Maintained by SamAlpha1](https://img.shields.io/badge/maintained%20by-SamAlpha1-blue.svg)](https://github.com/SamAlpha1)

**A curated, save-worthy map of tools and resources for securing AI agents: skills, MCP servers, tool calls, sandboxes, and the supply chain around them.**

[English](#awesome-agent-security-skills) · [فارسی](#فارسی)

I keep this list because agent skills and MCP servers now run with our tools, our files, and our credentials — and the security tooling for that world is scattered. Everything here is something I would actually point a developer to before they install a skill, connect an MCP server, or give an agent shell access. Scan first. Trust second. — SamAlpha1

## Contents

- [Start here: the 15-minute checklist](#start-here-the-15-minute-checklist)
- [Scanners and auditors](#scanners-and-auditors)
- [MCP security](#mcp-security)
- [Prompt-injection defense and guardrails](#prompt-injection-defense-and-guardrails)
- [Red-teaming and evaluation](#red-teaming-and-evaluation)
- [Sandboxing and permissions](#sandboxing-and-permissions)
- [Skill and plugin registries](#skill-and-plugin-registries)
- [Learning resources](#learning-resources)
- [Inclusion criteria](#inclusion-criteria)
- [Contributing](#contributing)
- [فارسی](#فارسی)

## Start here: the 15-minute checklist

Before you install any agent skill or MCP server:

1. **Scan it** with a scanner below (offline and deterministic where possible) and read every critical finding yourself.
2. **Pin it**: record the exact version or file hashes so a silent update ("rug-pull") gets caught.
3. **Scope it**: least-privilege filesystem paths, no root or home-directory grants, short-lived scoped credentials.
4. **Sandbox it**: run untrusted skills and servers isolated from your real keys, wallet, and browser cookies.
5. **Re-scan on every update**: a clean skill today can change tomorrow.

## Scanners and auditors

- [SkillTrust](https://github.com/SamAlpha1/SkillTrust) — My offline, deterministic scanner for agent skills and MCP configs: grades A–F for prompt injection, dangerous shell, secret access, and unpinned packages, with hash pinning against rug-pulls. No network, no API key.
- [GitHubTrustAuditor](https://github.com/SamAlpha1/GitHubTrustAuditor) — My defensive auditor for GitHub repositories and accounts: evidence-based trust checks, coverage reporting, and repeat-audit comparisons, with a live web scanner.
- [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) — NVIDIA's scanner for AI agent skills, checking SKILL.md-style packages for malicious or risky behavior before installation.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) — Snyk's scanner for agent components and MCP servers, successor to the Invariant MCP-Scan line of tooling.
- [Cisco MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner) — Cisco AI Defense's security scanner for MCP servers and their tool definitions.
- [Tencent AI-Infra-Guard](https://github.com/Tencent/AI-Infra-Guard) — Full-stack AI red-teaming platform covering agent scan, skills scan, and MCP scanning.
- [Agentic Radar](https://github.com/splx-ai/agentic-radar) — Security scanner for LLM agentic workflows, mapping tools and data flows in agent code.
- [AgentShield](https://github.com/affaan-m/agentshield) — Auditor for agent configurations: hardcoded secrets, permission misconfigs, hook injection, and MCP server risks, as a CLI and GitHub Action.
- [mcp-skill-gate](https://github.com/xiaoyuCR7/mcp-skill-gate) — Linter and CI gate for Agent Skills (`SKILL.md`) and MCP servers: spec checks plus security scanning for tool poisoning and leaked secrets, with trigger-collision detection.
- [Skilland Skill Kit](https://github.com/skillandhq/skill-kit) — CLI, security scanner, packager, and GitHub Action for Agent Skills: validates `SKILL.md` specs and scans for prompt injection and hidden exfiltration, with SARIF output.
- [ManifestSift](https://github.com/Ajayprakashk7/manifestsift) — Offline, zero-dependency scanner for MCP configs and Agent Skills: deterministic findings with remediation guidance, JSON/SARIF output, and a GitHub Action gate.
- [ProvenanceLint](https://github.com/SamAlpha1/ProvenanceLint) — My static linter and integrity manifests for agent instructions, skills, and MCP configuration.
- [ModelScan](https://github.com/protectai/modelscan) — Protect AI's scanner for model serialization attacks in serialized model files.
- [rulescope](https://github.com/thesamuraisteve/rulescope) — Auditor for agent context files (`AGENTS.md`, `SKILL.md`, `.mcp.json`): catches prompt-injection, hidden Unicode, hardcoded secrets and unpinned MCP servers, with SARIF output and zero runtime dependencies.
- [skillcordon](https://github.com/BebekSlebew/skillcordon) — Audits the agent skills already installed on your machine: canonical publishers, typosquats, lockfile drift, and quarantine for anything that no longer matches.

## MCP security

- [Model Context Protocol servers](https://github.com/modelcontextprotocol/servers) — The official reference MCP server implementations; read these to learn what a well-scoped server looks like.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) — Official visual testing tool for MCP servers: inspect tools, resources, and prompts before connecting an agent.
- [MCP Registry](https://github.com/modelcontextprotocol/registry) — The official registry project for discovering MCP servers.
- [Trail of Bits MCP Context Protector](https://github.com/trailofbits/mcp-context-protector) **[archived]** — Guards the agent's context against malicious MCP server responses and tool-poisoning attempts.
- [ActionCage](https://github.com/SamAlpha1/ActionCage) — My deterministic policy firewall for agent tool calls: allow, review, or deny, fail-closed and auditable, with standalone policy validation for CI.

## Prompt-injection defense and guardrails

- [Beacon Firewall](https://beaconfirewall.com) — Offline prompt-injection firewall for AI agents; checks tool outputs, emails, documents, and MCP tool descriptions before the agent acts. Closed-source engine, free for individuals.
- [LLM Guard](https://github.com/protectai/llm-guard) **[archived]** — Protect AI's toolkit of input/output scanners for prompt injection, secrets, and toxic content.
- [Guardrails AI](https://github.com/guardrails-ai/guardrails) — Framework for adding structural, type, and quality guardrails around LLM inputs and outputs.
- [Invariant](https://github.com/invariantlabs-ai/invariant) — Guardrails for agents: express security policies over agent traces and enforce them at runtime.
- [bloodwall](https://github.com/yanstd888/bloodwall) — Local agent security firewall for coding-agent hooks: secret redaction, a credential guard, and MCP scanning with hash-pins, with no telemetry.
- [PurpleLlama](https://github.com/meta-llama/PurpleLlama) — Meta's open safety toolkit, including Llama Guard, Prompt Guard, and Code Shield.
- [Rebuff](https://github.com/protectai/rebuff) **[archived]** — Self-hardening prompt-injection detector combining heuristics, an LLM judge, and a vector store of attacks.
- [Vigil](https://github.com/deadbits/vigil-llm) — Prompt-injection detection using embeddings, heuristics, and transformer models.
- [SideEffectMap](https://github.com/SamAlpha1/SideEffectMap) — My deterministic before/after filesystem snapshots that reveal what an agent command actually changed.

## Red-teaming and evaluation

- [garak](https://github.com/NVIDIA/garak) — NVIDIA's LLM vulnerability scanner: probes models and agents for prompt injection, leakage, and unsafe output.
- [promptfoo](https://github.com/promptfoo/promptfoo) — Evaluation and red-teaming framework for LLM apps and agents, with CI-friendly assertions.
- [PyRIT](https://github.com/microsoft/PyRIT) — Microsoft's Python Risk Identification Tool for generative AI red-teaming.

## Sandboxing and permissions

- [E2B](https://github.com/e2b-dev/E2B) — Open-source infrastructure for running agent code in secure, isolated cloud sandboxes.
- [Daytona](https://github.com/daytonaio/daytona) **[archived]** — Secure, elastic infrastructure for running agent-generated code.
- [microsandbox](https://github.com/superradcompany/microsandbox) — Local-first microVM runtime for isolating agent workloads on your own machine.
- [Firecracker](https://github.com/firecracker-microvm/firecracker) — AWS's lightweight microVM technology for strong, fast isolation boundaries.
- [Bubblewrap](https://github.com/containers/bubblewrap) — Unprivileged Linux sandboxing used to confine processes with namespaces and bind mounts.

## Skill and plugin registries

- [Anthropic Skills](https://github.com/anthropics/skills) — Anthropic's public repository of agent skills; useful both as a source and as a reference for skill structure.
- [Claude Plugins Official](https://github.com/anthropics/claude-plugins-official) — Anthropic-managed directory of Claude Code plugins.
- [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) — Large community-curated list of Claude Code skills, hooks, and workflows.
- [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) — Big reusable skill collection for coding agents across multiple harnesses.
- [Awesome Agent Skills](https://github.com/heilcheng/awesome-agent-skills) — Tutorials, guides, and directories for agent skills.

> Registries are distribution, not vetting. Run anything you pull from them through the [15-minute checklist](#start-here-the-15-minute-checklist) first.

## Learning resources

- [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — The ten critical risk categories for autonomous agents, from goal hijack to rogue agents.
- [OWASP Top 10 for LLM Applications](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications) — The classic LLM risk list that the agentic list builds on.
- [Simon Willison on prompt injection](https://simonwillison.net/tags/prompt-injection/) — The most consistent running analysis of prompt-injection attacks and why they are hard to fully solve.
- [MITRE ATLAS](https://atlas.mitre.org/) — Adversarial threat landscape for AI systems: real attack techniques mapped to mitigations.

## Inclusion criteria

A resource earns a place here only if it is:

1. **Real and reachable** — a working project or publication, verified at inclusion time, not a landing page or a vaporware announcement.
2. **Security-relevant** — it helps you scan, contain, audit, or understand agent risk; general agent frameworks belong on other lists.
3. **Honestly described** — one line, no marketing claims, no star counts (they go stale), limitations noted where they matter.
4. **Maintained or canonical** — actively maintained, or a reference that stays useful even when quiet.

My own projects are marked "My" in their descriptions and held to the same criteria. If something here stops meeting the bar, open an issue and I will remove it.

## Contributing

Found a tool that belongs here, or one that no longer does? Open an issue with the **Suggest a resource** template, or send a pull request — see [CONTRIBUTING.md](CONTRIBUTING.md). Small, well-evidenced suggestions get merged fastest.

If this list saved you from installing something sketchy, a star helps other developers find it before they need it.

## فارسی

من این لیست رو نگه می‌دارم چون اسکیل‌های ایجنت و سرورهای MCP حالا با ابزارها، فایل‌ها و اعتبارنامه‌های خودمان اجرا می‌شوند و ابزارهای امنیت این دنیا پراکنده‌اند. هر چیزی که اینجاست، چیزی است که واقعاً به یک توسعه‌دهنده نشان می‌دهم قبل از اینکه اسکیلی نصب کند، سرور MCP وصل کند یا به ایجنتی دسترسی شل بدهد.

چک‌لیست ۱۵ دقیقه‌ای قبل از نصب هر اسکیل یا سرور MCP:

1. **اسکن کن** با یکی از اسکنرهای این لیست و هر یافته بحرانی را خودت بخوان.
2. **پین کن**: نسخه دقیق یا هش فایل‌ها را ثبت کن تا آپدیت بی‌سروصدا («راگ‌پول») لو برود.
3. **محدود کن**: کمترین دسترسی لازم، بدون دسترسی به ریشه یا پوشه خانه، با اعتبارنامه‌های کوتاه‌عمر و محدود.
4. **سندباکس کن**: اسکیل و سرور نامطمئن را جدا از کلیدها، کیف پول و کوکی‌های واقعی‌ات اجرا کن.
5. **با هر آپدیت دوباره اسکن کن**: اسکیل سالم امروز ممکن است فردا عوض شود.

معیار ورود به این لیست: واقعی و در دسترس بودن، ارتباط مستقیم با امنیت ایجنت، توضیح صادقانه یک‌خطی بدون ادعای تبلیغاتی و بدون عدد ستاره، و نگهداری فعال یا مرجع بودن. پروژه‌های خودم با کلمه «My» مشخص شده‌اند و همان معیارها رویشان اعمال می‌شود.

اگر ابزاری می‌شناسی که جایش اینجاست، یا ابزاری اینجاست که دیگر نباید باشد، ایشو باز کن. اگر این لیست جلوی نصب یک چیز مشکوک را برایت گرفت، یک ستاره کمک می‌کند توسعه‌دهنده‌های دیگر هم قبل از نیاز پیدایش کنند.

> اول اسکن کن، بعد اعتماد کن. — SamAlpha1

## Author

Curated and maintained by **SamAlpha1** — security engineering, AI-agent safety and Web3 infrastructure.

- GitHub: https://github.com/SamAlpha1
- X: https://x.com/SamAlpha_

> Scan first. Trust second. — SamAlpha1

## License

[MIT](LICENSE) © SamAlpha1
