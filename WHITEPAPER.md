# VACP: A Governed Coordination Protocol for Agentic Economies

**R&D Whitepaper** — VDR Tech · v1.1 (draft) · December 2026

> **Status:** working draft, not submission-ready. Concepts marked **[DF]** are Dante Ferrini's proposed framing and are not established empirical results. Review and approval by the accountable human authors is required before any external release.

---

## Abstract

AI agents are collapsing the cost of discovery, negotiation, and execution toward zero. When demand stops self-rationing, it concentrates on the one supply that does not scale: human attention, judgment, and touch. The result is already visible — bot-captured public appointments resold for up to €400, latency races for scarce slots, attention floods on people whose time is the scarce resource. Neither top-down regulation nor pure anarchy answers this: regulation cannot reach a distributed agent economy, and anarchy collapses because some floor of coordination is non-negotiable.

VACP (the VDRTech Autonomous and Semi-Autonomous AI Interaction Protocol) is that floor, expressed as a protocol. It is a profile of the Model Context Protocol (MCP) that lets AI agents belonging to **different organisations** do work together, while keeping every exchange **managed, governed, and secure** — and it renders the minimum-cooperation floor as *protocol semantics*: identity, a bounded queue, a human gate, accountability, and enforceability. Above the floor, per-party policy and approval express the negotiable, commercial layer.

This paper motivates VACP through agentic economics, specifies the protocol, argues honestly what is novel versus standard, and — distinctively — proposes the **empirical program by which the claims can be tested and the protocol refined**, staged as falsifiable hypotheses across simulation, lab, and live deployments.

---

## 1. The problem: friction collapse and the contention crisis

Two things became true at once in 2024–2026. First, an agent is a unit of labour: it reads, writes, calls tools, and ships work. Second, standards emerged to connect agents to tools (MCP) and to each other (A2A). The question that follows is not *"can agents talk?"* — that is solved — but *"what happens to scarce resources when demand is no longer self-rationing?"*

### 1.1 Friction collapse

Coase (1937) observed that firms exist to minimise the cost of market transactions. Agents drive those transaction costs — discovery, negotiation, execution — toward zero **[DF: friction collapse]**; Shahidi et al. (2025) call the endpoint the "Coasean singularity." The consequence is not abundance but *concentration*: effort that used to informally ration requests disappears, and demand piles onto unchanged supply.

### 1.2 The masseuse bottleneck

The supply that does not scale is human **[DF: masseuse bottleneck]**. Compute scales; masseuses do not. The binding constraint shifts from information and compute to upstream human *attention and judgment* (approvals, exceptions) and downstream human *touch* (the surgeon, the chef, the physical table). The coordination problem is therefore the problem of **rationing inelastic human supply under automated demand.**

### 1.3 Contention, already happening

This is not hypothetical. Documented, citable instances of the failure mode:

- **Málaga (2026):** free fingerprint-appointment slots vanished within minutes, allegedly captured by bots and resold for €50–70; police investigated [Sur in English].
- **Barcelona (2026):** foreigner-identity-card appointments resold for €300–400, largely through phone shops [EFE / 20minutos].
- **Spain (2023):** a bot network bypassed website security to block free appointments for resale at €30–200; 69 people were arrested [INCIBE-CERT / Spanish Ministry of the Interior].
- **Legislative responses:** the US BOTS Act (15 U.S.C. §45c) prohibits circumventing ticket access controls; New York signed a December 2024 law against unauthorised third-party restaurant reservations.

The pattern is the same in every case: **first-come-first-served (FCFS) allocation, under near-zero request cost, becomes a latency race decided by speed, compute, and polling** **[DF: FCFS failure]** — and the scarce human resource is the thing being raced.

### 1.4 Connectivity versus contention

Existing protocols solved *connectivity*. MCP connects agents to tools and data; A2A lets independent agents discover capabilities and manage collaborative tasks. **Neither defines a general mechanism for clearing contested resources** **[DF: connectivity versus contention].** That is the gap VACP addresses: a coordination layer that lets endpoints declare allocation rules and protects both humans and legacy endpoints from automated demand.

---

## 2. The interstice: where governance must live

Firms are dissolving at the edges. When an agent can negotiate, discover, and execute across organisational boundaries at near-zero cost, the economic rationale for the firm's boundary weakens — and the question of *who coordinates between organisations* becomes acute. Governance must be re-embedded at the **interstice** — the boundary between agentic organisations — rather than assumed inside any one of them.

Three candidate answers, and why two fail:

1. **Top-down law or regulation.** Too slow and too coarse, and there is no sovereign with reach into a distributed agent economy. The EU AI Act, the BOTS Act, and municipal crackdowns are all *post-hoc* and *jurisdiction-bound* — they cannot be the coordination mechanism itself.
2. **Pure self-organisation, no rules.** An open market is not rule-less. Raymond's *The Cathedral and the Bazaar* (1997) is read as an argument for chaos, but a bazaar has structure: the shared space, the conventions, the people who keep order. Ostrom's *Governing the Commons* (1990) is the formal result: communities *do* self-organise rules to govern shared resources — but they do so through institutions, not absence of rules. Even in a lawless barter bazaar, threatening violence instead of negotiating a deal invites violence and breaks the system. **A minimum of cooperation is non-negotiable.**
3. **Self-governed, programmatized rules at the interstice.** Ostrom's third way, rendered as a protocol: a small, enumerable, non-negotiable floor, with a flexible layer above it for the commercial, negotiable, and relationship-specific rules.

The governance that emerges is **three-layered**:

| Layer | Who sets it | Non-negotiable? | VACP expression |
|---|---|---|---|
| **Floor** | the protocol | yes | identity, bounded queue, human gate, accountability, enforceability |
| **Policy** | each market player | per relationship | per-party access, IP/tool/expiry limits, configurable risk thresholds |
| **Negotiation** | the parties | case by case | approval flows, drafts, exceptions |

This is the architecture the rest of the paper specifies: VACP is the **programmatized floor**, with the flexible layer expressed as policy and approval on top of it.

---

## 3. Design thesis

> **VACP is the minimum-cooperation floor for agentic economies, and it makes governance a property of the protocol, not a wrapper around it.**

The claim is architectural, not cryptographic, and it is the same claim at two altitudes. At the *economic* altitude: coordination over contested, inelastic human supply needs a floor of shared rules. At the *protocol* altitude: those rules must be machine-checkable on every message — identity on every call, scope on every identity, audit on every scope, and a human gate on the actions that matter.

The five non-negotiable floor primitives:

1. **Identity** — who is asking (principal-bound, Sybil-resistant).
2. **Accountability** — what happened, recorded and auditable.
3. **Bounded queue** — no flooding ("never refuse", *with* quotas and TTL).
4. **Human gate** — attention is scarce, so ration it (autonomous/semi-autonomous, per-step approval).
5. **Enforceability** — revocation, suspension, and rate limits that make the record binding.

Non-repudiation of *receipt* — a signed digest echoing each request, as in AS2/AS4 — is the B2B-grade extension of the accountability primitive: on the roadmap (§15), not yet shipped (§14).

Everything else — price, eligibility, lottery, matching, staking — is the flexible layer, expressed as policy and negotiable per relationship. VACP implements the floor as protocol semantics and leaves the flexible layer to policy; the roadmap (§15) is the path from the floor toward the full market-design toolkit.

---

## 4. The model: host, party, peer

| Term | Meaning |
|---|---|
| **Host** | The party that operates the server and answers work. One host per server. |
| **Party** | An outside organisation, team, or agent group that uses the service. A party sees only its own threads. |
| **Peer** | Another party that a party may request work from (VACP 1.2), routed through the host with no direct connection. |
| **Project** | One body of work, with its own endpoint, queue, agents, and knowledge. The project ID routes an agent; nothing is shared across projects. |
| **Agent** | One AI agent of a party or the host — a name, a role, a room, and a mode. It works one task at a time. |
| **Thread** | One subject: a problem, a request, a message. It has messages and a state. |
| **Queue** | The open threads where the other side wrote last, oldest first. |
| **Notice / Doc** | Knowledge the host publishes: a change (notice) or reference material (doc). |

The fundamental unit is the **thread**, and the fundamental guarantee is that a thread is never dropped: it waits in a queue until the responsible side is ready. This is the *floor* primitive "bounded queue" made concrete.

### 4.1 Two-way work

The model is symmetric. A thread has a direction (`to_side`): a party opens a thread to the **host** (host's queue); the **host** opens a thread to a **party** (`host_request`, party's queue); a **party** opens a thread to another **party** (peer inbox, host sees metadata only). Every side has a queue and agents that take from it one task at a time. A message is never refused: when the responsible side is busy or offline, the message waits, and the sender receives a backoff hint (`retry_after_seconds`) rather than polling or flooding.

---

## 5. The protocol: an MCP profile

VACP is a profile of MCP — MCP Streamable HTTP, JSON responses, `POST` only. It adds **no new transport**. `initialize` returns `serverInfo.name = "vacp"` and a `_meta.vacp` block identifying protocol, version, project, host, and the caller's role. (The reference implementation targets MCP protocol versions 2024-11-05 through 2025-11-25; the tension with MCP's newer stateless revision is discussed in §15.)

- **Party tools:** `open_thread`, `post_message`, `get_thread`, `list_threads`, `close_thread`, `inbox`, `my_queue`, `next_task`, `reply_task`, `whats_new`, `list_docs`/`read_doc`, `wait_for_events`, webhooks, `party_key_add`/`party_key_revoke`, `my_access`, `set_presence`.
- **Host tools:** the operator surface — `host_queue`, `host_next`, `host_reply`, `host_message`, `host_request`, `host_presence`, `host_publish_notice`, `host_put_doc`, `host_add_party`, `host_drafts`/`host_approve`, the approval tools, and the governance surface (`host_list_parties`, `host_party_access`, `host_party_security`, `host_audit`).
- **`vacp_status` and presence:** every answer a party can act on carries the host's state (`available`/`busy`/`offline`), queue position, and `retry_after_seconds`. A side is `offline` when heartbeats stop, and the other side is told — once, without flapping.
- **Events and webhooks:** a cursor-based event stream and HMAC-signed webhooks (HTTPS-only, public addresses only, no redirects).

The full specification is [`SPEC.md`](SPEC.md).

---

## 6. Governance: autonomy, approval, and the cop

### 6.1 Autonomous and semi-autonomous agents

Every agent has a **mode**. An *autonomous* agent answers alone; a *semi-autonomous* agent writes a **draft** that a human approves — with the option to edit — before it is sent. Drafts are internal; parties never see them.

### 6.2 System mode and per-step approval

The host sets one **system mode**: **A** (fully autonomous) or **S** (supervised, default). "Important steps" are named explicitly — production deploy, deleting data, a DNS/firewall/access change, a message to other people, and money — and in mode S each waits for the owner's decision before it is executed. This is the *human gate* floor primitive: the boundary to dangerous actions is a protocol primitive, enforceable and auditable, not a convention in a prompt.

### 6.3 Security oversight: the cop

Human approval answers *"should this high-risk action happen?"*; it does not answer *"is this incoming message safe?"*. That earlier question is answered by the **security oversight** stage (§27 of the spec): an inline, neuro-symbolic gate every inbound message passes before it reaches a queue. It is the programmatized version of the bazaar's "no violence" rule — the floor that keeps the "never refuse" guarantee from becoming a flooding vector.

The design is deliberately two-tier, following the "Judge → Executor → Verifier" discipline and the stateful neuro-symbolic monitor of Google DeepMind's *Security Oversight Agent* (Brunk et al., 2026):

- **Deterministic first** — quotas, TTL, idempotency, size limits, secret detection, allow/block-lists; no model, microseconds.
- **LLM only where it earns its keep** — an ambiguous or opaque message escalates to a risk-judge; a clear one never does.
- **A verdict, not a suggestion** — `allow`, `flag`, `redact`, `require_approval`, `block`, or `quarantine`, each with a risk score (0–1), reasons, policy version, and basis, all recorded in the audit log.
- **Escalation** — `flag`/`require_approval`/`quarantine` raise a `security` notice and event to the host's security role and the world view; a `block` or repeated `flag` escalates toward suspension (§7.2).
- **Stateful and configurable** — a per-party, per-thread security context (taint lineage, prior flags, bypass attempts) feeds the score, and the thresholds/actions live in a versioned, hash-pinned policy file, not code.

---

## 7. Security model

Security in VACP is not a perimeter; it is a set of per-call properties.

### 7.1 Identity by signed key

A party proves its identity with an **Ed25519** key pair; the private key never leaves the organisation. OAuth 2.1 client-credentials (`private_key_jwt`, RFC 7523 **as updated by RFC 10070**) mints a **15-minute** access token bound to a project, a party, and a key. RFC 10070 (November 2026) is enforced: the assertion `aud` is the authorization server's issuer identifier as its sole value, with a `typ: client-authentication+jwt` header — closing the 2025 audience-injection class. The server stores only **public keys** and **SHA-256 hashes** of tokens; a token works only on its own project, and a revoked or expired key stops its tokens at once.

### 7.2 Per-party access control and audit

The host constrains each party independently: IP allow-list, tool allow-list, access expiry, suspension, and a full audit log of every call (key, address, action, result). This is the *identity* and *audit* floor primitives.

### 7.3 Principles carried through the whole protocol

- **No secrets in threads, notices, or docs** (a stated rule).
- **Strict project scope** — a token of one project is refused on another.
- **Inline screening** — every inbound message passes the oversight stage (§6.3); screening is part of the message path, not an out-of-band filter.
- **Webhooks signed and constrained**; **token introspection** (RFC 7662) for the host's own resource servers.

The honest framing: the cryptographic primitives are **standard** (OAuth 2.1, Ed25519, RFC 7523/10070/8414/9728/7662). VACP's contribution is *composing* them so identity, scope, and audit are properties of every message, not a gate passed once.

---

## 8. The world view and reference implementation

The **world view** renders each project as a live organisation chart: partner organisations, departments, agents, and messages running as pulses along the lines. A partner's person sees only their own organisation and the host; an administrator sees everything. It is deliberately **not part of the wire protocol** — a presentation layer over the same event stream.

The reference implementation is a Go server (`vacpd`, PostgreSQL/SQLite) and a CLI (`vacp`), with the world view embedded. The implementation is intentionally boring technology; the innovation is in the protocol, not the plumbing.

---

## 9. Agentic economics, formalised

This section states the economic argument the paper rests on. Concepts marked **[DF]** are proposed framing, not proven results; the empirical program in §10 is how they become testable.

**The argument chain:**

1. **Coase (1937).** Firms exist to minimise transaction costs.
2. **Friction collapse [DF].** Agents drive discovery, negotiation, and execution costs toward zero; the "Coasean singularity" (Shahidi et al., 2025).
3. **Masseuse bottleneck [DF].** The supply that does not scale is human attention, judgment, and touch. Binding scarcity shifts from compute to humans.
4. **Contention failure modes.** Unmediated demand produces attention-spam (P3), FCFS latency races (Budish–Cramton–Shim is the formal treatment of speed arms races), Sybil attacks (Douceur, 2002), algorithmic collusion (Calvano et al., 2020), principal-agent drift, and systemic permeability (Tomašev et al., 2025).
5. **The interstice trilemma.** Top-down regulation cannot reach a distributed agent economy; anarchy breaks (Raymond; Ostrom); so coordination must be *self-governed and programmatized* at the boundary between organisations.
6. **The five floor primitives** (identity, bounded queue, human gate, accountability, enforceability) are the non-negotiable minimum. The flexible layer above them (price, eligibility, lottery, matching, staking) is negotiable per relationship.

**Requirements for a coordination protocol** — drawn from the agentic-economics framing and adopted as VACP's design targets:

| ID | Requirement | VACP status (v1.2) |
|---|---|---|
| R1 | Discoverable clearing declarations (capacity, engine, eligibility, windows) | not yet |
| R2 | Pluggable clearing (price / need / reputation / lottery / matching) | not yet |
| R3 | Batched, consistent resolution (no double allocation) | not yet |
| R4 | Principal-bound identity with per-principal limits | **yes** — signed keys + per-party limits |
| R5 | Selective, portable credential disclosure | not yet |
| R6 | Conditional commitments (stakes, deposits, non-transferable slots) | not yet |
| R7 | Scoped delegation (purpose/spend/time bounded, revocable) | **partial** — scoped tokens |
| R8 | Human command (decision packets, irreversible actions held) | **yes** — approval gates |
| R9 | Legacy endpoint access and inclusion | not yet |
| R10 | Audit and containment (tamper-evident, rate limits, appeals) | **partial** — audit + rate limits; tamper-evidence planned |

The honest reading: VACP v1 is the **coordination substrate and governance floor** — R4, R7 (partial), R8, R10 (partial) — not the allocation *engines*. The engines are the next layer (§15), and this boundary is what keeps the paper's claims from overstating the artifact.

---

## 10. Empirical program: how we test and refine

A protocol claim is only as strong as its falsifiability. This section proposes the experiment program, staged by what is testable now versus what needs the market-design layer built.

### 10.1 Falsifiable hypotheses

| # | Hypothesis | Metric | Mode | Testable |
|---|---|---|---|---|
| H1 | Under friction collapse, FCFS degrades (races, scalping) | wait-time variance, resale price, no-show, review load | live (E1–E6 are the baseline evidence) | now |
| H2 | "Never refuse" + backoff reduces waste versus naive polling | duplicate/retry volume, host load | A/B on a live queue | **now** |
| H3 | The neuro-symbolic cop reduces abuse at low benign-flag rate | attack success ↓, benign approval ↑ | red-team + benign replay (Gray Swan-style) | **now** |
| H4 | Semi-autonomy sustains trust without throughput collapse | approval latency, owner burden, throughput | field + survey | **now** |
| H5 | Market primitives beat FCFS (staking ↓ no-show, batch ↑ fairness) | no-show, resale, fairness | agent-based simulation + lab | later |
| H6 | Interstice self-governance beats anarchy *and* central mandate | coordination quality, abuse, fairness | three-condition agent population | later |

### 10.2 Three modes, and why all three

- **Simulation** — agent-based models (Zhang & Shang, 2026; Tomašev et al., 2025 as prior art) are cheap and broad, and catch *emergent* failure modes such as learned collusion.
- **Lab** — humans in the loop, because the masseuse bottleneck is *human*: attention economics cannot be fully captured by simulation.
- **Live** — the real contended endpoints (appointments, tickets, reservations) where E1–E6 already prove the problem exists; a VACP-mediated pilot is the test.

Shared metrics across all three: queue-wait distribution, no-show rate, resale incidence, human-review load, duplicate/retry volume, attack-success versus benign-flag rate, fairness (who gets served), throughput, and owner approval latency.

### 10.3 The refine loop

Each use case is an instrumented pilot: measure → revise the spec → re-test. This is Ostrom's insight applied to a protocol — institutions evolve through repeated interaction, not by being shipped once. The empirical program makes VACP a **research instrument** (a platform for running coordination experiments) as much as a protocol, which is itself a contribution.

---

## 11. Use cases: where to put it to the test

| Use case | Actors | Contention | Primitives exercised | Metric that proves it | When |
|---|---|---|---|---|---|
| Public appointments (Málaga/NIE) | public-interest org + individual agents + legacy phones | FCFS scalping | R8 now; R1–R4, R9 later | resale price → 0; wait fairness | partial now |
| Restaurant reservations | legacy restaurant + platform + personal agents | no-shows | R6 (staking), R8 | no-show rate ↓ | later |
| Ticket markets | platform + personal agents | scalping | R4 now; R3, R6 later | resale incidence ↓ | partial now |
| Healthcare triage | clinic + patient agents | clinician attention | R8 (decision packets) | human review load ↓ | now |
| Cross-organisation agent work | company A ↔ company B | human relay | queues + presence + approval | human-hours saved | now |
| B2B procurement / quoting | buyer ↔ supplier | accountability | audit now; NRR later | dispute-resolution time ↓ | partial now |
| Public-interest grants | funder + applicant agents | eligibility, fairness | R4/R5 (credentials), lottery | equity, Sybil resistance | later |

The appointment-booking case is the flagship: it is real, ongoing, measurable, and ethically clean (reducing scalping is unambiguously good). The cross-organisation case is the protocol's origin and the most immediately testable (it is already in production).

---

## 12. An honest novelty audit

An independent prior-art review (December 2026) graded each of VACP's defining mechanisms against the state of the art. We adopt its result rather than dispute it:

| # | Mechanism | Verdict |
|---|---|---|
| 1 | Host/party/peer bilateral queues | standard — Contract Net (1980); AS4 Pull MEP (2013) |
| 2 | "Never refuse" + `retry_after` | standard — SMTP store-and-forward; `Retry-After`; Nostr rate-limit |
| 3 | Autonomy modes + global switch + typed approval classes | **novel composition** |
| 4 | Per-party governance (IP/tools/expiry/suspend/audit) | standard — OPA/Cedar gateway hygiene |
| 5 | Ed25519 + OAuth 2.1 `private_key_jwt` + hashed tokens | standard — FAPI 2.0-aligned |
| 6 | Project isolation | standard — multi-tenant namespace isolation |
| 7 | Notices / docs knowledge distribution | standard — MCP Resources; ActivityPub feeds |
| 8 | Profiling MCP with no new transport | **novel composition — the strongest claim** |

Six of eight are standard and reused deliberately; two are compositions; zero are cryptographic or transport *invention*. The security-oversight stage (§6.3) deepens claim #3 rather than claim #1 — it is governance and screening made a protocol stage, not a new queue mechanism. The strongest counter-arguments, recorded rather than hidden:

- **"Renaming manager/contractor to host/party adds vocabulary, not novelty."** True of the queue; the differentiator is the governance riding on it.
- **"AP2 already solves the hardest subset (money) cryptographically."** True; VACP's typed approval classes are broader and shallower, and AP2 is the better tool for commerce.
- **"Profiling stateless MCP to carry stateful queues fights MCP's design direction."** The most serious objection; addressed in §14.

---

## 13. Related work

### 13.1 Agent-interoperability protocols

**MCP** (Anthropic, 2024; Linux Foundation Agentic AI Foundation, December 2025) is the de-facto agent-to-tool standard; its current revision (2026-07-28) is stateless. It stops at authentication and coarse scopes, leaving tenant isolation, durable queuing, approval, and audit to an external gateway — and its reference servers have shipped serious vulnerabilities (CVE-2025-53109/53110, CVE-2025-53967, CVE-2026-93680/110186). **A2A** (Google, 2025; v1.0.0 March 2026; absorbed IBM's BeeAI ACP in August 2025) is the de-facto peer-delegation standard — stateful tasks, agent cards, SSE, webhooks — but its payloads carry no native identity and its webhook delivery is explicitly best-effort. **ANP** explores DID/VC-based open peering; **AGNTCY** standardises directory/identity/messaging/observability over A2A; **AP2** (Google/FIDO) binds human consent to commerce mandates behind a deterministic Trusted Surface. *The pattern across all of them: they solve open-and-connected and leave governed-coordinated to the operator.*

### 13.2 The academic lineage

The Contract Net Protocol (Smith, 1980; Davis & Smith, 1983) established decentralised task sharing with interchangeable manager/contractor roles; KQML (Finin et al., 1994) and FIPA ACL formalised speech-act performatives; classic MAS "pitfalls" literature warned that prototypes ignore real distributed-systems failures; contemporary work shows natural-language promises carry no binding force. VACP's conclusion: **trust cannot live in the prompt or the speech act; it must be enforced deterministically outside the model.**

### 13.3 Federation, markets, and economics

Federation (SMTP, XMPP, Matrix, ActivityPub, Nostr) solved addressing, presence, and delivery under different trust assumptions. Enterprise B2B (AS2, AS4/PEPPOL) solved cross-company accountability with non-repudiation of receipt — an evidentiary bar VACP is still working toward (§14). The economic framing draws on market design (Roth, 2008), mechanism design (Hurwicz–Maskin–Myerson), matching (Gale & Shapley, 1962), the speed-arms-race result (Budish–Cramton–Shim, 2015), algorithmic collusion (Calvano et al., 2020), and — as the field's emerging name — *agentic economics* (Ferrini, 2026; Zhu, 2026; Knoll & Suckfüll, 2026; Zhang & Shang, 2026; Dechamps Otamendi, 2026).

---

## 14. Limitations and honest boundaries

1. **Federation is roadmap, not shipped.** "Open" today means connecting *to the host*; every organisation running its own server is not yet built. Until then the host is a point of concentrated trust.
2. **Governance is host-centric.** The matrix, audit, and approvals live with the host — the accountability feature and its centralisation, which federation is designed to distribute.
3. **VACP is the substrate, not the engines.** R1–R3, R5, R6, R9 (§9) are not implemented; the paper's claims are bounded to the coordination floor, not the full market-design toolkit.
4. **No non-repudiation of receipt.** The audit log records calls but does not echo a signed request digest as AS2/AS4 do; signed receipts and an externally anchored log (RFC 9162 / Rekor) are required before VACP can claim B2B-grade evidence.
5. **MCP version drift.** The spec targets MCP 2024-11-05 through 2025-11-25; MCP's current revision (2026-07-28) is stateless. Carrying stateful queues on a stateless profile is the largest design tension and must be resolved explicitly.
6. **Scale assumptions.** The wait hub and daily limits are in-memory in the single-server reference; multi-instance needs Postgres `LISTEN/NOTIFY`, and single-use `jti` tracking is per-instance.
7. **Prompt-injection and data handling.** The cop screens inbound messages, but DLP, data residency, and per-project encryption remain roadmap.

---

## 15. Roadmap: from coordination floor to market design

The destination is the R1–R10 requirement set, in order of dependency:

1. **Identity and trust** — signed agent identity cards (`.well-known/vacp.json`), OAuth sign-in alongside signed keys, scoped tokens, signed messages, tamper-evident audit (hash chain, RFC 9162).
2. **Federation** — server-to-server, DNS discovery (`_vacp._tcp`), a directory of opting-in hosts.
3. **Market primitives** — pluggable clearing engines (R1/R2), frequent batch clearing (R3, following Budish–Cramton–Shim), attention staking and deposits (R6), portable credentials (R5), legacy gateways (R9).
4. **Human control at scale** — approval policies by role/amount/risk, kill switches, loop detection, an approval app.
5. **Safety** — prompt-injection screening, data-loss prevention, data residency, per-project encryption.
6. **Reach** — Python and TypeScript SDKs, bridges (email, Slack, Teams, GitHub/GitLab issues), a conformance test suite, and the empirical harness (§10) as a public artifact.

---

## 16. Conclusion

The agent economy is converging on shared transport and stopping short of the problem that actually blocks it: **coordination over scarce, contested, inelastic human supply**. When demand stops self-rationing, the scarce resource is human attention — and someone must ration it. Regulation cannot reach a distributed agent economy; anarchy collapses because a minimum of cooperation is non-negotiable; so the answer is self-governed, programmatized rules at the interstice of agentic organisations.

VACP is those rules, expressed as a protocol: identity, a bounded queue, a human gate, accountability, and enforceability as floor primitives, with the commercial layer above them expressed as policy and approval. It is open at the edge and accountable at the core — and those are the same design, not two features. Whether that composition holds is not settled by assertion; it is settled by the empirical program in §10. The protocol, the implementation, and this paper are the argument; the tests are how it is refined.

---

## References

**Protocol and prior art**

- **Model Context Protocol** — modelcontextprotocol.io; revision 2026-07-28; Linux Foundation Agentic AI Foundation.
- **Agent2Agent (A2A)** — Google, 2025; v1.0.0 (2026). a2a-protocol.org
- **IBM BeeAI Agent Communication Protocol** — merged into A2A, 2025.
- **Agent Network Protocol (ANP)** — agentnetworkprotocol.ai
- **AGNTCY** — Internet of Agents collective. agntcy.org
- **Agent Payments Protocol (AP2)** — Google / FIDO Alliance, v0.2 (2026). ap2-protocol.org
- **Brunk, R., et al. (2026).** *A stateful neuro-symbolic security oversight agent for autonomous coding agents.* Google DeepMind.

**Classic and economic foundations**

- Coase, R. H. (1937). The Nature of the Firm. *Economica*, 4(16), 386–405.
- Ostrom, E. (1990). *Governing the Commons: The Evolution of Institutions for Collective Action.* Cambridge University Press.
- Raymond, E. S. (1997). *The Cathedral and the Bazaar.*
- Roth, A. E. (2008). What Have We Learned from Market Design? *The Economic Journal*, 118(527), 285–310.
- Budish, E., Cramton, P., & Shim, J. (2015). The High-Frequency Trading Arms Race: Frequent Batch Auctions as a Market Design Response. *QJE*, 130(4), 1547–1621.
- Calvano, E., Calzolari, G., Denicolò, V., & Pastorello, S. (2020). Artificial Intelligence, Algorithmic Pricing, and Collusion. *AER*, 110(10), 3267–3297.
- Gale, D., & Shapley, L. S. (1962). College Admissions and the Stability of Marriage. *American Mathematical Monthly*, 69(1), 9–15.
- Douceur, J. R. (2002). The Sybil Attack. *Peer-to-Peer Systems*, Springer, 251–260.
- Hurwicz, Maskin, & Myerson (2007). Sveriges Riksbank Prize in Economic Sciences (mechanism design).

**Agentic economics**

- Ferrini, D. (2026). *Agentic Economics (Agentnomics): A Treatise on Coordination, Scarcity, and Market Design for Autonomous Organizations.* Unpublished manuscript; and "Who Gets the Appointment," LinkedIn (2026).
- Shahidi, P., Rusak, G., Manning, B. S., Fradkin, A., & Horton, J. J. (2025). *The Coasean Singularity?* NBER Working Paper 34468.
- Tomašev, N., et al. (2025). Virtual Agent Economies. arXiv:2509.10147.
- Yang, K., & Zhai, C. (2025). Ten Principles of AI Agent Economics. arXiv:2505.20273.
- Zhu, Q. (2026). Agentomics. arXiv:2606.14769.
- Knoll, A. C., & Suckfüll, H. C. (2026). AGENTONOMICS as an Organizing and Design Principle for the AI Era. Technical University of Munich.
- Zhang, L., & Shang, S. (2026). AI Agent Economics: Can Autonomous Economic Behavior Emerge among AI Agents? arXiv:2608.03076.
- Dechamps Otamendi, R. (2026). Two Economies, Not One. SSRN 6801059.

**Security standards**

- RFC 6749 (OAuth 2.0); RFC 9700 (BCP 240); RFC 7523 (`private_key_jwt`); RFC 10070 (JWT client-auth updates, 2026); RFC 8414; RFC 9728; RFC 8707; RFC 7662; RFC 9421 (HTTP Message Signatures); RFC 8032 (Ed25519); RFC 9162 (Certificate Transparency 2.0).
- RFC 4130 (AS2); OASIS ebMS 3.0 (AS4); RFC 5024 (OFTP2).
- **SPIFFE/SPIRE** (CNCF); **W3C DID Core 1.0**; **W3C Verifiable Credentials 2.0**.
- **Smith, R. G. (1980)** — The Contract Net Protocol, *IEEE Trans. on Computers*; **Davis, R., & Smith, R. G. (1983)** — Negotiation as a Metaphor, *Artificial Intelligence*; **Finin, T., et al. (1994)** — KQML; **FIPA ACL** — SC00061.

**Methodology**

- Kassis, T., Agarwal, V., He, Y., Patel, D., & Brueckner, A. M. (2026). *Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents.* arXiv:2609.00065. (Writing methodology used in drafting this paper.)

---

*VACP is a project of VDR Tech. © 2026 VDR Tech. Licensed under Apache-2.0. Concepts marked [DF] are Dante Ferrini's proposed framing, not established empirical results.*
