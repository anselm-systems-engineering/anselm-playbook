# KC-002: The Contract as a Knowledge Cell

> **Type:** Design  
> **Status:** Final  
> **Author:** Radosław Żak-Brodalko with an AI co-pilot  
> **Date:** 2026-12-07  
> **Tags:** `#anselm` `#knowledge-cell` `#contract` `#verification`

---

## 1. Context

ANSELM's knowledge cells have so far been read by people: needs, functions, components, decisions, constraints. Each has a human consumer — an architect, a reviewer, a stakeholder.

The review-gated email work produced an artifact of a different kind. The contract — operations, data shapes, exit codes, safety rules, capability matrix — is read by a *machine*: a test suite that decides whether an implementation may touch a real mailbox. Its consumer is an automatic judge, not a reader.

This cell argues that such an artifact deserves to be a first-class cell type.

## 2. Content

### 2.1 What a contract cell contains

- **Operations** — the commands, their arguments and their outputs.
- **Shapes** — the exact JSON or data structures, including what is forbidden (in this case: no `bcc`, no attachments).
- **Failure semantics** — exit codes and their meanings, including which failures must never be silent.
- **Invariants** — what must never happen, regardless of input.
- **Capability requirements** — what the environment must provide, and what to do when it does not.
- **Acceptance** — the checks that decide whether an implementation conforms.

### 2.2 The consumer test

The ontology article proposed a brutal rule for formal elements: *which query, checker, or integration point consumes this?* A contract cell passes that test more directly than any other cell type. Its consumer is named in the cell itself — the suite that runs against every implementation.

A decision record explains why something was chosen. A contract states what must be true and hands the check to a machine. The second form is stronger where the stakes are irreversible, because it does not depend on a reader's attention.

### 2.3 What makes a contract good

Measured, not asserted. In this case:

- A stranger implemented the contract from the documents alone and passed 21 checks — but reported 14 ambiguities. Precision is not a matter of length; it is a matter of what a competent stranger cannot infer.
- A suite written from the contract found a hole the author's suite missed: an approval consisting of spaces was accepted as consent. The contract said "refuse without `--approved`", but did not say that whitespace is not an approval. The repair was a line in the contract, not a patch in the code.
- The contract promised a preview on every transport. It was true on one. The contract had no requirement that made the difference detectable until a test was written for the second transport.

The general lesson: **every sentence of a contract should name the check that enforces it.** A sentence without a check is a preference dressed as a requirement.

### 2.4 Where the contract lives

In the knowledge ecosystem, next to the decision it constrains and the need it serves. Not in the implementation, not in a code comment, not in a reviewer's memory. The implementation is a view; the contract is part of the corpus.

## 3. Conclusions

1. The contract is the only cell type whose consumer is an automatic judge — and that is precisely why it belongs in the knowledge corpus rather than in the codebase.
2. A contract without an enforcing check is a preference; a check without a contract is a superstition. The pair is the artifact.
3. Contract precision is measurable: hand it to a stranger and count what they cannot infer, weighted by consequence.
4. Contracts change more slowly than implementations, which is the signature of a source rather than a view.

## 4. Open Questions

- [ ] Should the contract be a distinct cell type (`contract`) or a section of the decision cell?
- [ ] How granular should a contract be before it becomes an implementation in disguise?
- [ ] Can a contract be generated, and if so, what is the oracle for the contract itself?
- [ ] How should contracts be versioned relative to the implementations they judge?

## 5. Related Knowledge Cells

- [experience-report.md](./experience-report.md) — the measurements behind these claims
- [oracle-independence.md](./oracle-independence.md) — what makes the consumer trustworthy
- [limitations.md](./limitations.md) — where the contract idea is untested

---

*Complexity seeking clarity.*
