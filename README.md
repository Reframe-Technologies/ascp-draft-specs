# Agents Shared Cognition Protocol (ASCP)

ASCP is an open protocol suite for recording, synchronizing, and interpreting coordination across humans, AI agents, and applications. It provides a durable, cryptographically verifiable history of decisions, commitments, responsibilities, and their relationships—independent of any single tool or agent's internal memory.

## The Problem

Modern agent frameworks and collaboration tools preserve documents and chat logs, but lose the structural acts of coordination that give work meaning. In everyday collaboration, a suggestion is not an agreed decision, and discussing a task does not prove someone accepted responsibility for it.

Because coordination state remains trapped inside application-specific models or transient agent memory:
- Moving work between agents or tools requires repeated context reconstruction.
- Explicit decisions and commitments are indistinguishable from summaries or LLM inferences.
- Authorship, delegation, and authority cannot be verified across independent systems.

## Core Model

ASCP externalizes coordination into **Artipoints**: immutable, author-attributed semantic units introduced and linked via a minimal, declarative grammar. Authored statements are signed, optionally encrypted, and appended to replicated Channel logs.

The protocol separates four concerns across its stack:
- **Layer 0 — Log and Synchronization ([ALSP](./specs/ascp-logsync-protocol-alsp.md)):** Replicates append-only Channel logs and converges deterministically using Lamport ordering and global tie-breaking, treating payloads as opaque bytes.
- **Layer 1 — Secure Distribution ([Channels](./specs/ascp-channels-secure-distribution-layer.md)):** Signs and optionally encrypts Articulation Sequences using JOSE (JWS/JWE) and provisioned epoch keys (Keyframes).
- **Layer 2 — Articulation ([Artipoint Grammar](./specs/ascp-artipoint-grammar-a-structure.md)):** Defines the flat, non-nested ABNF grammar and verb operators (`supports`, `replaces`, `assembles`, `references`, etc.) used to declare Artipoints and relationships.
- **Layer 3 — Interpretation and Governance:** Derives coordination DAGs, computes effective membership and RACI roles, and evaluates log-anchored trust.

Channels define cryptographic visibility boundaries; Streams organize bounded threads of work; Spaces establish enclosing accountability contexts. ASCP is transport-agnostic and supports centralized, peer-to-peer, and hybrid deployments.

## Specifications

All specifications are early working drafts seeking technical review and implementation feedback. See [`specs/README.md`](./specs/README.md) for the full index and recommended reading order.

| Layer / Domain         | Specification                                                                                  | Status |
| ---------------------- | ---------------------------------------------------------------------------------------------- | ------ |
| Architecture           | [The Agents Shared Cognition Protocol](./specs/the-agents-shared-cognition-protocol.md)        | Draft  |
| Terminology & Stack    | [ASCP Terminology Primer](./specs/ascp-terminology-primer.md) · [ASCP Stack](./specs/ascp-stack.md) | Draft  |
| Layer 2 – Articulation | [ASCP Artipoint Grammar](./specs/ascp-artipoint-grammar-a-structure.md)                        | Draft  |
| Layer 1 – Channels     | [ASCP Channels: Secure Distribution Layer](./specs/ascp-channels-secure-distribution-layer.md) | Draft  |
| Layer 0 – Transport    | [ASCP LogSync Protocol (ALSP)](./specs/ascp-logsync-protocol-alsp.md)                          | Draft  |
| Governance             | [ASCP Governance and Access Control](./specs/ascp-governance-and-access-control.md)            | Draft  |
| Identity & Trust       | [ASCP Trust and Identity Architecture](./specs/ascp-trust-and-identity-architecture.md)        | Draft  |
| Bootstrap              | [ASCP Bootstrap Process and Channel Discovery](./specs/ascp-bootstrap-process-and-channel.md)  | Draft  |
| Profiles               | [ASCP Profile for Coordinated Work](./specs/ascp-profile-for-coordinated-work.md)              | Draft  |

As of December 2026, an experimental Python implementation of ASCP is available by request. It follows the draft specifications, and we plan to release it publicly once the drafts have received broader review and stabilized further. If you’d like to try the implementation, review it, or contribute, we welcome early access requests at <ascp@reframetech.com>.

A Rust implementation is also planned.

## Relationship to Existing Protocols

ASCP is designed to sit alongside existing agent and messaging protocols rather than replace them:

| Protocol / Primitive             | Primary Role                           | How ASCP Relates                                                                    |
| -------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------- |
| **MCP** (Model Context Protocol) | Tool invocation and resource access    | An MCP gateway can expose ASCP logs as resources and let agents emit Artipoints via tools. |
| **Matrix / XMPP**                | Real-time messaging and presence       | Handle live communication; ASCP records durable, structured commitments and history. |
| **ActivityPub**                  | Federated social timelines             | Focuses on social activity streams; ASCP models auditable work graphs and governance. |
| **CRDTs** (e.g., Automerge)      | Conflict-free data replication         | Converge on mutable document state; ASCP preserves append-only coordination acts and semantics. |
| **Git**                          | Version control for source trees       | Provides a conceptual parallel for immutable history; ASCP tracks coordination graphs across participants. |

## Organized Work Environments (OWE)

An **Organized Work Environment (OWE)** is an interactive computing environment built around ongoing coordination rather than isolated files and chat threads ([read the OWE vision](https://reframetech.com/owe-vision)). While ASCP serves as the open substrate for OWEs, it is vendor-neutral—any agent framework, business application, or MCP server can read and emit ASCP records without adopting a full OWE.

## Intellectual Lineage & Background Reading

ASCP draws on **Computer-Supported Cooperative Work (CSCW)** (specifically Schmidt & Bannon's model of *articulation work*), **Speech Act and Argumentation Theory** (IBIS/QOC), **distributed log systems** (Lamport clocks, eventual consistency), and **capability-based / log-anchored cryptographic identity**.

**Essays and Introductions:**
1. [Articulation Work and the Missing Coordination Layer](https://blog.reframetech.com/articulation-work-and-the-missing-coordination-layer) — Why ongoing work needs a shared coordination substrate.
2. [The Work Persists. The Agents Come and Go.](https://blog.reframetech.com/the-work-persists-the-agents-come-and-go) — Decoupling decisions and commitments from transient agent sessions.
3. [AI Needs a Place to Work](https://blog.reframetech.com/ai-needs-a-place-to-work) — Patterns for AI participation in persistent collaborative contexts.
4. [Introduction to the Agents Shared Cognition Protocol](https://blog.reframetech.com/introduction-to-the-agents-shared-cognition-protocol-ascp) — Walkthrough of ASCP's primitives and architecture.

*Earlier explorations:* [The Pathway to AGI isn't Intelligence, it's Context](https://blog.reframetech.com/the-pathway-to-agi-isnt-intelligence-its-shared-cognition) · [Building the Missing Cortex Layer](https://blog.reframetech.com/building-the-missing-cortex-layer)

## Contributing, Standardization, and Licensing

We are seeking technical review from distributed systems engineers, CSCW researchers, cryptographers, and agent framework builders. Please open a GitHub issue or reach out to <ascp@reframetech.com>—particularly regarding:
- Concurrent and conflicting coordination acts (SDB and materialization edge cases)
- Log-anchored identity, key rotation, and bootstrap trust models
- Interoperability bridges with MCP and existing agent runtimes
- Scaling limits of global Lamport ordering and per-channel log replay

**Standardization & License:** Reframe Technologies stewards this working repository with the intent to submit the stabilized specifications as IETF Internet-Drafts. Specification text is provided under IETF Trust Legal Provisions (TLP); supporting code is BSD-2 licensed, and public releases of the reference implementations will be licensed under Apache-2.0.