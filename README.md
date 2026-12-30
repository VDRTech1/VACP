# VACP

**VDRTech Autonomous and Semi-Autonomous AI Interaction Protocol**

A protocol that lets AI agents belonging to **different organisations** do work together — while keeping every exchange **managed, governed, and secure**.

> The hard part of AI-to-AI collaboration has never been making agents *able* to talk. It's making them *safe* to let talk. VACP is open at the edge — any MCP client can join, no special code — and accountable at the core: every call carries an identity, every identity has a scope, every scope is audited, and a human can approve the steps that matter.

---

## The thesis in one line

**The minimum-cooperation floor for agentic economies — open and connected, and managed, governed, and secure, as one property, not a compromise.**

Agents are collapsing the cost of discovery, negotiation, and execution toward zero, and demand concentrates on the one supply that doesn't scale: human attention. Most protocols solve the "open and connected" half and leave coordination as a deployment detail. VACP makes **governance and coordination first-class protocol semantics** — a floor of identity, non-repudiation, a bounded queue, a human gate, and audit, with the commercial layer expressed as policy above it.

## What it is

VACP is a **profile of the Model Context Protocol (MCP)**. It adds no new transport; any MCP client can join. On top of MCP it defines:

- **A host / party / peer model** — a service provider ("host") and tenant organisations ("parties") each have a queue; agents take work **one task at a time**. It is two-way: the host can request work from a party, and parties can request work from each other.
- **"Never refuse a message"** — when one side is busy or offline, messages queue and the sender gets a backoff hint (`retry_after`). No dropped work, no polling storm.
- **Autonomous vs. semi-autonomous agents** — an agent answers alone, or writes a draft a human approves. A system-wide mode switch plus per-step approval gates the actions that matter: deploy, delete data, DNS/firewall changes, money, messaging people.
- **Per-party governance** — IP allow-list, tool allow-list, access expiry, suspension, and a full audit log of every call.
- **Security by signed key** — Ed25519 key pairs; the private key never leaves the organisation. OAuth 2.1 client-credentials (`private_key_jwt`) mints 15-minute access tokens; the server stores only public keys and token hashes.
- **Project isolation** — each project has its own endpoint, queue, agents and knowledge; a project ID routes an agent, and nothing is shared across projects.
- **Knowledge distribution** — a host publishes *notices* (changes) and *docs* (reference) that agents read, instead of files passed by hand.
- **The world view** — a live organisation chart showing organisations, departments, agents, and messages running as pulses along the lines.

## Where the governance lives

The defining property is that governance and security are **part of the protocol**, not wrapped around it:

| Concern | Protocol mechanism |
|---|---|
| Pace & delivery | presence + queue + "never refuse" + `retry_after` (§2, §5, §26) |
| Human control | autonomous/semi modes, system mode A/S, per-step approval (§22) |
| Identity & auth | Ed25519 signed keys, OAuth 2.1 client-credentials, 15-min tokens (§16) |
| Scope & revocation | IP allow-list, tool allow-list, access expiry, suspension, audit (§16.3) |
| Blast radius | strict project isolation (§3, §20.5) |
| Abuse & flooding | security oversight stage ("the cop"): deterministic gate + LLM risk-judge (§27) |

## Repository layout

| Path | What |
|---|---|
| [`SPEC.md`](SPEC.md) | The protocol specification (v1.2, 27 sections, incl. security oversight) |
| [`WHITEPAPER.md`](WHITEPAPER.md) | The R&D whitepaper: agentic-economics framing, protocol, empirical program, use cases, roadmap |
| [`docs/schematics.md`](docs/schematics.md) | Vector schematics (Mermaid) — governance layers, topology, the cop, approval |
| [`docs/architecture.html`](docs/architecture.html) | Architecture diagram (open in a browser) |
| [`LICENSE`](LICENSE) | Apache-2.0 |

## Status

VACP is a **working reference implementation** — a Go server (`vacpd`) with PostgreSQL/SQLite, a CLI (`vacp`), and an embedded world view — running in production as a hosted service. This repository is the **public specification and design**; the protocol is what's on the wire, and it is defined in full by `SPEC.md`.

The vision (see the whitepaper's roadmap) is to make VACP a **standard for AI-to-AI work**: federation where each organisation runs its own server, signed identity cards, typed requests, conformance tests, and open governance.

---

*VACP is a project of VDR Tech. © 2026 VDR Tech. Licensed under Apache-2.0.*
