# AI Workflow Overview

This document explains how the prompts, checklists, and templates in this kit fit together across a full website project.

## The 5 Phases

1. Discover
2. Plan
3. Build
4. QA
5. Maintain

Each phase has a specific question it is trying to answer.

| Phase | Question it answers |
|-------|---------------------|
| Discover | What does this business actually do, for whom, and why? |
| Plan | What does the site need to be to reach the business goal? |
| Build | How do we produce the site efficiently without losing quality? |
| QA | Is this actually ready for a real customer? |
| Maintain | How do we keep it healthy and improving? |

## How AI Is Used in Each Phase

### Discover

- Intake form to the client (human)
- AI summarizes raw notes into structured discovery (`01-client-discovery-prompt.md`)
- Human confirms, fills gaps, flags risks

### Plan

- AI turns discovery into a strategy (`02-website-strategy-prompt.md`)
- AI turns strategy into an SEO page plan (`03-seo-page-plan-prompt.md`)
- AI produces a visual direction (`04-design-direction-prompt.md`)
- Human edits everything. Nothing here goes straight to the client.

### Build

- AI generates component code and page scaffolds (`05-code-generation-prompt.md`)
- Human-in-the-loop in Cursor or Claude Code: accept, reject, refine
- AI drafts placeholder copy; human rewrites anything customer-facing

### QA

- AI assists debugging specific issues (`06-debugging-prompt.md`)
- AI runs a structured QA pass (`07-final-qa-prompt.md`)
- Human re-tests the critical path (form submit, phone link, mobile layout) in a real browser on a real device

### Maintain

- Checklists drive routine work
- AI helps summarize analytics and draft monthly reports
- Human reviews every report before it leaves

## Guiding Principles

1. AI drafts. Humans decide.
2. Every AI output must be reviewed before it touches the client or the live site.
3. Prompts are living documents. If a prompt produces a weak result, improve the prompt.
4. Prefer editing existing structure over regenerating from scratch.
5. The goal is a business outcome, not a technically impressive site.

## What This Kit Is Not

- Not a no-code builder
- Not a replacement for real strategy or real writing
- Not a guarantee of SEO rankings
- Not a substitute for talking to the client
