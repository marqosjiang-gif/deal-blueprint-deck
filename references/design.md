# DealBlueprint Design Spec｜签约蓝图 PPT 设计规范

## Positioning

An enterprise deep-blue & ice-white visual system for hotel alliances and their client-success proposals. Professional, restrained, credible; system diagrams emphasize structure and connections, page skeletons emphasize non-uniform information hierarchy, and case pages let hotel photography breathe with editorial whitespace. This suite uses exactly one design language.

## Visual Specification

- Canvas 16:9, 12-column grid, 5.6% side margins, spacing in 8px increments; every element boundary sits on a grid column line.
- **Palette (the only color source; picking colors by eye is forbidden)**:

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

  At most two accents (#00D8E0/#00A8F8) per page; #80B8E8 is neutral structure color and does not count. Deprecated colors `#073FB7`, `#0B5BFF`, `#F6A800`, `#F6F9FF` are banned; any occurrence fails the gate.
- **Gradient**: cover/section-page backgrounds only — `#D2EBFD→#ACDEFC→#FAFBFD` vertical three-stop linear gradient, always a native rectangle fill; content pages are solid color only.
- **Fonts (one family throughout)**: Chinese defaults to PingFang SC (苹方-简); switch to Source Han Sans CN (思源黑体) only when the user names a font, requires cross-platform distribution or font embedding, or production happens off-macOS; once chosen, lock the whole suite. MiSans is banned. Latin text and numerals use Aptos, falling back to Inter.
- **Type scale (integer tiers only)**: titles 34–40pt, secondary 22–26pt, body 16–18pt, captions ≥12pt, KPI mega number 60pt; at most two body levels.
- **KPI number pages**: key figures at the 60pt tier with the only permitted text shadow — black 40% opacity, blur 3pt, distance 1.5pt, 45°; every other text runs shadow-free. Captions stay in the secondary tier (≤26pt).
- **Graphics**: corner radius 8–12px, borders 1px `#80B8E8`, lines 1–1.5px; shadows only on cards (low opacity, short distance, soft edge) and KPI numbers (see above), one shared parameter set.

## Layout & Diagrams

One conclusion per page. Prefer the four skeletons: "conclusion + evidence", non-uniform data zones, system relationship diagrams, image-led case pages; adjacent pages change structure. System diagrams use concentric hierarchy, explicit connectors, and a single center node. Case photos crop large; text keeps editorial whitespace.

### System-Diagram Relations & Brand Endpoints (added 2026-11-28; trigger case: Zalo ↔ Qingyun PMS direct-connection page, ruled by user mockup)
- **Branded endpoint nodes**: when a platform or system acts as an endpoint, express it with real platform assets — the platform app icon (when the original asset is unavailable, an official-form replica is allowed: brand-color rounded square + white bubble/graphic + brand wordmark), the brand wordmark, or the product logo; covered by the real-brand icon exemption, not bound by the palette.
- **Direct-connection relation**: express direct links with a thick bidirectional arrow (height 20–24px, accent `#00D8E0`, no border, no shadow) plus a bold label above it (body tier, `#19327E`); both endpoints and the arrow are vertically center-aligned.
- **Central caption pill**: place the caption inside a fully-rounded pill — fill `#80B8E8` at 45% opacity (opacity is a rendering attribute, not a new color), no border, no shadow; text at secondary/body tier in `#19327E`; pill width ≥ 1.2× the text width; the pill overlays the diagram structure as a separate shape object placed late in z-order.
- The center zone never repeats names already expressed by the endpoints.

## Functional Components

All components draw only from the palette and type scale above; no new colors:

- Page number: bottom right, caption tier (≥12pt), `#80B8E8`, on grid column lines.
- Header / logo slot: top left, height never passes below the title tier baseline; logos stay intact — never split or distorted.
- Tables: header filled `#19327E` with reverse white text, row lines 1px `#80B8E8`, no zebra stripes, cell padding in 8px increments.
- Charts: primary series `#185098`, second series `#00A8F8`, gridlines `#80B8E8`, data labels in body tier (16–18pt), axis text in caption tier.

## Icons, Avatars & Illustrations

- **Real-brand icon exemption (added 2026-11-27)**: real-world business logos, platform sub-brand / business-model marks (e.g. Booking Genius), product icons, app icons, OTA platform logos, company logos, and physical-concept icons — including membership-tier badges and solid-color tier cards (silver / gold / platinum / diamond material colors) — are exempt from the "palette colors only, no multicolor filled" restriction; render them as real brand icons or material colors. When official logo assets are unavailable, recreating with the official brand color + brand text is allowed (the form must match the official mark). The color-exclusion items in the acceptance gates are correspondingly exempt. All other decorative icons keep the linear monochrome rule below.
- **Icon priority order (revised 2026-11-29 v2; trigger case: cover-page iconfont integration + darwin full-test)**: real platform logos / screenshots > **iconfont.cn generic monochrome icon library (default generic icon source)** > Mochi Sticker (sticker-style backup) > native-shape hand-drawing. The first two keep their true form and are exempt from the "palette colors only, no multicolor filled" restriction via the exemption above; generic icons are recolored / normalized to palette values before use, sourced from one library with one style across the suite.
- **iconfont.cn generic-icon workflow (added 2026-11-29, default generic icon source)**: requires a logged-in real Chrome session (via browser automation). ① Candidate extraction: open `https://www.iconfont.cn/search/index?searchType=icon&q=<Chinese keyword>` and extract the `outerHTML` of `document.querySelectorAll('svg.icon')` (fill=currentColor; take the first 6 per keyword). ② Normalize: replace currentColor and all hardcoded fill/stroke values with the target palette color; **discard any SVG that carries an opaque background rect** (it rasterizes into a solid square — verified failure cases). ③ Rasterize: lay candidates on a 4-column × 240px grid page and screenshot in the browser (note: the screenshot is viewport-only, so everything must fit one screen), then convert white to transparent with PIL (alpha = 255 − luminance) → 256px PNG. ④ For batch selection, build a contact-sheet HTML and pick manually. **Reuse an established `iconfont-lib/` asset directory** (per icon: SVG source + transparent PNG) before extracting new glyphs; extend the library via this workflow instead of re-extracting per page.
- **Generic icons (Mochi Sticker, sticker-style backup — demoted 2026-11-29)**: fetch SVG from `https://mochi-icons.com/icon-svg/sticker/<name>.svg`, recolor to palette values with sed (dark `#1E1B24` → `#19327E`; orange family `#F46B55/#EE8A55/#F2A87B` → `#00A8F8`; light blue `#83B7D8` → `#80B8E8`; gray / off-white `#E5E5E5/#F5F0DF` → `#FAFBFD`), then convert to a 512px PNG. Entertainment themes (food, party, pixel art) are never taken. **Expanded verified gaps (2026-11-29, darwin test cases 4/5)**: scan/qr, repeat/loop/copy/duplicate/clone/refresh/sync, user-plus, chart-up, bell, users/people/pool/member, and swap/exchange/transfer/convert/order all return 404 — when a glyph is missing, go through the iconfont.cn workflow above instead of falling back to native-shape hand-drawing directly.
- **Icons (fallback path)**: draw with native shapes — linear style, 1.5px strokes, palette colors only; one style across the suite. Color emoji, multicolor filled icons, and 3D icons are banned.
- **Avatars**: unified rounded squares (8–12px) or circles; identical size and crop across the suite; missing portraits get explicit placeholders — never fabricate photos.
- **Illustrations**: hairline thin-line style as the baseline (stroke weight matches the line spec above; themes limited to devices, connectivity, data, and empty states); always independent image objects. Decorative 3D, sticker style, and pixel style are banned.

## Tools & Reference Anchors

Design-time utilities and inspiration archives only; they never alter the sole palette, fonts, or style clauses:

- Radix Colors (radix-ui.com/colors/custom): generate a 12-step scale from `#19327E` to verify text/background contrast; results never enter the palette.
- Anyway.Fonts (anyway.fm/fonts): run the real copy (including rare characters) through a Chinese font specimen check before delivery.
- SearchSystem / Designeer: taste and typography inspiration archives for future rebrands; never copy their palettes or component languages.

## Boundaries

Unify colors, fonts, corner radii, shadows, lines, and title baseline; key figures outrank explanatory text. Web-style buttons, colored card walls, content-page gradients, low-contrast light text, decorative 3D, and repeated layouts are banned.

**Junk Prohibition List (verify item by item before delivery)**:
1. No full-page image underlays or poster-style whole-page collages; photos and logos are always independent image objects.
2. No multiple images stacked at the same position; clear redundant overlaps before delivery.
3. No mixing two Chinese fonts on one line or page; MiSans at zero occurrences.
4. No fractional font sizes; sizes come only from spec tiers.
5. Purge unused themes, masters, layouts, and hidden objects from the file before delivery.
6. No element boundary off the grid column lines.

Never reference or blend in other templates, brand style libraries, or web component languages.
