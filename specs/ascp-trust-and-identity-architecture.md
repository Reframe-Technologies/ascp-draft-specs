# **ASCP Trust and Identity Architecture**

**A Log-Anchored Approach to Distributed Trust**

**Public Comment Draft -** *Request for community review and collaboration*

Version: 0.61 — Informational (Pre-RFC Working Draft)
December 2026

**Editors:** Jeffrey Szczepanski, Reframe Technologies, Inc.; contributors

# **1. Status of This Document**

This document is part of the **Agents Shared Cognition Protocol (ASCP) specification suite** and defines the **Trust and Identity Architecture** for ASCP. It is published as an **Informational, pre-RFC working draft** for early technical review and experimentation.

This document has not been reviewed by the IETF and has no formal standing within the IETF standards process. Implementations based on this document **MUST be considered experimental** and subject to change.

The key words **"MUST"**, **"MUST NOT"**, **"SHOULD"**, **"SHOULD NOT"**, and **"MAY"** in this document are to be interpreted as described in RFC 2119 and RFC 8174. In this draft, these terms describe the authors' intended normative behavior for interoperable ASCP implementations but do not yet constitute stable, standards-track requirements.

Feedback from protocol designers, implementers, cryptographers, and distributed systems researchers is explicitly solicited to inform subsequent revisions.

# **2. Abstract**

This document specifies the **Trust and Identity Architecture** for the **Agents Shared Cognition Protocol (ASCP)**. It defines a **log-anchored, replica-local, deterministically evaluable** trust model in which verifiers derive trust state by replaying immutable, append-only **Coordination Log** history under replica-local policy.

In ASCP, identities, certificates, endorsements, key-binding events, and recovery artifacts are recorded as cryptographically verifiable log entries, enabling durable authorship verification, offline replayability, and historical trust reconstruction without runtime dependence on external infrastructure. This specification normatively defines the Layer-3 security constructs (**Identity**, **Certificate**, **Keyframe**, and **RootCA** Artipoints) and evidence/key-distribution structures (**Identity Claim Bundles**, **Recovery Envelopes**, and **Channel Key Envelopes**), while separating authentication and provenance from authorization and governance.

# **3. Introduction**

This specification defines how participants—humans, agents, and system components—are identified and how cryptographic provenance is evaluated over time in ASCP. ASCP separates **signature integrity validation** performed by the **Channel Codec (Layer-1)** from **authorship attribution and trust interpretation** performed by **Layer-3**, yielding deterministic **log-time** provenance derived from recorded evidence.

In ASCP, **identity is provenance**, not permission. Cryptographic identity establishes *who authored a statement* and *which key material was bound to that identity at the relevant log-time*. Whether a statement is authorized, accepted, or acted upon is determined by governance rules in companion specifications.

## **3.1 Design Goals**

- **Durable identity** across key rotation and device migration.
- **Cryptographic provenance** via immutable recording of authorship, bindings, and attestations in ASCP logs.
- **Deterministic evaluation** over historical log state (“log-time trust”).
- **Extensibility** through endorsements that admit new attestation mechanisms without changing core semantics.
- **Optional external anchoring** to enterprise PKI, OIDC, DIDs, and RFC 3161 timestamping authorities without introducing hard runtime dependencies.
- **Recovery continuity** supporting device migration while preserving confidentiality.

## **3.2 Scope and Layer Boundaries**

ASCP separates responsibilities across layers:

- **Layer-3 (this document):** Defines the semantic meaning and deterministic evaluation rules for trust constructs (`Identity`, `Certificate`, `RootCA`, `Keyframe`, endorsements, and recovery).
- **Layer-2 (Artipoint Grammar):** Defines the canonical syntax and serialization of statements without assigning trust semantics.
- **Layer-1 (Channels / Channel Envelope Codec):** Applies cryptographic signing and optional encryption using Layer-3–derived consequences, without interpreting trust or governance semantics.
- **Layer-0 (ALSP):** Replicates Channel Logs and provides authenticated session transport without interpreting payload semantics.

This document does **not** define governance rules, access-control evaluation, Layer-1 JOSE envelope formats, ALSP replication mechanics, or bootstrap discovery ordering (see the respective companion specifications).

# **4. Terminology**

Terminology follows the **ASCP Terminology Primer**. Unless explicitly stated otherwise, definitions in this section are **informational**; normative requirements appear in Sections 5.4 and 7–13.

### **Artipoint**

A **conceptual, immutable unit of articulated meaning** in the ASCP semantic model (Layer-3). An Artipoint is independent of serialization, signature, or transport; it is *represented* at Layer-2 as an **Artipoint Expression** and *persisted* in a **Channel Log** as a signed **Artipoint Record**. Subsequent sections use *Artipoint* to refer to the semantic construct unless explicitly referencing expressions or records.

### **Artipoint Expression / Articulation Statement / Articulation Sequence**

Layer-2 syntactic forms defined by the **ASCP Artipoint Grammar**: an **Artipoint Expression** encodes a single Artipoint; an **Articulation Statement** introduces, relates, or annotates Artipoints; an **Articulation Sequence** is an ordered batch of statements sharing authorship and signed as a single unit inside a **Channel Envelope**.

### **Addressing Construct (Artipoints)**

Layer-3 semantic Artipoints whose primary role is to identify *who* participates in coordination and provide stable references over time (specifically `Identity` Artipoints, and `Group` Artipoints in the Governance specification).

### **Security Construct (Artipoints)**

Layer-3 semantic Artipoints that establish cryptographic material, provenance evidence, trust anchors, or security-relevant epoch state (`Certificate`, `RootCA`, and `Keyframe` Artipoints).

### **Identity Artipoint**

An **Addressing Construct** declaring a participant—human, agent, or system component. An Identity Artipoint holds **no cryptographic key material**; Certificate Artipoints bind keys to it via `supports`.

### **Certificate Artipoint**

A **Security Construct** publishing a JWK-encoded **public cryptographic key** alongside its declared cryptographic purposes (`purpose::*`), optional external endorsements (`endorsement::*`), and optional `recovery_envelope`.

### **RootCA Artipoint**

A distinguished Security Construct serving as the **root trust anchor** for an ASCP organizational instance, introduced during bootstrap to anchor certificate acceptance and onboarding provenance.

### **Keyframe Artipoint**

A Security Construct defining a **cryptographic epoch** for an ASCP Channel, carrying epoch profile configuration, optional CAK public key material, and per-recipient wrapped key envelopes (`envelope::recipients`).

### **Log-Anchored Trust (“Log-Time Trust”)**

An evaluation model in which all trust conclusions derive from immutable, signature-verified log entries plus explicitly configured replica-local policy—evaluated against the log state at the time of articulation rather than live external lookups.

### **Endorsement**

An immutable annotation (`endorsement::*`) attached to a Certificate or Identity Artipoint recording **externally verifiable evidence** (such as PKI signatures, OIDC Identity Claim Bundles, DID assertions, or RFC 3161 timestamps). Endorsements strengthen provenance without altering identity semantics or conferring governance authority.

### **Purpose Attribute**

A first-party declaration (`purpose::assert`, `purpose::auth`, `purpose::keyAgreement`) specifying the permitted cryptographic uses of a Certificate Artipoint's key.

### **Author / Sender / Recipient Roles**

ASCP separates three distinct roles:

- **Author:** The Layer-3 participant identity to which an Articulation Sequence is attributed via a signing key bound to that identity at log-time.
- **Sender:** The operational actor that constructs and submits a Channel Envelope to Layer-0 (ALSP); may be the Author or a delegated service.
- **Recipient:** An identity included in a Keyframe’s evaluated **Recipient Set** for which a decryptable **Channel Key Envelope (CKE)** is issued.

### **Channel Access Key (CAK)**

A replication credential enforced exclusively at Layer-0 (ALSP) to authorize log synchronization via Channel Access Proofs. The CAK grants neither payload decryption rights nor authorship authority.

### **JOSE Structures, PKI, and Time-Stamping Authorities (TSA)**

ASCP uses standard JOSE containers (**JWE**, **JWK**, **JWS**, **JWT**) for key representation and cryptographic envelopes, and optionally anchors provenance to external **Public Key Infrastructures (PKI)** or RFC 3161 **Time-Stamping Authorities (TSAs)** without introducing runtime dependencies.

# **5. ASCP Trust Architecture Overview**

ASCP replaces real-time online validation and mutable authority with **durable, replayable trust grounded in immutable history**.

## **5.1 Log-Anchored Trust Principles (Informative)**

1. **Immutable provenance:** Trust-relevant events (`Identity` declarations, `Certificate` `supports` / `replaces` bindings, endorsements, and `Keyframe` transitions) are committed to append-only logs and evaluated as recorded rather than under mutable present-day external state.
2. **Replica-local validation:** Each replica evaluates trust deterministically from its replicated log history and locally configured trust policy, enabling offline verification without continuous connectivity to external CAs or identity providers.
3. **Optional external anchoring:** External systems (PKI, OIDC IdPs, DIDs, TSAs) contribute immutable endorsement evidence at articulation time without becoming runtime availability dependencies.

## **5.2 Replica-Local Evaluation Invariants (Normative)**

Implementations **MUST** support local-first operation in which envelope arrival order, partial replication state, and multi-writer convergence behavior do not alter Layer-3 interpretation rules:

- Layer-1 envelope processing **MUST** be atomic per envelope and **MUST NOT** depend on global ordering or replica convergence state.
- Layer-3 trust evaluation **MUST** be a deterministic function of the articulated history available to the replica and its explicitly configured local policy inputs.
- Once two replicas possess identical articulated history for a given scope, they **MUST** derive equivalent trust results under equivalent policy inputs.

## **5.3 Non-Goals and Security Properties (Informative)**

ASCP does not rely on global transparency logs or Merkle consistency proofs for trust semantics; any hash chains or Merkle summaries used at Layer-0 serve strictly as synchronization optimizations. By grounding evaluation in signed log history, ASCP provides **verifiable provenance**, **replay robustness** against shifting external state, and **offline-capable verification**.

# **6. ASCP Identity Model Overview**

This informative section outlines how identities, keys, certificates, and trust anchors relate before Section 7 defines their normative schemas.

## **6.1 Separation of Identity, Keys, Certificates, and Trust Anchors**

ASCP decouples identity concerns into distinct immutable Artipoints:

- **Identity Artipoints** provide stable, long-lived participant identifiers containing **no cryptographic keys**.
- **Certificate Artipoints** publish operational public keys and bind to an Identity Artipoint via `supports` (and rotate via `replaces`), allowing keys to change without disrupting participant identity or historical attribution.
- **RootCA Artipoints** establish the instance trust anchor introduced during bootstrap.
- **Endorsements** attach external attestations without altering identity or governance meaning.

This uniform model applies identically to human users, autonomous agents, and system components.

### **6.1.1 Where Trust and Identity Material Lives (Quick Mapping)**

| **Construct**             | **Role in the model**                                                            | **Primary contents / bindings**                                                                                                            | **How other constructs reference it**                                                                                                                   |
| ------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identity Artipoint**    | Durable addressing reference for a participant (human/agent/system)              | **No key material.** Certificate bindings are expressed by incoming `supports` relations from Certificate Artipoints.                       | Referenced as the **Author** of Artipoint Records; referenced by Keyframe `envelope::recipients` values using the recipient Identity Artipoint UUID.      |
| **Certificate Artipoint** | Publishes operational cryptography and cryptographic intent                      | **JWK public key** (payload), declared `purpose::*`, optional `endorsement::*`, optional `recovery_envelope`.                              | References Identity Artipoints using `supports`; references older certificates via `replaces`; referenced by JOSE headers (e.g., `kid`) for key lookup. |
| **Keyframe Artipoint**    | Defines a channel cryptographic epoch and distributes per-recipient key material | **MAY** carry CAK public JWK material in its payload and carries recipient state as `envelope::recipients` values.                         | Binds to Channels via `supports`; evaluated at Layer-3 to derive active and historical keyframe state and provision cryptographic consequences to lower layers. |
| **RootCA Artipoint**      | Instance trust anchor                                                            | Distinguished certificate-like Security Construct that anchors certificate acceptance and onboarding provenance for the ASCP instance.     | Introduced via bootstrap history; used as the trust root for instance-level verification and optional external anchoring evidence.                      |

## **6.2 Identity Trust Provenance (Normative)**

An Identity Artipoint is not trusted solely by virtue of syntactic validity or presence in Coordination Log history. A verifier **MUST** treat an Identity Artipoint as trusted for ASCP trust evaluation only when its repository recognition is supported by provenance directly or indirectly anchored to the instance **RootCA**:

- direct RootCA-authored trust-establishing material, or
- trust-establishing material authored under delegated bootstrap authority whose chain of authority is RootCA-traceable (such as a validated `identity-ref` Artipoint recorded in `@bootstrap` per **ASCP Bootstrap Process and Channel Discovery**).

An Identity Artipoint lacking RootCA-anchored provenance **MAY** be retained as observed history, but verifiers **MUST NOT** treat it as a trusted participant identity for certificate issuance, authorship attribution, or trust conclusions until required provenance is established. Governance specifications **MAY** impose additional rules on whether identity material is operative or publishable within a repository.

## **6.3 Certificate Lifecycle (Informative)**

1. **Key generation:** A participant generates a keypair locally or in secure hardware.
2. **Certificate publication:** The public key is published in a Certificate Artipoint with declared `purpose::*` attributes and optional endorsements or recovery material.
3. **Identity binding:** The Certificate Artipoint articulates `supports {identity}`, becoming effective once issuance provenance and subject Proof of Possession (Section 7.1.5) are satisfied.
4. **Rotation & Recovery:** Newer Certificate Artipoints supersede older ones via `replaces` while historical signatures remain valid under log-time evaluation; optional `recovery_envelope` attributes support device migration.

In a common local-first deployment model, participants generate keys locally and store private keys in platform secure storage, optionally layering RootCA endorsements or external attestations for organizational assurance (see Appendix B).

# 7. Security Construct Artipoints

This section defines the **normative Security Construct Artipoints** used by ASCP. All constructs below are **Layer-3 semantic constructs** represented using the Layer-2 Artipoint Grammar and persisted as immutable Artipoint Records.

All Security Construct Artipoints share four common requirements:

1. They **MUST** be immutable Artipoints conforming to the ASCP Artipoint Grammar.
2. They **MUST** be sufficient for deterministic reconstruction of trust state at any historical log-time.
3. They **MUST** be self-contained, with all cryptographic material embedded or resolvable via immutable log references.
4. They **MUST NOT** encode governance semantics or authorization rules except where explicitly defined by **ASCP Governance and Access Control**.

## 7.1 Identity Artipoint (Normative)

### 7.1.1 Definition and Purpose

An **Identity Artipoint** declares the existence of a participant—human, autonomous agent, or system component—and provides a durable addressing reference (its UUID) used throughout ASCP. It contains **no cryptographic key material** and grants no authorization; cryptographic keys bind to it via Certificate Artipoints.

### 7.1.2 Canonical Form and Field Requirements

```c
[uuid, timestamp,
  [identity, <label>, <payload>]
]
```

- **type**: **MUST** be `identity`
- **label**: **MAY** be empty; **SHOULD** be human-readable
- **payload**: **MUST** be present; **MAY** be a URI or descriptive string

### 7.1.3 Trust Status and Optional Attributes

An Identity Artipoint is trusted for ASCP trust evaluation only when the verifier establishes RootCA-anchored provenance per Section 6.2. Absent such provenance, implementations **MUST NOT** treat the identity as a trusted issuer or participant identity, except where a companion specification explicitly defines a provisional bootstrap-phase exception.

Optional informational attributes include `type` (`"human" | "agent" | "system"`) and `org`.

### 7.1.4 Key Binding and Rotation

- `certificate supports {identity}` binds a certificate to an identity.
- `new-certificate replaces {old-certificate}` expresses certificate supersession lineage.

Historical relationships remain valid for log-time verification.

### 7.1.5 Proof of Possession for Certificate-to-Identity Bindings

Certificate issuance provenance and subject key control are distinct requirements. For a Certificate Artipoint to be accepted as bound to an Identity Artipoint, a verifier **MUST** establish both:

1. **Issuance provenance:** The Certificate Artipoint was authored by the RootCA or by a trusted identity whose authority to publish certificate material is RootCA-traceable under this specification and companion bootstrap rules.
2. **Subject Proof of Possession (PoP):** The supported Identity demonstrates control of the private key corresponding to the Certificate Artipoint's published JWK at log-time.

If a Certificate Artipoint is authored by an identity other than the Identity Artipoint it `supports`, verifiers **MUST NOT** treat the `supports` relationship as effective until a valid PoP Assertion is observed at log-time. Direct authorship of the Certificate Artipoint by the supported Identity satisfies PoP only if that identity is already trusted to publish the certificate under RootCA-anchored provenance.

A binding Identity minimally demonstrates PoP by authoring at least one **PoP Assertion** that:

1. is an **Artipoint annotation expression** targeting the Certificate Artipoint,
2. is signed using the private key corresponding to the Certificate Artipoint’s published JWK, and
3. unambiguously binds the signing act to that specific Certificate Artipoint (satisfied by the annotation target reference; implementations **MAY** additionally include an explicit `kid` or JWK thumbprint reference).

Verifiers **MUST** treat `supports` as **pending** (ineffective) until the log position at which a valid PoP Assertion exists. Instance policy **MAY** require stronger PoP, such as a self-signed certificate thumbprint assertion or an **Identity Claim Bundle (ICB)**.

## 7.2 Certificate Artipoint (Normative)

### 7.2.1 Definition and Purpose

A **Certificate Artipoint** publishes a public cryptographic key and declares its cryptographic purposes, endorsements, and optional recovery material for authorship signing, authentication, and key agreement.

### 7.2.2 Canonical Form and Field Requirements

```c
[uuid, timestamp,
  [certificate, <label>, json:{ <JWK> }]
]
```

- **type**: **MUST** be `certificate`
- **label**: **MAY** be empty
- **payload**: **MUST** contain a valid RFC 7517 JWK

The `author` of a Certificate Artipoint **MUST** be either the RootCA UUID or a trusted Identity Artipoint UUID whose authority to publish the certificate is RootCA-traceable.

### 7.2.3 Purpose, Binding, Endorsements, and Recovery

- **Purposes:** Certificates **MAY** declare one or more `purpose::*` attributes; a key **MUST NOT** be used for an undeclared purpose.
- **Identity Binding:** `certificate supports {identity}` becomes effective only when both issuance provenance and Subject PoP (Section 7.1.5) hold at log-time. Until then, the binding is pending and **MUST NOT** be used for authorship attribution, authentication acceptance, or key agreement. JOSE `kid` values are Layer-1 key-selection metadata per **ASCP Channels §6.4** and do not establish identity binding.
- **Endorsements & Recovery:** Certificates **MAY** carry `endorsement::*` attributes for external attestations and `recovery_envelope` attributes for key recovery.

## 7.3 RootCA Artipoint (Normative)

### 7.3.1 Definition, Canonical Form, and Rotation

A **RootCA Artipoint** is a distinguished Security Construct serving as the root trust anchor for an ASCP organizational instance. It holds key material, may sign Artipoints directly, and requires no Identity Artipoint pointing to it.

```c
[uuid, timestamp,
  [rootca, "Root Certificate", json:{ <JWK> }]
]
```

- **type**: **MUST** be `rootca`
- **label**: **MUST** be `"Root Certificate"`
- **payload**: **MUST** contain a valid JWK

RootCA Artipoints **SHOULD** include external endorsements (PKI, TSA, DID). RootCAs are never destructively revoked; supersession occurs by introducing a new `RootCA` Artipoint cross-endorsed by the previous root, preserving historical signature validity.

## 7.4 Keyframe Artipoint (Normative)

### 7.4.1 Definition and Canonical Form

A **Keyframe Artipoint** defines a cryptographic epoch for an ASCP Channel, binding via `supports`:

```c
[uuid, timestamp,
  [keyframe, <label>, <urn>] supports {channel-uuid}
]
```

### 7.4.2 Required Attributes and Payload

- **Required attribute:** `crypto_profile` (Section 8.5).
- **Payload:** **MAY** be empty (indicating no Channel Access Key). When carrying a CAK, the payload **MUST** contain a valid public JWK for that CAK; its key identifier is derived as `ascp:cak:<keyframe-uuid>` and **MUST NOT** be articulated as an attribute.

### 7.4.3 Recipient Attributes and Validation

Keyframes express per-recipient state using `envelope::recipients`:

```asciidoc
envelope::recipients + "<recipient-identity-uuid>"
envelope::recipients + "<recipient-identity-uuid>|<JWE compact serialization>"
```

When present, the prefix before `|` **MUST** be the canonical UUID of the recipient Identity Artipoint, and the suffix after `|` **MUST** be a JOSE JWE compact serialization carrying the recipient's **Channel Key Envelope (CKE)**. While `+`, `:=`, and `-` are syntactically valid, recipient removal for channel evolution **SHOULD** occur via Keyframe rotation rather than subtraction.

If the Keyframe payload carries a CAK public JWK, every effective `envelope::recipients` entry **MUST** include a JWE suffix; if the payload is empty, entries **MAY** omit the JWE. Keyframe Artipoints **MUST NOT** articulate `payload_cipher`, `message_signing`, `channel_access_alg`, `cak_kid`, or `cak_public_jwk` as attributes.

Verifiers **MUST** ensure that recipient envelopes target valid recipients whose active certificates declare `purpose::keyAgreement`, and evaluate Keyframes under the non-retroactive lifecycle rules in Section 10.

# **8. Security Construct Attributes**

This section defines the normative attribute families used by Security Construct Artipoints: `endorsement::*`, `purpose::*`, `envelope::*`, `recovery_envelope`, and `crypto_profile`.

## **8.1 Endorsement Attribute Family**

An **endorsement attribute** attaches externally verifiable evidence (PKI, OIDC, DID, or TSA) to a `Certificate` or `Identity` Artipoint. Endorsements record verifiable *evidence*—not truth—and **MUST NOT** revoke certificate semantics, grant governance authority, or alter identity meaning.

ASCP distinguishes raw **attestations** (factual claims) from **endorsements** (cryptographically verifiable bindings of an attestation to an Artipoint at a specific time), expressed as:

```json
( endorsement::<mechanism> + json:{ ... } )
```

### **8.1.1 Endorsement Schema (Normative)**

All endorsement values **MUST** conform to this JSON structure (using plain JSON and JOSE evidence; JSON-LD and W3C VC processing rules do not apply):

```json
{
  "schema": "ascp.endorsement.v1",
  "subject": "cert" | "identity",
  "attestation": "<attestation-type>",
  "thumbprint": "sha256:<hex>",
  "issuer": {
    "mechanism": "<method>",
    "hint": "<display-string>"
  },
  "evidence": { ...mechanism-specific fields... },
  "issued_at": "<ISO-8601 UTC timestamp>",
  "tsa": {
    "tst": "<base64-der-TST>",
    "tsa_name": "<string>"
  }
}
```

- **Required fields:** `schema`, `attestation`, `thumbprint` (**MUST** equal the RFC 7638 JWK thumbprint of the endorsed key), `issuer.mechanism`, `issued_at`, `evidence`.
- **Optional fields:** `subject`, `issuer.hint`, `tsa`.

### **8.1.2 Attestation Types and Mechanisms (Normative)**

| **Type**      | **Meaning**                                         | **Mechanisms**            |
| ------------- | --------------------------------------------------- | ------------------------- |
| fingerprint   | Endorser vouches for correctness of key fingerprint | jws-x5c, jws-kid, did-jws |
| issuance-time | Endorser vouches key existed at or before time T    | tsa-rfc3161               |
| id-binding    | Endorser binds key to an external identifier        | oidc-icb, did-jws         |

Defined mechanisms: `jws-x5c` (X.509 PKI chain), `jws-kid` (ASCP-internal certificate endorsement), `oidc-icb` (Identity Claim Bundle), `did-jws` (DID controller signature), and `tsa-rfc3161` (RFC 3161 Time-Stamp Token). Unknown mechanisms **MUST** be preserved and **MAY** be ignored.

### **8.1.3 Endorsement Validation Rules (Normative)**

A verifier **MUST**:

1. Verify `thumbprint` equals the endorsed key’s RFC 7638 thumbprint.
2. Validate mechanism-specific evidence under the trust state at `issued_at`.
3. Record the result as *valid*, *invalid*, or *indeterminate* without altering Identity or Certificate semantics.

## **8.2 Purpose Attribute Family**

Purpose attributes declare **first-party cryptographic intent** (`( purpose::<type> + "jwk#<thumbprint>" )`) without granting governance authority:

| **Purpose**           | **Meaning**                           | **Required For**                |
| --------------------- | ------------------------------------- | ------------------------------- |
| purpose::assert       | Artipoint authorship and endorsements | All signed Articulation Sequences |
| purpose::auth         | Session authentication                | ALSP and channel authentication |
| purpose::keyAgreement | Key agreement and encryption          | Keyframe and recovery envelopes |

A key **MUST NOT** be used for any cryptographic operation unless the corresponding `purpose::*` attribute is present and matches the key's thumbprint. Layer-1 Channel Codecs rely exclusively on evaluated consequences provisioned by Layer-3.

## **8.3 Envelope Attribute Family**

Envelope attributes carry per-recipient state on `Keyframe` Artipoints as UTF-8 strings (`"<recipient-identity-uuid>"` or `"<recipient-identity-uuid>|<JWE compact serialization>"`). When present, the JWE suffix **MUST** be encrypted using the recipient’s active `Certificate` Artipoint authorized for `purpose::keyAgreement`, with the JWE `kid` identifying that target certificate.

### **8.3.1 Channel Key Envelope (CKE) Schema (Normative)**

The decrypted JWE payload **MUST** contain the following JSON object, with `auth_key_jwk` present if and only if the Keyframe payload carries CAK public JWK material:

```json
{
  "type": "channel-key-envelope",
  "version": "1.0",
  "aes_key_jwk": { ...JWK object holding Channel Symmetric Key... },
  "auth_key_jwk": { ...optional JWK object holding CAK private key... },
  "created": "2025-07-26T21:13:00Z",
  "valid_from": "2025-07-26T21:13:00Z",
  "replaces": "ascp:keyframe:<uuid>",
  "rotation_interval_days": 365
}
```

- **`type` / `version`:** Schema identification (`"channel-key-envelope"`, `"1.0"`).
- **`aes_key_jwk`:** Symmetric Channel encryption key JWK.
- **`auth_key_jwk`:** Optional CAK private key JWK corresponding to the Keyframe's CAK public JWK.
- **`created`:** Creation timestamp.
- **`valid_from` / `replaces` / `rotation_interval_days` (optional):** Informational metadata; **MUST NOT** be used to determine Keyframe activation, which is governed strictly by articulated state in Section 10.

## **8.4 `recovery_envelope` Attribute**

The `recovery_envelope` attribute enables secure recovery of an identity private key without exposing secret material to ASCP services:

```json
{
  "type": "recovery-envelope",
  "version": "1.0",
  "identity_cert_kid": "ascp:cert:<uuid>",
  "recovery_cert_kid": "ascp:cert:<uuid>",
  "user_identity": "<uuidv7>",
  "user_key_jwe": "<user-key-envelope>",
  "protection": ["recovery-key", "password"],
  "kdf_params": {
    "kdf": "PBKDF2",
    "salt": "<base64url>",
    "iterations": 600000,
    "hash": "SHA-256"
  },
  "recovery_purpose": "device-migration | local-backup | initial-provisioning",
  "rotation_id": "v1",
  "created": "<ISO-8601 UTC>"
}
```

- **`type` / `version`:** `"recovery-envelope"` and `"1.0"`.
- **`identity_cert_kid`:** Certificate `kid` (`ascp:cert:<uuid>`) whose public key **MUST** match the recovered private JWK.
- **`recovery_cert_kid` (optional):** Certificate `kid` (`ascp:cert:<uuid>`) used for recovery-key wrapping. **MUST** be present when `protection` includes `recovery-key` and the recovery key is an ASCP Certificate Artipoint; **MUST** be omitted when the recovery key is supplied by enclosing protocol context (e.g., ALSP Provisioned Mode).
- **`user_identity`:** UUID of the user identity whose key is wrapped.
- **`user_key_jwe`:** JWE compact serialization of the `user-key-envelope` (Section 11).
- **`protection`:** Non-empty array of unique factors from `["password", "recovery-key"]` matching the wrapping layers of `user_key_jwe`.
- **`kdf_params`:** When `protection` includes `password`, the producer **MUST** record the KDF identifier, salt, and all algorithm-specific parameters needed to reproduce the AES-256 key, including the work factors. Otherwise the producer **MUST** omit this field.
- **`created`:** The producer **MUST** record the creation time as an ISO-8601 UTC timestamp.
- **`rotation_id` / `recovery_purpose` (optional):** Rotation tracking identifier and intended recovery use, respectively.

### **8.4.1 Password derivation parameters (Normative)**

A producer and receiver **MUST** encode the supplied passphrase as UTF-8 without implicit Unicode normalization, decode `salt` from unpadded base64url, and derive exactly 32 bytes. The `kdf` value selects one of the following parameter sets. Before derivation, a receiver **MUST** reject an unknown KDF, duplicate fields, missing required values, malformed values, or parameters that conflict with the selected profile.

| `kdf` | Required fields besides `kdf` and `salt` |
| --- | --- |
| `PBKDF2` | `hash` is `"SHA-256"` (HMAC-SHA-256). `iterations` is an integer of at least 600000. |
| `Argon2id` | `version` is the integer 19. `memory_kib` is the memory cost in KiB, `iterations` the number of passes, and `parallelism` the number of lanes. These are integers within the bounds in [RFC 9106 §3.1](https://www.rfc-editor.org/rfc/rfc9106.html#section-3.1), including at least eight KiB per lane. The secret and associated data are empty. |

### **8.4.2 Password derivation examples (Informative)**

Both vectors use the passphrase `ASCP recovery vector` (UTF-8 hex `41534350207265636f7665727920766563746f72`) and salt bytes `000102030405060708090a0b0c0d0e0f`. For the first parameter object the derived key in hex is `4bf392c0d47d0b0fd741fda6f2f8f0e1cba75e265fe30280704135e01b66c01d`.

```json
{"kdf":"PBKDF2","salt":"AAECAwQFBgcICQoLDA0ODw","iterations":600000,"hash":"SHA-256"}
```

For the second parameter object the derived key in hex is `3e02cdd7ddf27f48a43864978abd1055c2d23e4fc6c84770a949a0d49a6001d3`.

```json
{"kdf":"Argon2id","salt":"AAECAwQFBgcICQoLDA0ODw","version":19,"memory_kib":65536,"iterations":3,"parallelism":4}
```

## **8.5 `crypto_profile` Attribute (Normative)**

A `Keyframe` Artipoint **MUST** include exactly one effective `crypto_profile` attribute—a non-empty string naming an ASCP cryptographic profile supported by the Layer-3 evaluator. Evaluators **MUST** reject a Keyframe whose `crypto_profile` is absent, empty, duplicated, or unsupported. `crypto_profile` selects lower-layer cipher behavior; CAK presence is determined solely by whether the Keyframe payload carries a CAK public JWK.

## **8.6 Key Usage Evaluation Summary (Normative)**

To determine whether candidate `cert_id` is valid for `identity_id` and `required_purpose` at log-time `t` under `policy`, a verifier **MUST**:

1. **Verify certificate validity at `t`:** Confirm `cert_id` exists in the log at or before `t` and satisfies lifecycle, supersession (`replaces`), and issuance-provenance rules.
2. **Verify identity relationship:** Confirm `cert_id supports identity_id` is present and effective at `t` (including Subject PoP per Section 7.1.5).
3. **Verify purpose match:** Confirm `cert_id` declares `required_purpose` matching its key thumbprint at `t`.
4. **Evaluate policy endorsements:** If `policy` requires endorsements for `required_purpose`, confirm required endorsements are present and valid at `t`.

If any required check fails, the verifier **MUST** reject `cert_id` for the candidate identity and purpose at `t`. If all required checks succeed, the verifier **MAY** accept the certificate for that use.

## **8.7 Example Attribute Annotations (Informative)**

### **8.7.1 PKI Endorsement of Certificate Fingerprint**

```
[ endorse-uuid, 2025-08-13T14:00:00Z,
    cert-uuid .
    ( endorsement::jws-x5c + json:{
        "schema":"ascp.endorsement.v1",
        "attestation":"fingerprint",
        "thumbprint":"sha256:abcd1234...",
        "issuer":{"mechanism":"jws-x5c","hint":"ca.example.org"},
        "evidence":{
            "jws":"<compact JWS>",
            "chain":["<leaf>","<int>","<root>"] },
        "issued_at":"2025-08-13T14:01:22Z" }
    )
];
```

### **8.7.2 OIDC Identity Binding**

```
[ verify-uuid, 2025-08-08T14:30:25Z,
    cert-uuid .
    ( endorsement::oidc-icb + json:{
        "schema":"ascp.endorsement.v1",
        "attestation":"id-binding",
        "thumbprint":"sha256:abcd1234...",
        "issuer":{"mechanism":"oidc-icb","hint":"accounts.google.com"},
        "evidence":{ "icb":"<IdentityClaimBundle JWS>" },
        "issued_at":"2025-08-08T14:30:25Z" }
    )
];
```

### **8.7.3 DID-based Endorsement**

```
[ did-endorse-uuid, 2025-08-20T10:00:00Z,
    cert-uuid .
    ( endorsement::did-jws + json:{
        "schema":"ascp.endorsement.v1",
        "attestation":"fingerprint",
        "thumbprint":"sha256:abcd1234...",
        "issuer":{"mechanism":"did-jws","hint":"did:key:z6Mk..."},
        "evidence":{"did":"did:key:z6Mk...","jws":"<compact JWS>"},
        "issued_at":"2025-08-20T10:00:00Z" }
    )
];
```

### **8.7.4 TSA Time Attestation**

```
[ tsa-uuid, 2025-08-13T14:02:00Z,
    cert-uuid .
    ( endorsement::tsa-rfc3161 + json:{
        "schema":"ascp.endorsement.v1",
        "attestation":"issuance-time",
        "thumbprint":"sha256:abcd1234...",
        "issuer":{"mechanism":"tsa-rfc3161","hint":"tsa.example.org"},
        "evidence":{"tst":"<base64-der-TST>"},
        "issued_at":"2025-08-13T14:02:00Z" }
    )
];
```

# **9. Identity Claim Bundles (ICB)**

An **Identity Claim Bundle (ICB)** binds an ASCP public key to an externally authenticated identity by combining: (1) a nonce-bound proof of possession of the ASCP private key, and (2) an asymmetrically signed identity JWT issued by an external Identity Provider (IdP). The result is a portable, offline-verifiable JWS object used in `endorsement::oidc-icb` attributes and ALSP authentication exchanges.

## **9.1 Design Assumptions (Informative)**

- **Self-Sovereign Key Control:** Participants generate their own keys; no IdP or ASCP service sees private keys.
- **Fresh PoP & Nonce Binding:** Both JWS protected headers carry the same ICB nonce, generated by the producer for standalone use or supplied as a challenge by the enclosing protocol. The IdP token binds to the signed inner package through its `nonce` claim, which carries `pop_hash`.
- **Offline Verifiability & IdP Agnosticism:** Any replica can verify an ICB offline using log-included material and cached IdP JWKS keys, with any IdP (OIDC **RECOMMENDED**) capable of echoing `pop_hash` in a signed JWT.

## **9.2 IdentityClaimBundle Structure (Normative)**

### **9.2.1 JSON Key Package**

```json
{
  "v": 1,
  "k": { /* JWK public key */ },
  "ts": "<ISO-8601 UTC timestamp>"
}
```

- **`v`:** **MUST** be `1`.
- **`k`:** **MUST** contain the participant’s RFC 7517 public JWK. The JSON Key Package **MUST NOT** contain private key material or nonce fields.
- **`ts`:** **MUST** record the client’s local UTC timestamp at PoP creation.

### **9.2.2 Signed Key Package (Inner JWS) and `pop_hash`**

```asciidoc
JWS_protected_header(nonce=ICB-Nonce) . <base64url(JSON Key Package)> . <signature>
```

- **MUST** be signed with the private key corresponding to `k`, with `nonce = <ICB Nonce>` in the JOSE protected header (any `kid` header is ignored).
- The client computes the Proof-of-Possession hash:
  ```asciidoc
  pop_hash = base64url( SHA-256( <Signed Key Package compact serialization> ) )
  ```
- The client supplies `pop_hash` as the `nonce` parameter to the IdP; the IdP-issued JWT **MUST** echo `pop_hash` in its `nonce` claim.

### **9.2.3 ID Token Package and Outer ICB JWS**

```json
{
  "v": 1,
  "ts": "<ISO-8601 UTC timestamp>",
  "signed_key_package": "<compact-JWS>",
  "id_token": "<JWT>"
}
```

```json
ICB = JWS_protected_header(nonce=ICB-Nonce) . <base64url(ID Token Package)> . <signature>
```

- The outer ICB JWS **MUST** be signed with the same private key used in `signed_key_package` and carry the identical `ICB Nonce` in its protected header (any `kid` is ignored).

## **9.3 Construction and Validation Rules (Normative)**

### **Construction Steps**

1. Generate or load the ASCP identity keypair (`k`) and construct the JSON Key Package (`v`, `k`, `ts`).
2. For standalone use, generate a fresh random ICB nonce. When the enclosing protocol supplies a challenge, the producer **MUST** use that challenge as the ICB nonce. In ALSP Challenge Flow this is the server’s `session_nonce`. Sign the Key Package with the ICB nonce in the JWS protected header.
3. Compute `pop_hash = base64url(SHA-256(signed_key_package))` and authenticate with the IdP (OIDC Authorization Code + PKCE **SHOULD** be used), passing `pop_hash` as the IdP `nonce`. OIDC deployments **SHOULD** avoid front-channel token delivery.
4. Assemble the ID Token Package and sign the outer `ICB` JWS using the same private key and `ICB Nonce`.

### **Required Bindings and Freshness**

For a fresh submission, `now` is the verifier’s time of evaluation. The applicable implementation profile or replica-local policy specifies the three freshness windows and permitted clock skew.

1. `signed_key_package` header `nonce` == outer `ICB` header `nonce` == `ICB Nonce`.
2. Both JWS layers verify under `KeyPackage.k`.
3. `id_token.nonce` == `pop_hash`.
4. `now - KeyPackage.ts <= Δ₁` (e.g., 2 minutes), `abs(id_token.iat - KeyPackage.ts) <= Δ₂`, and `now - id_token.iat <= Δ₃`; neither the `ICB Nonce` nor `pop_hash` **MAY** be reused.
5. `id_token` **MUST** be a signed JWT (RFC 7519)—not an OAuth access token—containing `iss`, `sub`, `iat`, `exp`, and `nonce`, signed with an asymmetric JOSE algorithm providing $\ge 128$-bit security (`ES256`, `ES384`, `PS256`; HMAC algorithms such as `HS256` **MUST NOT** be accepted) verifiable against IdP JWKS material.

### **Verifier Procedure**

For a fresh submission, a verifier **MUST** perform the following checks before accepting an ICB for the claimed key:

1. Parse the outer ICB and its ID Token Package. Extract the inner `signed_key_package` and the IdP token, and parse the inner JSON Key Package.
2. Verify the inner and outer JWS signatures using the public key `KeyPackage.k`.
3. Verify that both JWS protected headers contain well-formed, identical nonces. For a challenge-bound ICB, verify that the nonce equals the expected challenge.
4. Recompute `pop_hash` over the exact compact serialization of the inner JWS as specified in Section 9.2.2. Verify that the IdP token’s `nonce` claim equals that hash.
5. Verify the IdP token’s signature against the issuer’s JWKS using a permitted algorithm. Validate the issuer (`iss`), subject (`sub`), issuance time (`iat`), and expiration (`exp`). If `aud` is present, verify that it identifies the expected audience.
6. Apply the timestamp bounds and nonce-reuse rules above. If any required check fails, reject the ICB for this use.

For an `endorsement::oidc-icb`, the verifier **MUST** also confirm that the endorsed certificate’s RFC 7638 JWK thumbprint matches that of `KeyPackage.k`. ALSP defines the additional checks for session authentication when an ICB is carried in `user_auth`.

### **Historical evaluation**

When replaying a recorded endorsement, a verifier **MUST** check every binding it can reconstruct from the record and applicable historical evidence, including the signatures, thumbprint, protected nonces, token claims, and `pop_hash`. It **MUST** evaluate freshness and token validity at the original submission time when trustworthy evidence establishes that time. Reading the same record again does not consume the nonce again.

A demonstrable mismatch fails the corresponding check. Where the historical evidence cannot establish a fact, such as timely submission, the expected challenge, or absence of prior nonce use, that check is indeterminate. Local policy or an implementation profile determines how to use the available findings. An author-supplied timestamp alone does not establish when a verifier received a submission.

## **9.4 Worked Example (Informative)**

```json
{ 1, author-uuid, 2025-08-08T14:30:25Z,
  [identity-uuid, 2025-08-08T14:30:22Z,
    [identity, "Jeff Szczepanski", "mailto:jeff@example.com"] .
    ( type := "human" )
  ];
  [cert-uuid, 2025-08-08T14:30:22Z,
    [certificate, "Jeff ES256 Identity Key", json:{ <JWK> }] .
    ( fingerprint := "sha256:abcd...",
      issued := "2025-08-08T14:30:22Z" )
  ];
  [bind-uuid, 2025-08-08T14:30:23Z,
    cert-uuid supports {identity-uuid}
  ];
  [verify-uuid, 2025-08-08T14:30:25Z,
    cert-uuid .
    ( endorsement::oidc-icb + json:{
        "schema":"ascp.endorsement.v1",
        "attestation":"id-binding",
        "thumbprint":"sha256:abcd...",
        "issuer":{"mechanism":"oidc-icb","hint":"accounts.google.com"},
        "evidence":{
          "icb":"<IdentityClaimBundle JWS>"
        },
        "issued_at":"2025-08-08T14:30:25Z"
      }
    )
  ];
}
```

# **10. Keyframe Rotation and Cryptographic Continuity**

Keyframe rotation establishes **forward-only cryptographic epochs** for a Channel through immutable articulated state rather than in-place mutation.

## **10.1 Epoch Invariants and Continuity Guarantees (Normative)**

1. **Forward-only & Non-retroactive:** A new `Keyframe` supersedes prior Keyframes for **future encryption only**. After activation, producers **MUST** use the active epoch for all new Channel encryption. Rotation **MUST NOT** re-encrypt historical envelopes or invalidate historical signatures, envelopes, or log-time trust conclusions.
2. **Historical Decryptability:** Envelopes encrypted under an earlier Keyframe remain decryptable using that epoch's symmetric key; loss of historical key material affects decryptability but **MUST NOT** alter log integrity or signature verification.
3. **No Retroactive Revocation:** Keyframe rotation restricts future access after rotation; it does not revoke access to previously decryptable content.
4. **Deterministic Active Keyframe Selection:** For a given Channel, Layer-3 **MUST** select the **newest articulated Keyframe that `supports` that Channel** in canonical articulated history. Producers **SHOULD** record supersession with `replaces` for audit lineage. Selection **MUST NOT** depend on receipt order, wall-clock time, or mutable local configuration.

When only one recipient’s key-agreement certificate rotates, the producer **MUST** rewrap that recipient’s key material under the new certificate. The active Keyframe identifier **MAY** remain unchanged when cryptographic continuity and recipient-envelope correctness are preserved.

## **10.2 Classes of Rotation Events (Informative)**

- **Channel-Wide Rotation:** Introduces a new Keyframe with fresh symmetric (and optional CAK) keys and new wrapped CKEs for all authorized recipients.
- **Replication Authentication Rotation:** A new Keyframe can rotate the CAK while retaining the Channel payload-encryption key. Governance policy may permit the previous replication credential to remain valid for a bounded transition period.
- **Recipient Identity Key Rotation:** When a single participant rotates their identity key, only that participant’s `envelope::recipients` entry needs to be re-issued; a Channel-wide Keyframe rotation is not required unless intended.
- **Policy-Driven Rotation:** Time-based or governance-triggered rotation rules are evaluated exclusively at Layer-3.

## **10.3 Layer-3 Provisioning Contract (Normative)**

Layer-3 **MUST** provision Layer-1 with the active Channel payload key for encryption, a mapping from each retained historical `ascp:keyframe:<uuid>` to its decryption key, and the applicable certificate verification keys. Layer-3 **MUST** provision Layer-0 with the applicable CAK material for replication authentication when present. Both layers consume evaluated cryptographic data. Layer-1 **MUST NOT** parse Keyframes, infer rotation order, or evaluate governance. Layer-3 resolves out-of-order arrivals using canonical articulated history.

# **11. Key Escrow and Recovery Strategy**

ASCP provides an optional, auditable mechanism for recovering an **identity private key** without exposing plaintext secrets to ASCP services or passive log observers (**not escrow by default**).

## **11.1 `user-key-envelope` Format and Wrapping Profiles (Normative)**

The `user-key-envelope` is a JWE compact serialization string whose terminal decrypted payload **MUST** be a private RFC 7517 JWK for the recovered identity keypair (for EC keys, including `kty`, `crv`, `x`, `y`, and `d`) whose public members match the public key identified by `identity_cert_kid` in the enclosing `recovery_envelope`.

The `protection` array in `recovery_envelope` determines the JWE construction:

1. **`["password"]`:** Single JWE compact object (`alg: "dir"`, `enc: "A256GCM"`) encrypted with an AES-256 key derived from the user passphrase via `kdf_params` (PBKDF2 with $\ge 600,000$ iterations or Argon2id).
2. **`["recovery-key"]`:** Single JWE compact object (`alg: "ECDH-ES+A256KW"`, `enc: "A256GCM"`) encrypted to the recovery public key identified by `recovery_cert_kid` (declaring `purpose::keyAgreement`) or enclosing protocol context.
3. **`["password", "recovery-key"]` or `["recovery-key", "password"]`:** Nested JWE compact serialization where the inner JWE (`alg: "dir"`, `enc: "A256GCM"`) wraps the private JWK under the password-derived key and the outer JWE (`alg: "ECDH-ES+A256KW"`, `enc: "A256GCM"`) wraps the inner JWE compact string under the recovery public key.

## **11.2 Construction and Recovery Procedures (Normative)**

### **Construction**

1. Generate the identity keypair (Key A, EC P-256 or P-384) and identify its public key by `identity_cert_kid`. For repository-backed recovery, publish its public key in a Certificate Artipoint.
2. If `recovery-key` is used, establish a separate recovery keypair (Key B) stored on a separate device/HSM or provided by protocol context, publishing its public key with `purpose::keyAgreement` if represented as a Certificate Artipoint.
3. If `password` is used, derive AES-256 Key C from the passphrase using PBKDF2 ($\ge 600,000$ iterations) or Argon2id and record the derivation parameters required by Section 8.4.
4. Wrap Key A’s private JWK according to Section 11.1 and construct the `recovery_envelope` object according to Section 8.4.
5. For repository-backed recovery, attach the envelope to Key A’s Certificate Artipoint and publish the annotation to the appropriate Channel. In ALSP Provisioned Mode, use the transient recovery public key from `auth_request.recovery_cert` and deliver the envelope in `auth_challenge` under the ALSP field constraints.

### **Recovery**

The receiver **MUST** perform the following steps:

1. Obtain the envelope from the certificate annotation or the enclosing protocol. Validate the Section 8.4 schema and the declared protection factors. Select the matching Section 11.1 wrapping profile and enforce its algorithms and nesting order as each layer is processed.
2. Resolve `identity_cert_kid` to the expected public identity key using the applicable certificate or provisioning context. If a recovery certificate is named, resolve it and verify its binding and `purpose::keyAgreement`. Otherwise, when a recovery key is required, use the private key corresponding to the public key supplied through the enclosing protocol. In ALSP Provisioned Mode the resulting session binding remains provisional under ALSP and Bootstrap.
3. Authenticate and decrypt the recovery-key layer when present. For dual-factor protection its plaintext must be the complete inner compact JWE, for either order of factors in `protection`. Authenticate and decrypt the password layer when present using the recorded KDF parameters.
4. Validate the terminal private JWK and compare its public component with the expected public key. If any required check or authenticated decryption fails, reject the envelope before import or use. On success, import the key into secure local storage for uses permitted by the applicable trust or provisioning context.

## **11.3 Security Considerations and Future Extensions (Informative)**

Recovery metadata is public in the log, but `user_key_jwe` remains encrypted under Key B and/or Key C; an organization cannot recover a user's key unless explicitly provisioned as a recovery key holder. Future revisions may add multi-party Shamir secret sharing, air-gapped QR recovery backups, and FIDO2/WebAuthn hardware wrapping.

# **12. Channel Key Envelopes (CKE)**

A **Channel Key Envelope (CKE)** is a Layer-3 per-recipient JWE structure attached to a `Keyframe` Artipoint via `envelope::recipients` to distribute the Channel symmetric encryption key (`aes_key_jwk`) and, when present, the Channel Access Key private key (`auth_key_jwk`).

## **12.1 Placement and Plaintext Schema (Normative)**

A CKE is carried as the JWE suffix of `envelope::recipients + "<recipient-identity-uuid>|<JWE compact serialization>"` on a `Keyframe` Artipoint. When the Keyframe payload carries a CAK public JWK, every effective `envelope::recipients` entry **MUST** include a JWE suffix; when the Keyframe payload is empty, the suffix **MAY** be omitted.

The decrypted UTF-8 JSON plaintext **MUST** conform to the CKE schema in Section 8.3.1 (`type`, `version`, `aes_key_jwk`, `created`, and conditional `auth_key_jwk` present if and only if the Keyframe payload carries CAK public JWK material). Informational fields (`valid_from`, `replaces`, `rotation_interval_days`) **MUST NOT** govern Keyframe activation.

## **12.2 JWE Wrapping and Algorithm Profile (Normative)**

CKEs **MUST** use five-segment **JWE Compact Serialization** with a JSON Protected Header containing:

- **`typ`:** **MUST** be `"ascp+cke"`.
- **`kid`:** **MUST** identify the recipient's active `Certificate` Artipoint key authorized for `purpose::keyAgreement` (formatted per **ASCP Channels §6.4**).
- **`enc`:** **MUST** be `"A256GCM"`.
- **`alg`:** Implementations **MUST** support `"ECDH-ES+A256KW"` (with non-empty `EncryptedKey` segment) and **MAY** support `"ECDH-ES"` (with empty `EncryptedKey` segment). Implementations **MUST NOT** rely on runtime negotiation. Receivers **MUST** reject any unpermitted or unsupported algorithm, including `ECDH-ES` when the receiver does not implement it.

## **12.3 Construction and Recipient Decoding (Normative)**

### **Construction**

1. Select a recipient `Certificate` Artipoint bound to `<recipient-identity-uuid>` with `purpose::keyAgreement`.
2. The producer **MUST** select an `aes_key_jwk` of the key type and length required by the Channel’s evaluated `crypto_profile`. Build the CKE plaintext JSON per Section 8.3.1 (including `auth_key_jwk` if and only if the Keyframe payload carries a CAK public JWK).
3. Encrypt as JWE Compact Serialization under the recipient's certificate public key (`typ = "ascp+cke"`) and attach via `envelope::recipients`.

### **Recipient Decoding and Provisioning**

The recipient **MUST** select effective `envelope::recipients` entries matching its Identity UUID. A UUID-only entry is valid when the Keyframe payload is empty. It supplies no CKE, and the recipient proceeds to the next entry. If the Keyframe carries a public CAK, an entry without a JWE suffix fails Keyframe validation under Section 7.4.3.

For each matching entry with a JWE suffix, the recipient **MUST**:

1. Parse the five-segment compact JWE and validate its protected header and `EncryptedKey` segment under Section 12.2.
2. Resolve `kid` to the recipient Certificate Artipoint, verify its binding to the recipient identity at the relevant log-time, and confirm `purpose::keyAgreement`.
3. Perform authenticated decryption with the corresponding private key and validate the plaintext JSON against Section 8.3.1. Verify that `aes_key_jwk` has the key type and length required by the evaluated Channel `crypto_profile`. This check applies to the enclosed Channel key independently of the wrapping algorithm in Section 12.2. When the Keyframe carries a public CAK, verify that the public component of `auth_key_jwk` matches that CAK. When the Keyframe payload is empty, verify that `auth_key_jwk` is absent.

If any required check fails, the recipient **MUST** reject the envelope before provisioning any key material from it. On success, the recipient **MUST** provision `aes_key_jwk` to Layer-1 and, when present, `auth_key_jwk` to Layer-0.

# **13. Provenance of the ASCP RootCA**

An ASCP instance **MUST** have exactly one active `RootCA` trust anchor at any time (ECDSA P-384 or stronger **SHOULD** be used), represented as an immutable `RootCA` Artipoint whose public key and thumbprint never change once articulated.

The instance operator **SHOULD** generate the RootCA key in a secure environment. The verifier establishes the independently expected root through the applicable initial trust input and validation procedure in *ASCP Bootstrap Process and Channel Discovery*.

## **13.1 Optional External Anchoring and Timestamping (Normative)**

Deployments **MAY** attach external provenance evidence to the `RootCA` Artipoint (discovered via **ASCP Bootstrap Process and Channel Discovery**):

Producers using either optional proof **MUST** construct its inputs as follows.

**PKI anchoring.** Compute the [RFC 7638](https://www.rfc-editor.org/rfc/rfc7638.html) SHA-256 thumbprint of the public RootCA JWK. The detached payload is the 32 raw digest bytes. Sign those bytes using ordinary base64url-encoded JWS payload processing and supply the compact detached serialization in `jws` (empty middle segment, as in [RFC 7515 Appendix F](https://www.rfc-editor.org/rfc/rfc7515.html#appendix-F)). Supply `chain` as a leaf-first array of standard base64-encoded DER certificates. The leaf certificate supplies the signature verification key. The evidence fields are those used in Section 8.7.1.

**Timestamping.** Construct a JSON object with `root_thumbprint` equal to the unpadded base64url encoding of the same 32 bytes. When the provenance being timestamped includes PKI evidence, include `pki` with precisely the recorded `jws` string and `chain` array in its recorded order. Omit `pki` for root-only evidence. These are the complete timestamp inputs. Serialize the object using [RFC 8785 JCS](https://www.rfc-editor.org/rfc/rfc8785.html), hash its UTF-8 bytes using SHA-256, and use the digest as the [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161.html) message imprint. The token itself is external to that input.

## **13.2 Verifier Provenance Steps (Normative)**

Verifiers **MUST** perform the applicable steps below.

1. Verify the RootCA Artipoint and its public key against the root established through Bootstrap. Recompute its RFC 7638 thumbprint.
2. When PKI evidence is present, reconstruct the detached JWS signing input using the recorded protected-header segment and the base64url-encoded thumbprint bytes. Verify the signature with the leaf certificate and validate its chain to configured trust roots under the historical verification policy applicable at signing time.
3. When a timestamp is present, reconstruct the canonical input under Section 13.1, verify the SHA-256 message imprint, and validate the token signature and TSA chain under applicable historical policy. A valid token establishes that the covered material existed by the attested time. PKI and timestamp evidence supplement the instance trust decision.
4. Bind the evidence used for each conclusion to immutable, replayable history. Replicas with equivalent evidence and policy inputs must be able to reproduce the conclusion at the relevant log-time.

### **13.2.1 Provenance input vector (Informative)**

The public RootCA JWK for this vector is:

```json
{"crv":"P-384","kty":"EC","x":"qofKIr6LBTeOscce8yCtdG4dO2KLp5uYWfdB4IJUKjhVAvJdv1UpbDpUXjhydgq3","y":"NhfeSpYmLG9dnpi_kpLcKfj0Hb0omhR86doxE7XwuMAKYLHOHX6BnXpDHXyQ6g5f"}
```

The detached signature payload is the following 32 bytes in hex: `f96e96ce8b7fc2e7ab61b28154a7c6124b37898d8400b9dafa106a39b9cfb891`. The example uses an Ed25519 test signer and a single self-signed certificate configured as the test PKI trust root at 2026-06-01. The two canonical timestamp inputs below are UTF-8, with no trailing newline.

**Root only** — SHA-256 message imprint: `affed1473d5ad68bd9e27b4ff8d6a6794be1279221ca78f3b6b6c2d886ae1fea`.

```json
{"root_thumbprint":"-W6Wzot_wuerYbKBVKfGEks3iY2EALna-hBqObnPuJE"}
```

**Root and PKI evidence** — SHA-256 message imprint: `fdcd9a1f9c063f9efe0d07d0cf111b23b255a1471f4884dd250614d0093ee183`.

```json
{"pki":{"chain":["MIHiMIGVoAMCAQICAQEwBQYDK2VwMBsxGTAXBgNVBAMMEEFTQ1AgdGVzdCBhbmNob3IwHhcNMjYwMTAxMDAwMDAwWhcNMjcwMTAxMDAwMDAwWjAbMRkwFwYDVQQDDBBBU0NQIHRlc3QgYW5jaG9yMCowBQYDK2VwAyEAA6EHv/POEL4dcN0Y50vAmWfk1jCbpQ1fHdyGZBJVMbgwBQYDK2VwA0EASEM6I/N9mzd2eeeIIGSwkxJHDLK53xlmAQ40XJFBnEqX4cYrQHdsTZmCLognSDhnNa80C+Xjqk7g5+IzKHS3Cg=="],"jws":"eyJhbGciOiJFZERTQSJ9..nsXQNZIGvhPfA94eKcrtIj-nvaamDKlIExZjnt9UkIS0QgIAoWweKeNp-y_Qk7hUO8NZ-rMbd3pxz87IlMhrAA"},"root_thumbprint":"-W6Wzot_wuerYbKBVKfGEks3iY2EALna-hBqObnPuJE"}
```

# **Appendix A: Design Rationale (Informative)**

## **A.1 Log-Anchored Trust and Historical Verifiability**

Anchoring trust in immutable log history rather than online authorities ensures that signatures validated today remain verifiable decades later, even after external certificates expire, IdPs rotate keys, or third-party services disappear. Because each replica carries the trust-relevant log history for its channels, verification is local, deterministic, and offline-capable.

## **A.2 Self-Sovereign Keys, Proof of Possession, and Optional RootCA Signing**

In the single-user deployment described in Appendix B, a participant can generate its own keypair and establish its own instance RootCA. Direct RootCA signing of every participant certificate is optional. Across deployment models, accepting a certificate-to-identity binding requires both issuance provenance traceable to the instance RootCA and evidence that the subject controls the corresponding private key (Sections 6.2 and 7.1.5).

## **A.3 Separation of Recovery and Governance**

Recovery envelopes restore cryptographic key capability across device loss or employee turnover without granting or revoking membership, roles, or authoring authority. Keeping recovery orthogonal to governance ensures key restoration remains auditable in the log while preserving clear authority boundaries.

# **Appendix B: Deployment Models (Informative)**

ASCP's trust primitives operate identically across deployment topologies; only local trust policies, external endorsements, and recovery configurations vary:

- **Personal and Local-First:** Starts with a single-user bootstrap, self-generated `RootCA`, and locally stored keys backed up via a secondary device or hardware recovery key—operating offline or across intermittent connectivity without external IdPs.
- **Enterprise and Organizational:** Anchors participant identities to corporate IdPs (Azure AD, Okta, OIDC) via `IdentityClaimBundles`, optionally signs certificates under the organizational `RootCA`, and configures organization-held recovery keys for business continuity and audit compliance.
- **Federated and Multi-Organization:** Independent organizations maintain separate `RootCA` trust domains and collaborate across selectively replicated Channels bridged by cross-domain endorsements (`jws-x5c`, `oidc-icb`, `did-jws`), evaluating external evidence under each domain's local policy.
- **Hybrid Evolution:** Because identities are decoupled from keys and endorsements are additive, a workspace can begin as a local-first personal instance and later attach enterprise endorsements or federated channels without migrating identities or invalidating historical signatures.