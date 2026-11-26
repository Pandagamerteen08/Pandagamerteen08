# Organisation settings checklist

Everything here is copy-paste ready. Work top to bottom; nothing depends on a later step.

**Access needed:** Owner (or Admin) on `Next-Step-Studios-Official`. Settings that are not visible to you are marked.

---

## 1. Profile

**Settings → General**

| Field | Value | Why |
| --- | --- | --- |
| Display name | `Next Step Studios` | Currently `Next Step Studios Official`. Drop "Official" — it reads defensively, and the handle already proves it. |
| Description | `An independent studio for games, tools and the software around them. One operator, a few collaborators, and work published as it is made.` | The description is currently **empty**, so the org page has no summary at all. |
| URL | `https://next-step-studios-official.github.io` | Currently blank. |
| Email | `nextstepstudiosofficial.contact@gmail.com` | Already set. |
| Location | *leave empty* | Do not claim a location you have not chosen to publish. |
| X / Twitter username | `nextstepstudioo` | Currently empty, so the org page shows no X link while the account exists. |
| Avatar | `public/brand/press/logo-512.png` from the site repo | Must be a square PNG, at least 460×460. |
| Profile README | `Next-Step-Studios-Official/.github` → `.github/profile/README.md` | See `01-studio-org-readme.md`. |

## 2. Members and visibility

**People → Members**

- [ ] Decide the public member list. Any account shown publicly should be someone who has agreed to it.
- [ ] Keep the operator as **Owner**. Add a second owner only if there is a second trusted person — otherwise a lost password locks the organisation.
- [ ] Give contributors the **least** role that works: `Write` on the specific repository, not org-wide.
- [ ] Turn on **two-factor authentication requirement** for the organisation. This is the single highest-value security setting on the page.
- [ ] Review outside collaborators and remove anyone who is no longer involved.

**People → Teams** — skip until there are more than three regular contributors. An empty team structure is worse than none.

## 3. Pinned repositories

**Organisation profile → Customize pins** (or **Pinned** on the overview)

Pin, in this order:

1. `Next-Step-Studios-Official.github.io` — the site is the front door.
2. `bot-documentation` — proves the work is documented, not just claimed.

Do not pin `.github`. Do not pin private repositories — the pin renders as a locked tile and tells visitors nothing.

## 4. Repository defaults

**Settings → Repository defaults**

- [ ] Default branch: `main`
- [ ] Default licence: **none for now** (see section 7 — add MIT only when a repo is genuinely meant to be reused)
- [ ] Default `.gitignore`: `Node`
- [ ] Default `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`: source them from `.github` (section 6)

## 5. Community health files — `Next-Step-Studios-Official/.github`

Create these once in the `.github` repository. Every repo in the organisation inherits them.

### `.github/SECURITY.md`

```markdown
# Security policy

## Reporting a vulnerability

Email **nextstepstudiosofficial.contact@gmail.com** with the subject line **Security Report**.

Please include what you found, how to reproduce it, and the impact you believe it has. Do not open a
public issue for a security problem, and do not test against the studio's live Discord server or its
members without written permission.

You will get an acknowledgement within a few days. This is a one-person studio, so a fix may take
longer than a company would take — you will be told what is happening rather than left waiting.

## Scope

In scope: this organisation's published repositories and the studio website.
Out of scope: the private Discord server's members, third-party platforms, and social engineering.

## What never helps

Sending passwords, tokens, API keys or account credentials. No legitimate report needs them.
```

### `.github/CODE_OF_CONDUCT.md`

```markdown
# Code of conduct

## The short version

Be decent. Argue about the work, not the person.

## Expected

- Assume the other person is acting in good faith until they prove otherwise.
- Give feedback on code, text and art specifically — what is wrong, and what would fix it.
- Accept "not now" as an answer. This studio has one operator and a small team.

## Not acceptable

- Harassment, insults, or persistent contact after a request to stop.
- Discrimination on the basis of who someone is.
- Publishing someone's private information.
- Deliberately wasting maintainer time: duplicate issues, bad-faith reports, or arguing a decision that
  has already been answered.

## Enforcement

Reports go to **nextstepstudiosofficial.contact@gmail.com**. They are read by the operator. Responses
range from a private word, to removing a comment, to blocking an account. There is no appeals committee
because there is no committee.

## Scope

Issues, pull requests, discussions and the studio's Discord server.
```

### `.github/CONTRIBUTING.md`

```markdown
# Contributing

This is a small studio, not an open-source project with a roadmap for strangers. Contributions are
welcome where they are useful, and declined without ceremony where they are not.

## Before you write code

Open an issue describing the change and why it is needed. Anything larger than a typo or a broken link
should be agreed before a pull request exists.

## What gets merged

- Fixes for something that is actually broken, with the steps that reproduce it.
- Corrections to a policy document's factual claims.
- Accessibility and performance improvements with a measurement attached.

## What gets declined

- Rewrites that change the structure without fixing a named problem.
- New dependencies where the platform already does the job.
- Screenshots, testimonials or metrics that were not measured.
- Changes that make a status label claim more than the code does.

## Style

Follow the file you are editing. If a file has no comments, do not add a commentary layer. If it has a
house style, match it exactly — the studio's code reads as one voice on purpose.

## Commits

One change per commit, in the imperative: `Fix ticket transcript cleanup`, not `fixed stuff`.
```

### `.github/ISSUE_TEMPLATE/bug.yml`

```yaml
name: Bug report
description: Something is broken or behaves differently from its description.
labels: [bug]
body:
  - type: markdown
    attributes:
      value: Do not report security problems here — see SECURITY.md.
  - type: textarea
    id: what
    attributes:
      label: What happened
      description: What you saw, and what you expected instead.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      placeholder: |
        1.
        2.
        3.
    validations:
      required: true
  - type: input
    id: environment
    attributes:
      label: Where
      description: Browser and version, OS, or the page/command involved.
    validations:
      required: true
  - type: textarea
    id: evidence
    attributes:
      label: Screenshot or log
      description: Optional. Remove tokens, IDs and personal data first.
```

### `.github/ISSUE_TEMPLATE/config.yml`

```yaml
blank_issues_enabled: false
contact_links:
  - name: Support and questions
    url: https://discord.gg/vH5UFagYuE
    about: The ticket channel is the only place support can be tracked.
  - name: Security report
    url: https://github.com/Next-Step-Studios-Official/.github/blob/main/SECURITY.md
    about: Please report vulnerabilities privately, never in a public issue.
```

### `.github/pull_request_template.md`

```markdown
## What this changes

<!-- One paragraph. What was broken or missing, and what this does about it. -->

## Why

<!-- Link the issue, or explain the problem in a sentence. -->

## Checks

- [ ] I ran the project's build and it passes
- [ ] No status label now claims more than the code does
- [ ] No secrets, tokens or personal data are included
- [ ] If this changes a policy document, it gets a new version number rather than a silent edit

## Screenshots

<!-- Only for visible changes. Before and after. -->
```

## 6. Discussions

**Settings → Features → Discussions**

- [ ] Enable on `bot-documentation` only.
- [ ] Categories: `Announcements` (maintainer-only), `Corrections`, `Q&A`, `Ideas`.
- [ ] Do **not** enable on the website repository — issues are enough for two people.

## 7. Licences — the honest position

Your site states plainly that the studio is not a registered company and that the work is yours. Keep that consistent.

| Repository | Licence | Reasoning |
| --- | --- | --- |
| Website | **None** (all rights reserved, stated in the README) | It is the studio's identity and copy. MIT would let anyone redeploy it as their own. |
| `bot-documentation` | **None** — but add a one-line permission note in the README: *"You may quote these documents and link to them. Republishing them as your own policies is not permitted."* | Policy text is not code; a software licence is the wrong instrument. |
| A future reusable tool or library | **MIT** | Short, permissive, compatible with everything. Only when the repository is genuinely meant to be reused. |

If you do add MIT to a repository, use the standard text with `Copyright (c) 2026 Candler Shaw` and put the licence name in the README badge. Never add a licence file to a repository you do not intend to let people reuse.

## 8. Security settings

- [ ] **Require 2FA** for all members (Settings → Authentication security).
- [ ] **Private vulnerability reporting**: on for every public repo.
- [ ] **Dependabot alerts**: on.
- [ ] **Dependabot security updates**: on.
- [ ] **Secret scanning + push protection**: on (free for public repositories).
- [ ] **Branch protection** on `main` for the website repo: require the deploy workflow to pass, disallow force pushes, disallow deletion. Skip required reviews — you are the only reviewer.

## 9. Actions

- [ ] Allow GitHub Actions, but restrict to **"Allow select actions"**: `actions/*`, `github/*`, `Platane/snk@*`, `crazy-max/ghaction-github-pages@*`. This blocks a compromised third-party action from running on a repo with write access.
- [ ] Set the default `GITHUB_TOKEN` workflow permission to **read-only** at organisation level, and grant `contents: write` per workflow (the snake workflow already declares it).
- [ ] Leave "Allow GitHub Actions to create pull requests" **off**.

## 10. Final pass — what a visitor sees

- [ ] Org page loads with avatar, description, URL, X link and pinned repositories.
- [ ] Profile README renders in both light and dark mode, with no broken image.
- [ ] Both public repositories have descriptions, topics and a social preview.
- [ ] `bot-documentation` says "draft, not yet in force" above the fold.
- [ ] The Discord invite in the org README matches `vH5UFagYuE`.
- [ ] Nothing on the page links to a deleted project.
