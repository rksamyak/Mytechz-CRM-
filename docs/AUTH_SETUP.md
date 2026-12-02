# Authentication Setup — MyTechz CRM

Login is **passwordless**: users sign in with **Google** or with a **magic link**
(a one-time sign-in link sent by email). Email + password login has been removed.

> **Current status (2026-12-01):** Google sign-in is **not working yet**: Supabase
> still holds an OAuth Client ID that was deleted in Google Cloud
> (`Error 401: deleted_client`). Login is **temporarily disabled locally** with
> `AUTH_DISABLED=true` until setup is finished. See [Pending](#pending).

---

## How it works

```
Login page ──► Google / magic-link email ──► Supabase Auth ──► /auth/callback ──► CRM
```

1. `/login` shows **Continue with Google** and **Email me a sign-in link**.
2. **Google:** the browser calls `supabase.auth.signInWithOAuth({ provider: "google" })`
   and is sent to Google, then to Supabase.
   **Magic link:** a server action calls `supabase.auth.signInWithOtp()`, which emails
   the user a link.
3. Both end at `/auth/callback?code=…`, which swaps the one-time code for a session
   cookie and redirects into the app.
4. `middleware.ts` refreshes the session on every request and sends signed-out
   visitors to `/login`.
5. A database trigger links a new auth user to the `employees` row with the same
   email (`supabase/migrations/20260914000000_auth.sql`).

### Files

| File | Purpose |
|---|---|
| `components/auth/LoginForm.tsx` | Login UI; Google button (runs in the browser) |
| `app/login/page.tsx` | Login route; passes `next` and `error` to the form |
| `app/login/actions.ts` | `sendMagicLink` and `logout` server actions |
| `app/auth/callback/route.ts` | Exchanges `code` for a session |
| `lib/supabase/middleware.ts` | Session refresh, login gate, `AUTH_DISABLED` switch |
| `lib/supabase/{client,server}.ts` | Browser / server Supabase clients |

---

## Environment variables

`.env.local` (gitignored). Use the same names in Vercel → Settings → Environment Variables.

| Variable | Value |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | `https://aiycgmrubisaxknbeaov.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | `sb_publishable_…` from Supabase → Settings → API Keys |
| `AUTH_DISABLED` | `true` to skip login (temporary, local only). Delete to turn login on. |

> The app uses Supabase project **`aiycgmrubisaxknbeaov`**. The Supabase MCP server
> in `.mcp.json` points at a different project (`wimeqhigtezewnqtsuei`), so make sure
> every setting below is made in the right project.

---

## Setup steps

### A. Google Cloud: create the OAuth client

1. Open https://console.cloud.google.com and select (or create) the project.
2. **Google Auth Platform → Branding → Get started**
   - App name: `MyTechz CRM`, support email, Audience **External**, contact email → **Create**.
3. **Google Auth Platform → Audience**. While **Testing**, add each user's email under
   **Test users**.
4. **Google Auth Platform → Clients → + Create client**
   - Application type: **Web application**
   - **Authorized JavaScript origins**
     - `http://localhost:3000`
     - `https://<your-app>.vercel.app`
   - **Authorized redirect URIs** (exactly):
     - `https://aiycgmrubisaxknbeaov.supabase.co/auth/v1/callback`
   - **Create**, then copy the **Client ID** and **Client Secret** (`GOCSPX-…`).

### B. Supabase: connect Google

5. https://supabase.com/dashboard → project **`aiycgmrubisaxknbeaov`**
   (check that the URL contains `/project/aiycgmrubisaxknbeaov/`).
6. **Authentication → Sign In / Providers → Google**
   - Enable **Sign in with Google**
   - Paste the new **Client ID** and **Client Secret**
   - **Save**
7. **Authentication → URL Configuration**
   - **Site URL:** `https://<your-app>.vercel.app` (or `http://localhost:3000` while testing)
   - **Redirect URLs:**
     - `http://localhost:3000/auth/callback`
     - `https://<your-app>.vercel.app/auth/callback`
   - **Save**

### C. Test

8. Wait 2–5 minutes for Google to register the new client.
9. Remove `AUTH_DISABLED=true` from `.env.local`. The dev server reloads it automatically.
10. Open http://localhost:3000/login, hard-refresh (Cmd+Shift+R), then click **Continue with Google**.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Google "Access blocked", `Error 401: deleted_client` | Supabase has an old Client ID. Paste the new one in step 6 and **Save**. |
| `Error 400: redirect_uri_mismatch` | The redirect URI in step 4 doesn't exactly match `https://aiycgmrubisaxknbeaov.supabase.co/auth/v1/callback`. |
| `Error 403: access_denied` | App is in Testing mode and the email isn't a test user (step 3). |
| Back on `/login?error=callback` | The callback URL isn't in Supabase **Redirect URLs** (step 7), or the link expired. |
| `Failed to fetch` on the Google button | Fixed: Google sign-in now starts in the browser, not in a server action. |
| `Invariant: Expected clientReferenceManifest…` | Corrupt dev cache. Stop the server, `rm -rf .next`, then `npm run dev`. |

**Check what Supabase sends to Google** (shows the Client ID in use):

```bash
curl -s -o /dev/null -w '%{redirect_url}\n' \
  "https://aiycgmrubisaxknbeaov.supabase.co/auth/v1/authorize?provider=google&redirect_to=http://localhost:3000/auth/callback"
```

---

## Pending

- [ ] Create a new Google OAuth client (step 4); the previous one was deleted.
- [ ] Save the new Client ID and Secret in Supabase project `aiycgmrubisaxknbeaov` (step 6).
- [ ] Add redirect URLs in Supabase (step 7).
- [ ] Test Google sign-in locally, then remove `AUTH_DISABLED=true`.
- [ ] Add `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` in Vercel and redeploy (the code was
      renamed from `NEXT_PUBLIC_SUPABASE_ANON_KEY`).
- [ ] **Security:** the live database is readable without logging in (anon policies are
      still active). Apply `supabase/migrations/20260914000000_auth.sql` so only
      signed-in users can read or write data.
- [ ] Optional: turn off **Allow new users to sign up** in Supabase so only invited
      staff can sign in.
