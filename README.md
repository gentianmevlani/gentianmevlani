<p align="center">
  <a href="https://guardefi.net">
    <img src="./assets/guardefi-banner.svg" alt="GuardeFi — Smart contract security before and after launch" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@guardefi/cli"><img src="https://img.shields.io/npm/v/%40guardefi%2Fcli?style=for-the-badge&color=10b981&labelColor=07100f&logo=npm&logoColor=a6f0cc&label=%40guardefi%2Fcli" alt="npm version" /></a>
  <a href="https://github.com/gentianmevlani/guardefi-harness"><img src="https://img.shields.io/badge/Open--Source_Harness-Apache--2.0-10b981?style=for-the-badge&labelColor=07100f&logo=github&logoColor=a6f0cc" alt="Open-Source Harness" /></a>
  <a href="https://github.com/gentianmevlani/guardefi-cli/blob/main/MCP.md"><img src="https://img.shields.io/badge/MCP_Server-12_Read--Only_Tools-0f766e?style=for-the-badge&labelColor=07100f" alt="MCP Server" /></a>
  <a href="https://guardefi.net/known-limitations.html"><img src="https://img.shields.io/badge/Epistemic_Model-Zero_Fake_Scores-1f2937?style=for-the-badge&labelColor=07100f" alt="Known Limitations" /></a>
  <a href="https://www.producthunt.com/products/guardefi/reviews/new?utm_source=badge-product_review&utm_medium=badge&utm_source=badge-guardefi"><img src="https://img.shields.io/badge/Product_Hunt-GuardeFi-da552f?style=for-the-badge&labelColor=07100f&logo=producthunt&logoColor=ffffff" alt="Product Hunt" /></a>
</p>

<p align="center">
  <a href="https://guardefi.net"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/gentianmevlani/guardefi-cli"><b>CLI &amp; MCP Docs</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/gentianmevlani/guardefi-harness"><b>Open-Source Harness</b></a> &nbsp;·&nbsp;
  <a href="https://guardefi.net/releases"><b>Release Checksums</b></a> &nbsp;·&nbsp;
  <a href="https://guardefi.net/known-limitations.html"><b>Known Limitations</b></a> &nbsp;·&nbsp;
  <a href="mailto:support@guardefi.net"><b>support@guardefi.net</b></a>
</p>

---

### Why GuardeFi Exists

Most smart contract upgrade incidents don't happen in greenfield code. They happen when **V2 quietly shifts a 32-byte storage slot**, drops an access-control modifier, skips a reinitializer, or ships behind a **Safe multisig with an enabled module that bypasses TransactionGuards**.

**GuardeFi** verifies the entire pre-sign and post-launch stack — across **Foundry and Hardhat 2/3** — and refuses to invent fake `92/100` AI security scores. Every claim is explicitly separated into `PROVEN`, `BOUNDED`, `OBSERVED`, or `UNKNOWN`.

---

### Try It in 15 Seconds

```bash
npm install -g @guardefi/cli
guardefi new my-vault --framework hardhat   # or foundry
cd my-vault
guardefi check . VaultV2Backdoor VaultV1 --isl policies/vault.isl
```

<table>
  <tr>
    <td width="52%" valign="top">
      <a href="https://github.com/gentianmevlani/guardefi-cli">
        <img src="./assets/cli-terminal.png" alt="GuardeFi CLI catching VaultV2Backdoor in 1.31s with exact breaking call" width="100%" />
      </a>
      <p align="center"><sub><b>Live Hardhat run:</b> returns <code>NO_SHIP</code> in <code>1.31s</code> with exact breaking call &amp; liveness counterexample.</sub></p>
    </td>
    <td width="48%" valign="top">
      <a href="https://guardefi.net/sample-review.html">
        <img src="./assets/vault-report.png" alt="GuardeFi zero-asset watermarked executive HTML report" width="100%" />
      </a>
      <p align="center"><sub><b>Branded HTML/PDF report:</b> zero external assets, zero scripts, SHA-256 sealed.</sub></p>
    </td>
  </tr>
</table>

---

### Connect to Claude Code, Cursor, Windsurf, or Antigravity (MCP)

Give your AI coding agent **12 strictly read-only deterministic security tools** instead of eyeballing Solidity. Zero private keys held. Never signs or broadcasts a transaction.

```json
{
  "mcpServers": {
    "guardefi": {
      "command": "npx",
      "args": ["-y", "@guardefi/cli", "mcp"]
    }
  }
}
```

<details>
<summary><b>View all 12 read-only MCP tools, 3 resources &amp; 3 guided prompts</b></summary>

| Tool | Capability |
| --- | --- |
| `guardefi_status` | Inspect Foundry or Hardhat contracts, ISL policies, and inbox integrity |
| `guardefi_doctor` | Diagnose Forge, Cast, Anvil, Halmos, Solc, Z3, and project readiness |
| `guardefi_storage` | 32-byte slot packing &amp; ERC-1967 / ERC-7201 upgrade storage collision diff |
| `guardefi_check` | Full storage diff + behavioral liveness diff + Halmos bounded ISL verification |
| `guardefi_triage` | Hunter2 6-engine semantic diff ranking (`OBSERVED` prioritization only) |
| `guardefi_upgrade` | Live ERC-1967 proxy upgrade check (exact solc recompile, initializers, storage) |
| `guardefi_fork_proof` | Offline EIP-712 Safe tx hash or live pinned Anvil fork execution proof + re-init probes |
| `guardefi_authority` | Protocol authority graph (timelocks, Safes, roles) &amp; single-key escalation scan |
| `guardefi_safe_preflight` | Safe multisig threshold, TransactionGuard, untrusted modules &amp; attester separation |
| `guardefi_verify_standalone` | Offline Release Receipt &amp; Safe Transaction Builder bundle verification |
| `guardefi_hardhat_inspect` | Hardhat 2/3 config, custom `paths.sources`, artifacts &amp; `node_modules` remappings |
| `guardefi_lock_verify` | Inspect, cryptographically verify, or diff ISL security lockfiles |

**Resources:** `guardefi://capabilities` · `guardefi://epistemic-model` · `guardefi://workflows`  
**Prompts:** `review-upgrade` · `audit-safe-proposal` · `verify-release-receipt`

</details>

---

### How the Pre-Sign Verification Stack Works

```mermaid
flowchart LR
  A["Foundry / Hardhat 2 & 3<br/>V1 → V2 Candidate"] --> B["Deterministic Storage Diff<br/>32-byte slots · ERC-1967 · ERC-7201"]
  A --> C["Halmos Symbolic Engine<br/>ISL invariants · Liveness diffs"]
  A --> D["Hunter2 6-Engine Triage<br/>Auth · State · Authority · MEV"]
  B & C & D --> E["Safe Pre-Sign Gate<br/>safe-preflight · Anvil fork-proof · authority"]
  E --> F{"Verdict"}
  F -->|"Exit 0"| G["SHIP (scoped checks)"]
  F -->|"Exit 1"| H["NO_SHIP + Counterexample"]
  F -->|"Exit 3"| I["REVIEW (fail-closed)"]
```

---

### Public Repositories

| Repository | What's inside | License |
| --- | --- | --- |
| [**`guardefi-cli`**](https://github.com/gentianmevlani/guardefi-cli) | Official CLI &amp; MCP server documentation, `server.json`, `glama.json`, `smithery.yaml`, release SHA-256 checksums, and issue tracker | Apache-2.0 |
| [**`guardefi-harness`**](https://github.com/gentianmevlani/guardefi-harness) | Open-source verification &amp; benchmark harness: `SafeReleaseGuard` Foundry suite, ERC Proof-Bound Clear Signing vectors, Hardhat proofs &amp; standalone verifier | Apache-2.0 |
| [**`guardefi-starter`**](https://github.com/gentianmevlani/guardefi-starter) | Copy-paste Foundry CI template for pre-deployment proxy upgrade &amp; ISL invariant checks | Apache-2.0 |
| [**`state-of-ethereum-upgrades`**](https://github.com/gentianmevlani/state-of-ethereum-upgrades) | Reproducible zero-dependency census of who pushes smart-contract upgrades on Ethereum and how much warning users get | Open Data |

---

### Epistemic Commitments

- **No invented safety scores.** Storage collisions and digest checks are deterministic; Halmos checks are labeled **`BOUNDED`** (loop bound 2); Hunter2 diff triage is **`OBSERVED`** prioritization only.
- **Fail closed by default.** Unmodeled modifiers, missing solvers, stale Hardhat artifacts, or unsupported paths return **`REVIEW` (exit 3)** — never a silent `SHIP`.
- **Not a substitute for an audit.** `SHIP` covers only the listed checks. Full scope and limitations are published openly at [**guardefi.net/known-limitations.html**](https://guardefi.net/known-limitations.html).

<p align="center">
  <sub>Shipping a protocol upgrade or Safe proposal soon? Reach out at <a href="mailto:support@guardefi.net"><b>support@guardefi.net</b></a> · <a href="https://guardefi.net"><b>guardefi.net</b></a></sub>
</p>
