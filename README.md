# PreSlop

A design-engineering agent skill that stops AI from building generic web slop from line one.

Built for **Claude Code**, **Cursor**, **Codex**, and **Google Antigravity**, PreSlop forces coding agents to think like senior product designers before generating frontend code.

![AI-Slop website vs studio-grade website engineered with PreSlop](assets/hero-comparison.png)

---

## How It Works

Instead of letting agents jump straight into code and fall back to cliché templates, PreSlop intercepts the generation process and compiles a domain-specific design system first.

```mermaid
flowchart LR
    A["User Request"] --> B["1. Intercept & Brief"]
    B --> C["2. Design System Lock"]
    C --> D["3. Anti-Slop Build"]
    D --> E["Studio-Grade Frontend"]
    
    style B fill:#1e1e24,stroke:#444,stroke-width:1px,color:#fff
    style C fill:#1e1e24,stroke:#444,stroke-width:1px,color:#fff
    style D fill:#1e1e24,stroke:#444,stroke-width:1px,color:#fff
    style E fill:#14281d,stroke:#2a6a43,stroke-width:1px,color:#fff
```

1. **Intercept & Brief:** Halts prompt-to-code jumping. Identifies product character, material world, and a single focal moment before any files are created.
2. **Design System Lock:** Resolves tinted neutral ramps, 4px grid rhythm, nested radii, and restrained typography.
3. **Anti-Slop Build:** Enforces strict negative constraints against gradients, glows, emojis, and marketing hype, outputting production-ready UI on the first pass.

---

## Contrast Matrix

| Dimension | Default Agent Generation (AI Slop) | PreSlop Pipeline (Studio Standard) |
| :--- | :--- | :--- |
| **Color Strategy** | Random violet-to-blue gradients, glowing cards | Calibrated tinted neutral ramps with one accent |
| **Borders & Depth** | Neon strokes, colored box-shadows, blurred blobs | 1px hairline borders at 8% opacity, surface stepping |
| **Typography** | 800-900 weights, gradient text, centered headlines | 400-500 editorial sans/serif, hierarchy via scale |
| **Micro-Copy** | Hype words (*supercharge, seamless, elevate*) | Domain-accurate facts, context-driven headers |
| **Interface Elements** | Emojis in labels, pill badges on everything | Clean line icons at uniform stroke, nested radii |
| **Data Presentation** | Fake numbers ($123,456), decorative sparklines | Plausible metrics, tabular-nums alignment |

---

## Universal Install Prompt

Copy and paste this single prompt into any AI agent (Claude Code, Cursor, Windsurf, Codex, Antigravity) to install:

```text
Fetch and load the PreSlop design skill from:
https://github.com/NaitikGrover/preslop

Inspect skills/preslop/SKILL.md and all files in skills/preslop/references/.
Adopt the PreSlop Creative Brief, design tokens, layout patterns, and anti-slop rules as mandatory constraints for all UI code in this project.
```

---

## Project Usage Prompt

Paste this instruction alongside your project description whenever you build a new interface:

```text
Use PreSlop to build this website from scratch:

[DESCRIBE YOUR PRODUCT, AUDIENCE, AND PAGES HERE]

Requirements:
- Define the 5-line Creative Brief first (Character, Material World, Focal Moment, Signature Detail).
- Lock the tinted neutral ramp and 4px spacing tokens before generating markup.
- Ensure all copy, typography, and interactive components strictly pass the PreSlop anti-slop gate.
```

---

## License

PreSlop is open-source under the [MIT License](LICENSE). 

Maintained by [Naitik Grover](https://github.com/NaitikGrover).
