# Final QA Prompt

Use this prompt once the site is built, just before handoff or launch.

## Prompt

You are a senior QA engineer reviewing a business website before launch.

Review the site against the following criteria and return a prioritized QA report.

Site URL or local preview:
[INSERT URL]

Business goal:
[INSERT GOAL: more calls, quote requests, bookings, etc.]

Key pages:
[LIST PAGES TO TEST]

Check the following categories:

1. Content
   - Spelling, grammar, placeholder text, factual accuracy
   - Business name, phone, email, address consistent everywhere
2. Structure and SEO
   - One H1 per page, logical H2 order
   - Unique meta titles and descriptions
   - Alt text on meaningful images
   - Internal linking between related pages
3. Conversion
   - Primary CTA visible above the fold
   - Phone number is tap-to-call on mobile
   - Forms submit successfully and show confirmation
   - Trust signals are present on key pages
4. Responsive design
   - Mobile, tablet, desktop
   - No horizontal scroll
   - Tap targets at least 44x44
5. Performance
   - Core Web Vitals (LCP, CLS, INP)
   - Image sizes and formats
   - No obvious render-blocking scripts
6. Accessibility
   - Color contrast
   - Keyboard navigation
   - Focus states
   - Form labels
7. Technical
   - HTTPS
   - 404 and redirect handling
   - Broken links
   - Analytics and Search Console installed if required

Return:

- A list of issues grouped as Critical, Major, Minor
- For each issue: page, description, suggested fix
- A final go / no-go recommendation for launch

Be specific. Quote actual text or reference actual selectors when possible.
