# Town and service pages: how to add them to the repo

Everything in this folder goes into the **root of the GitHub repo** (the same level as `index.html` and `img/`). No new images are needed; the pages use the photos already in `img/`.

## Files

| File | What it is | Where it goes |
|---|---|---|
| `index.html` | Your homepage, updated: town chips and service links now open the new pages, plus a "See all service areas" link and a footer link | Replace the existing `index.html` |
| `service-areas.html` | New hub page listing all 17 towns | Repo root (new) |
| `well-pump-repair-<town>-fl.html` (17 files) | One page per town | Repo root (new) |
| 15 service pages, e.g. `pressure-tank-replacement.html`, `well-pump-repair.html` | One page per service, same URLs as the old site | Repo root (new) |
| `vercel.json` | Tells Vercel to serve `well-pump-repair-lake-city-fl.html` at `/well-pump-repair-lake-city-fl` (no `.html`) | Repo root (new) |
| `sitemap.xml` | Lists the homepage, hub and 17 town pages for Google | Repo root (new) |
| `README.md` | This note | Optional, can skip |

## Upload steps

1. In GitHub, open the repo, click **Add file → Upload files**.
2. Drag in every file from this folder (allow it to replace `index.html`).
3. Commit to `main`. Vercel redeploys automatically.
4. Check one page, e.g. `https://<your-vercel-domain>/well-pump-repair-lake-city-fl`.

## Why these URLs

The pages keep the old Squarespace slugs (for example `/well-pump-repair-lake-city-fl`), so when the domain moves to Vercel, Google sees the same addresses and the rankings carry over. Gainesville had no page on the old site; it is new at `/well-pump-repair-gainesville-fl`.

`cleanUrls` in `vercel.json` is what makes the URLs work without `.html`. Opening the files straight from your computer works for reading, but links between pages only work once deployed.

## Things to know

- Canonical tags, schema and the sitemap point at `https://www.perry-pumprepairservice.com/...`, matching the homepage. That is right for when the domain moves over.
- About, Financing, Blog, Privacy and Terms links still point to the old site until those pages are rebuilt.
- Service pages: old pricing sections and dollar figures were removed (only $0 diagnostic and $200 pre-purchase inspection remain), and every poly/PE-100 drop-pipe mention was removed or changed to Schedule 80 PVC.
- Content comes only from the old site's town pages. Copy repeated on every town page was cut; each page keeps its town's local sections. Phone is (352) 474-7142 everywhere, and the only prices shown are the $0 diagnostic and the $200 pre-purchase inspection.
