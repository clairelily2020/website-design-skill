# Website Design Skill

A Codex / Claude-style skill for designing websites and web UI with stronger visual judgment.

This skill is built for one specific problem: AI-generated frontend design often collapses into the same safe pattern. Centered hero, Inter or Roboto, white background, purple-blue gradients, rounded cards, vague SaaS copy, icon grids, and no real product signal.

`website-design` gives the agent a stricter design workflow. It pushes the agent to choose a clear aesthetic direction, use real references when useful, turn taste into concrete frontend decisions, and check the work before handing it back.

## What It Can Do

Use this skill for:

- Landing pages
- Product pages
- SaaS websites
- Dashboards
- Pricing pages
- Documentation pages
- Auth and onboarding screens
- UI style direction
- Design system direction
- Color, typography, layout, and component guidance
- Google Stitch prompt generation
- Lazyweb reference research
- Removing generic AI-looking frontend patterns

It can output:

- A concise visual direction
- Design tokens with colors, typography, spacing, radius, border, and shadow rules
- Layout and composition guidance
- Reference analysis from real product screenshots
- A Stitch-ready design prompt
- Frontend implementation guidance for React, Tailwind, shadcn/ui, or plain HTML/CSS
- Pre-delivery design self-checks

## Main Idea

The skill treats website design as direction first, components second.

Before suggesting colors or writing code, it asks the agent to decide:

- Who is this for?
- What job does the page need to do?
- What should the page feel like?
- What is the one visual thing people should remember?
- What constraints matter more than decoration?

That keeps the output from drifting into generic "modern SaaS" design.

## Design Workflow

### 1. Read the Context

The agent should avoid asking a long intake form by default. It only asks for missing information if the answer would change the design.

The skill guides the agent to identify:

- Product type
- Audience
- Page type
- User goal
- Brand or technical constraints
- Whether the user wants a design direction, a Stitch design, or working frontend code

### 2. Choose an Aesthetic Direction

The agent must pick a concrete direction, not vague labels like `modern`, `clean`, or `premium`.

Examples:

- Quiet enterprise command center
- Editorial B2B landing page
- Dense sales operations workspace
- Raw developer tool
- Warm boutique product page
- Investor-grade research report

The direction must translate into actual frontend choices.

### 3. Use References Carefully

When reference research is needed, the skill uses Lazyweb to search real product screenshots.

It does not tell the agent to copy a look. It tells the agent to extract useful decisions:

- Information density
- Navigation structure
- Typography ratio
- Hero composition
- Product screenshot treatment
- Table or dashboard layout
- Button and form behavior
- Mobile constraints

Reference analysis should say what to borrow and what not to borrow.

### 4. Build a Visual System

The skill makes the agent cover six design axes:

- Typography
- Color
- Composition
- Background and material
- Motion
- Components

This prevents shallow answers that only provide a color palette.

## What Makes It Different

### It avoids default AI frontend taste

The skill explicitly warns against:

- Inter / Roboto / Arial as unconscious defaults
- White hero plus purple-blue gradient
- Big centered headline, subhead, two buttons, three feature cards
- Cards inside cards
- Abstract blobs, orbs, and bokeh backgrounds
- Decoration with no product meaning
- Fake product screenshots
- One-hue palettes
- Icon grids with no proof

### It forces a point of view

The skill tells the agent to make design choices with intent. A minimal page should be precise, not empty. A dense product UI should be scan-friendly, not crowded. A brand page should show the product or object early, not hide behind generic marketing copy.

### It turns taste into implementation details

The skill does not stop at mood words. It asks for:

- Font families and weight logic
- Hex colors by role
- Layout skeleton
- Component density
- Spacing rules
- Radius and border rules
- Motion rules
- Image or material treatment

### It supports both design and build work

For design-only tasks, it can produce direction, tokens, and prompts.

For frontend tasks, it can guide implementation in an existing codebase or artifact. It also includes guardrails for shadcn/ui so the agent uses it as a component base, not as the final visual style.

## Output Examples

### Design Direction

```markdown
Direction: Investor-grade event intelligence report

Why:
The page sells trust and focus, not excitement. It should feel like a useful research artifact a GTM team would actually open before a trade show.

Visual system:
- Typography: Fraunces for large editorial headings, IBM Plex Sans for body, IBM Plex Mono for report labels and scores.
- Color: warm paper background, black ink, deep green action color, rust signal tags.
- Layout: split hero with offer copy on the left and report preview on the right.
- Material: subtle paper grid, table lines, report-style panels.
- Motion: small reveal only. No decorative animation.

Anti-AI handling:
- No purple gradient.
- No floating SaaS cards.
- No icon grid.
```

### Design Tokens

```markdown
| Role | Value | Use |
| --- | --- | --- |
| Background | #F4F1EA | page background |
| Surface | #FFFDF8 | report panels |
| Text | #171717 | headings and body |
| Muted | #6B665E | helper text |
| Action | #1F4D3A | CTA and active states |
| Accent | #C46A2B | signal tags |
```

### Stitch Prompt

```markdown
Create a landing page for a B2B service called Pipeline Packs.

Design direction:
Investor-grade pre-show research report. Calm, precise, and useful.

Audience and job:
B2B sales and partnerships teams preparing trade show outreach before an event.

Visual system:
- Typography: editorial serif display heading, restrained sans body, mono report labels.
- Palette: warm paper, ink black, deep green action, rust signal accent.
- Layout: split hero, report preview as the main visual, concise sections below.
- Components: form fields, report table, account shortlist, FAQ.

Avoid:
- generic SaaS hero
- purple-blue gradient
- floating cards
- card-inside-card layout
- decorative blobs
```

## Files

- `SKILL.md` contains the skill instructions.
- `README.md` explains the skill for people browsing the repo.

## Installation

Copy this folder into your local skills directory.

For example:

```bash
cp -R website-design-skill ~/.agents/skills/website-design
```

Use the path that matches your own agent setup.

## Notes

This skill assumes the agent may have access to Lazyweb and Google Stitch tools. If those tools are not available, the design workflow still works as a standalone design direction and frontend guidance skill.
