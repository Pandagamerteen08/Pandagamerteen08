# Discord server plan

A structure for the Next Step Studios server that matches how the studio actually works: one operator, a small team, a bot that handles applications and tickets, and a community that is being built rather than launched.

Copy the text blocks verbatim. Everything is written to be pasted into Discord, not adapted later.

---

## 1. Server description

This appears in the invite preview and server discovery.

```
Next Step Studios — an independent studio for games, tools and the software around them.
Support happens in tickets, not in chat. Policies are public on the website.
```

Character count: 178. Under Discord's 190-character display limit.

## 2. Roles, in hierarchy order

Discord sorts roles top to bottom. Keep the list short — every role is a permission decision you have to remember later.

| # | Role | Colour | What it grants | Who gets it |
| --- | --- | --- | --- | --- |
| 1 | `Operator` | `#FFB020` | Administrator | Candler only |
| 2 | `Studio Team` | `#B6F542` | Manage messages, timeouts, tickets, applications | Confirmed contributors only |
| 3 | `Bot` | `#5865F2` | Next Step Bot's own role — permissions granted individually, never Administrator | The bot |
| 4 | `Contributor` | `#8D99AB` | Post in `#dev-log` and `#showcase` | People actively contributing |
| 5 | `Supporter` | `#8D99AB` | Access to `#support-tickets` category | Anyone who opens a ticket (temporary) |
| 6 | `Member` | none | Default access | Everyone after onboarding |
| 7 | `Muted` | `#4A4F58` | Denies Send Messages and Add Reactions | Moderation only, time-limited |
| 8 | `@everyone` | none | Read-only access to information channels | Everyone |

**Colour rule:** two accent colours only — amber for authority, green for the team. Everything else is neutral. A server with nine coloured roles looks like a school project.

**Bot permissions — grant exactly these, never Administrator:** View Channels, Send Messages, Embed Links, Attach Files, Read Message History, Manage Messages, Manage Threads, Create Private Threads, Add Reactions, Use External Emojis, Kick/Ban Members (only if the bot's moderation module is enabled and verified).

## 3. Channel structure

```
📌 START HERE
  #welcome            read-only · rules + what this server is
  #announcements      read-only · bot posts announcements
  #policies           read-only · links to the seven public documents
  #roles              read-only · reaction roles, if you use them

💬 COMMUNITY
  #general            chat
  #introductions      one message per person, no pressure to over-share
  #showcase           things people made — credited, not reposted
  #off-topic          everything else

🛠️ STUDIO
  #dev-log            read-only for members · contributor and bot posts
  #support-faq        read-only · answers to the questions already asked
  #suggestions        members can post · studio replies when there is an answer

🎫 SUPPORT
  #open-a-ticket      read-only · the ticket panel
  (ticket channels created per user by the bot, private)

🔇 STAFF
  #staff-chat
  #staff-log          bot audit trail — bans, applications, ticket transcripts
  #applications       staff review from the bot
```

**Why this shape:** five read-only channels at the top mean a new member can read everything important without scrolling. One general chat prevents the "twelve dead channels" look. Support lives in tickets so nothing is lost.

**Channel rules that matter:**

- `#welcome` is the only channel that needs a long message. Everything else stays short.
- `#support-faq` is a living answer sheet. Every repeated ticket question adds one entry.
- `#staff-log` is for the bot. A human audit trail that depends on memory is not an audit trail.

## 4. #welcome — paste-ready

```
# Welcome to Next Step Studios

This is the community for Next Step Studios — an independent studio for games, tools
and the software around them. It is run by one person, helped by a few, and everything
here is built in the open.

## Start here
• #announcements — what changed
• #dev-log — what is being built, as it is built
• #policies — the studio's public documents
• #open-a-ticket — support, in a place where it can be tracked

## How this server runs

**Support goes in tickets.** Not in #general, not in DMs. A ticket keeps the whole
conversation in one place, and it means nothing gets lost when a message scrolls away.

**Ask anything, but ask it once.** Duplicate posts in three channels make it slower for
everyone, including you.

**Credit is not optional.** If you post someone else's work, name them and link the
source. Reposting without credit is removed.

**No leaks, no scraped content, no reposting paid assets.** This studio publishes its own
work and expects the same respect for other people's.

## The short rules

1. Be decent. Argue about the work, not the person.
2. No harassment, hate speech, or slurs — including "jokes".
3. No spam, self-promotion, or DM advertising.
4. No piracy, cracks, leaked builds or paid assets.
5. Keep spoilers and NSFW content out entirely.
6. Follow Discord's Terms of Service and Community Guidelines.
7. Staff decisions are not up for debate in public. If you think one was wrong, open a
   ticket.

Full documents: #policies — Terms, Privacy, Acceptable Use, Community Guidelines,
Moderation, Data Retention and Security.

## What this server is not

It is not a marketplace, a commission board, or a place to recruit for your own project.
The studio is not hiring and does not take freelance work.

Take a breath, read a little, say hello if you want to. There is no rush here.
```

## 5. #open-a-ticket panel copy

Panel embed:

- **Title:** `Support tickets`
- **Body:** `Choose the type that fits. One ticket per problem, please — it keeps the history in one place and gets you an answer faster.`
- **Buttons:** `General help` · `Report a member` · `Report a bug`
- **Footer:** `Opening a ticket is private. Only you and the team can see it.`

First message inside every new ticket:

```
Thanks for opening a ticket. To get you an answer quickly, include:

1. What you were doing
2. What you expected
3. What actually happened (a screenshot helps)
4. Your Discord username and user ID

The team replies when someone is available. This is a small studio — a quiet ticket is
not an ignored ticket. Do not open a second ticket for the same issue.
```

Close message:

```
Closing this ticket. If the problem comes back, open a new one and link this channel name
so we have the history.
```

## 6. #policies embed

```
## Next Step Studios policies

Every public document is versioned and dated. The website is authoritative — if a copy
anywhere else disagrees, the website wins.

• Terms of Service
• Privacy Policy
• Acceptable Use Policy
• Community Guidelines
• Moderation and Enforcement Policy
• Data Retention and Deletion Policy
• Security and Data Protection Overview

All current versions: https://next-step-studios-official.github.io/policies
Downloadable copies: https://next-step-studios-official.github.io/downloads
Privacy requests: email nextstepstudiosofficial.contact@gmail.com with the subject
"Privacy Request" and your Discord user ID.

These documents are drafts at version 0.2.0 and are not yet in force. That is stated on
each one, and it will be updated when they are.
```

## 7. Onboarding and verification

| Setting | Value | Why |
| --- | --- | --- |
| Verification level | **Medium** — verified email, registered on Discord for more than 5 minutes | Blocks the drive-by spam without annoying real people |
| Explicit content filter | **Scan all members** | There is no NSFW channel, so there is nothing to lose |
| 2FA for moderation | **On** | Anyone with kick/ban power must have 2FA |
| Default notifications | **Only @mentions** | A quiet server is a server people stay in |
| DM from server members | **Off by default** | Prevents DM spam and scam DMs impersonating staff |
| Community features | **Off for now** | Discovery and announcements bring moderators' work; turn on when the server is stable |
| Onboarding questions | *after* the server is settled | Onboarding with two channels is theatre |
| Welcome screen | On, pointing at `#welcome`, `#announcements`, `#open-a-ticket` | |

**AutoMod, all five rules on:** mention spam, message spam, link spam (allow `next-step-studios-official.github.io` and `discord.gg`), blocked words, and suspected spam content.

## 8. What the bot should own, and what it should not

| Owns | Does not own |
| --- | --- |
| Applications and staff review | Verification gates that lock out real people |
| Support tickets and transcripts | Economy, currency and shop (not built, not promised) |
| Announcements and their formatting | Moderation actions a human has not reviewed |
| Config and admin commands | Anything that needs a permission the operator would not grant a person |

**Economy and shop:** treat these as a separate future project. When they exist, they get their own channel and their own policy section — a currency system creates data retention and abuse questions that the current seven documents do not answer. Do not add a placeholder channel for it now; an empty `#shop` invites the question every week.

## 9. Moderation ladder

Use the same sequence every time, and log it in `#staff-log`:

1. **Nothing** — most things need no action. Read it twice before acting once.
2. **Private word** — a DM or a ticket reply explaining the problem.
3. **Message removal** with a note in the channel.
4. **Timeout** — 10 minutes, 1 hour, 1 day. Always time-limited.
5. **Kick** — only for someone who cannot follow the rules and will not discuss it.
6. **Ban** — raids, slurs, piracy, scams, or repeated conduct after a kick.

Never moderate in anger, never argue publicly about a decision, and never use a role you would not explain to the person affected.

## 10. Build order

Do these in order. Each one is usable on its own.

1. Create roles (section 2) and the category/channel skeleton (section 3).
2. Post `#welcome`, `#policies`, and the `#open-a-ticket` panel.
3. Set permissions: `@everyone` read-only in the top category, no Send in `#announcements`.
4. Add the bot, grant the listed permissions, test one ticket end to end.
5. Turn on AutoMod and the verification level.
6. Invite the five or six people who are already involved. Fix what they trip over.
7. Only then publish the invite anywhere.
