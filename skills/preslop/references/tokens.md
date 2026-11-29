# Design Tokens

Starting values for building from scratch. Adapt these to the Creative Brief's **World** and **Character**—never treat them as a rigid house style.

## 1. Spacing Scale (4px Grid)

Every margin, padding, gap, and fixed control height sits on a 4px grid:

`4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128`

*(A 2px nudge is acceptable only for optical centering inside compact controls.)*

| Context | Value (px) |
| --- | --- |
| Inside a compact control (icon-to-label, badge) | 4 to 10 |
| Between sibling rows in a list or nav | 2 to 8 |
| Between a label and its group, or between cards | 12 to 24 |
| Card internal padding | 20 to 24 |
| Sidebar / compact panel padding | 16 |
| Page edge padding | 24 to 32 |
| Between dashboard sections | 32 to 48 |
| Between landing page sections | 80 to 128 |
| Top nav to hero headline (stacked hero, desktop) | 96 to 128 |
| Top nav to hero headline (mobile) | 48 to 64 |

**Row heights:** `32px` (compact/dense nav), `36px` (default desktop control), `40–44px` (touch targets).

---

## 2. Tinted Neutral Ramps

Never use pure `#000000`, pure `#ffffff` on dark, or uncalibrated Tailwind `gray`/`slate` defaults. Pick a ramp whose subtle tint matches the product's **World**, or tint your own at very low saturation (< 6% chroma) so surfaces never read as colored paint.

- **Apps & Dashboards:** Stick to **Graphite** or **Slate** so long sessions stay comfortable and content carries the color.
- **Landing Pages & Editorial:** Match the **World**—**Warm Stone** for food, craft, print, hospitality; **Deep Ink** for developer tools, audio, night-shift instruments; **Forest** for climate, outdoors, wellness.

### Dark Mode Ramps

| Role | Graphite | Warm Stone | Deep Ink | Forest |
| --- | --- | --- | --- | --- |
| Deepest surface (sidebar/well) | `#0e0e10` | `#12110f` | `#07090f` | `#0b0f0d` |
| Page background | `#131316` | `#161513` | `#0b0e16` | `#0f1411` |
| Card / elevated surface | `#19191d` | `#1c1a18` | `#111520` | `#151b17` |
| Raised / active row / input | `#232328` | `#262420` | `#191f2d` | `#1d2520` |
| Hairline border | Primary text @ 8% | Primary text @ 8% | Primary text @ 8% | Primary text @ 8% |
| Primary text | `#ededef` | `#efe9de` | `#edf0f7` | `#e9efe9` |
| Secondary text | `#a1a1a8` | `#a9a297` | `#9fa7ba` | `#9ca89f` |
| Muted text & icons | `#7d7d85` | `#847e74` | `#747d94` | `#768279` |

### Light Mode Ramps

| Role | Graphite | Warm Stone | Deep Ink | Forest |
| --- | --- | --- | --- | --- |
| Page background | `#fafafa` | `#f7f4ee` | `#f4f6fa` | `#f4f7f5` |
| Card / elevated surface | `#ffffff` | `#fdfbf7` | `#ffffff` | `#fbfdfb` |
| Raised / active row / input | `#f1f1f3` | `#eee8dd` | `#eaeef5` | `#e9efe9` |
| Hairline border | Primary text @ 8% | Primary text @ 8% | Primary text @ 8% | Primary text @ 8% |
| Primary text | `#161618` | `#1f1b16` | `#101624` | `#131c16` |
| Secondary text | `#525258` | `#5d5449` | `#4a5468` | `#49584d` |
| Muted text & icons | `#71717a` | `#7a7165` | `#697389` | `#68776c` |

**Semantic colors** (muted to harmonize with neutral ramps):
- Positive: `#4cc38a` (dark) / `#15803d` (light)
- Warning: `#e5a93b` (dark) / `#b45309` (light)
- Negative: `#e5484d` (dark) / `#dc2626` (light)

---

## 3. Accent & Contrast

- **One accent in the chrome.** Used sparingly for primary CTAs, active selections, or a single key metric.
- **Avoid violet/purple-to-blue gradients** unless the user explicitly provides an existing purple brand.
- **Contrast:** Text on an accent fill must meet **4.5:1** contrast (use dark text on bright accents like amber/lime/sky, or darken the accent for white text).
- **Quiet primary button option:** On dark themes, an off-white primary button (`#ededef` with `#131316` text) often looks sharper than a colored button, letting the accent live in a chart or status indicator.

---

## 4. Typography Pairings & Scale

Choose a pairing that fits the **Character**. Load fonts cleanly (e.g., Google Fonts or `@fontsource`). Never use `Inter` as an unthinking default when another face fits the product's voice better.

| Character | Interface Sans | Optional Display / Mono Partner |
| --- | --- | --- |
| Precise, technical, calm | `Geist`, `IBM Plex Sans`, `Plus Jakarta Sans` | `Geist Mono`, `IBM Plex Mono`, `JetBrains Mono` |
| Warm, human, approachable | `Instrument Sans`, `DM Sans`, `Figtree` | `Instrument Serif` or `Newsreader` (hero H1 only) |
| Editorial, literary, crafted | `Inter`, `Instrument Sans`, `Source Sans 3` | `Newsreader`, `Fraunces`, `Instrument Serif` |
| Bold, architectural, geometric | `Space Grotesk`, `Bricolage Grotesque`, `Syne` | `JetBrains Mono` for metadata/index numbers |

### Scale

| Role | Size (px) | Line Height | Weight | Tracking |
| --- | --- | --- | --- | --- |
| Micro meta, keycaps, counts | 12 | 16 | 400 (mono OK) | `0` to `+0.01em` |
| Secondary text, captions | 13–14 | 20 | 400 | `0` |
| Body, nav items, inputs | 14–15 | 20–24 | 400–500 | `0` |
| Logo wordmark | 16–18 | 1.0 | 500–600 | `-0.01em` |
| Hero subheadline | 18–20 | 28–30 | 400 | `0` (max-width `36rem`) |
| Stat card figures | 28–32 | 1.05 | 500 | `-0.02em`, `tabular-nums` |
| Section / page title | 28–36 | 1.15 | 400–500 | `-0.02em` |
| Hero headline (desktop) | 52–72 | 1.02–1.08 | 400–500 | `-0.025em` to `-0.03em` |
| Hero headline (mobile) | 36–44 | 1.06 | 400–500 | `-0.02em` |

**Rules:**
- Weights `400` and `500` do 95% of the work; `600` is for rare emphasis. Never `700–900` on display headlines.
- Never apply negative letter-spacing to text under `16px`.
- Never use `uppercase` + wide tracking on navigation or card labels—use **sentence case**.

---

## 5. Radius, Depth & Motion

### Nested Border Radius
`inner_radius = outer_radius - padding` (minimum `4px`).
- Keycap, tag, small badge: `4–6px`
- Button, input, nav row: `8–10px`
- Card: `12–16px`
- App window, modal, large panel: `14–20px`

### Depth
- **Dark mode:** Surface step + `1px` hairline border. Optional subtle top inner highlight on dark buttons or active rows: `inset 0 1px 0 rgba(255,255,255,0.10)`. Never colored glows.
- **Light mode:** `0 1px 2px rgba(0,0,0,0.04)` for cards; `0 8px 24px rgba(0,0,0,0.06)` for popovers/modals.

### Motion
- **One easing curve:** `cubic-bezier(0.22, 1, 0.36, 1)`
- **Durations:** `120–180ms` (hover/press/toggle), `160–220ms` (menus/tooltips), `300–450ms` (page/hero entrance, max 6 staggered items at `40–60ms`).
- **Properties:** Animate only `transform`, `opacity`, `background-color`, `border-color`, `color`. Never `transition-all` or animating `width`/`height`/`top`/`left`.
