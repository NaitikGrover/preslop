# Anti-Slop Guardrails (Build-Time Rules)

AI-generated websites fail in predictable ways because models fall back to high-frequency visual clichés. Reject these patterns **before writing code** and use the studio-grade alternative instead.

## 1. Color & Surface Clichés
- **NEVER** use purple-to-blue, violet-to-pink, or cyan-to-indigo gradients on backgrounds, buttons, cards, or active nav items.
  - **Instead:** Use a single tinted neutral ramp for surfaces and reserve one deliberate accent color for primary actions and key data.
- **NEVER** use gradient text (`bg-clip-text text-transparent`) on headlines, logos, or stat numbers.
  - **Instead:** Use solid primary text color; create hierarchy through size, spacing, and contrast.
- **NEVER** add colored glows (`shadow-[0_0_24px_rgba(...)]`), neon borders, radial color washes, or blurred floating gradient blobs behind sections.
  - **Instead:** Create depth with surface value steps, `1px` hairline borders (primary text at 8% opacity), and subtle neutral shadows on light themes.
- **NEVER** use heavy frosted glassmorphism cards with bright white inner borders over busy backgrounds.
  - **Instead:** Use solid elevated surfaces from your neutral ramp.

## 2. Icon & Emoji Clichés
- **NEVER** use emojis (`🚀`, `✨`, `🔥`, `👋`, `💡`, `📈`, `⚡`) as nav icons, feature card icons, section prefixes, or status indicators.
  - **Instead:** Use one consistent line icon library (e.g., `lucide-react` / Lucide SVG) at a uniform `16px` or `18px` size and `1.5` stroke weight, colored in the secondary or muted text role.
- **NEVER** put a sparkle (`✨`) icon on AI features or buttons.
  - **Instead:** Use plain, accurate icons or no icon at all.
- **NEVER** give every icon its own rainbow pastel background tile.
  - **Instead:** Align icons in a clean fixed-width column (`16–20px` box, `8–10px` gap to label) or omit decorative icons where typography alone is clearer.

## 3. Typography & Copy Clichés
- **NEVER** use `font-extrabold` / `font-black` (`800`–`900`) on headings.
  - **Instead:** Use `400` or `500` weight with generous display size (`52–72px`) and tight display tracking (`-0.025em`).
- **NEVER** write uppercase, wide-tracked eyebrow/nav labels like `FEATURES`, `NAVIGATION`, or `PAID THIS MONTH`.
  - **Instead:** Use clean sentence case (`Features`, `Navigation`, `Paid this month`).
- **NEVER** use AI hype vocabulary: *supercharge, revolutionize, seamless, unlock, game-changing, next-gen, elevate, unleash, magic, AI-powered*.
  - **Instead:** State concretely what the product does, how it works, and who it is for.
- **NEVER** invent fake social proof (`Trusted by 10,000+ teams`, `4.9/5 from 2,000 reviews`, generic avatar stacks) or placeholder numbers (`$123,456`, `[Metric]`, `Lorem ipsum`).
  - **Instead:** Use realistic, domain-accurate sample data or omit unverified claims.
- **NEVER** use exclamation marks (`!`, `!!`), greeting headlines (`Welcome back, Alex! 👋`), or trailing periods on buttons, labels, and short headings.

## 4. Layout & Component Clichés
- **NEVER** default every landing page to the "AI SaaS Stack":
  `[Sparkle Pill Badge] -> [Centered Gradient H1] -> [2-line Subhead] -> [2 Pill Buttons] -> [3 Equal Feature Cards with Emoji Tiles]`.
  - **Instead:** Choose a layout suited to the product—an asymmetric split, a full-bleed editorial hero with a rising product preview, a dense instrument-style workspace, or a structured narrative grid.
- **NEVER** make every element a full pill (`rounded-full`).
  - **Instead:** Follow the radius scale by element size and nested radius math (`inner = outer - padding`).
- **NEVER** stuff sparklines, mini bar charts, and decorative icons into every stat card.
  - **Instead:** Keep stat cards crisp: label, tabular figure, and a comparison delta (`+12% vs last month`).
- **NEVER** use a gradient tile with a sparkle as the logo mark.
  - **Instead:** Set the product name cleanly in the main typeface (`500–600` weight) paired with a simple flat geometric glyph if appropriate.

## 5. Motion & Visual Clichés
- **NEVER** use `animate-pulse` or `animate-ping` on static badges, `transition-all`, `hover:scale-105` on cards, or bouncy spring overshoots.
  - **Instead:** Use crisp `120–180ms` color/surface transitions on hover, subtle `0.98` scale on button press, and a single `cubic-bezier(0.22, 1, 0.36, 1)` curve.
- **NEVER** use generic 3D glossy blobs, floating cubes, neon grids, or glowing brains/robots as hero visuals.
  - **Instead:** Build a real, interactive or high-craft HTML/CSS preview of the product itself, or compose a grounded visual from the product's physical world.
