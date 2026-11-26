---
name: "wow-interface-design-nazmul"
description: "Section-level web design skill built from Nazmul's Design Collection (Figma, ~50 page types: Hero, Bento, Pricing, Navigation, Footer, FAQ, Testimonial, Stats, CTA, Feature, Blog, Portfolio, Shop, Team, Changelog, Career, Integration, Contact, 404 and more). Use when designing, redesigning or reviewing any landing-page section or content page and the result must look premium, editorial and non-templated. Also trigger on Bangla requests like 'section ta sundor koro', 'hero banao', 'pricing section design koro'."
---

# wow-interface-design-nazmul

Source: Nazmul's Design Collection Figma file (FQTJMWzWFTHcSFfIOFsBVt). It is a curated set of reference screenshots (framify.design, GrayBlocks, 21st.dev, Pagifye), 1440px wide, ~50 pages. These files are patterns, not copyable components: extract structure, rhythm and hierarchy, never reproduce a design 1:1.

## How to use
1. Identify the section/page type(s) in the request.
2. Read `references/foundations.md` and `references/tailwind.md` always, then the matching file below. Typography, color, spacing, radius and shadow MUST follow Tailwind CSS rules (default scale, no arbitrary values) in every output, including Figma and plain CSS.
3. Pick ONE composition per section (do not mix). Vary composition between sections on the same page.
4. Run the checklist at the end of foundations.md before delivering.

| Request | Read |
|---|---|
| Hero, landing top, 404 | references/hero.md |
| Features, Bento, How it works, Service, Tab, Comparison, Hotspot | references/features-bento.md |
| Pricing, Pricing table | references/pricing.md |
| Navigation, Top bar, Footer | references/navigation-footer.md |
| Testimonial, Client logo, Stats, Awards, FAQ, CTA, Newsletter | references/social-proof-conversion.md |
| Blog, Portfolio, Gallery, Team, Career, Changelog, Resume, Integration, About, Contact | references/content-pages.md |
| Shop, Car, Property, Digital product (+ detail pages) | references/commerce-listings.md |
| Any icon (buttons, nav, cards, dashboards, empty states) | references/icons.md, then references/icon-index.md to find the exact icon |

## Icons
Always use the Hugeicons pack (Figma 5C8G8tMW8XeVJPKSKhB8rM): Stroke/Rounded by default, one style per interface. Rules and lookup in references/icons.md.

## Live reference
When the user wants to see a pattern, use the Figma MCP (get_screenshot) on the page IDs in `references/figma-index.md`.
