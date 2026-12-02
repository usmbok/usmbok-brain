# USMBOK Brain

Interactive prototype of the USMBOK Brain: a second brain for the Universal Service Management Body of Knowledge. It covers statements, domains and knowledge areas, glossary, ontology, industry sectors, skills, research, publishing and the LEO companion.

**Current version:** see [`VERSION`](VERSION) (shown top right in the app). Changes are listed in [`CHANGELOG.md`](CHANGELOG.md).

> The prototype is a design mockup. IDs, counts, dates, research, prices and the payment flow are synthesized. Some statement wording comes from the 2026 Guide to the USMBOK.

## Repository layout

| Path | What it holds |
| --- | --- |
| `prototype/index.html` | The whole prototype in one file: HTML, CSS and JavaScript |
| `prototype/book.json` | Best practice statements and index terms from the 2026 Guide, mapped to areas |
| `prototype/*.png` | Globe logo and puzzle constellation images (light and dark) |
| `design-system/` | USMBOK style guide: tokens, components and brand assets |
| `docs/screenshots/` | Previews of the main screens |

## Running it locally

The page loads `book.json` with `fetch`, so serve the folder instead of opening the file directly:

```bash
cd prototype
python3 -m http.server 8000
# then open http://localhost:8000
```

## Main sections

- **Home:** "What brings you in today?" search and a five-step consultation (Listen, Analyze, Probe, Solution, Treat), plus readable concept pages.
- **Command Center:** statement library stats, needs attention, research inbox, and a core widget where clicking a domain shows its six areas as flat-top hexes.
- **Second Brain:** Rings, Orbit and Hex map layouts you can rotate, focus and save, with search and a needs attention pull-out.
- **Concept Explorer:** search for a concept and see it as a honeycomb of its related concepts.
- **Research, Skills, Glossary, Ontology, Sectors, Roadmap.**
- **Publishing and Admin** (admins only), including capabilities and tiers, plus "View as…" to impersonate a Registered, Level 1, 2 or 3 user.

## Sync

This repository is backed up from the working prototype on every published update. The version number goes up with each sync (v0.95.001, v0.95.002, and so on).

A development specification that Lovable can build from will be added under `docs/` once the mockup reaches v1.

---

© 2026 Service Management 101 LLC. All Rights Reserved. USMBOK® is a registered trademark.

## Demo data

`demo-data/` holds the synthetic data behind the prototype as JSON (domains, areas, 25,771 statements, 5,594 Lexicon terms, sectors, ontology, research, publishing queue and more). See demo-data/README.md.
