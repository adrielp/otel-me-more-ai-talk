# Bring Observability Talk to Parity with Harness Talk

## Overview

The `ai-harness-engineering/` talk has a better folder structure, configuration
patterns, and conventions than `ai-driven-observability/`. This plan brings the
observability talk to structural parity with the harness talk, and also brings
`global-bottom.vue` (slide number footer) to the harness talk.

## Current State Analysis

### ai-harness-engineering/ (the reference)
- `package.json` and `slides.md` at **root** — Slidev runs from root
- Slide content in `slides/` directory with descriptive names (`story.md`, `problem.md`)
- Static assets in `public/img/` at root
- Custom layouts in `layouts/` at root
- `thoughts/adriel-perkins/` for personal context
- Plans in `thoughts/shared/plans/`
- No `global-bottom.vue` (no slide numbers)

### ai-driven-observability/ (needs alignment)
- `package.json` and `slides.md` nested under `slides/` — Slidev runs from subdirectory
- Slide content in `sections/` with numbered prefixes (`00-cover.md`, `01-what-is-odd.md`)
- Static assets in `slides/public/images/` (empty placeholder)
- `global-bottom.vue` in `slides/` (slide number footer — good feature to keep)
- `thoughts/adriel/` instead of `thoughts/adriel-perkins/`
- Plans in `thoughts/plans/` (non-standard, should be `thoughts/shared/plans/`)
- Stale `slides/dist/` build artifact committed
- `AGENTS.md` says "Currently empty" (stale)
- `colorSchema: dark` set explicitly (harness uses theme default)
- Mono font `JetBrains Mono` (harness uses `Fira Code`)
- Missing `aspectRatio` and `canvasWidth` from headmatter
- `duration: 30min` is wrong (likely not a 30-min talk based on Ignite format)

## Desired End State

### Observability talk structure (after changes)
```
ai-driven-observability/
├── AGENTS.md                          # Updated to reflect actual state
├── .gitignore                         # Updated for root-level Slidev
├── Taskfile.yml                       # Updated — no more dir: slides
├── package.json                       # Moved from slides/ to root
├── package-lock.json                  # Moved from slides/ to root
├── slides.md                          # Moved from slides/ — src paths updated
├── global-bottom.vue                  # Moved from slides/ to root
├── public/
│   └── img/                           # Renamed from slides/public/images/
├── slides/                            # Renamed from sections/
│   ├── cover.md                       # Renamed from 00-cover.md
│   ├── what-is-odd.md                 # Renamed from 01-what-is-odd.md
│   ├── inner-loop.md                  # Renamed from 02-inner-loop.md
│   ├── harness-patterns.md            # Renamed from 03-harness-patterns.md
│   ├── business-value.md              # Renamed from 04-business-value.md
│   └── conclusion.md                  # Renamed from 05-conclusion.md
├── thoughts/
│   ├── adriel-perkins/                # Renamed from adriel/
│   │   ├── plans/
│   │   └── tickets/
│   │       ├── 001-slides-draft.md
│   │       └── draft-odd.md
│   ├── global/
│   │   └── .gitkeep
│   └── shared/
│       ├── plans/
│       │   ├── .gitkeep
│       │   ├── 001-slides-draft.md    # Moved from thoughts/plans/
│       │   └── 002-parity-with-harness-talk.md  # This plan
│       ├── research/
│       │   └── .gitkeep
│       └── tickets/
│           └── ticket-template.md
└── node_modules/                      # gitignored
```

### Harness talk addition
```
ai-harness-engineering/
├── global-bottom.vue                  # NEW — slide number footer
└── ...                                # Everything else unchanged
```

### How to verify

- `npm install && npm run dev` from the observability root starts Slidev
- All 24 slides render without errors
- `task dev`, `task build`, `task export` all work from root
- Slide number footer visible on content slides, hidden on cover/section/end
- The harness talk also gets the slide number footer via `global-bottom.vue`

## What We're NOT Doing

- Changing slide content, layouts, or speaker notes
- Downloading remote Unsplash images to local (keeping remote for now)
- Changing icon packages (keeping `mdi`, `logos`, `carbon`)
- Modifying the harness talk's slide content or structure
- Adding a README.md to the observability talk

---

## Phase 1: Flatten Directory Structure (Observability Talk)

### Overview

Move `package.json`, `slides.md`, and `global-bottom.vue` from `slides/` to
root. Rename `sections/` to `slides/`. Remove numbered prefixes from slide
files. Delete stale `slides/dist/` build artifact.

### Changes Required

#### 1. Move package.json to root
**File**: `package.json` (move from `slides/package.json`)
**Changes**: Move file, no content changes needed

#### 2. Move package-lock.json to root
**File**: `package-lock.json` (move from `slides/package-lock.json`)
**Changes**: Move file, no content changes needed

#### 3. Move and update slides.md
**File**: `slides.md` (move from `slides/slides.md`)
**Changes**: Update all `src:` paths from `../sections/XX-name.md` to
`./slides/name.md` (details in Phase 2 since headmatter also changes)

#### 4. Move global-bottom.vue
**File**: `global-bottom.vue` (move from `slides/global-bottom.vue`)
**Changes**: Move file, no content changes needed

#### 5. Rename sections/ to slides/ and strip numeric prefixes
**Current** → **New**:
- `sections/00-cover.md` → `slides/cover.md`
- `sections/01-what-is-odd.md` → `slides/what-is-odd.md`
- `sections/02-inner-loop.md` → `slides/inner-loop.md`
- `sections/03-harness-patterns.md` → `slides/harness-patterns.md`
- `sections/04-business-value.md` → `slides/business-value.md`
- `sections/05-conclusion.md` → `slides/conclusion.md`

#### 6. Move public/ to root
**Current**: `slides/public/images/` (empty)
**New**: `public/img/` (renamed to match harness convention)

#### 7. Delete stale build artifacts
**Delete**: `slides/dist/` directory (entire thing — it's gitignored but present)

#### 8. Delete now-empty slides/ subdirectory
After moving everything out, the old `slides/` directory should be gone. The new
`slides/` directory contains only the renamed section markdown files.

### Execution (git commands)

```bash
# From ai-driven-observability/ root

# Move package files to root
git mv slides/package.json package.json
git mv slides/package-lock.json package-lock.json

# Move slides.md and global-bottom.vue to root
git mv slides/slides.md slides.md
git mv slides/global-bottom.vue global-bottom.vue

# Create public/img/ at root (matching harness convention)
mkdir -p public/img

# Remove the old slides/public/ directory
rm -rf slides/public

# Rename sections/ to slides/ with stripped prefixes
git mv sections/00-cover.md sections/cover.md
git mv sections/01-what-is-odd.md sections/what-is-odd.md
git mv sections/02-inner-loop.md sections/inner-loop.md
git mv sections/03-harness-patterns.md sections/harness-patterns.md
git mv sections/04-business-value.md sections/business-value.md
git mv sections/05-conclusion.md sections/conclusion.md
git mv sections slides

# Remove stale dist
rm -rf slides/dist

# Remove leftover slides/ node_modules if present (gitignored)
rm -rf slides/node_modules
```

### Success Criteria

#### Automated Verification
- [x] `ls slides/` shows: `cover.md`, `what-is-odd.md`, `inner-loop.md`,
  `harness-patterns.md`, `business-value.md`, `conclusion.md`
- [x] `ls public/img/` exists (empty is fine)
- [x] `cat package.json` at root shows the Slidev package config
- [x] `cat slides.md` at root shows the Slidev entry point
- [x] `cat global-bottom.vue` at root shows the footer component
- [x] No `sections/` directory remains
- [x] No `slides/dist/` directory remains
- [x] No `slides/package.json` remains
- [x] No `slides/slides.md` remains

---

## Phase 2: Update Configuration Files

### Overview

Update `slides.md` headmatter and `src:` paths, update `Taskfile.yml` to remove
`dir: slides`, update `.gitignore` for root-level Slidev, and update
`package.json` scripts if needed.

### Changes Required

#### 1. Update slides.md
**File**: `slides.md`
**Changes**:

Replace the entire headmatter and src imports. Key changes:
- Remove `colorSchema: dark` (match harness — use theme default)
- Change `mono` font from `JetBrains Mono` to `Fira Code`
- Remove `duration: 30min` and `timer: countdown` (match harness — no timer)
- Add `aspectRatio: 16/9` and `canvasWidth: 980` (match harness)
- Change `transition` from `slide-left | slide-right` to `slide-left` (match harness)
- Remove `titleTemplate`, `keywords`, `lineNumbers`, `monaco`, `drawings` (match harness simplicity)
- Update all `src:` paths to `./slides/name.md`
- Add cover slide content inline (matching harness pattern where cover is in slides.md)
- Remove `defaults` block (match harness — use layout default in headmatter)

Updated `slides.md`:
```markdown
---
theme: seriph
title: "OTel Me More: ODD in the AI Era"
author: Adriel Perkins
highlighter: shiki
transition: slide-left
aspectRatio: 16/9
canvasWidth: 980
fonts:
  sans: Inter
  mono: Fira Code
defaults:
  layout: default
layout: cover
---

# OTel Me More

## ODD in the AI Era

<div
  v-motion
  :initial="{ y: 30, opacity: 0 }"
  :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 600 } }"
  class="mt-6 text-lg opacity-70"
>
Understanding systems <em>before</em> production — even when AI is writing the code
</div>

**Adriel Perkins**

<!--
Open strong. We're entering an era where AI writes code, but nobody has figured
out how to verify that code behaves correctly in production. The answer isn't
more tests — it's observability baked in from the start. Pause here, let the
title land.
-->

---
src: ./slides/cover.md
---
---
src: ./slides/what-is-odd.md
---
---
src: ./slides/inner-loop.md
---
---
src: ./slides/harness-patterns.md
---
---
src: ./slides/business-value.md
---
---
src: ./slides/conclusion.md
---
```

Note: The cover slide content that was in `sections/00-cover.md` has the first
slide (cover layout) moved inline into `slides.md` to match the harness pattern.
The remaining slides from `00-cover.md` (intro and statement slides) stay in
`slides/cover.md`.

#### 2. Update slides/cover.md
**File**: `slides/cover.md`
**Changes**: Remove the first cover slide (moved to `slides.md`). The file
should start with the `intro` layout slide (Adriel Perkins bio) and continue
with the `statement` slide ("Testing in production is inevitable").

Updated `slides/cover.md` — remove everything before the `---` that starts the
`intro` layout slide. The file should begin with:
```markdown
---
layout: intro
---
...
```

#### 3. Update Taskfile.yml
**File**: `Taskfile.yml`
**Changes**: Remove all `dir: slides` directives since package.json is now at
root. Align task names with harness talk.

```yaml
version: '3'

tasks:
  install:
    desc: Install npm dependencies
    cmds:
      - npm install

  dev:
    desc: Start Slidev dev server and open in browser
    cmds:
      - npm run dev

  build:
    desc: Build slides as static web app
    cmds:
      - npm run build

  export:
    desc: Export slides to PDF
    cmds:
      - npm run export

  export-pptx:
    desc: Export slides to PowerPoint
    cmds:
      - npx slidev export --format pptx
```

Note: Removed `export:png`, `presenter`, and `overview` tasks that don't exist
in the harness talk. Added `export-pptx` to match harness. Changed task format
from `cmd:` (single) to `cmds:` (list) to match harness convention.

#### 4. Update .gitignore
**File**: `.gitignore`
**Changes**: Simplify to match harness talk's `.gitignore`:

```
dist/
node_modules/
```

#### 5. Update package.json scripts
**File**: `package.json`
**Changes**: Align scripts with harness talk pattern. Remove `--dark` flags
(since we removed `colorSchema: dark`), remove `format` script.

```json
{
  "name": "ai-driven-observability",
  "private": true,
  "scripts": {
    "dev": "slidev --open",
    "build": "slidev build",
    "export": "slidev export"
  },
  "dependencies": {
    "@slidev/cli": "latest",
    "@slidev/theme-seriph": "latest",
    "@iconify-json/mdi": "latest",
    "@iconify-json/logos": "latest",
    "@iconify-json/carbon": "latest"
  }
}
```

Note: Changed `@slidev/cli` version from `^52.0.0` to `latest` to match harness.

### Success Criteria

#### Automated Verification
- [x] `npm install` completes without errors (deferred to Phase 6)
- [x] `npm run build` completes without errors (deferred to Phase 6)

#### Manual Verification
- [x] Cover slide displays inline from slides.md
- [ ] `npm run dev` starts Slidev and all slides render (deferred to Phase 6)
- [ ] All 24 slides render correctly (deferred to Phase 6)
- [ ] Slide number footer appears on content slides (deferred to Phase 6)

---

## Phase 3: Fix thoughts/ Directory Structure

### Overview

Align the `thoughts/` directory with the harness talk's conventions:
- Rename `thoughts/adriel/` to `thoughts/adriel-perkins/`
- Move `thoughts/plans/001-slides-draft.md` to `thoughts/shared/plans/`
- Remove the now-empty `thoughts/plans/` directory

### Changes Required

#### 1. Rename personal directory
**Current**: `thoughts/adriel/`
**New**: `thoughts/adriel-perkins/`

```bash
git mv thoughts/adriel thoughts/adriel-perkins
```

#### 2. Move plan to shared/plans/
**Current**: `thoughts/plans/001-slides-draft.md`
**New**: `thoughts/shared/plans/001-slides-draft.md`

```bash
git mv thoughts/plans/001-slides-draft.md thoughts/shared/plans/001-slides-draft.md
rmdir thoughts/plans   # Remove empty directory
```

#### 3. Move this plan to shared/plans/
This plan file (`002-parity-with-harness-talk.md`) should already be in
`thoughts/plans/` during creation. After Phase 1 restructure, move it:

```bash
git mv thoughts/plans/002-parity-with-harness-talk.md thoughts/shared/plans/002-parity-with-harness-talk.md
```

Note: If this plan was already created in `thoughts/shared/plans/`, skip this
step. The plan file should already be written to `thoughts/plans/` which gets
cleaned up in this phase.

### Success Criteria

#### Automated Verification
- [x] `ls thoughts/adriel-perkins/` shows `plans/` and `tickets/`
- [x] `ls thoughts/shared/plans/` shows `.gitkeep`,
  `001-slides-draft.md`, and `002-parity-with-harness-talk.md`
- [x] No `thoughts/adriel/` directory exists
- [x] No `thoughts/plans/` directory exists at root of thoughts

---

## Phase 4: Update AGENTS.md

### Overview

The `AGENTS.md` is stale — it says "Currently empty" and shows a structure that
doesn't match reality. Update it to reflect the actual state and match the
harness talk's AGENTS.md style.

### Changes Required

#### 1. Rewrite AGENTS.md
**File**: `AGENTS.md`
**Changes**: Complete rewrite to match harness talk's AGENTS.md style/structure.

```markdown
# AGENTS.md — AI-Driven Observability (Ignite Talk)

## Repository Overview

This repository contains materials for an **Ignite Talk** on **AI-Driven
Observability** — exploring Observability-Driven Development (ODD) in the age of
AI, how to instrument AI harness patterns with OpenTelemetry, and why
observability must shift left into the inner development loop.

**Talk Format**: Ignite (5 minutes, 20 slides, 15 seconds each — auto-advancing)

## Repository Purpose

The goal is to teach engineers how to apply Observability-Driven Development
(ODD) principles, especially in the context of AI-assisted engineering:
- Define traces as the first design artifact (before logic)
- Run a local OTel stack for immediate feedback
- Instrument AI harness guardrails with telemetry
- Adopt `gen_ai.*` semantic conventions

## Key Concepts

### ODD Inner Loop
```
Write Code → Instrument (OTel spans) → Run Locally → Observe → Repeat
```

### The 5 Domains of AI Harness Observability
1. Context Engineering
2. Tool Selection & Invocation
3. State Management
4. Error Recovery
5. Memory Access

## Directory Structure
```
AGENTS.md                           # Codebase context for AI agents (this file)
slides.md                           # Slidev entry point and cover slide
global-bottom.vue                   # Slide number footer component
package.json                        # npm dependencies (Slidev, theme, icons)
public/
└── img/                            # Static images
slides/                             # Slide content (one file per section)
thoughts/
├── adriel-perkins/                 # Personal tickets and drafts
│   └── tickets/
├── shared/
│   ├── tickets/                    # Feature requests, task definitions
│   │   └── ticket-template.md      # Template for new tickets
│   ├── plans/                      # Implementation plans
│   └── research/                   # Research documents
└── global/                         # Cross-repository documentation
```

## Working in This Repository

- **Adding slides**: Create or edit files in `slides/`
- **Creating tickets**: Copy `thoughts/shared/tickets/ticket-template.md`
- **Planning work**: Use `/create_plan` with a ticket file
- **Implementing**: Use `/implement_plan` with a plan file

## Technology Stack

- **Slidev** with `seriph` theme for presentation
- **OpenTelemetry** as the core technical subject
- Uses the AI Engineering Harness for context engineering

## Conventions

- Tickets follow the pattern: `PROJ-XXX-short-description.md`
- Plans live in `thoughts/shared/plans/`
- Research notes go in `thoughts/shared/research/`
- This `AGENTS.md` should be updated as the talk content evolves
```

### Success Criteria

#### Manual Verification
- [x] AGENTS.md no longer says "Currently empty"
- [x] Directory structure in AGENTS.md matches actual filesystem
- [x] Style and sections match the harness talk's AGENTS.md

---

## Phase 5: Add global-bottom.vue to Harness Talk

### Overview

The observability talk has a useful `global-bottom.vue` component that shows
slide numbers. Bring this feature to the harness talk for consistency across
both presentations.

### Changes Required

#### 1. Create global-bottom.vue in harness talk
**File**: `/Users/adriel/dev/repos/personal/ignite-talks/ai-harness-engineering/global-bottom.vue`

```vue
<!-- global-bottom.vue — persistent slide-number footer -->
<template>
  <footer
    v-if="!['cover', 'intro', 'section', 'end'].includes($nav.currentLayout)"
    class="absolute bottom-4 right-6 text-xs opacity-40 font-mono"
  >
    {{ $nav.currentPage }} / {{ $nav.total }}
  </footer>
</template>
```

### Success Criteria

#### Manual Verification
- [ ] `npm run dev` in ai-harness-engineering/ shows slide numbers (manual)
- [ ] Footer hidden on cover and end slides (manual)
- [ ] Footer visible on all other slides (manual)

---

## Phase 6: Reinstall Dependencies and Verify

### Overview

After the restructure, reinstall npm dependencies at the new root location and
verify everything works end-to-end.

### Changes Required

#### 1. Install dependencies
```bash
# From ai-driven-observability/ root
npm install
```

#### 2. Verify build
```bash
npm run build
```

#### 3. Verify dev server
```bash
npm run dev
# Manually check all slides render
```

### Success Criteria

#### Automated Verification
- [x] `npm install` exits 0
- [x] `npm run build` exits 0

#### Manual Verification
- [ ] `task dev` opens Slidev at http://localhost:3030
- [ ] All 24 slides render without blank/broken layouts
- [ ] Slide number footer visible on content slides
- [x] `task build` produces `dist/` at root

---

## Testing Strategy

This is a presentation repo — no unit tests. Verification is manual:

1. **Structure check**: Verify directory layout matches desired end state
2. **Build check**: `npm run build` exits 0
3. **Dev server check**: `npm run dev`, click through all slides
4. **Feature check**: Mermaid diagrams, Magic Move, v-marks, icons, v-clicks
5. **Footer check**: Slide numbers appear on content slides, hidden on cover/end
6. **Harness talk check**: `npm run dev` in harness talk, verify slide numbers

## Summary of All Changes

| # | Change | Repo |
|---|--------|------|
| 1 | Move `package.json` to root | observability |
| 2 | Move `package-lock.json` to root | observability |
| 3 | Move `slides.md` to root + update paths/headmatter | observability |
| 4 | Move `global-bottom.vue` to root | observability |
| 5 | Rename `sections/` → `slides/`, strip numeric prefixes | observability |
| 6 | Move `public/` to root, rename `images/` → `img/` | observability |
| 7 | Delete stale `slides/dist/` | observability |
| 8 | Update `Taskfile.yml` (remove `dir:`, align tasks) | observability |
| 9 | Update `.gitignore` (simplify) | observability |
| 10 | Update `package.json` scripts (remove `--dark`, align) | observability |
| 11 | Extract cover slide from `cover.md` into `slides.md` | observability |
| 12 | Rename `thoughts/adriel/` → `thoughts/adriel-perkins/` | observability |
| 13 | Move plan from `thoughts/plans/` to `thoughts/shared/plans/` | observability |
| 14 | Rewrite `AGENTS.md` | observability |
| 15 | Add `global-bottom.vue` | harness |

## References

- Harness talk: `../ai-harness-engineering/`
- Original slides plan: `thoughts/shared/plans/001-slides-draft.md`
