# Icons: Hugeicons (Halallab) pack
Source: Figma file 5C8G8tMW8XeVJPKSKhB8rM ("Hugeicons Pro", Huge Icon Set v2.0). 3,549 icons in 56 categories, all 24x24. Full name -> node id list: `icon-index.md`.

## Naming and variants
- Icon frame name is kebab-case, numbered when there are alternates: `arrow-right-01`, `home-01..04`, `search-01`, `menu-01..04`, `user`, `user-multiple`, `bubble-chat`, `dashboard-square-01`.
- Every icon has 7 variants (node `Style=<S>, Type=<T>`): Stroke/Rounded, Twotone/Rounded, Duotone/Rounded, Solid/Rounded, Bulk/Rounded, Stroke/Sharp, Solid/Sharp.

## Style rules for the Design Collection look
1. Default = **Stroke / Rounded**, 20-24px, 1.5px stroke, currentColor (inherits text color). Matches the grey/black editorial UI.
2. One style per interface. Never mix Stroke with Solid in the same row or card. Allowed exception: active/selected state may switch Stroke -> Solid (tab bars, nav).
3. **Sharp** only for brutalist/technical/industrial directions; **Bulk/Duotone** only for feature cards and empty states (32-48px), never in dense UI or tables.
4. Sizes (Tailwind): `size-4` (16) inline with 14px text, `size-5` (20) buttons/inputs, `size-6` (24) nav and list rows, `size-8` to `size-12` feature icons. Icon+label gap 8px (6px at 16px).
5. Colour: `text-neutral-500`/`text-neutral-600` for neutral, black for primary, the single accent only for active/status. No multicolor icons. Brand Logo set only for real brand marks (integrations, social, tool stacks).
6. Icon-only buttons need 40px hit area and an aria-label; decorative icons aria-hidden.
7. Containers: a tinted circle or rounded square (40-48px, radius 12 or full) behind feature icons is allowed; keep it grey, not coloured.

## Which icon for what (verified names exist)
- Arrows/CTA: `arrow-right-01`, `arrow-up-right-01` (external/diagonal link, awards, integrations), `arrow-left-01`, `arrow-down-01` (accordion/select).
- Nav/utility: `menu-01`, `search-01`, `home-01`, `user`, `login-01`, `logout-01`, `link-01`.
- Add/close/accordion: `add-02`, `add-circle`, and the Add Remove Delete set for +/- circles in FAQ.
- Status: Alert Notification (`alert-01`, `alert-circle`), Check Validation (`checkmark-square-01`...), Award Reward (`award-01`, `crown`).
- Content/commerce: E-Commerce set (cart, coupon, bar-code), Location & Maps, Date and time (`calendar-01`), Download and Upload, Files Folders.
- Dashboard work (Hassan's main area): Dashboard (`dashboard-square-01`), Business and finance (`analytics-01`, `analytics-up`), Filter Sorting (`filter`), Users, Setting, Note and Task, Security.
- Socials/tools: Brand Logo (127 marks: adobe-*, github, etc.). Verify the exact brand exists before using; otherwise use a neutral letter-mark.

## How to get an icon
1. Look up the node id in `icon-index.md`.
2. Figma MCP `download_assets` (defaultFormat svg) on that node id and fileKey 5C8G8tMW8XeVJPKSKhB8rM -> returns 7 SVG URLs, one per variant (in the order of the variant list above). Or `get_screenshot` on the node to see all variants side by side.
3. In HTML/React, inline the SVG, set stroke/fill to `currentColor`, width/height to the size token. In Figma, copy the component instance from the library.
4. If the file is not reachable, fall back to the npm package `@hugeicons/react` + `@hugeicons/core-free-icons` (same names in PascalCase, e.g. ArrowRight01Icon) and tell the user the pro-only icons need the pro package.
Note: SVG URLs from Figma are short-lived, so download immediately; the sandbox may not be able to curl figma.com, in which case embed the SVG content returned by the tool or ask the user to export.
