# Duplicating Slate

Slate is one file: `src/slate.html` (HTML + CSS + JavaScript, no framework, no build step needed to run it).

## Fastest exact copy
Open `src/slate.html` in any browser, or upload it as a static page anywhere (GitHub Pages, Netlify, Base44 custom page, etc.).
It saves everything to the browser's localStorage, so it works on its own.

## Installable app (PWA, offline)
`python3 tools/build.py` writes `dist/` (index.html, sw.js, manifest, icons, background videos). Host `dist/` as a static site.
`.github/workflows/deploy.yml` does this automatically on GitHub Pages when you push to `main`.

## Accounts and sync (optional)
Sign-in and sync use a Supabase project (see `CLAUDE.md` for the function and table names, `supabase/work_items.sql` for the Work tables).
The URL and publishable key are near the top of the script in `src/slate.html`; replace them with your own project's.
Only `work_items.sql` is saved as a script; the other tables and functions (slate_data, profiles, account_recovery, signin_guard, chore_inbox and their functions) were created directly in the project and are not in this folder. Without a backend the app still works, just without sign-in, sync and chores.

## Mac app
`mac/` has an Electron window around the hosted site plus `build_mac.py`.

## Notes for rebuilding in another tool
`CLAUDE.md` describes every localStorage key, view and rule in plain language, and is the best prompt to hand to another AI builder along with `src/slate.html`.
