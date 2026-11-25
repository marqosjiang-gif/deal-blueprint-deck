---
name: deal-blueprint-deck
description: Apply the single approved DealBlueprint visual system (deep-blue & ice-white, editability-first) to create, redesign, or audit editable PPT/PPTX files and slide previews for hotel-alliance, partner, platform, membership, and client-success proposals. Use when the user requests 签约蓝图风格、酒店联盟PPT风格、客户成功方案、联盟路演、酒店集团合作方案, or asks for unified blue-white visuals, alliance system diagrams, KPI data pages, and hotel case pages. Do not select, blend, or borrow from other templates or brand style libraries.
---

# DealBlueprint Deck｜签约蓝图 · Hotel-Alliance Client-Success Proposal Design System

## Sole Design Source

Before any design work, read [references/design.md](references/design.md) in full. Treat it as the only visual specification; do not recommend or select other templates.

Do not read, call, or borrow from other PPT style directories, brand mappings, web templates, theme libraries, or case templates. Presentation tools may be used to generate files, but tools must not introduce new colors, fonts, components, or decoration languages. External resources listed under design.md "Tools & Reference Anchors" are design-time utilities only; never import their component code, themes, or decoration languages.

## Content Boundaries

1. Confirm audience, purpose, aspect ratio, and output format first, plus whether the source file's content, page count, and structure must be preserved.
2. When the user provides a source deck, never rewrite facts, figures, conclusions, logos, brand names, or page order without authorization.
3. When data definitions are unclear, keep the original text or mark as "to be confirmed"; never fabricate data.
4. When logos, photos, or proprietary icons are missing, use explicit placeholders; never fabricate brand assets.

## Design Workflow

1. **Lock the conclusion**: one core conclusion per page; the title states the conclusion directly.
2. **Pick the skeleton**: choose only from the spec-approved four — "conclusion + evidence", non-uniform data zones, system relationship diagrams, image-led case pages — matched to content nature: data/KPI → non-uniform data zone; architecture & business relations → system relationship diagram; client cases → image-led case page; opinion & argument → conclusion + evidence (fits advantage arguments, trend judgments, proposals with reasons, A-vs-B tradeoffs — any "one claim + supporting reasons" content). Cover, section, and closing pages inherit the same grid, colors, and fonts.
3. **Build hierarchy**: lay out titles, key figures, evidence, and action items first; add graphics only as needed. Decoration never precedes content.
4. **Stay editable**: text, numbers, labels, tables, charts, cards, connectors, and simple icons are native objects first; photos, logos, and complex illustrations stay as independent images. Never use full-page screenshots as underlays.
5. **Unify the suite**: lock colors, fonts, corner radii, borders, shadows, lines, and title baseline. Adjacent pages change information structure but never the visual system.

## Key Decision Checkpoint

Before starting, list the following locked decisions to the user in one short paragraph; proceed unless they object; do not ask item by item:

- Skeleton type and core conclusion per page;
- Single Chinese font family: default PingFang SC; switch to Source Han Sans CN only when the user names a font, requires cross-platform distribution or font embedding, or production happens off-macOS;
- Number of accent colors in play: default one; enable the second only for a second semantic layer.

When data definitions are unclear, logo/photo assets are missing, or the user requires source structure preserved, confirm before acting; never fabricate to make progress.

## Page Rules

- Data pages: key figures are the largest; sibling metrics share units, decimals, and baselines; split charts or add an explicit second axis for multi-scale data.
- KPI number pages: key figures at the 60pt tier with the black 40% soft shadow (blur 3pt, distance 1.5pt, 45° — the only text shadow allowed in the suite); captions ≤26pt.
- System pages: single center node, concentric hierarchy, clean connectors; no crossing lines, pseudo-3D, or meaningless decoration.
- Case pages: large image crops set the scene; title and results come first; logos stay intact, never split or distorted.
- Text pages: at most two body levels; when content is dense, delete repetition or split pages instead of shrinking below spec sizes.

## Acceptance Gates

Render and check every page before delivery:

- 16:9, 12-column grid, margins, title baseline, and alignment per spec; element boundaries sit on grid column lines;
- No text overflow, orphan line breaks, occlusion, low contrast, or missing units;
- Accent color count, corner radii, borders, lines, and shadows have not drifted;
- One font family throughout; MiSans and deprecated colors (#073FB7/#0B5BFF/#F6A800/#F6F9FF) at zero occurrences; all font sizes integer tiers;
- Icon, avatar, and illustration styles unified; sticker, pixel, and color-emoji styles at zero occurrences;
- No residual themes/masters or stacked redundant images;
- Every editable object is independently selectable; no image acts as a full-page pseudo-background;
- No other template's palette, cards, navigation, buttons, motion, or decoration grammar appears.

If any gate fails, fix before delivery. In the final summary, state preserved content boundaries, completed render checks, and any assets or data awaiting user confirmation.

## Feedback Loop

When the user corrects this skill's output (errors, rework, dissatisfaction) or gives positive feedback, proactively review which spec clause the feedback maps to and how to improve it, then confirm with the user before updating SKILL.md or references/design.md. Only change after consent: small single-point edits, git commit records, and the trigger case noted.
