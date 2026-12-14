# Town and service pages: how to add them to the repo

Everything in this folder goes into the **root of the GitHub repo** (the same level as `index.html` and `img/`). No new images are needed; the pages use the photos already in `img/`.

## Files

| File | What it is | Where it goes |
|---|---|---|
| `index.html` | Your homepage, updated: town chips and service links now open the new pages, plus a "See all service areas" link and a footer link | Replace the existing `index.html` |
| `service-areas.html` | New hub page listing all 17 towns | Repo root (new) |
| `services.html`, `pricing.html`, `about.html`, `faq.html` | The top-menu pages (Services, Pricing, About Eric, FAQ) | Repo root (new) |
| `well-pump-repair-<town>-fl.html` (17 files) | One page per town | Repo root (new) |
| 15 service pages, e.g. `pressure-tank-replacement.html`, `well-pump-repair.html` | One page per service, same URLs as the old site | Repo root (new) |
| `vercel.json` | Tells Vercel to serve `well-pump-repair-lake-city-fl.html` at `/well-pump-repair-lake-city-fl` (no `.html`), and redirects the old `/financing` and `/home` addresses | Repo root (new) |
| `blog.html` | Blog listing at `/blog`, all posts newest first | Repo root (new) |
| `blog/` folder (110 files) | One page per blog post, same URLs as the old site, e.g. `/blog/why-does-my-well-pump-short-cycle` | Upload the whole `blog` folder to the repo root |
| `img/blog/` folder (110 images) | Blog post photos | Goes inside your existing `img` folder |
| `privacy-policy.html`, `terms-of-service.html` | Privacy and Terms pages | Repo root (new) |
| `sitemap.xml` | Lists all 151 pages for Google | Repo root (replace) |
| `README.md` | This note | Optional, can skip |

## Upload steps

1. In GitHub, open the repo, click **Add file → Upload files**.
2. Drag in every file and folder from this folder, including `blog/` and `img/blog/` (allow it to replace `index.html`, `vercel.json` and `sitemap.xml`).
   GitHub's uploader takes at most 100 files per commit, so do it in batches: the root files first, then the `blog` folder in two halves, then `img/blog` in two halves.
3. Commit to `main`. Vercel redeploys automatically.
4. Check one page, e.g. `https://<your-vercel-domain>/well-pump-repair-lake-city-fl`.

## Why these URLs

The pages keep the old Squarespace slugs (for example `/well-pump-repair-lake-city-fl`), so when the domain moves to Vercel, Google sees the same addresses and the rankings carry over. Gainesville had no page on the old site; it is new at `/well-pump-repair-gainesville-fl`.

`cleanUrls` in `vercel.json` is what makes the URLs work without `.html`. Opening the files straight from your computer works for reading, but links between pages only work once deployed.

## Things to know

- Canonical tags, schema and the sitemap point at `https://www.perry-pumprepairservice.com/...`, matching the homepage. That is right for when the domain moves over.
- No page links to the old site any more. Financing lives on the Pricing page.
- Blog: 110 of the 112 old posts were rebuilt. The two Workhorse solar pump posts were left out because they say Perry-Pump installs solar pumps, which conflicts with the site saying it does not; they redirect to `/blog`. Sentences claiming 24/7 service and the poly-pipe sentences were removed.
- `vercel.json` also redirects old `/contact` (to the homepage contact section), `/gallery` (to the homepage) and the 12 old service-plus-town pages (e.g. `/jet-pump-repair-starke-fl`) to the matching service page, so no old address 404s.
- Service pages: old pricing sections and dollar figures were removed (only $0 diagnostic and $200 pre-purchase inspection remain), and every poly/PE-100 drop-pipe mention was removed or changed to Schedule 80 PVC.
- Content comes only from the old site's town pages. Copy repeated on every town page was cut; each page keeps its town's local sections. Phone is (352) 474-7142 everywhere, and the only prices shown are the $0 diagnostic and the $200 pre-purchase inspection.
