# ASCP Profile for Coordinated Work

**Public Comment Draft —** *Request for community review and collaboration*

Version: 0.15 — Informational (Pre-RFC Working Draft)
December 2026

**Editors:** Jeffrey Szczepanski, Reframe Technologies, Inc.; contributors

# 1. Status of This Document

This document is part of the ASCP specification suite and defines a **Layer-3 semantic profile** for coordinated work. It specifies two complementary families of Coordination Constructs—**Rationale Constructs** and **Work Coordination Constructs**—and a cross-family articulation construct, **Commitment**, that binds decisions to coordinated work.

This document is **not** an Internet Standards Track specification. It has not undergone IETF review, has no formal standing within the IETF process, and is provided solely for early review and experimentation. Implementations based on this document should be considered **experimental**.

The key words “MUST”, “MUST NOT”, “SHOULD”, “SHOULD NOT”, and “MAY”, when used in this document, are to be interpreted as described in RFC 2119 and RFC 8174.

# 2. Abstract

Modern organizations rely on “systems of record” to maintain canonical state for operational objects such as accounts, opportunities, tickets, incidents, and projects. However, the **coordination substrate** that actually determines how these objects evolve—justifications, exceptions, approvals, precedents, and cross-system synthesis—often remains trapped in ephemeral conversations and informal judgment.

This document defines a Layer-3 ASCP profile for capturing that coordination as durable **articulation work**: immutable, addressable, semantically typed Artipoints arranged into an interpretable coordination graph. The profile introduces:

- **Rationale Constructs** to capture issues, options, assumptions, arguments, evidence, and decisions.
- **Work Coordination Constructs** to capture objectives, goals, tasks, lists, agendas, and discussion points.
- A **Commitment** bridging construct that binds decisions to articulated plans tied to goals and tasks.

Together, these constructs support deterministic materializations such as decision traces, execution plans, goal progress, meeting packages, and precedent indexes—without requiring mutable overwrites or centralized workflow platforms.

# 3. Introduction

## 3.1 Problem Statement

Coordination today is fragmented across tickets, documents, chats, emails, calls, and informal memory. While “systems of record” capture the final state (e.g., a discount value, an escalation flag, a closed ticket), they often fail to capture **why that state was allowed to happen**, including:

- which policy or rule was applied or overridden,
- which exception path was invoked,
- who approved or objected,
- what precedent influenced the decision, and
- what work was committed to as a result.

For human teams this produces re-learning, inconsistent judgment, and brittle onboarding. For agentic systems it produces ambiguous execution, limited auditability, and an inability to learn from precedent.

## 3.2 Approach

ASCP addresses this gap by treating coordination as first-class data: **articulation work made durable**.

This profile separates the *justification of work* (why) from the *organization of work* (what). **Rationale Constructs** capture why a course of action was chosen, while **Work Coordination Constructs** capture what work is being undertaken as a result. Neither family functions as an execution engine, policy system, or authority model. Keeping them distinct prevents coordination semantics from collapsing into workflow control or decision enforcement, while preserving durable traceability between decisions and the work they authorize through an explicit articulation boundary.

Accordingly, this profile defines an interoperable Layer-3 semantics for coordinated work by standardizing:

- the **Rationale Construct (RC)** and **Work Coordination Construct (WCC)** families and their minimal completeness,
- required **link invariants** between construct instances, and
- deterministic **derived semantic structures** (“materializations”) that ASCP-compliant applications and agents compute identically across replicas.

These materializations represent *interpreted coordination structures*, not executable control flows, automation logic, or enforcement mechanisms.

## 3.3 Relationship to Other ASCP Specifications

This profile depends on and assumes:

- the **ASCP Terminology Primer** for canonical vocabulary (Artipoint, Artipoint Expression, Articulation Statement, Articulation Sequence, Coordination Construct, Semantic Construct, Derived Semantic Structure),
- the **ASCP Artipoint Grammar** for syntactic validity and operator definitions (`references`, `supports`, `annotates`, `assembles`, `groups`, `replaces`),
- the **ASCP Governance and Access Control** specification for participation semantics and authoring authority, and
- the **ASCP Identity & Trust** and **ASCP Channels** specifications for verifiable authorship and distribution.

## 3.4 Syntax vs. Semantics Boundary

The ASCP Artipoint Grammar defines the syntax of Artipoint Expressions. This document assigns **Layer-3 semantics** to specific Artipoint types and establishes evaluation rules for coordinated-work interpretation.

As with other ASCP Layer-3 specifications, this profile does **not** reserve global type identifiers. It defines a recommended vocabulary and interoperability expectations. Alternative or extended type systems MAY be used so long as they preserve the required invariants and materialization behavior.

## 3.5 Out of Scope

This document does not define:

- UI/UX requirements or workflow automation engines,
- transport-layer enforcement or replication semantics,
- canonical schemas for external ticket/project systems, or
- “rules engines” for enterprise policy logic.

# 4. Terminology

All terminology follows the **ASCP Terminology Primer**. The following additional terms are introduced for this profile:

## 4.1 Rationale Constructs (RC)

A **Rationale Construct** is a Coordination Construct whose primary role is to capture *why* work is done—including justification, deliberation, and decision—without prescribing execution or enforcement.

## 4.2 Work Coordination Constructs (WCC)

A **Work Coordination Construct** is a Coordination Construct whose primary role is to capture *what* work is being undertaken or tracked, without defining how it is executed or enforced.

## 4.3 Commitment

A **Commitment** is a cross-family articulation construct that binds rationale to coordinated work. It declares the explicit intent by which a Decision authorizes and frames a set of Goals and Tasks. A Commitment is neither a Rationale Construct nor a Work Coordination Construct; it exists specifically to establish traceability and legitimacy across those families.

## 4.4 Decision Trace

A **Decision Trace** is a derived semantic structure materialized from a subgraph rooted at a Decision, including its motivating Issue, selected Option, supporting Assumptions, Arguments, and Evidence, resulting Commitments, and associated Tasks and Task States within a given scope. Specific interpretive projections over a Decision Trace MAY be defined as named views (e.g., rationale-focused or work-focused views), all derived from the same underlying trace.

## 4.5 Work Item Proxy

A **Work Item Proxy** is a Construct whose payload denotes an external mutable artifact (e.g., a ticket or document) by URI or other locator, while semantic coordination relationships are expressed through ASCP operators and scope placement.

# 5. Model Overview

This profile models coordinated work as two semantic families joined by a cross-family articulation boundary:

1. **Rationale Constructs (RC):** capture decisions and their justification.
2. **Work Coordination Constructs (WCC):** capture the organization and tracking of work—including objectives, goals, tasks, and status assertions—without defining execution or enforcement semantics.
3. **Commitment:** a cross-family articulation construct that binds Decisions to coordinated work by assembling Goals and Tasks under explicit intent.

```
Issue → Options → (Assumptions + Arguments + Evidence) → Decision → Commitment → Tasks → Task State
                                      ↘              ↘
                                       ↘              Goal(s) → Objective(s)
                                        ↘
                                        Precedent (Decision ↔ Decision)
```

RCs and WCCs **MAY** appear as standalone Artipoints or as nodes within Contextual Constructs (Spaces, Streams, or Piles). A construct retains its semantic role in either placement. Placement can affect visibility, aggregation, or materialization.

All semantics are introduced strictly through Articulation Statements and their resulting Artipoints. Arrows in the conceptual structure denote semantic derivation and traceability relationships, not execution order, control flow, or temporal scheduling.

# 6. Rationale Constructs

Rationale Constructs (RCs) capture deliberation, justification, and decision outcomes without introducing execution, enforcement, or workflow control semantics.

## 6.1 Construct Types

### **6.1.1 issue**

An `issue` represents a question, problem statement, or matter requiring consideration or resolution. It establishes the scope of deliberation and serves as the root context for options, assumptions, arguments, evidence, and decisions—defining *what is being decided*, not how or whether it will be executed.

### **6.1.2 option**

An `option` represents a proposed course of action or alternative resolution for a given `issue`. Options enumerate the space of possible responses; they do not imply selection, commitment, or authorization, and may coexist without conflict until a decision is made.

### **6.1.3 assumption**

An `assumption` represents an articulated premise accepted for the purpose of reasoning, planning, or coordination, with contingent or unverified truth status. Assumptions capture reasoning dependencies that participants or agents rely on when evaluating options, forming arguments, making decisions, or framing commitments. Unlike evidence—which grounds deliberation through observed or referenced material—assumptions expose premises whose validity may later be confirmed, challenged, or revised.

### **6.1.4 argument**

An `argument` represents a reasoned position in favor of or against a specific `option`. Arguments capture evaluative judgment, interpretation, or reasoning contributed by participants or agents—explaining *why an option should or should not be selected*—without determining outcomes themselves.

### **6.1.5 evidence**

An `evidence` construct represents factual information, reference material, or external signals used to support or contextualize assumptions, arguments, options, or decisions. Evidence grounds deliberation in external observations without encoding interpretation or judgment.

### **6.1.6 decision**

A `decision` represents the articulated selection of an `option` in response to an `issue`. It records *what was chosen and why*, based on the available options, assumptions, arguments, and evidence at the time. A decision does not itself execute work or allocate responsibility; it establishes the authoritative rationale from which coordinated intent may later be articulated.

### **6.1.7 action**

An `action` represents an articulated intent, directive, or follow-on statement motivated by a `decision`. An action may capture recommended next steps, requests, or declared intentions within the rationale domain, but does **not** function as a `task` or introduce workflow execution semantics.

## 6.2 Denotation and Payload Guidance

Rationale Constructs MAY carry payloads that summarize the construct for humans or agents (e.g., short rationale summary) and/or denote external resources (e.g., `evidence` or `assumption` payload as `uri:`). Payloads are semantic anchors; structure and coordination meaning MUST NOT be encoded in payloads.

## 6.3 Link Invariants (Normative)

Within a shared scope:

- A `decision` **SHOULD** reference (`references`) exactly one `issue`.
- A `decision` **SHOULD** identify a selected `option` (e.g., `supports {option}`).
- An `option` **MUST** be associated with an `issue`, either by being assembled/grouped under that `issue`, and/or via `references {issue}`.
- An `assumption` **SHOULD** support (`supports`) an `argument`, `option`, or `decision` whose reasoning depends on that premise.
- An `argument` **SHOULD** reference (`references`) exactly one `option`.
- An `evidence` construct **SHOULD** support (`supports`) an `assumption`, `argument`, `option`, or `decision`.
- An `action` **SHOULD** reference (`references`) the `decision` that motivated it.

## 6.4 Evolution and Supersession

A subsequent `decision` **MAY** supersede (`replaces`) a prior decision for the same `issue`, and a subsequent `assumption` **MAY** supersede (`replaces`) a prior assumption to represent revision, validation, invalidation, or refinement of an articulated premise. When `replaces` is used, implementations **MUST** apply ASCP Sibling Displacement Behavior (SDB): masking applies only within parent scopes shared by both Artipoints, while preserving full history in the log.

# 7. Work Coordination Constructs

Work Coordination Constructs (WCCs) articulate work organization and tracking—objectives, goals, tasks, and groupings—without introducing execution semantics, enforcement logic, workflow control, or lifecycle management.

## **7.1 Construct Types**

### **7.1.1 objective**

An `objective` represents a high-level outcome or strategic aim toward which coordinated work is directed. Objectives provide framing and prioritization across multiple goals or initiatives without implying specific execution paths, task ordering, or success criteria beyond articulated intent.

### **7.1.2 goal**

A `goal` represents a concrete, intended outcome that contributes to an `objective`. Goals serve as coordination anchors for commitments and tasks, expressing *what is intended to be achieved* without prescribing execution or evaluation rules.

### **7.1.3 task**

A `task` represents a unit of articulated work to be undertaken or tracked. Tasks function as **Work Item Proxies**, typically denoting external mutable artifacts (e.g., tickets, issues, documents) via payload locators. When task execution depends on an articulated premise, a `task` **MAY** reference (`references`) the relevant `assumption` so downstream materializers can identify assumption-sensitive work.

### **7.1.4 list**

A `list` represents an explicit grouping of tasks or work items for organizational, planning, or tracking purposes. Lists provide structural grouping (unordered via `groups`, ordered via `assembles`) without imposing workflow execution order or completion requirements.

### **7.1.5 agenda (Optional)**

An `agenda` represents an articulated structure for a meeting or coordinated discussion, organizing discussion points, referenced artifacts, or intended topics without prescribing meeting outcomes or follow-up execution.

### **7.1.6 discussion_point (Optional)**

A `discussion_point` represents a specific topic, question, or focus area within an `agenda`. Discussion points may reference rationale constructs, commitments, tasks, assumptions, or evidence to frame conversation and coordination.

## 7.2 Work Item Proxy Binding (Normative)

A `task` **SHOULD** function as a Work Item Proxy:

- The `task` payload **SHOULD** be a locator that denotes the external mutable work item, typically `uri:"..."`.
- The locator in payload binds the task to the external system; `references` is reserved for semantic traceability to other Artipoints.

## 7.3 Decomposition and Organization (Normative)

Within a shared scope, producers **SHOULD** express planning structure using:

- `objective assembles {goal*}` (ordered) or `objective groups {goal*}` (unordered),
- `goal assembles {task*}` or `goal groups {task*}`, and/or
- `list assembles {task*}` or `list groups {task*}`.

## 7.4 Task Lifecycle and “Current State” (Normative)

A producer that records a task status change under this profile **MUST** append a new `task_state` assertion and preserve the prior assertions.

- `task_state` — an Artipoint type representing a status assertion for a task.

Rules:

- A `task_state` **MUST** reference (`references`) exactly one `task`.
- A later `task_state` **SHOULD** supersede (`replaces`) the prior `task_state` for the same task within the shared scope, enabling deterministic “current status” computation through scoped interpretive masking while keeping full lifecycle history available in the log.

Attributes MAY carry additional metadata (`owner`, `due`, `priority`), but do not introduce coordination relationships.

# **8. Commitment (Cross-Family Articulation Construct)**

A **Commitment** (`commitment`) is a singleton cross-family articulation construct whose sole purpose is to bind Rationale Constructs to Work Coordination Constructs through an explicit declaration of intent. No other Artipoint type serves this bridging role in this profile.

## **8.1 Semantics (Normative)**

A `commitment` represents an explicit declaration of intent and an articulated coordination plan grounded in a `decision` and oriented toward one or more `goal` Artipoints. It serves as the **normalization point** where rationale becomes articulated work context.

A `commitment` does **not** represent a binding obligation, an enforceable contract, an approval mechanism, or a protocol-level execution directive. It expresses *that* work is intended and *how it is framed for coordination*, not *how or whether* that work is executed.

## **8.2 Link Invariants (Normative)**

Within a shared scope, a `commitment` Artipoint **MUST** satisfy the following invariants:

- A `commitment` **SHOULD** reference (`references`) exactly one originating `decision`.
- A `commitment` **SHOULD** support (`supports`) one or more `goal` Artipoints it advances.
- A `commitment` **MUST** assemble (`assembles`, ordered) or group (`groups`, unordered) the set of `task` Artipoints that implement the committed work.
- A `commitment` **MAY** reference (`references`) `assumption` Artipoints that materially constrain or justify the coordination plan.
- A `commitment` **MAY** assemble (`assembles`) related `action` Artipoints, but such actions **MUST NOT** be treated as the executable work substrate.

## **8.3 Architectural Role and Non-Bypass Guidance (Informative)**

Direct attachment of tasks to decisions without an intervening `commitment` is permitted by the ASCP grammar, but **discouraged by this profile** so that intent, legitimacy, and traceability remain explicitly articulated.

## **8.4 Plan Revision and Evolution (Normative)**

A subsequent `commitment` **MAY** supersede (`replaces`) an earlier `commitment` to revise articulated intent, re-frame planned work, or reassign tasks without rewriting decisions, mutating tasks, or erasing historical articulation. Sibling Displacement Behavior (SDB) applies as defined by ASCP.

## **8.5 Commitment as Articulation Work (Informative)**

In Computer-Supported Cooperative Work (CSCW) research, *articulation work* refers to the meta-work required to align tasks, roles, responsibilities, and interpretations so that cooperative activity can proceed—including not only deciding *what* should be done, but explicitly establishing *that* work is authorized, expected, and coordinated. Within this profile, `commitment` performs this exact function: recording the deliberate act by which a decision legitimizes and frames coordinated work.

# 9. Derived Semantic Structures and Materialization

This section defines derived semantic structures (“views”) that materializers **SHOULD** compute deterministically from Artipoints and operators within a shared scope. These views define interpretive projections over coordination artifacts, not required user interfaces, runtime behaviors, or automation semantics.

## 9.1 Decision Trace View (Canonical)

Given a `decision` D, a materializer constructs the canonical **Decision Trace View** as the closure over:

- the referenced `issue`,
- the selected `option` (if present),
- supporting `assumption`, `argument`, and `evidence` Artipoints reachable via `supports` and `references`,
- any `commitment` that `references {D}`,
- `task` Artipoints assembled or grouped by such commitments, and
- the latest (unmasked) `task_state` for each task in that scope.

Other views defined in this section are deterministic projections derived from this canonical trace.

## 9.2 Decision-to-Work View (Decision Trace Projection)

A materializer **SHOULD** support the following projection of a Decision Trace, answering “what work came from this decision, and where does it stand?”:

`decision → commitment → tasks → current task_state`

## 9.3 Goal Progress View

Given a `goal` G, a materializer collects all commitments that `supports {G}`, then aggregates the `task` Artipoints assembled or grouped by those commitments alongside each task’s latest `task_state` in scope. Aggregation policy (e.g., percent complete) is implementation-defined, but input selection **MUST** be deterministic.

## 9.4 Precedent Index

Decisions **MAY** reference (`references`) other decisions as precedent. A materializer **MAY** expose inbound precedent references (“what later decisions cite this?”), outbound precedent references (“what did this rely on?”), and clustering by issue types or scope.

## 9.5 Meeting Package View

An `agenda` assembles or groups `discussion_point` Artipoints, each of which **SHOULD** reference (`references`) the artifacts it intends to cover (decisions, commitments, tasks, assumptions, evidence). A materializer **SHOULD** produce a “meeting package” bundling those referenced traces and execution context.

# 10. Conformance

## 10.1 RC Producer

An implementation claiming RC Producer conformance:

- **MUST** emit syntactically valid Artipoint Expressions for RC types, and
- **MUST** satisfy the RC link invariants in Section 6.3 for any decision trace it produces.

## 10.2 WCC Producer

An implementation claiming WCC Producer conformance:

- **MUST** emit syntactically valid Artipoint Expressions for WCC types, and
- **MUST** support proxy tasks (Section 7.2) and task lifecycle representation (Section 7.4).

## 10.3 Commitment Producer

An implementation claiming Commitment Producer conformance:

- **MUST** emit commitments satisfying Section 8.2 invariants, and
- **SHOULD** support plan revision via `replaces`.

## 10.4 Materializer

A Materializer:

- **MUST** apply ASCP operator semantics and Sibling Displacement Behavior (SDB) consistently, and
- **SHOULD** support the derived semantic structures defined in Section 9.

# **11. Related Work, Precedent, and Design Lineage**

This specification builds on several decades of research and practice in cooperative work, distributed systems, decision support, and protocol design. This informative section situates the ASCP Coordinated Work Profile within established prior art.

## **11.1 Computer-Supported Cooperative Work (CSCW) and Articulation Work**

A foundational influence on this profile is the CSCW concept of **articulation work**: the meta-work required to align tasks, roles, dependencies, and interpretations so that cooperative activity can proceed (Schmidt & Bannon, 1992). Classic CSCW research demonstrated that coordination is not incidental to work, but a primary activity that must be explicitly supported rather than relegated to informal channels. Unlike traditional CSCW systems that *host* articulation work inside a single application or interface, ASCP *protocolizes* it as durable, interoperable data.

## **11.2 Design Rationale and Decision Representation Systems**

The Coordinated Work Profile draws on prior efforts to formalize decision-making and design rationale, including Issue-Based Information Systems (IBIS), Questions-Options-Criteria (QOC), and related argumentation models. While these models established durable patterns for representing framing, options, trade-offs, and conclusions, they often suffered from high authoring overhead and rigid schemas. ASCP adopts their structural lessons while avoiding prescriptive ontologies—allowing rationale structures to emerge incrementally through linked statements.

## **11.3 Append-Only Coordination History and Event-Derived State**

From distributed systems practice, ASCP draws on **append-only logs** and **event-derived state** (event sourcing). Durable records of change form the authoritative history, while current views are materializations derived via replay—enabling auditability, divergence analysis, and future reinterpretation without mandating a specific merge algorithm at Layer-3.

## **11.4 Provenance, Attribution, and Accountability**

ASCP extends established provenance models by binding cryptographic authorship directly to every Articulation Sequence rather than treating attribution as auxiliary metadata—making provenance a *structural* property of the coordination graph.

## **11.5 Multi-Agent Coordination and Commitment Semantics**

Research in multi-agent systems has long modeled coordination through social commitments: explicit, inspectable statements of expectation and fulfillment between autonomous actors. ASCP provides the neutral substrate on which such semantics can be layered without hard-coding formal obligation logic into the protocol.

## **11.6 Workflow, Process, and Case Management Standards**

Enterprise workflow and case management standards demonstrate that encoding executable process models directly into knowledge work makes systems brittle. ASCP deliberately avoids executable process semantics at Layer-3, keeping coordination structure durable even when execution paths change.

## **11.7 Lightweight Decision Capture in Practice**

Architecture Decision Records (ADRs) show that decision capture succeeds in practice when it is lightweight, append-only in spirit, and colocated with everyday work artifacts. Artipoints generalize this pattern across domains, participants, and tools.

## **11.8 Governance, Consensus, and Interpretive Stability**

Distributed technical communities recognize that decision legitimacy depends on transparent process, documented dissent, and the ability to revisit conclusions. ASCP preserves the interpretive record from which legitimacy can be assessed rather than encoding voting or authority rules into this profile.

## **11.9 Summary of Novel Contributions**

In contrast to prior systems, the ASCP Profile for Coordinated Work introduces:

1. A protocol-level substrate for articulation work, independent of applications or interfaces.
2. Immutable, addressable coordination primitives supporting emergent structure rather than fixed schemas.
3. Explicit separation of participation, visibility, and attention as distinct coordination dimensions.
4. Durable, replayable coordination history suitable for both human and agent interpretation.
5. A clear boundary between coordination representation and execution or automation semantics.

# **12. Non-Goals and Explicitly Avoided Anti-Patterns**

This informative section enumerates design goals explicitly excluded from the ASCP Profile for Coordinated Work and the architectural anti-patterns those exclusions avoid.

## **12.1 ASCP Is Not a Workflow or Process Execution Engine**

The Coordinated Work Profile does not define executable workflows, task state machines, orchestration logic, or process control semantics. Prior workflow standards demonstrate that executable semantics quickly become brittle in dynamic, human-centered work; ASCP represents coordination artifacts durably and leaves execution to tools built atop the protocol.

## **12.2 ASCP Is Not a Universal Ontology or Knowledge Graph Schema**

This profile introduces no closed ontology or reserved semantic types for goals, tasks, meetings, or roles. Semantics emerge through immutable Artipoints, typed relations, and shared interpretive conventions—avoiding schema rigidity that blocks cross-domain reuse.

## **12.3 ASCP Is Not a Replacement for Systems of Record**

ASCP complements authoritative transactional systems (project management tools, ticketing systems, document repositories, calendars, financial systems) by recording *why* actions were taken, *how* interpretations evolved, and *who* participated in decisions.

## **12.4 ASCP Does Not Impose Organizational Authority Models**

This profile does not encode role hierarchies, managerial authority, voting rules, quorums, or enforcement policies. Authority and governance vary across contexts and are evaluated separately via ASCP Governance and application policy.

## **12.5 ASCP Is Not a Real-Time Collaboration or Messaging Protocol**

ASCP omits real-time presence, message delivery guarantees, typing indicators, and conversational ordering—avoiding the conflation of durable coordination memory with transient interaction transport.

## **12.6 ASCP Is Not an AI Reasoning or Planning Framework**

ASCP provides shared, inspectable context upon which agents *may* reason, without standardizing planning algorithms, goal decomposition logic, or agent decision policies.

## **12.7 ASCP Does Not Require Global Agreement on Meaning**

Divergent interpretations, contested meanings, and evolving consensus are treated as first-class realities in the log rather than suppressed by premature semantic closure or enforced consensus.

## **12.8 ASCP Does Not Centralize Control or Coordination**

All coordination emerges from replicated, immutable contributions without requiring a central server, global coordinator, or single source of interpretive truth.

## **12.9 ASCP Does Not Optimize for Maximum Automation**

This profile prioritizes human legibility, inspectability, and agency over maximal automation—ensuring coordination infrastructure amplifies human judgment rather than obscuring or replacing it.

# 13. Security Considerations

Coordinated work traces contain sensitive operational context. Implementations **MUST**:

- verify Artipoint authorship per ASCP identity and signature requirements,
- respect governance semantics when interpreting authority and responsibility (including who is permitted to author within a scope),
- consider that payload URIs may reveal sensitive system endpoints or identifiers, and
- treat external evidence links and assumption payload URIs as potentially sensitive data requiring appropriate access control at lower layers.

This profile does not define cryptographic enforcement mechanisms; it assumes ASCP Channels and related security constructs provide distribution boundaries and confidentiality when required.

# 14. IANA Considerations

This document makes no requests of IANA.

# Appendix A. Examples (Informative)

## A.1 Decision → Commitment → Tasks → State (exception trace)

```
{ 100, AUTH1, 2025-12-25T10:30:00Z,
  [ISSUE1, 2025-12-25T10:00:00Z,
    [issue, "Renewal discount over policy cap?", string:"Cap 10% unless exception."]
  ];
  [OPT1, 2025-12-25T10:02:00Z,
    [option, "Approve 20% with exception", string:"Route approvals + record precedent"]
    references {ISSUE1}
  ];
  [EVID1, 2025-12-25T10:03:00Z,
    [evidence, "SEV1 incident list", uri:"https://pagerduty.example/incidents?sev=1&since=30d"]
  ];
  [ASM1, 2025-12-25T10:03:30Z,
    [assumption, "Incident impact threatens renewal", string:"Customer will churn without exception path"]
  ];
  [ARG1, 2025-12-25T10:04:00Z,
    [argument, "Service impact justifies exception", string:"pro"]
    references {OPT1}
  ];
  [SUP1, 2025-12-25T10:04:05Z, EVID1 supports {ARG1}];
  [SUP2, 2025-12-25T10:04:10Z, ASM1 supports {ARG1}];
  [DEC1, 2025-12-25T10:06:00Z,
    [decision, "Approve 20% under policy v3.2 exception", uri:"https://policy.example/v3.2"]
    references {ISSUE1}
  ];
  [DEC1S, 2025-12-25T10:06:05Z, DEC1 supports {OPT1}];
  [GOAL1, 2025-12-25T10:07:00Z,
    [goal, "Retain account", string:"Renewal secured this quarter"]
  ];
  [TASK1, 2025-12-25T10:08:00Z,
    [task, "Route exception to Finance", uri:"https://linear.example/issue/ABC-123"]
  ];
  [TASK2, 2025-12-25T10:08:10Z,
    [task, "Update CRM discount terms", uri:"https://salesforce.example/opp/006…"]
  ];
  [COM1, 2025-12-25T10:09:00Z,
    [commitment, "Execute renewal exception path", string:"Finance approval + CRM update"]
    references {DEC1}
  ];
  [COM1R, 2025-12-25T10:09:02Z, COM1 references {ASM1}];
  [COM1S, 2025-12-25T10:09:05Z, COM1 supports {GOAL1}];
  [COM1A, 2025-12-25T10:09:10Z, COM1 assembles {TASK1, TASK2}];
  [TASK1R, 2025-12-25T10:09:15Z, TASK1 references {ASM1}];
  [TS1, 2025-12-25T10:10:00Z,
    [task_state, "Open", string:"open"]
    references {TASK1}
  ];
  [TS2, 2025-12-25T10:30:00Z,
    [task_state, "Done", string:"done"]
    references {TASK1}
  ];
  [TS2R, 2025-12-25T10:30:01Z, TS2 replaces {TS1}];
}
```

## A.2 Objective hierarchy with work lists

```
{ 200, AUTH1, 2025-12-25T12:05:00Z,
  [OBJ1, 2025-12-25T12:00:00Z,
    [objective, "Reliability Q1", string:"Improve platform reliability"]
  ];
  [GOAL2, 2025-12-25T12:01:00Z,
    [goal, "Reduce P1 incidents", string:"< 2/month by end of quarter"]
  ];
  [OBJ1A, 2025-12-25T12:01:10Z, OBJ1 assembles {GOAL2}];
  [LIST1, 2025-12-25T12:02:00Z,
    [list, "Sprint 12", string:"Current sprint backlog"]
  ];
  [TASK3, 2025-12-25T12:02:30Z,
    [task, "Harden alert thresholds", uri:"https://linear.example/issue/OPS-440"]
  ];
  [TASK4, 2025-12-25T12:02:40Z,
    [task, "Tune autoscaling guardrails", uri:"https://linear.example/issue/OPS-441"]
  ];
  [LIST1A, 2025-12-25T12:03:00Z, LIST1 assembles {TASK3, TASK4}];
}
```

## A.3 Agenda tying together rationale and work

```
{ 300, AUTH1, 2025-12-25T14:02:00Z,
  [AGEN1, 2025-12-25T14:00:00Z,
    [agenda, "Renewal exception review", string:"Weekly exception and precedent review"]
  ];
  [DP1, 2025-12-25T14:01:00Z,
    [discussion_point, "Review DEC1 trace and outcomes", string:"Confirm precedent + audit approval chain"]
    references {DEC1, COM1}
  ];
  [AGEN1A, 2025-12-25T14:02:00Z, AGEN1 assembles {DP1}];
}
```

# Appendix B. Suggested Attribute Conventions (Informative)

Implementations MAY adopt consistent attribute keys for coordinated-work metadata, including:

- `role::responsible`, `role::accountable`, `role::consulted`, `role::informed` (as defined in governance profile)
- `priority := <scalar>`
- `due := <timestamp>`
- `owner := <participant>` (governance meaning)
- `status := <string>` (advisory; prefer `task_state` for semantic state)

Attributes do not create graph relationships; they are interpreted as metadata within the containing Artipoint Expression.
