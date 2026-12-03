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

### Information Structure → Skeleton Decision Table (added 2026-12-03; distilled from infographic methodology; trigger case: funnel-page skeleton hesitation in regression case 6)

Identify the information structure first, then pick the skeleton by consulting the table below — do not eliminate options by feel:

| Information structure | Skeleton / variant | Typical content |
|---|---|---|
| Argument (one claim + supporting reasons) | Conclusion + evidence | Advantage arguments, trend judgments, proposals |
| Metrics / KPI / descending hierarchy | Non-uniform data zone · funnel variant | KPI groups, conversion funnels, descending tiers; bar widths may follow real proportions (**exempt from column-line constraint**, with the data basis noted) |
| Channel composition / share | Non-uniform data zone · proportion bar | Channel mix, cost breakdown |
| Time / process / steps | Linear progression (variant) | Timelines, SOPs, rollout steps; node cards + arrow chain |
| A vs B / before–after | Binary comparison (variant) | Option comparison, competitor comparison, before/after; two symmetric columns |
| Multi-dimensional comparison | Binary comparison · matrix extension | Multi-factor comparison matrices (table or card matrix) |
| System topology / hub-and-spoke | System relationship diagram | Platform architecture, business relationships |
| Benchmark client | Image-led case page | Client implementation cases |

High-density, multi-topic content → split into separate pages; never force onto one page.

- **Three-way separation (content before layout)**: before laying out, break content into four lists — "title conclusion / data points / label phrases / visual elements" — then compose. Prevents text pile-up from thinking while designing.
- **Verbatim data fidelity**: data points must be preserved word for word (no paraphrase, no unit conversion, no invented rounding); derived ratios (e.g. conversion rate) may be calculated but the basis must be noted on the page. Variants only change information organization; grid / palette / fonts / radii / shadows stay unchanged.

### System-Diagram Relations & Brand Endpoints (added 2026-11-28; trigger case: platform ↔ PMS direct-connection page, ruled by user mockup)
- **Branded endpoint nodes**: when a platform or system acts as an endpoint, express it with real platform assets — the platform app icon (when the original asset is unavailable, an official-form replica is allowed: brand-color rounded square + white bubble/graphic + brand wordmark), the brand wordmark, or the product logo; covered by the real-brand icon exemption, not bound by the palette.
- **Direct-connection relation**: express direct links with a thick bidirectional arrow (height 20–24px, accent `#00D8E0`, no border, no shadow) plus a bold label above it (body tier, `#19327E`); both endpoints and the arrow are vertically center-aligned.
- **Central caption pill**: place the caption inside a fully-rounded pill — fill `#80B8E8` at 45% opacity (opacity is a rendering attribute, not a new color), no border, no shadow; text at secondary/body tier in `#19327E`; pill width ≥ 1.2× the text width; the pill overlays the diagram structure as a separate shape object placed late in z-order.
- The center zone never repeats names already expressed by the endpoints.
- **Real-logo asset priority (added 2026-11-29)**: when the user supplies a logo/image link or asset, download and use the real asset (resolve shortened links in a real browser to obtain the direct image URL); never fall back to a text-capsule replica. For a dark-background 3D logo, convert the background to transparency (alpha = luminance) first, then place it on a white rounded card with a 1px `#80B8E8` border so a light logo does not wash out on the ice-white page. A replica is a fallback only when assets are unavailable — never the default.

### Argument & Data-Page Visualization (added 2026-11-30 ~ 12-03)

- **Core-argument visualization is mandatory**: when the core argument is of the "status quo vs proposal / unique capability" type, draw a comparison system diagram — a status-quo block (capabilities reachable via alternative paths stated neutrally, e.g. "orders can enter the system"), defects as grayed-out labels, and a proposal block highlighting the unique-capability branches (each with an iconfont icon + one-line caption). The core argument must never be downgraded to a plain text line in a card. Capabilities that alternative paths can also deliver must not be presented as differentiators; screen them out before delivery. Genuine benefits of the status quo must be preserved and shown positively — depicting the status quo as all-negative distorts the facts and weakens credibility.
- **Argument-page details**: budget the main title for a single line at 34pt × 0.472 in per Chinese character; side-by-side arguments (e.g. "two things only", "three reasons") must not be plain text — give each item a visual (flow / staircase / icon ring); case cards must include a brand logo (official source first, favicon service as fallback) plus a real photo or KPI chart, otherwise use a placeholder note; data cards (platform / competitor) must include a brand icon (favicon service, 48px+; 32px is rejected).
- **No first-party brand data → dual-source industry evidence**: when a target brand's product has no public first-party data, never fabricate figures. Use two independent industry sources from the same ecosystem and label the card prominently "industry evidence (not this client's data)"; cite both sources on the card.
- **Data-argument page composition — dark visual left + structured zone right**: default skeleton = left 1/3 dark visual block (`#183078` full height: two-line white title + 60pt white mega number with the standard soft shadow + trend-arrow color block + de-emphasized comparator), right 2/3 structured zone (white on ice background: channel proportion bars + evidence cards + basis pill + source line). Express channel shares as true-width proportion bars (width = real share) rather than side-by-side big numbers. Five elements align with the infographic look: KPI soft shadow, two-column comparison axis, arrow color blocks (not character arrows), 28px icons, accent bar / dark-block anchors.
- **Result-chain band (complex-evidence version of a result bar)**: when a result logic has four steps — condition → mechanism → path → benefit — upgrade the single dark explanation bar to four chained white cards (gray arrows between, height ≈ 1.2 in): ① condition card "visible only to signed-in members" (shield icon); ② mechanism card "not publicly listed" (✕ badge + a row of blocked OTA brand logos — real assets, exempt from the palette); ③ path card "repeat purchase bypasses OTA"; ④ benefit card (`#183078` dark, title with a native white mini bar-chart icon, embedding a two-line mini flow: `guest → [cyan chip · direct booking] → hotel · full rate` vs `guest → [blue chip · OTA platform] → hotel · rate after commission`; direct-booking chip = accent 1 `#00D8E0`, OTA chip = accent 2 `#00A8F8`, hotel = white-outline chip, arrows white — white on dark is a reverse-text exemption, not a new color).
- **PMS endpoint branding combo**: on architecture pages, express the PMS endpoint as a "vendor wordmark + cloud-system illustration" stacked combo instead of a plain text node (assets from the project's PMS-logo directory; use the illustration on architecture pages and the wordmark at small sizes; no stretching or recoloring); anchor the direct-connection arrow and the "Hotel PMS" label at the lower edge of the illustration.
- **28pt long-title exemption**: budget single-line titles by measured width (34pt Chinese ≈ 0.5 in per character, wider with English prefixes such as "Direct booking"); when over budget, drop to 28pt on one line (30pt still overflowed in testing, 28pt passed) — never force 34pt into two lines. Use only after a single-line budget check.
- **Status-quo wording**: describe the status-quo channel uniformly as "guests chat privately with hotel staff / sales"; do not name a specific IM brand — platform-specific wording is decided by the user, not assumed.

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
- **Platform logo version lock (added 2026-11-30; trigger case: reviewer ruling on a logo variant)**: when the user rules that a platform logo must use one specific official variant (e.g. the arc version), lock that variant suite-wide and retire older 3D-rendered versions. If a supplied asset is mislabeled (e.g. a WEBP file named `.png`), convert it to true PNG before use — some PPT libraries reject the mismatch.
- **Generic icons (Mochi Sticker, sticker-style backup — demoted 2026-11-29)**: fetch SVG from `https://mochi-icons.com/icon-svg/sticker/<name>.svg`, recolor to palette values with sed (dark `#1E1B24` → `#19327E`; orange family `#F46B55/#EE8A55/#F2A87B` → `#00A8F8`; light blue `#83B7D8` → `#80B8E8`; gray / off-white `#E5E5E5/#F5F0DF` → `#FAFBFD`), then convert to a 512px PNG. Entertainment themes (food, party, pixel art) are never taken. **Expanded verified gaps (2026-11-29, darwin test cases 4/5)**: scan/qr, repeat/loop/copy/duplicate/clone/refresh/sync, user-plus, chart-up, bell, users/people/pool/member, and swap/exchange/transfer/convert/order all return 404 — when a glyph is missing, go through the iconfont.cn workflow above instead of falling back to native-shape hand-drawing directly.
- **Icons (fallback path)**: draw with native shapes — linear style, 1.5px strokes, palette colors only; one style across the suite. Color emoji, multicolor filled icons, and 3D icons are banned.
- **Avatars**: unified rounded squares (8–12px) or circles; identical size and crop across the suite; missing portraits get explicit placeholders — never fabricate photos.
- **Illustrations**: hairline thin-line style as the baseline (stroke weight matches the line spec above; themes limited to devices, connectivity, data, and empty states); always independent image objects. Decorative 3D, sticker style, and pixel style are banned.

## Tools & Reference Anchors

Design-time utilities and inspiration archives only; they never alter the sole palette, fonts, or style clauses:

- Radix Colors (radix-ui.com/colors/custom): generate a 12-step scale from `#19327E` to verify text/background contrast; results never enter the palette.
- Anyway.Fonts (anyway.fm/fonts): run the real copy (including rare characters) through a Chinese font specimen check before delivery.
- SearchSystem / Designeer: taste and typography inspiration archives for future rebrands; never copy their palettes or component languages.
- **Presentation-SDK gotchas (added 2026-12-02, hands-on)**: the shape-add call does not accept a rotation parameter (passed values are silently ignored) — create the arrow block, then set rotation in a separate property call (rightArrow: 270 = up, 90 = down); the shadow object accepts only `{enabled, alpha}` (enabled:true with defaults already equals the spec soft shadow — do not invent blur/offset fields); the batch shape-add call does not support an image field — add images one by one.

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
