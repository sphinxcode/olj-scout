# OLJ Scout

An OpenClaw skill that scans OnlineJobs.ph for your niche, drafts messages in your voice, and asks for your approval via Telegram before sending anything.

Quiet when there's nothing. Precise when there is.

---

## What It Does

OLJ Scout runs a complete job-hunting pipeline on your behalf:

1. Checks your OLJ inbox for employer replies (priority — signals immediately)
2. Searches the job board using your niche keywords
3. Filters jobs against your skip triggers and rate floor
4. Drafts a message in your voice for each match
5. Sends you a Telegram signal with the draft and asks: **APPROVE / EDIT / SKIP**
6. Sends the approved message via OLJ
7. Logs every action to a CSV file

You define what you're looking for. The scout finds it and waits for your call.

---

## Prerequisites

Before installing:

- **agent-browser CLI** — headless browser the skill uses for all OLJ navigation
  ```bash
  npm install -g agent-browser
  agent-browser install
  ```

- **OpenClaw** — gateway must be running locally ([openclaw.ai](https://openclaw.ai))

- **Telegram bot** — for receiving signals and sending approvals
  1. Open Telegram, message `@BotFather`
  2. Send `/newbot`, follow prompts, save the **bot token**
  3. Send a message to your new bot
  4. Fetch your **chat ID**: `https://api.telegram.org/bot{YOUR_TOKEN}/getUpdates`

- **ClawHub account** — only needed if you want to publish the skill ([clawhub.io](https://clawhub.io)). GitHub account must be at least 1 week old.

---

## Install

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/olj-scout.git

# 2. Move the skill folder into your OpenClaw workspace skills directory
cp -r olj-scout ~/.openclaw/workspace/skills/olj-scout

# 3. Restart the OpenClaw gateway
openclaw gateway restart

# 4. Verify the skill loaded
openclaw skills list
# Should show: olj-scout
```

---

## Setup: Configuring Your Credentials

The skill has no hardcoded credentials. On first run, it detects that `memory/account.json` is missing and enters **Setup Mode** — the AI walks you through configuration.

### How to trigger Setup Mode

Start a conversation with your OpenClaw agent and say:

```
Run the OLJ Scout setup — ask me for my credentials
```

The AI will ask you for:
- Your OLJ email and password
- Your OLJ profile URL (find it at onlinejobs.ph → your profile)
- A session name (default: `olj-scout`)
- Your Telegram bot token
- Your Telegram chat ID

It saves everything to `memory/account.json` (which is `.gitignore`d — never committed).

### After setup: fill in your preferences

Two more files need your input before the first scan:

**`memory/voice-profile.md`** — your message style
```
Open memory/voice-profile.md and fill in:
- What you build (specific stack)
- Your tone and phrases you avoid
- Your contact method (WhatsApp, email, etc.)
- Your cover letter template
```

**`memory/job-audit.md`** — your niche
```
Open memory/job-audit.md and fill in:
- Keywords that match your work (automation, n8n, AI agent, etc.)
- Any additional skip triggers beyond the defaults
- Your minimum rate floor
```

Then run the scout:

```
Run the OLJ Scout
```

---

## Use Cases

### Daily manual scan
```
Run the OLJ Scout
```
Full pipeline: inbox check → board scan → filter → draft → Telegram HITL → CSV log.

### Inbox check only
```
Run the OLJ Scout — inbox only, skip the job board
```
Checks for employer replies and signals via Telegram. Stops before board scan.

### One-shot board search
```
Run the OLJ Scout — skip inbox, scan the board only
```
Skips inbox, runs straight to board scan.

### Scheduled daily run (cron)

Copy the example config into your OpenClaw jobs file:

```bash
# View the example
cat cron-config.example.json

# Add to your OpenClaw schedule file
# Edit ~/.openclaw/schedules/openclaw-jobs.json
# Add the job object from cron-config.example.json into the "jobs" array
# Set "enabled": true
# Change "agentId" to match your workspace
# Change "schedule.tz" to your timezone
```

---

## How It Works

```
Session Init
    ↓
Login (if needed) → Save auth state
    ↓
Check Inbox → Telegram signal if reply found (immediate)
    ↓
Search Job Board (keywords from job-audit.md)
    ↓
Extract Job Listings
    ↓
Filter (skip triggers + applied log dedup + rate floor)
    ↓
Draft Message (voice from voice-profile.md)
    ↓
Telegram HITL → APPROVE / EDIT / SKIP
    ↓
Send via OLJ (on approve) → Append to CSV log
    ↓
End-of-run Telegram summary
```

### Key behaviors

**Memory init guard** — the skill checks for `memory/account.json` before doing anything. If missing, it runs Setup Mode. This means the skill can never run with missing credentials — it always prompts first.

**Session recovery** — if any navigation fails or returns an unexpected URL, the skill retries up to 3 times, then closes and reloads the auth state. If that fails, it does a full re-login.

**Cloudflare handling** — if the site returns a Cloudflare challenge ("Just a moment..."), the skill waits 8 seconds and retries up to 3 times before giving up.

**Telegram HITL** — after drafting, the skill sends you a message with the full draft and waits for your reply. You reply APPROVE, EDIT [your text], or SKIP. Nothing is sent without your explicit approval.

**Append-only CSV log** — every job touched is logged. The file is never overwritten, only appended. On first run, the file is created with the correct headers automatically.

**Silence protocol** — if nothing matches your niche, the scout sends a short end-of-run Telegram summary and stays quiet. No verbose "nothing found" spam in your session.

---

## Customizing Your Scout

### Change your niche keywords

Edit `memory/job-audit.md` → Keywords to Match section. Add or remove keywords. The scout rebuilds the search URL from this list on every run.

### Change your message style

Edit `memory/voice-profile.md`. Update your cover letter format, phrases to avoid, or positioning statement. Takes effect on the next run.

### Change your skip triggers

Edit `memory/job-audit.md` → Skip Triggers section. Add any patterns you've learned to avoid.

### Change your rate floor

Edit `memory/job-audit.md` → Rate Floor section. The scout skips any job that implies below this rate for technical work.

### Enable scheduled runs

See the cron setup in **Use Cases** above.

---

## Publishing to ClawHub

Share your customized scout with others:

```bash
# 1. Install ClawHub CLI
npm i -g clawhub

# 2. Log in (requires GitHub account 1+ week old)
clawhub login

# 3. Get your owner ID (shown after login)
# Update _meta.json: replace "YOUR_CLAWHUB_OWNER_ID" with your actual ID

# 4. Publish
clawhub skill publish ./olj-scout \
  --slug olj-scout \
  --name "OLJ Scout" \
  --version 1.0.0 \
  --tags latest
```

To update a published version:
```bash
clawhub skill publish ./olj-scout \
  --slug olj-scout \
  --name "OLJ Scout" \
  --version 1.1.0 \
  --changelog "Updated filter logic" \
  --tags latest
```

---

## How This Was Built — Design Story

This section explains the patterns behind the skill, not just how to use it.

### Pattern 1: Memory Init Guard

The skill checks for `memory/account.json` before running any logic. If the file is missing, it enters Setup Mode.

This pattern solves a real problem: a skill that requires credentials will fail silently or confusingly if those credentials aren't there. The init guard makes the first-run experience explicit — the AI walks you through setup before anything else runs.

The same pattern applies to all memory files: if the CSV log doesn't exist, the skill creates it with headers before the first append. If the voice profile is empty, the skill stops and asks you to fill it in.

**The rule:** never assume the memory files exist. Always check. Always initialize gracefully.

### Pattern 2: Human in the Loop via Telegram

The scout never sends a message without your approval. It drafts, then signals you via Telegram with the full draft and three options: APPROVE, EDIT, SKIP.

This is intentional. Automated job applications that go out without review create bad impressions — wrong tone, wrong context, wrong timing. The HITL step costs 10 seconds of your attention and protects the quality of every message.

Telegram was chosen because it's async (you can approve from your phone), persistent (the message stays until you act), and already integrated into OpenClaw's delivery system.

The `getUpdates` polling loop is simple: the skill checks for your reply every few seconds after sending the signal. No webhooks required.

### Pattern 3: Self-Recursive Session Recovery

OLJ sessions expire. Cloudflare challenges appear randomly. Navigation fails for reasons outside your control.

The recovery pattern is always the same loop:
1. Retry the same command (maybe it was a blip)
2. Wait and retry again
3. If 3 retries fail → close the browser, reload auth state, re-verify login
4. If auth state load fails → full login from scratch

This loop is embedded at every navigation point. The skill never assumes the previous step's state carried forward. It always verifies.

### Pattern 4: Configuration via Memory Files

Hardcoded keywords and voice rules are brittle — they require editing the skill itself to change anything. Moving configuration to memory files (`job-audit.md`, `voice-profile.md`) makes the skill portable and personal.

You edit the memory files to change what the scout looks for and how it writes. The skill reads them fresh on every run. This also means you can share the skill without sharing your personal configuration — memory files are `.gitignore`d.

### Pattern 5: Append-Only Log

The CSV log is append-only. No row is ever overwritten or deleted.

This matters for a few reasons:
- You can see the full history of what the scout found, drafted, sent, and skipped
- You can grep the log to avoid duplicate applications
- If something goes wrong mid-run, previous entries are preserved
- The log becomes an audit trail you can review to improve your filter rules

The status column (`sent`, `skipped`, `edited_and_sent`, `pending_approval`) gives you signal on how the HITL loop is performing. If you're skipping most drafts, your keyword filter is too broad. If most go through, it's well-tuned.

### The Silence Protocol

When there's nothing worth reporting, the scout says nothing to the main session. A quiet run is a successful run — it means the filter worked and nothing got through that shouldn't have.

This is a deliberate UX decision. Verbose "nothing found today" messages in your main agent session create noise. The Telegram end-of-run summary is enough.
