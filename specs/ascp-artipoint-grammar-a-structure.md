# **ASCP Artipoint Grammar: A Structure for Shared Cognition**

**Public Comment Draft -** *Request for community review and collaboration*

Version: 0.85 — Informational (Pre-RFC Working Draft)
December 2026

**Editors:** Jeffrey Szczepanski, Reframe Technologies, Inc.; contributors

# **1. Status of This Document**

This document is part of the ASCP specification suite and defines the Layer-2 grammar used to express immutable, addressable **Artipoint Expressions** within ASCP. It is published at this time to gather community feedback on the structure, clarity, and interoperability of the grammar, articulation patterns, and relationship declarations it defines.

This is **not** an Internet Standards Track specification. It has not undergone IETF review, has no formal standing within the IETF process, and is provided solely for early review and experimentation. Implementations based on this document should be considered **experimental**.

The key words “MUST”, “MUST NOT”, “SHOULD”, “SHOULD NOT”, and “MAY”, when used in this document, are to be interpreted as described in RFC 2119 and RFC 8174. Their use here is intended to convey the authors’ expectations for future interoperability profiles; the normative requirements are provisional and subject to change.

Feedback from implementers, protocol designers, distributed systems researchers, and security reviewers is explicitly requested to guide further development toward a future Internet-Draft.

# **2. Abstract**

This draft defines the Artipoint Grammar, the Layer-2 coordination syntax of the Agents Shared Cognition Protocol (ASCP). The grammar specifies the structure of **Artipoint Expressions**, expressed as immutable, timestamped, and author-attributed **Articulation Sequences** that represent authored Artipoints and relationship declarations for Layer-3 interpretation. This specification defines articulation patterns, operator forms, payload formats, and the ABNF required for deterministic parsing and interoperability.

# **3. Introduction & Background**

This Artipoint Grammar emerged in response to a fundamental gap in human-human and human-AI collaboration: the absence of durable, interpretable, and shared cognitive structure for coordination work. Most contemporary systems operate on ephemeral exchanges—messages, prompts, or transient memory updates—rather than persistent, structured meaning that makes collaborative work possible. What the web standardized for documents, ASCP seeks to standardize for **contextual coordination**.

This challenge connects directly to what the Computer-Supported Cooperative Work (CSCW) literature calls **"articulation work"**—the essential but often invisible work that cooperating individuals must perform to partition work into units, divide it amongst themselves, and reintegrate it after completion. Articulation work is all the work around cooperative work that makes it possible—a secondary work process that enables primary collaborative activities. In human-AI teams, this articulation work becomes even more critical as it must bridge fundamentally different cognitive architectures while maintaining shared understanding over time.

Traditional collaboration systems fail to capture the **auditable cognitive decisions** that constitute this articulation work. Instead of preserving the reasoning about *why* work is organized in particular ways, *how* pieces relate to each other, and *what* dependencies exist, they focus on content exchange. ASCP recognizes that effective collaboration requires a **persistent, shared cognitive substrate**—the immutable structure of how work gets organized, connected, and reasoned about.

We studied prior efforts in provenance modeling (W3C PROV), distributed content graphs (Merkle DAGs, IPFS), semantic triple stores (RDF), and collaborative data models (CRDTs). While each informed our thinking, no prior art addressed the dual needs of:

1. **Expressing structured cognitive intent** in a form that is both deterministically machine-parseable and also fully human-relatable
2. **Supporting co-evolution of meaning** across humans and agents, while preserving an immutable, auditable record of articulation decisions

Where RDF emphasizes universal description and Merkle DAGs emphasize verifiability, the Artipoint Grammar emphasizes **semantic articulation**—the ability to express and preserve the shape of collaborative reasoning itself. This grammar sits between language and logic: minimal enough to be used conversationally, yet structured enough to support collaborative reasoning and interoperable contextual memory at scale.

The result is a system that captures not just the final state of collaborative work, but the complete history of articulation decisions that built that shared understanding—creating a foundation for true shared cognition between humans and intelligent agents.

## 3.1 Coordination Invariant (Informative)

ASCP represents coordination exclusively through **immutable, append-only articulation**.

Context is never modified, deleted, or overwritten. All evolution of meaning, structure, or relevance is expressed solely by the creation of additional Artipoint Expressions and relationship declarations. While interpretations of context may change over time, the historical record of articulation remains complete, addressable, and auditable.

This invariant applies uniformly across all articulation patterns and operator forms defined in this specification.

## 3.2 Terminology Reference

Terminology in this document follows the definitions established in the **ASCP Terminology Primer**, particularly the distinction between **Artipoints** (semantic units) and **Articulation Statements** (acts of coordination).

# **4. Structural Model of the Grammar**

The Artipoint Grammar defines a minimalist syntax for representing **acts of articulation** that introduce cognitive atoms—called Artipoints—as immutable, addressable statements. One or more **Articulation Statements** form an **Articulation Sequence**, where each Articulation Statement is a semicolon-terminated line that captures a complete, atomic declaration of intent or structure.

#### Layering boundary and derived coordination DAG

The **coordination DAG** is a Layer-3 derived semantic structure assembled by interpreting Layer-2 Articulation Statements. It has two types of elements:

- **Nodes:** semantic Artipoints represented by Articulation Statements
- **Edges:** verb-operator articulations that connect those nodes

The Layer-2 grammar does not itself materialize or evaluate the coordination DAG. It defines the canonical syntactic forms from which Layer-3 derives the DAG. In that derived structure, Artipoints and relationship declarations are append-only and historical: once represented in articulated history, they remain addressable for the lifetime of the system. No articulation removes or mutates existing Artipoint representations or relationship declarations; all change is represented by additional Articulation Statements.

The grammar is intentionally flat: **there is no nesting** within expressions. All composition is represented via references to previously defined Artipoints using their UUID, giving Layer-3 the information needed to derive a Directed Acyclic Graph (DAG) of shared cognition. This approach enables:

- Machine-readable and human-relatable cognitive statements
- Individual referenceability and auditability
- Incremental composition into complex structures
- Stream-compatible, line-by-line processing
- Decentralized distribution via ASCP Channels

ASCP’s core innovation is recognizing that collaboration requires a **persistent, shared cognitive substrate**—the articulated structure of how work is organized, connected, and reasoned about—distinct from the content itself. ASCP records the articulated structure of coordination: decisions about relevance, relationship, dependency, and organization, independent of the underlying content. This scaffolding persists and remains auditable even as underlying documents and data evolve.

Articulation Statements are interpreted by Layer-3 in Layer-0 log order; the ordering constraints for this interpretation are defined in Section 9.

#### Representation vs interpretation effects

For the purposes of this specification, it is essential to distinguish between:

- **Layer-2 relationship declarations**, which describe the syntactic form by which an Articulation Statement represents an Artipoint or a labeled relationship; and
- **Layer-3 interpretation effects**, which describe how articulated relationships are interpreted when deriving graph structures and materialized views within a given context.

The Artipoint Grammar defines representation and relationship-declaration forms only. Interpretation effects, including activation, masking, prioritization, supersession, or displacement, are deterministic Layer-3 rules applied over those representations and **MUST NOT** modify the articulated history from which derived structures are assembled.

This distinction is relied upon throughout the operator interpretation constraints defined in Section 8.

## 4.1 The Reference Principle

Key design insight: **Artipoints capture cognitive structure, not dynamic content itself**.

When an Artipoint needs to incorporate evolving content—documents, databases, real-time streams—that mutable state lives externally and is referenced through URIs in the payload. This is the **"bookmark pattern"**: rather than embedding a 50-page research paper directly, the articulation represents a statement about it with a URI to the external document. The paper may be updated, moved, or versioned, but the authored relationship between paper and project remains immutable and auditable in articulated history.

Within an Articulation Sequence, each Artipoint Expression follows this non-normative pattern:

```
[uuid, timestamp, articulation-pattern];
```

Where the `articulation-pattern` enables four fundamental types of articulation patterns: instantiation (creating new cognitive atoms), annotation (enriching existing ones), connection (linking atoms), and construction (creating and linking simultaneously).

## 4.2 **Expression of Coordination Relationships**

Verb-operators are the **only** grammar mechanism that declare coordination relationships for Layer-3 DAG derivation.

Attributes and payloads MAY reference other Artipoints by UUID, but such references do **not** declare structural edges and do **not** participate directly in derived DAG topology. Only connection and construction expressions using verb-operators declare coordination relationships.

## **4.3 Externalized Context Principle (Informative)**

The Artipoint Grammar enforces a strict separation between **articulated structure** and **embedded content**.

All contextual meaning—such as grouping, scope, precedence, supersession, evolution, or relevance—MUST be expressed through **relationship declarations between Artipoints** that Layer-3 can interpret, never by embedding structure or semantics inside payloads.

Payloads are intentionally opaque to the grammar. They serve as anchors to external or domain-specific content, while all composition, interpretation, and coordination meaning arises exclusively from:

- the immutable sequence of Articulation Statements,
- the directed relationships introduced by operators, and
- the positions of those Artipoints within Layer-3 derived structures.

This design ensures that contextual meaning remains durable, auditable, and interoperable even as referenced content evolves independently. The grammar therefore captures the **persistent cognitive scaffolding** of collaboration, rather than transient or mutable state.

## **4.4 Immutability in Practice**

Because Artipoints capture the persistent cognitive substrate rather than dynamic content, each statement becomes a permanent, auditable decision point in articulated history. This design enables rich collaborative histories: an AI agent's relevance judgment, a human's organizational decision, or a team's dependency mapping all accumulate as an immutable record—even as the documents, data, and deliverables they reference continue to evolve externally.

**Fully formed Articulation Sequence Example**: The following example demonstrates a complete Articulation Sequence (as defined in Section 5.3) showing how an AI agent articulates a reference to a research paper rather than embedding the paper's text itself.

```clike
{ 1234, 018e8c5a-3b2f-7890-abcd-ef1234567890,
  [ 018e8c5a-4d12-7a3c-9f2e-8b7c6d5a4321, 2024-03-15T14:30:22.123Z,
    [ bookmark,
    "Attention Mechanisms in Transformer Models",
    uri:"https://arxiv.org/abs/2023.12345" ]
  ] supports <relevant-stream-uuid>;
}
```

This creates a permanent record: "this agent determined this paper was highly relevant to this project at this moment." The paper may be updated or moved, but the cognitive judgment—the structural relationship between paper and project stream—remains immutable and traceable.

## 4.5 Coordination Contexts (Informative)

Artipoint type labels—such as Spaces, Streams, Piles, or other aggregate types—are semantic hints only. They carry no structural meaning at Layer-2. Layer-3 derives structure exclusively from explicit verb-operator articulations.

In this specification, all structural grouping is represented explicitly through hierarchical parent–child relationships established by operators. No implicit or global scope semantics exist.

## 4.6 Structural Benefits

This design enables teams to work within a common cognitive structure while maintaining appropriate privacy and scope. Team members contribute to articulated history from which Layer-3 derives the shared structure of how work is organized, while potentially having private branches and nodes that others cannot see. Everyone benefits from the structural coherence without sacrificing information security or cognitive autonomy.

The result is true **shared cognition**: not just exchanging messages or files, but building and evolving a persistent, jointly-accessible model of how the work itself is structured and interconnected.

# **5. Core Articulation Elements**

## **5.1 Artipoint Expression**

The core normative grammatical representation of an Artipoint Expression is as follows:

```bnf
artipoint-expression = "[" uuid "," timestamp "," articulation-pattern "]"

```

**Fields:**

- **uuid**: A UUIDv7 ([RFC 9562, Section 5.7](https://www.rfc-editor.org/rfc/rfc9562.html#section-5.7)) identifying the Statement and any Artipoint it introduces.
- **timestamp**: This contains the RFC 3339 UTC timestamp for the time of articulation.
- **articulation-pattern**: One of four supported articulation patterns (see below)

These fields are required in the authored Expression. Appendix D specifies receiver behavior when a field is malformed or missing.

## 5.2 Articulation Statement

Each Articulation Statement is a single, semicolon-terminated line (called an `artipoint-statement` in the formal grammar):

```bnf
articulation-statement = artipoint-expression ";" [ end-of-line ]

```

The Articulation Statement forms a "Cognitive Atom"—an atomic **act of articulation** that captures a specific coordination assertion made by an author at a specific time, represented as the introduction, relationship, annotation, or construction of one or more Artipoint Expressions.

## 5.3 Articulation Sequences

One or more Articulation Statements are then logically formed into an `articulation-sequence`:

```abnf
articulation-sequence = "{" sequence-header ","
                            1*(articulation-statement)
                        "}"
```

where the `sequence-header` is defined as:

```clike
sequence-header = seq-id "," author [ "," timestamp ]
```

The sequence header is an ordered tuple containing:

- **seq-id** — An unsigned 64-bit sequence identifier (see Section 5.3.1)
- **author** — A UUID reference to an Identity Artipoint (see Section 5.3.2)
- **timestamp** — An optional RFC 3339 UTC timestamp (see Section 5.3.3)

All Articulation Statements within a sequence **MUST** share the same author. The sequence is passed from Layer-2 to Layer-1 Channels for distribution, where the author's credentials secure the sequence.

### **5.3.1 Sequence Identifier Semantics**

The `seq-id` field is an author-scoped sequence identifier. It supports correlation, local tracking, acknowledgement, and operational diagnostics for Articulation Sequences. It is not an ordering counter.

The `seq-id` field has the following normative requirements:

- **Scope:** The `seq-id` is scoped to the author. The tuple `(author, seq-id)` identifies a sequence for correlation purposes.
- **Generation:** New `seq-id` values generated by an ASCP implementation **MUST** be drawn uniformly from a cryptographically strong random source over the unsigned 64-bit identifier space.
- **Canonical Presence:** A canonical Articulation Sequence **MUST** contain a `seq-id` before it is rendered, signed, hashed, or passed to Layer-1 Channels.
- **Draft Assignment:** A Layer-2 renderer **MAY** accept a pre-canonical draft sequence without a `seq-id`. If it does, the renderer **MUST** assign a valid `seq-id` before emitting canonical bytes and **MUST NOT** modify the assigned value after canonical rendering begins.
- **Ordering Semantics:** The `seq-id` **MUST NOT** be used to alter interpretation or replay order. Interpretation order is determined solely by Layer-0 log order as specified in Section 9.
- **Identity Semantics:** The tuple `(author, seq-id)` **MUST NOT** be treated as the durable graph identity of an Articulation Statement or as a Layer-2 replay deduplication key.
- **Data Type and Range:** The value **MUST** be an unsigned 64-bit integer in the range `0` to `18446744073709551615` (inclusive).
- **Validation:** Values outside the specified range **MUST** cause Layer-2 grammar validation to fail. Validators **MUST NOT** require `seq-id` values for a given author to be consecutive or monotonic.

### **5.3.2 Sequence Author**

The author field **MUST** contain a UUID reference to a valid Identity Artipoint. An Identity Artipoint is a Security Construct Artipoint that declares the existence of a participant—whether human, agent, or system component—with persistent, verifiable identity. This design ensures that authorship becomes an integral part of articulated history: sequences and their contained statements are always authored, and authors are themselves first-class Artipoints under Layer-3 interpretation.

Validation of signatures, key relationships, and authorship correctness is defined in the ASCP Channels and ASCP Identity specifications. External identifiers such as email addresses, DIDs, or URLs **SHOULD** be stored as attributes within the Identity Artipoint and **MUST NOT** appear directly in the author field.

The Artipoint Grammar expresses **what is being articulated**, not **who is permitted to articulate**, **who must receive it**, or **how it is enforced**. The grammar captures canonical representation of authorial intent only. Questions of permission, authority, participation, accountability, and meaning are articulated separately as governance metadata and interpreted by Layer-3. Questions of delivery, visibility, and cryptographic access are handled exclusively by ASCP Channels. This separation allows the grammar to remain minimal, deterministic, and universally parseable, while supporting rich coordination interpretation through composition rather than control logic.

### **5.3.3 Sequence Timestamp**

The optional sequence timestamp represents the time of articulation sequence assembly and is advisory only. It provides a timestamp for the sequence distinct from the timestamps of individual Articulation Statements contained within.

## **5.4 Statement Recipients (Informational)**

The Artipoint Grammar defines the representation of Artipoint Expressions and Articulation Sequences, but it **does not encode explicit recipients** or perform any distribution or access-control function.

However, **governance itself is articulated through Artipoints**. Membership attributes, group definitions, and inheritance rules (normatively defined in the *ASCP Governance & Access Control* specification) determine **who is contextually part of a Space, Stream, or other collaborative structure**. These governance statements express the *semantic audience*—that is, who *ought* to participate in the coordination context.

Actual delivery, visibility, and privacy are enforced solely by **ASCP Channels** (normatively defined in the *ASCP Channels: Secure Distribution Layer* specification). Channels determine **who receives, stores, and can decrypt** an Articulation Sequence.

In short:

- **Governance Artipoints** and **Attributes** express *who is included* in a collaborative scope;
- **Channels** where Articulation Sequences are distributed enforce *who actually receives* articulated statements.

This maintains strict layering: governance and semantic interpretation live at Layer-3, articulation representation lives at Layer-2, while distribution and access-control are implemented via Layer-1.

# **6. Articulation Patterns**

The true power of Artipoints emerges through **composition**—how individual cognitive atoms combine under Layer-3 interpretation to form complex, interconnected structures. Each of the four articulation patterns defined below serves a distinct representational role:

- **Instantiation** represents new Artipoints—the foundational cognitive atoms that represent tasks, documents, insights, or any meaningful unit of thought
- **Connection** declares directed relationships between existing Artipoints, representing dependencies, associations, or interpretive links
- **Construction** combines instantiation and connection in a single statement, simultaneously representing a new Artipoint and linking it to existing context
- **Annotation** enriches existing Artipoint representations with metadata, state updates, or additional information without declaring graph topology

Together, these patterns enable incremental, collaborative construction of knowledge structures. An AI agent might instantiate a research task, connect it to relevant prior work, while a human collaborator annotates it with priority metadata. Each action adds to the permanent, auditable record of how the cognitive structure evolved—creating not just the final graph, but a complete history of the reasoning process that built it.

This compositional approach means that complex cognitive artifacts—project plans, research syntheses, collaborative decisions—emerge naturally from the accumulation of simple, atomic statements over time.

The following normative sub-sections detail each distinct kind of articulation one can make along with the associated grammar.

## **6.1 Instantiation**

```bnf
instantiation = "[" artipoint-type "," label "," payload "]" [ "." attribute-list ]

```

Declares a typed and labeled unit of meaning with an embedded or referenced payload.

- **type**: An unquoted identifier such as `task`, `task_state`, or `channel-ref`. The first character is an ASCII letter. Each subsequent character is an ASCII letter, digit, period, underscore, or hyphen. Types are not reserved keywords; they are open-ended domain vocabulary. New types MAY be introduced by an implementation to suit application-specific needs. Common types are defined in the Default Symbol Dictionary for efficient encoding, but implementations are not constrained to this set.
- **label**: A human-readable title or descriptive caption. Implementations **MAY** display this in a manner similar to how the title of browser bookmark is typically rendered.
- **payload**: The main content—can be a typed embedded inline structure (ie: typedBlock), literal numeric value using various encodings, or an ordinary quoted UTF-8 string which would typically be a URL.
- **attribute-list**: Optional semantic metadata. See the section on Artipoint Attributes.

## **6.2 Annotation**

```bnf
annotation = uuidReference "." attribute-list

```

The subject of an Annotation **MUST** be an Artipoint. Its attributes apply to the Artipoint identified by the subject UUID. Used for modification, enrichment, or contextual update to prior context. Annotations and operators on them are fully explained in the **Artipoint Annotation Attributes** section.

## **6.3 Connection**

```bnf
connection = uuidReference verb-operator uuidSet

```

Declares a relationship between an existing source Artipoint (LHS) and one or more existing target Artipoints (RHS) using a verb-operator.

A connection:

- **MUST** publish its relationship effects together, including those that survive recovery under Appendix D.
- **MUST NOT** create a new Artipoint. Only construction or instantiation expressions create new Artipoints.
- **MUST** declare relationships according to the operator interpretation constraints, including any hierarchical parent–child relationships associated with that operator.
- Any visibility effects, including Sibling Displacement Behavior (SDB), are interpreted during the visibility phase defined in Section 8 and MUST NOT modify articulated history.

See Section 8 for detailed definitions of hierarchical and Sibling Displacement Behavior effects.

## **6.4 Construction**

```bnf
construction = instantiation verb-operator uuidSet

```

A construction expression creates a new Artipoint and establishes a relationship with one or more existing Artipoints (RHS) using a verb-operator.

Atomicity applies to the effects published for a Construction. When Appendix D specifies partial recovery, the interpreter MUST publish all surviving effects in one step.

A construction:

- **MUST** be represented atomically as a single articulation event with no intermediate states. The new Artipoint instantiation and operator declaration occur in one inseparable operation.
- **MUST NOT** be treated as two separate operations (instantiation followed by connection).
- **MUST** declare all relationships through operator interpretation constraints, including the new Artipoint's initial hierarchical placement where applicable.
- Any visibility effects, including Sibling Displacement Behavior (SDB), are interpreted during the visibility phase defined in Section 8 and MUST NOT depend on any special “birth context.”

See Section 8 for the definitions of hierarchical and Sibling Displacement Behavior effects.

# **7. Payloads and Typed Blocks**

## 7.1 Payload Types

The normative pattern for the payload of an Artipoint MUST be formed according to the following:

```bnf
payload = quoted-string / typedBlock / scalar-value

typedBlock = payload-type ":" ( jsonObject / quoted-string / scalar-value )

payload-type = "json" / "string" / "uri" / "data" / "uuid" / future-type

jsonObject = "{" *CHAR "}" ; A balanced JSON object per RFC 8259

future-type = ALPHA *(ALPHA / DIGIT)

```

The payload field, used in both instantiations and attribute values, **MUST** conform to one of three forms as defined in the grammar above:

- A `quoted-string`
- A `typedBlock` (e.g., `json:`, `uuid:`, `uri:`, `string:`, or `data:` followed by the value)
- A `scalar-value` (numeric literals: integers, hexadecimal, or binary constants)

### 7.1.1 Type Safety and Semantic Correctness

The simple `quoted-string` form is syntactic shorthand for the `string:` typed block pattern. Implementations **MUST** interpret bare quoted strings as string-typed content.

When representing semantically-typed values, the appropriate typed block form **MUST** be used:

- **UUIDs** **MUST** use the `uuid:` prefix (e.g., `uuid:"550e8400-e29b-41d4-a716-446655440000"`)
- **URIs and URLs** **MUST** use the `uri:` prefix (e.g., `uri:"https://example.org/resource"`)
- **Structured data** **MUST** use the `json:` prefix when representing JSON objects
- **Arbitrary binary or opaque data** **SHOULD** use the `data:` prefix

Bare quoted strings **MUST NOT** be used to represent UUIDs, URIs, or other semantically-typed values. This ensures type safety, enables proper validation, and allows implementations to apply type-specific processing (e.g., URI resolution, UUID canonicalization).

Implementations **MAY** reject payloads that use bare quoted strings where typed blocks are semantically required, or **MAY** issue warnings while treating them as opaque string content.

## 7.2 JSON Payloads

The `jsonObject` pattern is intentionally opaque to the ASCP grammar. The Layer-2 parser identifies only the outer `{ ... }` boundaries and consumes everything between as a JSON payload. ASCP requires that these braces form a syntactically balanced region so the payload can be correctly delimited, but it does not enforce JSON's internal structure or semantics. JSON payloads are marked with a `json:` prefix and, when interpreted, must be well-formed JSON objects per [RFC 8259](https://datatracker.ietf.org/doc/html/rfc8259). All whitespace, formatting, and JSON-specific validation is handled externally. This separation keeps the ABNF grammar focused on articulation structure while allowing full JSON flexibility.

## **7.3 No Expressions in Payloads**

Expressions **MUST NOT** appear inside payloads. Payloads are opaque content-bearing structures and cannot contain instantiation, annotation, connection, or construction expressions. Composition occurs **only** via referencing previously articulated Artipoints through UUIDs. Implementations **MUST** reject or treat as invalid any payload that attempts to embed grammar-level expressions.

## **7.4 Payload Type Extensibility**

The standard payload types (`json`, `string`, `uri`, `data`, `uuid`) are fixed and defined by this specification. Custom payload types MAY be used for experimental or domain-specific purposes and, if proven valuable, MAY be incorporated into future versions of this specification. Implementations encountering unrecognized payload types SHOULD treat the typed block as opaque content and preserve it without interpretation.

# 8. Articulation Operator Taxonomy and Interpretation Constraints

This section defines the operator forms used by Layer-2 Articulation Statements and the deterministic Layer-3 interpretation constraints associated with those forms. The canonical coordination log serves as the sole source of truth for interpretation, and derived projection and visibility rules MUST NOT mutate articulated history.

## 8.1 General Principles

Verb-operators declare **coordination relationships** between Artipoints through append-only, immutable, and deterministic forms. Their principles are:

- **Declarative Only:** Operators state relationships; they do not execute behavior, enforce policy, or encode workflow logic.
- **Append-Only Representation:** Operators **MUST NOT** modify, delete, or overwrite any existing Artipoint representation or relationship declaration. Each operator invocation adds a new declaration to articulated history.
- **Representation vs Interpretation:** Operators define Layer-2 relationship declarations. Any masking, supersession, prioritization, or displacement behavior is a Layer-3 interpretation effect and **MUST NOT** alter articulated history.
- **Determinism:** Given an identical articulation history replayed in the same Layer-0 log order, all conforming implementations MUST derive identical hierarchical edge sets, forest projections, visibility results, and Layer-3 interpretation outcomes.
- **Forward Compatibility:** Operators MAY be extended with future verbs. Unrecognized operators **MUST** be admitted to the log and treated as **no-op** with respect to derived relationship and interpretation effects, while remaining fully addressable.

## 8.2 Interpretation Order

Layer-3 interpretation of operator declarations proceeds through three deterministic, sequential phases, each building upon the output of the previous:

1. **DAG Derivation:** For the log prefix being evaluated, derive canonical nodes from Layer-2 representations and accept hierarchical edges in canonical declaration order according to §8.4.2. The resulting DAG is the input to forest projection.
2. **Hierarchical Forest Projection:** Interpret hierarchical operators in log order to project a "forest of trees" structure from the DAG. This phase organizes canonical nodes into parent–child relationships and determines occurrence placement within the forest. Output: a hierarchical forest where each canonical node may have multiple occurrences across different tree positions. This projection depends entirely on Phase 1's DAG and establishes the structural hierarchy for Phase 3.
3. **Visibility and Masking Application:** Apply visibility and masking rules from Sibling Displacement Behavior (SDB) operators in log order. This phase determines which occurrences remain visible, which are masked, and which are superseded based on operator interpretation constraints. Output: final visibility state for each occurrence. This phase depends on Phase 2's forest structure and does not modify the DAG or forest topology—only visibility.

No phase backtracks or modifies earlier results.

## 8.3 Operator Taxonomy

### 8.3.1 Hierarchical Operators

A hierarchical operator declares a candidate parent–child relationship between canonical nodes.

For an articulation:

```
[LHS] <hierarchical-operator> {RHS};
```

the interpreter MUST determine the parent and child for each RHS member according to the following table and apply the edge acceptance rule in §8.4.2.

| Operator    | Type                 | Hierarchy Effect                       |
| ----------- | -------------------- | -------------------------------------- |
| `assembles` | Construction         | LHS is parent of RHS                   |
| `adds`      | Structural Inclusion | LHS is parent of RHS                   |
| `groups`    | Collection           | LHS is parent of RHS (flat collection) |
| `supports`  | Strong Subordinate   | LHS is child of RHS                    |
| `annotates` | Weak Subordinate     | LHS is child of RHS                    |
| `extracts`  | Derivation           | LHS is child of RHS                    |

### 8.3.2 Non-Hierarchical Operators

The following operators affect Layer-3 interpretation or visibility only and MUST NOT create or modify parent–child relationships:

| Verb       | Type                  | Hierarchy Effect | SDB? |
| ---------- | --------------------- | ---------------- | ---- |
| references | interpretive link     | None             | No   |
| replaces   | interpretive override | None             | Yes  |
| promotes   | elevation             | None             | No   |
| removes    | structural exclusion  | None             | Yes  |

See §8.5 for the interpretation constraints of Sibling Displacement Behavior (SDB).

## 8.4 Forest Projection Model

The Forest Projection Model describes how the immutable canonical log (Phase 1, §8.2) is interpreted into a hierarchical forest structure (Phase 2, §8.2). This model distinguishes between **canonical nodes**—the immutable interpreted entities that never change—and **occurrences**—the placements of those nodes within the projected forest. The forest construction process is deterministic and mandatory: it depends solely on hierarchical operator interpretation constraints applied in canonical log order, and it is completely unaffected by visibility rules (Phase 3, §8.2), which are applied non-destructively afterward. The result is a proper forest of trees where canonical nodes may be shared across multiple hierarchical contexts, enabling reference stability and semantic identity without introducing cycles or violating tree structure.

### 8.4.1 Canonical Nodes and Occurrences

A **Canonical Node** is the immutable log entity representing a single Artipoint. Canonical nodes are never modified, deleted, or reordered; they form the permanent record of what was articulated.

An **Occurrence** is a placement of a canonical node within the projected forest structure. The occurrence relationships form a proper **forest of trees**, where each occurrence MUST have exactly one parent. Traversing upward from any occurrence reaches exactly one root per tree, ensuring that the forest is acyclic and properly structured.

However, the same canonical node may appear as multiple distinct occurrences in different branches or trees. For example, a document artipoint may appear as a separate occurrence within three different workstreams, each with its own parent and position in the hierarchy. This design enables shared semantic identity and reference stability across multiple independent hierarchical contexts without introducing cycles or violating tree structure. A single canonical node can thus serve as a stable reference point across multiple organizational or collaborative boundaries, while each context maintains its own local hierarchical relationships.

### 8.4.2 Forest Construction Algorithm

Process hierarchical declarations in canonical log order (§9). Evaluate each RHS member independently. For each candidate parent→child edge whose endpoints resolve to Artipoints in the log prefix being evaluated:

1. Determine the parent and child according to §8.3.1.
2. If the parent and child identify the same Artipoint, or if the child already reaches the parent through previously accepted hierarchical edges, the interpreter **MUST** omit the hierarchical effect for that member.
3. Otherwise, accept the edge in the canonical hierarchy.

Project the accepted edges into forest occurrences. The reachability test uses Artipoint identities before projection, so a child may have several parents. Omitting an edge preserves the authored declaration, the Artipoint introduced by a Construction, and the independent evaluation of its other members. Section 9.4 governs unresolved endpoints.

This construction phase is deterministic because it depends **solely** on hierarchical operator interpretation constraints applied in canonical log order. The algorithm is **explicitly unaffected** by Sibling Displacement Behavior (SDB) rules, which are applied only during the subsequent visibility evaluation phase (§8.5).

The outcome of this phase is a **forest of tree occurrences**. Because the same canonical node may be referenced by multiple hierarchical operators, a single canonical node can appear as multiple distinct occurrences in different trees, each with its own parent and position. All parent–child relationships are fully materialized and deterministic.

### 8.4.3 Unorganized Nodes

An unorganized node is a canonical node with zero parent edges and zero child edges after forest construction.

In the canonical projection, each unorganized node MUST appear as a separate single-node tree within the forest. This ensures deterministic, interoperable forest structure across all conforming implementations.

Implementations MAY optionally introduce a virtual root occurrence in the view projection to group unorganized nodes for client processing convenience. This virtual root exists in the view layer only and MUST NOT modify the derived DAG.

## 8.5 Sibling Displacement Behavior (SDB)

Visibility is evaluated for the direct children of each parent occurrence. A parent can hide a child through removal, and one sibling can displace another through replacement.

### 8.5.1 Definition of Siblings

Two occurrences are siblings if and only if:

- They are distinct child occurrences,
- Under the same parent occurrence in the projected forest.

Sibling Displacement Behavior (SDB) evaluation is performed for all parent occurrences in the forest during visibility computation. Whether a parent occurrence is itself ultimately visible does not affect the evaluation of SDB among its children.

Displacement by `replaces` MUST be evaluated only among distinct direct siblings under the same parent occurrence.

### 8.5.2 SDB-Capable Operators

The following operators exhibit Sibling Displacement Behavior:

- `replaces`
- `removes`

`promotes` does not produce SDB.

### 8.5.3 Replace Semantics

For an articulation:

```
[A] replaces {B};
```

For every parent occurrence P where A and B are distinct direct siblings, this declaration masks B under P, subject to the log-order rule in §8.5.5.

Hiding applies only within that specific parent occurrence and MUST NOT propagate to other occurrences of B under different parents.

### 8.5.4 Remove Semantics

For an articulation:

```
[P] removes {C};
```

The child occurrence of C under P MUST be hidden. No hierarchical edges are deleted. Other occurrences of C under different parents are unaffected.

### 8.5.5 Visibility Computation

Visibility is computed deterministically for every occurrence in the projected forest, using canonical log order as the sole authority.

For each parent occurrence P and each direct child occurrence C under P, C is hidden under P if and only if either condition holds:

1. An applicable `P removes {C}` declaration hides C under P (§8.5.4).
2. C has a distinct sibling D under P, and the latest `replaces` declaration in canonical log order between C and D is `D replaces {C}` (§8.5.3).

If a child occurrence C is hidden, the subtree rooted at C remains navigable in the view. Visibility flags for nodes within that subtree are still computed independently by SDB rules and MUST NOT be forcibly overridden by parent visibility.

Visibility evaluation MUST NOT modify derived nodes, derived edges, or forest topology.

## 8.6 Detailed Description of each Operator

The operators described below appear within **Articulation Statements** as defined in Section 5. Layer-3 evaluates visibility in the projected forest as specified in §8.5. Removal acts on a direct child of the addressed parent. Replacement acts between distinct siblings under a common parent occurrence.

For clarity, the examples in the subsections below show individual articulation statements. In practice, per the grammar defined in Section 5.1, all such statements appear within an enclosing `articulation-sequence` that includes a `sequence-header` as defined in Section 5.3.

### 8.6.1 references

Declares that the LHS Artipoint refers to each RHS Artipoint without implying dependency, structural inclusion, or ordering semantics.

Example:

```
[uuidA, 2025-07-28T10:00Z,
  [decision,
     "Proceed with option B",
     uri:"https://workspace/docs/discussion-summary"]
  references {uuidB}
];
```

*A decision references a prior discussion point.*

### 8.6.2 replaces

The RHS remains part of the derived coordination DAG. Where LHS and RHS occur as distinct direct siblings, §8.5.5 determines which occurrence is masked.

Example:

```
[uuidA, 2025-07-28T10:10Z,
  [document,
     "Final Draft",
     uri:"/docs/final.pdf"]
  replaces {uuidOldDraft}
];
```

*A new document replaces an older version.*

### 8.6.3 extracts

Declares that the LHS Artipoint is a derived or excerpted sub-part of each RHS Artipoint, establishing a directional hierarchical dependency where LHS is a child of RHS. The RHS remains active and unmasked.

Example:

```
[uuidA, 2025-07-28T10:20Z,
  [snippet,
     "Key passage from study",
     uri:"https://papers.ai/conference2025/paper42#passage26"]
  extracts {uuidDoc}
];
```

*A snippet is extracted from a full document.*

### 8.6.4 groups

Declares that the LHS Artipoint is a flat collection of RHS items without order semantics.

Example:

```
[uuidA, 2025-07-28T10:30Z,
  [pile,
     "Articles for Review",
     uri:"https://mycompany.com/pileState.pile"]
  groups {uuid1, uuid2, uuid3}
];
```

*A pile groups together several items without implying order or structure.*

### 8.6.5 assembles

Declares that the LHS Artipoint is a structured whole composed of RHS items with hierarchical containment and preserved order.

Example:

```
[uuidA, 2025-07-28T10:40Z,
  [agenda,
     "Monday Sync Agenda",
     uri:"https://calendar.company.com/agenda/monday-sync"]
  assembles {uuidTopic1, uuidTopic2}
];
```

*An agenda is assembled from individual discussion points.*

### 8.6.6 promotes

Declares that the LHS Artipoint is an elevated form of RHS, establishing an interpretive relationship without affecting hierarchy, visibility, or displacement.

Example:

```
[uuidA, 2025-07-28T10:50Z,
  [stream, "Live Workstream", uuidOldPile] promotes {uuidOldPile} ];
```

*A stream promotes an earlier pile, establishing an interpretive elevation relationship without altering hierarchy or visibility.*

### 8.6.7 annotates

Declares that the LHS Artipoint is a comment or enrichment on RHS. RHS remains active and unmasked.

Example:

```
[uuidA, 2025-07-28T11:00Z,
  [comment,
     "Needs clarification",
     uri:"https://workspace/docs/proposal-draft"]
  annotates {uuidTarget}
];
```

*A comment annotates a document or statement.*

### 8.6.8 supports

LHS is a functional subcomponent or enabler of the RHS. Use for required substructure or infrastructural dependency. Declares LHS as a required subcomponent enabling RHS. Dependency is directional.

Example:

```
[uuidA, 2025-07-28T11:10Z,
  [scene, "Initial Scene",
    json:{
      "timestamp": "00:00:00",
      "scene": "intro",
      "camera": "static",
      "caption": "Welcome to the session"
    }
  ] supports {uuidStream}
];
```

*A scene supports a stream.*

### 8.6.9 adds

Declares that RHS items are now included in the LHS structure through post-facto grouping.

Example:

```
uuidPile adds {uuidNewDoc};
```

*Adds a document to an existing pile.*

### 8.6.10 removes

Declares that the LHS Artipoint hides the child occurrence of RHS under LHS.

The RHS remains part of the derived coordination DAG. Only the specific child occurrence under LHS is hidden; other occurrences of RHS under different parents are unaffected.

```
uuidPile removes {uuidOldDoc};
```

*Removes a document from a collection.*

# **9. Articulation Interpretation Model (Normative)**

This section defines the **interpretation model** governing how Layer-3 derives structures from Layer-2 Articulation Statements over time. It specifies the authoritative ordering, replay guarantees, and lifecycle rules under which the relationship declarations in this specification MUST be interpreted.

This section does **not** define operator forms, scope rules, or Scoped Displacement Behavior (SDB). Those behaviors are defined exclusively in Section 8 and MUST be applied in accordance with the interpretation model defined here.

## **9.1 Log-Order Invariant**

All Articulation Statements MUST be interpreted **strictly in the order they are received from Layer-0 log replay**.

- Layer-0 log order is the **sole authoritative ordering source** for Layer-3 interpretation of Layer-2 Articulation Statements.
- Implementations MUST admit Statements in canonical replay order. Deferred effects follow §9.4.
- Within a single Articulation Sequence, Articulation Statements MUST be interpreted **in sequence order**.

Metadata — including timestamps, UUID values (including UUIDv7), payload contents, or operator types — MUST NOT be used to alter interpretation order.

## **9.2 Append-Only Replay Rules**

Replay preserves the authored history of each log prefix.

- Each Articulation Statement is interpreted exactly once, at the time it is encountered during replay.
- The interpretation of a fixed prefix is stable. A later prefix may resolve a deferred reference and yield a different current hierarchy under §9.4.
- All evolution of meaning, relevance, or activation is expressed solely by the addition of new Articulation Statements.

This model ensures that interpretation is **prefix-deterministic**: given the same ordered prefix of a channel log, all conforming implementations MUST derive identical representation and interpretation results for that prefix.

## **9.3 Representation Replay vs Layer-3 Interpretation**

Interpretation proceeds in two strictly ordered phases for each Articulation Statement:

1. **Representation replay**, in which the Articulation Statement is parsed and its relationship declarations are admitted according to the grammar and operator structure outlined in Section 4.
2. **Layer-3 interpretation** — including Sibling Displacement Behavior (SDB) visibility evaluation — applied as a projection layer over the forest of occurrences defined in Section 8.

Layer-3 interpretation MUST NOT modify articulated history or the derived coordination DAG. Relationship declarations are permanent; interpretation effects are projections only.

## **9.4 Unresolved References and Deferred Interpretation**

Articulation Statements MAY reference UUIDs that have not yet been observed during replay.

- Such references MUST be admitted and recorded without buffering or rejection.
- Any Layer-3 interpretation that depends on an unresolved Artipoint MUST be deferred until that Artipoint becomes resolvable through later replay.
- For each log prefix, the accepted hierarchy **MUST** equal the result of applying §8.4.2 to the declarations whose endpoints resolve in that prefix, in their original canonical order. Resolving a deferred reference retains the declaration’s original precedence, including over a later declaration whose endpoints resolved sooner.

This rule enables deterministic local-first operation under out-of-order delivery and partial replication.

## **9.5 Idempotency and Historical Fidelity**

Duplicate or repeated Articulation Statements MAY appear in the log.

- Repetition MUST NOT alter the derived structure or interpretation beyond the first applicable articulation.
- Historical duplication MUST be preserved as part of the immutable record, even when semantically redundant.

Independently authored Connections with distinct Statement UUIDs remain separately addressable in the history, even when they declare the same relationship.

Idempotency is defined relative to **prior replayed history**, not by global deduplication or speculative analysis.

## **9.6 Deterministic Interpretation Requirement**

> **Given an identical Layer-0 log replayed in the same order, all conforming ASCP implementations MUST derive identical coordination DAGs and identical Layer-3 interpretation results.**

No implementation-defined discretion is permitted with respect to ordering, replay, or interpretation of Layer-2 Articulation Statements.

This requirement is foundational to interoperability, shared cognition, and auditable collaboration within ASCP.

# **10. Artipoint Annotation Attributes**

Attributes provide optional metadata for Artipoints and are commonly used in annotations and bookmarks. Attributes do not declare coordination relationships and do not modify derived coordination structures.

## 10.1 Attribute Syntax

The normative pattern for annotating Artipoints with attributes is as follows:

```
attribute-list = "(" keyValuePair *(separator keyValuePair) ")"
keyValuePair   = [class "::"] key attr-operator ( payload / uuidReference )

```

An attribute list is a collection of key-value metadata pairs. Each key MAY optionally be qualified with a class prefix using the `::` separator. Values MUST be either a payload (quoted-string, typedBlock, or scalar-value) or a uuidReference to another Artipoint.

## **10.2 Class-qualified keys**

When using the `class::key` pattern, implementations MUST NOT insert whitespace around the `::` separator. The class prefix, separator, and key form a single lexical token (e.g., `role::owner`, `signature::protocol`). Parsers encountering whitespace around `::` SHOULD emit a diagnostic warning but MAY accept the attribute as valid.

## 10.3 Attribute Operators

Attribute operators modify attribute values using the following patterns:

| **Operator** | **Meaning**                                                                                                                                                                                   |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| +            | Appends to a value set. If no value exists, this becomes the first member of the set.                                                                                                         |
| -            | Removes a value from an existing set. If the value is inherited or implied, it is explicitly excluded.                                                                                        |
| :=           | Assigns an explicit value displacing any previous value or set. You can think of this as rebasing the value. An empty value string can be used to, in effect, clear and remove the attribute. |
| =            | Equivalence. The attribute is considered an alias or equivalent to whatever value is specified. In this way, it makes that attribute an alias to be referenced elsewhere.                     |

## **10.4 Attribute Key Extensibility**

Attribute keys are fully extensible and represent open-ended domain vocabulary. Implementations MAY freely introduce custom attribute keys to support application-specific metadata needs. Common attributes (such as `member`, `owner`, `role::`, `signature::`) are defined in the Default Symbol Dictionary for efficient encoding, but the attribute namespace is not constrained to this set. Vendor-specific or application-specific attributes SHOULD use namespaced class prefixes (e.g., `myapp::custom_field`) to avoid conflicts. Implementations encountering unknown attributes MUST preserve them without error.

## 10.5 Attribute Examples (non-normative)

```
(document_metadata :=
  json:{
    "word_count": 2847,
    "last_modified": "2024-03-15T14:30:22Z",
    "version": "draft-0.4",
    "collaborators": ["jeff@reframe.systems", "ai-agent-7"]
  }
);

(signature::protocol :=
  json:{
    "algorithm": "ed25519",
    "timestamp": "2024-03-15T14:30:22.123Z",
    "signer_pubkey": "a1b2c3d4...",
    "signature_hex": "f9e8d7c6..."
  }
);

( members + "alice@research.org",
  members + "bob@cogtech.dev",
  members + "charlie@ai-systems.net"
);
```

# **11. Universally Unique Identifiers (UUIDs)**

Artipoints and Artipoint references use UUIDs as their canonical identifiers.

Because these identifiers participate directly in Layer-3 DAG derivation, causal interpretation, immutability semantics, and reference resolution, the UUID format is a compulsory part of the Artipoint Grammar.

### **11.1 UUID Version Requirement**

ASCP UUIDs **MUST** be generated as UUID version 7 as defined in [RFC 9562, Section 5.7](https://www.rfc-editor.org/rfc/rfc9562.html#section-5.7).

```
550e8400-e29b-41d4-a716-446655440000
```

UUIDv7 is required at the grammar layer because Artipoint UUIDs are not opaque tokens. Instead, they are structural identifiers with temporal-sortable properties that ASCP uses to support deterministic DAG derivation and interpretation.

Implementations **MUST** reject Artipoints whose UUID field is not a valid UUIDv7.

### **11.2 Encoding Patterns**

- In the ASCP Grammar when encoded in Hexadecimal form, they may be written with or without hyphens (both accepted)
- Hyphens are never present in binary forms such as in Binary Value Island (BVI) or in wire encodings.
- For debugging, logs, and CLI tools, implementations **SHOULD** support parsing and emitting the canonical **RFC-4122 hex form with hyphens**:

**Examples**:

- Raw bytes → 550e8400e29b41d4a716446655440000
- Hex with hyphens → 550e8400-e29b-41d4-a716-446655440000
- Hex without hyphens → 550e8400e29b41d4a716446655440000

### **11.3 Validation Rules**

- The grammar accepts uppercase or lowercase hexadecimal.
- Version nibble (bits 48–51) **MUST** equal 0111 (v7).
- Variant bits **MUST** conform to RFC-4122 (10x).
- Parsers **MUST** accept hyphenated and non-hyphenated hex, Base64URL encoding may be accepted as well, but implementations MUST normalize internally to raw 16-byte representation.

### **11.4 UUID Role in DAG Derivation**

UUIDv7 identifiers are **structural elements** of the Artipoint Grammar, not opaque tokens. UUIDs provide:

- **immutable identity** of every Artipoint
- **reference stability** across all articulation statements
- **collision resistance** suitable for distributed authorship

Because Layer-3 interpretation of instantiation, reference, masking, and supersession requires stable identifiers, UUIDv7 is a **normative structural requirement** of the grammar. Derived DAGs **MUST** use the UUID as the authoritative identity of each Artipoint.

# **12. Timestamps**

```bnf
timestamp = date "T" time [fraction] "Z"
date      = 4DIGIT "-" 2DIGIT "-" 2DIGIT
time      = 2DIGIT ":" 2DIGIT ":" 2DIGIT
fraction  = "." 1*DIGIT
```

Timestamps in ASCP Artipoints represent the **articulation time**—the moment when the author (human or AI agent) made the coordination assertion represented by the statement. This is fundamentally different from content creation time, system processing time, or wall-clock synchronization, although new articulated history should propagate into the ASCP channel log with minimal latency and typically within one second or less.

- MUST be **RFC 3339 compliant** UTC-only timestamps (Z suffix mandatory)
- Fractional seconds SHOULD be limited to millisecond precision (3 digits maximum)
- Timestamps SHOULD be precise to at least the nearest second
- Timestamps SHOULD be accurate to within 100 milliseconds of actual wall-clock time when the system is operating online
- Systems MAY tolerate wall-clock drift of up to a few seconds when operating offline or with limited network connectivity
- Hours restricted to 00-23 (following RFC 3339's clarification over ISO 8601)
- No timezone offsets permitted in this grammar (reserved for future extensions)
- Case-insensitive: both "T"/"Z" and "t"/"z" are valid per RFC 3339

Timestamps represent authorial articulation time and provenance metadata. They MUST NOT be used to reorder, delay, or reschedule Articulation Statements during Layer-3 interpretation. Interpretation order is defined exclusively by Layer-0 log replay as specified in Section 9.

A receiver recovering a Statement under Appendix D, case E6, records its articulation time as unknown.

# **13. Provenance and Authorship**

```bnf
author = uuidReference

```

The author field contains a UUID reference to an Identity Artipoint that represents the participant authoring the Articulation Sequence. The author field is located in the sequence header (see Section 5.3).

All normative requirements for author identity, validation, and external identifiers are defined in Section 5.3.2. Cryptographic integrity, privacy, and audience scoping are handled by ASCP Channel encoding, not the grammar.

# **14. Strings and Escaping**

Strings **MUST** be double-quoted ("...") and support the full JSON standard string escaping mechanisms per RFC 8259:

```bnf
escaped    = "\\" ( escape-char / unicode-escape )
escape-char = "\"" / "\\" / "/" / "b" / "f" / "n" / "r" / "t"
unicode-escape = "u" 4HEXDIG
safe-char  = %x20-21 / %x23-5B / %x5D-7E

```

**Supported escape sequences:**

- `\"` - Double quote (U+0022)
- `\\` - Backslash (U+005C)
- `\/` - Forward slash (U+002F)
- `\b` - Backspace (U+0008)
- `\f` - Form feed (U+000C)
- `\n` - Line feed (U+000A)
- `\r` - Carriage return (U+000D)
- `\t` - Horizontal tab (U+0009)
- `\uXXXX` - Unicode code point (where XXXX is 4 hexadecimal digits)

**Examples:**

```
"This is a quoted string with a newline\n and a quote: \""
"Unicode example: \u03B1\u03B2\u03B3 (Greek letters)"
"Special chars: \t\r\n\b\f\/"
"File path: C:\\Users\\Documents\\file.txt"
```

# **15. Collections and Structures**

There is no nesting of expressions within expressions. Instead, **collections** (e.g. streams, piles, lists) are formed using the construction pattern with a bookmark that refers to an external document or resource.

The **Artipoint's own UUID** serves as the persistent ID of that structure. Metadata lives in the referenced document; relations are declared by Articulation Statements and interpreted into derived structures.

# **16. Examples (Future Section)**

Coming soon: a set of validated Artipoint examples including bookmarks, annotations, equivalence chains, collections, and agent-generated updates.

# **17. Summary**

This grammar defines a common syntactic representation for durable articulation of reasoning and coordination. Shared interpretation depends on compatible Layer-3 semantic profiles. The grammar is:

- Declarative, immutable, and traceable
- Friendly to both humans and agents
- Built to support persistent shared cognition across systems
- Designed for cryptographically scoped, decentralized distribution via ASCP
- Organized as articulated coordination statements, each explicitly terminated with a semi-colon (;) for clarity and structure

It provides the foundational syntax for durable, auditable collaboration between humans and intelligent systems.

# 18. Future Considerations

In the future we could/should add sections covering:

- **Extension Points**: Formal rules for extending the operator vocabulary
- **Unknown Element Handling**: How parsers should behave with unrecognized operators
- **Lifecycle Management**: A deprecation model with clear phases and timelines

# Appendix A: The Formal ASCP Grammar in ABNF

```ebnf
; Artipoint Grammar Definition (ABNF)
; -----------------------------------
; Layer-2 syntax for ASCP Artipoint Expressions, Articulation Statements,
; and Articulation Sequences.

; Core definitions cover:
; - Artipoint Expression structure
; - Articulation Sequence Author attribution
; - Operators and articulation patterns
; - Referencing, typing and composition

; Design Principles:
; - All articulated meaning is represented by Artipoint Expressions
; - Artipoints are introduced and related via Articulation Statements
; - Immutable, addressable units used by Layer-3 to derive a DAG
; - Self-similar and recursive
; - No reserved keywords for types (artipoint-type, payload-type, etc.)
; - Expressive verb operators
; - Declarative, not imperative
; - Traceable provenance
; - No nesting; all composition is by reference only.
; - UUIDs are canonical ID for a statement in the grammar;
; - Cryptographic signing, hashing, handled by ASCP channel encoding.
; - Routing/visibility is scoped by the ASCP channel.

; ----- Core sequence -----
articulation-sequence   = OWS "{" OWS sequence-header separator
                          OWS 1*(articulation-statement) OWS "}"
                          OWS [ end-of-line ]
articulation-statement  = OWS artipoint-expression OWS ";"
                          OWS [ end-of-line ]

; ----- Articulation Sequence Header ------
sequence-header = seq-id separator author
                  [ separator timestamp ]

; ----- Artipoint Expression -----
artipoint-expression = "[" OWS uuid separator timestamp separator
                           articulation-pattern OWS "]"
articulation-pattern = instantiation / annotation / connection
                           / construction

; ----- Articulation Pattern Forms -----
instantiation  = "[" OWS artipoint-type separator
                     label separator payload OWS "]"
                     [ dot attribute-list ]
annotation     = uuidReference dot attribute-list
connection     = uuidReference verb-operator uuidSet
construction   = instantiation verb-operator uuidSet

; ----- Operators -----
verb-operator  = OWS ( "references" / "replaces" / "extracts" /
                 "groups" / "assembles" / "promotes" /
                 "annotates" / "supports" / "adds" / "removes" /
                 future-verbs ) OWS
future-verbs   = ALPHA *(ALPHA / DIGIT)

; ----- Payloads -----
payload        = OWS ( quoted-string / scalar-value / typedBlock ) OWS
typedBlock     = payload-type ":" OWS
                 ( jsonObject / quoted-string / scalar-value )
payload-type   = "json" / "string" / "uri" / "data" / "uuid" / future-type
jsonObject     = "{" *CHAR "}"  ; Externally Parsed as RFC 8259 JSON
future-type    = ALPHA *(ALPHA / DIGIT)

; ----- UUID sets -----
uuidSet        = "{" uuidReference *(separator uuidReference) "}"

; ----- Attributes -----
classbind      = %x3A %x3A             ; "::"
class-key      = class classbind key   ; no whitespace around '::'

attribute-list = "(" OWS keyValuePair *(separator keyValuePair) OWS ")"

; Use either 'class::key' or bare 'key'
keyValuePair   = ( class-key / key ) attr-operator ( payload / uuidReference )

; Operator spacing tolerant (your choice)
attr-operator  = OWS ( "+" / "-" / "=" / ":=" ) OWS

; ----- Identity & refs -----
uuidReference  = OWS uuid OWS
seq-id         = uint
author         = uuidReference

; ----- Timestamps -----
timestamp      = date "T" time [fraction] "Z"
date           = 4DIGIT "-" 2DIGIT "-" 2DIGIT
time           = 2DIGIT ":" 2DIGIT ":" 2DIGIT
fraction       = "." 1*DIGIT

; ----- Separators / EOL -----
separator      = OWS "," OWS
dot            = OWS "." OWS
end-of-line    = CRLF / LF / CR

; ----- Identifiers -----
artipoint-type = ALPHA *(ALPHA / DIGIT / "." / "_" / "-")   ; Fully extensible
class          = ALPHA *(ALPHA / DIGIT / ".")
key            = ALPHA *(ALPHA / DIGIT / "-" / "_")
label          = quoted-string

; ----- Values can be integers or byte strings -----
scalar-value   = integer / hex-number / bin-number

; ----- Hex Specificed Byte String ------
hex-number     = %x30 %x78 1*(HEXOCTET)  ; "0x" prefix - whole bytes
HEXOCTET       = 2HEXDIG

; ----- Binary Specified Byte Strings -----
bin-number     = %x30 %x62 1*(BINOCTET)  ; "0b" prefix - whole bytes
BINOCTET       = 8BIT
BIT            = %x30 / %x31

; ----- Signed Integer value -----
integer        = [ minus ] uint
minus          = %x2D
uint           = %x30 / (DIGIT19 *DIGIT)

; ----- Strings (RFC 8259 compatible escapes) -----
quoted-string  = DQUOTE *string-char DQUOTE
DQUOTE         = %x22
string-char    = safe-char / escaped
safe-char      = %x20-21 / %x23-5B / %x5D-7F / UTF8-NonASCII
escaped        = %x5C ( escape-char / unicode-escape )
escape-char    = %x22 / %x5C / %x2F / %x62 / %x66 / %x6E / %x72 / %x74
unicode-escape = %x75 4HEXDIG

; ----- UUID (RFC 4122 textual but using v7 encoding) -----
uuid           = 32HEXDIG / (8HEXDIG "-" 4HEXDIG "-" 4HEXDIG "-"
                 4HEXDIG "-" 12HEXDIG)

; ----- Core RFC 5234 -----
ALPHA    = %x41-5A / %x61-7A   ; A-Z / a-z
HEXALPHA = %x41-46 / %x61-66   ; A-F / a-f
DIGIT    = %x30-39             ; 0-9
DIGIT19  = %x31-39             ; 1-9 (skips zero)
HEXDIG   = DIGIT / HEXALPHA    ; 0-9 / A-F / a-f
CRLF     = CR LF               ; Internet standard newline

; ----- Whitespace -----
WSP     = SP / HTAB / CR / LF / VT / FF
SP      = %x20        ; Space
HTAB    = %x09        ; Horizontal Tab
CR      = %x0D        ; Carriage Return
LF      = %x0A        ; Line Feed
VT      = %x0B        ; Vertical Tab
FF      = %x0C        ; Form Feed

OWS     = *WSP        ; Optional whitespace
RWS     = 1*WSP       ; Required whitespace

; ----- UTF-8 Characters -----
CHAR = %x01-1D / %x20-7F / UTF8-NonASCII
; 0x00 (NUL) prohibited by ASCP
; 0x1E (RS) Reserved for Symbol Dictionary
; 0x1F (US) Reserved for Binary Value Islands (BVI)

; ----- UTF8-NonASCII defined by RFC 3629 -------
UTF8-NonASCII = %xC2-DF UTF8-tail /
                %xE0 %xA0-BF UTF8-tail /
                %xE1-EC 2UTF8-tail /
                %xED %x80-9F UTF8-tail /
                %xEE-EF 2UTF8-tail /
                %xF0 %x90-BF 2UTF8-tail /
                %xF1-F3 3UTF8-tail /
                %xF4 %x80-8F 2UTF8-tail
UTF8-tail = %x80-BF
```

# Appendix B: ASCP Grammar Encodings

As formally specified in Appendix A, the Layer-2 grammar is defined as **UTF-8 text** for human-friendly authoring and inspection. To reduce verbosity in frequently occurring constructs (UUIDs, timestamps, keywords, operators), ASCP defines compact **encoding conventions**. These allow binary or symbolic forms to appear directly in the grammar without changing semantics.

When presenting the grammar to users, it should always be rendered per Appendix A specifications, however when encoding for Layer 1 channel processing, the full suite of compaction options SHOULD be used.

The two key ways of achieving more compact encoding are through **Binary Value Islands (BVI)** and the **Default Symbol Dictionary (DSD)**, which are described in the following sections.

## B.1 Binary Value Islands (BVI)

For efficiency, ASCP reserves **0x1F** as a **binary island introducer**. A BVI carries a compact header so a parser knows exactly how many bytes to consume.

```
0x1F <valueType> [<ULEB128-length>] <payloadBytes>
```

Where:

- **0x1F** = Binary Value Island introducer (reserved byte)
- **valueType** = Single byte identifying the data type (0x01-0xFF)
- **ULEB128-length** = Variable-length encoding of payload byte count, but not used by all types as some types have fixed or self-encoded lengths.
- **payloadBytes** = Raw binary data of the specified length

### **B.1.1 Standard ValueTypes**

| **Value Type** | **Description**    | ULEB128 Needed? | **Notes**                                                                                |
| -------------- | ------------------ | --------------- | ---------------------------------------------------------------------------------------- |
| 0x00           | Bytes (opaque)     | YES             | Arbitrary binary data from hex or binary string representations                          |
| 0x01           | UTF-8 string (raw) | YES             | UTF-8 quoted string without JSON-style escaping required                                 |
| 0x02           | UUID Set           | YES             | Set of UUIDs enclosed by braces {} in textual form. Length will be multiple of 16 bytes. |
| 0x03           | Sequence Number    | YES             | Unsigned integer using ULEB128 as the value itself                                       |
| 0x04 - 0x1f    | Reserved           | YES             | Variable Length reserved                                                                 |
| 0x20           | UUID               | NO              | Single UUID on an artipoint or author field with a fixed 16-byte payload                 |
| 0x21           | ISO Timestamp      | NO              | 4-byte timestamp encoding                                                                |
| 0x22           | ISO Timestamp      | NO              | 8-byte timestamp encoding                                                                |
| 0x23 - 0x2F    | Reserved           | NO              | Fixed Length items reserved                                                              |
| 0x30–0x7F      | Reserved           |                 | Reserved for future standard types                                                       |
| 0x80–0xFF      | Vendor/extension   |                 | Available for vendor-specific encodings                                                  |

### **B.1.2 ULEB128 Length Encoding**

The segment length uses ULEB128 (Unsigned Little Endian Base 128), a variable-length integer encoding widely adopted in binary protocols including DWARF debugging information, WebAssembly, and Protocol Buffers. ULEB128 represents integers by breaking them into 7-bit chunks, with each byte's most significant bit serving as a continuation flag: 1 indicates more bytes follow, while 0 marks the final byte. The encoding is little-endian at the byte level, meaning the least significant 7-bit group is transmitted first.

For example, the value 1 encodes as a single byte 0x01, while 128 requires two bytes: 0x80 0x01 (the first byte's high bit indicates continuation, its low 7 bits represent zero, and the second byte contains the remaining value 1). The value 624485 encodes as 0xE5 0x8E 0x26, demonstrating the format's efficiency for larger integers.

In the BVI, the ULEB128 length indicates the number of bytes to follow as the payload.

### **B.1.3 UUID Encoding (Type = 0x20)**

Encodes a single UUID from textual representation into compact binary form.

**Textual Form**

```
a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Binary Format**

```
0x1F | 0x20 | <16-byte-UUID>
```

Where:

- `0x1F` = Binary Value Island (BVI) introducer
- `0x20` = UUID type identifier
- `<16-byte-UUID>` = Raw UUID bytes in RFC 4122 canonical order

**Encoding Process**

1. Parse textual UUID format (with or without hyphens)
2. Convert to 16 raw bytes following RFC 4122 byte order
3. Encode as BVI with type 0x20 and 16-bytes of payload

**Examples**

- **Standard UUID:** `550e8400-e29b-41d4-a716-446655440000`
- **Binary form:** `0x1F 0x20` followed by 16 bytes: `550E8400E29B41D4A716446655440000`

**Format Requirements**

- **Input validation:** Must be valid RFC 4122 UUID format
- **Case handling:** Accept both upper and lowercase hex digits
- **Hyphen handling:** Accept with or without hyphens in textual form
- **Output format:** Always store as 16 raw bytes, no hyphens

**Usage Context**

- Used for single UUID values in author fields, references, and scalar contexts
- Distinguished from UUID sets (Type 0x02) which contain multiple UUIDs enclosed by braces in the textual form
- Required format for all Artipoint UUIDs and author identity references

### **B.1.4 UUID Set Encoding (Type = 0x02)**

Encodes a collection of UUIDs from the textual { uuid1, uuid2, ..., uuidN } syntax into a compact binary representation.

#### **Textual Form**

```plaintext
{ uuid1, uuid2, ..., uuidN }

```

#### **Binary Format**

```plaintext
0x1F | 0x02 | <ULEB128-length> | <UUID-bytes>

```

Where:

- 0x1F = Binary Value Island (BVI) introducer
- 0x02 = UUID Set type identifier
- \<ULEB128-length> = Number of bytes in the UUID data (always multiple of 16)
- \<UUID-bytes> = Concatenated 16-byte UUIDs in sequence

#### **Encoding Process**

1. Count the UUIDs in the set: N
2. Calculate byte length: N × 16
3. Encode length as ULEB128
4. Concatenate all UUID bytes in order

#### **Examples**

- **3 UUIDs:** `0x1F 0x02 0x30` followed by 48 UUID bytes
- **1 UUID:** `0x1F 0x02 0x10` followed by 16 UUID bytes
- **Empty set:** encoded as `0x1F 0x02 0x00`

#### **Semantic Properties**

- **Order preserved:** UUIDs maintain their textual sequence
- **Duplicates allowed:** Consumer implementations MAY deduplicate
- **Validation:** Byte count MUST be divisible by 16

#### **Single UUID vs UUID Set Distinction**

- A `0x20` single UUID is always a bare scalar value with no braces.
- A `0x02` UUID Set is always brace-delimited in textual form and encoded as a compact block in binary form.
- A `0x20` UUID is **not** equivalent to a singleton `0x02` UUID Set—braces are implied only in the set case.
- Implementations MUST preserve this distinction.

#### **Alternate Representation of Sets (with braces)**

- Sets may alternatively remain in the **textual grammar form** with braces { … } and commas separating elements.
- Inside this alternate form, each element MAY be encoded individually as a `0x20` UUID BVI or left as a textual UUID.
- This form is valid but **less efficient**, since braces and commas remain part of the serialized form rather than collapsing into the compact 0x02 binary block.
- Importantly, such brace-preserving encodings are **not the same as a** **0x02** **UUID Set**—they are textual-set representations with per-element encodings.

#### **Encoding Examples:**

**Original textual form:**

```
{ a1b2c3d4-e5f6-7890-abcd-ef1234567890, b2c3d4e5-f6a7-8901-bcde-f23456789012,
  f9e8d7c6-b5a4-9382-7160-594837261504, c4d5e6f7-a8b9-0123-cdef-456789abcdef }
```

**Mixed encoding (textual + binary):**

```
{ a1b2c3d4-e5f6-7890-abcd-ef1234567890, 0x1F 0x20 <16-bytes>,
  f9e8d7c6-b5a4-9382-7160-594837261504, 0x1F 0x20 <16-bytes> }
```

**Compact 0x02 UUID Set:**

```
0x1F 0x02 0x40 <64-bytes-of-concatenated-UUIDs>
```

The mixed form preserves brace syntax while allowing per-element encoding. The compact form eliminates all textual overhead by encoding the entire set as a single binary block.

#### **Parser Requirements**

- MUST accept both canonical 0x02 binary form and brace-preserving textual form.
- MUST NOT collapse a 0x20 single UUID without braces into a singleton 0x02 UUID Set or vice versa.
- MUST consume the surrounding braces and separating commas and whitespace within the braces.
- SHOULD consume leading and trailing whitespace outside the braces as the 0x02 binary form is a full token unto itself.

This distinction ensures consistent interpretation of singleton UUIDs, compact binary sets, and alternate brace-preserving encodings.

### B.1.5 Binary Values (Type = 0x00)

Encodes arbitrary binary data from hex or binary string representations into direct binary form.

#### **Textual Forms**

```
0x48656c6c6f        ; hex representation
0b0100100001100101  ; binary representation
```

#### **Binary Format**

```
0x1F | 0x00 | <ULEB128-length> | <raw-bytes>
```

Where:

- `0x1F` = Binary Value Island (BVI) introducer
- `0x00` = Binary values type identifier
- `<ULEB128-length>` = Number of bytes in the payload
- `<raw-bytes>` = Direct binary data

#### **Encoding Process**

1. Parse hex (`0x...`) or binary (`0b...`) string representation
2. Convert to raw bytes (hex: 2 chars → 1 byte, binary: 8 bits → 1 byte)
3. Calculate byte length and encode as ULEB128
4. Append raw binary data

#### **Examples**

- **Hex input:** `0x48656c6c6f` → `0x1F 0x00 0x05 48656c6c6f`
- **Binary input:** `0b0100100001100101` → `0x1F 0x00 0x02 4865`
- **Empty data:** `0x` → `0x1F 0x00 0x00`

#### **Validation Requirements**

- **Hex format:** Must contain even number of hex digits (full bytes)
- **Binary format:** Must contain multiple of 8 bits (full bytes)
- **Case handling:** Accept both upper and lowercase hex digits
- **Output format:** Always store as raw binary data

### B.1.6 UTF-8 Strings (Type = 0x01)

Encodes UTF-8 text strings without requiring JSON-style escaping for common characters.

#### **Textual Form**

```plaintext
"Hello, 世界! 🌍"
```

#### **Binary Format**

```plaintext
0x1F | 0x01 | <ULEB128-length> | <utf8-bytes>
```

Where:

- `0x1F` = Binary Value Island (BVI) introducer
- `0x01` = UTF-8 string type identifier
- `<ULEB128-length>` = Number of bytes in UTF-8 encoding
- `<utf8-bytes>` = Raw UTF-8 encoded string data

#### **Encoding Process**

*Encoders MUST first unescape JSON-style sequences into fully UTF-8 literal stream before encoding as a BVI UTF-8 escaped sequence*

1. Remove surrounding quotes from textual representation
2. Fill the UTF-8 bytes payload with the expanded UTF-8 stream.
3. Calculate byte length and encode into ULEB128
4. Append UTF-8 byte sequence

#### **Examples**

- **ASCII:** `"Hello"` → `0x1F 0x01 0x05` + `48656c6c6f`
- **Unicode:** `"世界"` → `0x1F 0x01 0x06` + `e4b896e7958c`
- **Empty string:** `""` → `0x1F 0x01 0x00`

#### **Character Handling**

- **No escaping required:** Direct UTF-8 encoding of all valid Unicode characters
- **Newlines and tabs:** Encoded directly as UTF-8 bytes
- **Null bytes:** Not permitted in string content
- **Validation:** Must be valid UTF-8 sequence

### **B.1.7 Timestamps (Types = 0x21, 0x22)**

Encodes RFC 3339 compliant UTC timestamps using variable-width binary formats optimized for typical precision requirements.

#### **Textual Form**

```asciidoc
2025-08-18T12:34:56Z           ; no fractional seconds
2025-08-18T12:34:56.789Z       ; millisecond precision
2025-08-18T12:34:56.123456Z    ; microsecond precision
```

#### **Binary Format**

```asciidoc
0x1F | 0x21 | <time32-bytes>
0x1F | 0x22 | <time64-bytes>
```

Where:

- `0x1F` = Binary Value Island (BVI) introducer
- `0x21` or `0x22` = Timestamp type identifier (time32) or (time64) follows
- `<time-bytes>` = Encoded timestamp data in big-endian format

#### **Format Selection**

- **time32 (4 bytes):** No fractional seconds AND fits in 32-bit Unix timestamp range (1970-2106) for type code 0x21
- **time64 (8 bytes):** Has fractional seconds OR exceeds 32-bit range (extends to year 2554) for type code 0x22

#### **Encoding Process**

1. Parse RFC 3339 timestamp and extract Unix epoch seconds + fractional component
2. Validate fractional seconds precision (RFC 3339 supports arbitrary precision via `time-secfrac = "." 1*DIGIT`)
3. Select format based on presence of fractional seconds and timestamp range
4. Encode using appropriate binary representation

#### **Examples**

- **Basic timestamp:** `2025-08-18T12:34:56Z` → `0x1F 0x21 0x66C7B310`
  *(1,723,988,096 seconds since Unix epoch, encoded as 4-byte time32)*
- **With milliseconds:** `2025-08-18T12:34:56.789Z` → `0x1F 0x22 0x2F0A83DE66C7B310`
  *(789,000,000 nanoseconds in upper 30 bits, same epoch seconds in lower 34 bits)*
- **With microseconds:** `2025-08-18T12:34:56.123456Z` → `0x1F 0x22 0x1E74DF8066C7B310`
  *(123,456,000 nanoseconds in upper 30 bits, same epoch seconds in lower 34 bits)*

#### **Format Specifications**

- **time32:** Direct `uint32` seconds since Unix epoch (1970-01-01T00:00:00Z)
- **time64:** `uint64` = (fractional\_ns << 34) | seconds, where both formats share the same Unix epoch base and upper 30 bits encode nanoseconds (0-999,999,999)

#### **RFC 3339 Compliance**

- UTC timezone only (Z suffix mandatory, no timezone offsets)
- Hours restricted to 00-23 (RFC 3339 clarification over ISO 8601)
- Case-insensitive 'T' and 'Z' characters accepted per RFC 3339
- Leap seconds handled per RFC 3339 specification (time-second may be "60")

### B.1.8 Sequence Identifier Values (Type = 0x03)

Encodes unsigned sequence identifier values directly into ULEB128 values.

#### **Textual Forms**

```
1003        ; Unsigned representation
96576878    ; Unsigned representation
```

#### **Binary Format**

```
0x1F | 0x03 | <ULEB128-value>
```

Where:

- `0x1F` = Binary Value Island (BVI) introducer
- `0x03` = Binary values type identifier
- `<ULEB128-value>` = The value of the sequence identifier itself

#### **Encoding Process**

1. Parse unsigned base-10 integer representation
2. Encode the identifier value into ULEB128 to represent the value itself

#### **Examples**

- **integer input:** `1002` → `0x1F 0x03 0xEA 0x07`
- **integer input:** `323456` → `0x1F 0x03 0x80 0xDE 0x09`
- **integer input:** `0` → `0x1F 0x03 0x00`

#### **Validation Requirements**

- **Integer format:** Must contain decimal digits only and any non-numeric digits in the field MUST cause a parsing error to be flagged.

## B.2 Default Symbol Dictionary (DSD v1)

Frequent grammar tokens can be replaced by a **two-byte escape** to reduce verbosity in commonly occurring constructs like verbs, operators, and type prefixes. This compression mechanism significantly reduces the size of encoded Artipoints while maintaining full semantic equivalence with the textual grammar.

### **B.2.1 Escape Mechanism**

```
0x1E <code>
```

Where `0x1E` is the reserved **symbol dictionary escape** introducer and `<code>` is a single byte that selects a predefined token from the Default Symbol Dictionary.

### **B.2.2 How It Works**

1. **Encoding:** When serializing Artipoints, producers can replace any occurrence of a dictionary token with its two-byte escape sequence. The encoder SHOULD consume all leading and trailing whitespace to the adjacent language tokens to minimize encoding size.
2. **Decoding:** Parsers encountering `0x1E` read the following byte as a dictionary lookup and substitute the corresponding token. If the parsing process is outputting text to the ABNF grammar, the decoder MUST add any required or readability desired leading or trailing whitespace to maintain the tokens of the language.
3. Decoders **MUST** accept any combination of encodings with or without dictionary encodings.
4. **Semantic equivalence:** The escaped form is functionally identical to the full textual token with leading and trailing whitespace.
5. **Optional optimization:** Encoder implementations MAY choose when to apply DSD substitutions based on size/speed/readability tradeoffs.

### **B.2.3 Example Usage**

```
uuidA 0x1E 0x00 {uuidB}    ; "references" compressed
uuidC 0x1E 0x40 {data}     ; "json:" prefix compressed
```

### **B.2.4 Dictionary Structure**

The DSD v1 organizes tokens into functional ranges to enable efficient lookup and future extension:

#### **Verbs (0x00–0x1F)**

| Code      | Token          |
| --------- | -------------- |
| 0x00      | references     |
| 0x01      | replaces       |
| 0x02      | extracts       |
| 0x03      | groups         |
| 0x04      | assembles      |
| 0x05      | promotes       |
| 0x06      | annotates      |
| 0x07      | supports       |
| 0x08      | adds           |
| 0x09      | removes        |
| 0x0A–0x1F | Reserved verbs |

#### **Artipoint Types (0x20–0x3F)**

| Code       | Type            |
| ---------- | --------------- |
| 0x20       | **channel**     |
| 0x21       | **keyframe**    |
| 0x22       | **identity**    |
| 0x23       | **group**       |
| 0x24       | **space**       |
| 0x25       | **stream**      |
| 0x26       | **pile**        |
| 0x27       | **document**    |
| 0x28       | **comment**     |
| 0x29       | **decision**    |
| 0x2A-0x3F  | Reserved Future |

#### **Typed-Block Prefixes (0x40–0x5F)**

| Code      | Token                         |
| --------- | ----------------------------- |
| 0x40      | json:                         |
| 0x41      | string:                       |
| 0x42      | uri:                          |
| 0x43      | data:                         |
| 0x44      | uuid:                         |
| 0x45–0x4F | Reserved typed-block prefixes |

#### **Common Attributes (0x50–0x7F)**

| Code      | Token                 |
| --------- | --------------------- |
| 0x50      | member                |
| 0x51      | owner                 |
| 0x52      | writer                |
| 0x53      | inherits              |
| 0x54      | flag                  |
| 0x55      | deny::                |
| 0x56      | expiration::          |
| 0x57      | role::                |
| 0x58      | role::accountable     |
| 0x59      | role::approver        |
| 0x5A      | role::auditor         |
| 0x5B      | role::consulted       |
| 0x5C      | role::informed        |
| 0x5D      | role::observer        |
| 0x5E      | role::responsible     |
| 0x5F      | endorsement::         |
| 0x60      | purpose::             |
| 0x61      | purpose::auth         |
| 0x62      | purpose::assert       |
| 0x63      | purpose::keyAgreement |
| 0x64–0x7F | Reserved attributes   |

#### **Vendor/Extension Range (Future)**

| Range     | Purpose                       |
| --------- | ----------------------------- |
| 0x80–0xFF | Vendor/extension dictionaries |

# Appendix C: Compliance

## C.1 Core Requirements

1. **Signing:** At Layer-1 Channel encoding, producers sign the payload as emitted. No re-serialization or normalization.
2. **Reserved Bytes:** 0x1E and 0x1F are reserved as escape introducers for DSD and BVI respectively.
3. **Reserved Byte Restrictions:** These reserved bytes (0x1E and 0x1F) MUST NOT appear in textual grammar regions or in JSON objects.
   - Producers MUST NOT emit these bytes outside of BVIs/DSD contexts.
   - A misplaced escape introducer is a syntax error. Receivers follow the Statement boundary and continuation rules in Appendix D.2.
4. **NUL Characters:** U+0000 is prohibited; encoders MUST error if present; decoders MUST reject.
5. **Extensibility:** An unassigned or unrecognized code is an encoding error under the applicable profile. Appendix D.3, case E10, defines receiver recovery.
6. **Round-tripping:** Tools MAY expand escapes back to full text for readability, but any rewrite produces a distinct artifact with a new Layer-1 signature.

## C.2 Textual Format Recommendations

Articulation Statements SHOULD follow these formatting conventions:

- **Character Encoding:** MUST be UTF-8 encoding with no BOM (Byte Order Mark)
- **Line Endings:** SHOULD use Unix-style line endings (LF without CR)
- **Whitespace:** SHOULD NOT have trailing whitespace
- **Spacing:** SHOULD have a single space after commas and semicolons, except when at end of line
- **Attribute Ordering:** Attribute lists SHOULD be ordered alphabetically by key

## C.3 JSON Payload Formatting

JSON payload formatting within the grammar (e.g., `json:` blocks or attribute values) SHOULD follow these conventions:

- **Canonicalization:** SHOULD follow best practices from [RFC 8785 – JSON Canonicalization Scheme (JCS)](https://datatracker.ietf.org/doc/html/rfc8785), unless the structure being encoded requires a different format
- **Character Encoding:** MUST be strictly UTF-8 encoded just like the rest of the Articulation statement
- **Key Ordering:** Keys SHOULD be sorted lexicographically (by UTF-16 codepoint)
- **Whitespace:** SHOULD have no insignificant whitespace
- **String Format:** Strings MUST use double quotes (") with proper JSON escaping
- **Number Format:** Numbers SHOULD be in exact format (no trailing .0, scientific notation, or inconsistent formatting)

**NOTE:** The formatting conventions in "Textual Format Recommendations" and "JSON Payload Formatting" are **not required for signature correctness**, but are highly encouraged to promote consistent encoding, diffability, and tooling interoperability across ASCP implementations.

# Appendix D: Validation and Error Handling (Normative)

## D.1 Validity and recovery

Producers MUST emit Sequences conforming to the grammar and field requirements. Receivers MUST validate the received bytes. Recovery leaves the validity result and the original authored bytes unchanged. A receiver MUST report each detected defect as specified below and derive only the effects whose required fields and boundaries are established by the received bytes. A diagnostic describes the affected unit even when other parts of the Sequence remain usable.

## D.2 Validation phases and continuation

1. **Layer-1 admission.** Apply this appendix only to a payload admitted by the Channel Decoder under the [Channels specification](./ascp-channels-secure-distribution-layer.md). Layer-2 recovery cannot supply missing authentication or decryption. Layer-0 retains the original envelope under the applicable log rules.
2. **Sequence header.** Validate the opening delimiter, header boundary and fields under §5.3. An absent optional header timestamp is valid. An unusable header (including a missing or invalid author reference or `seq-id`) yields `header_invalid` on the header and no Statement effects from the Sequence. Resume with the next independently framed envelope. Draft-time assignment of a `seq-id` under §5.3.1 applies only before signing.
3. **Statement framing.** Establish the end of a Statement before publishing any of its effects. Recognize the terminator at Statement level, respecting quoted strings and their escapes, JSON nesting, and the extents of encoded values. Delimiters inside those values are data. If the boundary cannot be established, report `framing_invalid` on the unfinished Statement and stop at the enclosing envelope boundary. Retain the effects of completed preceding Statements. Apply the same prefix rule when the Sequence ends without its closing delimiter, reporting the framing defect on the Sequence if there is no unfinished Statement.
4. **Bounded Statement.** A missing or invalid outer UUID yields `uuid_invalid` on the Statement and no effects. For other defects, apply D.3. A syntax error with no specified recovery yields `syntax_invalid` and no Statement effects. Resume after the bounded Statement in either case.
5. **Interpretation.** Apply the surviving effects together in replay order, subject to the ordinary Layer-3 interpretation rules. If several defects occur, each effect must satisfy all its prerequisites. Eligibility for partial recovery confers no authorship, trust, or governance authority.

## D.3 Deterministic handling

A malformed field remains invalid after recovery. A well-formed extension token, unresolved reference, or inapplicable operation can pass grammar validation and still produce a diagnostic during interpretation. The cases below give the effect for the affected unit. Continue with the next independently delimited member, attribute, or Statement as applicable. If a defect cannot be isolated at its specified scope, suppress the bounded Statement, or apply the framing rule in D.2 when its end is unknown.

| Case | Condition and affected unit | Surviving effect | Diagnostic |
| --- | --- | --- | --- |
| E1 | Well-formed unknown verb in a Connection or Construction | Preserve the declaration. Derive no edges from the verb. A valid Instantiation survives. | `op_unknown` |
| E2 | Well-formed typed block with an unknown prefix | Preserve the bounded payload as opaque. A valid Instantiation survives. | `payload_type_unknown` |
| E3 | Malformed entry in an attribute list | If both boundaries of the offending entry are established, omit it and apply valid entries in authored order. If a missing separator obscures the split between entries, suppress the bounded Statement. | `attr_malformed` |
| E4 | Invalid UUID operand | An invalid Connection source suppresses all its relationship effects. An invalid Annotation subject suppresses all its attribute effects. Omit each independently delimited invalid RHS member; valid members and a Construction’s valid Instantiation survive. D.2 governs the outer UUID. | `uuid_invalid` |
| E5 | Valid reference to a subject not yet observed | Record the unresolved reference and defer dependent effects under §9.4. | `uuid_unresolved` |
| E6 | Empty Statement timestamp slot, invalid bounded timestamp token, or omitted slot where the remaining bytes unambiguously form the complete articulation pattern | Record the articulation time as unknown. Apply effects whose other prerequisites hold. Receivers MUST NOT substitute receipt time, UUID time, or a Sequence timestamp. | `ts_invalid` |
| E7 | Invalid or unresolved RHS member of `replaces` | No displacement for that member. For an invalid operand apply E4; for an unresolved operand apply E5 and evaluate when resolved. Report the masking diagnostic in addition to the operand diagnostic. | `mask_target_invalid` |
| E8 | `adds` or `removes` with an ineligible non-collection LHS | Preserve the declaration; it has no inclusion or removal effect. | `op_context_invalid` |
| E9 | Bounded payload exceeds the applicable size cap | Preserve the payload as opaque and derive effects independent of its contents. A local display or processing limit alone cannot change shared replay effects. | `payload_oversize` |
| E10 | Unknown DSD or BVI code | Preserve the original bytes. If the token extent and grammatical role are known, treat an unknown verb as in E1 or an opaque payload as in E2, reporting the encoding diagnostic. Otherwise suppress the bounded Statement. If the extent prevents establishing its end, stop as specified in D.2. | `encoding_unknown` |

## D.4 Masking & Supersession Determinism

- `replaces` produces Sibling Displacement Behavior (SDB). For distinct siblings under a common parent occurrence, apply the pairwise log-order rule in §8.5.5.
- `promotes` does not produce masking or displacement effects.
- `removes` hides only the specific child occurrence of RHS under the addressed LHS parent occurrence.

Evaluate removal and replacement independently for each parent occurrence as specified in §8.5.5. Masking preserves the derived nodes and edges.

## D.5 Diagnostics

For identical input, replay context, and applicable profile, implementations MUST agree on the diagnostic codes and affected units. Identify a unit by its position in the received Sequence when its UUID is absent or invalid. An implementation SHOULD expose diagnostics to clients. Explanatory text, local observation time, and presentation are implementation choices.

## D.6 Forward compatibility

Preserve logged envelopes containing unknown verbs, types, or codes. Use E1, E2, and E10 to determine interpretation and continuation. A local tool may display a proposed repair separately from the authored bytes. Shared replay uses only the recovery rules defined here and the applicable profile.

## D.7 Conformance

Implementations MUST demonstrate the validity result, diagnostic codes and affected units, surviving effects, and continuation point for D.2 and cases E1–E10. The following vectors exercise boundaries between these rules.

### D.7.1 Vector notation

Each row starts with a fresh replay context and a valid Layer-1 envelope carrying the Sequence `{7,A,S...}`. Substitute the Statements in the input column for `S...`, in order, without commas between Statements. Substitute the following literal tokens for the uppercase symbols. Whitespace between tokens follows Appendix A.

```text
A = 019b1020-3040-7001-8000-000000000001
X = 019b1020-3040-7002-8000-000000000002
Y = 019b1020-3040-7003-8000-000000000003
Z = 019b1020-3040-7004-8000-000000000004
T = 2025-12-12T10:00:00Z
I = [document,"paper","p"]
```

A is an existing author Identity. X, Y, and Z are initially absent. Unless a row specifies otherwise, finish reading the Sequence and continue with the next envelope. Every row preserves the original envelope bytes.

| Input or substitution | Strict validity and diagnostics | Expected replay result |
| --- | --- | --- |
| `[X,T,I];` | Valid; none. | Introduce X at T. The optional Sequence timestamp is absent. |
| `[X,,I]; [Y,T,I]; [Z,T,X references {Y}];` | Invalid; `ts_invalid` on X. | Introduce X with unknown time and Y at T. The Connection resolves both operands. The substitutions `[X,bad,I];` and `[X,I];` for the first Statement give the same outcome. |
| `[X,T,I.(a := 1,b ?,c := 3)]; [Y,T,I];` | Invalid; `attr_malformed` on the second entry. | Introduce X with attributes a and c. Omit b. Introduce Y. |
| `[X,T,I]; [Y,T,I supports {bad,X}];` | Invalid; `uuid_invalid` on the first RHS member. | Introduce X. Publish Y and its relationship to X together. |
| `[bad,T,I]; [Y,T,I];` | Invalid; `uuid_invalid` on the first Statement. | Skip that Statement. Introduce Y. Replacing the Sequence header’s `7` with `bad` in the valid control instead yields `header_invalid` on the header and no effects. |
| `[X,T,I]; [Y,T,I]; [Z,T,[document,"unfinished; text` followed by end of envelope, with no closing delimiters | Invalid; `framing_invalid` on the third Statement. | Introduce X and Y. Stop at the envelope boundary. Resume with the next independent envelope. |
| `[X,T,[document,"paper",B]]; [Y,T,I];` where B is the byte sequence `1F 04 01 3B` in hex | Invalid encoding; `encoding_unknown` on B. | Unassigned type 04 has a one-byte payload here. Preserve it as opaque, introduce X and Y, and consume the embedded semicolon as payload data. |
| `[X,T,I]; [Y,T,[document,"paper",B]]; [Z,T,I];` where B begins with bytes `1F 23` and its extent is unknown | Invalid encoding; `encoding_unknown` on B and `framing_invalid` on the second Statement. | Introduce X only. Stop at the envelope boundary and resume with the next independent envelope. |
