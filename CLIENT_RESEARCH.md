# Client Research — Supreme Pool Service

**Project:** `supreme-pool-service` · **Repo:** `supreme-pool-service-site`
**Client:** Supreme Pool Service — Swimming Pool Cleaning, Maintenance & Repair
**Location:** 421 SW Peach St, Port St. Lucie, FL 34983
**Phone / WhatsApp:** +1 772-333-0287 · **Email:** supremepoolspb@outlook.com
**Website:** `NONE` (no existing website; Google Maps listing only)
**Language:** English
**Prepared:** December 2026

---

## 1. Source Audit

| Source | Status | What was extracted |
|---|---|---|
| `PROJECT_BRIEF.md` | ✅ Read | Business name, category, address, phone, email, hours, goals |
| Google Maps listing (`place_id:ChIJWQUoIPNuvgkRszdkAfl5-io`) | ✅ Verified via public listing data | 4.9★ rating, 33 reviews, address, coordinates (27.316992, -80.369312), Mon–Sat 24h / Sun closed |
| Facebook — `Supreme Pool Service \| Port Saint Lucie FL` | ✅ Fetched public page | Official logo/profile image, 6 job photos, tagline, owner/credential claims, Instagram handle |
| Instagram — `@supremepools_pb` | ✅ Linked from Facebook | Social profile URL for footer (`sameAs`) |
| Client website (`CLIENT_URL`) | N/A | Business has **no website** — this build is its first |

> `public/images/client/` was empty at the start of this run. All `[REAL]` assets below were located and downloaded from the business's own public Facebook page (profile image + photo posts). No real asset was overwritten with stock imagery.

---

## 2. Brand Identity

### Logo
- **File:** `public/images/client/supreme-logo.jpg` (720 × 720, `[REAL]`)
- Circular badge: deep navy field, hibiscus flower (white/red), stylized ocean waves in blue, arched "SUPREME" wordmark in silver-blue, "POOL SERVICE" in aqua, three pool balls (blue/red/blue).
- **Favicon / app icon:** `supreme-logo-180.png`, derived from the real logo.

### Brand colors (sampled from the logo)
| Token | Hex | Use |
|---|---|---|
| Navy | `#041a33` | Primary background, header, footer, body text |
| Deep blue | `#0f5ea8` | Links, icons, secondary accents |
| Aqua | `#16b8d8` | Primary CTA, highlights, waves |
| Light aqua | `#6fe0f2` | Hero accent text, chips |
| Crimson | `#e11d2e` | "Before" labels, logo flower accent |
| Gold | `#f5b73d` | Star ratings |
| Paper | `#f4f9fc` | Alternating section background |

### Typography
- **Headings:** Sora (700/800) — modern, confident, high-legibility.
- **Body:** Inter (400/500/600) — clean and neutral.
- Fallback stack uses system UI fonts for instant first paint.

### Voice
Local, professional, plain-spoken, reliability-first. Emphasizes: CPO certification, licensed & insured, honest pricing, attention to detail, owner accountability.

---

## 3. Extracted Business Facts (used on site)

- **Rating:** 4.9 / 5 from **33** verified Google reviews.
- **Owner:** **Yadrian** — repeatedly named in reviews; CPO certified.
- **Credentials:** CPO (Certified Pool Operator), licensed & insured.
- **Service scope:** Residential **and commercial** pools.
- **Hours:** Monday–Saturday, **open 24 hours**; Sunday closed.
- **Phone / WhatsApp:** 772-333-0287.
- **Email:** supremepoolspb@outlook.com.
- **Service area:** Port St. Lucie and the Treasure Coast.
- **Community:** Facebook bio cites sponsorship of Southwest Little League and St. Lucie All Americans baseball (kept out of primary claims; no unverifiable ranking claims were used).
- **Review themes:** reliability (6), professional team (5), punctuality (5), attention to detail (3), customer satisfaction (3), fair pricing, responsiveness.

### Real review excerpts used (verbatim from public Google reviews)
1. "Yadrian provides excellent weekly pool service and has been very reliable, professional, and knowledgeable… His communication is great, his pricing is fair, and you can tell he genuinely cares about helping his customers." — Sept 2026
2. "Professional, dependable, and easy to work with. The technicians are always courteous and keep our pool in perfect condition." — July 2026
3. "Excellent pool cleaning service with professional technicians and outstanding attention to detail. They keep our pool sparkling clean and perfectly maintained all year round." — July 2026
4. Hero "why us" quote: "Once you meet Yadrian, you'll like him right away. He's a genuinely good guy who takes pride in what he does." — Sept 2026

---

## 4. Asset Table — Every Image Tagged

| File | Dimensions | Tag | Role on site | Source |
|---|---|---|---|---|
| `public/images/client/supreme-logo.jpg` | 720×720 | **[REAL]** | Header, footer, JSON-LD logo | Facebook page profile image (owner-supplied) |
| `public/images/client/supreme-logo-180.png` | 180×180 | **[REAL]** (derivative) | Favicon / apple-touch-icon | Resized from the real logo above |
| `public/images/client/after-crystal-clear-screened-pool.jpg` | 960×960 | **[REAL]** | Hero image | Facebook photo post (owner-uploaded) |
| `public/images/client/before-algae-green-pool.jpg` | 960×960 | **[REAL]** | Before/after slider (before) + gallery | Facebook photo post (owner-uploaded) |
| `public/images/client/after-sparkling-clean-pool.jpg` | 960×960 | **[REAL]** | Before/after slider (after) + gallery + OG image | Facebook photo post (owner-uploaded) |
| `public/images/client/before-green-screened-pool.jpg` | 960×960 | **[REAL]** | Gallery — "Before" | Facebook photo post (owner-uploaded) |
| `public/images/client/before-dark-green-pool.jpg` | 960×960 | **[REAL]** | Gallery — "Before" | Facebook photo post (owner-uploaded) |
| `public/images/client/after-clear-turquoise-pool.jpg` | 960×960 | **[REAL]** | "Why us" feature image + gallery — "After" | Facebook photo post (owner-uploaded) |

### Stock imagery
**None used.** Every photograph and the logo on the site is a genuine Supreme Pool Service asset sourced from the owner's public Facebook presence. `public/images/stock/` was created but remains empty.

> Note: the Facebook CDN URLs are signed and time-limited; the files are stored locally in `public/images/client/` so the site has no external image dependencies. Original page: `https://www.facebook.com/p/Supreme-Pool-Service-61560813170986`.

---

## 5. Content & Conversion Strategy

- **Hero:** 4.9★ proof + CPO/licensed badges + dual CTA (free quote / call) with a real sparkling-pool photo.
- **Trust bar:** rating, certification, insurance, local ownership.
- **Services:** four clear cards — Weekly Cleaning, Chemical Balancing, Equipment Repairs, Green-to-Clean.
- **Real Results:** interactive before/after slider using the actual algae → sparkling pool pair, plus a 6-photo recent-work gallery with lightbox.
- **Why us:** owner-operated story, CPO expertise, detail obsession, fair pricing, 24h availability.
- **Reviews:** rating summary + three verbatim Google review excerpts + link to all 33.
- **Process / Service Area / FAQ:** removes friction and answers local booking objections.
- **Quote form:** service chips + name + neighborhood + notes → one-click pre-filled WhatsApp message (`wa.me/17723330287`), with a pre-filled email fallback (`mailto:supremepoolspb@outlook.com`) and a direct call link.
- **SEO:** descriptive title/meta, Open Graph/Twitter cards, canonical, `LocalBusiness` JSON-LD with `aggregateRating` (4.9/33), address, geo, hours and `sameAs` social profiles.

---

## 6. Deployment Notes

- **Target:** Cloudflare Pages only → `https://supreme-pool-service.pages.dev`
- **No** `wrangler.toml` / `wrangler.jsonc`, **no** Workers deployment.
- **No** `public/admin.html` in this launch — deferred to `/add-admin`.
- Data-driven: all copy, services, reviews, gallery and contact details live in `public/data/content.json`.
