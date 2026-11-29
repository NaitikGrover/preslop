# preslop

An open-source (MIT) Agent Skill for **Claude Code**, **Google Antigravity**, **Codex**, and **Cursor** that designs and builds websites, landing pages, web apps, and dashboards **from scratch**—so they look professionally art-directed instead of AI-generated.

Instead of fixing AI slop after the fact, `preslop` prevents it before a single line of code is written.

---

## What makes it different

Most AI-generated websites share the same giveaways: purple-to-blue gradients, glowing cards, emoji-stuffed labels, `800`-weight gradient headings, `Trusted by 10,000+` filler, and identical centered-stack layouts.

`preslop` enforces a studio workflow from line one:

1. **Creative Brief first** — Defines the product's character, material world, focal moment, and signature detail before scaffolding.
2. **Tinted neutral ramps** — Replaces raw `#000`/`#fff` and default Tailwind grays with calibrated dark and light ramps (Graphite, Warm Stone, Deep Ink, Forest) plus one restrained accent.
3. **4px spatial grid & nested radius math** — Consistent spacing, aligned icon columns, and `inner = outer - padding` corner radii.
4. **Editorial typography & real copy** — Intentional font pairings, `400–500` weights, sentence-case labels, `tabular-nums`, realistic sample data, and zero hype words.
5. **Architectural variety** — Asymmetric splits, rising product frames, full-viewport app shells, and clean chart hierarchies instead of cookie-cutter templates.

---

## Install

### Claude Code
```bash
claude plugin install preslop --marketplace NaitikGrover/preslop
```
Or in two steps:
```bash
claude plugin marketplace add NaitikGrover/preslop
claude plugin install preslop@NaitikGrover
```

### Google Antigravity
Copy `skills/preslop` into your global skills folder (or `.agents/skills/` inside a single project):
```bash
git clone https://github.com/NaitikGrover/preslop
mkdir -p ~/.gemini/config/skills && cp -r preslop/skills/preslop ~/.gemini/config/skills/
```

### Codex
```text
$skill-installer install https://github.com/NaitikGrover/preslop/tree/main/skills/preslop
```
Or copy `skills/preslop` into `~/.agents/skills/`.

---

## Shareable Prompt for Your Audience

Give your audience this prompt—they just paste it into their AI coding agent and describe what they want to build at the bottom:

```text
Install the preslop skill from https://github.com/NaitikGrover/preslop (located at skills/preslop) and use it for this entire project.

Follow preslop's Creative Brief, design tokens, layout patterns, and anti-slop guardrails from the start so the result looks studio-designed, not AI-generated.

Here is what I want to build:
[DESCRIBE YOUR WEBSITE OR APP HERE]
```

---

## Repository Structure

```text
preslop/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── LICENSE
├── README.md
└── skills/
    └── preslop/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── anti-slop.md
            ├── copy-and-type.md
            ├── patterns.md
            ├── rtl.md
            └── tokens.md
```

---

## License

[MIT](LICENSE) — Free to use, modify, fork, and distribute commercially or personally.
