# Website audit and upgrade plan

Audited at commit `b9896bc` (2026-11-24) of `Next-Step-Studios-Official.github.io` — 316 files, 21,110 lines of Astro/TypeScript/CSS, Astro 5.1, static output, GitHub Pages.

**What I did not do:** run Lighthouse, open the site in a browser, or measure real-user performance. There is no browser in this environment. Everything below is read from source. Where a claim needs a measurement, it says so and gives you the measurement to run.

---

## 1. Verdict

This is a well-built site. Most of the things an audit usually finds are already done:

| Check | State | Evidence |
| --- | --- | --- |
| Theme handling without flash | ✅ Done | Inline pre-paint script, `localStorage` + `matchMedia`, `html[data-theme='light']` overrides in `theme.css:45` |
| `color-scheme` per theme | ✅ Done | `dark` in `global.css:95`, `light` in `theme.css:46` |
| Reduced motion | ✅ Done | Three `@media (prefers-reduced-motion: reduce)` blocks plus a JS check in `Base.astro:244` |
| Font preloading | ✅ Done | Two preloads in `Base.astro:201-202` |
| Hero image layout shift | ✅ Done | `width="1392" height="752" fetchpriority="high"` in `index.astro:106` |
| OG / Twitter cards | ✅ Done | Complete set incl. `og:image:width/height/alt`, `Base.astro:215-228`, per-page generated images |
| Canonical URLs | ✅ Done | `Base.astro:203`, computed per route |
| Structured data | ✅ Done | JSON-LD graph with `sameAs` from `links.ts` |
| Sitemap, robots, RSS | ✅ Done | `sitemap.xml.ts`, `robots.txt.ts`, `rss.xml.ts`, policy RSS |
| Third-party tracking | ✅ None | No analytics, no embeds, no external fonts |
| Focus states, skip link | ✅ Done | `:focus-visible` in `global.css:163`, `.skip-link` |

So the work below is not a rescue. It is four changes worth making and one decision that matters more than all of them.

---

## 2. The decision that comes first: two palettes

Your new profile is amber `#FFB020` + acid green `#B6F542` on near-black `#0B0D12`. The site is electric blue `#4D8DFF` + violet `#A78BFA` (`global.css:68-82`). The logo, the OG images, the press kit and every generated PDF inherit the blue.

Two accent systems across a profile the same person links to from the site reads as two studios. Pick one:

**Option A — move the site to amber/green (recommended, matches the profile you just approved).** One token block, four values, and everything downstream follows because the site is tokenised properly:

```css
/* src/styles/global.css — replace the accent tokens */
--color-accent: #FFB020;
--color-accent-soft: #FFC968;
--color-violet: #B6F542;   /* the secondary now carries green */
--color-magenta: #FF8A3D;  /* rare highlight, kept warm */
```

Then rerun the generators that bake colour into files, because they will still be blue otherwise:

```bash
npm run brand && npm run og && npm run pdfs && npm run banners
```

Check these by eye afterwards: every OG image, the favicon, the Discord embeds that use `accent` values in `links.ts` (those are per-platform brand colours — leave them), and the PDF headers.

**Option B — keep blue/violet on the site and change the profile to match.** Then the four profile SVGs and every shields.io colour in the README need updating. More files to touch; that is why A is recommended.

Either way, write the choice into `src/lib/site.ts` as a comment so the next change does not drift again.

---

## 3. Changes worth making, in order

### 3.1 `print.css` is loaded on every page for no reason

**Effort:** 5 minutes. **Payoff:** removes a render-blocking stylesheet from all ~40 routes.

`Base.astro` imports `print.css` at the top with the other four stylesheets, so every visitor downloads and parses 2 KB of print rules they will never use.

```astro
---
// src/layouts/Base.astro
import '../styles/global.css';
import '../styles/pages.css';
import '../styles/editorial.css';
import '../styles/theme.css';
import printStyles from '../styles/print.css?url';   // was: import '../styles/print.css';
---
```

```astro
<link rel="stylesheet" href={printStyles} media="print" />
```

`?url` makes Astro emit the file and hand back its hashed path; `media="print"` makes the browser fetch it only when printing, and it never blocks rendering.

### 3.2 The assistant's JavaScript loads on every page, for a panel most visitors never open

**Effort:** 30–60 minutes. **Payoff:** the largest single reduction in client JavaScript on the site.

Measured from source: `src/lib/assistant.ts` is 20,693 bytes and `Assistant.astro` 32,069 bytes, with the client logic in a bundled module `<script>` (`Assistant.astro:162-164`). The command palette adds another 7,367 bytes of component. Both ship on every route, including policy pages and 404s.

The panel is opened by a click or a keyboard shortcut, so the logic can wait for that click:

```astro
<!-- src/components/Assistant.astro — replace the top-level import -->
<script>
  import type { AssistantApi } from '../lib/assistant';

  type AssistantModule = typeof import('../lib/assistant');
  let modulePromise: Promise<AssistantModule> | null = null;
  const loadAssistant = () =>
    (modulePromise ??= import('../lib/assistant'));

  // existing open handler
  async function openAssistant() {
    const { answerQuestion, starterQuestionsForPath } = await loadAssistant();
    // … existing code, unchanged, now runs after the chunk arrives
  }
</script>
```

Two cautions before you apply it: the real export names in your file may differ from the two used here, and anything that runs on page load (starter question list, topic chips) must not depend on the lazy module. Move only the answering logic. If the panel renders its starter questions from server-side props, nothing visible changes.

**Do not** try this with `<script is:inline>` — that bypasses bundling and you lose the code splitting entirely.

### 3.3 `trailingSlash: 'ignore'` with directory-format output

**Effort:** 10 minutes plus a link check. **Payoff:** one canonical URL per page instead of two.

`astro.config.mjs` sets `trailingSlash: 'ignore'` and `build.format: 'directory'`. GitHub Pages serves `/about/index.html` at `/about/`, and most servers also answer `/about`. Your canonical tag is built from `path`, so the canonical for `/about` and `/about/` can disagree with what the server actually serves — a duplicate-content signal that costs nothing today and compounds as the site grows.

```js
// astro.config.mjs
trailingSlash: 'always',
```

Then rebuild and check three places: the sitemap (every URL should end in `/`), the RSS feeds, and any hard-coded internal `href` that lacks a trailing slash. Astro will warn about internal links that disagree once this is `'always'`, which is exactly the list you want.

### 3.4 Verify the italic mono face is actually used

**Effort:** 10 minutes to measure, 2 minutes to remove. **Payoff:** one fewer font file if it is dead weight.

`public/fonts/` ships four files, including `jetbrains-mono-latin-italic.woff2`, declared once at `global.css:2219-2222`. There is no `font-style: italic` rule targeting mono text anywhere else in the CSS, which means the browser may never request it — or it may be requested by an `<em>` inside a mono context and you are paying for it on first use.

Measure before deciding:

1. Open the site with DevTools → Network → filter `Font`.
2. Reload, then open a page with inline code, a policy page, and the command reference.
3. If `jetbrains-mono-latin-italic.woff2` never appears, delete the file and its `@font-face` block.

If it does appear, keep it — an italic that renders as a synthesised slant next to a real one looks worse than the download costs.

### 3.5 Split the page CSS, eventually

**Effort:** a day. **Payoff:** meaningful but not urgent.

Measured: `global.css` 57 KB, `pages.css` 27 KB, `theme.css` 11 KB, `editorial.css` 10 KB, `print.css` 2 KB — **108 KB of CSS**, all of it loaded on every route. Gzipped it is far smaller, so this is not an emergency. The clean version is to move route-specific blocks from `pages.css` into the page that uses them, so `/policies` stops loading the downloads catalogue's rules.

Do this **after** 3.1–3.4, and only with a real measurement before and after. Splitting CSS without measuring is how a site ends up slower through extra requests.

---

## 4. Content and consistency issues

| Issue | Where | Fix |
| --- | --- | --- |
| Discord invite is `KVnnEnsN3N`, not the permanent `vH5UFagYuE` | `src/lib/discord.ts`, two values | Change both. Everything else reads from this file. |
| Facebook link differs from the one on the profile | `src/lib/links.ts` (`share/151VGE88U9i`) vs profile (`share/1AHd4Ga2Kr`) | Open both, keep the one that lands on the page, delete the other. |
| **Places Left Behind is presented as an active game in C# with a custom engine** | `src/content/projects/places-left-behind.md`, plus ~60 documents under `src/content/places-left-behind-docs/`, plus `/docs/places-left-behind`, plus `/roadmap` | This needs your decision, not a code change. It is the site's most documented project and the profile README does not mention it, because it was never listed among the projects you gave me and C# was on the "future only" list. Decide: keep it and add it to the profile, or take it down everywhere. |
| Team page shows four example names | `src/pages/team.astro`, `src/lib/contributors.ts` | The disclaimer is honest, but four placeholder cards on a public site invite the wrong conclusion. Until the roster is confirmed, render one paragraph ("credits are being confirmed — five or six people are helping") and no cards. Flip `CONTRIBUTORS_CONFIRMED` when the names are real. |
| Policies are drafts and say so | Seven bot documents at v0.2.0 | Nothing to fix. Keep saying it until they are in force. |

---

## 5. SEO and sharing — already good, two small additions

Everything important is present: canonical, OG, Twitter card, JSON-LD, sitemap, robots, RSS. Two additions:

1. **`og:locale` and `og:site_name`** — one line each in `Base.astro`, and Discord/Slack previews stop guessing the site name.
2. **A `humans.txt` or a `/colophon` page** — optional, but a studio that documents its own stack already links it from `/stack`; a colophon is the honest home for "built by one person, with these tools".

---

## 6. Measure it properly

Do this before and after sections 3.1–3.4, in this order:

1. **PageSpeed Insights** on `https://next-step-studios-official.github.io/` — mobile, then desktop. Save the report. This is the only number that matters.
2. **WebPageTest** (single run, mobile, 4G) for the filmstrip and the LCP element. Confirm LCP is the hero image and that the font swap is not causing a late shift.
3. **Lighthouse in Chrome DevTools → Accessibility** on `/policies`, `/commands` and `/search` — the three most complex pages.
4. Record the four numbers you care about: LCP, CLS, INP (or TBT), and total transferred bytes.

Only then apply 3.1–3.4, rerun the same four measurements, and keep the changes that moved a number. Anything that did not move a number gets reverted — that rule is what keeps a site like this fast in a year.

## 7. What not to add

The site's honesty is its strongest design decision. Do not add: a cookie banner (there are no cookies to consent to), an analytics snippet ("we measure nothing" is a feature you can state), a chat widget (Step already answers from the site), a framework for interactivity, or a newsletter that has no issues to send.
