# Aethelnet Epistemic Observer (Live Sandbox & Frontend)

[![Live Sandbox](https://img.shields.io/badge/Live_Sandbox-aethelburg.network-16a34a.svg)](https://aethelburg.network)
[![Backend: Aethelnet Node](https://img.shields.io/badge/Backend-aethelnet--node-009688.svg)](https://github.com/aethelnet/aethelnet-node)
[![Kernel: Aethelnet Core](https://img.shields.io/badge/Kernel-aethelnet--core-1f5c4b.svg)](https://github.com/aethelnet/aethelnet-core)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL_3.0-blue.svg)](LICENSE)

> **Interactive Live Sandbox (in-browser, zero login or install required):** **[https://aethelburg.network](https://aethelburg.network)**

**Aethelnet Epistemic Observer** is the browser-based inspection and verification frontend for **[Aethelnet Node](https://github.com/aethelnet/aethelnet-node)** — a local-first epistemic knowledge graph and Model Context Protocol (MCP) memory server.

---

## Core Capabilities

- **Interactive Conflict & Provenance Graph**: Visualizes directed, source-attributed knowledge graphs across multiple domains — including biomedical variant conflicts (`ClinVar` oncology case) and historical provenance disputes (`Project Echo` colonial restitution case).
- **4-Tier Epistemic Weighting & Arbitration**: Inspects verbatim evidence quotes, source tiers, authorship provenance, and deterministic contradiction verdicts (`DECISIVE LEAD` vs. `DEADLOCK` for Human-in-the-Loop review).
- **Deterministic Offline `SHA-256` State Root Verification**: Verifies canonical off-chain `NIST SHA-256` graph digests and exports portable offline evidence archives directly from the browser — with zero cloud lock-in and zero blockchain dependencies.

---

## Local Development

```bash
npm install
npm run dev
```

To connect the frontend to a local `aethelnet-node` daemon running on `http://127.0.0.1:8001` with bearer-token authentication enabled, paste your agent token in the UI token prompt or set `VITE_AETHELNET_TOKEN=...` in a git-ignored `.env.local` file.

---

## Ecosystem

- **[aethelnet-node](https://github.com/aethelnet/aethelnet-node)** — Local-first FastAPI + SQLite WAL knowledge graph & 8-tool MCP memory server.
- **[aethelnet-core](https://github.com/aethelnet/aethelnet-core)** — Continuous-time graph dynamics, epistemic weighting math, and reproducible recall benchmarks.
- **[project-echo](https://github.com/aethelnet/project-echo)** — Zero-Docker open-source provenance and restitution research workbench ([echo.aethelburg.network](https://echo.aethelburg.network)).

*License: GNU Affero General Public License v3.0 (`AGPL-3.0`)*
