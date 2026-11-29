# Copywriting & Typographic Craft

Professional interfaces read like a sharp editor wrote them—specific, calm, and grounded in reality.

## 1. Headlines & Interface Copy

- **Product-Specific Headlines:** Write headlines that could only belong to *this* product. Replace vague promises (*"Build faster with AI"*) with concrete outcomes (*"Automated invoice reconciliation for multi-currency teams"*).
- **Context Over Greetings:** In apps and dashboards, use the page or time period as the title (`Overview`, `October 2026`, `Deployment queue`), never `Welcome back, Sarah! 👋`.
- **Short, Direct Labels:** `Search` (not `Search anything...`), `Filter` (not `Filter your results`), `Save changes` (not `Save & Continue!`).
- **Punctuation Discipline:**
  - Zero exclamation marks (`!`) anywhere in UI chrome or marketing headings.
  - No trailing periods on headlines, subheads, labels, buttons, or single-line captions. Keep periods only on multi-sentence body paragraphs.
- **Meaningful Deltas:** Always state the baseline: `+14.2% vs last month` or `3 fewer than yesterday`, never `+14%!!`.
- **No Unverified Claims:** Never invent `Trusted by 10,000+ companies` or `99.99% uptime` unless the user explicitly provided those facts.

## 2. Realistic Sample Data

When populating previews, tables, or dashboards:
- Use plausible, domain-accurate names, dates, currencies, and metrics (`Elena Rostova`, `INV-2048`, `$4,820.00`, `142 ms`).
- Never use `John Doe`, `Acme Corp` (unless appropriate), `$123,456`, `[Placeholder]`, or `Lorem ipsum`.
- **One Number Format Per Screen:** If one currency figure shows cents (`$48,210.00`), show cents consistently across that column/group. If rounded (`$48,210`), keep it rounded everywhere in that view.

## 3. Typographic Execution

- **Hierarchy Through Size & Tone, Not Heavy Weights:** Keep headings at `400` or `500` weight. Let large size (`52–72px` hero, `28–36px` page title) and primary vs. secondary text contrast establish order.
- **Sentence Case Everywhere:** Navigation items, section headers, table headers, and form labels use sentence case (`Active deployments`, `Billing history`).
- **Tabular Figures:** Always apply `font-variant-numeric: tabular-nums` (`tabular-nums` in Tailwind) on metrics, prices, timestamps, tables, and counters so digits align vertically.
- **Readable Measure:** Constrain body paragraphs and hero subheads to `55–65ch` (`max-w-xl` / `36rem`) so lines never stretch uncomfortably across wide screens.
- **No Italic for UI Emphasis:** Use color contrast or `500` weight instead of italics.
