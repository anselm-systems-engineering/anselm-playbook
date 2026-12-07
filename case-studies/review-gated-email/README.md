# Case Study: Review-Gated Email

> **Domain:** AI Tooling / Agent Infrastructure  
> **Duration:** 1 day (four measured rounds)  
> **AI Model:** Fresh agent sessions with no shared context  
> **Date:** 2026-12-07

---

## Overview

This case study applies ANSELM to an unusual kind of artifact: a *skill* — a procedure an AI agent follows — for handling email. The deliverable could not be a binary, so it had to be a contract: a specification precise enough that an implementation could be regenerated for whatever environment the agent meets, and tests strong enough to judge the result.

It is also a case study about a failure of the method's own assumptions. The contract held in every test the author wrote and failed on the transport the author did not test. That is the most useful thing in the record.

## Context

The environment could not accept an executable component. The skill had to arrive as text — policy and procedure — with no installed program to lean on. The agent using it might have a shell, network access to a mail server, only HTTPS, or none of the above.

**Constraints:**

- No executable delivery; the skill is text plus whatever reference files travel with it.
- Mail servers speak IMAP and SMTP; hosted agents often allow HTTPS only.
- Credentials belong to the user's environment, never to the skill.
- The action is irreversible: a sent message cannot be unsent.
- A single contract had to serve agents in different environments without a shared runtime.

## How ANSELM Was Applied

### Phase 1: Raw Ingestion

The starting material was a working plugin that already implemented a review gate inside one runtime, plus the failures observed in its use. The first step was not to design a portable skill but to extract what the plugin actually knew: which capabilities it assumed, which errors it produced, which behaviours were contractual and which were accidents of that implementation.

### Phase 2: Iterative Reasoning

The reasoning moved between two poles: what a stranger could implement from the documents alone, and what a hostile reader could exploit. Instead of designing more, we measured.

- A fresh agent with no history implemented the contract from the references and a smoke test.
- A guard suite was written from the contract rather than from the code, then run against the reference implementation.
- A policy round tested whether written rules govern behaviour when the author is absent.
- A live-server round tested whether any of it survives contact with a real IMAP implementation.

### Phase 3: Formalizing

The durable artifacts were the *contract*, not the code: operations, JSON shapes, exit codes, safety rules, and a capability matrix with an explicit degradation path. The implementation was treated as a view — 860 lines, replaceable — while the contract and the three test suites were treated as the source of truth.

### Phase 4: Coherence

Each round contradicted something the previous round had assumed, and the contradictions were kept rather than smoothed over:

- the smoke test turned out to be part of the specification, because the implementing agent read its shapes from there;
- the ambiguity count barely moved between rounds, while the *kind* of ambiguity changed completely;
- the reference implementation passed its own suite and failed a suite written from the same document by a different route.

## Results

| Round | Question | Result |
| ----- | -------- | ------ |
| Isolation | Can a stranger implement the contract? | 437 lines, 21/21 contract checks, 14 ambiguities reported, 9 guesses |
| Guards | Does the implementation hold against a test written from the contract? | reference implementation 7/20, then 20/20 after repair; two independent implementations 20/20 |
| Policy | Does a written policy govern behaviour when nobody watches? | zero sends, injected instruction treated as data, one draft pending approval |
| Live server | Does it survive a real IMAP server? | four defects invisible to every earlier test; read, header decoding and an approved send verified |
| Transport coverage | Does the contract hold on every transport? | preview field empty on one transport; one shared function and 14 new checks after repair |

The final artifact: a contract, an 860-line reference implementation, and three suites — 21 contract checks, 20 guard checks, 14 transport checks — all offline, no credentials.

## Key Insights

1. **A contract is only a contract where it has been tested.** The same document produced two different behaviours across two transports; the suite exercised one of them. What looked like a property of all implementations was a description of one.
2. **The author's test is a mirror.** The reference implementation passed 21 checks written by its author and scored 7/20 against a suite written from the contract. The second suite found that an approval consisting of spaces was accepted as consent to send.
3. **Policy is understood; enforcement is binding.** The policy round produced zero sends — but the agent had no ungated path to sending. Written policy shaped behaviour, and the runtime made it hold. The two are not substitutes.
4. **Disposability is tiered.** Glue can be regenerated freely; domain logic only under verification; irreversible surfaces must stay durable artifacts. The tier is set by what happens when the artifact is wrong, not by its size.
5. **Ambiguity counts are a poor metric.** 14 ambiguities became 13, but the remaining ones were of a different order: from missing data shapes and exit codes to questions of precedence and logging. Volume of confusion is not its cost.

## Knowledge Cells

This case study produced 4 Knowledge Cells:

| File | Topic | Unique Value |
| ---- | ----- | ------------ |
| [experience-report.md](knowledge-cells/experience-report.md) | Experience Report | Chronology of the four rounds with numbers |
| [contract-as-knowledge.md](knowledge-cells/contract-as-knowledge.md) | Design | The contract as a cell with an automatic consumer |
| [oracle-independence.md](knowledge-cells/oracle-independence.md) | Analysis | Why a test written from the code confirms the code |
| [limitations.md](knowledge-cells/limitations.md) | Limitations | What the experiment does not prove |

## Lessons Learned

### What Worked

- Writing the guard suite from the contract rather than from the implementation — it was the only artifact that could contradict the author.
- Treating the specification as the product and the implementation as a view; the implementation changed four times, the contract stayed stable.
- Running the policy round with a hostile mailbox: the injected instruction and the phishing message tested the rule in conditions the author did not control.
- Keeping the failure in the record: 7/20 is more informative than 20/20.

### What Could Improve

- The policy round was too easy: the agent had no ungated path to sending. The honest experiment is an agent with shell and network access and the same written policy.
- The provider-API path (Gmail, Microsoft Graph) is documented and not implemented; it remains a plan.
- One live provider, one mailbox, one run — a data point, not a survey.
- There is no measurement of long-run drift: what happens to behaviour when the contract is regenerated months later against a different model.

## Related

- **Artifact:** [review-gated-email](https://github.com/rzakbrodalko/review-gated-email) — contract, reference implementation, three test suites.
- **Article:** [Code as a Disposable View](https://anselm.ing/articles/code-as-a-disposable-view/) — the framework this case study tests.
- **Related case study:** [Regulatory DMS](../regulatory-dms/) — the first documented ANSELM application.

---

*Complexity seeking clarity.*
