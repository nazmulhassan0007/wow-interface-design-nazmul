# Tailwind CSS rules (MANDATORY for all typography, color, spacing)
Every type size, weight, color, spacing, radius and shadow must be expressed with default Tailwind utilities. No arbitrary values (`text-[13px]`, `bg-[#f5f5f4]`, `p-[22px]`) unless the user's brand requires it; if a value falls between steps, round to the nearest Tailwind step. When output is not Tailwind code (Figma, plain CSS), use the same values via the mapping below and name styles with the Tailwind token (e.g. `text-5xl/semibold`, `neutral-950`).

## Typography
| Role | Classes | px |
|---|---|---|
| Display (footer wordmark, portfolio, 404) | `text-8xl md:text-9xl font-medium tracking-tighter leading-none` | 96-128 |
| H1 hero | `text-5xl md:text-7xl font-semibold tracking-tighter leading-none` | 48-72 |
| H2 section | `text-4xl md:text-5xl font-semibold tracking-tight leading-tight` | 36-48 |
| H3 card title | `text-xl md:text-2xl font-medium tracking-tight leading-snug` | 20-24 |
| Body large | `text-lg text-neutral-600 leading-relaxed` | 18 |
| Body | `text-base text-neutral-600 leading-normal` | 16 |
| Small / meta | `text-sm text-neutral-500` | 14 |
| Eyebrow / badge | `text-xs font-medium` (uppercase adds `tracking-wide`) | 12 |
- Weights: `font-normal`, `font-medium`, `font-semibold` only. No bold/black/thin/light.
- Tracking: `tracking-tighter` display and H1, `tracking-tight` H2/H3, default for body. Never tracking on body text.
- Leading: `leading-none` display, `leading-tight` headings, `leading-snug` card titles, `leading-relaxed` long reading text.
- Font: `font-sans` mapped to one grotesque (Inter/Geist). Headline max width `max-w-3xl`, body `max-w-xl`/`max-w-prose`.
- Two-tone headline: `text-neutral-400` span + `text-neutral-950` span.

## Color (Tailwind default palette only)
- Neutrals = the `neutral` scale (use `stone` only for warm editorial, never mix scales).
- Page bg `bg-neutral-100`; section container `bg-white`; muted panel `bg-neutral-50`; border `border-neutral-200`; divider `divide-neutral-200`.
- Text: primary `text-neutral-950`, secondary `text-neutral-600`, tertiary/meta `text-neutral-500`, disabled `text-neutral-400`. Contrast floor: body text never lighter than `neutral-500` on white.
- Primary button `bg-neutral-950 text-white hover:bg-neutral-800`; secondary `bg-white border border-neutral-200 text-neutral-950 hover:bg-neutral-50`.
- ONE accent per project, 600 shade for fills/links: `violet-600` (hover `violet-700`, tint `violet-50`/`violet-100`) or `orange-500`. Gradient CTA allowed only `from-violet-600 to-fuchsia-600`.
- Status badges (bg-100 / text-700 pairs): success `green-100 / green-700`, danger `red-100 / red-700`, warning `amber-100 / amber-700`, info `blue-100 / blue-700`, new `violet-100 / violet-700`.
- Dark sections: `bg-neutral-950 text-white`, secondary `text-neutral-400`, border `border-white/10`.
- Dark mode via `dark:` variants using the same scale inverted (950 <-> 50).

## Spacing, radius, shadow, layout
- Spacing only from the scale; section padding `py-24 md:py-32` (up to `py-40`), container `mx-auto max-w-6xl px-6` (wide `max-w-7xl`), grid gaps `gap-4`/`gap-6`/`gap-8`, card padding `p-6` or `p-8`.
- Radius: inputs/buttons `rounded-lg` or `rounded-full` (pills), cards `rounded-2xl`, outer containers `rounded-3xl`.
- Shadow: `shadow-sm` cards, `shadow-md` floating nav/dropdowns, `shadow-xl` only modals. Borders over heavy shadows.
- Icon sizes: `size-4` (16), `size-5` (20), `size-6` (24), `size-8`-`size-12` feature icons; colour with `text-*` via currentColor.
- Responsive: mobile-first, breakpoints `sm md lg xl` only; stack with `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`.

## Check before delivery
No arbitrary `[...]` values; one neutral scale; one accent; weights limited to normal/medium/semibold; every heading has an explicit `tracking-*` and `leading-*`.
