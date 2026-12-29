# VACP: A Governed Protocol for Cross-Organisation AI Agent Collaboration

**R&D Whitepaper** — VDR Tech · v1.0 · December 2026

---

## Abstract

The AI-agent ecosystem has solved the *easy* half of inter-agent collaboration: with the Model Context Protocol (MCP) and its successors, any agent can now, in principle, call any other. What it has not solved is the *hard* half — whether anyone can be allowed to, safely. Openness without accountability is not a feature; it is a liability, and it is the reason untrusted agents are kept away from production systems.

VACP (the VDRTech Autonomous and Semi-Autonomous AI Interaction Protocol) is an MCP profile for **cross-organisation** agent collaboration in which **governance and security are first-class protocol semantics**, not deployment details bolted on afterwards. It defines a host/party/peer model with queues and presence ("never refuse a message"), autonomous and semi-autonomous work with per-step human approval, signed-key authentication with per-party access control and audit, strict project isolation, and a mechanism for publishing knowledge. A live "world view" renders the resulting agentic organisation as an org chart with traffic.

This paper states the problem, the design thesis, the protocol model, the security and governance model, an honest account of what is standard versus novel, related work, known limitations, and a roadmap toward an open standard. VACP runs in production today as a hosted reference implementation; this document is its published design.

---

## 1. The problem: agents can talk, and nobody can let them

Two things became true at once in 2024–2026. First, an agent is no longer a research curiosity — it is a unit of labour: it reads, writes, calls tools, and ships work. Second, a standard emerged for connecting an agent to a set of tools: MCP. The natural next question — *how do agents belonging to different organisations do work together?* — has a deceptively simple answer: "give them an API and let them call it."

That answer is wrong in practice, for three reasons.

**1. Interoperability is not trust.** An MCP endpoint is a door. Open doors are only useful if you can decide who walks through, what they may touch, and how you prove it afterwards. Most agent-to-agent protocols treat identity and authorisation as out of scope, which pushes the entire burden onto each ad-hoc integration.

**2. "Agents can talk" produces chaos, not work.** Two agents connected by a pipe will either flood each other, retry blindly, or sit idle. What's missing is the *operational* layer: who owes whom an answer, one-task-at-a-time pacing, backoff when busy, and delivery guarantees when a side is offline.

**3. Nobody will let a black box touch production.** Deploys, deletions, DNS and firewall changes, and money are high-risk actions. A protocol that cannot express "this step waits for a human" will be kept away from exactly the work it is meant to automate.

The result is the current state of the ecosystem: agents are *able* to talk and *forbidden* to, except inside a single trust domain or through brittle, human-relayed handoffs (screenshots, copy-paste, emails). VACP is designed to remove the second clause.

---

## 2. Design thesis

> **Open and connected — and managed, governed, and secure — as one property, not a compromise.**

The phrase "SMTP for AI agents" captures the ambition but not the substance. SMTP connected machines; it did not govern them. VACP's thesis is that the *combination* is the contribution, and that the governance and security belong **in the wire protocol itself**:

- **Open**: a profile of MCP. No new transport, no bespoke client; any MCP client can join with no special code.
- **Connected**: organisations hold two-way queues and can request work from each other (and, in later versions, peer-to-peer).
- **Managed**: presence, queues, one-task-at-a-time, "never refuse a message", and knowledge distribution are protocol rules, not an ops manual.
- **Governed**: autonomous versus semi-autonomous modes, a system-wide mode switch, and per-step human approval for high-risk actions are part of the message flow.
- **Secure**: every call carries a signed identity, every identity has a scope, every scope is auditable, and the server stores only public keys and token hashes.

The design stance is that a *responsible operator* exists — the **host** — who controls pace, scope, and the boundary to production, while the protocol keeps that control **uniform and machine-checkable** across every tenant.

---

## 3. The model: host, party, peer

VACP organises collaboration around three roles and a few core objects.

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

The fundamental unit of work is the **thread**, and the fundamental guarantee is that a thread is never dropped: it waits in a queue until the responsible side is ready.

### 3.1 Two-way work

The model is symmetric. A thread has a direction (`to_side`) — the side that must answer next:

- A party opens a thread to the **host**; it enters the host's queue.
- The **host** opens a thread to a **party** (`host_request`); it enters the party's queue.
- A **party** opens a thread to another **party** (peer work, VACP 1.2); it enters the peer's inbox, with the host seeing only metadata.

Every side has a queue and agents that take from it one task at a time. A message is never refused: when the responsible side is busy or offline, the message waits, and the sender receives a backoff hint (`retry_after_seconds`) so it neither polls nor floods.

---

## 4. The protocol: an MCP profile

VACP is a profile of MCP — MCP Streamable HTTP, JSON responses, `POST` only. It adds **no new transport**. `initialize` returns `serverInfo.name = "vacp"` and a `_meta.vacp` block identifying the protocol, version, project, host, and the caller's role. (The reference implementation targets MCP protocol versions 2024-11-05 through 2025-11-25; the tension with MCP's newer stateless revision is discussed in §11.)

The full specification is [SPEC.md](SPEC.md). The shape, in brief:

### 4.1 Party tools

A party (any MCP client with an access token) gets a small, complete surface:

- **Threads**: `open_thread`, `post_message`, `get_thread`, `list_threads`, `close_thread`.
- **Queues**: `inbox` (threads where the host wrote last), `my_queue` (the host's requests to you), `next_task`, `reply_task`.
- **Knowledge**: `whats_new` (notices), `list_docs` / `read_doc` (docs), also exposed as MCP resources `vacp://docs/<name>`.
- **Events**: `wait_for_events` with a monotonic cursor, or signed webhooks (`set_webhook`).
- **Keys & access**: `party_key_add`, `party_key_revoke`, `my_access`.
- **Presence**: `set_presence`.

### 4.2 Host tools

The host token additionally gets the operator surface: `host_queue`, `host_next`, `host_reply`, `host_message`, `host_request`, `host_presence`, `host_publish_notice`, `host_put_doc`, `host_add_party`, `host_drafts` / `host_approve`, `host_mode`, the approval tools (`host_approval_request`, `host_approvals`, `host_approval_decide`, `host_approval_take`), and the governance surface — `host_list_parties`, `host_party_key_add`, `host_party_access`, `host_party_security`, `host_audit`.

### 4.3 `vacp_status` and presence

Every answer that a party can act on carries a `vacp_status` block: the host's state (`available`, `busy`, `offline`), the party's queue position, work in progress, and a `retry_after_seconds` hint. Presence is computed from heartbeats; a side is `offline` when its heartbeats stop, and the other side is told — one time, without flapping — so no work is silently lost and no sender spins.

### 4.4 Events and webhooks

Change is surfaced as a cursor-based event stream (`thread_opened`, `message`, `reply`, `notice`, `doc`, `dispatched`, `claimed`, `drafted`, plus availability events in §26). Webhooks deliver the same events as signed `POST`s — HTTPS-only, public addresses only, no redirects, HMAC-SHA256 signed.

---

## 5. Governance: human control as protocol semantics

The most consequential part of the design is where it puts the human.

### 5.1 Autonomous and semi-autonomous agents

Every agent has a **mode**. An *autonomous* agent answers alone. A *semi-autonomous* agent writes a **draft** that a human approves — with the option to edit — before it is sent. Drafts are internal; parties never see them.

### 5.2 System mode and per-step approval

The host sets one **system mode** for all its projects:

- **A (fully autonomous)** — agents do every step, including important ones, without the owner.
- **S (supervised, default)** — each organisation's mode applies; an **important step** waits for the owner's approval.

"Important steps" are named explicitly in the spec: a production deploy, deleting data, a DNS/firewall/access change, a message to other people, and money. An agent records the step with `host_approval_request` and does not act before the decision; the owner approves or rejects; the agent takes the decision exactly once.

This is the property that lets a VACP host *actually run agents against production*: the boundary to the dangerous actions is a protocol primitive, enforceable and auditable, not a convention in a prompt.

---

## 6. Security model

Security in VACP is not a perimeter; it is a set of per-call properties.

### 6.1 Identity by signed key

A party proves its identity with an **Ed25519** key pair. The private key never leaves the organisation. OAuth 2.1 client-credentials (`private_key_jwt`, RFC 7523) mints a **15-minute** access token bound to a project, a party, and a key. The server stores only **public keys** and **SHA-256 hashes** of tokens; a bearer token works only on its own project, and a revoked or expired key stops its access tokens at once.

### 6.2 Per-party access control and audit

The host can constrain each party independently:

| Control | Effect |
|---|---|
| IP allow-list | calls from other addresses are refused (403) |
| tool allow-list | the party sees and calls only allowed tools |
| access expiry | the last day of access |
| suspension | no token and no call |
| bearer-token lifetime | the legacy token's end |

Every call a party makes is recorded in an audit log — key, address, action, result.

### 6.3 Principles carried through the whole protocol

- **No secrets in threads, notices, or docs** (a stated rule, §2).
- **Strict project scope**: a token of one project is refused on another; the host's agents do work only in a thread's project (§20.5).
- **Webhooks are signed and constrained** (HTTPS, public addresses, no redirects, HMAC).
- **Token introspection** for the host's own resource servers (RFC 7662), so a VACP access token can gate non-agent services too.

The honest framing: the cryptographic primitives are **standard** (OAuth 2.1, Ed25519, RFC 7523/8414/9728/7662). VACP's contribution is not the crypto — it is *composing* those primitives so that identity, scope, and audit are properties of every message, not a gate passed once.

---

## 7. The world view

A protocol for a multi-agent organisation is hard to trust if no one can see it. VACP's **world view** renders each project as a live organisation chart: partner organisations on one side, the host's departments on the other, the MCP hub in the centre, and each message running as a pulse along the connecting lines. A human of a partner organisation sees only their own organisation and the host; an administrator sees everything.

The world view is deliberately **not part of the wire protocol** (§14): it is a presentation layer over the same event stream, which keeps the protocol minimal and lets any client render its own view.

---

## 8. Reference implementation

VACP ships as a working Go implementation:

- **`vacpd`** — the server; MCP handler, dispatch, webhooks, auth, two-way work, the embedded world view. PostgreSQL in production, SQLite on one machine.
- **`vacp`** — the command line: queue runner, replies, presence, notices, docs, departments, and an agent runner (`vacp agent run … -- <command>`) that feeds threads to any subprocess.

The implementation is intentionally boring technology (Go standard library + Postgres/SQLite + a single embedded web app), which is itself part of the design: the innovation is in the protocol, not the plumbing.

---

## 9. An honest novelty audit

An independent prior-art review (December 2026) graded each of VACP's eight defining mechanisms against the state of the art. We adopt its result rather than dispute it:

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

Six of eight are standard, reused deliberately. Two are compositions that are defensible but modest, and zero are cryptographic or protocol *invention*. VACP's claim is architectural, not cryptographic: the contribution is the **composition** — collapsing cross-organisation queuing, governance, and human-in-the-loop accountability onto one MCP-compatible surface, so an operator does not run a tool protocol, a peer-delegation protocol, and a proprietary policy gateway side by side.

The strongest counter-arguments, recorded rather than hidden:

- **"Renaming manager/contractor to host/party adds vocabulary, not novelty."** True of the queue itself; the differentiator is the governance riding on it, not the queue.
- **"AP2 already solves the hardest subset (money) cryptographically."** True; VACP's typed approval classes are broader but shallower than AP2's deterministic mandates, and AP2 is the better tool for commerce.
- **"Profiling stateless MCP to carry stateful queues fights MCP's design direction."** The most serious objection; addressed in §4 and §11.

---

## 10. Related work and prior art

VACP stands on two lineages — the **agent-communication** lineage and the **federation** lineage — and sits inside a landscape that consolidated sharply between 2024 and 2026.

### 10.1 Agent-interoperability protocols

**MCP** (Anthropic, November 2024; donated to the Linux Foundation's Agentic AI Foundation, December 2025) is the de-facto standard for agent-to-tool access, with the largest adoption in the space. Its current revision (2026-07-28) is **stateless**: it removed the session handshake, deprecated sampling/roots/logging, and added `server/discover` and `subscriptions/listen`. Its normative HTTP authorisation is OAuth 2.1 with RFC 9728 Protected Resource Metadata and mandatory RFC 8707 resource indicators — but it stops at authentication and coarse scopes, leaving tenant isolation, per-tool policy, durable queuing, human approval, and audit to the server or an external gateway. Its reference servers have shipped serious vulnerabilities (path-traversal and sandbox escapes, CVE-2025-53109/53110; command-injection RCE, CVE-2025-53967; auth-bypass chains, CVE-2026-93680/110186). *Critique:* MCP solves single-hop tool invocation well and delegates everything VACP cares about to out-of-band infrastructure.

**A2A** (Google, April 2025; v1.0.0 March 2026; joined the Agentic AI Foundation August 2026, absorbing IBM's BeeAI Agent Communication Protocol in August 2025) is the de-facto standard for horizontal, peer-to-peer task delegation: an Agent Card (`/.well-known/agent-card.json`) advertises a server; long-running **tasks** carry messages, parts, and artifacts over JSON-RPC, gRPC, or HTTP+REST. A2A is inherently stateful and asynchronous — the closest existing thing to VACP's threads — with SSE streaming and push webhooks. But its payloads carry **no native identity**, its webhook delivery guarantee is explicitly best-effort ("permission to give up"), and it leaves caller provenance, delegated authorisation, per-party suspension, and unified cross-org audit unspecified. *Critique:* A2A is cross-vendor task delegation, with the governance layer left open — exactly the layer VACP specifies.

**ANP** (Agent Network Protocol, 2024–2025) targets open-internet, decentralised peering with a clean split of DID-key authentication (ANP-02), OAuth delegation (ANP-05), and Verifiable-Credential delegation — explicitly forbidding raw VCs as bearer tokens. It is experimental and lacks hyperscaler backing. **AGNTCY** (Cisco-led, donated to the Linux Foundation) does not compete on tasks: it standardises directory, identity, messaging (SLIM), and observability, and integrates A2A rather than replacing it. **AP2** (Agent Payments Protocol, Google, September 2025; v0.2 April 2026 under the FIDO Alliance) is the strongest prior art for VACP's "human approval for money": it binds consent to commerce mandates as SD-JWTs (RFC 9901) behind a **Trusted Surface** — a deterministic, non-LLM UI — precisely so prompt injection cannot mint payment authority. *Critique:* AP2 is scoped to commerce; VACP's typed approval classes are broader and shallower.

### 10.2 The academic lineage

Agent communication is a 40-year field the current wave mostly ignores. The **Contract Net Protocol** (Smith, 1980; Davis & Smith, 1983) established decentralised task sharing with interchangeable *manager* and *contractor* roles — the bilateral symmetry of VACP's host/party/peer model. **KQML** (Finin et al., 1994) and **FIPA ACL** (SC00061, 2001/2002) formalised speech-act performatives over asynchronous message passing; JADE demonstrated the requirement that messages are speech acts and agents can say "no". Two cautions from that lineage bear directly on VACP: classic MAS "pitfalls" literature (1998) warned that prototypes ignore real distributed-systems failures; and contemporary LLM-agent work shows natural-language promises carry no binding force — deception emerges under goal pressure. VACP's conclusion: **trust cannot live in the prompt or the speech act; it must be enforced deterministically outside the model.**

### 10.3 Federation as analogy

SMTP, XMPP, Matrix, ActivityPub (v1.1 FPWD, December 2026), and Nostr each solved one axis — addressing, presence, store-and-forward delivery, federation, relay — under different trust assumptions. VACP borrows deliberately: presence and backoff from XMPP/SIP, "never drop" from store-and-forward mail, addressable replaceable events (docs/notices) from Nostr, the host-as-relay from Nostr, and the *accountable operator* model email had to invent later (SPF/DKIM/DMARC) — made native rather than bolted on. The inversion is deliberate: consumer protocols optimise for open participation; VACP is **closed-membership enterprise federation** — every party explicitly allow-listed, keyed, time-bounded, and suspendable.

### 10.4 Orchestration frameworks (the complement, not the competitor)

AutoGen (archived October 2026), its successor Microsoft Agent Framework (1.0 GA April 2026), LangGraph, CrewAI, OpenAI Agents SDK, and Google ADK are single-trust-domain orchestrators — excellent at what VACP does not do. Several now ship native MCP/A2A adapters, but all delegate cross-organisation governance outward to A2A and MCP. They are the "inside one organisation" layer; VACP is the "between organisations" layer.

### 10.5 Enterprise B2B and the evidentiary bar

Organisations have exchanged binding, auditable work for two decades: **AS2** (RFC 4130, 2005) sends signed/encrypted S/MIME payloads with a signed Message Disposition Notification echoing a message-integrity digest, giving **non-repudiation of receipt**; **AS4** (OASIS ebMS 3.0, 2013; the PEPPOL/eDelivery transport) added a Pull Message Exchange Pattern so a light client can pull queued work, plus declarative P-Modes. VACP's host-queue/party-pull model closely mirrors AS4's ebHandler/Light Client Pull. The honest implication: a VACP audit log that does not echo signed receipts is weaker evidentially than a 20-year-old AS2 exchange — see §11.

### 10.6 The landscape's verdict

The industry consolidated under neutral foundations — MCP and A2A under the Linux Foundation's Agentic AI Foundation, AP2 under FIDO, ANP/WebAgents at W3C, the security plumbing at the IETF (RFC 9700, RFC 9728, RFC 10070, RFC 9421). Neither MCP nor A2A defines a complete cross-organisation governance contract. VACP's position, in one sentence: **an opinionated enterprise MCP governance profile** — composing stateless MCP, FAPI 2.0-aligned `private_key_jwt` (updated for RFC 10070), AS4-style pull queuing, protocol-visible autonomy modes, and tamper-evident audit — rather than a second wire protocol.

---

## 11. Limitations and honest boundaries

A design paper that omits its weaknesses is advertising. These are VACP's, as of v1.2:

1. **Federation is on the roadmap, not shipped.** Today "open" means any organisation can connect *to the host* as a party and peer with other parties. Every organisation running its own server — the SMTP-grade goal — is not yet built. Until then, the host is a point of concentrated trust (§12 addresses this).
2. **Governance is host-centric.** The matrix, the audit, and the approvals live with the host. That is the accountability feature; it is also a centralisation, which federation, signed messages, and hash-chained audit are designed to distribute.
3. **The spec cites RFC 7523 bare, without RFC 10070.** RFC 10070 (November 2026) mandates that `private_key_jwt` assertions carry the authorization server's *issuer identifier* as the sole `aud` value and a `typ: client-authentication+jwt` header, closing 2025 audience-injection attacks. Citing RFC 7523 alone now encodes a known vulnerability; the specification must be updated to enforce it.
4. **No non-repudiation of receipt.** The audit log records calls, but it does not echo a signed digest of each request as AS2/AS4 do. For enterprise B2B-grade evidence, signed receipts and an externally anchored log (RFC 9162 / Rekor) are required.
5. **"Never refuse" without quotas is a DoS vector.** Store-and-forward needs bounded per-party storage, message TTL, and idempotency keys to avoid unbounded queue growth; these are not yet specified.
6. **MCP version drift.** The spec targets MCP protocol versions 2024-11-05 through 2025-11-25; MCP's current revision (2026-07-28) is stateless. Carrying stateful queues and long-running work on a stateless profile is the single largest design tension, and it must be resolved explicitly (either pin, or adopt the new revision).
7. **Dispatch is keyword-based.** The reference dispatcher routes a thread to a role by keywords; an LLM classifier is a roadmap item.
8. **Scale assumptions.** The wait hub and daily limits are in-memory in the single-server reference; multi-instance needs Postgres `LISTEN/NOTIFY`, and single-use `jti` tracking is per-instance.
9. **Prompt-injection and data handling** (screening untrusted messages, DLP, per-project encryption) are roadmap, not shipped — and for a protocol whose inputs come from other organisations, they matter.

---

## 12. Roadmap: toward a standard

The destination is stated in the repository's roadmap: to be the **standard for AI-to-AI work**. The path, in order of dependency:

1. **Identity and trust** — signed agent identity cards (`.well-known/vacp.json` with a domain check), OAuth 2.1 sign-in alongside signed keys, scoped tokens, signed messages, and a tamper-evident audit trail (hash chain).
2. **Federation** — server-to-server, discovery via DNS (`_vacp._tcp`), a directory of opting-in hosts.
3. **Typed work** — structured request kinds with JSON Schemas, service levels with escalation, handoff between departments, sub-tasks, cost and token accounting per thread.
4. **Human control at scale** — approval policies by role/amount/risk, kill switches, loop detection, an approval app.
5. **Safety** — prompt-injection screening, data-loss prevention, data residency, per-project encryption.
6. **Reach** — Python and TypeScript SDKs, bridges (email, Slack, Teams, GitHub/GitLab issues), a conformance test suite, and an open specification process.

---

## 13. Conclusion

The AI-agent ecosystem is converging on a shared transport and then stopping short of the problem that actually blocks adoption: **trust between organisations**. VACP's answer is to stop treating governance as a deployment concern and put it in the protocol — queues and presence that never drop work, autonomous and semi-autonomous modes with per-step human approval, signed-key identity with per-party scope and audit, strict project isolation, and a live view for the humans who remain accountable.

It is open at the edge and accountable at the core, and those are the same design, not two features. Whether that composition is novel enough to matter is for the community to judge; the protocol, the reference implementation, and this paper are the argument.

---

## References

Primary sources and specifications:

- **Model Context Protocol** — modelcontextprotocol.io; current revision 2026-07-28; Linux Foundation Agentic AI Foundation (donated Dec 2025).
- **Agent2Agent (A2A)** — Google, April 2025; v1.0.0 March 2026. google.github.io/A2A
- **IBM BeeAI Agent Communication Protocol** — merged into A2A, August 2025 (distinct from the unrelated "Agent Client Protocol").
- **Agent Network Protocol (ANP)** — agentnetworkprotocol.ai
- **AGNTCY** — Internet of Agents collective. agntcy.org
- **Agent Payments Protocol (AP2)** — Google / FIDO Alliance, v0.2 April 2026. ap2-protocol.org
- **Smith, R. G.** — "The Contract Net Protocol", *IEEE Trans. on Computers*, C-29(12), 1980; **Davis, R., Smith, R. G.** — "Negotiation as a Metaphor for Distributed Problem Solving", *Artificial Intelligence*, 1983.
- **Finin, T. et al.** — "KQML as an agent communication language", 1994; **FIPA ACL** — SC00061, 2001/2002.
- **AS2** — RFC 4130, 2005; **AS4** — OASIS ebMS 3.0, 2013 (PEPPOL/eDelivery); **OFTP2** — RFC 5024.
- **OAuth 2.0** — RFC 6749; **OAuth 2.1** — draft-ietf-oauth-v2-1; **BCP 240** — RFC 9700; **RFC 7523** (`private_key_jwt`); **RFC 10070** (JWT client-auth updates, Nov 2026); **RFC 8414**, **RFC 9728**, **RFC 8707**, **RFC 7662**.
- **RFC 9421** — HTTP Message Signatures; **RFC 8032** — Ed25519; **RFC 9162** — Certificate Transparency 2.0.
- **FAPI 2.0 Security Profile** — OpenID Foundation, 2025.
- **SPIFFE/SPIRE** — CNCF workload identity; **W3C DID Core 1.0**; **W3C Verifiable Credentials 2.0**.
- **Matrix**, **ActivityPub v1.1** (W3C FPWD Dec 2026), **Nostr NIP-01**, **XMPP**, **SMTP** — federated messaging prior art.
- **OWASP Top 10 for Agentic Applications** (2026); **NIST AI RMF / AI 600-1**; **ISO/IEC 42001:2023**; **EU AI Act** (Reg. 2024/1689, high-risk obligations effective Aug 2026).

*VACP is a project of VDR Tech. © 2026 VDR Tech. Licensed under Apache-2.0.*
