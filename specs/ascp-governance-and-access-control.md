# ASCP Governance and Access Control Specification

**Public Comment Draft -** *Request for community review and collaboration*

Version: 0.40 — Informational (Pre-RFC Working Draft)
December 2026

**Editors:** Jeffrey Szczepanski, Reframe Technologies, Inc.; contributors

# **1. Status of This Document**

This document is part of the ASCP specification suite and defines the **governance and access control mechanisms** for ASCP coordination constructs, including membership attributes, inheritance semantics, RACI-style roles, and Channel governance. It is published at this time to gather community feedback on the governance model and evaluation semantics.

This is **not** an Internet Standards Track specification. It has not undergone IETF review, has no formal standing within the IETF process, and is provided solely for early review and experimentation. Implementations based on this document should be considered **experimental**.

The key words “MUST”, “MUST NOT”, “SHOULD”, “SHOULD NOT”, and “MAY”, when used in this document, are to be interpreted as described in RFC 2119 and RFC 8174. Their use here is intended to convey the authors’ expectations for future interoperability profiles; the normative requirements are provisional and subject to change.

Feedback from implementers, protocol designers, distributed systems researchers, and security reviewers is explicitly requested to guide further development toward a future Internet-Draft.

# 2. Abstract

This document defines the governance and access control model for the Agents Shared Cognition Protocol (ASCP). It specifies how coordination constructs—Spaces, Streams, Piles, and Groups—encode membership, authorship privileges, administrative stewardship, delegation, and role semantics as immutable Artipoints. The governance substrate defines the semantics of authority and participation while delegating enforcement to ASCP-compliant applications, agents, and distribution layers.

The model enables decentralized, append-only, auditable governance for hybrid human–AI teams. It supports modular participant sets, hierarchical inheritance, dynamic virtual groups, RACI-style coordination roles, and explicit deny/expiration semantics. This specification defines the normative evaluation algorithm for deriving effective participation, authority, and role assignments across the ASCP structural DAG.

# 3. Introduction

Distributed collaborative systems require explicit mechanisms to express participation, authority, and accountability across autonomous replicas without centralized coordination. This specification defines the **Layer-3 governance semantics** of ASCP, represented using **Layer-2 Artipoint grammar**. Operating above the cryptographic identity model (**ASCP Identity & Trust**) and providing policy input to the distribution layer (**ASCP Channels**), it enables applications and agents to evaluate authorization consistently across the coordination graph via the **Effective Governance Set**.

## 3.1 Design Principles

The governance model rests on three core principles:

1. **Declarative Policy, External Enforcement** — Governance declares semantic authority; enforcement is performed by application logic and transport layers.
2. **Inheritance with Explicit Override** — Attributes flow down containment hierarchies from parent to child Constructs unless explicitly overridden.
3. **Composable Participant Sets** — Groups and virtual references enable modular, reusable participant definitions.

All governance semantics are introduced exclusively through **Articulation Statements** that instantiate or annotate **Artipoints**. No governance state exists outside articulated history.

## 3.2 Scope of this Specification

This specification defines:

- governance attributes declaring semantic participation, authorship, stewardship, and RACI roles within ASCP Constructs,
- Group composition and Virtual Group resolution for dynamic participant sets,
- inheritance, override (`inherits :=`), denial (`deny::*`), and expiration (`expiration::*`) rules, and
- the normative evaluation algorithm for computing the **Effective Governance Set** from the structural DAG.

#### Syntax vs. Semantics Boundary

The **ASCP Artipoint Grammar** defines the syntax and ABNF for expressing Artipoints, attributes, operators, and payloads, without assigning semantics to specific types or attribute keys. This specification defines the Layer-3 semantics for governance-related Constructs (such as `Space`, `Stream`, `Pile`, `Group`, and `Channel`) and governance attributes (`member`, `writer`, `owner`, `role::*`). Implementations **MUST** enforce syntactic validity per the Artipoint Grammar and apply this specification for semantic evaluation.

## 3.3 Out of Scope

This specification does not define application-level UI behavior or runtime enforcement logic. Transport-layer replication admission and cryptographic visibility enforcement are defined in **ASCP LogSync Protocol (ALSP)** (Layer-0) and **ASCP Channels** (Layer-1). Security Constructs such as Certificates and Keyframes are defined in **ASCP Identity & Trust**.

# 4. Terminology

Terms in this document follow the **ASCP Terminology Primer**. The following terms are defined or specialized for governance evaluation:

## **4.1 Coordination Construct**

An Artipoint whose type declares a first-class role within the ASCP coordination graph, such as contextual scoping, participant addressing, cryptographic distribution, or security provisioning. Constructs **MAY** carry attributes expressing governance, trust, or protocol configuration semantics, though attributes are not themselves Constructs.

## **4.2 Contextual Construct**

A Coordination Construct—such as a `Space`, `Stream`, `Pile`, or `Bookmark`—that organizes Artipoints into meaningful scopes of work. Contextual Constructs define *what the work is about*, independent of participant identity, distribution scope, or security properties.

## **4.3 Addressing Construct**

A Coordination Construct—specifically `Identity` and `Group` Artipoints—that resolves to a set of addressable participants for membership, role assignment, or audience evaluation.

## **4.4 Distribution Construct**

A Coordination Construct, realized as a `Channel`, that defines cryptographic delivery boundaries—determining how Articulation Sequences are signed, encrypted, transported, and synchronized across replicas.

## **4.5 Security Construct**

An Artipoint (such as `Certificate`, `RootCA`, or `Keyframe`) that establishes cryptographic material or security-relevant epoch state.

## **4.6 Governance Attribute**

A typed attribute attached to a Construct that expresses semantic participation, authority, or coordination roles within the ASCP coordination graph.

## **4.7 Inherited Attribute**

A governance attribute whose effective value is derived from an ancestor Construct in the structural DAG.

## **4.8 Effective Governance Set**

The deterministic result of evaluating all governance attributes for a given Construct after applying inheritance, overrides, group expansion, virtual group resolution, denials, and expirations.

## **4.9 Virtual Group**

A symbolic participant reference (e.g., `@members`, `@writers`) that resolves dynamically during governance evaluation to the current effective participant set of a specified attribute or role within a Construct.

## **4.10 Vector of Execution**

A bounded, directed context within which articulated work progresses toward a specific outcome, primarily expressed through `Stream` Artipoints. A Vector of Execution defines scope, participants, and accountability without implying scheduling engines or procedural orchestration.

# **5. Governance Model**

Governance in ASCP establishes *who is permitted to act*, *who holds administrative stewardship*, and *how responsibility and accountability are assigned* across the coordination graph, while keeping semantic authority separate from cryptographic enforcement.

Governance is expressed exclusively through **immutable Artipoints and attributes**, evaluated deterministically across the structural DAG. Rather than executing control logic directly, governance produces semantic authority that ASCP-compliant applications, agents, and lower protocol layers **MUST** respect when making workflow, authorization, and key-provisioning decisions.

## **5.1 Governance Semantics (Conceptual Overview)**

Governance in ASCP is the **articulation of authority via articulation**. Statements declaring who may author into a Structure (`writer`), who stewards it (`owner`), and who holds execution or outcome roles (`role::*`) are first-class coordination artifacts rather than mutable policy tables.

Governance semantics are always scoped to a specific Construct—there is no global or ambient governance state in ASCP—and evaluate identically across any two replicas sharing the same articulated history.

## **5.2 Governance Constructs and Scope**

Governance applies across the four Construct classes according to their architectural roles:

- **Contextual Constructs** (`Space`, `Stream`, `Pile`) — Define *where* governance meaning applies and establish containment boundaries for inheritance.
- **Addressing Constructs** (`Identity`, `Group`) — Define *who* governance applies to and resolve to participant sets.
- **Distribution Constructs** (`Channel`) — Consume evaluated governance output to provision cryptographic epochs, without interpreting governance attributes directly.
- **Security Constructs** (`Certificate`, `Keyframe`) — Supply cryptographic key material without carrying governance meaning themselves.

Governance attributes **MAY** be attached to any structural Construct unless otherwise restricted by specification.

## **5.3 Governance Attributes as Authoritative Permission**

Two governance attributes define explicit **permission and authority**:

- **`writer`** — Defines who is permitted to articulate new Artipoints into a Structure.
- **`owner`** — Defines who holds administrative stewardship over a Structure and its governance state.

These attributes express **authoritative permission**, participate in inheritance and override rules, and **MUST** be respected by compliant applications and agents when emitting new articulations, acting upon received articulations, or materializing views. This authority also governs the introduction, endorsement, and binding of identity or certificate material in repository history.

### **Non-authoritative articulations are expected and safe**

An authenticated articulation recorded in the Channel log remains attributable and available for audit. If the author lacked the authority required for that articulation in the target context, evaluators **MUST NOT** give it the requested governance effect. Applications may surface the articulation as a governance violation.

## **5.4 Separation of Semantic Authority and Enforcement**

Responsibility is intentionally divided across the ASCP stack:

| **Layer**   | **Role**                                                                                                                                            |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Layer-3** | Evaluates governance attributes, inheritance, and roles; produces the **Effective Governance Set**; constructs wrapped Keyframe envelopes and provisions keys. |
| **Layer-2** | Provides canonical, immutable syntactic records of governance declarations and Keyframe transitions.                                                |
| **Layer-1** | Enforces cryptographic integrity and payload confidentiality using provisioned keys; never parses governance attributes.                            |
| **Layer-0** | Performs ordered, append-only log replication using Channel Access Keys (CAKs); never inspects Layer-2 content.                                     |

Accordingly, while ALSP session authentication may establish provisional cryptographic authenticity for a newly encountered sovereign identity, durable acceptance or publication of that identity into repository history remains a Layer-3 governance decision evaluated against articulated authority and trust rules.

## **5.5 Effective Governance Set**

The **Effective Governance Set** is the computed output of evaluating all applicable governance attributes for a Construct after applying inheritance, overrides, group expansion, denials, and expirations. It specifies:

- effective participants (`member`),
- authorized authors (`writer`),
- administrative stewards (`owner`), and
- assigned coordination roles (`role::*`).

The Effective Governance Set serves as authoritative semantic input to applications, agents, and Channel key provisioning.

## **5.6 Relationship to Contextual Constructs and Inheritance**

Governance propagates downward along **Contextual Construct containment boundaries**:

- **Spaces** establish enclosing accountability contexts for a body of work.
- **Streams** establish bounded execution contexts and inherit governance from their enclosing Space unless overridden.
- **Piles** inherit governance from their enclosing Stream or Space.

RACI-style roles are not restricted to specific Construct types; roles such as `role::accountable` and `role::responsible` **MAY** be declared on any Contextual Construct to express local authority or execution ownership. Inheritance rules are defined normatively in **Section 12**.

# 6. Governance Attributes

All Governance attributes defined in this section are Construct-agnostic and **MAY** apply to Spaces, Streams, Piles, Channels, Groups, and future Artipoint types.

## 6.1 Writer

```
writer + "<participant-uuid>"
writer - "<participant-uuid>"
```

Indicates who may articulate into the Structure.

## 6.2 Owner

```
owner := "<participant-uuid>"
```

Defines the administrative steward of a Structure.

## 6.3 Inheritance Override

```
inherits := <structure-ref | "default">
```

Defines an explicit inheritance source (see Section 12.3).

## 6.4 Deny Semantics

```
deny::<attribute> := "<participant-uuid>"
```

Explicitly excludes a participant from `<attribute>`, overriding both inherited and local positive grants.

## 6.5 Expiration Semantics

```
expiration::<attribute> := "(<participant-uuid>, <timestamp>)"
```

Time-limits a grant; expired grants **MUST NOT** be effective after `<timestamp>`.

# 7. Addressing Attributes

## 7.1 Member

```
member + "<identity-uuid>"
member - "<identity-uuid>"
```

The `member` attribute expresses semantic inclusion of a participant within a Construct, defining participation at the semantic layer according to the inheritance and override rules in Section 12.

Membership does not itself grant cryptographic access to Channel payloads or Layer-0 replication admission. Cryptographic visibility is enforced exclusively by Layer-1 Channel encryption, configured when Layer-3 evaluates governance and issues Keyframes.

## 7.2 Flag

```
flag + "<identity-uuid>"
flag - "<identity-uuid>"
```

Operations:

- `flag + "<identity-uuid>"` — participant is actively tracking this Artipoint.
- `flag - "<identity-uuid>"` — participant is no longer tracking this Artipoint.

Scope:

- Applies to any Artipoint (`Space`, `Stream`, `Pile`, or content-level statements).
- Flags are visible to all participants within the enclosing Channel's visibility scope, acting as a shared attention signal to drive inboxes, notifications, and working-memory views.
- Flag visibility follows Channel distribution semantics and is not governed by the `flag` attribute itself.

# **8. Contextual Construct Artipoints**

Contextual Constructs are Layer-2 encoded Artipoints whose `type` declares a semantic boundary within the ASCP coordination graph. They define *what the work is about*, not *who* participates or *how* it is distributed.

All Contextual Constructs:

1. **MUST** be instantiated using the ASCP Artipoint Grammar.
2. **MUST NOT** contain nested Artipoint expressions in their payloads.
3. **MAY** carry governance and addressing attributes.
4. **Participate in inheritance** as defined in Section 12 unless otherwise restricted.

Payloads serve as **semantic anchors**—referencing external resources or descriptive definitions—and **never** encode structure or governance.

## **8.1 Bookmark Artipoint**

A **Bookmark** (`bookmark`) is the most atomic Contextual Construct, recording an immutable judgment that an external resource is relevant to a context at a specific moment. A Bookmark is a **terminal node** in containment—it **MUST NOT** contain other Contextual Constructs—and inherits governance from its parent Pile, Stream, or Space.

### **8.1.1 Canonical Form**

```asciidoc
[uuid, timestamp,
  [bookmark, "<bookmark title>", uri:"https://example.com/resource"]
]
```

### **8.1.2 Field Requirements (Normative)**

- **type** — **MUST** be `bookmark`.
- **label** — **SHOULD** provide a human-readable title; **MAY** be empty.
- **payload** — **MUST** be a URI or typed block with `uri:`; **MUST** identify the referenced resource; **MUST NOT** embed structured grammar.

### **8.1.3 Required and Optional Attributes**

None required. Bookmarks **MAY** carry governance, flagging, or annotation attributes.

### **8.1.4 Semantic Role (Informative)**

A Bookmark embodies the *Reference Principle*: separating durable cognitive structure (the Bookmark Artipoint) from mutable external content so collaboration anchors remain stable even as external documents change.

## **8.2 Pile Artipoint**

A **Pile** (`pile`) is a **flat, thematic grouping** of Artipoints providing associative clustering without sequence, hierarchy, or recursion.

A Pile:

- **MAY** contain document-level Artipoints (e.g., Bookmarks).
- **MAY** be articulated into Streams or Spaces.
- **MUST NOT** contain other Piles.
- Inherits governance from its parent Stream or Space.

### **8.2.1 Canonical Form**

```asciidoc
[uuid, timestamp,
  [pile, "<pile title>", ""]
]
```

### **8.2.2 Field Requirements (Normative)**

- **type** — **MUST** be `pile`.
- **label** — **SHOULD** be descriptive; **MAY** be empty.
- **payload** — **MAY** be empty; if present, **MAY** be a string or typed block. Payload does not determine structure.

### **8.2.3 Required and Optional Attributes**

None required. Piles **MAY** declare governance, RACI role, or flagging attributes.

### **8.2.4 Semantic Role (Informative)**

Piles act as lightweight “workbench trays” for early-stage exploration, reference gathering, and loose categorization—expressing *"these items belong together"* without imposing workflow order or deep nesting. Prohibiting Piles from containing other Piles prevents implicit sub-hierarchies and keeps organizational clustering distinct from execution (`Stream`) and accountability (`Space`).

## **8.3 Stream Artipoint**

A **Stream** (`stream`) is a **context-switchable thread of work**—the atomic unit of *execution* in ASCP—defining a self-contained **Vector of Execution** directed toward a specific goal or inquiry.

A Stream:

- **MAY** contain Piles and arbitrary Artipoints.
- **MUST NOT** contain other Streams.
- **MUST** inherit governance from its parent Space unless explicitly overridden.
- Serves as the natural boundary for assigning execution roles such as `role::responsible`.

### **8.3.1 Canonical Form**

```asciidoc
[uuid, timestamp,
  [stream, "<stream title>", uri:"https://example.com/brief"]
]
```

### **8.3.2 Field Requirements (Normative)**

- **type** — **MUST** be `stream`.
- **label** — **SHOULD** identify the intended purpose of the execution thread.
- **payload** — **SHOULD** reference the Stream’s external representation (e.g., task brief, issue link) via `uri:`.

### **8.3.3 Required and Optional Attributes**

None required. Streams **MAY** include governance attributes such as `owner`, `writer`, `member`, and RACI roles.

### **8.3.4 Semantic Role (Informative)**

Streams provide bounded working sets of context so humans and agents can switch focus without inheriting cognitive overhead from broader organizational scopes. Prohibiting Streams from containing other Streams prevents execution fragmentation and preserves a clean boundary between *execution* (`Stream`) and *organizational containment* (`Space`).

## **8.4 Space Artipoint**

A **Space** (`space`) is a top-level **accountability container** representing teams, programs, departments, or strategic initiatives.

A Space:

- **MAY** contain Streams and subordinate Spaces.
- Implicitly defines an internal administrative coordination context (**“Stream Zero”**).
- Acts as the **root of governance inheritance** for contained Streams and Piles (or inherits from an enclosing Space).

### **8.4.1 Canonical Form**

```c
[uuid, timestamp,
  [space, "<space title>", uri:"https://example.com/charter"]
]
```

### **8.4.2 Field Requirements (Normative)**

- **type** — **MUST** be `space`.
- **label** — **SHOULD** meaningfully identify the accountability context.
- **payload** — **SHOULD** reference the Space’s authoritative external representation via `uri:`; **MUST NOT** embed grammar.

### **8.4.3 Required and Optional Attributes**

None required. Spaces **MAY** declare any governance, addressing, or inheritance-override attributes.

### **8.4.4 Semantic Role (Informative)**

Spaces establish long-lived accountability and ownership boundaries:

- **Recursive Accountability:** Spaces may contain subordinate Spaces to model multi-level organizational structures (e.g., organization → department → program), while contained Streams remain non-recursive execution threads.
- **Implicit Coordination Stream (“Stream Zero”):** Any Artipoint articulated directly into a Space—rather than into a named Stream—belongs to Stream Zero, providing a dedicated scope for Space charters, cross-cutting reference Piles, and administrative coordination.

## **8.5 Construct Evolution Semantics (Informative)**

Contextual Constructs can mature incrementally without losing history: a **Pile** of exploratory notes can be elevated into a **Stream** using `promotes` or `replaces`, and a **Stream** whose scope expands into ongoing organizational ownership can be promoted into a **Space**. Payloads typically evolve alongside scope—from empty on a Pile, to a project brief URI on a Stream, to an organizational charter URI on a Space.

# 9. **Addressing** Construct Artipoints

Addressing Constructs define reusable participant sets for use with other Coordination Constructs.

## **9.1 Identity Artipoint (Informational)**

Declares a human, agent, or system identity. Normative requirements are defined in **ASCP Trust and Identity Architecture**.

## **9.2 Group Artipoint**

A **Group** (`group`) is a **reusable, addressable participant set** that can be referenced by Spaces, Streams, Piles, Channels, or other Groups. Groups **MAY** contain explicit participants, nested Groups, or Virtual Groups (e.g., `@owners`, `@members`), and **MAY** carry role attributes governing stewardship of the Group itself. Groups **DO NOT** participate in structural inheritance.

A Group is immutable once instantiated; membership updates occur through subsequent annotation articulations referencing its UUID.

### **9.2.1 Canonical Form**

```c
[uuid, timestamp,
  [group, "<group name>",
   uri:"https://app.example.com/group/<group-id>"
  ]
]
```

### **9.2.2 Field Requirements (Normative)**

- **type** — **MUST** be `group`.
- **label** — **MAY** be empty; **SHOULD** contain a human-readable group name.
- **payload** — **MUST** be present as a quoted string or typed block (`uri:` **SHOULD** be used when referencing an external directory); **MUST NOT** embed grammar expressions.

### **9.2.3 Required and Optional Attributes**

None required. Optional attributes include:

- **Membership attributes:** `member + "<participant-uuid>"`, `member + "<group-uuid>"`, `member - "<participant-uuid>"`
- **Group management roles:** e.g., `role::responsible + "<uuid>"`, `owner := "<uuid>"`

## **9.3 Virtual Groups (Normative)**

A **Virtual Group** is a **symbolic identifier**—not an Artipoint—that resolves dynamically during governance evaluation to the current effective participant set of a role or privilege on the target Construct. Virtual Groups have no UUID, authorship, persistence, or DAG node.

### **9.3.1 Syntax**

```c
@members
@owners
@writers
@role::<role-name>
```

### **9.3.2 Defined Virtual Groups**

| **Virtual Group** | **Resolves To**                                                                                     |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `@members`        | The effective set of participants with `member` privileges on the Structure                         |
| `@owners`         | The effective set of participants holding the `owner` attribute                                     |
| `@writers`        | The effective set of participants permitted to articulate into the Structure (`writer` attribute)   |
| `@role::<role>`   | The effective set of participants assigned the specified RACI-style role (e.g., `@role::responsible`) |

### **9.3.3 Resolution Rules**

Virtual Groups **MUST**:

- **NOT** be instantiated as Artipoints, placed in payloads, or treated as Constructs,
- resolve during evaluation **after** local attributes, inheritance, `inherits :=` overrides, and explicit Group references are expanded,
- contribute only identities effective for the referenced source attribute after its denials and expirations have been applied,
- resolve recursively until only concrete Identity UUIDs remain in the **Effective Governance Set**.

The evaluator applies the destination attribute’s denials and expirations to its combined grants, including identities contributed by Virtual Groups. Virtual Groups **MUST NOT** reference other Virtual Groups directly.

### **9.3.4 Example (Informative)**

```c
role::consulted := "@members"
writer + "@role::responsible"
member - "@writers"
```

Consider a Construct with the assignment `writer + "@members"`. Alice’s membership is denied, Bob’s membership has expired, and Carol is an effective member. Only Carol receives a writer grant through `@members`. A separate writer grant to Alice remains effective unless denied or expired for `writer`. A writer denial for Carol excludes her from the writers while preserving her membership.

# **10. Channels as Governance-Controlled Distribution Construct**

A **Channel** (`channel`) is the ASCP **Distribution Construct** defining cryptographic delivery boundaries. Layer-3 evaluates Channel governance and **Keyframe** history together to determine which participants receive keys for a given cryptographic epoch, provisioning the resulting key tables to Layer-1 and Layer-0.

## **10.1 Channel Artipoints**

### **10.1.1 Canonical Form**

```bnf
[uuid, timestamp,
  [channel, "Hiring Team", "@HiringTeam"]
]
```

### **10.1.2 Required and Optional Attributes**

A Channel Artipoint requires no governance attributes beyond the core Artipoint structure. Cryptographic behavior is selected by the active Keyframe's `crypto_profile`, not by low-level cipher attributes on the Channel.

Channels **MAY** carry:

- **Governance attributes:** `member`, `writer`, `owner`, `role::*`, `deny::*`, and `expiration::*` to define who may articulate into the Channel, who participates in it, and when membership changes require a new Keyframe epoch.
- **`bootstrap`:** Boolean flag indicating whether this is the organizational `@bootstrap` Channel (see **ASCP Bootstrap Process and Channel Discovery**).

Layer-1 never parses Channel attributes directly; Layer-3 evaluates them alongside the active Keyframe and supplies evaluated key configuration downward.

## **10.2 Keyframes as Channel Cryptographic Epochs**

A **Keyframe** (`keyframe`) is a Layer-2 Artipoint declaring the cryptographic state of a Channel for a specific epoch. Keyframes:

- bind to the target Channel via `supports {channel-uuid}`,
- declare the epoch's `crypto_profile`,
- identify eligible recipients via `envelope::recipients`, and
- **MAY** carry a Channel Access Key (CAK) public JWK in their payload.

Each effective `envelope::recipients` entry identifies a recipient by Identity UUID. When the Keyframe payload contains CAK public JWK material, every effective entry **MUST** include a JWE carrying the recipient’s Channel Key Envelope (CKE). When the payload is empty, an entry **MAY** consist of the UUID alone. [ASCP Trust and Identity Architecture](./ascp-trust-and-identity-architecture.md) defines the entry encoding and CKE construction.

For new encryption operations, the active Keyframe is the newest articulated Keyframe supporting the Channel; a Keyframe **SHOULD** also declare `replaces` to make supersession lineage explicit. Layer-1 and Layer-0 treat Keyframes as opaque objects.

## **10.3 Layer-3 Responsibilities for Channel State (Normative)**

Layer-3 evaluators **MUST**:

1. **Evaluate governance attributes** on the Channel to determine participants, writers, owners, and role assignments.
2. **Determine when a new cryptographic epoch is required** due to membership additions/removals, rotation policy, or key compromise.
3. **Interpret Keyframe history** to identify the active epoch and retained historical epochs.
4. **Resolve eligible recipient sets** by expanding Groups, Virtual Groups, inheritance, denials, and expirations.
5. **Produce a recipient entry** for each eligible recipient as specified in Section 10.2. When the entry includes a CKE, wrap it using the public key of the recipient’s active Certificate authorized for `purpose::keyAgreement`.
6. **Provision Layers-1 and -0 with pure cryptographic configuration**, including active and historical Channel AES keys, CAK material (when present), identity certificates, trust anchors, and JOSE `kid` → key mappings.
7. **Enforce key-usage invariants**: encrypting new envelopes strictly under the active Keyframe while retaining historical keys for decryption.

Layer-3 **MUST NOT** rely on Layer-1 or Layer-0 to interpret Keyframes or evaluate governance rules.

## **10.4 Examples of Governance-Driven Channel Changes (Informative)**

- **Participant Added:** To grant a new member access to encrypted content starting at admission, Layer-3 issues a new Keyframe with a fresh encryption key. Providing the current epoch key instead also enables the member to decrypt earlier records encrypted with that key.
- **Participant Removed:** After a member is removed or denied, Layer-3 issues a new Keyframe that excludes the participant. It rotates the Channel encryption key if the Channel uses encryption and the CAK if one is in use.
- **Scheduled Rotation / Compromise Recovery:** Policy or incident response triggers a new Keyframe epoch with fresh key material, without re-encrypting historical log records.

# 11. RACI-Style Roles

ASCP adopts a minimal subset of the [RACI responsibility assignment matrix](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix) to express semantic accountability and participation expectations within a Structure. RACI roles do **not** grant cryptographic access, authorship rights, or Channel admission; they serve as governance metadata that applications and agents **MAY** interpret to drive workflows, approvals, and notifications.

## **11.1 Semantics**

```
role::responsible := "<participant-uuid>"
role::accountable := "<participant-uuid>"
role::consulted := "<participant-uuid>"
role::informed := "<participant-uuid>"
role::approver := "<participant-uuid>"
role::auditor := "<participant-uuid>"
role::observer := "<participant-uuid>"
```

- RACI roles participate in inheritance, `deny::*`, and `expiration::*` rules identically to other governance attributes.
- Layer-3 evaluation **MUST** include resolved role assignments in the Effective Governance Set.
- Each role assignment **MUST** reference an Identity UUID, a Group UUID, or a Virtual Group symbol defined in Section 9.3.2. Multiple concrete assignees for the same role are expressed as separate attribute assertions using standard attribute operators (`+`, `-`, `:=`).
- Authors **SHOULD** assign a single accountable participant per outcome. Multiple accountable assignees are valid.

## **11.2 Operational Guidance (Informative)**

- When an outcome has multiple effective `role::accountable` assignees, applications should represent all of them.
- `consulted`, `informed`, and `observer` act as semantic awareness indicators and never substitute for `member`, `writer`, or Channel key provisioning.

# **12. Inheritance Model**

Governance inheritance propagates semantic authority, participation, and RACI roles downward along **Contextual Construct containment edges**, establishing default expectations from enclosing accountability scopes while allowing explicit local overrides.

## **12.1 Encapsulation and Hierarchy Rules**

| **Structure** | **May Contain**                         | **May Be Contained By** | **Inherits From**                          |
| ------------- | --------------------------------------- | ----------------------- | ------------------------------------------ |
| **Space**     | Bookmarks, Piles, Streams, other Spaces | Parent Spaces           | Parent Space (unless overridden)           |
| **Stream**    | Bookmarks, Piles, document Artipoints   | Spaces                  | Parent Space (unless overridden)           |
| **Pile**      | Bookmark Artipoints                     | Streams or Spaces       | Parent Stream or Space (unless overridden) |
| **Group**     | Participants, Groups                    | Any Structure           | *N/A*                                      |

Only **structural containment edges** participate in inheritance evaluation.

## **12.2 Normative Inheritance Rules**

1. **Streams inherit from their parent Space.**
2. **Piles inherit from their parent Stream or Space.**
3. **Spaces inherit only from enclosing Spaces.**
4. **Groups do NOT inherit governance attributes.** Groups are Addressing Constructs defining *who* participates, not *where* work occurs; allowing Groups to inherit would conflate participant sets with contextual authority.
5. **Explicit local attributes override inherited values.**
6. **Denials (`deny::*`) override both local and inherited positive grants.**
7. **Expired grants (`expiration::*`) MUST be excluded once past their timestamp.**
8. **Inheritance MUST NOT cross** Channel boundaries, Group boundaries, or non-containment relations (such as `references` or `supports`).
9. **Payloads MUST NOT participate in inheritance evaluation.**

## **12.3 Explicit Inheritance Override**

```asciidoc
inherits := <structure-ref>
inherits := "default"
```

- When set to `<structure-ref>`, inheritance **MUST** be computed from that referenced Construct rather than the containment parent.
- When set to `default`, inheritance **MUST** follow the standard containment hierarchy in Section 12.1.
- If an explicit reference fails to resolve to a valid inheritance source, inheritance **MUST** terminate at the current Construct.

Local governance attributes apply in each case.

## **12.4 Evaluation Algorithm (Normative)**

Implementations **MUST** compute the **Effective Governance Set** for a Construct by executing these steps in deterministic order:

1. Gather local governance attributes on the Construct.
2. Determine the inheritance source using Sections 12.1 and 12.3.
3. Apply inherited attributes from the selected source, if any, subject to the local overrides in Section 12.2.
4. Expand referenced Groups recursively. If a reference points to a Group already on the current expansion path, that reference contributes no identities. Continue with the remaining entries. A Group reached on an independent path remains eligible for expansion. Carry any Virtual Group symbols encountered during expansion into step 5.
5. For each attribute, resolve its Virtual Group references using the effective source sets defined in Section 9.3.3. Complete steps 6 and 7 for each source attribute before using its set in a dependent attribute.
6. Apply the attribute’s explicit denials (`deny::*`) to its combined grants.
7. Remove the attribute’s expired grants (`expiration::*`) to obtain its effective set of Identity UUIDs.
8. Finalize RACI-style role assignments.
9. Emit the **Effective Governance Set**.

# 13. Security Considerations

All Articulation Sequences carrying governance semantics **MUST** be signature-verified and evaluated against RootCA-anchored identity provenance per **ASCP Identity & Trust**.

Governance evaluation **MUST** complete before Layer-3 provisions cryptographic state changes to Channels. While compromised or malicious governance articulations can alter semantic inclusion or exclusion at Layer-3, Layer-1 cryptographic boundaries remain strict: participants without valid epoch keys cannot decrypt protected Channel envelopes, and governance cannot retroactively revoke access to previously encrypted records.

# 14. Interaction with Bootstrap

Clients **MUST** follow the initialization and validation order defined in **ASCP Bootstrap Process and Channel Discovery**.

Bootstrap and ALSP may provisionally authenticate a first-contact session using newly encountered identity material, including sovereign credentials. Once bootstrap validation completes, durable recognition, binding, or publication of that material in repository history **MUST** satisfy the applicable trust rules and the governance authority requirements in Section 5.3.

# Appendix A — Examples (Informative)

## A.1 Group Composition Example

```
{ 10, 01a2605c-6e40-7000-8000-000000000001, 2026-12-10T14:30:00Z,
  [01a2605c-6e40-7000-8000-000000000002, 2026-12-10T14:30:00Z,
    [group, "Incident Response Team", uri:"urn:group:irt"] .
    (
      member + "01a2605c-6e40-7000-8000-446655440010",
      member + "01a2605c-6e40-7000-8000-446655440011",
      owner := "01a2605c-6e40-7000-8000-446655440012",
      role::responsible := "01a2605c-6e40-7000-8000-446655440010",
      role::accountable := "01a2605c-6e40-7000-8000-446655440012"
    )
  ];
  [01a2605c-6e40-7000-8000-000000000003, 2026-12-10T14:30:00Z,
    [group, "Ops Team", uri:"urn:group:ops"] .
    (
      member + "01a2605c-6e40-7000-8000-000000000002"
    )
  ];
}
```

## A.2 Inheritance Override Example

```
inherits := "default"
writer + "01a2605c-6e40-7000-8000-000000000013"
deny::writer := "01a2605c-6e40-7000-8000-000000000014"
```

## A.3 Virtual Group Use Case

```
role::consulted := "@members"
```