# Going Live: Filipinx Confessions in Germany
## Setup Guide — Supabase + Netlify + Claude Code (with Supabase MCP)

This guide takes `portal_prototype.html` from a localStorage-only prototype to a live, shared, multi-user site hosted for free — with an **anonymous map of stories** and an **anonymous chat room with a live "online now" count**.

> **Good news:** the frontend refactor is already done. `portal_prototype.html` already talks to Supabase (pins, flags, chat, presence) and safely falls back to a local demo when no keys are set. You mostly need to (1) create the Supabase project, (2) paste two values into the file, and (3) deploy.

---

## Overview of the stack

| Layer | Tool | Purpose |
|---|---|---|
| Frontend hosting | **Netlify** (free tier) | Free static hosting + auto-deploy on every git push |
| Backend / database | Supabase (free tier) | Postgres DB + Realtime for pins, chat messages, flags, and presence |
| Build/refactor agent | Claude Code + Supabase MCP | Creates the schema, manages the DB, verifies queries directly |

**How the page behaves:** until you paste real Supabase keys, the page runs in **local demo mode** (seed pins + browser-only chat). The moment valid keys are present and the tables exist, it goes **live** — pins and chat sync in real time across all visitors, and the chat shows how many people are online.

---

## Part 1 — Create the Supabase project

1. Go to [supabase.com](https://supabase.com) → sign up / log in (GitHub login is easiest).
2. Click **New Project**.
   - Name: `filipinx-confessions-germany`
   - Database password: generate and save it somewhere safe (you won't need it day-to-day, but keep it).
   - Region: choose **Central EU (Frankfurt) / `eu-central-1`** — closest to your users in Germany.
3. Wait ~2 minutes for provisioning.
4. Once ready, go to **Project Settings → API**. Note down:
   - **Project URL** (e.g. `https://xxxxxxxx.supabase.co`)
   - **anon public key** (safe to expose in frontend code — it only allows what your Row Level Security policies allow)

Keep these two values handy — they go into the frontend in Part 5.

---

## Part 2 — Get a Supabase Personal Access Token (for MCP)

Claude Code needs its own token to manage your project via MCP (this is separate from the anon key).

1. In Supabase, click your profile icon (top right) → **Account Settings** → **Access Tokens**.
2. Click **Generate new token**, name it `claude-code-mcp`, and copy the token immediately (it's shown only once).
3. Also grab your **Project Ref** — the random string in your project URL: `https://<project-ref>.supabase.co`.

You now have four values total. Two are public, two are secret:

| Value | Where it's used | Secret? |
|---|---|---|
| Project URL | frontend (`portal_prototype.html`) | No |
| anon public key | frontend (`portal_prototype.html`) | No |
| Project Ref | MCP config | No (it's in the public URL anyway) |
| Personal Access Token | MCP config only | **Yes — never commit it** |

---

## Part 3 — Connect the Supabase MCP to Claude Code

This lets Claude Code create the tables and verify everything for you.

1. From your project folder, run (fill in your two values):
   ```bash
   claude mcp add supabase \
     -e SUPABASE_ACCESS_TOKEN=<your-personal-access-token> \
     -- npx -y @supabase/mcp-server-supabase@latest --project-ref=<your-project-ref>
   ```
   This writes the server into Claude Code's config. If you prefer to edit config by hand, add this to a project-level `.mcp.json` (or `~/.claude.json`):
   ```json
   {
     "mcpServers": {
       "supabase": {
         "command": "npx",
         "args": [
           "-y",
           "@supabase/mcp-server-supabase@latest",
           "--project-ref=<your-project-ref>"
         ],
         "env": {
           "SUPABASE_ACCESS_TOKEN": "<your-personal-access-token>"
         }
       }
     }
   }
   ```
2. Restart Claude Code. Run `/mcp` to confirm `supabase` shows as **connected**.
3. Test it: ask *"list my Supabase tables"* — on a brand-new project it returns an empty list.

> ⚠️ **Keep the access token out of git.** If your `.mcp.json` contains the token, add it to `.gitignore` (Part 6 does this). The Part 6 `git add` only stages specific files, so the token won't be committed by accident — but the `.gitignore` is your safety net.
>
> 💡 After the schema is set up, you can re-run the `add` command with an extra `--read-only` flag so Claude Code can read your DB but not modify it day-to-day.

---

## Part 4 — Define the database schema

Easiest path: have Claude Code do this via MCP. Otherwise, paste the SQL below into Supabase's **SQL Editor** and run it.

```sql
-- Pins: anonymous location submissions. Coordinates are rounded to ~town level
-- in the frontend before insert, so an exact address is never stored.
create table pins (
  id bigint generated always as identity primary key,
  lat double precision not null,
  lng double precision not null,
  city text not null,
  occupation text,
  generation text,
  issue text not null,
  tags text[],                       -- optional; reserved for future filtering
  status text not null default 'visible' check (status in ('visible','hidden')),
  created_at timestamptz default now()
);

-- Contacts: WRITE-ONLY. Submitters can insert; no one (anon) can ever read.
-- Only the service role (Supabase dashboard / admins) can read these. This keeps
-- the "kept private, never shown publicly" promise true even via the raw API.
create table pin_contacts (
  id bigint generated always as identity primary key,
  pin_id bigint references pins(id) on delete cascade,
  contact text not null check (char_length(contact) <= 200),
  created_at timestamptz default now()
);

-- Messages: anonymous chat (single 'general' room for now; 'room' allows more later)
create table messages (
  id bigint generated always as identity primary key,
  room text not null default 'general',
  nickname text not null,
  text text not null,
  status text not null default 'visible' check (status in ('visible','hidden')),
  created_at timestamptz default now()
);

-- Flags: moderation REPORTS on pins or messages (admins review and act on them)
create table flags (
  id bigint generated always as identity primary key,
  target_type text not null check (target_type in ('pin','message')),
  target_id bigint not null,
  reason text,
  created_at timestamptz default now()
);

create index messages_room_created_idx on messages (room, created_at);
create index flags_target_idx on flags (target_type, target_id);

-- Row Level Security
alter table pins enable row level security;
alter table pin_contacts enable row level security;
alter table messages enable row level security;
alter table flags enable row level security;

-- Public READ is limited to VISIBLE rows; hidden = moderated out, never sent to clients
create policy "Anyone can read visible pins" on pins for select using (status = 'visible');
create policy "Anyone can insert pins" on pins for insert with check (true);

create policy "Anyone can read visible messages" on messages for select using (status = 'visible');
create policy "Anyone can insert messages" on messages for insert with check (true);

-- Reports: anyone can submit one; reading the report list is fine (no PII in it)
create policy "Anyone can read flags" on flags for select using (true);
create policy "Anyone can insert flags" on flags for insert with check (true);

-- Contacts: insert-only. NO select/update/delete policy => admins (service role) only.
create policy "Anyone can submit a contact" on pin_contacts for insert with check (true);

-- No update/delete policies anywhere = anon can never edit or delete a row.
-- Admins moderate from the dashboard (service role bypasses RLS): set status='hidden'.

-- Anti-abuse: bound payload sizes so a script can't insert giant rows
alter table pins add constraint pins_issue_len check (char_length(issue) <= 5000);
alter table pins add constraint pins_city_len check (char_length(city) <= 120);
alter table messages add constraint messages_text_len check (char_length(text) <= 1000);
alter table messages add constraint messages_nickname_len check (char_length(nickname) <= 60);

-- Realtime: stream new pins + chat to all clients
alter publication supabase_realtime add table pins, messages;
```

**To do this with Claude Code**, paste this prompt (it will run the SQL via the Supabase MCP):

> "Using the Supabase MCP, create the `pins`, `pin_contacts`, `messages`, and `flags` tables exactly as in DEPLOYMENT_GUIDE.md Part 4, then add `pins` and `messages` to the `supabase_realtime` publication."

> 🔒 **Security model (what's enforced).** Reads are limited to `status = 'visible'` rows, so admin-hidden content is never sent to any client. The **`contact` field is write-only** — submitters can insert it but no one with the public anon key can read it (verified by probing the live API). Anyone can insert pins/messages/reports (the intended anonymous auto-publish model), but **no one can update or delete** — only the service role (dashboard) can, which is how admins moderate. Length limits cap abusive payloads. **Residual risk:** there is still no rate limit / captcha on inserts, so high-volume spam is possible — add Cloudflare Turnstile or a rate-limiting Edge Function if it becomes a problem.

---

## Part 5 — Connect the frontend (already refactored)

The refactor is **already implemented** in `portal_prototype.html`. It includes:

- Supabase JS client via CDN, with **automatic fallback to local demo mode** if keys are missing or the backend is unreachable.
- Pins read from / written to Supabase, with a live `postgres_changes` subscription so the map, tally, and feed update for everyone without a refresh.
- An **anonymous chat room** (`messages` table) with the same realtime pattern, a per-browser anonymous nickname (e.g. `Kabayan482`, stored in localStorage, reshuffleable), and a **live "online now" count via Supabase Realtime Presence**.
- **Privacy hardening:** map coordinates are rounded to ~town level before insert; the optional contact info is written to the read-protected `pin_contacts` table; the 🚩 button files a moderation **report** (admins hide via the dashboard) rather than letting any visitor hide content.
- **HTML escaping** on all user-supplied content (pins + chat) to prevent stored-XSS now that content is shared between users.

**All you do is paste your two public values.** Open `portal_prototype.html` and edit the top of the `<script>` block:

```js
const SUPABASE_URL = "https://YOUR-PROJECT-REF.supabase.co"; // ← your Project URL (Part 1)
const SUPABASE_ANON_KEY = "YOUR-ANON-PUBLIC-KEY";            // ← your anon public key (Part 1)
```

Save and reload. The footer should switch from *"Demo mode…"* to *"Live …"*, and the chat note should drop its demo warning. (Or just ask Claude Code: *"paste my Supabase URL and anon key into portal_prototype.html"* and give it the values.)

You can ask Claude Code to verify end-to-end via MCP, e.g.: *"insert a test pin and a test chat message via the Supabase MCP, then confirm the page shows them."*

---

## Part 6 — Push to GitHub, then connect Netlify (git-based deploy)

### 6a. Prepare and push the repo

1. Create a new GitHub repo (e.g. `filipinx-confessions-germany`), public or private — both work with Netlify.
2. Rename `portal_prototype.html` to `index.html` (this is what Netlify serves at the site root):
   ```bash
   mv portal_prototype.html index.html
   ```
3. Create a `.gitignore` so secrets and junk never get committed:
   ```bash
   printf '.mcp.json\n.DS_Store\nnode_modules/\n' > .gitignore
   ```
4. Commit and push:
   ```bash
   git init
   git add index.html DEPLOYMENT_GUIDE.md .gitignore
   git commit -m "Initial live version with Supabase backend + anonymous chat"
   git branch -M main
   git remote add origin https://github.com/<your-username>/filipinx-confessions-germany.git
   git push -u origin main
   ```
   (The `.docx` / `.pdf` / `.odt` source documents in this folder are intentionally not staged.)

### 6b. Connect Netlify to the repo

1. Go to [app.netlify.com](https://app.netlify.com) and log in (use **"Sign up with GitHub"** — this also handles authorization).
2. Click **"Add new site"** → **"Import an existing project"**.
3. Choose **GitHub** as the provider. Approve the authorization popup the first time (you can limit it to just this one repo via "Only select repositories").
4. Pick `filipinx-confessions-germany` from the repo list.
5. On the "Site settings" screen:
   - **Branch to deploy**: `main`
   - **Base directory**: leave blank
   - **Build command**: leave blank (no build step for plain HTML/JS)
   - **Publish directory**: leave blank (or `.`) — the repo root, since `index.html` lives there
6. Click **"Deploy site"**. Netlify publishes it in ~10–20 seconds.

### 6c. Site name / URL

Netlify auto-generates a random subdomain like:

```
https://chic-curie-481726.netlify.app
```

It's live and HTTPS immediately, but not memorable. To clean it up:

1. **Site configuration → General → Site details → Change site name**.
2. Enter e.g. `filipinx-confessions-germany` or `tambayan-germany` (must be globally unique across Netlify — if taken, try `filipinx-confessions-de`).
3. Your URL becomes:
   ```
   https://filipinx-confessions-germany.netlify.app
   ```

**Custom domain** (e.g. `confessions.migrantegermany.org`) later: **Domain management → Add a domain** → follow the DNS instructions (A record + CNAME, or delegate DNS to Netlify). Free SSL is provisioned automatically within minutes.

### 6d. Auto-redeploy on push

On by default — every `git push` to `main` triggers a new deploy (see the **Deploys** tab, usually live within ~30 seconds). No extra setup.

---

## Part 7 — Verify it's live and working

1. Open the **Netlify URL** on two different devices/browsers (or a normal + incognito window).
2. **Pins:** drop a pin or search a location on one — confirm it appears on the other within a few seconds (Realtime).
3. **Chat:** send a message in the chat from one device — confirm it appears live on the other. Confirm the **"online" count** rises when the second tab is open and drops when you close it.
4. **Anonymity check:** confirm the chat shows only auto-generated nicknames (e.g. `Kabayan482`) and never asks for a name or login. The 🎲 button gives a fresh anonymous name.
5. Check the Supabase dashboard → **Table Editor** to confirm rows are being written to `pins` and `messages`.
6. Final cleanup before public launch — ask Claude Code: *"Using the Supabase MCP, check `pins` and `messages` for any test/dummy rows from our testing and delete them."*

---

## Ongoing maintenance notes

### Admin & moderation runbook

You moderate everything from the **Supabase dashboard**, which uses the service role and bypasses RLS — no admin login is built into the public site (by design; there are no accounts there). To give a Migrante Germany colleague access: **Supabase → Project Settings → Team → Invite** (they get the same dashboard powers).

- **Hide a pin or message (recommended):** **Table Editor → `pins`** (or `messages`) → find the row → set **`status`** to `hidden` → save. It disappears for everyone instantly on their next load, and is never sent over the API/Realtime again. To restore, set it back to `visible`. (Hiding > deleting — it's reversible and keeps a record.)
- **Review reports:** **Table Editor → `flags`** shows what visitors reported (`target_type` = `pin`/`message`, `target_id` = the row id). Look up that id in `pins`/`messages` and decide whether to hide it.
- **Read a submitter's contact info:** **Table Editor → `pin_contacts`** (only visible to you as admin). Join on `pin_id` to see which pin it belongs to, or run in the SQL Editor:
  `select p.city, p.issue, c.contact from pins p join pin_contacts c on c.pin_id = p.id order by c.created_at desc;`
- **Delete spam permanently:** Table Editor → select the row(s) → delete. Deleting a pin also removes its contact (cascade).
- **Bulk actions / queries:** the **SQL Editor** handles everything Table Editor can't, e.g. hide all pins from a spammer, or wipe test rows before launch:
  `delete from messages where text ilike '%spam phrase%';`
- **Spam / abuse (residual risk):** inserts still have no rate limit or captcha. If you get flooded, add **Cloudflare Turnstile** (free) on the submit/chat actions, or route inserts through a rate-limiting **Supabase Edge Function** instead of direct table writes.
- **Costs:** Supabase free tier gives 500 MB database + generous bandwidth — plenty for this stage. (The widely-quoted "50k MAU" figure is the *Auth* limit; this app uses no auth, so the DB size and bandwidth are the real ceilings.) Revisit if it grows.
- **Custom domain:** Netlify supports custom domains (e.g. `tambayan.migrantegermany.org`) with free auto-SSL, if Migrante Germany wants to brand it later.
- **Rate limits:** the Nominatim geocoding search has a usage policy (max ~1 request/second, no heavy automated use) — fine for normal user traffic, but don't batch-geocode through it.
- **Chat history:** the page loads the last 100 messages per room. If you ever want the chat to auto-trim, add a scheduled job (Supabase cron) to delete old `messages` rows.
