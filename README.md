# ANSELM Playbook

> **Knowledge-First Systems Engineering with AI**

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## What is ANSELM?

ANSELM is a systems engineering approach that puts **knowledge before artifacts** and treats **AI as an intellectual partner**, not just a tool.

Core principles:

- 🧠 **Knowledge-First** — Build understanding before diagrams
- 🤖 **AI as Co-Pilot** — Partner with AI for reasoning, not just generation
- 🔄 **Disposable Views** — Diagrams are outputs, not sources of truth
- ✅ **Continuous Coherence** — Validate consistency at every step
- 📄 **Open Ecosystem** — Plain text (Markdown) over proprietary tools

→ Read the full manifesto at [anselm.ing](https://anselm.ing)

---

## What is this Repository?

This repo provides the **practical implementation** of ANSELM principles:

| Manifesto (anselm.ing) | Playbook (this repo) |
| ---------------------- | -------------------- |
| *Why* — Philosophy | *How* — Practices |
| Principles | Patterns |
| Inspiration | Templates |
| Timeless | Versioned |

---

## Repository Structure

```text
anselm-playbook/
├── README.md                    # You are here
├── CONTRIBUTING.md              # How to contribute
├── LICENSE                      # CC BY-SA 4.0
│
├── playbook/
│   ├── ANSELM-Playbook.md       # Main operational guide
│   ├── patterns/
│   │   └── ANSELM-Patterns.md   # Patterns & Anti-patterns
│   └── templates/
│       ├── knowledge-cell.md
│       ├── decision-record.md
│       ├── session-log.md
│       ├── project-canvas.md
│       └── context-transfer.md
│
├── case-studies/
│   ├── regulatory-dms/          # Full case study (anonymized)
│   │   ├── README.md
│   │   └── knowledge-cells/
│   │       ├── experience-report.md
│   │       ├── value-proposition.md
│   │       ├── limitations.md
│   │       ├── ai-perspective.md
│   │       └── recommendations.md
│   │
│   ├── review-gated-email/      # Contract, enforcement, verification
│   │   ├── README.md
│   │   └── knowledge-cells/
│   │       ├── experience-report.md
│   │       ├── contract-as-knowledge.md
│   │       ├── oracle-independence.md
│   │       └── limitations.md
│   │
│   └── business-cases/          # Success references
│       ├── README.md
│       └── financial-sector-log-collector.md
│
└── integrations/                # Future: TOGAF, SAFe, SysML guides
    └── README.md
```

---

## Quick Start

### 1. Read the Playbook

Start with [playbook/ANSELM-Playbook.md](playbook/ANSELM-Playbook.md) — a complete operational guide including:

- 30-minute quick start
- Four-phase workflow
- Prompting patterns
- Troubleshooting

### 2. Use Templates

Copy templates from [playbook/templates/](playbook/templates/) to your project:

- `knowledge-cell.md` — Capture any knowledge
- `decision-record.md` — Document decisions (ADR-style)
- `session-log.md` — Track AI collaboration sessions
- `project-canvas.md` — One-page project overview
- `context-transfer.md` — Hand off between sessions/people

### 3. Learn from Case Studies

Review [case-studies/](case-studies/) for real-world ANSELM applications. Each case study includes:

- Context and constraints
- How ANSELM was applied
- Lessons learned
- Knowledge Cells produced

---

## Case Studies

| Case Study | Domain | AI Model | Key Insight |
| ---------- | ------ | -------- | ----------- |
| [Regulatory DMS](case-studies/regulatory-dms/) | Public Sector | Claude | First ANSELM case study, co-authored with AI |
| [Review-Gated Email](case-studies/review-gated-email/) | AI Tooling | Fresh agent sessions | A contract holds only where it is tested |

*Want to add your case study? See [CONTRIBUTING.md](CONTRIBUTING.md)*

---

## The AI Perspective

This repository includes something unique: **Knowledge Cells written by an AI** reflecting on its experience as an ANSELM co-pilot.

> "ANSELM is the first manifesto that takes AI seriously as a participant in the systems process. But the manifesto writes about AI in third person. Maybe it's worth asking AI how it feels as a co-pilot?"
>
> — From [AI Perspective](case-studies/regulatory-dms/knowledge-cells/ai-perspective.md)

We believe this meta-reflection adds unique value to the methodology discussion.

---

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for:

- Adding case studies
- Improving templates
- Proposing new patterns
- Translations
- Integration guides (TOGAF, SAFe, SysML, etc.)

---

## License

This work is licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

You are free to:

- **Share** — copy and redistribute
- **Adapt** — remix, transform, build upon

Under these terms:

- **Attribution** — Credit ANSELM Playbook contributors
- **ShareAlike** — Distribute derivatives under the same license

---

## Acknowledgments

- [anselm.ing](https://anselm.ing) — The ANSELM manifesto
- First case study contributors and the AI co-pilot who provided a unique perspective
- The systems engineering community exploring AI-augmented practices

---

*Complexity seeking clarity.*
