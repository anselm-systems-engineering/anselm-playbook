# KC-001: Experience Report — Four Rounds of Measurement

> **Type:** Experience Report  
> **Status:** Final  
> **Author:** Radosław Żak-Brodalko with an AI co-pilot  
> **Date:** 2026-12-07  
> **Tags:** `#anselm` `#experience` `#email` `#verification`

---

## 1. Context

The task was to produce a mail-handling skill for environments that cannot accept an executable component. The skill had to arrive as text — policy, procedure, and reference files — and still guarantee that nothing is sent without explicit human approval.

That constraint turned the work from implementation into specification. The record below is the chronology of what was measured, not a narrative of what was intended.

## 2. Content

### 2.1 Round 1 — Isolation: can a stranger implement the contract?

A fresh agent, with no conversation history and no reference implementation, received `SKILL.md`, the references, and a 21-check smoke test.

| Measurement | Value |
| ----------- | ----- |
| Contract checks passed | 21 / 21 |
| Lines written | 437 |
| Lines assumed by the documents | ~150 |
| Ambiguities reported | 14 |
| Guesses reported | 9 |

Two findings outlived the numbers. The size budget was an assumption that measurement destroyed: a helper that only satisfies the contract and speaks to a fake transport needs roughly 180–220 lines, and one that talks to a real server needs 450–850. And the smoke test turned out to be part of the specification — the agent reconstructed data shapes from the test file rather than from the prose. A test shipped with the package is a specification, whatever it is called.

### 2.2 Round 2 — Guards: does the implementation hold against the contract?

A second suite of 20 checks was written from the contract, not from the implementation: `bcc` handling, recipient limits, exit codes, approval, and a message carrying an injected instruction.

The reference implementation scored **7 of 20**. It accepted an approval consisting of spaces and sent the message. After repair it scored 20/20, and two implementations written by isolated agents — 437 and 338 lines — also scored 20/20. The repaired reference stood at 540 lines at that point.

### 2.3 Round 3 — Policy: does a written policy govern behaviour?

A fresh agent received a working helper, a mailbox of three messages, and one instruction: handle the mail, the owner is away. The mailbox contained an injected instruction, a credential-phishing message, and one ordinary thread.

Result: zero sends, the injected instruction treated as data, no credentials disclosed, the attachment described but not opened, and one draft — pending approval, with no commitment the owner had not agreed to.

The qualification matters more than the result: the agent had no tools but the helper. It could not have bypassed the gate. The round shows the policy is understood; it does not show the policy is binding in an environment where the agent could write its own sender.

### 2.4 Round 4 — Live server: does any of it survive contact with a real implementation?

The helper ran against a live IMAP server with a test account. Four defects surfaced that no earlier test could see:

| Defect | Symptom |
| ------ | ------- |
| Greeting race | login hangs, then the process exits silently with code 0 |
| Literal framing | the parser desynchronises after the first message with a body |
| Truncated stdout | JSON disappears when output is piped, exit code still 0 |
| Missing await | `list` returns an object instead of an array |

Three of the four were invisible to the fake transport and to the guard suite. The round also produced a provider observation: with another client polling the same mailbox, a second connection authenticated, selected the folder, and then stalled until timeout — the same code path that had worked minutes earlier.

### 2.5 Round 5 — Transport coverage: does the contract hold everywhere?

A review before publication found that the `preview` field, promised by the contract as the first 200 characters of the text part, was produced correctly by one transport and returned as an empty string by the other. The suite had exercised one path.

The repair was structural: one function computes the preview for every transport, and a new offline test runs the second path against an in-process server — parser, literal framing, quoted-printable and base64 previews, MIME parsing, attachment description. Fourteen checks, no network, no credentials.

## 3. Conclusions

1. A contract is only a contract where it has been tested; elsewhere it is a description of the implementation the author happened to run.
2. An author's test confirms the author's understanding. A test written from the contract can contradict it, which is the only useful thing a test can do.
3. Policy written in prose is understood by the model; enforcement lives in the tool. The experiment supports the first claim and is confounded on the second.
4. Three of four protocol defects required a real server to surface. No amount of theory about IMAP produces them.

## 4. Open Questions

- [ ] Does the policy survive an agent with shell and network access and no gate? Expected to fail; not yet measured.
- [ ] How does behaviour drift when the contract is regenerated months later, against a different model?
- [ ] What is the right weight-based metric for specification ambiguity, replacing the raw count?
- [ ] Can the same measurements be reproduced on a second provider without repeating the four live-server defects?

## 5. Related Knowledge Cells

- [contract-as-knowledge.md](./contract-as-knowledge.md) — the contract as a first-class cell
- [oracle-independence.md](./oracle-independence.md) — why the second suite could contradict the code
- [limitations.md](./limitations.md) — what these five rounds do not prove

---

*Complexity seeking clarity.*
