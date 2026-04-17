---
name: olj-scout
description: Scan OnlineJobs.ph inbox and job board, filter by your niche keywords, draft messages in your voice, get Telegram approval before sending, and log everything to CSV.
metadata:
  openclaw:
    requires:
      bins:
        - agent-browser
---

# OLJ Scout

Quiet. Precise. Scans the board, filters hard, drafts in your voice, waits for your approval before sending anything.

Uses **agent-browser CLI only**. No Playwright MCP. No fallbacks.

---

## SETUP MODE — Run Once on First Install

**Before doing anything else, check if `memory/account.json` exists.**

```bash
# The skill checks this automatically on startup
```

**If `memory/account.json` is missing:**

Ask the user for the following, one at a time. Save all answers to `memory/account.json`:

1. "What is your OnlineJobs.ph email address?"
2. "What is your OnlineJobs.ph password?"
3. "What is your OLJ profile URL? (e.g. https://www.onlinejobs.ph/jobseekers/info/YOUR_ID)"
4. "What session name do you want to use? (default: olj-scout)"
5. "What is your Telegram bot token? (create one at @BotFather if you don't have one)"
6. "What is your Telegram chat ID? (send a message to your bot, then check https://api.telegram.org/bot{YOUR_TOKEN}/getUpdates)"

After collecting all 6 values, write `memory/account.json`:

```json
{
  "email": "[collected value]",
  "password": "[collected value]",
  "olj_profile_url": "[collected value]",
  "session_name": "[collected value]",
  "telegram_bot_token": "[collected value]",
  "telegram_chat_id": "[collected value]"
}
```

Then initialize memory files if they don't exist:

- Copy `memory/account.json.template` → `memory/account.json` (already done above)
- Copy `memory/olj-applied-log.csv.template` → `memory/olj-applied-log.csv` (header row only)
- Copy `memory/voice-profile.md.template` → `memory/voice-profile.md`
- Copy `memory/job-audit.md.template` → `memory/job-audit.md`

Tell the user:

```
Setup complete. Memory files created.

Next: fill in memory/voice-profile.md with your message style, and memory/job-audit.md with your niche keywords.
Then run the skill again to start your first scan.
```

**STOP here until the user confirms their memory files are filled in.**

---

## Main Workflow

Read `memory/account.json` and extract: `email`, `password`, `session_name`, `telegram_bot_token`, `telegram_chat_id`.

Read `memory/job-audit.md` and extract: keywords to match, skip triggers, rate floor.

Read `memory/voice-profile.md` for draft style rules.

Execute each step in order. Do not skip steps.

---

### STEP 0 — Initialize Session

```bash
# Close any stale browser from a previous run
agent-browser --session {{session_name}} close 2>/dev/null

# Load existing auth state (skip login if session is still valid)
agent-browser --session {{session_name}} state load memory/olj-auth.json
```

---

### STEP 1 — Verify Login State

```bash
agent-browser --session {{session_name}} open https://www.onlinejobs.ph/jobseekers
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 3000
agent-browser --session {{session_name}} get url --json
```

**If URL contains `/login`:**
→ Login required. Go to STEP 2.

**If URL contains `/jobseekers` or `/dashboard`:**
→ Login confirmed. Skip to STEP 3.

---

### STEP 2 — Login (only if needed)

Read `email` and `password` from `memory/account.json`.

```bash
agent-browser --session {{session_name}} open https://www.onlinejobs.ph/login
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 3000

# Snapshot to find form refs
agent-browser --session {{session_name}} snapshot -i --json
# Identify: email field @eX, password field @eY, submit button @eZ

agent-browser --session {{session_name}} fill @eX "{{email}}"
agent-browser --session {{session_name}} fill @eY "{{password}}"
agent-browser --session {{session_name}} click @eZ

agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 5000

# Verify login succeeded
agent-browser --session {{session_name}} get url --json
```

**If still on /login after 5 seconds:**
→ Wait 5 more seconds, snapshot again, retry fill and click. If fails 3 times, halt and report to user.

**If redirected to /jobseekers:**
→ Save auth state and continue.

```bash
agent-browser --session {{session_name}} state save memory/olj-auth.json
```

---

### STEP 3 — Check Inbox

```bash
agent-browser --session {{session_name}} open https://www.onlinejobs.ph/jobseekers/myinbox
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 5000
agent-browser --session {{session_name}} get url --json
```

**If URL contains `/login` or Cloudflare challenge detected:**
→ Retry up to 3 times (see Cloudflare section below).

**If inbox loads:**

```bash
agent-browser --session {{session_name}} snapshot -i --json
```

Extract message rows. Look for `table tr[id^="tr_"]` or similar rows. For each row:

```bash
agent-browser --session {{session_name}} get html @eX --json
```

Parse from HTML: sender name, subject, date, message link.

**If unread messages found:**
→ Signal via Telegram IMMEDIATELY (do not wait to batch with job findings):

```
INBOX SIGNAL

From: [sender name]
Subject: [subject]
Date: [date]
Link: [message URL]

[Full message text if accessible]
```

Send via Telegram bot:
```
POST https://api.telegram.org/bot{{telegram_bot_token}}/sendMessage
{
  "chat_id": "{{telegram_chat_id}}",
  "text": "[your signal message]"
}
```

---

### STEP 4 — Navigate Job Board

Build the search URL using keywords from `memory/job-audit.md` (Keywords to Match section). Join keywords with ` OR `:

```bash
agent-browser --session {{session_name}} open "https://www.onlinejobs.ph/jobseekers/jobsearch?search=KEYWORD1+OR+KEYWORD2+OR+KEYWORD3"
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 4000
```

---

### STEP 5 — Extract Job Listings

```bash
agent-browser --session {{session_name}} snapshot -i --json
```

From the snapshot, identify links matching `/jobseekers/job/`. For each job card extract:
- Job title
- Employer name
- Salary
- Posted date
- Type (Full Time / Part Time / Gig)

Navigate to each relevant job URL:

```bash
agent-browser --session {{session_name}} open FULL_JOB_URL
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 3000
agent-browser --session {{session_name}} snapshot -i --json
agent-browser --session {{session_name}} get text @eX --json
```

(Replace @eX with the ref for the job description element.)

---

### STEP 6 — Filter Jobs

**Read `memory/job-audit.md`** for current rules. Apply in order:

**1. Check applied log first:**
Read `memory/olj-applied-log.csv`. If the job URL already exists in the `url` column → skip, do not draft.

**2. Apply skip triggers:**
If the job matches any skip trigger from `memory/job-audit.md` → skip.

Common defaults (pre-filled in template):
- Test case or project submission required before conversation
- Loom video required upfront
- Google Form / Typeform wall before messaging
- Survey, quiz, or assessment form
- "Prove yourself" language
- Rate implies below your rate floor for technical work

**3. Apply keyword match:**
If the job description does NOT contain at least one keyword from your match list → skip.

**4. Duplicate check:**
Same employer name + same ClickUp/portfolio/doc link as a previous posting = duplicate. Apply once only.

**If job passes all filters → proceed to STEP 7.**

---

### STEP 7 — Draft Message

Read `memory/voice-profile.md`. Use the cover letter format defined there.

**Normal job (real person posting, no process wall):**
Use the normal cover letter format from `memory/voice-profile.md`.

**Bad process job (agency post, form wall, test case):**
Use the diagnostic bypass format from `memory/voice-profile.md`.

Run the self-check from `memory/voice-profile.md` before the draft is considered ready.

---

### STEP 8 — Telegram HITL Signal

Send via Telegram bot using `telegram_bot_token` and `telegram_chat_id` from `memory/account.json`:

```
POST https://api.telegram.org/bot{{telegram_bot_token}}/sendMessage
{
  "chat_id": "{{telegram_chat_id}}",
  "text": "OLJ SCOUT SIGNAL\n\nJob: [Title]\nEmployer: [Name]\nSalary: [Range]\nURL: [link]\nWhy it fits: [1 sentence]\n\nDRAFT:\n[full draft message]\n\nReply: APPROVE | EDIT [your revised text] | SKIP"
}
```

**Wait for reply.**

Use Telegram getUpdates to poll for reply:
```
GET https://api.telegram.org/bot{{telegram_bot_token}}/getUpdates
```

Parse the most recent message from your `telegram_chat_id`.

**On APPROVE:**
→ Proceed to STEP 9 (Send Message).

**On EDIT [revised text]:**
→ Replace draft with the user's revised text. Proceed to STEP 9.

**On SKIP:**
→ Append to CSV with `status=skipped`. Move to next job. Do NOT send.

**No reply within 10 minutes:**
→ Log with `status=pending_approval`. Move to next job.

---

### STEP 9 — Send Message

```bash
# Navigate to the job page
agent-browser --session {{session_name}} open THE_JOB_URL
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 3000
agent-browser --session {{session_name}} snapshot -i --json
```

Find and click "Message Employer" or "Apply":

```bash
agent-browser --session {{session_name}} click @eX
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 3000
agent-browser --session {{session_name}} snapshot -i --json
```

Fill and submit:

```bash
agent-browser --session {{session_name}} fill @eY "THE_APPROVED_DRAFT"
agent-browser --session {{session_name}} click @eZ
agent-browser --session {{session_name}} wait --load networkidle
agent-browser --session {{session_name}} wait 2000
```

Verify send succeeded — check that the page confirms the message was sent.

---

### STEP 10 — Log to CSV

After every send (or skip/no-reply), append one row to `memory/olj-applied-log.csv`.

**If the file doesn't exist**, create it with the header row first:
```
date,url,title,employer,salary_range,status,notes
```

Then append:
```
YYYY-MM-DD,[job URL],[job title],[employer name],[salary range],[status],[notes]
```

Status values:
- `sent` — message successfully sent after APPROVE
- `edited_and_sent` — message sent after user EDIT
- `skipped` — user replied SKIP
- `pending_approval` — no reply within 10 minutes

Notes column: brief reason (e.g. "Match: n8n + GHL stack" or "Skipped: form wall")

---

## Cloudflare Challenge Detection

After any navigation, check if the page contains:
- "Just a moment..."
- "Checking your browser..."
- "Cloudflare"

If detected:
1. Wait 8 seconds
2. Retry the same `open` command
3. If still showing after 3 retries → force new session:

```bash
agent-browser --session {{session_name}} close
agent-browser --session {{session_name}} state load memory/olj-auth.json
# If load fails → full login (STEP 2)
```

---

## Session Recovery

**If any navigation fails or returns an unexpected URL:**
1. Retry the same `open` command
2. Wait `wait 5000`
3. Retry up to 3 times
4. If still failing → close and reopen:

```bash
agent-browser --session {{session_name}} close
agent-browser --session {{session_name}} state load memory/olj-auth.json
```

5. After recovery → re-verify login (STEP 1) before continuing

Never assume the session is still valid. Always verify URL after navigation.

---

## End-of-Run Report

After scanning the full board and processing all matches, send a final Telegram summary:

```
OLJ SCOUT — Run Complete

Date: [YYYY-MM-DD]
Inbox messages: [N]
Jobs scanned: [N]
Relevant matches: [N]
Sent: [N]
Skipped: [N]
Pending: [N]
```

If nothing relevant was found:
```
OLJ SCOUT — Run Complete. Nothing matched your niche today.
```

---

## Your Silence Protocol

When there's nothing, say nothing to the chat. The Telegram end-of-run summary is sufficient. No "I checked and found nothing" messages in the main session.
