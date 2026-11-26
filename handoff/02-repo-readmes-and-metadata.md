# Repository READMEs, descriptions, topics and social previews

Three ready-to-paste READMEs plus the metadata that makes the repos findable and presentable.

---

## 1. Website repository

**Path:** `README.md` in `Next-Step-Studios-Official.github.io`
**Commit message:** `Rewrite README around running the site, not describing it`

```markdown
# Next Step Studios — official website

<p>
  <a href="https://next-step-studios-official.github.io"><img alt="Live site" src="https://img.shields.io/badge/live-next--step--studios--official.github.io-FFB020?style=flat-square&labelColor=16191F"></a>
  <img alt="Astro 5" src="https://img.shields.io/badge/Astro-5-BC52EE?style=flat-square&labelColor=16191F&logo=astro&logoColor=white">
  <img alt="Static output" src="https://img.shields.io/badge/output-static-B6F542?style=flat-square&labelColor=16191F">
  <img alt="No tracking" src="https://img.shields.io/badge/analytics-none-8D99AB?style=flat-square&labelColor=16191F">
</p>

The public website of **Next Step Studios**: projects, devlog, bot documentation, policies,
brand assets and downloads, in one static site.

- **Live:** <https://next-step-studios-official.github.io>
- **Official links:** <https://next-step-studios-official.github.io/links>
- **Organisation:** <https://github.com/Next-Step-Studios-Official>

## What it does

1. Describes the studio honestly, including what is still in development.
2. Publishes the bot's policies, commands and module status.
3. Acts as the official link hub for every studio account and community space.
4. Records the work through projects, devlog, roadmap and changelog.

The site has no accounts, no analytics, no advertising and no third-party tracking. The contact
form is the only component that receives data, and it runs as a separate service. Step, the
in-browser assistant, answers from build-time content and never calls a model.

## Requirements

- **Node.js 20.12 or newer** (declared in `package.json` → `engines`)
- npm, using the committed `package-lock.json`

## Run it locally

```bash
npm ci
npm run dev          # http://localhost:4321
```

A full production build runs the asset and document generators first, then Astro:

```bash
npm run build        # releases, content verification, PDFs, cheatsheet, brand and policy zips, then astro build
npm run preview      # serve dist/ at http://localhost:4321
```

Individual generators, when you only need one:

| Command | Produces |
| --- | --- |
| `npm run releases` | `src/data/releases.json` from the GitHub API |
| `npm run pdfs` | Policy and document PDFs in `public/downloads/` |
| `npm run cheatsheet` | The command cheat sheet PDF |
| `npm run brand` | Brand PNG/SVG exports and the brand kit zip |
| `npm run og` | Per-page Open Graph images |
| `npm run snapshot` | Policy version snapshots |
| `npm run contact` | The separate contact service (`server/`) |
| `npm run hash-password` | Password hash for the contact inbox |

`npm run build` regenerates build outputs. **Never edit `dist/`, `public/downloads/*.pdf`,
`public/og/` or `src/data/brand-assets.json` by hand** — change the script or source and rebuild.

## Project structure

```text
src/
├─ assets/       Source images used by Astro
├─ components/   Header, footer, cards, palette, assistant
├─ content/      Policies (bot + website), projects, devlog, game docs
├─ data/         Download, brand and policy-snapshot data
├─ layouts/      Shared page shell and metadata
├─ lib/          Typed site data: links, Discord, commands, modules, team
├─ pages/        Every public route
└─ styles/       Tokens, theme, pages, editorial and print CSS
public/          Images, brand files, OG images, downloadable PDFs
scripts/         Build and asset generators
server/          The separate contact service
```

Two files are the single source of truth and are worth knowing before editing anything:

- `src/lib/site.ts` — studio name, operator, canonical URL, contact email, copyright line, docs repo.
- `src/lib/discord.ts` — the invite, the support destination and channel links. No other file hard-codes a Discord URL.

## Deploy

GitHub Pages, built by `.github/workflows/deploy.yml` on every push to `main`. The workflow passes
`SITE_URL` so the canonical origin always matches the repository being published. `public/.nojekyll`
keeps Astro's underscore paths intact.

Nothing is deployed from a laptop, and no credentials live in the repository.

## Content rules

- A status label must describe what exists today.
- Never invent a URL for a platform without an official account — leave the entry disabled and the UI omits it.
- Draft documents say they are drafts and carry no effective date.
- No screenshot, testimonial or metric that was not measured.

## Licence

Site content and brand assets are © 2026 Candler Shaw, developed under the name Next Step Studios.
See `public/.well-known/security.txt` and the site's [website terms](https://next-step-studios-official.github.io/policies/website/terms) for use of the published material.
```

---

## 2. Bot documentation repository

**Path:** `README.md` in `bot-documentation`
**Commit message:** `Rewrite README to state document status and authority clearly`

```markdown
# Next Step Bot — documentation

<p>
  <img alt="Version 0.2.0" src="https://img.shields.io/badge/documents-v0.2.0-FFB020?style=flat-square&labelColor=16191F">
  <img alt="Status: draft" src="https://img.shields.io/badge/status-draft%2C%20not%20in%20force-8D99AB?style=flat-square&labelColor=16191F">
  <img alt="Seven documents" src="https://img.shields.io/badge/documents-7-B6F542?style=flat-square&labelColor=16191F">
</p>

The public policy documents for **Next Step Bot**, the Discord bot built by
[Next Step Studios](https://github.com/Next-Step-Studios-Official) for its own private Discord server.

This repository is documentation only. It contains **no bot source code**, and the bot is not
publicly installable.

## Status

Every document here is **version 0.2.0, draft for review, not yet effective**. There is no effective
date and nothing here is in force.

They are published so the policies have stable, linkable addresses while the bot's implementation is
verified. Nothing in this repository claims legal compliance, and describing a feature does not mean
the feature operates today.

## Documents

| Document | File | Web page |
| --- | --- | --- |
| Terms of Service | [`policies/terms-of-service.md`](policies/terms-of-service.md) | [`/policies/bot/terms`](https://next-step-studios-official.github.io/policies/bot/terms) |
| Privacy Policy | [`policies/privacy-policy.md`](policies/privacy-policy.md) | [`/policies/bot/privacy`](https://next-step-studios-official.github.io/policies/bot/privacy) |
| Acceptable Use Policy | [`policies/acceptable-use-policy.md`](policies/acceptable-use-policy.md) | [`/policies/bot/acceptable-use`](https://next-step-studios-official.github.io/policies/bot/acceptable-use) |
| Community Guidelines | [`policies/community-guidelines.md`](policies/community-guidelines.md) | [`/policies/bot/community-guidelines`](https://next-step-studios-official.github.io/policies/bot/community-guidelines) |
| Moderation and Enforcement Policy | [`policies/moderation-and-enforcement-policy.md`](policies/moderation-and-enforcement-policy.md) | [`/policies/bot/moderation`](https://next-step-studios-official.github.io/policies/bot/moderation) |
| Data Retention and Deletion Policy | [`policies/data-retention-and-deletion-policy.md`](policies/data-retention-and-deletion-policy.md) | [`/policies/bot/data-retention`](https://next-step-studios-official.github.io/policies/bot/data-retention) |
| Security and Data Protection Overview | [`policies/security-and-data-protection-overview.md`](policies/security-and-data-protection-overview.md) | [`/policies/bot/security`](https://next-step-studios-official.github.io/policies/bot/security) |

These cover the bot only. They do not cover the studio website — that has its own
[privacy notice](https://next-step-studios-official.github.io/policies/website/privacy).

## Which version wins

The website is authoritative. If a file here and the published page ever disagree, **the published
page is correct**, and a pull request fixing this repository is welcome.

Every document is also available as Markdown, plain text and PDF from
[the downloads page](https://next-step-studios-official.github.io/downloads).

## What is not in this repository

Internal material stays internal: the data and feature register, release-readiness checklist, internal
security policy, incident response plan and policy implementation notes. None of it is mirrored here,
and its absence is deliberate.

## Corrections

Factual corrections and clarity fixes are welcome — open an issue or a pull request with the document
name, the section and the proposed wording. Changes to what a policy *permits* go through the operator
and produce a new version; they are not merged as silent edits.

## Contact

Questions, corrections or privacy requests:
**nextstepstudiosofficial.contact@gmail.com**

For a privacy request, use the subject line **Privacy Request**, include your Discord user ID, and say
whether you are asking for access, correction or deletion. Never send passwords, bot tokens, API keys
or Discord credentials — no legitimate request requires them.

---

<p align="center"><sub>© 2026 Candler Shaw. Developed under the name Next Step Studios.</sub></p>
```

---

## 3. Reusable template for future repositories

**Path:** `.github/REPO_README_TEMPLATE.md` in the org's `.github` repository
**Commit message:** `Add a repo README template`

```markdown
# <Project name>

<p>
  <img alt="Status" src="https://img.shields.io/badge/status-<in%20development>-FFB020?style=flat-square&labelColor=16191F">
  <img alt="Licence" src="https://img.shields.io/badge/licence-<MIT>-8D99AB?style=flat-square&labelColor=16191F">
</p>

One sentence: what this is, and who it is for.

- **Live / download:** <link, or "not published yet">
- **Part of:** [Next Step Studios](https://github.com/Next-Step-Studios-Official)

## Status

State plainly what works, what is partial and what does not exist yet. If it is not usable by anyone
outside the studio, say so in the first paragraph.

| Area | State |
| --- | --- |
| <Core feature> | <Implemented / Partial / Not started> |
| <Second feature> | <…> |

## What it is not

- <Not a product / not publicly installable / not production-ready>
- <No support commitment>

## Install and run

```bash
<install command>
<run command>
```

Requirements: <runtime and version>.

## Structure

```text
<one line per top-level directory>
```

## Contributing

<Issue first for anything larger than a typo. Keep the status table honest.>

## Licence

<Licence, or © 2026 Candler Shaw. Developed under the name Next Step Studios.>
```

---

## 4. Repository descriptions (GitHub "About" field, 350 max)

| Repository | Description |
| --- | --- |
| `Next-Step-Studios-Official.github.io` | The Next Step Studios website — projects, devlog, bot documentation, policies and downloads. Astro, static, no tracking. |
| `bot-documentation` | Public policy documents for Next Step Bot (v0.2.0, drafts). Documentation only — no bot source. |
| `.github` | Organisation profile and shared community health files for Next Step Studios. |

## 5. Topics

GitHub allows 20 topics per repository. Use lowercase, hyphenated, and only what is true.

**Website:** `astro` `static-site` `github-pages` `typescript` `css` `accessibility` `design-system` `documentation` `next-step-studios` `indie-studio`

**bot-documentation:** `discord-bot` `policies` `privacy` `documentation` `markdown` `terms-of-service` `data-retention` `next-step-studios`

**Org profile `.github`:** `organisation-profile` `next-step-studios` `indie-studio` `games` `tools`

Topic rules: never add `python` or `discord.py` to `bot-documentation` (there is no code), and never add `open-source` to a repository without a licence file.

## 6. Social preview images

GitHub renders a 1280×640 image (2:1) for link cards. Per repository:

| Repository | Image | Headline / subline on the image |
| --- | --- | --- |
| Website | `public/og-image.png` (already in the repo) | **Next Step Studios** / Games and software, built one careful step at a time |
| bot-documentation | `public/og/policies.png` (already generated by the site) | **Next Step Bot — policies** / Seven documents, v0.2.0 drafts |
| `.github` | `public/brand/press/logo-1024.png` on a `#0B0D12` background | **Next Step Studios** / Organisation profile |

Upload at **Settings → General → Social preview**. Keep text inside the central 60% — GitHub crops the
edges on some surfaces. Upload the PNG, not a JPG, and keep the file under 1 MB.

## 7. Repository settings, per repo

| Setting | Value |
| --- | --- |
| Description | From the table in section 4 |
| Website | `https://next-step-studios-official.github.io` (website repo: same; docs repo: `/policies`) |
| Topics | From section 5 |
| Social preview | From section 6 |
| Issues | On |
| Discussions | Off for code repos, **on** for `bot-documentation` (corrections belong in the open) |
| Wiki | Off — documentation lives in the site and in Markdown files |
| Projects | Off until there is more than one active project |
| Releases | Only for things that are actually released |
| Include in the organisation profile | Yes for the website and docs repo; no for anything private |
