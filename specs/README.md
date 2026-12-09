# ASCP specification index

The Agents Shared Cognition Protocol (ASCP) specifications are working drafts open for technical review and implementation feedback. The [repository overview](../README.md) introduces the protocol and the project.

## Recommended reading order

Start with the architecture overview for the system model. Consult the companion specification that owns a behavior for its normative requirements.

| Specification | When to read it |
| --- | --- |
| [The Agents Shared Cognition Protocol](./the-agents-shared-cognition-protocol.md) | Start here to understand how ASCP represents and shares coordination across participants and applications. |
| [Terminology Primer](./ascp-terminology-primer.md) | Look up the shared vocabulary used throughout the suite. |
| [ASCP Stack](./ascp-stack.md) | Identify which layer is responsible for a protocol function and how the layers fit together. |
| [Artipoint Grammar](./ascp-artipoint-grammar-a-structure.md) | Read this to encode, parse, and interpret articulation patterns. |
| [Channels](./ascp-channels-secure-distribution-layer.md) | Read this to implement Channel envelopes and their cryptographic processing. |
| [LogSync Protocol (ALSP)](./ascp-logsync-protocol-alsp.md) | Read this to synchronize Channel logs between replicas. |
| [Trust and Identity Architecture](./ascp-trust-and-identity-architecture.md) | Consult this to establish authorship and evaluate identity and trust from recorded evidence. |
| [Governance and Access Control](./ascp-governance-and-access-control.md) | Consult this to determine effective membership, roles, and authority. |
| [Bootstrap Process and Channel Discovery](./ascp-bootstrap-process-and-channel.md) | Read this to initialize a replica and discover Channels. |
| [Profile for Coordinated Work](./ascp-profile-for-coordinated-work.md) | Use this profile to represent decisions, commitments, and tasks in a shared work context. |
