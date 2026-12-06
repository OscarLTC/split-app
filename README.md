# Split App

Split a restaurant bill and collect each guest's share through a link or QR code.

The host enters the dishes, marks which ones are shared and publishes the bill. Guests pay their part from the link, and the host watches the progress update in real time.

**[Live demo →](https://split-app-gules-six.vercel.app)**

Built with React, Vite and Supabase (Postgres, Realtime and Row Level Security).

## Host flow (3 steps)

1. **Add dishes:** name, quantity and price, entered in a form.
2. **Manage:** mark the dishes that are split, for example the birthday person's order. The "split between" count fills itself in from the dishes that are still active, and you can edit it.
3. **Publish:** generates a link and a QR code, saves the bill to Supabase and shows live progress. When every dish is paid, the bill is marked as **completed**.

## Project structure

- `src/pages/Admin.jsx`: host view (the 3 steps)
- `src/pages/Guest.jsx`: guest view (`/pay?id=...`)
- `src/lib/split.js`: split logic (flatten dishes, divide, totals)
- `src/lib/supabase.js`: Supabase client (reads `.env`)
- `schema.sql`: `bills` and `payments` tables for Supabase
- `_legacy/`: earlier plain-HTML version (reference only)

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
```

You need a `.env` file with your Supabase credentials (see `.env.example`):

```
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...
VITE_ADMIN_PASSCODE=        # optional, gates the host view
```

> The `anon key` is public and safe to use in the browser, because the real security lives in the RLS policies in `schema.sql`. Never put the `service_role` key here.

### Database

One time only: in Supabase, open **SQL Editor**, paste `schema.sql` and click **Run**. It creates `bills` and `payments` and enables Realtime and the permissions.

---

## Deploy to Vercel

1. Push the repo to GitHub and **Import** it in Vercel, which detects Vite automatically.
2. Under **Settings → Environment Variables**, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` with your values.
3. Deploy. `vercel.json` already includes the SPA rewrite so `/pay` works.

---

## Roadmap

- Import dishes from a **photo of the receipt** (OCR/AI).
- Optionally adjust to the receipt's actual total (tip or service charge) by prorating it.
