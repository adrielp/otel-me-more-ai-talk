# Slides Draft — ODD in the AI Era Implementation Plan

## Overview

Build a complete Slidev presentation for Adriel Perkins' talk:
**"Observability-Driven Development in the AI Era"**

This is a ~30-minute professional talk (Ignite Week format) covering ODD theory,
AI harness observability patterns, and OpenTelemetry standards. The slides are
written as code using Slidev and run locally via a Taskfile.

## Current State Analysis

- Repository is empty — no slides, no `package.json`, no Taskfile
- Draft talk exists at `thoughts/adriel/tickets/draft-odd.md` (fully researched)
- No existing slide framework or structure

## Slidev Skill

During implementation, the `slidev` skill MUST be loaded at the start of every
implementation session. The skill provides structured reference docs for all
Slidev features. The implementer should consult these references before writing
any slide markup or configuration:

| Skill Reference | When to Use |
|---|---|
| `core-headmatter` | Writing the opening frontmatter block |
| `core-layouts` | Choosing the correct layout for each slide |
| `core-animations` | Adding `v-click`, `v-clicks`, slide transitions |
| `core-components` | Using built-in Vue components (`<Toc>`, `<Link>`, etc.) |
| `diagram-mermaid` | Rendering flowcharts and sequence diagrams inline |
| `code-line-highlighting` | Highlighting specific lines in code blocks |
| `code-magic-move` | Animating transitions between code states |
| `animation-rough-marker` | `v-mark` hand-drawn callouts on key terms |
| `layout-global-layers` | `global-bottom.vue` for the slide-number footer |
| `style-icons` | Iconify icons (`<mdi-*>`, `<logos-*>`, `<carbon-*>`) |
| `presenter-timer` | Configuring `duration` + `timer` in headmatter |
| `core-cli` | Verifying correct `slidev` CLI commands for scripts |
| `core-exporting` | Export flags for PDF and PNG |

## Desired End State

```
ai-driven-observability/
  ├── slides/
  │   ├── slides.md              # Main presentation file
  │   ├── global-bottom.vue      # Slide number footer (hidden on cover/end)
  │   ├── public/
  │   │   └── images/            # Placeholder image directory
  │   ├── package.json
  │   └── node_modules/          # (gitignored)
  ├── Taskfile.yml               # Task runner for local dev
  ├── .gitignore
  └── thoughts/                  # (existing)
```

### Verification

- `task dev` launches Slidev on http://localhost:3030
- `task build` produces a static export in `slides/dist/`
- `task export` generates a PDF
- All 23 slides render without errors
- Speaker notes present on every slide
- Presenter mode accessible at http://localhost:3030/presenter
- Slide-number footer visible on all non-cover slides

## What We're NOT Doing

- Auto-advancing slides (presenter controls manually)
- Live demos embedded in slides (mentioned in draft but out of scope)
- Monaco editor or runnable code blocks
- Custom theme (using `seriph` dark)
- Deploying/hosting the slides anywhere

## Implementation Approach

Build in three sequential phases:
1. **Project scaffold** — directory, `package.json`, `Taskfile.yml`, `.gitignore`
2. **Slides content** — full `slides.md` using the full range of Slidev features
3. **Polish** — verify build, fix any rendering issues, validate all features work

The talk structure follows the draft document directly, adapted for slide format:
- **Introduction** (slides 1–3): Hook + speaker bio + thesis
- **Section 1: What is ODD?** (slides 4–8): Theory, TDD vs ODD, the trace as design artifact, Obs 1.0 vs 2.0
- **Section 2: The Inner Dev Loop** (slides 9–12): OTel local stack, agentic observability, OTel standards
- **Section 3: AI Harness Patterns** (slides 13–17): Harness anatomy, the 5 domains, guardrails as telemetry, feedback loop
- **Section 4: Business Value + Future** (slides 18–21): Business outcomes, GenAI semantic conventions, closed-loop future
- **Conclusion** (slides 22–23): Call to action, thank you

---

## Phase 1: Project Scaffold

### Overview

Create the minimal project structure needed to run Slidev locally. Load the
`slidev` skill and consult `core-cli` and `core-exporting` references before
writing scripts.

### Changes Required

#### 1. Directory structure

```
slides/
  public/
    images/     # placeholder — images to be added later
```

#### 2. `slides/package.json`

**File**: `slides/package.json`

```json
{
  "name": "ai-driven-observability",
  "private": true,
  "scripts": {
    "dev": "slidev --open",
    "build": "slidev build",
    "export": "slidev export --dark",
    "export:png": "slidev export --format png --dark",
    "format": "slidev format"
  },
  "dependencies": {
    "@slidev/cli": "^0.52.0",
    "@slidev/theme-seriph": "latest",
    "@iconify-json/mdi": "latest",
    "@iconify-json/logos": "latest",
    "@iconify-json/carbon": "latest"
  }
}
```

> Icon packages (`@iconify-json/*`) are required by the `style-icons` skill
> reference. They enable `<mdi-*>`, `<logos-*>`, and `<carbon-*>` components
> used across slides for technology logos and UI icons.

#### 3. `Taskfile.yml`

**File**: `Taskfile.yml` (at repo root)

```yaml
version: '3'

tasks:
  dev:
    desc: Start Slidev dev server and open browser
    dir: slides
    cmd: npm run dev

  build:
    desc: Build static SPA to slides/dist/
    dir: slides
    cmd: npm run build

  export:
    desc: Export slides to PDF (requires Playwright)
    dir: slides
    cmd: npm run export

  export:png:
    desc: Export each slide as PNG
    dir: slides
    cmd: npm run export:png

  install:
    desc: Install npm dependencies
    dir: slides
    cmd: npm install

  presenter:
    desc: Open presenter view in browser
    cmd: open http://localhost:3030/presenter

  overview:
    desc: Open slides overview in browser
    cmd: open http://localhost:3030/overview
```

#### 4. `.gitignore`

**File**: `.gitignore` (at repo root)

```
node_modules/
slides/node_modules/
slides/dist/
slides/.slidev/
*.local
.DS_Store
```

### Success Criteria

#### Manual Verification
- [x] `task install` runs without error
- [ ] `task dev` starts the server and opens the browser
- [ ] http://localhost:3030 is accessible

---

## Phase 2: Slides Content

### Overview

Write the complete `slides.md` and `global-bottom.vue`, making full use of the
Slidev skill's feature set. The implementer MUST load the `slidev` skill at
the start of this phase and consult the specific references listed in the
"Slidev Skill" section above.

### Headmatter Configuration

> Consult `core-headmatter` skill reference before writing this block.

Key decisions for the opening frontmatter:

```yaml
---
theme: seriph
colorSchema: dark
title: "Observability-Driven Development in the AI Era"
titleTemplate: "%s — Ignite Week"
author: Adriel Perkins
keywords: observability, ODD, OpenTelemetry, AI, agentic, harness
transition: slide-left | slide-right   # directional: forward=left, back=right
fonts:
  sans: "Inter"
  mono: "JetBrains Mono"
  weights: [400, 600, 700]
duration: 30min
timer: countdown
lineNumbers: false
monaco: false
drawings:
  enabled: false
defaults:
  transition: slide-left | slide-right
---
```

> The `transition: slide-left | slide-right` pattern (from `core-animations`
> reference) gives different animations for forward vs backward navigation —
> a professional touch for a live talk.

### Slide Map (23 slides)

| # | Layout | Title / Content | Slidev Features Used |
|---|---|---|---|
| 1 | `cover` | Observability-Driven Development in the AI Era | `v-motion` on subtitle |
| 2 | `intro` | About Adriel — bio, role, OTel CI/CD SIG | `<logos-opentelemetry>` icon |
| 3 | `statement` | "Testing in prod is inevitable…" | `v-mark.underline` on key phrase |
| 4 | `section` | Section: What is ODD? | — |
| 5 | `image-right` | The Iceberg of Failure | Mermaid diagram (monitoring vs observability) |
| 6 | `two-cols` | TDD vs. ODD (comparison table) | `v-clicks` on rows |
| 7 | `default` | The Trace as a Design Artifact | Code block with line highlighting `{1\|3-6\|all}` |
| 8 | `fact` | Observability 1.0 → 2.0 | `v-mark.circle` on "2.0" |
| 9 | `section` | Section: The Inner Dev Loop | — |
| 10 | `center` | The ODD Inner Loop Architecture | Mermaid `graph LR` flow diagram |
| 11 | `image-right` | Local OTel Stack (Collector → Tempo → Loki → Prometheus → Grafana) | `<logos-grafana>`, `<logos-prometheus>` icons |
| 12 | `default` | Agentic Observability — sample trace | Code block `{1\|3\|5-8\|all}` |
| 13 | `image-right` | The Standard Language — OTel | `<logos-opentelemetry>` + `v-mark.highlight` on "vendor-agnostic" |
| 14 | `section` | Section: AI Harness Patterns | — |
| 15 | `center` | The Anatomy of a Harness | Mermaid `graph` showing harness box |
| 16 | `two-cols-header` | The 5 Domains of AI Harness Observability | `v-clicks depth="1"` on each domain |
| 17 | `default` | Guardrails as Telemetry | Magic Move: before → after code showing OTel span emitted on guard check |
| 18 | `image-right` | The Feedback Loop | Mermaid `sequenceDiagram` |
| 19 | `section` | Section: Organizational Impact | — |
| 20 | `two-cols` | Business Outcomes (table: MTTR ↓54%, incidents ↓64%) | `v-clicks` on each stat row |
| 21 | `default` | GenAI Semantic Conventions | Code block showing `gen_ai.*` attribute table |
| 22 | `statement` | The Future: Closed-Loop Remediation | `v-mark.box` on "closed loop" |
| 23 | `center` | Call to Action — 4 steps | `v-clicks` on numbered list |
| 24 | `end` | Thank You | `<carbon-logo-linkedin>` + handle |

### Global Layer

> Consult `layout-global-layers` skill reference.

**File**: `slides/global-bottom.vue`

A persistent footer showing `currentPage / total` on all non-cover/end slides,
using `$nav.currentLayout` to conditionally hide on `cover`, `section`, and `end`
layouts.

```vue
<!-- global-bottom.vue -->
<template>
  <footer
    v-if="!['cover', 'intro', 'section', 'end'].includes($nav.currentLayout)"
    class="absolute bottom-4 right-6 text-xs opacity-40 font-mono"
  >
    {{ $nav.currentPage }} / {{ $nav.total }}
  </footer>
</template>
```

### Slidev Feature Usage Per Slide

The following table maps each Slidev skill feature to the specific slide(s)
where it must be used during implementation:

| Feature | Skill Reference | Applied On Slides |
|---|---|---|
| Headmatter config | `core-headmatter` | Slide 1 (deck config) |
| Layout selection | `core-layouts` | All slides |
| Directional transitions | `core-animations` | All slides (headmatter default) |
| `v-clicks` (list reveal) | `core-animations` | Slides 6, 16, 20, 23 |
| `v-mark.underline` | `animation-rough-marker` | Slide 3 |
| `v-mark.circle` | `animation-rough-marker` | Slide 8 |
| `v-mark.highlight` | `animation-rough-marker` | Slide 13 |
| `v-mark.box` | `animation-rough-marker` | Slide 22 |
| Mermaid `graph LR` | `diagram-mermaid` | Slide 10 |
| Mermaid `graph TD` | `diagram-mermaid` | Slide 15 |
| Mermaid `sequenceDiagram` | `diagram-mermaid` | Slide 18 |
| Code line highlighting | `code-line-highlighting` | Slides 7, 12, 21 |
| Shiki Magic Move | `code-magic-move` | Slide 17 |
| Iconify icons | `style-icons` | Slides 2, 11, 13, 24 |
| Global bottom layer | `layout-global-layers` | `global-bottom.vue` |
| Presenter timer | `presenter-timer` | Headmatter (`duration`, `timer`) |

### Speaker Notes

Every slide must have a speaker note HTML comment `<!-- -->` at the bottom.
Notes should contain:
- The key point to convey in plain prose
- Any statistics or references to call out verbally
- Timing cues ("pause here", "demo point", etc.)

### Success Criteria

#### Automated Verification
- [x] `npm run build` exits with code 0 (no rendering errors)

#### Manual Verification
- [ ] All 24 slides render without blank/broken layouts
- [ ] Speaker notes visible in presenter mode (http://localhost:3030/presenter)
- [ ] Section breaks (`section` layout) clearly separate the 4 sections
- [ ] Mermaid diagrams render (slides 10, 15, 18)
- [ ] Magic Move animation steps correctly on slide 17
- [ ] `v-clicks` reveal list items one-by-one on slides 6, 16, 20, 23
- [ ] `v-mark` highlights appear correctly on slides 3, 8, 13, 22
- [ ] Iconify icons display on slides 2, 11, 13, 24
- [ ] Footer shows `N / 24` on all content slides, hidden on cover/section/end

---

## Phase 3: Polish

### Overview

Verify the full build pipeline, fix any issues. Consult `core-exporting` skill
reference before running export tasks to confirm correct flags.

### Changes Required

- Fix any layout/rendering issues found during Phase 2 verification
- Ensure all image slots reference `https://source.unsplash.com/...` or
  `https://cover.sli.dev` as fallback URLs (remote assets auto-cached by Slidev)
- Verify `task export` works (note: requires Playwright — add install note to
  the Taskfile `export` task description if Playwright is missing)

### Success Criteria

#### Manual Verification
- [ ] `task dev` → presentation opens cleanly, all 24 slides visible
- [ ] `task build` → `slides/dist/` contains a working SPA with `index.html`
- [ ] `task presenter` → opens presenter mode with 30min countdown timer
- [ ] `task overview` → shows slide grid overview of all 24 slides
- [ ] Footer correctly hidden on slides 1, 4, 9, 14, 19, 24 (cover/section/end)

---

## Testing Strategy

This is a presentation, not application code — there are no unit tests.
Verification is entirely manual:

1. **Dev server check**: Run `task dev`, click through all 24 slides
2. **Feature check**: Verify Mermaid, Magic Move, v-marks, icons, v-clicks each work
3. **Presenter mode**: Run `task presenter`, verify notes + countdown timer
4. **Build check**: Run `task build`, verify `dist/index.html` exists
5. **Content review**: Each slide tells exactly one idea; speaker notes match draft

## References

- Original ticket: `thoughts/adriel/tickets/001-slides-draft.md`
- Talk draft: `thoughts/adriel/tickets/draft-odd.md`
- Slidev skill: load via `/slidev` skill at start of implementation
- Slidev docs: https://sli.dev
- Iconify browser: https://icones.js.org
- Mermaid live editor: https://mermaid.live
- Seriph theme: https://github.com/slidevjs/themes/tree/main/packages/theme-seriph
