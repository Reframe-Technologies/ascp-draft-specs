# ASCP specification drafting guidelines

Start with the [specification index](./README.md) for document roles and reading order. This guide takes precedence for drafting, editing, and reviewing documents in this directory. The [repository guidelines](../AGENTS.md) govern repository-wide process, file naming, and when to update the index.

When available, use `rfc-writer` for drafting and substantive revisions and `rfc-review` for specification reviews. Apply the following ASCP conventions with either workflow. They also serve as the local review criteria for contributors working without those skills.

## Document authority and layer boundaries

| Document | What it owns |
| --- | --- |
| [Architecture overview](./the-agents-shared-cognition-protocol.md) | The system model, cross-layer architecture, and specification map. Its summaries of companion requirements are informational. |
| [Terminology primer](./ascp-terminology-primer.md) | Shared vocabulary and the distinctions among semantic concepts and their grammatical, cryptographic, and persisted representations. |
| [ASCP stack](./ascp-stack.md) | The high-level layer model and the responsibilities of each layer. |
| [Artipoint grammar](./ascp-artipoint-grammar-a-structure.md) | Layer-2 syntax, ABNF, and canonical structural representation. |

Place each requirement in the specification and section that owns the behavior. Cite that source when another document relies on it. At a layer boundary, identify what each side provides or evaluates. In particular, distinguish Layer-0 replication admission, Layer-1 cryptographic processing, Layer-2 representation, and Layer-3 interpretation. State dependencies on trust, governance, and bootstrap rules where they affect an outcome.

Use the primer’s terms consistently. State the scope of any local refinement. When a change requires a new shared term, revised grammar, or a change in layer responsibility, update the owning document and affected companions in the same change. Keep the architecture’s specification map consistent with changes in document roles.

## Repository drafting conventions

- Describe the current protocol in direct technical prose. Keep decision history in issue records and exploratory proposals in notes. Describe one coherent protocol or profile unless the document explicitly compares alternatives.
- For new or substantially rewritten specifications, use the suite’s draft format unless the document’s role warrants a different structure. Give the title and subtitle, version, and editors. Begin with numbered Status, Abstract, and Introduction sections, starting at 1. In Status, identify the document’s role, normative or informational standing, draft stage, use of requirement keywords, and IETF standing where relevant.
- Use descriptive sentence-case headings and short paragraphs. Organize procedures around the responsible actor and the operation being specified. Follow the primer’s capitalization for names such as Artipoint, Articulation Statement, Channel, and Effective Governance Set. Reserve backticks for literal identifiers, tokens, fields, or wire values and use prose styling for concepts.
- Use BCP 14 language (RFC 2119 and RFC 8174) for actual requirements. In informational documents, identify the owner of any summarized requirement. Clearly identify normative statements in mixed sections. Mark examples and walkthroughs as informative unless a procedure is explicitly normative. Keep core requirements in their owning sections.
- Separate normative and informative references where the distinction matters to implementation. Cite the governing source for cryptography, wire formats, and security-sensitive behavior. Identify and justify any normative dependency on an unstable draft.

## Interoperability review

Check that independent implementers can determine the same result from the document. For each field or procedure, specify permitted inputs, presence rules, the responsible layer, processing order, and the observable outcome on success or failure. Cover retries, replay, idempotency, version skew, and unsupported values where they affect interoperability. Verify worked examples against the owning grammar, field definitions, and processing rules.

For each extensible namespace, describe its initial assignments, allocation and change control, collision prevention, and any expert review. Specify handling for unknown, duplicate, conflicting, and unsupported values. Identify private or experimental ranges. Under repository conventions, include IANA Considerations for interoperable namespaces and state explicitly when no IANA action is requested.

## Security, privacy, and operations

- **Security Considerations** are required for protocol and normative subsystem specifications. Describe the trust assumptions, threats, consequences of failure, and limits of protection. Cover eavesdropping, replay, insertion, deletion, modification, impersonation, downgrade, and denial of service where relevant. Check for Channel confusion, incorrect identity binding, bootstrap trust confusion, stale governance state, failed key rotation, and authenticated delivery that could acquire unauthorized semantic effect.
- **Privacy Considerations** are required where identifiers or metadata can expose activity or relationships. Identify what remains observable when payloads are encrypted, including authorship, timing, discovery or governance metadata, participant sets, and trust graphs. Consider correlation across Channels, replicas, and time.
- **Operational Considerations** are recommended for deployable protocols such as Channels, ALSP, Bootstrap, and Trust and Identity. Include the operational conditions that affect correct deployment or recovery. Architecture and terminology documents may omit this section when it falls outside their purpose.
