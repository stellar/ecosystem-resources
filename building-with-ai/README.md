# Building on Stellar with AI

> **Note:** This section will be updated over time as AI tooling for Stellar development evolves.

## In this Directory

| Item | Link |
|------|------|
| Raven — Stellar MCP Server | [raven.stellar.org](https://raven.stellar.org) |
| Stellar Docs MCP Server | [developers.stellar.org/mcp](https://developers.stellar.org/docs/build/building-with-ai#stellar-docs-mcp-server) |
| Stellar AI Guide (regional monorepo) | [kaankacar/stellar-ai-guide](https://github.com/kaankacar/stellar-ai-guide) |
| Stellar Skills Marketplace | [skills.stellar.org](https://skills.stellar.org/) |
| Stellar Dev Skill | [stellar/stellar-dev-skill](https://github.com/stellar/stellar-dev-skill) |
| LumenLoop Skills | [lumenloop/lumenloop-skills](https://github.com/lumenloop/lumenloop-skills) |
| stellar-build | [kaankacar/stellar-build](https://github.com/kaankacar/stellar-build) |
| OpenZeppelin Skills | [OpenZeppelin/openzeppelin-skills](https://github.com/OpenZeppelin/openzeppelin-skills) |
| Stellar MCP Server | [kalepail/stellar-mcp-server](https://github.com/kalepail/stellar-mcp-server) |
| XDR MCP | [stellar-experimental/mcp-stellar-xdr](https://github.com/stellar-experimental/mcp-stellar-xdr) |
| x402 Payments | [stellar/x402-stellar](https://github.com/stellar/x402-stellar) |
| Agentic Payments guide (x402 + MPP) | [`../agentic-payments/`](../agentic-payments/README.md) |
| Stellar CLI for Agents | [`../agentic-payments/stellar-cli-for-agents.md`](../agentic-payments/stellar-cli-for-agents.md) |

AI-powered tools are increasingly available to help developers build on Stellar more efficiently. This guide covers the current landscape.

## Available Tools

### Raven — Stellar MCP Server for AI Agents

A remote Model Context Protocol (MCP) server that gives AI agents unified access to Stellar documentation and live ecosystem data. Raven combines Stellar Docs search, LumenLoop ecosystem data, Stellar Light, and ecosystem skills into cross-referenced answers through two tools: `search` (find docs and ecosystem info) and `execute` (query live ecosystem data). It replaces Stella, the retired Stellar AI chat assistant.

- **Server:** [raven.stellar.org](https://raven.stellar.org)
- **Source:** [stellar-experimental/stellar-raven](https://github.com/stellar-experimental/stellar-raven)
- **Docs:** [developers.stellar.org/docs/build/building-with-ai](https://developers.stellar.org/docs/build/building-with-ai) — connection instructions for Claude Code, Codex, VS Code, Cursor, Claude desktop, and other MCP clients

**Connecting from Claude Code** (the way to use Raven when building):
```bash
claude mcp add --transport http stellar-raven "https://raven.stellar.org/mcp"
# then sign in via OAuth when prompted
```

> **Playground:** [raven.stellar.org/playground](https://raven.stellar.org/playground) (sign-in required) exists to *demo* what Raven can do — use it to see how it works, not as your development workflow. When building, connect the remote MCP server to your agent directly.

Raven is a live hosted server — it complements (rather than replaces) the static `llms.txt` file and the installable Stellar Skills below. If you only need the documentation, use the lighter Stellar Docs MCP server instead. All of these work well together.

### Stellar Docs MCP Server

The official MCP server for the Stellar documentation site. Your agent can search the docs, read full pages and OpenAPI specs, load Stellar skill guides (in clients that support MCP resources), and report pages that are wrong or out of date to the docs team. It needs no sign-in, is read-only apart from feedback, and serves the same published content as the docs site.

Use it when you want answers grounded in the official docs and nothing else. Use Raven when you also want live ecosystem data.

- **Server:** `https://developers.stellar.org/mcp`
- **Docs:** [developers.stellar.org/docs/build/building-with-ai#stellar-docs-mcp-server](https://developers.stellar.org/docs/build/building-with-ai#stellar-docs-mcp-server) — connection instructions for Claude Code, Codex, VS Code, Cursor, Claude desktop, and other MCP clients

**Connecting from Claude Code:**
```bash
claude mcp add --transport http --scope user stellar-docs "https://developers.stellar.org/mcp"
# then run /mcp to confirm it is connected
```

`--scope user` makes the server available in every project. Leave it off to add it to the current project only. On any docs page, the page menu also offers **Copy MCP server URL**, **Connect to Cursor**, and **Connect to VS Code**.

The server describes itself: once connected, your client lists the current tools and resources. Ask your agent "What tools does the Stellar Docs MCP give you?" to see the current set.

### llms.txt — Machine-Readable Stellar Docs

A structured digest of the Stellar documentation formatted for feeding directly into LLMs. Covers Build, Learn, Tokens, Data, Tools, Networks, and Validators sections.

- **URL:** [developers.stellar.org/llms.txt](https://developers.stellar.org/llms.txt)
- **Use:** Paste into your AI assistant's context window to provide up-to-date Stellar context and help reduce hallucinations.

### OpenZeppelin MCP Server

Generate secure Stellar smart contracts using AI through the Model Context Protocol.

| Feature | Details |
|---------|---------|
| **URL** | [mcp.openzeppelin.com](https://mcp.openzeppelin.com/) |
| **Purpose** | AI-assisted contract generation |
| **Based On** | OpenZeppelin Stellar Contracts |

**Capabilities:**
- Generate fungible tokens (SEP-41)
- Generate NFTs (SEP-50)
- Generate stablecoins
- Configure features via natural language

**Example Prompt:**
> "Create a fungible token called 'MyToken' with symbol 'MTK', 18 decimals, mintable and burnable, with role-based access control"

### OpenZeppelin Skills (Claude Code)

Claude Code plugin providing secure contract development skills across several chains (Solidity, Cairo, Stylus, Sui, Stellar); three are relevant to Stellar.

**Install:**
```bash
/plugin marketplace add OpenZeppelin/openzeppelin-skills
```

**Stellar-relevant skills:**
- `setup-stellar-contracts` — scaffold an audited Soroban contract project
- `upgrade-stellar-contracts` — migrate and upgrade existing contracts safely
- `develop-secure-contracts` — guided secure development workflow (cross-chain)

**Repository:** [OpenZeppelin/openzeppelin-skills](https://github.com/OpenZeppelin/openzeppelin-skills)

### Stellar MCP Server (kalepail)

An MCP server running on Cloudflare Workers that exposes Stellar wallet, token, and contract tools directly to Claude and other AI clients.

- **Repository:** [kalepail/stellar-mcp-server](https://github.com/kalepail/stellar-mcp-server)
- **Use:** Give your AI agent live access to Stellar network operations — no manual SDK wiring needed.

### XDR MCP (leighmcculloch)

An MCP server that decodes and encodes Stellar XDR to and from JSON for AI agents.

- **Repository:** [stellar-experimental/mcp-stellar-xdr](https://github.com/stellar-experimental/mcp-stellar-xdr)
- **Use:** Let AI agents read and construct raw Stellar transactions and envelopes without manual XDR parsing.

### x402 — HTTP Payments for AI Agents

Repurposes the HTTP 402 Payment Required status into a real payment mechanism powered by Soroban auth entry signing. AI agents can autonomously pay for API calls without human intervention.

**How it works:**
1. Agent hits a paywalled endpoint, receives a `402` with payment instructions
2. Agent signs a Soroban auth entry and retries with the payment header
3. A facilitator verifies the payment and settles on-chain

**Facilitator options:** x402 is permissionless. The protocol never requires an API key. Each operator sets its own auth.

- **Build on Stellar Relayer** (OpenZeppelin x402 plugin) — testnet and mainnet; needs an OpenZeppelin Channels API key on both
- **Coinbase x402 facilitator** — testnet only; no API key, fees sponsored
- **Your own** — run a facilitator, or facilitate in your own process; that account pays the fees

Call `GET <facilitator-url>/supported` to check that an operator serves your network before you go live. On Build on Stellar Relayer, send your API key with the call. Without it, the endpoint answers `401 Unauthorized`.

- **Full guide (x402 + MPP with code):** [agentic-payments/](../agentic-payments/README.md)
- **Docs:** [developers.stellar.org/docs/build/agentic-payments/x402](https://developers.stellar.org/docs/build/agentic-payments/x402)
- **Official monorepo:** [stellar/x402-stellar](https://github.com/stellar/x402-stellar)
- **Community demo:** [jamesbachini/x402-Stellar-Demo](https://github.com/jamesbachini/x402-Stellar-Demo)
- **Supported wallets:** Varial (extension, and Mobile through WalletConnect), Albedo, Hana, HOT, Klever, OneKey, [Scopuly](https://extension.scopuly.com/)

### Stellar CLI for Agents

The Stellar CLI (28.1.0+) works as a wallet your agent drives from the terminal. `stellar skill` loads the CLI's conventions into the agent's context. `stellar token approve` gives the agent a capped, expiring allowance that the network enforces. `--build-only` drafts transactions for a human to sign.

- **Guide:** [agentic-payments/stellar-cli-for-agents.md](../agentic-payments/stellar-cli-for-agents.md)
- **Docs:** [developers.stellar.org/docs/tools/cli/agent-cli](https://developers.stellar.org/docs/tools/cli/agent-cli)

### Context7 for Documentation

Use Context7 to query up-to-date Stellar documentation in AI assistants.

**Library IDs:**
- Stellar SDK documentation
- Soroban contract examples
- Integration guides

### Stellar Skills Marketplace — skills.stellar.org

The official marketplace for browsing Stellar agent skills. Curated modules give AI agents (Claude Code, Cursor, OpenAI Codex) the right Stellar context before they write code.

- **URL:** [skills.stellar.org](https://skills.stellar.org/)
- **Covers:** Soroban smart contracts, frontend & wallets, Stellar Assets & SAC, RPC & Horizon APIs, agent payments (x402 + MPP), ZK proofs, SEPs & ecosystem, cross-chain (CCTP, Axelar, LayerZero), post-quantum signatures (ML-DSA)
- **Community skills:** contributed and maintained by their authors — OpenZeppelin Contracts, DeFindex SDK, Soroswap SDK, SODAX, Trustless Work Escrow, Stellar Registry, Scopuly Wallet, Caatinga, and more; browse the full list on the site

### Stellar Dev Skill

An AI skill that gives assistants deep, current knowledge of the Stellar development ecosystem. The nine sub-skills are each self-contained; the larger ones are a short `SKILL.md` router plus companion files that load only when the task calls for them, so your agent pulls in the frontend or ZK material without dragging in the rest.

**Repository:** [stellar/stellar-dev-skill](https://github.com/stellar/stellar-dev-skill)

**Covers:**
- Soroban smart contracts (Rust SDK, WebAssembly)
- Client SDKs: stellar-sdk (JavaScript), Python, Go, Rust
- Stellar RPC (preferred) and Horizon (legacy)
- Stellar Assets, SAC, trustlines
- Wallets: Varial, Stellar Wallets Kit, Smart Accounts
- Agent payments: x402 and the Machine Payments Protocol (MPP)
- ZK proofs, security patterns, common pitfalls
- Cross-chain: Circle CCTP, Axelar GMP/ITS, and LayerZero OApp/OFT — including USDT0, native USDT on Stellar
- Post-quantum signatures: ML-DSA signers for contract accounts (see [Quantum Readiness](https://developers.stellar.org/docs/build/quantum-readiness))
- DeFi protocols and ecosystem tools

**Installing in Claude Code:**
```bash
/plugin marketplace add stellar/stellar-dev-skill
/plugin install stellar-dev@stellar-dev
```

**Other agents:**
```bash
npx skills add https://github.com/stellar/stellar-dev-skill
```

**OpenClaw** (copies every skill into the shared skills directory):
```bash
git clone https://github.com/stellar/stellar-dev-skill
mkdir -p ~/.openclaw/skills && cp -R stellar-dev-skill/skills/* ~/.openclaw/skills/
```

**Upgrading from 1.x:** since v2.0.0, every skill name starts with `stellar-`. For example, `smart-contracts` is now `stellar-smart-contracts`. If you installed an earlier version, follow the [upgrade steps](https://github.com/stellar/stellar-dev-skill#upgrading-from-1x) for your tool. With `npx skills` or copied folders, you must also remove the old names.

**Raw Markdown copies:** the docs site also serves a copy of each official skill, listed in [`index.json`](https://developers.stellar.org/.well-known/agent-skills/index.json). The [Stellar Docs MCP Server](#stellar-docs-mcp-server) offers the same copies as resources, such as `mintlify://skills/assets`. A copy can be older than the repository's version. Its `source` field names the commit it came from.

> **Note:** This skill is AI-generated and currently under manual review. Contributions and PRs are welcome.

### LumenLoop Skills — Ecosystem Research

Eight agent skills for researching the Stellar ecosystem, wired to LumenLoop's free, read-only ecosystem MCP server. LumenLoop indexes public Stellar projects, Stellar Community Fund submissions, and editorial content, and exposes it as 18 query tools over the Model Context Protocol — any MCP client can connect (Claude, ChatGPT, Gemini, Cursor).

**Skills included:** ecosystem scout (sector landscapes), project dossier (due diligence), SCF submission radar, integration finder, ecosystem digest, builder quickstart, content auditor, and MCP connect.

**Installing in Claude Code:**
```bash
/plugin marketplace add lumenloop/lumenloop-skills
/plugin install lumenloop-skills@lumenloop
```

Other MCP clients can connect directly to `https://mcp.lumenloop.com` and use the skill files as plain-markdown playbooks.

- **Repository:** [lumenloop/lumenloop-skills](https://github.com/lumenloop/lumenloop-skills)
- **MCP server:** [mcp.lumenloop.com](https://mcp.lumenloop.com) — read-only, public ecosystem data

### stellar-build — Full-Journey Skill Pack

A one-command install that drops an end-to-end Stellar development journey into Claude Code and OpenAI Codex CLI: 46 skills covering idea discovery, planning, architecture, implementation, mainnet deployment, and Stellar Community Fund grant submission.

**Install:**
```bash
curl -fsSL https://raw.githubusercontent.com/kaankacar/stellar-build/main/install.sh | bash
```

> Prefer to inspect before running? Download [`install.sh`](https://github.com/kaankacar/stellar-build/blob/main/install.sh), review it, then run `bash install.sh`.

**Includes:**
- Idea and validation skills grounded in the LumenLoop ecosystem catalog (728 projects) and Electric Capital developer data (~9,000 repos)
- PRD, UX design, architecture, and story-driven development workflows
- Devnet → mainnet deployment checklist plus 10 SCF grant lifecycle skills
- Six callable AI personas (analyst, PM, tech writer, UX designer, architect, developer) and a multi-agent "party mode"

**Repository:** [kaankacar/stellar-build](https://github.com/kaankacar/stellar-build)

### Stellar AI Guide — Regional Developer Guides

A monorepo of regional AI-assisted developer guides for Stellar hackathons and events. Country-agnostic docs live at the repo root (free AI setup, recommended AI tools, starter prompts with a CLAUDE.md template); each country folder adds local dev setup, anchor integrations, and hackathon resources.

**Repository:** [kaankacar/stellar-ai-guide](https://github.com/kaankacar/stellar-ai-guide)

**Coverage:**
- **Mexico** (`countries/mx`) — Etherfuse MXN/CETES rails, SPEI, AlfredPay, BlindPay
- **Brazil** (`countries/br`) — PIX rails, Etherfuse BRL/TESOURO, Manteca BRL/USDC, dedicated PIX guide
- **New countries** — `countries/_template` provides the skeleton for contributing additional regions

The country-agnostic AI setup, prompt templates, and Soroban debugging material is broadly applicable anywhere.

## Resources

**Stellar-native AI tools:**
- [Raven — Stellar MCP Server for AI Agents](https://raven.stellar.org)
- [Stellar Docs MCP Server](https://developers.stellar.org/docs/build/building-with-ai#stellar-docs-mcp-server)
- [llms.txt — Machine-Readable Stellar Docs](https://developers.stellar.org/llms.txt)
- [Stellar Skills Marketplace](https://skills.stellar.org/)
- [Stellar Dev Skill](https://github.com/stellar/stellar-dev-skill)
- [LumenLoop Skills](https://github.com/lumenloop/lumenloop-skills)
- [stellar-build](https://github.com/kaankacar/stellar-build)
- [OpenZeppelin Skills (Claude Code)](https://github.com/OpenZeppelin/openzeppelin-skills)
- [Stellar MCP Server](https://github.com/kalepail/stellar-mcp-server)
- [XDR MCP](https://github.com/stellar-experimental/mcp-stellar-xdr)
- [x402 — HTTP Payments for AI Agents](https://developers.stellar.org/docs/build/agentic-payments/x402)
- [OpenZeppelin MCP Server](https://mcp.openzeppelin.com/)
- [OpenZeppelin Contract Wizard](https://wizard.openzeppelin.com/stellar)
- [Stellar AI Guide — Regional Developer Guides](https://github.com/kaankacar/stellar-ai-guide)

**General:**
- [Stellar Developer Docs](https://developers.stellar.org/)
- [Stellar Developer Discord](https://discord.gg/stellardev)

---

*Last updated: December 2026*

*This guide will be expanded as new AI tools become available for Stellar development.*
