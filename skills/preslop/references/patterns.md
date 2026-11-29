# Layout & Component Patterns

Build screens with architectural variety and real-world proportions so every project feels bespoke rather than stamped from one template.

## 1. Hero Compositions (Pick One That Fits the Brief)

Avoid defaulting to "everything centered in one narrow column." Choose from:

1. **Asymmetric Split (Product-First)**
   - Left column (40–45%): Eyebrow or index marker (plain text, no glowing pill), headline, 1–2 line subhead, primary + optional secondary action. Vertically centered against the visual.
   - Right column (55–60%): A crisp, realistic product preview, interactive widget, or physical object rendered in code/image.
2. **Editorial Top + Rising Product Frame**
   - Top band: Left-aligned or cleanly balanced headline + actions sitting in generous calm space (`96–128px` below nav).
   - Lower band: A full-width (`max-w-6xl` or `1280px`) product interface rising from the bottom edge of the viewport, inviting scroll.
3. **Full-Bleed Scene / Atmospheric Editorial**
   - A composed, calm photograph or generated scene fills the hero edge-to-edge with deliberate negative space on one side for the headline and actions. Quiet chrome sits cleanly over it.
4. **Compact Typographic Hero (Tools, Docs, Publications)**
   - No fake visual filler. Let strong editorial typography, clear hierarchy, and immediate access to the tool/index/content carry the first screen.

**Hero Rules:**
- **Actions:** One primary button + at most one secondary link/button. Never stack chips, avatar rows, or trust badges directly under the CTA cluster.
- **Navigation:** Quiet header (`56–64px` tall). Logo on the left, 3–5 concise links, one primary action (plus a plain text "Log in" link if needed). Collapses to a single clean menu button on mobile.
- **First Screen Balance:** Compose the hero so the viewport feels intentional with no dead empty bands.

---

## 2. Web App & Dashboard Proportions

When building an app, SaaS workspace, or dashboard:

- **Full-Viewport Shell:** Never trap an app inside a narrow centered container. Use a `240–280px` sidebar + fluid main content area (capped around `1440–1600px` with `24–32px` edge padding).
- **Dense, Aligned Navigation:**
  - Sidebar padding: `16px`.
  - Nav rows: `32–36px` tall, `2–4px` gap between sibling items.
  - Section labels: `24px` margin-top, `8px` margin-bottom (closer to their own items than the previous section).
  - Icons: Fixed `16–18px` box, `8–10px` gap to label so every label aligns vertically.
- **Asymmetric Grid Rhythm:**
  - Vary card widths instead of 3 or 4 identical boxes everywhere.
  - Classic rhythm: `3–4 compact stat cards` across the top -> `1 wide primary chart (2/3 width, 280–360px tall)` beside `1 narrow ranked list or activity table (1/3 width)`.
- **Stat Cards:**
  - Label + large `tabular-nums` figure + comparison delta (`+8.4% vs prior 30d`).
  - No decorative sparklines, progress rings, or background icons stuffed into stat cards.

---

## 3. Data Visualization & Charts

- **Hierarchy:** One primary chart dominates the screen. Secondary data appears as a compact table or ranked list with thin proportional bars—never two competing full-size charts of equal weight.
- **One Accent Rule:** Use neutral ramp steps for baseline/comparison data and apply the single accent color only to the active series, current period, or focal threshold.
- **Clean Axes:** Muted hairline gridlines (`6–8%` opacity), muted monospace axis labels (`12px`), no uppercase day abbreviations, no rainbow bars, no glowing strokes.
- **Right Chart for the Data:**
  - Time trend -> clean line or area (subtle 8–12% fill, no neon glow).
  - Category comparison -> crisp horizontal or vertical bars (`4–6px` top radius, never full pills).
  - Share of total -> single stacked bar or ranked list.

---

## 4. Interactive States & Accessibility

- **Visible Focus:** Every interactive element has a clear keyboard focus ring (`2px` offset, using the accent or primary text color).
- **Distinct Table & List States:** Header, default row, hover row (subtle surface step), selected row (raised surface + subtle hairline/accent marker), and focus state must each read clearly.
- **Responsive Collapse:** On mobile (`< 768px`), stack splits in reading order, drop hero headline to `36–44px`, and simplify dense tables/previews (fewer columns/rows) rather than shrinking text below `11px`.
