# KC-004: Limitations — What This Case Study Does Not Prove

> **Type:** Limitations  
> **Status:** Final  
> **Author:** Radosław Żak-Brodalko with an AI co-pilot  
> **Date:** 2026-12-07  
> **Tags:** `#anselm` `#limitations` `#verification` `#email`

---

## 1. Context

The case study reports a contract that survived five rounds of testing and one defect that survived all of them until a review. The purpose of this cell is to state, precisely, where the claims stop.

A method that only records its successes is a belief system. The limits are part of the artifact.

## 2. Content

### 2.1 Unproven: the policy holds without a gate

Round 3 showed zero sends with a written policy and a gated tool. The agent had no other way to send. In an environment with a shell and network access, the same policy would rest entirely on the model's judgement.

**Status:** hypothesis untested. The expected result is failure. It should be measured, not assumed.

### 2.2 Unproven: the contract is complete

The contract held for the cases the suites covered. Two of them were added only after defects appeared: whitespace approval, and transport-specific preview behaviour. There is no evidence that the suite is complete — only that its known holes have been closed.

**Status:** open by construction. A contract is falsified, not verified.

### 2.3 Unproven: the provider-API path

The HTTP-only path for Gmail and Microsoft Graph is documented in the references and implemented nowhere. Environments that block raw TCP to 993 are exactly the ones this skill claims to serve, and for them the claim is currently a plan.

**Status:** documented, not implemented.

### 2.4 Narrow: one provider, one mailbox, one run

The live-server round used a single account on a single provider. Four protocol defects were found there; a second provider would likely surface a different four. The observation about concurrent connections (a second client stalling the same mailbox) is provider behaviour, not a general rule.

**Status:** a data point, not a survey.

### 2.5 Unmeasured: drift over time

The implementation was regenerated several times during one day, against effectively the same model and the same contract. Nothing was measured about what happens after months: whether a regenerated implementation drifts behaviourally while passing the same suite, and how quickly the oracle would notice.

**Status:** unmeasured. The failure mode is named in the framework; it is not yet observed.

### 2.6 Untested: the tiers

The framework proposes three tiers of disposability — glue, domain logic, irreversible surfaces — and places the send path in the third. That placement is an argument, not a measurement. Nothing in this case study tests whether the tier boundaries are drawn in the right place for other systems.

**Status:** conceptual, plausible, unvalidated.

### 2.7 Unmeasured: human factors

The gate assumes a human who actually reads the draft. The experiment measured the agent's behaviour, not the reviewer's. A gate that is always approved in two seconds is a technical control with no human control behind it, and this study offers no evidence about that behaviour.

**Status:** outside the scope, and probably the most important open question.

## 3. Conclusions

1. The supported claim is narrow: for this contract, on this provider, with this gate, the measured failures were found and repaired.
2. The unsupported claims are the interesting ones: policy without enforcement, provider-API coverage, long-run drift, and the human on the other side of the gate.
3. Every limitation above is a candidate for the next measurement, not a reason to weaken the claim.

## 4. Open Questions

- [ ] What does the policy round look like with an ungated shell available?
- [ ] How many repetitions are needed before a drift measurement is meaningful?
- [ ] Does a second provider reproduce the same four defect classes or a different four?
- [ ] How quickly do reviewers approve drafts, and does the gate change their reading behaviour?

## 5. Related Knowledge Cells

- [experience-report.md](./experience-report.md) — the rounds these limits refer to
- [oracle-independence.md](./oracle-independence.md) — why the suites could still miss things
- [contract-as-knowledge.md](./contract-as-knowledge.md) — the artifact whose completeness is in question

---

*Complexity seeking clarity.*
