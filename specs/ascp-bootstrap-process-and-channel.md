# **ASCP Bootstrap Process and Channel Discovery**

**Public Comment Draft -** *Request for community review and collaboration*

Version: 0.50 — Informational (Pre-RFC Working Draft)
December 2026

**Editors:** Jeffrey Szczepanski, Reframe Technologies, Inc.; contributors

# **1. Status of This Document**

This document is part of the **Agents Shared Cognition Protocol (ASCP)** specification suite and defines the **bootstrap process and channel discovery procedures** used to initialize an ASCP organizational instance and to onboard new replicas into an existing instance.

Specifically, this document describes how an ASCP repository establishes its initial root of trust, how mandatory bootstrap channels are created and interpreted, and how replicas deterministically discover available channels before entering normal ASCP operation. The procedures defined herein coordinate the ASCP Trust & Identity Architecture and the ASCP LogSync Protocol (ALSP) during first contact and initialization.

This document is **not** an Internet Standards Track specification. It has not undergone IETF review and has no formal standing within the IETF standards process. It is published for **community review, experimentation, and implementation feedback**. Implementations based on this document should be considered **experimental**.

The key words “MUST”, “MUST NOT”, “SHOULD”, “SHOULD NOT”, and “MAY”, when used in this document, are to be interpreted as described in RFC 2119 and RFC 8174. Their use reflects provisional interoperability requirements and is subject to change in future revisions.

Feedback from implementers, distributed systems designers, protocol engineers, and security reviewers is explicitly requested to guide refinement toward a future Internet-Draft.

# **2. Abstract**

This document specifies the **bootstrap process and channel discovery mechanisms** for the Agents Shared Cognition Protocol (ASCP). It defines how a new ASCP organizational instance establishes an initial cryptographic root of trust, how mandatory bootstrap channels are created and interpreted, and how replicas deterministically discover available channels before normal coordination begins.

The bootstrap process resolves the dependency between validating trust anchors and discovering channel topology in a system where all trust semantics derive from immutable, log-anchored history. The procedures defined herein apply both to **genesis bootstrap** (creating a new ASCP instance from an empty state) and to **join bootstrap** (onboarding a new replica into an existing instance).

# **3. Introduction**

The Agents Shared Cognition Protocol (ASCP) enables durable, auditable collaboration between humans and autonomous agents by deriving all trust and coordination semantics from immutable, signed history rather than mutable configuration, centralized directories, or real-time certificate checks.

This design introduces a first-contact dependency: a replica cannot validate trust material until a trust graph exists, yet the trust graph itself must be constructed from signed log entries. Similarly, channel discovery cannot be safely performed until trust is established, yet trust establishment requires access to specific channels. This document resolves that dependency by defining a deterministic, auditable initialization sequence.

## **3.1 Motivation**

In many distributed systems, bootstrap is treated as an implicit operational concern—assuming trust based on server identity, configuration files, or external infrastructure. That approach is insufficient for ASCP, which requires that:

- trust decisions remain **reproducible at any point in the future**,
- replicas **operate autonomously once initialized**,
- humans and autonomous agents participate under a **uniform trust model**, and
- coordination history retain its meaning despite key rotation, device loss, or infrastructure changes.

Making trust establishment and channel discovery part of the immutable coordination substrate ensures that independent implementations initialize trust and enumerate channels identically.

## **3.2 Scope of This Document**

This document specifies the ordering, dependencies, and readiness criteria required to transition an ASCP replica from an uninitialized state into normal operation under both **genesis bootstrap** and **join bootstrap**. It defines:

- how an organizational instance establishes its initial root of trust,
- the mandatory bootstrap channels (`@bootstrap` and `@references`) required for safe initialization,
- how replicas deterministically discover available channels, and
- the state machine and conditions under which a replica becomes operationally ready.

Cryptographic primitives, identity validation algorithms, governance policy, channel encryption codecs, and log synchronization wire formats are defined in companion ASCP specifications and referenced where required.

## **3.3 End-to-End Bootstrap and Safe Participation Model**

Safe participation in ASCP depends on the coordinated execution of three mechanisms:

1. **Authenticated log replication (ALSP):** Obtains an append-only, integrity-protected history of channel events from peers with transport-level authentication and replay protection, while remaining agnostic to identity and trust semantics.
2. **Log-anchored trust evaluation (Trust & Identity):** Derives identity validity, certificate bindings, and delegation exclusively from immutable, signed statements recorded in ASCP channels rather than transport credentials or mutable configuration.
3. **Ordered acquisition of bootstrap and discovery history (this specification):** Transitions a replica from an out-of-band **Initial Trust Input (ITI)** to operational readiness by retrieving and validating mandatory bootstrap channels in strict dependency order before normal replication begins.

## **3.4 Two-Phase Trust Model During Join Bootstrap**

Join bootstrap operates under a two-phase trust model:

1. **Cryptographic Session Establishment:** Achieved via ALSP mutual authentication, providing message integrity, peer authentication, and replay protection for bootstrap communication.
2. **Authoritative Trust Establishment:** Achieved only after acquiring and validating the **@bootstrap** channel, establishing the Bootstrap Trust Anchor (**RootCA**), and verifying the serving peer’s eligibility under Section 10.3.

Completing the first phase enables secure communication, but does not establish instance membership, authorization, or trust in replicated state; authoritative trust exists only after completing the second phase.

## **3.5 Repository Identification (Non-Normative)**

An ASCP repository represents a single organizational trust domain and is identified to replicas through **out-of-band context** supplied at connection time—such as the DNS name or network endpoint of the initial ALSP connection, a cryptographic fingerprint of the organization’s RootCA, or an explicit identifier conveyed via an invitation artifact. Once bootstrap validation completes, all subsequent trust, discovery, and coordination semantics derive exclusively from immutable ASCP history.

# **4. Terminology and Conventions**

Terms defined in this section are **normative** unless otherwise noted and align with the **ASCP Terminology Primer**.

## **4.1 Requirements Language**

The key words **“MUST”**, **“MUST NOT”**, **“REQUIRED”**, **“SHALL”**, **“SHALL NOT”**, **“SHOULD”**, **“SHOULD NOT”**, **“RECOMMENDED”**, **“NOT RECOMMENDED”**, **“MAY”**, and **“OPTIONAL”** in this document are to be interpreted as described in **RFC 2119** and **RFC 8174**.

## **4.2 Defined Terms**

### **ASCP (Agents Shared Cognition Protocol)**

A distributed protocol suite that enables humans and autonomous agents to collaborate using immutable, signed logs of structured coordination artifacts.

### **Organizational Instance**

An ASCP repository representing a single organizational trust domain, defining the scope within which trust anchors, identities, channels, and coordination artifacts are interpreted.

### **Repository**

The complete set of ASCP channel logs associated with a single organizational instance, serving as the unit of bootstrap and replication.

### **Replica**

A local copy of some or all of an ASCP repository maintained by a node, acting as a client, server, or both, and synchronizing with peers via ALSP.

### **Bootstrap Process**

The ordered procedures by which an ASCP organizational instance is initialized (**Genesis Bootstrap**) or a replica joins an existing instance (**Join Bootstrap**), establishing trust anchors, discovering channels, and transitioning into normal operation.

### **Bootstrap Trust Anchor (RootCA)**

The cryptographic root of trust for an ASCP organizational instance, introduced during genesis bootstrap and serving as the ultimate authority for validating identity and channel-related trust material.

### **Bootstrap Channel (@bootstrap)**

A mandatory ASCP channel that anchors the organizational RootCA and contains the minimum information required for safe initialization. It is readable prior to full authorization to resolve initial trust dependencies and has the permanently reserved UUID `ffffffff-ffff-7000-8000-000000000000`.

### **References Channel (@references)**

A mandatory ASCP channel serving as the authoritative registry for channel discovery, containing signed records that enumerate available channels and provide metadata required to locate and replicate them. Its channel UUID is permanently reserved as `ffffffff-ffff-7000-8000-000000000001`.

### **Bootstrap Key Package (BKP)**

A bootstrap-scoped, joiner-specific cryptographic package delivered out-of-band of ASCP logs during join bootstrap that enables initial decryption of the `@references` channel for deterministic discovery.

### **Bootstrap-Serving Replica**

A replica eligible under Section 10.3 to serve join bootstrap and able to supply the required bootstrap history. When `@references` is encrypted, it must also be able to deliver the BKP specified in Section 10.4.

### **Channel**

A semantic Distribution Construct defining the intended audience and trust/visibility scope for articulated context, realized mechanically by Layer-1 Channel Envelopes and persisted as Artipoint Records in a **Channel Log**.

### **Artipoint**

An immutable, addressable semantic unit of articulated meaning, represented at Layer-2 as an Artipoint Expression, introduced via an Articulation Statement, and stored durably as an Artipoint Record in a Channel Log.

### **Channel Reference (Channel-Ref Artipoint)**

An Artipoint articulated in the `@references` channel declaring the existence of a channel and providing metadata required for discovery and Layer-0 replication admission.

### **Initial Trust Input (ITI)**

Information obtained out-of-band and supplied to a replica prior to bootstrap—such as a pinned trust anchor, invitation artifact, or trust-on-first-use assumption—to anchor initial bootstrap verification.

### **Operationally Ready**

The state in which a replica has completed bootstrap, validated required trust material, deterministically discovered available channels, and entered normal ASCP operation.

### **Local State**

Implementation-specific, node-local state not replicated across peers, including Channel Access Keys (CAKs), Channel Symmetric Keys (CSKs), keyframe material, and key material extracted from a BKP. Loss of required local state **MAY** require a replica to re-enter join bootstrap to restore operational capability.

## **4.3 Conventions**

- Channel names prefixed with `@` (such as `@bootstrap` and `@references`) denote well-known mandatory channels.
- UUIDs are assumed to be globally unique UUIDv7 identifiers unless otherwise stated.

# **5. Architectural Context**

Bootstrap is not a standalone transport protocol; it is a **Layer-3 architectural orchestration concern** that coordinates lower ASCP layers during initialization without altering their normative invariants:

- **Layer 0 — LogSync Protocol (ALSP):** Provides mutually authenticated session establishment, append-only log replication, ordering, and convergence detection over opaque payloads.
- **Layer 1 — Channels (Secure Distribution Layer):** Enforces cryptographic signatures and optional payload encryption using provisioned keys.
- **Layer 2 — Artipoint Grammar:** Defines the canonical syntactic encoding of Artipoint Expressions and Articulation Sequences.
- **Layer 3 — Semantic Trust and Coordination:** Evaluates trust graphs, identity-certificate bindings, governance, and bootstrap readiness.

## **5.1 Relationship to Companion Specifications**

- **ASCP Trust and Identity Architecture:** Defines identity, certificate, RootCA, and Keyframe formats and validation rules; this document defines *when* and *where* trust anchors are introduced and validated during initialization.
- **ASCP LogSync Protocol (ALSP):** Defines peer authentication, message framing, and log synchronization; this document defines the *replication ordering and gating* enforced during bootstrap.
- **ASCP Channels:** Defines envelope cryptography and key selection; this document defines the *bootstrap-specific visibility exceptions* required before normal channel provisioning applies.

## **5.2 Design Principles**

1. **Explicit, Log-Anchored Trust:** No trust assumptions are hidden in mutable configuration or external directories. Temporary assumptions made during initial contact exist solely to construct a minimal trust graph and are subsequently verified against the RootCA.
2. **Log Integrity vs. Content Visibility:** During bootstrap, a replica **MAY** authenticate, order, and verify the signatures of bootstrap-related log entries without possessing channel encryption keys. When `@references` is encrypted, bootstrap-scoped key material is **REQUIRED** to decrypt and validate its contents for deterministic discovery (Section 10.4).
3. **Deterministic Discovery:** Given identical validated bootstrap history, independent replicas **MUST** discover the exact same universe of channels.
4. **Human–Agent Symmetry:** Bootstrap rules apply identically to human clients and autonomous agents; there are no special-case initialization paths by participant type.

# **6. Bootstrap Concepts and Invariants**

The following invariants **MUST** hold for all ASCP-compliant implementations across both genesis and join bootstrap:

1. **Single Organizational Instance & RootCA:** An organizational instance consists of a single repository, **exactly one Bootstrap Trust Anchor (RootCA)**, and the two mandatory bootstrap channels. The RootCA remains authoritative for the lifetime of the instance; any trust anchor evolution **MUST** occur additively without destructive replacement.
2. **Mandatory `@bootstrap` Channel:** Must exist in every instance, anchor the RootCA, and remain readable prior to full identity authorization so joining replicas can establish initial trust.
3. **Mandatory `@references` Channel:** Must exist in every instance under the reserved UUID `ffffffff-ffff-7000-8000-000000000001` and serve as the **sole normative source of truth** for channel discovery. Replicas **MUST NOT** infer channels from out-of-band listings or local configuration.
4. **Trust Before Discovery:** `@bootstrap` establishes trust; `@references` establishes discovery once trust exists.
5. **Operational Readiness Gate:** A replica **MUST NOT** be considered **operationally ready** or replicate non-bootstrap channels until:
   - `@bootstrap` has been acquired and validated,
   - the RootCA has been established as the trust root,
   - `@references` has been acquired and validated, and
   - deterministic channel discovery has completed.

Violations of these invariants indicate a non-compliant or corrupted bootstrap state.

# **7. The @bootstrap Channel**

The `@bootstrap` channel is the foundational entry point into an ASCP organizational instance, identified in every instance by the permanently reserved UUIDv7 `ffffffff-ffff-7000-8000-000000000000`. No other channel **MAY** use this UUID.

## **7.1 Purpose and Required Contents**

The `@bootstrap` channel anchors the RootCA, provides the minimum state required to transition from uninitialized to verifiable operation, and points replicas to the `@references` channel. It is intentionally minimal and **MUST NOT** be used to carry general application data, governance policy, channel encryption keys, or per-recipient key envelopes.

At a minimum, `@bootstrap` **MUST** include:

1. **Bootstrap Trust Anchor Declaration:** An articulation introducing the `RootCA` Artipoint and binding it to the organizational instance. Its containing Articulation Sequence **MUST** be signature-verifiable and serves as the cryptographic root for validating subsequent bootstrap artifacts.
2. **Mandatory `@references` Declaration:** A `channel-ref` articulation identifying the `@references` channel as the authoritative discovery registry under the fixed UUID `ffffffff-ffff-7000-8000-000000000001`. If this declaration specifies any other UUID, bootstrap validation **MUST** fail.
3. **Bootstrap Metadata (Optional, RECOMMENDED):** Immutable metadata assisting interpretation (e.g., bootstrap version, creation timestamp).
4. **Bootstrap Identity References (Optional):** One or more `identity-ref` Artipoints designating identities authorized to serve join bootstrap without holding the RootCA private key.

All articulations in `@bootstrap` **MUST** be signature-verifiable and RootCA-traceable once validation completes.

## **7.2 Identity Reference Artipoint (`identity-ref`)**

An **Identity Reference Artipoint** (`identity-ref`) is a signed, immutable declaration in `@bootstrap` that binds an ASCP Identity Artipoint UUID to a specific authentication certificate identifier and public key so a joining replica can authenticate a bootstrap-serving peer **prior to full identity resolution**.

`identity-ref` Artipoints:

- **MUST NOT** function as a general identity directory,
- **MUST NOT** enumerate organizational membership,
- **MUST NOT** grant governance roles, authorization, or channel visibility, and
- **MUST** be interpreted solely as a **bootstrap-serving allowlist**.

Section 10.3 defines how a joining replica verifies serving-peer eligibility using the RootCA or an `identity-ref`.

### **7.2.1 Canonical Form and Required Attributes**

```asciidoc
[ uuid, timestamp,
  ["identity-ref", <label>, <identity-uuid>] .
  (
    cert_kid := "ascp:cert:<cert-uuid>",
    cert_public_jwk := json:{ <JWK> }
  )
]
```

- **`<identity-uuid>`:** UUID of the ASCP Identity Artipoint asserted by the peer during ALSP session establishment.
- **`<label>`:** Informational only; carries no semantic effect.
- **`cert_kid`:** Stable identifier of the form `ascp:cert:<cert-uuid>` for the peer's authentication certificate.
- **`cert_public_jwk`:** RFC 7517 JSON Web Key representing the public key corresponding to `<cert-uuid>`, which **MUST** exactly match the public key used by the peer to authenticate the ALSP session.

### **7.2.2 Normative Semantics and Validation**

`identity-ref` entries are additive, declare bootstrap-time identity resolution metadata only, and do not supersede canonical Identity or Certificate Artipoints elsewhere in the repository. Once normal identity and certificate resolution becomes available, joining replicas **MUST** treat `identity-ref` entries as informational shims rather than preferring them over canonical trust material.

*Informational note:* While `identity-ref` does not redefine Identity or Certificate semantics from the *ASCP Trust and Identity Architecture*, a RootCA-traceable `identity-ref` provides bootstrap evidence of repository recognition while full certificate binding and Proof of Possession are resolved under normal trust rules.

A replica validating an `identity-ref` **MUST**:

1. Verify the signature on the containing Articulation Sequence / Channel Envelope.
2. Confirm that the author identity is traceable, directly or indirectly, to the RootCA.
3. Confirm that `cert_kid` is well-formed and `cert_public_jwk` is a syntactically valid public JWK usable for cryptographic verification.

Failure to validate an `identity-ref` **MUST** disqualify the referenced identity from serving join bootstrap.

## **7.3 Encryption, Visibility, and Validation Semantics**

To resolve initial trust dependencies before authorization exists, `@bootstrap`:

- **MUST** be readable prior to full identity-based authorization,
- **MUST NOT** be encrypted at the channel layer or require pre-established channel encryption keys, and
- **MUST NOT** carry channel key material or grant decryption capability for `@references` or any other channel.

During acquisition, integrity, authenticity, and replay resistance are provided by ALSP session authentication and envelope signatures.

Bootstrap validation follows the two-phase model (Section 3.4):

1. **Assumed Validity Phase:** A replica **MAY** temporarily assume `@bootstrap` content is valid solely to construct a minimal trust graph, and **MUST NOT** derive authorization, discovery, or governance conclusions from any other channel during this phase.
2. **Verification Phase:** Once the RootCA is established, all `@bootstrap` content **MUST** be validated under normal ASCP trust rules. If validation fails, the replica **MUST** abort bootstrap and **MUST NOT** proceed to normal operation.

Updates to `@bootstrap` **MUST** be strictly additive and preserve historical verifiability; destructive modification or replacement is prohibited.

# **8. The @references Channel**

The `@references` channel is the authoritative channel discovery registry for an ASCP organizational instance, permanently reserved under UUIDv7 `ffffffff-ffff-7000-8000-000000000001`. No other channel **MAY** use this UUID.

## **8.1 Purpose and Role in Layer-0 Provisioning**

The `@references` channel defines *what channels exist* and exports **Layer-0 replication provisioning metadata**—not semantic membership or payload visibility. Validated `channel-ref` Artipoints in `@references` provide replicas with the metadata required to identify channels as replication objects, locate channel logs via ALSP, and verify Layer-0 **Channel Access Proofs (CAPs)** using **Channel Access Key (CAK)** public keys.

A replica **MAY** use `@references` to provision Layer-0 replication for channels even when it is not authorized to decrypt or interpret their payloads—enabling nodes to act as relays, mirrors, or backup replicas while preserving payload confidentiality at Layer-1.

A replica **MUST NOT** interpret or rely on `@references` content until `@bootstrap` has been acquired, the RootCA has been validated, and the `@bootstrap` declaration for `@references` has been confirmed to reference `ffffffff-ffff-7000-8000-000000000001`.

## **8.2 Channel Reference Artipoint (`channel-ref`, Normative)**

A **Channel Reference Artipoint** (`channel-ref`) is a signed, immutable declaration recorded in `@references` that introduces a channel into the organizational discovery space.

### **8.2.1 Canonical Form**

```asciidoc
[ uuid, timestamp,
  ["channel-ref", <label>, <channel-uuid>]
]
```

- **`<channel-uuid>`:** Authoritative UUID uniquely identifying the channel.
- **`<label>`:** Informational human-readable channel name, which **MAY** evolve through subsequent additive articulations.

### **8.2.2 Required and Optional Attributes**

A `channel-ref` Artipoint **MUST** include:

- **`cak_kid`:** Identifies the active Channel Access Key (CAK) associated with the channel’s active keyframe epoch, formatted as `ascp:cak:<keyframe-uuid>`. When the channel has no active CAK, `cak_kid` **MUST** be present with an empty string value (`""`).
- **`cak_public_keys`:** Zero or more Ed25519 public JWK objects (conforming to ALSP JWK requirements) representing active or historical CAKs for the channel:
  - When `cak_kid` is non-empty, **exactly one** public key corresponding to `cak_kid` **MUST** be designated as active.
  - When `cak_kid` is empty, no CAK public key is active (though historical keys **MAY** remain present).
  - When the channel has never had a CAK, `cak_public_keys` **MUST** be empty.
  - Additional public keys **MAY** be included to support overlap during CAK rotation.

Optional attributes (such as `declaredIn` or routing hints) **MAY** be included, **MUST NOT** alter discovery or authorization semantics, and **MUST NOT** be required for interoperability.

### **8.2.3 Normative Semantics and Validation**

- Each `channel-ref` declares exactly one channel; discovery state is additive and never removed or overwritten.
- Multiple `channel-ref` entries for the same `<channel-uuid>` **MAY** exist and are interpreted according to canonical ordering and `replaces` rules at Layer-3.
- Channel retirement or deprecation **MUST** be articulated additively while preserving historical discoverability.

A replica validating a `channel-ref` **MUST**:

1. Verify the signature on the containing Articulation Sequence / Channel Envelope under normal ASCP trust rules.
2. Confirm that the author identity is traceable to the organizational RootCA.
3. Confirm that `cak_kid` and `cak_public_keys` are present, well-formed, and consistent in active-key designation.

Failure to validate a `channel-ref` **MUST** prevent discovery and replication admission for that channel.

## **8.3 Encryption, Visibility, and Failure Handling**

Unlike `@bootstrap`, the `@references` channel operates under **normal ASCP channel semantics**: it **MAY** be encrypted and enforce access controls. A replica that cannot decrypt or validate `@references` (via local CAK/CSK state or a Bootstrap Key Package) **MUST** treat discovery as incomplete and **MUST NOT** replicate additional channels.

If a replica encounters invalid, unverifiable, or conflicting `channel-ref` entries, it **MUST** halt discovery processing for the affected entries, preserve previously validated discovery state, and **MUST NOT** attempt local repair; resolution occurs only through subsequent valid articulations in `@references`.

# **9. Genesis Bootstrap (New Organizational Instance)**

Genesis bootstrap creates a **new ASCP organizational instance** from an empty state and occurs **exactly once** per instance.

## **9.1 Genesis Procedure and Completion Criteria**

1. **Generate the RootCA.** Before authoring any bootstrap articulations, the organizational operator **MUST** generate the Bootstrap Trust Anchor (RootCA) scoped exclusively to the instance.
2. **Initialize `@bootstrap`.** Create `@bootstrap` (`ffffffff-ffff-7000-8000-000000000000`) first. Record the `RootCA` Artipoint in a signature-verifiable Articulation Sequence. Then record a signed `channel-ref` identifying `@references` (`ffffffff-ffff-7000-8000-000000000001`) as the authoritative discovery registry. No other trust anchor **MAY** precede the RootCA. Optional external endorsements (PKI, IdP, TSA) **MAY** be attached at genesis. No other channels **MAY** be referenced before `@references` is created.
3. **Initialize `@references`:** Immediately create `@references` (`ffffffff-ffff-7000-8000-000000000001`) containing initial `channel-ref` Artipoints declaring both `@bootstrap` and `@references` itself, establishing a closed, self-describing discovery core.

Genesis bootstrap is complete once the RootCA is recorded in `@bootstrap`, both mandatory channels exist with their required self-consistent declarations, and all bootstrap articulations are signature-verifiable against the RootCA. No replica other than the genesis author **SHOULD** attempt genesis bootstrap for an existing instance.

# **10. Join Bootstrap (Replica Onboarding)**

Join bootstrap transitions a new replica—whether operated by a human or an autonomous agent—from an uninitialized state into an **operationally ready** state by acquiring and validating existing bootstrap state.

## **10.1 Initial Trust Inputs (ITI)**

Before initiating join bootstrap, a replica **MUST** possess an out-of-band Initial Trust Input (ITI) and credentials sufficient for its chosen ALSP authentication mode. Direct Mode accepts an existing identity keypair and certificate or newly generated sovereign credentials. Provisioned Mode uses a recovery keypair. Section 11.1 describes the three first-contact cases. Bootstrap authentication **MUST NOT** depend on prior acquisition of `@bootstrap` content.

Implementations **MUST** explicitly document which ITI model(s) they support:

- **Pinned Trust Anchor (RECOMMENDED):** The replica is provisioned out-of-band with the fingerprint or public key of the organizational RootCA.
- **Invitation Artifact:** The replica is provisioned with a signed bundle, file, or QR artifact identifying the instance and authenticating `@bootstrap` retrieval, verifiable against the RootCA once bootstrap completes.
- **Domain- or PKI-Assisted Discovery:** The replica derives initial endpoint trust via WebPKI or DNS mechanisms, which **MUST NOT** replace the internal RootCA as the authoritative trust root.
- **Trust-On-First-Use (TOFU):** The replica accepts the first encountered RootCA without prior verification. Implementations supporting TOFU **MUST** make this assumption explicit, pin the accepted RootCA, and verify the presented RootCA against the pin on subsequent connections. A mismatch **MUST** fail bootstrap validation.

## **10.2 Join Bootstrap Sequence and Provisional Trust**

Using its ITI, the joining replica executes the following sequence:

1. Establish an authenticated ALSP session with an existing peer.
2. Acquire the complete `@bootstrap` channel.
3. Establish the RootCA using the ITI, validate `@bootstrap`, and verify the serving peer’s eligibility under Section 10.3.
4. Acquire, decrypt (if encrypted), and validate the `@references` channel.
5. Complete deterministic channel discovery.

Until `@bootstrap` validation and RootCA establishment succeed, **all acquired state MUST be treated as provisional and untrusted** and **MUST NOT** be used for governance, authorization, or discovery decisions. If validation fails at any step, the replica **MUST** abort bootstrap and discard or quarantine provisional state. Section 12.2 governs reuse on retry.

Where onboarding introduces new durable identity or certificate state into repository history, the bootstrap-serving replica **MUST NOT** articulate durable repository records until the ALSP session has reached the `AUTHENTICATED` state, and all such articulations remain subject to normal governance authority and trust rules.

## **10.3 Bootstrap-Serving Peer Eligibility**

After authenticating the ALSP session and validating `@bootstrap` against the established RootCA, the joining replica **MUST** verify the serving peer by one of these paths:

1. **RootCA key.** Verify that the public key used to authenticate the peer in this session matches the public key of the validated RootCA.
2. **Identity reference.** Resolve the peer’s asserted ALSP identity reference to its Identity Artipoint UUID. Locate an `identity-ref` for that UUID in validated `@bootstrap`, validate the entry under Section 7.2.2, and verify that its `cert_public_jwk` matches the public key used to authenticate the peer in this session.

If neither path succeeds, the joining replica **MUST** reject the peer and end the attempt. These checks apply to the serving peer. The joiner may present newly generated identity credentials during first contact as described in Section 11.1.

## **10.4 Visibility Seeding and Bootstrap Key Package (BKP)**

When the `@references` channel is encrypted, acquiring it comprises three distinct steps: **replication** (fetching opaque records via ALSP), **decryption** (using bootstrap-scoped key material), and **validation** (verifying decrypted `channel-ref` entries against the RootCA). Possession of encrypted `@references` entries does not constitute channel disclosure.

When `@references` is encrypted, the serving peer **MUST** deliver a joiner-scoped BKP in the `boot_keys_jwe` field of the ALSP `hello` exchange, JWE-wrapped for the joiner as specified by ALSP. The BKP **MUST** contain the keys needed to decrypt the retained `@references` history required for discovery. The joiner **MUST** validate `@bootstrap` and verify the serving peer under Section 10.3 before using the BKP for discovery.

### **10.4.1 BKP Constraints and Payload Schema**

A BKP is an ephemeral, out-of-band visibility artifact not recorded in any Channel Log. It:

- **MUST** be scoped exclusively to `@references`,
- **MUST NOT** grant visibility to any other channel or function as a general key distribution mechanism,
- **MUST NOT** be persisted as a long-lived credential, and
- **MUST** be discarded when the replica transitions to `DISCOVERED`.

Extracted Channel key material becomes protected local state. Subsequent channel access follows normal governance and Channel Keyframe provisioning.

The decrypted BKP payload **MUST** be a JSON object with the following schema:

```json
{
  "type": "bootstrap-key-package",
  "version": "1.0",
  "scope": "ascp:channel:@references",
  "keys": [
    <channel-key-envelope>, <channel-key-envelope>
  ],
  "ordering": "oldest-first",
  "active_index": 1
}
```

- **`type`:** **MUST** be `"bootstrap-key-package"`.
- **`version`:** **MUST** be `"1.0"`.
- **`scope`:** **MUST** be `"ascp:channel:@references"`.
- **`keys`:** A nonempty array of plaintext Channel Key Envelopes (CKEs) conforming to *ASCP Trust and Identity Architecture §8.3.1*, in the epoch order specified in Section 10.4.2.
- **`ordering`:** **MUST** be the literal string `"oldest-first"`.
- **`active_index`:** **MUST** be an integer in the range `0 <= active_index < keys.length` identifying the active epoch. Senders **SHOULD** use this epoch when encrypting new `@references` entries with bootstrap key identifiers.

### **10.4.2 Bootstrap Key Identifiers and Rotation**

Within an organizational instance, position 0 identifies the first `@references` bootstrap key epoch. Producers **MUST** append one entry for each new bootstrap key epoch in canonical Keyframe history order. Every later BKP for the instance, including one supplied by another serving peer, **MUST** preserve the epoch and decryption key at each assigned position. Producers **MUST NOT** remove a position, shift entries, or reuse an index for a different epoch.

An encrypted `@references` entry using a bootstrap key **MUST** identify it as `ascp:bkp:<index>`. The joining replica selects `keys[index]`, extracts its `aes_key_jwk`, and uses that key to decrypt the entry. For example, after a rotation from A to B, a BKP contains `[A, B]` with `active_index = 1`. Earlier entries identifying `ascp:bkp:0` still select A.

If an entry identifies an index beyond the end of the array, the joining replica **MUST** obtain a fresh BKP through an authenticated ALSP bootstrap session and verify the serving peer before use. If the refreshed package still lacks the key, or decryption with the selected key fails, discovery remains incomplete. The replica **MUST NOT** infer discovery state from the entry and **MUST** remain `BOOTSTRAPPED` while its validated bootstrap trust remains intact.

# **11. Bootstrap Over ALSP**

Bootstrap imposes strict replication ordering and gating over ALSP without modifying ALSP wire formats or invariants.

## **11.1 First-Contact ALSP Authentication Patterns**

Prior to replicating `@bootstrap`, a joining replica **MUST** establish an authenticated ALSP session using one of the following patterns:

| Pattern | Initial credential presented by joiner | Additional evidence during ALSP | Session status after ALSP authentication | Durable identity source / binding path |
| :--- | :--- | :--- | :--- | :--- |
| **Provisioned Mode** | Self-generated recovery key in `recovery_cert` | `recovery_envelope` returned by server in `auth_challenge` | Provisional authenticated session until ALSP reaches `AUTHENTICATED` under the provisioned identity | Server-provisioned identity keypair and `identity_cert_kid`, followed by bootstrap-serving-side articulation of any required durable identity state and normal trust validation |
| **Direct Mode, known certificate** | Existing identity keypair and `identity_cert` | `kid` and required ALSP authentication materials | Authenticated session; provisional for bootstrap until Section 10 completes | Existing identity certificate known to serving replica and validated in bootstrap context |
| **Direct Mode, new sovereign certificate** | Newly generated self-signed `identity_cert` and private key | Challenge Flow with `ICB` in `hello.user_auth` when prior `kid` resolution is unavailable | Provisional authenticated session until ALSP reaches `AUTHENTICATED` after `ICB` validation and `hello` exchange | Later bootstrap-serving-side articulation using the client-presented certificate UUID, subject to governance and trust rules |

## **11.2 Replication Gating Sequence**

1. **Replicate `@bootstrap` First:** `@bootstrap` **MUST** be the first channel replicated. No other channels **MAY** be requested or interpreted during this phase.
2. **Validation Gate:** Once `@bootstrap` is acquired and the RootCA is established, the replica **MUST** validate `@bootstrap` contents and verify serving-peer eligibility under Section 10.3. Failure **MUST** abort bootstrap.
3. **Replicate `@references`:** After passing the validation gate, the replica replicates `@references`, decrypts it (using its BKP if encrypted), and validates all `channel-ref` entries. No other channels **MAY** be replicated until discovery completes.
4. **Transition to Normal Replication:** Once `@bootstrap` and `@references` are validated and discovery completes, bootstrap sequencing constraints lift and normal ALSP replication proceeds per channel authorization.

If any step fails, the replica **MUST** abort bootstrap and discard or quarantine unvalidated state before retrying under Section 12.2.

# **12. Bootstrap State Machine**

Every ASCP replica **MUST** occupy exactly one of the following monotonic states during initialization:

```text
  UNINITIALIZED ──(acquire & validate @bootstrap / RootCA)──▶ BOOTSTRAPPED
                                                                   │
                                        (acquire, decrypt & validate @references)
                                                                   ▼
       OPERATIONAL ◀──(discovery complete & readiness met)─── DISCOVERED
```

## **12.1 States and Transitions**

1. **`UNINITIALIZED`:** No organizational trust anchor or validated bootstrap channels exist. The replica **MUST NOT** interpret ASCP coordination artifacts.
   - **Transition `UNINITIALIZED → BOOTSTRAPPED`:** Occurs when an authenticated ALSP session is established, `@bootstrap` is acquired, the RootCA is established and validated, and the serving peer is verified under Section 10.3.
2. **`BOOTSTRAPPED`:** The RootCA is established. The replica **MAY** replicate `@references`, but **MUST NOT** replicate any other channels.
   - **Transition `BOOTSTRAPPED → DISCOVERED`:** Occurs when `@references` is acquired, decrypted (if encrypted), and all `channel-ref` Artipoints are validated against the RootCA. If discovery fails or is incomplete, the replica **MUST** remain in `BOOTSTRAPPED`. On transition to `DISCOVERED`, it **MUST** discard the BKP as specified in Section 10.4.1.
3. **`DISCOVERED`:** The deterministic channel discovery set is constructed and all mandatory bootstrap invariants are satisfied.
   - **Transition `DISCOVERED → OPERATIONAL`:** Occurs once all readiness criteria in Section 6 are met.
4. **`OPERATIONAL`:** Bootstrap is complete; normal authorized channel replication and coordination proceed without bootstrap restrictions.

## **12.2 Failure and Recovery Invariants**

- A failed attempt **MUST NOT** advance the replica’s state. A failed RootCA or serving-peer check prevents transition to `BOOTSTRAPPED` for that attempt. If discovery fails after bootstrap trust has been validated, the replica remains `BOOTSTRAPPED` and may retry using its previously validated `@bootstrap` state while that trust remains valid. Partial or quarantined material **MUST** be revalidated before use.
- Replicas **MAY** re-enter the bootstrap state machine upon loss of local trust/key state, corruption, or administrative reset, revalidating all bootstrap gates before returning to `OPERATIONAL`.
- A replica **MUST NOT** enter `OPERATIONAL` without passing through `BOOTSTRAPPED` and `DISCOVERED`, **MUST NOT** interpret `@references` before establishing the RootCA, and **MUST NOT** replicate non-bootstrap channels prior to `OPERATIONAL`.

# **13. Security Considerations**

Bootstrap operates in an adversarial network where messages may be observed, delayed, replayed, or served by malicious peers. Security focuses on preventing false trust establishment and ensuring deterministic discovery:

- **Trust Anchor Integrity:** Accepting a forged RootCA invalidates all subsequent trust conclusions. Deployments **SHOULD** use pinned trust anchors or signed invitation artifacts rather than TOFU; TOFU leaves the first connection exposed to substitution. Section 10.1 specifies pin verification on subsequent connections.
- **`@bootstrap` Exposure:** Because `@bootstrap` is unencrypted and readable prior to full authorization, implementations **MUST** enforce ALSP session authentication, verify all envelope signatures against the RootCA, and strictly exclude sensitive coordination data or keys from `@bootstrap`.
- **Transport vs. Instance Trust:** TLS 1.3 protects network transit against passive observation and active MITM attacks, but TLS authentication **MUST NOT** be treated as establishing ASCP instance trust or bootstrap eligibility.
- **Replay and Substitution Resistance:** ALSP session nonces and timestamp freshness prevent replay of bootstrap exchanges, while RootCA signature verification prevents compromised relays from injecting forged `identity-ref` or `channel-ref` records.
- **Divergent Bootstrap Views:** Replicas do not automatically reconcile conflicting bootstrap histories; artifacts that fail validation against the established RootCA **MUST** be rejected, leaving administrative recovery (re-provisioning or replica reset) to operators.
- **Additive Remediation:** Compromised bootstrap keys or anchors are never destructively erased; remediation occurs via additive, auditable articulations so historical verifiability remains intact.

# **14. Operational Considerations (Non-Normative)**

- **Key Rotation:** Because RootCAs and bootstrap artifacts are append-only, key rotations introduce new records rather than overwriting old ones. Joining replicas replay the full history deterministically; existing replicas do not need to re-bootstrap unless local state is lost.
- **Multi-Server & Offline Onboarding:** Replicas can relay bootstrap logs. To serve a join, a peer must satisfy Section 10.3 and supply a BKP when `@references` is encrypted. In air-gapped or intermittent environments, `@bootstrap` and invitation artifacts can be imported via removable media before network discovery completes.
- **Local State Protection:** Cached bootstrap state and extracted BKP/CKE keys should be stored in protected local storage; loss of cached keys does not corrupt log integrity, though re-running join bootstrap may be required to restore decryption capability.

# **15. Out of Scope**

This specification intentionally excludes:

- cryptographic primitives, KDF parameters, and signature/encryption algorithms (defined in *ASCP Trust and Identity Architecture* and *ASCP Channels*),
- identity validation rules, governance policies, and membership semantics (defined in *Trust & Identity* and *Governance*),
- ALSP wire framing, CBOR/DPB encodings, and Lamport ordering mechanics (defined in *ALSP*), and
- cross-organizational federation or application-level view semantics.

# **16. IANA Considerations**

This document makes no requests of IANA and defines no protocol registries or MIME types.

# **17. References**

## **17.1 Normative References**

- **RFC 2119:** *Key words for use in RFCs to Indicate Requirement Levels.*
- **RFC 8174:** *Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words.*
- **ASCP Trust and Identity Architecture:** Defines cryptographic identity constructs, trust anchors, certificate semantics, and validation rules used during bootstrap.
- **ASCP LogSync Protocol (ALSP):** Defines authenticated session establishment, log replication, ordering, and replay protection mechanisms used during bootstrap.

## **17.2 Informative References**

- **ASCP Channels Specification:** Defines channel membership, encryption, and distribution semantics applied after bootstrap.
- **Agents Shared Cognition Protocol (ASCP) Core Specification:** Describes the overall ASCP architecture and layer model.

# **Appendix A — Bootstrap Design Rationale (Informative)**

## **A.1 Separation of Authentication, Authorization, and Visibility**

ASCP decouples three axes that traditional systems conflate:

- **Authentication** establishes cryptographic authorship (*Who signed this sequence?*).
- **Authorization** determines semantic effect (*Did the author hold governance authority in this scope?*), evaluated declaratively over immutable history.
- **Visibility** enforces cryptographic disclosure (*Who holds epoch keys to decrypt the payload?*).

Because these axes are independent, authenticated statements are recorded immutably even if unauthorized or visible only to a subset of participants, preserving complete auditability over time.

## **A.2 Visibility as a Cryptographic Boundary**

Possession of encrypted Channel Log entries does not grant semantic disclosure. Separating Layer-0 replication admission (CAKs) from Layer-1 payload decryption (Channel AES keys) enables untrusted or semi-trusted relays, mirrors, and backup replicas to synchronize logs without reading plaintext coordination state.

## **A.3 Scoped Bootstrap Asymmetry and Progressive Trust**

Deriving all trust and discovery from immutable logs creates a circular dependency at first contact. ASCP resolves this with a minimal, auditable asymmetry:

1. An unencrypted `@bootstrap` channel anchors the RootCA and points to `@references` without exposing organizational membership or channel keys.
2. When `@references` is encrypted, a one-time, joiner-scoped **Bootstrap Key Package (BKP)** is delivered over the authenticated ALSP `hello` exchange to unlock discovery.
3. Once discovery completes, the BKP is discarded and all subsequent access operates symmetrically under normal governance and Keyframe provisioning.

Because trust is evaluated at **log-time** rather than join-time, identities and endorsements can evolve progressively—from local-first sovereign keys to organizationally endorsed credentials—without invalidating historical signatures.