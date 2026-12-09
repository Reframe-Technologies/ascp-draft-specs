# The Agents Shared Cognition Protocol (ASCP)

**Architectural Framework and System Model**

**Public Comment Draft —** *Request for community review and collaboration*

Version: 0.70 — Informational (Pre-RFC Working Draft)
December 2026

**Editors:** Jeffrey Szczepanski, Reframe Technologies, Inc.; contributors

---

## 1. Status and Scope

This document defines the architectural framework and conceptual model for the **Agents Shared Cognition Protocol (ASCP)** suite. It is **informational** and non-normative; all protocol syntax, cryptographic formats, synchronization algorithms, and evaluation rules are defined normatively in the companion specifications mapped in Section 4.

This is **not** an Internet Standards Track specification and has no formal standing within the IETF process. Where key words (“MUST”, “MUST NOT”, “SHOULD”, “SHOULD NOT”, and “MAY”) appear, they summarize requirements defined normatively in the companion documents per RFC 2119 and RFC 8174.

---

## 2. Abstract

Documents, chat histories, and agent memory can preserve decisions and their rationale. When another participant picks up the work in a different tool, the connections between a decision, its evidence, and the people responsible for it can be difficult to reconstruct.

ASCP gives humans and AI agents a common way to express those connections. **Artipoints** are immutable, author-attributed units of meaning. An **Articulation Statement** introduces, relates, or annotates Artipoints. One or more Statements by the same author form an **Articulation Sequence**. Layer 1 signs each Sequence and can encrypt it for distribution through a Channel. Replicas synchronize the resulting envelopes through append-only logs. Just as HTTP standardized document exchange and Git standardized versioned code, ASCP standardizes **how shared context is expressed, distributed, and evolved**.

---

## 3. The Coordination Problem Across Tools

A team might discuss a decision in chat, record the outcome in a ticket, and assign the follow-up in a project tracker. A colleague or agent picking up the ticket also needs to know how those records fit together.

In Computer-Supported Cooperative Work (CSCW), **articulation work** refers to the ongoing meta-work collaborators perform to partition tasks, negotiate dependencies, align assumptions, and reintegrate results (Schmidt & Bannon, 1992). A handoff can lose several parts of that work.

- A ticket export may show the final decision while omitting the objection that prompted a revision.
- A dependency recorded in one tool may appear as a plain link in another, leaving the next participant to infer which task depends on which.
- An access list can identify everyone who may edit a record. A new participant still needs to know who is accountable for the outcome.

### ASCP's Core Shift

ASCP gives participants a common way to record these coordination acts and carry them across tools.

1. **Perspectives over ground truth:** Artipoints record what a participant *articulated at a moment in time*, not an overwritten global state. Competing proposals, revisions, and supersessions coexist transparently in the log.
2. **Externalized structure:** Coordination relationships live in the protocol's grammar—never buried inside file payloads or proprietary app schemas.
3. **Human–agent symmetry:** Human users and autonomous agents author, reference, and reason over the exact same primitives under the same log-anchored trust rules.

---

## 4. Specification Map

Each companion specification defines one layer or functional domain of the ASCP suite:

| Layer / Domain | Specification | What it covers |
| :--- | :--- | :--- |
| **Top-Level Architecture** | **The Agents Shared Cognition Protocol** *(this document)* | System model, cross-domain rationale, primitives, and layer boundaries (informational). |
| **Terminology & Stack** | [ASCP Terminology Primer](./ascp-terminology-primer.md) & [ASCP Stack](./ascp-stack.md) | Canonical definitions distinguishing Artipoints, expressions, statements, sequences, and records. |
| **Layer 2 — Articulation** | [ASCP Artipoint Grammar](./ascp-artipoint-grammar-a-structure.md) | ABNF syntax for Artipoint Expressions, Statements, Sequences, verb operators, and binary encodings (BVI/DSD). |
| **Layer 1 — Distribution** | [ASCP Channels: Secure Distribution Layer](./ascp-channels-secure-distribution-layer.md) | JOSE (JWS/JWE) envelope formats, `kid` namespaces, and cryptographic processing over provisioned keys. |
| **Layer 0 — Log & Sync** | [ASCP LogSync Protocol (ALSP)](./ascp-logsync-protocol-alsp.md) | Append-only Channel Log replication, global Lamport ordering, DPB/CBOR framing, session auth, and Channel Access Proofs. |
| **Identity & Trust** | [ASCP Trust and Identity Architecture](./ascp-trust-and-identity-architecture.md) | Log-anchored trust evaluation, Identity/Certificate/RootCA/Keyframe Artipoints, Identity Claim Bundles, and key recovery. |
| **Governance** | [ASCP Governance and Access Control](./ascp-governance-and-access-control.md) | Contextual constructs, inheritance rules, Virtual Groups, RACI roles, and Effective Governance Set evaluation. |
| **Bootstrap & Discovery** | [ASCP Bootstrap Process and Channel Discovery](./ascp-bootstrap-process-and-channel.md) | Genesis and join bootstrap workflows, `@bootstrap` / `@references` invariants, and replica state machine. |
| **Work Profile** | [ASCP Profile for Coordinated Work](./ascp-profile-for-coordinated-work.md) | Layer-3 vocabulary and link invariants for rationale traces (`issue`, `decision`), `commitment` bindings, and task proxies. |

**Recommended reading order for implementers:** Start with this overview and the *Terminology Primer*, then read *Artipoint Grammar* (Layer 2), *Channels* (Layer 1), *ALSP* (Layer 0), *Trust & Identity*, *Governance*, *Bootstrap*, and the *Coordinated Work Profile*.

---

## 5. The Primitives: Artipoints and Everything-as-an-Artipoint

ASCP builds collaborative structure from a single uniform primitive rather than rigid object schemas.

### 5.1 From Bookmarks to Artipoints

An **Artipoint** (*point of articulation*) generalizes a familiar idea: the bookmark. A traditional browser bookmark merely records *where* something lives (*"save this for later"*). An Artipoint records **why it matters** within an evolving line of work—for example, *"this research paper supports our authentication decision"* or *"this draft replaces the earlier proposal."*

By referencing external documents, tickets, or datasets via URI while keeping the relational claim inside the protocol (**the Reference Principle**), ASCP separates **durable cognitive structure** from **mutable external content**. The external file can change or move, while the authored judgment remains permanently auditable.

### 5.2 Statements, Sequences, and Derived Graphs

At the grammar layer (Layer 2), Artipoints are introduced and connected through four forms of **Articulation Statement**:

- **Instantiation:** Declare a new Artipoint with a UUIDv7, UTC timestamp, type label, and opaque payload.
- **Connection:** Link existing Artipoints. Once the paper and the authentication decision each have an Artipoint, a participant can use a single `supports` Statement to link the paper to the decision.
- **Construction:** Instantiate a new Artipoint and link it to existing ones in a single atomic statement.
- **Annotation:** Attach or update metadata attributes (`+`, `-`, `:=`, `=`) on an existing Artipoint without altering graph topology.

One or more statements authored together form an **Articulation Sequence**, which Layer 1 signs and optionally encrypts as a single unit.

Expressions refer to Artipoints by UUID, which keeps the grammar flat. Layer 3 replays the Statements in canonical log order to derive the coordination graph and its hierarchical views.

Suppose a teammate records a revised authentication decision and links it to the earlier decision with `replaces`. Where the two appear as direct siblings under the same parent, the active view shows the revision and masks the earlier decision. The log preserves both decisions and their authors. The [Artipoint Grammar](./ascp-artipoint-grammar-a-structure.md) defines this sibling masking rule.

### 5.3 Why "Everything Is an Artipoint"

ASCP has **no reserved object schemas** and no structural divide between "content" and "containers." Domain items, organizational boundaries, identities, cryptographic epochs, and governance rules are all articulated using the exact same primitive and verb operators. Because applications cannot trap topology inside proprietary database tables, any compliant tool or agent can traverse and extend the same coordination graph:

- **Without ASCP:** A user bookmarks meeting notes in a wiki, and an AI agent stores follow-up context in its local memory. When another teammate or agent joins, someone must manually summarize and transfer that context.
- **With ASCP:** The meeting notes are referenced by an Artipoint inside a shared **Stream**, linked to articulated decisions, assumptions, and tasks. Any authorized agent with compatible semantic profiles replays the log and picks up the work directly.

Crucially, **end users never interact with raw DAGs**. Applications render Artipoints into familiar interfaces—threads, agendas, project boards, timelines—while ASCP serves as the interoperable memory underneath.

---

## 6. Organizational Containers: Piles, Streams, and Spaces

Because everything is an Artipoint, higher-order work containers emerge from how Artipoints are nested via hierarchical operators (`assembles`, `adds`, `groups`, `supports`). ASCP standardizes three structural scopes that bridge informal exploration with formal organizational accountability:

| Construct | Role | Containment Rules | Architectural Purpose |
| :--- | :--- | :--- | :--- |
| **Pile** | Associative grouping | Flat; may contain bookmarks or artifacts, **never other Piles**. | Lightweight "workbench tray" for collecting open questions or references without imposing sequence or hierarchy. |
| **Stream** | Vector of execution | Non-recursive; may contain Piles and artifacts, **never other Streams**. | Bounded, context-switchable thread of work (a feature, incident, or hiring loop) defining the active working set for humans and agents. |
| **Space** | Accountability container | Recursive; may contain Streams and **subordinate Spaces**. | Long-lived organizational scope (team, department, program) that anchors ownership and governance inheritance. |

Every Space also implicitly defines an internal administrative context called **Stream Zero**. Any Artipoint articulated directly into a Space (rather than a named Stream) belongs to Stream Zero, providing a dedicated place to organize the Space's charter, member roles, and cross-cutting reference materials.

---

## 7. Decoupling Visibility, Participation, Governance, and Attention

ASCP distinguishes four questions about shared work.

| Dimension | ASCP Mechanism | Layer | What It Governs |
| :--- | :--- | :--- | :--- |
| **Visibility** | **Channels** | Layer 1 | Who can decrypt the contents of an encrypted Channel Envelope. |
| **Participation** | **Members & Groups** | Layer 3 | *Structural inclusion:* Who belongs to a Space, Stream, or Pile (`member + <uuid>`). |
| **Authority** | **Permissions & RACI Roles** | Layer 3 | *Semantic governance:* Who may author (`writer`), steward (`owner`), or hold responsibility (`role::responsible`, `role::accountable`). |
| **Attention** | **Flags** | Layer 2 / 3 | *Working memory:* Who is actively tracking or elevating an Artipoint (`flag + <uuid>`). |

Layer 0 controls admission to Channel Log replication. An admitted replica can receive and store encrypted records even when it lacks the epoch key needed to read them.

### Why This Separation Matters

1. **Authorship survives permission loss:** Every Articulation Sequence is cryptographically signed by its author. If a participant authors a statement outside their `writer` permissions, the record still enters the append-only log—preserving an honest audit trail of who proposed what—while governance evaluation simply treats it as non-operative in derived views.
2. **Accountability without micromanagement:** A program lead can be `role::accountable` for a Stream's outcome without needing `writer` permission to alter its structure, or hold `writer` permission without owning the outcome. Governance attributes inherit down containment hierarchies (`Space → Stream → Pile`) unless explicitly overridden (`inherits :=`, `deny::*`, `expiration::*`).
3. **Audience without silos:** A single Space can distribute general updates to a broad Channel while routing sensitive decisions to a restricted Channel, keeping cross-references intact without leaking confidential payloads.
4. **Shared situational awareness without notification spam:** Because Flags are broadcast within a Channel's visibility scope, collaborators and agents can observe where human attention is converging—or when Flags are cleared—creating distributed working memory without imperative workflow interrupts.

---

## 8. Log-Anchored Trust ("Log-Time Trust")

ASCP records the evidence a verifier needs to determine which key was bound to an identity when a participant authored a Statement.

- **Decoupled Identities and Keys:** An **Identity Artipoint** names a human, agent, or system component, but holds no key material. Separate **Certificate Artipoints** bind public keys to that identity via `supports` (requiring cryptographic Proof of Possession) and rotate via `replaces` without disrupting the identity's graph history.
- **Log-Time Evaluation:** External attestations—X.509 PKI chains, OIDC Identity Claim Bundles (ICB), DID signatures, or RFC 3161 timestamps—are attached as immutable **endorsement** attributes. Each verifier evaluates the recorded evidence at the log-time of the articulation under its configured local trust policy. Two organizations can verify the same signature and reach different conclusions about whether to trust the binding between the signing key and the identity.
- **Epoch-Scoped Confidentiality:** Channels rotate symmetric AES keys through **Keyframe Artipoints**, which wrap per-recipient keys (`envelope::recipients`). Rotation is forward-only: new Keyframes protect future records without re-encrypting or invalidating historical logs.

---

## 9. Four-Layer Architecture and End-to-End Flow

ASCP enforces strict opacity boundaries across four conceptual layers so cryptography, transport, and semantics can evolve independently:

```text
+-------------------------------------------------------------------+
| Layer 3: Semantic Evaluation, Governance & Views (Apps / Agents)  |
| - Derives coordination DAGs and applies sibling masking to views  |
| - Evaluates log-time trust, inheritance and governance            |
| - Provisions keys, Keyframes & recipient sets to Layers 1 and 0   |
+---------------------------------+---------------------------------+
                                  | Articulation Sequences / Key Config
+---------------------------------v---------------------------------+
| Layer 2: Articulation Layer (Artipoint Grammar)                   |
| - Flat ABNF syntax, verb operators & compact encodings (BVI/DSD)  |
| - Pure structural representation; no routing or trust semantics   |
+---------------------------------+---------------------------------+
                                  | Serialized Octet Sequences
+---------------------------------v---------------------------------+
| Layer 1: Secure Distribution Layer (ASCP Channels)                |
| - JOSE JWS signing (ascp+jws) & optional JWE encryption           |
| - Deterministic key lookup via structured JOSE `kid`              |
+---------------------------------+---------------------------------+
                                  | Channel Envelopes (JOSE Compact)
+---------------------------------v---------------------------------+
| Layer 0: Log & Synchronization Layer (ALSP)                       |
| - Append-only Channel Log storage & replication admission (CAK)   |
| - Global Lamport ordering, deduplication & DPB/CBOR framing       |
+-------------------------------------------------------------------+
```

### End-to-End Lifecycle

1. **Articulate (Layer 2):** A human or agent expresses one or more coordination acts as an unsigned **Articulation Sequence**.
2. **Sign and Encrypt (Layer 1):** The Channel Codec signs the sequence under the author's certificate and, for confidential Channels, encrypts it under the active Keyframe's symmetric key to produce a **Channel Envelope**.
3. **Replicate and Converge (Layer 0):** ALSP stores the envelope, a replica-wide Lamport timestamp, and a UUIDv7 `message_id` as an immutable **Artipoint Record** in the Channel Log. When the Channel has an active **Channel Access Key (CAK)**, a peer presents a **Channel Access Proof** for admission to replication. Replicas with the same records converge on the same order without wall-clock synchronization.
4. **Decode and Verify (Layers 1 → 2):** For an encrypted envelope, Layer 1 authenticates and decrypts the outer JWE using the provisioned epoch key, then verifies the signature on the inner JWS. For a signed-only envelope, Layer 1 verifies the JWS signature directly. After verification succeeds, Layer 2 parses the Articulation Sequence.
5. **Materialize (Layer 3):** Applications and agents replay validated statements in canonical Layer-0 order to update derived graphs, governance sets, and user-facing views—emitting new Layer-2 articulations whenever participants act on shared state.

---

## 10. Deployment Topologies

The same protocol mechanics support personal, organizational, and federated deployments.

- **Personal / Local-First:** Single-user or multi-device workspaces operating offline with self-generated keys, peer-to-peer synchronization, and password- or recovery-key-wrapped key backups.
- **Organizational:** Hybrid human–agent teams anchoring identities to enterprise IdPs (OIDC) or internal PKIs while enforcing hierarchical Space/Stream governance.
- **Federated:** Independent organizations maintaining separate RootCA trust anchors while collaborating across selectively replicated shared Channels bridged by cross-domain endorsements.

---

## 11. References

- **Schmidt, K., & Bannon, L. (1992).** *Taking CSCW seriously: Supporting articulation work.* Computer Supported Cooperative Work (CSCW), 1(1), 7–40.
- **Szczepanski, J. (2025).** *[Introduction to the Agent Shared Cognition Protocol (ASCP)](https://blog.reframetech.com/introduction-to-the-agents-shared-cognition-protocol-ascp).* Reframe Technologies.