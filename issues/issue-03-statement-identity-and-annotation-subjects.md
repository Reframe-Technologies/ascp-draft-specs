# Issue 03: Statement identity and Annotation subjects

Date: 2026-12-09

Status: Resolved for identity and Annotation scope

## Problem

Every Articulation Statement carries an outer UUID. The grammar described that field as the identifier of “this Artipoint,” yet a Connection relates existing Artipoints and introduces none. For a Statement with outer UUID `X` declaring that `A supports {B}`, the operands already identify the two Artipoints. What does `X` identify, and which of these UUIDs can serve as the subject of an Annotation?

The distinction matters when two participants independently declare the same relationship. Looking up the source, verb, and target yields the same result for both declarations. Treating that result as their identity loses the ability to refer to one participant’s contribution. Treating each declaration as a new Artipoint would instead make it eligible for Annotation and change what a Connection creates.

## Decision

The outer UUID identifies the entire authored Statement. For an Instantiation or Construction, that same UUID identifies the Artipoint introduced by the Statement and can be used to annotate it. For the Connection above, `X` identifies the declaration, including all its targets. An Annotation may target Artipoint `A` or `B`. The Connection identified by `X` is ineligible because an Annotation applies only to an Artipoint.

## Rationale

Suppose Alice and Bob each declare that paper A supports decision B. A view can show one relationship while retaining both authored declarations. If Alice later supersedes or withdraws her declaration, it matters which declaration her action addresses and what effect Bob's declaration still has. This is a question for verb semantics. Applying metadata to either Artipoint would describe the paper or the decision.

## Incorporation

The [grammar](../specs/ascp-artipoint-grammar-a-structure.md) specifies the outer UUID in §5.1, the subject of Annotation in §6.2, and the addressability of distinct declarations in §9.5. The [terminology primer](../specs/ascp-terminology-primer.md) summarizes Artipoint references in §3.2.
