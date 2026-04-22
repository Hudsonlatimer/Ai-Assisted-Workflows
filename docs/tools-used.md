# Tools Used

This kit is tool-agnostic in principle, but the workflow has been refined around a specific stack. Substitutes are listed where reasonable.

## AI Assistants

### Cursor

Used for most hands-on development. Strong at editing existing files, refactoring, and staying grounded in the actual codebase.

### Claude Code

Used for larger multi-file changes, deeper debugging, and longer-form planning tasks. Also used to run this kit's prompts against real client material.

### ChatGPT

Used for quick brainstorming, writing draft copy, and checking a second opinion on strategy or SEO questions.

## Development Stack

### Next.js (App Router)

Default framework for most projects. Good SEO defaults, straightforward routing, strong ecosystem.

### TypeScript

Default for anything beyond the smallest landing page. Worth the overhead on any project that will be maintained.

### Tailwind CSS

Default styling approach. Pairs well with AI-generated code because class-based styling is easier for an AI to reason about than bespoke CSS architectures.

### React Server Components

Used for content-heavy marketing pages where fetching data server-side simplifies SEO and performance.

## Hosting and Deployment

### Vercel

Default host for Next.js projects. Preview deploys per branch are useful for client review.

### Netlify

Used when a project is a static export, or when the client already has a Netlify workflow.

## SEO and Analytics

### Google Search Console

Monitor indexing, impressions, clicks, and technical issues. Required for any site expected to rank.

### Google Analytics 4

Traffic and behavior tracking. Goals and events configured per project.

### Google Business Profile

Core of any local SEO effort. Owned by the client, managed in collaboration.

### PageSpeed Insights / Lighthouse

Performance and accessibility checks.

## Content and Assets

### Figma

Used for quick visual direction, rarely for full pixel-perfect design. Works best when paired with the design direction prompt.

### TinyPNG / Squoosh

Image compression before upload.

## Version Control

### Git + GitHub

Required for every project. Client-facing branches and preview deploys are wired together through Vercel or Netlify.

## Optional / Situational

- Sanity, Contentful, or Payload for CMS-backed sites
- Resend or Postmark for form email delivery
- Plausible or Fathom when a client wants analytics without Google
- Sentry for error tracking on production
