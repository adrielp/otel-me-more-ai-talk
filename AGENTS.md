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
