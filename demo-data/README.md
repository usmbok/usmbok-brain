# USMBOK Brain demo data

Synthetic data exported from the prototype at v0.95.007 (2026-11-30). It is demo data only: the statement text comes from the 2026 Guide sample where available and is otherwise generated, and most Lexicon definitions are placeholders.

| File | What it holds |
|---|---|
| domains.json | 9 USMBOK domains with orientation (out = Outside-In, in = Inside-Out) and their areas |
| knowledge-areas.json | 54 knowledge areas with statement counts |
| statements.json | 25,771 best practice statements with stable IDs (USM110-0001), area, status (current, draft, review, stale, superseded) and linked concepts |
| lexicon-terms.json | 5,594 Lexicon terms with type, core flag, tags and definition |
| sectors.json | Industry sectors (USMBOK-0010 to 0180) with consumer and provider labels and subsectors |
| ontology.json | Base entities, relationships, journey phases and activities |
| research-sources.json | Research inbox sources and their candidate statements |
| publishing-queue.json | Items in the publishing cycle (statements, terms, ontology) |
| skills.json | Skills catalog |
| presenting-situations.json | "What brings you in today?" situations by sector |
| tiers-and-capabilities.json | Subscription tiers and the minimum tier for each capability |
| changelog.json, announcements.json | Release notes and the Home announcements |
| term-miner-seeds.json | Seed vocabulary the simulated term miner draws from |
| sector-packs.json | Sector pack store settings |

Next step, once the design is signed off: replace this with real imports (the 2027 Guide as PDF, Word or Markdown; Markdown folders with index.md navigation; zipped Markdown folders).
