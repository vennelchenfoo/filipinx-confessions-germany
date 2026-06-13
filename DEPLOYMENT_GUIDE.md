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
-- Pins table: anonymous location submissions
create table pins (
  id bigint generated always as identity primary key,
  lat double precision not null,
  lng double precision not null,
  city text not null,
  occupation text,
  generation text,
  issue text not null,
  contact text,
  tags text[],                       -- optional; reserved for future filtering (frontend doesn't set it yet)
  created_at timestamptz default now()
);

-- Messages table: anonymous chat (single 'general' room for now; 'room' allows more later)
create table messages (
  id bigint generated always as identity primary key,
  room text not null default 'general',
  nickname text not null,
  text text not null,
  created_at timestamptz default now()
);

-- Flags table: moderation flags on pins or messages
create table flags (
  id bigint generated always as identity primary key,
  target_type text not null check (target_type in ('pin','message')),
  target_id bigint not null,
  reason text,
  created_at timestamptz default now()
);

-- Enable Row Level Security
alter table pins enable row level security;
alter table messages enable row level security;
alter table flags enable row level security;

-- Allow anyone (anon) to read and insert — auto-publish model
create policy "Anyone can read pins" on pins for select using (true);
create policy "Anyone can insert pins" on pins for insert with check (true);

create policy "Anyone can read messages" on messages for select using (true);
create policy "Anyone can insert messages" on messages for insert with check (true);

create policy "Anyone can read flags" on flags for select using (true);
create policy "Anyone can insert flags" on flags for insert with check (true);

-- No update/delete policies = no one (except the service role) can edit or delete rows.

-- Enable Realtime so pins, chat, and flags update live for everyone
alter publication supabase_realtime add table pins, messages, flags;
```

**To do this with Claude Code**, paste this prompt (it will run the SQL via the Supabase MCP):

> "Using the Supabase MCP, create the `pins`, `messages`, and `flags` tables with the schema and RLS policies in DEPLOYMENT_GUIDE.md Part 4, then add `pins`, `messages`, and `flags` to the `supabase_realtime` publication."

> 🔓 **About the security model — read this before launch.** `select using (true)` means anyone with the (public) anon key can read *every* row directly, and `insert with check (true)` means anyone can insert pins, messages, and flags with **no rate limit and no captcha**. The frontend hides flagged pins, but that filter is **client-side only and bypassable** — and because anyone can insert flags, a bad actor could "flag-bomb" legitimate pins to hide them. For a small community prototype this is an acceptable trade-off. If abuse becomes a problem, the real fix is a `status` column on `pins`/`messages` (`'visible'`/`'hidden'`) where the read policy is `using (status = 'visible')` and only an admin (service role / Supabase dashboard) can change it — see *Ongoing maintenance*.

---

## Part 5 — Connect the frontend (already refactored)

The refactor is **already implemented** in `portal_prototype.html`. It includes:

- Supabase JS client via CDN, with **automatic fallback to local demo mode** if keys are missing or the backend is unreachable.
- Pins and flags read from / written to Supabase, with a live `postgres_changes` subscription so the map, tally, and feed update for everyone without a refresh.
- An **anonymous chat room** (`messages` table) with the same realtime pattern, a per-browser anonymous nickname (e.g. `Kabayan482`, stored in localStorage, reshuffleable), and a **live "online now" count via Supabase Realtime Presence**.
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

- **Moderation (real, not client-side):** the current model hides flagged pins in the browser, which is bypassable. For genuine moderation, add a `status text default 'visible'` column to `pins` (and `messages`), change the read policy to `using (status = 'visible')`, and flip rows to `'hidden'` only from the Supabase dashboard (service role). Consider giving Migrante Germany admins a Supabase login (table-editor role) to review flags and hide content.
- **Spam / abuse:** anonymous insert has no rate limit. If spam appears, options include a lightweight captcha, a Supabase Edge Function that rate-limits inserts, or moving inserts behind a function instead of direct table access.
- **Costs:** Supabase free tier gives 500 MB database + generous bandwidth — plenty for this stage. (The widely-quoted "50k MAU" figure is the *Auth* limit; this app uses no auth, so the DB size and bandwidth are the real ceilings.) Revisit if it grows.
- **Custom domain:** Netlify supports custom domains (e.g. `tambayan.migrantegermany.org`) with free auto-SSL, if Migrante Germany wants to brand it later.
- **Rate limits:** the Nominatim geocoding search has a usage policy (max ~1 request/second, no heavy automated use) — fine for normal user traffic, but don't batch-geocode through it.
- **Chat history:** the page loads the last 100 messages per room. If you ever want the chat to auto-trim, add a scheduled job (Supabase cron) to delete old `messages` rows.
