# Handoff — what changed, what to do next

## What is already done in this repository

| File | State | Notes |
| --- | --- | --- |
| `README.md` | **Replaced** | The old 3,278-line file is gone. New profile README, ~230 lines, every claim traceable to something that exists. |
| `assets/banner-dark.svg` | New | Self-hosted animated header, dark mode. |
| `assets/banner-light.svg` | New | Same header, light mode. |
| `assets/typing-dark.svg` | New | Self-hosted typewriter tagline (SMIL, no JavaScript, no third-party service). |
| `assets/typing-light.svg` | New | Light-mode variant. |
| `assets/divider-dark.svg` | New | Animated section divider. |
| `assets/divider-light.svg` | New | Light-mode variant. |
| `.github/workflows/snake.yml` | New | Generates the contribution snake into an `output` branch. |

Nothing else in the repository was touched, and nothing was committed.

## Order of work

1. **Commit the profile repository** (section below), then open the profile and check both themes.
2. **Run the snake workflow once**: Actions → *Contribution snake* → Run workflow. Until it runs, that image is a 404 and the README's fallback text is the only thing showing. The `output` branch appears after the first successful run.
3. **Fix the Discord invite** in the site (`src/lib/discord.ts`, two values: `KVnnEnsN3N` → `vH5UFagYuE`).
4. **Resolve the Facebook link** — the site uses `share/151VGE88U9i`, your profile README uses `share/1AHd4Ga2Kr`. Open both and keep the one that resolves to the studio page.
5. **Org profile** (`01-studio-org-readme.md`) and **org settings** (`03-org-settings-checklist.md`).
6. **Repo READMEs and metadata** (`02-repo-readmes-and-metadata.md`).
7. **Site work** (`04-website-audit.md`) — the palette decision comes before the code changes.
8. **Discord** (`05-discord-server-plan.md`) — build the skeleton before inviting anyone new.
9. **Socials** (`06-social-consistency-pack.md`) — last, because every other link has to be final first.

## Commit messages

**Profile repository (this one)**

```
Rewrite profile around the work that exists

Replace the 3,278-line README with a shorter profile that states the real
status of each project, separates current tools from what is still being
learned, and drops every project that no longer exists. Adds self-hosted
light/dark banners, a typewriter tagline and dividers so the page needs no
third-party image services.
```

```
Add contribution snake workflow

Generates the light and dark snake into an output branch on a daily schedule
and on push to main.
```

Or as one commit, if you prefer a single change:

```
Rebuild the profile README and add its assets
```

**Website repository**

```
Point every Discord link at the permanent invite
```
```
Correct the Facebook share link
```

**Organisation `.github` repository**

```
Add organisation profile README
```
```
Add shared community health files
```

**bot-documentation**

```
State document status and authority in the README
```

## Things that are deliberately absent

Stop here before adding any of them back:

- **Left Unseen, Universal Logistics, AI Creator** — removed, not mentioned anywhere.
- **Planned and future items** — no FiveM server, no PBR library, no Windows tooling, no economy system. Not even as "one day".
- **Unreal Engine, Minecraft and KubeJS, C#, Go, Rust, Vulkan, DirectX, HLSL, Verse** — dropped until they are active again.
- **Personal accounts** — Steam, Nexus, CurseForge, itch.io and the personal YouTube are not linked; the README says they will be added when you decide.
- **Xbox gamertag** — not included.
- **Screenshots and 3D renders** — presented as labelled empty slots, never as mock-ups.
- **Job titles that overstate** — no "Open Source Developer", "Content Creator", "Environment Developer", "Game Designer" or "Scripter". The README says what you do, not what to call it.

## What GitHub cannot do, and what the README does instead

| You might expect | Reality | What is used instead |
| --- | --- | --- |
| JavaScript animation | READMEs are sanitised; no script runs | Self-hosted SVG with SMIL animation in `assets/` — plays inside `<img>` in Chrome, Firefox and Safari |
| A custom web font | External fonts are blocked in README images | A system font stack in the SVGs; the site keeps its own self-hosted fonts |
| Live data | No server-side rendering | GitHub's own stats cards plus the scheduled snake workflow, both with text fallbacks |
| Reliable third-party images | Camo proxies them, services rate-limit and sometimes die | Every card is a link to the real source, and the README states the numbers live on GitHub if a card fails |

## Verification status

Checked: every SVG parses as XML; all 40+ links point at destinations that exist (site routes, repositories, social accounts you supplied); the README renders with images off because every image has alt text and every section has words.

Not checked: light/dark rendering on the live profile page, the snake image (it does not exist until the workflow runs), and the Discord invite's permanence setting. Those need your account, not a build.
