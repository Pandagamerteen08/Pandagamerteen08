# Palette migration — moving the site to amber and acid green

**Decision taken:** the profile and the website share one palette, so there is no second accent system to keep in sync by eye.

**Patch:** [`patches/site-palette.patch`](patches/site-palette.patch) — 61 lines, verified to apply cleanly against `b9896bc` with `git apply --check`.

## Apply it

```bash
cd D:\NextStepStudios\next-step-studios-website
git apply path\to\handoff\patches\site-palette.patch
npm run brand && npm run og && npm run pdfs && npm run banners
npm run build
npm run preview
```

The generator step is not optional. The OG images, the PDF headers, the brand kit and the banners all have the old colours baked into files, so the build will otherwise ship blue artwork next to an amber page.

## What the patch changes

| File | Change |
| --- | --- |
| `src/styles/global.css` | Dark tokens: `--color-accent` `#4d8dff` → `#ffb020`, `--color-accent-soft` `#8fb6ff` → `#ffcf7a`, `--color-violet` `#a78bfa` → `#b6f542`, `--color-magenta` `#ff64d8` → `#ff7a45` |
| `src/styles/global.css` | `.status--info` and `.status--prototype` recoloured to match, so status chips do not stay blue and violet |
| `src/styles/global.css` | The token comment now records the shared palette, so the next change has a reason to stay consistent |
| `src/styles/theme.css` | Light tokens: accent `#1a5cd0` → `#b45309`, accent-soft `#10489f` → `#8a3f07`, violet `#6743d1` → `#3f6212`, magenta `#b02a94` → `#a63a12` |

Every value in `theme.css` is darker than its dark-theme counterpart because it has to sit on `#f6f7fa` at 4.5:1 or better. Do not "brighten" them to match the dark theme; that is how a light theme becomes unreadable.

## What the patch deliberately leaves alone

- **Per-platform accents in `src/lib/links.ts`** (`#5865F2` Discord, `#25F4EE` TikTok, `#E1306C` Instagram). Those are the platforms' brand colours inside a link list, not the studio's accent. Recolouring them would make the list look wrong.
- **`.status--testing`, `--draft`, `--hold`** — already warm or semantic, and changing them would collapse the distinction between "draft" and "in development".
- **The logo itself.** The mark is red and black. It is not part of the token system, and recolouring it would break the press kit, the favicon set and every archive file.

## After applying — check these five things

1. `/` and `/projects` — the accent rule, eyebrow labels and link hover states should be amber, not blue.
2. The theme toggle — light mode must stay legible; check a link and a status chip on `#f6f7fa`.
3. `/press` — the palette swatches listed on that page are written as text, so they need the same values updated by hand.
4. One OG image (`/og/index.json` lists them) — confirm the regenerated file is amber, not blue.
5. One PDF from `/downloads` — the header rule should match.

## Rollback

```bash
git checkout -- src/styles/global.css src/styles/theme.css
```
Nothing else in the patch touches behaviour.
