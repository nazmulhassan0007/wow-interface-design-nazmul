# Foundations (observed across the collection)
Note: all concrete values below are observations; when producing output, express type, color and spacing with Tailwind tokens per `tailwind.md` (that file wins on any conflict).

## Canvas and rhythm
- Design at 1440 wide. Content sits inside a large rounded container (radius 16-24) on a near-white/grey page; sections are generous: 96-160px vertical padding, content max ~1200px.
- One idea per section: eyebrow/pill, headline, one supporting sentence, one primary action, then the visual.
- Center-aligned stack for intro sections (pill, H2, 1-2 line subtext, CTA); left-aligned split (text left, proof/visual right) for heroes, FAQ, testimonials.

## Palette
- Mostly monochrome: white / warm off-white (#F5F5F4-ish) surfaces, near-black text and primary buttons (#111), grey secondary text. 
- Exactly one accent when used (violet/purple gradient, orange or green status). Accent appears on: one word in the headline, one link, status badges. Never on large fills together with a second accent.
- Contrast pair trick: headline in black with a key word in grey (or accent) for two-tone emphasis ("Affordable **Pricing**", "Meet the Design **Specialists**").
- Dark band (black strip with white stats) as a closing block under a light hero.

## Type
- One grotesque sans family (Inter / Geist / Satoshi style), tight tracking on headings (-2% to -4%), weights 400-600 only.
- Scale: display 72-120 (portfolio, footer wordmark), H1 56-72, H2 40-56, body 16-18, meta 12-14. Line-height 1.05-1.15 for headings, 1.5-1.6 for body.
- Headline max 2-3 lines, ~12-18 words total. Uppercase display headlines are allowed for editorial blocks (blog, footer wordmark).
- Eyebrow styles: small pill with border, or bracketed label "[Blog & Articles]", or label + arrow icon ("Pricing ↱").

## Components
- Primary button: black pill, white 14px semibold text, subtle shadow; secondary: white pill with 1px border. Height 40-48.
- Cards: white, 1px border #E5E5E5 or soft shadow, radius 12-20, internal padding 20-32. Grids separated by dashed hairlines (bento) or 8-12px gaps on grey.
- Badges: tiny pill, tinted background + same-hue text (Fixed red, Update green, New purple, -20% orange).
- Avatars circular 32-48; social/logo rows greyscale, equal visual weight.
- Image treatment: rounded 16-24, one arched/rounded-top mask per page at most; photography warm, people-centered, high-grade.

## Copy
- Benefit-led, concrete, active voice; no lorem ipsum, no "Logoipsum" in final output (use real or clearly marked placeholders).
- CTA labels are verb + object: "Start Free Trial", "Book A Call", "Buy Credits".

## Pre-flight checklist
1. Exactly one primary CTA per viewport.
2. Max 1 accent hue; grayscale otherwise.
3. Headline 2-3 lines, supporting text <= 2 lines.
4. Spacing on an 8px grid; section padding >= 96px.
5. Composition differs from the previous section.
6. Text contrast >= 4.5:1 (grey meta text still passes).
7. Mobile: stack to one column, keep headline <= 40px, nav collapses.
8. No card-inside-card-inside-card; no more than 2 border/shadow levels.
