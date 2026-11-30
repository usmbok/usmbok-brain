# Service Doctor skill

The USMBOK doctor method (listen, analyze, probe, solution, treat), packaged so any AI assistant can use it. It is the same method LEO uses in the USMBOK Brain.

## What's in the package

| File | What it is |
|---|---|
| `SKILL.md` | The skill, in the open Agent Skills format: a name and description up top, then the method. |
| `PORTABLE-PROMPT.md` | The same method as plain instructions to paste into any assistant. |
| `references/usmbok-areas.md` | The 9 domains and 54 knowledge areas, for the Analyze phase. |
| `references/presenting-situations.md` | Common client situations with their cues, probing questions and starter plans. |
| `examples/sample-consultation.md` | A short worked example. |

## Install it

- **Claude (claude.ai, Claude Desktop, Claude Code):** go to Settings > Capabilities > Skills and upload the zip, or save it from the review card in this thread. Claude then uses it whenever someone describes a service problem.
- **Claude API / Agent SDK:** upload the folder as a skill, or put it in `.claude/skills/service-doctor/` for Claude Code.
- **Lovable (LEO):** add `PORTABLE-PROMPT.md` to LEO's system prompt in the Lovable AI cloud function. Then connect the reference material to the statements database, so Solution cites real statement IDs.
- **ChatGPT custom GPT, Gemini Gem, Copilot agent:** paste the text from `PORTABLE-PROMPT.md` into the instructions, and upload the two reference files as knowledge.
- **Any API (OpenAI, Gemini, open models):** use `PORTABLE-PROMPT.md` as the system prompt.

## Before you sell or share it

- Check the area names and situations against the 2027 Guide. They come from the prototype's demo data.
- Decide on licensing. The text is yours to license. A subscriber version could include real statements in `references/`, gated by tier.
- Statement citations only work when the assistant can reach real USMBOK content. Without it, the skill describes good practice and says that a citation is needed.

© 2026 Service Management 101 LLC. All Rights Reserved. USMBOK® is a registered mark.
