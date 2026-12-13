# Signal Intelligence

**Which company deserves a closer look this week, and what should we ask its founders?**

Signal Intelligence is an independent AI research prototype for venture capital teams. Analysts can start with a company shortlist or describe an investment thesis to explore a small set of candidates. Each company gets a research brief with dated signals, source quotations and ten prioritized questions for a technical due diligence call.

## From public sources to analyst review

```mermaid
flowchart TD
  A["Company shortlist"] --> C["Collect public sources"]
  B["Investment thesis"] --> D["Discover candidates and check websites"]
  D --> C
  C --> E["Extract dated signals and supporting quotes"]
  E --> F["Check company identity, quotes, names and numbers"]
  F --> G["Assess eligibility and rank research priority"]
  F --> H["Look for contrary evidence and unknowns"]
  G --> I["Company brief and technical questions"]
  H --> I
  I --> J["Analyst review and decision history"]
```

## How to read a signal

Imagine a software company announces a partnership with a major retailer. The announcement confirms the partnership. It leaves the scale of adoption open.

| Brief | Illustrative finding |
| --- | --- |
| Why now? | The retailer announced a pilot last week. |
| What remains unclear? | Neither party disclosed paid usage or a rollout timeline. |
| What should we ask? | Which integrations would need to change before the pilot could expand to 100 stores? |

The priority score helps analysts allocate research time. It does not predict investment returns. Analysts can inspect the evidence, challenge assumptions and record their decisions.

**Prototype stack** · Python, Streamlit, SQLite or PostgreSQL, Docker

This repository presents the architecture and workflow. The implementation is private.
