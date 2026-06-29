# Inbox Zero
### A Claude Code Skill by [@tenfoldmarc](https://www.instagram.com/tenfoldmarc)

Stop living in your inbox. This skill reads your unread Gmail, sorts every email into Urgent / Needs reply / FYI / Spam, and writes ready-to-send reply drafts — in *your* voice — straight into your Gmail. You open your inbox, glance at the drafts, and hit Send on the ones you like. It can also clear out the junk in one batch.

It runs on the **Gmail connector**, so setup is a single click — no Google Cloud project, no API keys, no Python.

---

## What It Does

1. Reads your most recent unread emails straight from Gmail.
2. Sorts them into four buckets: Urgent, Needs reply, FYI/Newsletter, Spam/Promo.
3. Shows you a clean summary so you see your whole inbox at a glance.
4. Writes a reply for each email that needs one — in *your* voice (learned from your real sent emails on first run), not robot-speak.
5. Walks you through each one: Create draft, Edit, or Skip.
6. Drops the approved replies into your Gmail as proper threaded drafts.
7. Archives or trashes the spam batch if you want, and gives you a final report.

**It never sends email for you.** Every reply lands in your Drafts so the final Send is always your call. That's by design — it's safer, and it's how the Gmail connector works.

---

## Requirements

- A Mac, Linux, or Windows computer
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (or the Claude desktop/web app) installed and working
- A Google account, with the **Gmail connector** turned on (the skill shows you how on first run — it's one click)

That's it. No Google Cloud, no API keys, no Python. The skill walks you through connecting Gmail the first time you run it.

---

## Install

### Step 1 — Open your terminal

**Mac:** Press `Command + Space`, type **Terminal**, hit Enter.
**Windows:** Press `Win + R`, type **cmd**, hit Enter. (If you have Git Bash, use that instead.)
**Linux:** Open your terminal app.

### Step 2 — Run this command

Copy-paste this entire line and hit Enter:

```bash
git clone https://github.com/tenfoldmarc/inbox-zero-skill ~/.claude/skills/inbox-zero
```

You'll see some text scroll by. Wait until it finishes (takes a few seconds).

### Step 3 — Open Claude Code

In the same terminal window, type:

```bash
claude
```

Hit Enter. Claude Code will open.

### Step 4 — Run the skill

Type:

```
/inbox-zero
```

Hit Enter. On your first run, the skill checks that your Gmail connector is on (and shows you how to turn it on if it isn't), then asks how you want your replies to sound. After that, it's instant — just type `/inbox-zero` whenever your inbox is piling up.

---

## Turning on the Gmail connector

If the skill says Gmail isn't connected:

- **Claude desktop or web:** Settings → Connectors → find **Gmail** → Connect → approve in the Google window.
- **Claude Code:** run `/connect` (or open the connector directory), enable **Gmail**, and approve in your browser.

It's a normal Google sign-in. One click and you're done — nothing to configure.

---

## Usage

**Clear a backed-up inbox:**
> `/inbox-zero`
> It pulls your unread mail, shows you "Urgent: 2, Needs reply: 6, FYI: 11, Spam: 4", writes the 8 replies that matter, you approve them one by one, and it archives the 4 junk emails. Open Gmail, the drafts are waiting — hit Send.

**Make the replies sound exactly like you:**
> On first run, the skill sets up your voice. If you already have a voice or brand-voice file, it'll find it and use it. If you don't, it offers to learn from your real sent emails — it reads a handful, picks up how you actually write (your greeting, sign-off, sentence length, the phrases you lean on), and builds a voice profile you can approve and tweak. Prefer to keep it simple? Just give it 2-3 notes instead. You can always hand-edit `~/.claude/skills/inbox-zero/voice.md` later.

**Just triage, don't draft:**
> Run `/inbox-zero`, review the summary, then Skip every draft. You still get a clear picture of what's in your inbox without writing anything.

---

## Updating

To get the latest version:

```bash
cd ~/.claude/skills/inbox-zero && git pull
```

---

## Privacy

This skill talks to your Gmail only through the official Gmail connector, which you authorize yourself with a Google sign-in. Your name and tone preferences are stored in a `config.json` on your own machine and are excluded from git, so they can never be pushed anywhere. This repo contains only the skill instructions — no data, no keys, no access to your account.

---

## Built By

[@tenfoldmarc](https://www.instagram.com/tenfoldmarc) — Follow for daily AI automation walkthroughs. Real systems, not theory.
