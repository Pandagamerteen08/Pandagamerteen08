# Org profile README — `Next-Step-Studios-Official/.github`

**File path in the org:** `.github/profile/README.md`
**Repo to create if it does not exist:** `Next-Step-Studios-Official/.github` (public, no licence needed beyond the org's default)
**Commit message:** `Add organisation profile README`

The logo is pulled from the site repository's already-published press assets, so no new binaries are needed. If that path ever moves, update the two `img src` values.

---

## File content — `.github/profile/README.md`

```markdown
<p align="center">
  <img src="https://raw.githubusercontent.com/Next-Step-Studios-Official/Next-Step-Studios-Official.github.io/main/public/brand/press/logo-512.png" alt="Next Step Studios" width="120">
</p>

<h1 align="center">Next Step Studios</h1>

<p align="center">
  <b>An independent studio for games, tools and the software around them.</b><br>
  <sub>Built one careful step at a time.</sub>
</p>

<p align="center">
  <a href="https://next-step-studios-official.github.io"><img alt="Website" src="https://img.shields.io/badge/Website-next--step--studios-FFB020?style=flat-square&labelColor=16191F&logo=astro&logoColor=FFB020"></a>
  <a href="https://discord.gg/vH5UFagYuE"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join%20the%20server-5865F2?style=flat-square&labelColor=16191F&logo=discord&logoColor=white"></a>
  <a href="mailto:nextstepstudiosofficial.contact@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact%20the%20studio-8D99AB?style=flat-square&labelColor=16191F&logo=gmail&logoColor=white"></a>
</p>

---

## What this is

Next Step Studios is a small, independent studio run by **Candler Shaw**. It builds games, tools and the supporting software around them — and publishes the work as it goes, including the parts that are not finished.

There is no sales pitch here. What exists is described by what runs.

- **One operator, a few collaborators.** Direction, code and policy are handled by the operator. A handful of contributors help with art, testing and feedback, and are credited on the [team page](https://next-step-studios-official.github.io/team) once the roster is confirmed.
- **Not a registered company.** Nothing here is offered for sale, and no repository implies a support contract.
- **Documentation before features.** The bot's policies were written before its data handling was finalised, deliberately.

## Current work

| Project | Status | Where |
| :-- | :-- | :-- |
| **Next Step Bot** — private Discord tooling for the studio's own server | In development, local testing only, not publicly installable | [Project page](https://next-step-studios-official.github.io/projects/next-step-bot) |
| **Studio website** — Astro 5, static, GitHub Pages | Live | [Site](https://next-step-studios-official.github.io) · [Repository](https://github.com/Next-Step-Studios-Official/Next-Step-Studios-Official.github.io) |
| **Bot documentation** — seven policy documents at v0.2.0 | Drafts, not yet in force | [Repository](https://github.com/Next-Step-Studios-Official/bot-documentation) · [Published](https://next-step-studios-official.github.io/policies) |
| **Community server** — channels, roles, support tickets | Active | [Discord](https://discord.gg/vH5UFagYuE) |

## Repositories

| Repository | What it is | Language |
| :-- | :-- | :-- |
| [Next-Step-Studios-Official.github.io](https://github.com/Next-Step-Studios-Official/Next-Step-Studios-Official.github.io) | The studio's public website: projects, devlog, policies, commands, modules, downloads. | Astro / TypeScript |
| [bot-documentation](https://github.com/Next-Step-Studios-Official/bot-documentation) | The readable mirror of the bot's policy documents. Documentation only — no bot source. | Markdown |

<sub>The bot's source code and internal material (data register, release-readiness checklist, incident response) are kept private. Repositories appear here only once they are meant to be read.</sub>

## Policies and trust

Every public document is versioned, dated and published at a stable address.

- [All policies](https://next-step-studios-official.github.io/policies)
- [Trust centre](https://next-step-studios-official.github.io/trust) — data, security and privacy in one place
- [Downloads](https://next-step-studios-official.github.io/downloads) — every document as a page, Markdown, text and PDF
- [Press & brand](https://next-step-studios-official.github.io/press) — boilerplate, quick facts, logos and usage rules

## Elsewhere

| Platform | Link |
| :-- | :-- |
| Instagram | [@nextstepstudiosofficial](https://www.instagram.com/nextstepstudiosofficial) |
| X | [@nextstepstudioo](https://x.com/nextstepstudioo) |
| TikTok | [@next_step_studios](https://www.tiktok.com/@next_step_studios) |
| YouTube | [Next Step Studios](https://www.youtube.com/channel/UCaZNwC-pgVxTDk654m7I33A) |
| Facebook | [Next Step Studios](https://www.facebook.com/share/1AHd4Ga2Kr/?mibextid=wwXIfr) |
| Roblox | [Studio group](https://www.roblox.com/share/g/35922994) |

## Contact

**Email:** nextstepstudiosofficial.contact@gmail.com
**Support:** the ticket channel in the [Discord server](https://discord.gg/vH5UFagYuE) — it is the only route where a request can be tracked.

Never send passwords, bot tokens, API keys or account credentials. No legitimate request requires them.

---

<p align="center">
  <sub><b>Learn it. Build it. Break it. Fix it. Improve it. Repeat.</b></sub><br>
  <sub>© 2026 Candler Shaw. Developed under the name Next Step Studios.</sub>
</p>
```

---

## One-line fix that belongs with this change

The organisation's website currently publishes a **different** Discord invite from the one you told me is permanent:

- Site config, `src/lib/discord.ts`: `inviteUrl: 'https://discord.gg/KVnnEnsN3N'` (used twice — invite and support)
- Permanent invite: `https://discord.gg/vH5UFagYuE`

Change both values to `https://discord.gg/vH5UFagYuE`, rebuild, and every Discord button on the site, in the footer and in the `/links` command output updates at once. Commit message: `Point every Discord link at the permanent invite`
