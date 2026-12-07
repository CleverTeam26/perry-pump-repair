# Perry-Pump homepage mockup: before vs after

Open `index.html` in a browser (it needs the `img/` folder beside it). Built 7 Dec 2026 from the homepage brand audit, the brand kit and the business-info sheet.

## The numbers

| | Live homepage (audit, 7 Dec 2026) | Mockup |
|---|---|---|
| Images per visit | 35–40 MB | about 0.4 MB (9 WebP files) |
| Requests | 178–200 | about 15 (HTML, 9 images, Google Fonts); map loads only when tapped |
| HTML | 1.1 MB, 379 inline style blocks, 24 inline scripts | 52 KB (15 KB gzipped), 1 stylesheet, 2 tiny scripts |
| DOM elements | 4,329 | 640 |
| Page height desktop / mobile | 22,700 / 38,000 px | about 8,600 / 15,500 px (about 60% shorter) |
| Sections | 22 | 12, in the audit's proposed order |
| Third-party hosts | 14 | 1 (Google Fonts) |
| Call button on the first phone screen | No | Yes: header "Call" button plus a fixed bottom bar on every screen |

## The 17 audit recommendations

| # | Recommendation | In the mockup |
|---|---|---|
| 1 | One phone number, no swap script | Only (352) 320-2412, written straight into the HTML. No 474-7142, no 619 number, no swap script. |
| 2 | Mobile tap-to-call | "Call" in the sticky mobile header, plus a fixed bottom bar: "Call (352) 320-2412 · Book online". The hero button shows the number. |
| 3 | 4.9★ / 133, not "Google 5.0" | "4.9 · 133 Google reviews" everywhere. "5.0" appears nowhere. |
| 4 | Valid structured data | Full HomeAndConstructionBusiness JSON-LD (name, address, phone, geo, hours, 17 cities, licence, memberships, rating, logo, image, sameAs incl. GBP). FAQPage matches the 8 visible questions word for word. Both parse as valid JSON. No review-widget schema call. |
| 5 | Compressed images | 11 real photos re-exported as WebP at display size (13–130 KB each). The logo is 400 px (20 KB). Width and height are set on every image so nothing jumps. |
| 6 | Copy and template errors | No "contact form below" dead end, no "Button" label, no "STEP" labels, no bare-number H2s. Pricing has its own heading. The FAQ H2 sits above its questions. The footer says "Free service call · $0 diagnostic". |
| 7 | Title, meta, og:image | Title: "Well Pump Repair Gainesville, FL \| Perry-Pump" (45 chars). Meta description: 152 characters with offer, rating and phone. og:image: a 1000×525 photo of Eric with the rig (https). |
| 8 | Restructure to about 11 sections | 12 sections. The 5 repeat credential blocks, the stat tiles and the second map are gone. NCF wells, Four technical topics and Seven questions are left for deeper pages. |
| 9 | Quick request form near the top | "Request a callback": name, phone, "What's happening?" dropdown, right after the hero. |
| 10 | Reviews and offer move up | Offer is section 3, reviews section 4, with 3 real recent Google reviews (first name + initial). |
| 11 | Hero renders without scripts | Hero is plain HTML with no fade-ins. The hero image is preloaded with fetchpriority=high. There are no scroll animations anywhere. |
| 12 | Cut script weight | No icon fonts (one inline SVG sprite instead), no Elfsight, no review iframes, one map that loads only on tap. |
| 13 | One visual system | One card style (white, 12 px radius, hairline border), navy instead of black, sentence-case card titles and FAQ questions, real job photos only (no AI images). |
| 14 | Navigable services and cities | Static grid of all 15 services (Fountain included) with keyword anchors. All 17 city pills link to their city pages. Symptom cards link to service pages. |
| 15 | Measure the funnel | Not visible in a mockup. Every call, booking and form link is a plain tag, so GA4 click events can be added at build time. |
| 16 | Dedicated lead paths | "Realtors & home buyers: $200 flat pre-purchase inspection" card. The after-hours path is the callback form, since no texting line is published. |
| 17 | Off-site NAP consistency | Off-site work (GBP, Yelp, directories). The mockup uses one name, address and phone throughout, matching the schema. |

## Section order

Trust bar and header → Hero → Offer + callback form → Reviews → What's wrong with your well? → Services (15) → How it works (4 steps) → Typical pricing + realtor inspection → Meet Eric + recent work → Service area + NAP + map → FAQ → 3 blog guides → Final CTA + message form → Footer with NAP and hours.

## Decisions to check before this goes live

- **City count:** 17 is used everywhere (the Financing page's Williston/Bryceville and the Contact page's "22-city" are not used).
- **Pressure switch:** shown as "about $300" (one page says $400).
- **"Office visits by appointment"** is kept next to the address so the listing doesn't read as a walk-in shop.
- **Review count:** 133 is the Google count from the audit. The live widget now shows 138 across all platforms, so confirm the current Google count before launch.
- **Forms** are mockups: they show a thank-you note and send nothing. They need a real handler (Squarespace form or Housecall Pro).
- **Absolute URLs** for og:image, logo and schema assume the images will be hosted at `/img/` on the live site. Change them to wherever the files end up.
