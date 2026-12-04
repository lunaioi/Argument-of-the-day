# Argument of the Day

One argument a day. Two sides. Pick one, see who agrees, and post your card.

| File | What it is |
|---|---|
| `index.html` | The whole website |
| `questions.json` | 56 daily arguments that rotate forever, plus 12 holiday specials |
| `schema.sql` | The database setup for free accounts and live vote counts |

---

## Part A: Put the site online (GitHub Pages, free, about 10 minutes)

1. Go to **github.com** and tap **Sign up**. Make a free account and confirm your email.
2. Tap **+** (top right), then **New repository**.
   - Repository name: `argument-of-the-day`
   - Choose **Public**
   - Tick **Add a README file**
   - Tap **Create repository**
3. Add the files:
   - In the **Files** app, tap the zip to unzip it.
   - On the repository page, tap **Add file**, then **Upload files**, then **choose your files**.
   - Pick `index.html`, `questions.json`, `schema.sql` and `README.md`.
   - Tap **Commit changes**.
4. Tap **Settings**, then **Pages** (in the left menu, or under the menu button on iPad).
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - Set **Branch** to `main` and the folder to `/ (root)`.
   - Tap **Save**.
5. Wait 1 or 2 minutes and refresh. Your link appears at the top: `https://YOUR-USERNAME.github.io/argument-of-the-day/`

The site is now public. Votes stay on each person's phone until Part B is done.

## Part B: Switch on accounts and live votes (Supabase, free, about 15 minutes)

1. Go to **supabase.com** and tap **Start your project**. Sign in with your GitHub account.
2. Tap **New project**:
   - Name: `argument-of-the-day`
   - Database password: tap **Generate a password** and save it in Notes. You won't need it day to day.
   - Region: **West EU (London)**
   - Tap **Create new project** and wait about 2 minutes.
3. Load the database setup:
   - On GitHub, open `schema.sql` and tap the **copy** button (two squares) above the code.
   - In Supabase, tap **SQL Editor** in the left bar, then **New query**.
   - Paste, then tap **Run**. You should see **Success. No rows returned**. If it asks you to confirm, confirm.
4. Go to **Authentication**, then **Sign In / Providers**:
   - Turn **Allow anonymous sign-ins** ON. This lets guests vote.
   - Open **Email** and turn **Confirm email** OFF. Accounts then work straight away without an email service.
   - Tap **Save**.
5. Go to **Authentication**, then **URL Configuration**, and put your GitHub Pages link in **Site URL**. Save.
6. Get your two keys:
   - **Project Settings** (cog icon), then **API Keys**: copy the **Publishable key** (starts with `sb_publishable_`).
   - **Project Settings**, then **Data API**: copy the **Project URL** (looks like `https://abcd1234.supabase.co`).
   - Both are made to be public, so they're safe to share or paste.
   - **Never** share the **Secret** / `service_role` key.
7. In `index.html`, find `CONFIG` near the top of the script and paste the keys in. Or send them to Claude and it will do it.
   ```js
   supabaseUrl:"https://abcd1234.supabase.co",
   supabaseAnonKey:"sb_publishable_...",
   siteLabel:"your-username.github.io/argument-of-the-day"
   ```
   Then upload the new `index.html` to GitHub again: **Add file**, then **Upload files**.
8. Test it on your phone:
   - Vote, then tap **Free account** and create one.
   - In Supabase, **Authentication → Users** should show you, and **Table Editor → votes** should show your vote.

## Before you go viral

- **Rate limits:** in Supabase, go to **Authentication → Rate Limits** and raise **anonymous sign-ins** and **sign-ups/sign-ins** per hour. People on the same phone network share an address, and the defaults are low.
- **Password resets:** these need an email sender. When you're ready, buy a domain and connect **Resend** under **Authentication → Emails → SMTP Settings**.
- **Privacy:** you're collecting emails, so add a short privacy note saying what you store and how to delete it.
- **Bots:** turn on CAPTCHA under **Authentication → Attack Protection** if spam starts.

## Questions

- **Daily rotation:** `daily` runs in order from Monday 30 Nov 2026 (`LAUNCH` in `index.html`) and loops forever. Each lap counts as a fresh vote. Add more to the end of the list any time.
- **Specials:** `special` items take over on their date every year. `date` is `MM-DD`, and `occasion` shows on the page and the card.
  Current specials: Christmas Eve, Christmas Day, Boxing Day, New Year's Eve, New Year's Day, New Year gym, Dry January, Valentine's, April Fools', Back to school, Halloween, Bonfire Night.
- **Spice:** 1 is Brain breaker, 2 is Heated, 3 is Friendship ender.
- **Traits** (used for the weekly type): Realist, Rebel, Romantic, Rulebook, Blunt, Diplomat, Lone, Loyal.
- Spicy, but no race, religion or party politics.
