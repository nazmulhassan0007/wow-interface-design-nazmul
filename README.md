# wow-interface-design-nazmul

A Claude agent skill for designing premium, editorial web sections and pages. Built from Nazmul's Design Collection (Figma, ~50 page types) and the Hugeicons pack.

## What it covers
- Section patterns: Hero, Bento, Features, Pricing, Navigation, Footer, Testimonial, Stats, FAQ, CTA, Blog, Portfolio, Team, Career, Changelog, Shop, Car, Property and their detail pages
- Typography, color, spacing, radius and shadow strictly in Tailwind CSS tokens (`references/tailwind.md`)
- Icons: Hugeicons (3,549 icons, name to Figma node index in `references/icon-index.md`)

## Structure
```
SKILL.md                 router + workflow
references/
  foundations.md         layout rhythm, components, copy, pre-flight checklist
  tailwind.md            mandatory Tailwind rules
  icons.md, icon-index.md
  hero.md, features-bento.md, pricing.md, navigation-footer.md,
  social-proof-conversion.md, content-pages.md, commerce-listings.md
  figma-index.md         Figma page/node ids and coverage log
```

## Install
Copy this folder into your skills directory (e.g. `~/.claude/skills/wow-interface-design-nazmul`) or add it via skills.sh.

## Notes
Patterns are extracted from reference screenshots, not copied components. At least one section of every page type was reviewed; see the coverage log in `references/figma-index.md`. Live lookups need the Figma MCP.

Author: Md. Nazmul Hassan (naz)
