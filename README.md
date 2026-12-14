<p align="center">
  <a href="https://guardefi.net">
    <img src="./assets/gentian-banner.svg" alt="Gentian Mevlani — Building fail-closed verification for smart contracts and AI coding agents" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://guardefi.net"><img src="https://img.shields.io/badge/GuardeFi-guardefi.net-10b981?style=for-the-badge&labelColor=06090c" alt="GuardeFi" /></a>
  <a href="https://www.npmjs.com/package/@guardefi/cli"><img src="https://img.shields.io/npm/v/%40guardefi%2Fcli?style=for-the-badge&color=0f766e&labelColor=06090c&logo=npm&logoColor=a6f0cc&label=%40guardefi%2Fcli" alt="npm" /></a>
  <a href="https://github.com/gentianmevlani/guardefi-harness"><img src="https://img.shields.io/badge/Open--Source_Harness-Apache--2.0-1e293b?style=for-the-badge&labelColor=06090c&logo=github&logoColor=a6f0cc" alt="Harness" /></a>
  <a href="https://x.com/Geemevlani"><img src="https://img.shields.io/badge/X-@Geemevlani-111827?style=for-the-badge&labelColor=06090c&logo=x&logoColor=ffffff" alt="X" /></a>
  <a href="mailto:support@guardefi.net"><img src="https://img.shields.io/badge/Contact-support%40guardefi.net-064e3b?style=for-the-badge&labelColor=06090c" alt="Email" /></a>
</p>

---

### What I Build

I build **deterministic, fail-closed verification tools** for two places where silent assumptions get expensive fast: **Ethereum smart-contract upgrades** and **autonomous AI coding agents**.

My bar across every tool: **zero fake scores, zero hidden telemetry, reproducible evidence, and cryptographic receipts over vibes.**

---

### Flagship — [GuardeFi](https://guardefi.net)

Smart contract security before and after launch across **Foundry &amp; Hardhat 2/3** — 32-byte storage collision diffs, bounded Halmos symbolic proofs, Safe multisig preflight, live pinned Anvil fork-proofs with re-init hijack probes, Hunter2 6-engine diff triage, branded offline HTML reports, and a **zero-dependency 12-tool read-only MCP server**.

<table>
  <tr>
    <td width="54%" valign="top">
      <a href="https://github.com/gentianmevlani/guardefi-cli">
        <img src="./assets/guardefi-terminal.png" alt="GuardeFi CLI catching VaultV2Backdoor in 1.31s" width="100%" />
      </a>
    </td>
    <td width="46%" valign="top">
      <p><b>Run locally in 15 seconds:</b></p>
      <pre lang="bash">npm install -g @guardefi/cli
guardefi new my-vault --framework hardhat
cd my-vault
guardefi check . VaultV2Backdoor VaultV1 \
  --isl policies/vault.isl</pre>
      <p><b>Add 12 read-only tools to Claude Code / Cursor:</b></p>
      <pre lang="json">{
  "mcpServers": {
    "guardefi": {
      "command": "npx",
      "args": ["-y", "@guardefi/cli", "mcp"]
    }
  }
}</pre>
      <p>
        <a href="https://github.com/gentianmevlani/guardefi-cli">CLI &amp; MCP Docs</a> ·
        <a href="https://github.com/gentianmevlani/guardefi-harness">Open-Source Harness</a> ·
        <a href="https://guardefi.net/known-limitations.html">Known Limitations</a>
      </p>
    </td>
  </tr>
</table>

---

### Selected Open-Source Projects

#### Smart Contract &amp; Ethereum Security
| Project | Description |
| --- | --- |
| [**`guardefi-cli`**](https://github.com/gentianmevlani/guardefi-cli) | Official CLI &amp; zero-dependency read-only MCP server docs, registry manifests (`server.json`, `glama.json`), and SHA-256 archive verifier |
| [**`guardefi-harness`**](https://github.com/gentianmevlani/guardefi-harness) | Apache-2.0 verification &amp; 77-case benchmark harness, `SafeReleaseGuard` Foundry suite, ERC Proof-Bound Clear Signing vectors &amp; Hardhat plugin |
| [**`guardefi-starter`**](https://github.com/gentianmevlani/guardefi-starter) | Pre-deployment Solidity proxy upgrade &amp; ISL invariant CI starter for Foundry + Halmos |
| [**`state-of-ethereum-upgrades`**](https://github.com/gentianmevlani/state-of-ethereum-upgrades) | Reproducible zero-dependency census of who pushes smart-contract upgrades on Ethereum and how much warning users get |

#### Deterministic Guardrails &amp; Memory for AI Coding Agents
| Project | Description |
| --- | --- |
| [**`volition`**](https://github.com/gentianmevlani/volition) | Pre-tool agent firewall, test-tamper guard, symbol-scoped mandates, and Ed25519 receipts for Claude Code, Cursor, Codex &amp; Antigravity |
| [**`crux`**](https://github.com/gentianmevlani/crux) | Silent-Decision X-Ray, 0-Git-Conflict Semantic Merge Guard, and Post-Diff Behavioral PR Receipts for TypeScript, Python &amp; Rust |
| [**`reflexes`**](https://github.com/gentianmevlani/reflexes) | Deterministic BM25 skill router, example-proven AST checks, and pre-commit gate for AI coding agents (0 model tokens) |
| [**`Claude-Conscious`**](https://github.com/gentianmevlani/Claude-Conscious) | Local procedural memory and task-matched recall for Claude Code |
| [**`jargonaut-cli`**](https://github.com/gentianmevlani/jargonaut-cli) | Governed multi-agent Git worktree orchestrator, SHA-256 rescue capsules, and lockfile-verified `node_modules` cleanup |
| [**`exoskill`**](https://github.com/gentianmevlani/exoskill) | Preview, install, and verify reusable code abilities from your terminal |

---

### Engineering Principles

1. **Separate proof from heuristics.** Label every result honestly (`PROVEN`, `BOUNDED`, `OBSERVED`, `UNKNOWN`) — never blur bounded symbolic execution or LLM heuristics into a fake 95/100 score.
2. **Fail closed.** Unmodeled modifiers, stale build artifacts, or missing solvers produce `REVIEW`, never silent `SHIP`.
3. **Zero-dependency where it counts.** Verification, receipt checking, and MCP stdio bridges shouldn't drag in 400 transitive npm packages.

<p align="center">
  <sub>Denver, CO &nbsp;·&nbsp; <a href="https://guardefi.net"><b>guardefi.net</b></a> &nbsp;·&nbsp; <a href="https://x.com/Geemevlani"><b>@Geemevlani</b></a> &nbsp;·&nbsp; <a href="mailto:support@guardefi.net"><b>support@guardefi.net</b></a></sub>
</p>
