# PreSlop

A design-engineering agent skill that stops AI from building generic web slop from line one.

Built for **Claude Code**, **Cursor**, **Codex**, and **Google Antigravity**, PreSlop forces coding agents to think like senior product designers before generating frontend code.

![AI-Slop website vs studio-grade website engineered with PreSlop](assets/hero-comparison.png)

```text
  [ Raw Request ] ──────> [ PreSlop Engine ] ──────> [ Studio Frontend ]
                            ├── Creative Brief         ├── 4px Spatial Grid
                            ├── Material World         ├── Tinted Neutral Ramp
                            ├── Focal Moment           ├── Intentional Typography
                            └── Anti-Slop Filter       └── 0% Synthetic Filler
```

---

## How It Works

Traditional AI coding agents fall into the **Slop Trap**: they jump straight from a user prompt into code generation, pulling from a dataset saturated with neon gradients, purple cards, emoji navigation, and centered templates.

PreSlop acts as a **pre-generation design compiler**. It halts code generation until a bespoke design system is resolved for your specific domain.

```mermaid
flowchart TD
    A["User Request"] --> B["Phase 1: Creative Brief"]
    
    subgraph PreSlop Architecture ["PreSlop Execution Pipeline"]
        B --> B1["Determine Material World & Character"]
        B1 --> B2["Lock Focal Moment & Signature Detail"]
        
        B2 --> C["Phase 2: Token Calibration"]
        C --> C1["Tinted Neutral Ramps (Dark/Light)"]
        C1 --> C2["4px Grid & Nested Radius Math"]
        
        C2 --> D["Phase 3: Structural Layout"]
        D --> D1["Asymmetric Splits / Rising App Frames"]
        D1 --> D2["Domain-Accurate Copy & Tabular Numbers"]
        
        D2 --> E["Phase 4: Pre-Ship Quality Gate"]
        E --> E1{"Slop Detected?"}
        E1 -- "Yes (Gradients / Emojis / Hype)" --> E2["Refactor to Specification"]
        E2 --> E1
    end

    E1 -- "No (Studio Grade)" --> F["Production Code Ready"]
```

### The Three Core Tenets

```
 1. Quiet Chrome, Loud Content
    Surfaces, borders, and buttons stay understated on tinted neutral ramps.
    Color is concentrated into one or two deliberate focal elements.

 2. Mathematical Consistency
    Every margin, padding, gap, and height adheres strictly to a 4px scale.
    Corner radii obey nested geometry: inner = outer - padding.

 3. Zero Cliché Policy
    Total elimination of gradient text, floating glowing orbs, hype terminology,
    and centered cookie-cutter SaaS layouts.
```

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

You do not need complex terminal setups. Copy and paste this single prompt into any AI agent (Claude Code, Cursor, Windsurf, Codex, Antigravity):

```text
Fetch and load the PreSlop design skill from:
https://github.com/NaitikGrover/preslop

Inspect skills/preslop/SKILL.md and all files in skills/preslop/references/.
Adopt the PreSlop Creative Brief, design tokens, layout patterns, and anti-slop rules as mandatory constraints for all UI code in this project.
```

---

## Project Usage Prompt

When you are ready to build a new interface, paste this instruction alongside your project idea:

```text
Use PreSlop to build this website from scratch:

[DESCRIBE YOUR PRODUCT, AUDIENCE, AND PAGES HERE]

Requirements:
- Define the 5-line Creative Brief first (Character, Material World, Focal Moment, Signature Detail).
- Lock the tinted neutral ramp and 4px spacing tokens before generating markup.
- Ensure all copy, typography, and interactive components strictly pass the PreSlop anti-slop gate.
```

---

## System Architecture

```text
preslop/
├── .claude-plugin/
│   ├── plugin.json               Claude plugin registration
│   └── marketplace.json          Marketplace manifest
├── assets/
│   └── hero-comparison.png       Design benchmark visual
├── skills/
│   └── preslop/
│       ├── SKILL.md              Main agent execution directive
│       ├── agents/
│       │   └── openai.yaml       Codex / OpenAI metadata
│       └── references/
│           ├── anti-slop.md      Strict negative constraints and heuristics
│           ├── copy-and-type.md  Typography pairings, tabular numerals, copy standards
│           ├── patterns.md       Hero compositions, shell dimensions, responsive grids
│           ├── rtl.md            Bidirectional rules for Arabic, Hebrew, Urdu, Persian
│           └── tokens.md         Calibrated neutral ramps, 4px scale, nested radii
├── LICENSE                       MIT open-source license
└── README.md                     Specification and documentation
```

---

## Specifications & Standards

```text
Specification Matrix
-------------------------------------------------------------------------
Spatial System       4px base scale (4, 8, 12, 16, 20, 24, 32, 48, 64, 96, 128)
Corner Geometry      Nested radius formula: inner = outer - padding (min 4px)
Ramp Calibration     Graphite, Warm Stone, Deep Ink, Forest (<6% saturation)
Text Contrast        WCAG AA compliant (minimum 4.5:1 on accents and fills)
Numerical Engine     Monospace tabular numbers enabled across metrics
Motion Profile       Single easing curve: cubic-bezier(0.22, 1, 0.36, 1)
-------------------------------------------------------------------------
```

---

## License & Heritage

PreSlop is licensed under the permissive [MIT License](LICENSE). 

Designed and maintained by [Naitik Grover](https://github.com/NaitikGrover). Built for creators, founders, and engineers who demand human-grade craft from autonomous AI tools.
