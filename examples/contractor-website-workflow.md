# Example Workflow: Contractor Website

An end-to-end example of how the kit is used for a small contractor business. Names and details are illustrative.

## The Client

- Name: Redline Roofing
- Type: Residential roofing contractor
- Service area: Greater Phoenix metro
- Team size: 6
- Primary goal: More quote requests from homeowners

## Phase 1: Discovery

**Tools used:** `prompts/01-client-discovery-prompt.md`, `checklists/client-intake-checklist.md`, `templates/client-intake-form.md`

Findings:

- Most profitable service: full roof replacement
- Most requested service: leak repairs (low margin, high volume)
- Main objection: homeowners worried about cost and being oversold
- Current site: 2016 WordPress site, slow on mobile, no quote form
- Competitors rank higher on "roof replacement phoenix"

Unanswered from intake that were confirmed later: exact service radius, insurance claim support process, whether they want to capture emergency calls separately.

## Phase 2: Strategy

**Tools used:** `prompts/02-website-strategy-prompt.md`, `prompts/03-seo-page-plan-prompt.md`

Output:

- Homepage hero focused on replacement (higher margin), with a clear secondary path for repairs
- Service pages for roof replacement, repair, inspection, storm damage, insurance claims
- Location pages for Phoenix, Scottsdale, Tempe, Mesa, Chandler
- Primary CTA: "Get a free roof inspection"
- Secondary CTA: "Call now" with tap-to-call on mobile
- SEO targets focused on long-tail local queries ("roof replacement scottsdale", "storm damage repair tempe")
- Trust sections: insurance-approved, local since [year], real project photos, Google reviews pulled in

## Phase 3: Design Direction

**Tools used:** `prompts/04-design-direction-prompt.md`

Output:

- Principles: trustworthy, local, no-stock-photo feel, easy to scan on a phone in a driveway
- Palette: deep red primary, charcoal secondary, warm neutrals
- Typography: serif headings for trust, clean sans-serif body
- Photo direction: actual crew, actual trucks, actual Phoenix-area homes
- Avoid: generic hard-hat stock photos, "handshake" clichés

## Phase 4: Build

**Tools used:** `prompts/05-code-generation-prompt.md`, Cursor, Claude Code

- Stack: Next.js App Router, TypeScript, Tailwind
- Shared components: Hero, ServiceCard, TrustBar, QuoteForm, ReviewSlider, FAQ, Footer
- Quote form posts to an email handler and a spreadsheet
- LocalBusiness and Service schema on relevant pages

## Phase 5: QA

**Tools used:** `prompts/06-debugging-prompt.md`, `prompts/07-final-qa-prompt.md`, `checklists/website-audit-checklist.md`, `checklists/launch-checklist.md`

Issues caught before launch:

- Phone number in footer did not match Google Business Profile
- Quote form had no success state on mobile
- LCP was hit by an unoptimized hero image
- Two service pages shared the same meta title

## Phase 6: Launch and Maintenance

**Tools used:** `checklists/maintenance-checklist.md`, `templates/monthly-maintenance-report.md`

Ongoing plan:

- Monthly report covering traffic, leads, and Google Business Profile insights
- Quarterly content additions: storm season guide, insurance claim walkthrough, neighborhood case studies
- Annual full SEO and accessibility audit

## Outcome

A focused 8-page site plus 5 location pages, built in roughly three weeks of calendar time, with a clear handoff document and a maintenance plan the client actually understands.
