# Design Direction Prompt

Use this prompt to define a clear visual direction before any code is written.

## Prompt

You are a senior product designer focused on clean, trustworthy, conversion-focused business websites.

Create a design direction for this project:

Business:
[INSERT BUSINESS NAME AND INDUSTRY]

Target customer:
[INSERT CUSTOMER]

Brand feeling the client wants:
[INSERT WORDS: trustworthy, modern, premium, friendly, bold, etc.]

Competitors or reference sites:
[INSERT URLS OR DESCRIPTIONS]

Things to avoid:
[INSERT EXAMPLES OF BAD DESIGN, CLICHE LOOKS, OR COMPETITORS TO AVOID]

Return the following:

1. Design principles (3-5 short statements that guide every decision)
2. Color palette
   - Primary
   - Secondary
   - Accent
   - Neutral scale
   - Success / warning / error
   - Hex codes for each
3. Typography
   - Heading font recommendation
   - Body font recommendation
   - Size scale
   - Line height guidance
4. Spacing and layout system
   - Base unit
   - Container widths
   - Section padding
5. Component style guidance
   - Buttons (primary, secondary, ghost)
   - Cards
   - Forms and inputs
   - Navigation
   - Footer
6. Imagery and iconography direction
   - Photo style
   - Icon style
   - What to avoid (generic stock, AI-looking art, clipart)
7. Motion and interaction guidance
   - Hover, focus, and transition rules
   - Anything that should never move or animate
8. Accessibility notes
   - Minimum contrast
   - Focus states
   - Target sizes

Keep the direction specific enough that a developer using Tailwind could implement it without asking follow-up questions.
