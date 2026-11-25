<div align="center">

<img src="assets/banner.png" alt="DealBlueprint Deck" width="100%">

# DealBlueprint Deck

**A deep-blue, editability-first PPT design system for hotel-alliance client-success proposals — shipped as an AI agent skill.**

[简体中文](README.md) | [English](README_EN.md)

![License](https://img.shields.io/badge/License-MIT-blue) ![Format](https://img.shields.io/badge/Format-PPTX_16:9-185098) ![AI Skill](https://img.shields.io/badge/Type-AI_Agent_Skill-00A8F8) ![Language](https://img.shields.io/badge/Docs-中文_/_EN-80B8E8)

</div>

---

## What Is This

A **PPT visual design spec packaged as an AI agent skill** (WorkBuddy / Claude skill systems). It hard-codes every visual decision for hotel-alliance client-success proposals — palette, fonts, type tiers, page skeletons, components, icons, and acceptance gates — into one authoritative blueprint, so AI-generated decks **stop drifting off-palette, stop mixing fonts, and stop shipping uneditable image collages**.

**Who it's for**: proposal teams, presales consultants, and design/marketing ops who generate business decks with AI — especially client-success and sales teams in hotels, travel, and alliance partnerships.

**Why trust it**: the spec is measured, not guessed — palette and layout language were extracted from a real hotel-alliance proposal deck, then hardened through an automated optimization loop (8-dimension scoring, independent sub-agent testing, ratchet-style keep-or-revert iterations). Every gate maps to a checkable clause.

## Key Features

| Feature | What it does |
|---|---|
| 🎨 **Sole palette** | 8-color lookup table: deep navy primary + cyan/azure dual accents; no eyedropped colors; deprecated colors at zero occurrence |
| 🔤 **One font family** | Chinese defaults to PingFang SC, auto-switches to Source Han Sans for cross-platform distribution; MiSans permanently banned |
| 🔢 **Integer type tiers** | Titles 34–40pt / body 16–18pt / KPI mega number 60pt with the suite's only soft shadow — no wild 26.65pt sizes |
| 🧱 **Four skeletons** | Conclusion+evidence / non-uniform data zones / system diagrams / image-led case pages, matched to content nature; adjacent pages must alternate |
| 🚫 **Junk prohibition list** | Full-page image underlays, stacked layers, fractional font sizes, master residue, off-grid edges — verified item by item before delivery |
| ✅ **Editability gates** | Every editable object independently selectable; images never act as full-page pseudo-backgrounds |
| 🔁 **Feedback loop** | On user corrections or praise, the skill reviews which clause to improve and updates only after consent |

## Quick Start

### Install (WorkBuddy / Claude skill systems)

```bash
# 1. Clone the repository
git clone https://github.com/marqosjiang-gif/deal-blueprint-deck.git

# 2. Copy to your user-level skills directory (WorkBuddy)
cp -r deal-blueprint-deck ~/.workbuddy/skills/deal-blueprint-deck

# Or the Claude Code user-level directory
cp -r deal-blueprint-deck ~/.claude/skills/deal-blueprint-deck
```

Zero dependencies — the skill is pure documentation (SKILL.md + references/design.md): no scripts, no network calls.

### Trigger It

Say any of the following to your AI agent:

- "Create a KPI data page in **DealBlueprint style**: 1,200 hotels signed, 86 cities, …"
- "Draw a **hotel-alliance system diagram** with the alliance platform at the center"
- "Audit and rebuild this old slide" (violations identified item by item, then an editable rebuild plan)

See [`test-prompts.json`](test-prompts.json) for the full bilingual test suite (3 prompts × zh/en, with expected outcomes).

## Palette

| Hex | Name | Usage |
|---|---|---|
| `#19327E` | Deep Navy | Title text, primary visual color |
| `#185098` | Alliance Blue | Secondary headings, color blocks |
| `#183078` | Banner Navy | Dark banners, dark blocks |
| `#00D8E0` | Cyan Accent | Connector highlights, key emphasis (accent 1) |
| `#00A8F8` | Azure Accent | Second emphasis (accent 2) |
| `#80B8E8` | Sky Blue | Borders, secondary lines, muted graphics |
| `#FAFBFD` | Ice White | Page background |
| `#FFFFFF` | Pure White | Card fills, reverse (white) text |

> Gradients are allowed only as cover/section-page backgrounds (`#D2EBFD→#ACDEFC→#FAFBFD`, native rectangle fill); content pages are solid color only.

## Project Layout

```
deal-blueprint-deck/
├── SKILL.md              # Skill entry: content boundaries, workflow, checkpoint, acceptance gates
├── references/
│   └── design.md         # The sole visual spec: palette/fonts/scale/components/icons/anchors
├── agents/
│   └── openai.yaml       # Agent interface display config
├── test-prompts.json     # 3 bilingual test prompts (KPI page / system diagram / audit rebuild)
├── assets/
│   ├── banner.png        # Project banner
│   └── design-philosophy.md  # Banner design philosophy (Blueprint Ink)
└── LICENSE               # MIT
```

## Design Philosophy

One sentence: **a blueprint is a promise made visible**.

- One conclusion per page, stated in the title — lock what you're signing before deciding how to draw it
- Decoration always follows content — evidence first, highlights only for what deserves circling
- The discipline is verifiable — not aesthetic self-restraint but itemized gates: sizes checked against tiers, colors against the table, boundaries against the grid

## Roadmap

- [ ] Expanded English trigger words (description already bilingual)
- [ ] More page skeletons (comparison page / roadmap page)
- [ ] Dark-mode variant evaluation

## License

[MIT](LICENSE) © 2026 marqosjiang-gif
