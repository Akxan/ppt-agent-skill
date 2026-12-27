<div align="center">
  <img src="assets/logo.svg" alt="PPT Agent Skill" width="120" />

  <h1>PPT Agent Skill</h1>

  <p><strong>World-class AI presentation generator</strong> · One sentence in, design-agency-quality deck out</p>

  <p>
    <a href="README.md">中文文档</a> ·
    <a href="#-quick-start">Quick Start</a> ·
    <a href="https://akxan.github.io/ppt-agent-skill/">Live Gallery</a> ·
    <a href="#-style-gallery-26-styles">Gallery</a> ·
    <a href="#-workflow">Workflow</a> ·
    <a href="#-architecture">Architecture</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/styles-26-22D3EE?style=for-the-badge&labelColor=050b1f" alt="26 Styles" />
    <img src="https://img.shields.io/badge/charts-18-6366f1?style=for-the-badge&labelColor=050b1f" alt="18 Charts" />
    <img src="https://img.shields.io/badge/categories-5-FF9500?style=for-the-badge&labelColor=050b1f" alt="5 Categories" />
    <img src="https://img.shields.io/badge/pipeline-6_steps-22c55e?style=for-the-badge&labelColor=050b1f" alt="6-step Pipeline" />
  </p>

  <p>
    <a href="https://github.com/Akxan/ppt-agent-skill/stargazers"><img src="https://img.shields.io/github/stars/Akxan/ppt-agent-skill?style=for-the-badge&color=FFD700&labelColor=050b1f&logo=github&logoColor=white" alt="GitHub Stars" /></a>
    <a href="https://github.com/Akxan/ppt-agent-skill/network/members"><img src="https://img.shields.io/github/forks/Akxan/ppt-agent-skill?style=for-the-badge&color=22D3EE&labelColor=050b1f&logo=github&logoColor=white" alt="GitHub Forks" /></a>
    <a href="https://github.com/Akxan/ppt-agent-skill/watchers"><img src="https://img.shields.io/github/watchers/Akxan/ppt-agent-skill?style=for-the-badge&color=A855F7&labelColor=050b1f&logo=github&logoColor=white" alt="GitHub Watchers" /></a>
    <a href="https://github.com/Akxan/ppt-agent-skill/issues"><img src="https://img.shields.io/github/issues/Akxan/ppt-agent-skill?style=for-the-badge&color=22c55e&labelColor=050b1f&logo=github&logoColor=white" alt="Issues" /></a>
  </p>

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/Akxan/ppt-agent-skill?style=flat-square&color=000" alt="MIT License" /></a>
    <img src="https://img.shields.io/github/last-commit/Akxan/ppt-agent-skill?style=flat-square&color=blue&logo=git&logoColor=white" alt="Last commit" />
    <img src="https://img.shields.io/github/repo-size/Akxan/ppt-agent-skill?style=flat-square&color=orange" alt="Repo size" />
    <img src="https://img.shields.io/github/languages/top/Akxan/ppt-agent-skill?style=flat-square&color=8b5cf6" alt="Top language" />
    <img src="https://img.shields.io/badge/python-≥3.9-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/node-≥18-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node" />
    <img src="https://img.shields.io/badge/PPTX-editable-D24726?style=flat-square&logo=microsoftpowerpoint&logoColor=white" alt="PPTX" />
    <img src="https://img.shields.io/badge/Claude%20Code-skill-D97757?style=flat-square" alt="Claude Code Skill" />
  </p>

  <p>
    <strong>Benchmarked against</strong>
    <code>Linear</code> · <code>Anthropic</code> · <code>Stripe</code> · <code>Apple</code> · <code>NYT Magazine</code> · <code>Tom Ford</code> · <code>Pitch</code> · <code>Mercury</code> · <code>Vercel</code>
  </p>
</div>

---

<div align="center">
  <img src="assets/hero-all.png" alt="26 Style Preview Gallery" width="100%" />
  <p><sub>26 world-class styles across 5 categories · Real 1280×720 reference mocks</sub></p>
</div>

---

## 💡 What is this?

A **Claude Code Skill** that simulates the complete workflow of a $1,000+/page PPT design agency, turning a single sentence into a professional deck (HTML preview + editable PPTX with transitions and animations).

Not "outline-into-template" — a full pipeline of **research-first generation / content-driven layouts / global style consistency / real-data filling**.

Each style mirrors the actual production typography of world-class brands (**not from screenshots — from reading their live CSS**): letter-spacing rules, tabular-nums, OpenType features, sans + serif italic mixing, three-tier font fallback chains.

## 🎨 Key Features

| Feature | Description |
|---------|-------------|
| **6-Step Pipeline** | Interview → Research → Outline → Planning → HTML Design → Post-process (SVG + PPTX) |
| **26 World-Class Styles** | 5 categories: Dark Professional 7 / Light Premium 8 / Vibrant 4 / Cultural Oriental 3 / Natural Retro 4 |
| **18 Data Visualizations** | 8 basic + 6 advanced (radar/timeline/funnel/gauge) + 4 ECharts-grade (world map/network/Sankey/heatmap calendar) |
| **Bento Grid Layouts** | 7 base layouts + 3 extended ones, driven by content, not templates |
| **World-Class Typography** | 7-level scale · letter-spacing rules · tabular-nums · OpenType features · serif italic mixing · 3-tier font fallback |
| **Smart Illustrations** | AI-generated images with 5 visual fusion techniques (fade/tinted overlay/ambient bg/etc.) |
| **Failure Modes Catalog** | 8 failure modes (underfill / decorative_substitution / etc.) + repair-order rules |
| **Cross-page Narrative** | Density alternation · chapter color progression · cover-ending visual echo |
| **Style Preview Gallery** | `gallery.py` one-shot generates a 26-style card-wall index — [view it live](https://akxan.github.io/ppt-agent-skill/) |
| **Editable PPTX** | Text becomes text boxes, graphics become native shapes, cards become groups; radial backgrounds, glows and other complex effects are rasterized into faithful image layers |
| **Transitions & Animations** | Fade between slides by default; optional per-card entrance (on click or automatic), verified in PowerPoint and playable in the browser preview |
| **Strict Mode** | Optional: `validate.py` checks outline, planning, style, slides and screenshots after each step |
| **Smoke Testing** | `smoke_test.py` covers styles, mocks, charts, validators, doc links and the real export pipeline |

## 🚀 Quick Start

**Try online** (no repo clone, Python/Node setup, or ~600 MB Chrome download): [generate an editable deck from your topic or document online](https://socialistic.ai/en/skill/ppt-agent-skill-843335?utm_source=github&utm_medium=readme&utm_campaign=20261223-year-end-seasonal-needs-tools&utm_content=hyperlink) through the 6-step interview and export workflow.

[![Try PPT Agent · Presentation Design Assistant on Socialistic](https://socialistic.ai/api/embed/ppt-agent-skill-843335?lang=en)](https://socialistic.ai/en/skill/ppt-agent-skill-843335?utm_source=github&utm_medium=readme&utm_campaign=20261223-year-end-seasonal-needs-tools&utm_content=badge)

**Install**: clone the repo into Claude Code's skills directory, then start a new session.

```bash
# Personal: available in every project
git clone --depth 1 https://github.com/Akxan/ppt-agent-skill ~/.claude/skills/ppt-agent-skill

# Or per-project: run from the project root
git clone --depth 1 https://github.com/Akxan/ppt-agent-skill .claude/skills/ppt-agent-skill
```

**Use**: once installed, just describe what you need and the skill triggers automatically:

```
You: Make a presentation about X
  ↓
Agent asks 7 interview questions (waits for your answers)
  ↓
Auto-research → outline → planning draft → per-page HTML design
  ↓
Auto post-processing: HTML → SVG → PPTX
  ↓
All artifacts saved to ppt-output/
```

**Trigger examples**:

| Scenario | What to say |
|----------|-------------|
| Topic only | `Make a PPT about X` / `Create a presentation on Y` |
| With source | `Turn this document into slides` / `Make a deck from this report` |
| With requirements | `15-page dark-tech style AI safety presentation` |
| Implicit | `I need to present to my boss about Y` / `Make training materials` |

**Requirements** (only for SVG / PPTX export; without them you still get the HTML preview):

```bash
# Python >= 3.9
pip install python-pptx lxml Pillow

# Node.js >= 18; puppeteer auto-installs on the first html2svg.py run (downloads Chrome, ~600 MB)
```

## 🎨 Style Gallery (26 styles)

Five categories cover all typical commercial scenarios. Every mock is a real 1280×720 design — open each one in the [live gallery](https://akxan.github.io/ppt-agent-skill/):

### Dark Professional (7 styles · `references/styles/dark.md`)

<div align="center">
  <img src="assets/hero-dark-professional.png" alt="7 Dark Professional Styles" width="100%" />
</div>

> Linear / Apple Hardware / Tom Ford / Cyberpunk 2077 / Y2K / Magnum etc.

| ID | Inspiration | Best for |
|----|-------------|----------|
| `dark_tech` | Linear.app | AI / SaaS / Developer tools |
| `xiaomi_orange` | Apple Keynote (hardware) | Hardware / IoT / Auto launches |
| `luxury_purple` | Tom Ford | Luxury / High-end branding |
| `nocturne_violet` | Linear (purple variant) | Designer SaaS / Startup launches |
| `cyberpunk_neon` | Cyberpunk 2077 | Gaming / Esports / Web3 |
| `chrome_y2k` | Y2K / Vaporwave | Web3 / Millennial retro |
| `noir_film` | Magnum / B&W documentary | Documentary / Photography / Editorial |

### Light Premium (8 styles · `references/styles/light.md`)

<div align="center">
  <img src="assets/hero-light-premium.png" alt="8 Light Premium Styles" width="100%" />
</div>

> Apple / Anthropic / NYT Magazine / iOS 26 / Mayo Clinic / Suisse Int'l / Wedding invitations

| ID | Inspiration | Best for |
|----|-------------|----------|
| `blue_white` | Apple enterprise pages | Enterprise SaaS / Training / Healthcare-finance |
| `fresh_green` | Aesop | Skincare / Wellness / Food / Beauty |
| `minimal_gray` | NYT Magazine | Academic / Legal / Consulting / Whitepapers |
| `mocha_editorial` | Anthropic / Pantone 2025 | AI safety research / Publishing |
| `medical_pulse` | Mayo Clinic | Medical / Pharma / Insurance |
| `earth_concrete` | Suisse Int'l | Architecture / Industrial / Coffee branding |
| `champagne_gold` | Wedding invitations | Weddings / Galas / Award ceremonies |
| `liquid_glass` | iOS 26 / visionOS | XR / AR / Apple ecosystem launches |

### Vibrant (4 styles · `references/styles/vibrant.md`)

<div align="center">
  <img src="assets/hero-vibrant.png" alt="4 Vibrant Styles" width="100%" />
</div>

| ID | Inspiration | Best for |
|----|-------------|----------|
| `vibrant_rainbow` | Stripe Sessions | Marketing / Creators / Conferences |
| `kindergarten_pop` | High-quality children's books | Children's education / Kids learning |
| `bauhaus_block` | Bauhaus / Swiss Design | Education / Creative brands / Indie design |
| `candy_pastel` | Ladurée patisserie | Sweets / Bakery / Snacks |

### Cultural Oriental (3 styles · `references/styles/cultural.md`)

<div align="center">
  <img src="assets/hero-cultural-oriental.png" alt="3 Cultural Oriental Styles" width="80%" />
</div>

| ID | Inspiration | Best for |
|----|-------------|----------|
| `royal_red` | Beijing 2022 Opening Ceremony | Chinese cultural / Governmental / Heritage |
| `sakura_wabi` | Japanese wabi-sabi | Japanese brands / Tea ceremony / Ryokan |
| `ink_jade` | New Chinese guochao | Tea drinks / Heritage cultural / Indie bookstores |

### Natural / Retro (4 styles · `references/styles/natural.md`)

<div align="center">
  <img src="assets/hero-natural-retro.png" alt="4 Natural / Retro Styles" width="100%" />
</div>

| ID | Inspiration | Best for |
|----|-------------|----------|
| `botanic_forest` | Patagonia / Nat Geo | Outdoor / Sustainability / Forestry |
| `safari_savanna` | National Geographic | Travel / Adventure / Documentary |
| `retro_70s` | Wes Anderson / 70s posters | Indie cafes / Vinyl / Retro brands |
| `gov_authority` | People's Daily / State banquets | Governmental / Major conferences |

## 📈 18 Data Visualizations

| Tier | Count | Charts | File |
|------|-------|--------|------|
| **Basic** | 8 | Progress bar · Compare bar · Ring chart · Sparkline · Waffle · KPI card · Metric row · Rating | [`charts/basic.md`](references/charts/basic.md) |
| **Advanced** | 6 | Radar · Timeline · Funnel · Gauge · Grouped bar · Simple map | [`charts/advanced.md`](references/charts/advanced.md) |
| **ECharts-grade** | 4 | World choropleth · Network graph · Sankey · Heatmap calendar | [`charts/complex.md`](references/charts/complex.md) |

All implemented in pure HTML/CSS/SVG, **no JS runtime**, so shapes and numbers stay editable in the PPTX. All charts auto-adapt to the 26 styles via the standard CSS variables.

## 🔧 Workflow

```
┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐
│  Step 1    │  │  Step 2    │  │  Step 3    │  │  Step 4    │  │  Step 5    │  │  Step 6    │
│  Interview │→ │  Research  │→ │  Outline   │→ │  Planning  │→ │  Style+    │→ │  Post-     │
│            │  │            │  │            │  │            │  │  Design    │  │  process   │
│  7-Q deep  │  │  3-15 srch │  │  Pyramid + │  │  Bento     │  │  26 styles │  │  HTML→SVG  │
│  interview │  │  adaptive  │  │  self-test │  │  cards     │  │  + images  │  │  →PPTX     │
└────────────┘  └────────────┘  └────────────┘  └────────────┘  └────────────┘  └────────────┘
   STOP wait                                       Wait confirm    Batch by part      Auto exec
```

Detailed flow in [`SKILL.md`](SKILL.md).

## 🏗 System Architecture

<div align="center">
  <img src="assets/architecture.png" alt="System Architecture" width="100%" />
  <p><sub>3-tier architecture: User Entry / 6-Step Pipeline / Output Artifacts · 5 Reference Libraries injected at each step</sub></p>
</div>

**3 tiers**:

- **TIER 1 · Entry** — User prompt triggers [SKILL.md](SKILL.md) (Agent entry); pulls from all `references/` rule files
- **TIER 2 · 6-Step Pipeline** — Each step is independent, JSON contracts between steps; each step shows which references it uses
- **TIER 3 · Outputs** — paginated HTML / vector SVG / editable PPTX (with transitions and animations) / style preview gallery

**Reference Library** (injected at each step):

| Module | Count | Location |
|--------|-------|----------|
| 📐 Style Library | 26 styles | `references/styles/` (5 categories) |
| 📊 Chart Library | 18 charts | `references/charts/` (3 tiers) |
| 🔤 Typography | 14 rules | `references/typography.md` |
| ⚠ Failure Modes | 8 modes | `references/principles/failure-modes.md` |
| 🎨 Bento Grid | 7 layouts | `references/bento-grid.md` |

## 📂 File Tree

```
ppt-agent-skill/
├── .github/workflows/pages.yml   # Publishes the style gallery to GitHub Pages
├── SKILL.md                      # Main workflow instructions (Agent entry point)
├── README.md / README_EN.md      # Chinese / English docs
├── ATTRIBUTIONS.md               # Sources and credits
├── assets/                       # README images: logo, architecture, style composites
├── references/                   # Skill reference docs (index: references/README.md)
│   ├── prompts.md                # 5 prompt templates
│   ├── bento-grid.md             # Canvas, 7 layouts, 6 base card types
│   ├── typography.md             # 14 typography rules
│   ├── pipeline-compat.md        # Which CSS stays vector / becomes an image layer / is lost
│   ├── strict-mode.md            # Optional script validation + visual review checklist
│   ├── method.md                 # Core methodology
│   ├── styles/                   # 26 styles: index.md + 5 category files
│   ├── charts/                   # 18 charts: index.md + basic / advanced / complex
│   ├── layouts/                  # 10 layouts
│   ├── blocks/                   # 7 component prototypes + card-styles
│   ├── page-templates/           # cover / toc / section / end
│   ├── principles/               # 6 design principles + failure-modes
│   └── design-runtime/           # CSS technique library, data-type mapping
├── scripts/                      # Scripts (index: scripts/README.md)
│   ├── html_packager.py          # Multi-page HTML → paginated preview
│   ├── html2svg.py               # HTML → SVG (editable text, complex effects rasterized)
│   ├── svg2pptx.py               # SVG → PPTX (native shapes, transitions, entrance animations)
│   ├── pptx_motion.py            # OOXML builders for transitions and animations
│   ├── html2png.py / png2pptx.py # Pixel-perfect PPTX variant
│   ├── contracts.py              # Single source of truth for data contracts
│   ├── validate.py               # Strict-mode validation
│   ├── resource_loader.py        # Fetch reference resources by planning fields
│   ├── smoke_test.py             # Smoke tests
│   └── gallery.py / build_hero.py# Style gallery and README composites
└── ppt-output/style-gallery/     # 26 mocks (1280×720) + screenshots + index.html
```

## 🧪 Quality Assurance

```bash
# Fast suites: 26 style definitions / mock compliance / 18 chart templates / validators / resource routing / doc link integrity
python3 scripts/smoke_test.py

# Add the real export: HTML → SVG → PPTX, asserting backgrounds, card grouping, transitions and entrance animations
python3 scripts/smoke_test.py --export
```

Export fidelity was verified for all 26 styles by rendering the PPTX in real PowerPoint and comparing against browser screenshots. When generating a deck you can also enable [strict mode](references/strict-mode.md), which runs `scripts/validate.py` after each step.

## 🌟 World-Class Benchmarks

Typography practices borrowed from real brand websites (**not by mimicking screenshots — by reading their live CSS**):

| Category | Brand | What we learned |
|----------|-------|-----------------|
| Dark SaaS | [Linear](https://linear.app) | Inter Tight tight tracking + violet glow + serif italic keyword mixing |
| AI editorial | [Anthropic](https://anthropic.com) | Mocha Mousse beige + Source Serif italic + brick-red accent line |
| Vibrant gradient | [Stripe](https://stripe.com) | Multi-layer linear-gradient + glass orbs (multi-layer radial-gradient + inner shadow) |
| Minimal white | [Apple](https://apple.com) | SF Pro font stack + generous whitespace + inner frame lines |
| Iridescent | [OpenAI](https://openai.com) | Pure black + holographic orb + minimal whitespace |
| Black & white extreme | [Vercel](https://vercel.com) | Geist Sans + geometric splits + monospace terminal semantics |
| Magazine | NYT Magazine | Masthead + giant serif + 3-column body + drop cap |
| Presentation tool | [Pitch](https://pitch.com) | Bold typography + full-bleed color + collage feel |
| Financial serif | [Mercury](https://mercury.com) | SangBleu serif title + minimal financial feel |
| Browser gradient | [Arc](https://arc.net) | Gradient color + rounded icons + creative collage |
| Fashion luxury | Tom Ford | Didot italic + black gold + centered symmetry + 0.65em tracking |
| Friendly editor | [Notion](https://notion.so) | Lyon Display + cream white + emoji system |

## ⭐ Star History

<div align="center">
  <a href="https://star-history.com/#Akxan/ppt-agent-skill&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Akxan/ppt-agent-skill&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Akxan/ppt-agent-skill&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Akxan/ppt-agent-skill&type=Date&theme=dark" width="100%" />
    </picture>
  </a>
  <p><sub>Real-time · powered by <a href="https://star-history.com">star-history.com</a> · auto-adapts to dark/light theme</sub></p>
</div>

## 🤝 Contributing

PRs welcome:
- **New styles**: append JSON to `references/styles/<category>.md` + 1280×720 mock at `ppt-output/style-gallery/<id>.html`
- **New charts**: append HTML template to `references/charts/<level>.md` and register it in `CHARTS` in `scripts/contracts.py`
- **Doc improvements**: typo fixes, usage clarifications

Run `python3 scripts/smoke_test.py` before submitting.

## 📜 License

[MIT](LICENSE)

---

<div align="center">
  <sub>Built with ❤️ for <a href="https://claude.com/claude-code">Claude Code</a> · MMXXVI</sub>
</div>
