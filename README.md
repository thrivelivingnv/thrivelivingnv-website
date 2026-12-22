# Thrive Living Website

Static website for **Thrive Living, LLC** — shared living (host home) and Supported Living
Arrangement (SLA) services in development in Las Vegas / Henderson, Nevada.

Live at **https://www.thrivelivingnv.com** (root domain redirects to `www`).

## How deployment works

- This repo is connected to Vercel (team `thrivelivingnv`, project `thrivelivingnv-website`,
  framework preset **Other / static**, root directory = repo root).
- **Push to `main` → Vercel auto-deploys.** No build step.
- Domain `thrivelivingnv.com` is registered at Porkbun; DNS points to Vercel
  (A `@` → Vercel, CNAME `www` → Vercel). Email forwarding for `jer@thrivelivingnv.com`
  is handled by Porkbun MX records — do not remove MX/SPF records when editing DNS.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Single-page homepage (hero, services, host homes, families, about, FAQ, contact) with SEO meta + JSON-LD schema |
| `assets/styles.css` | All styling (system font stack, no external dependencies) |
| `assets/favicon.svg` | Site icon |
| `robots.txt` | Crawler rules + sitemap pointer |
| `sitemap.xml` | Sitemap (update when pages are added) |

## How to edit

1. Edit `index.html` for copy/sections, `assets/styles.css` for design.
2. Keep one `<h1>` per page, descriptive headings, and alt/aria labels for accessibility.
3. If FAQ text changes, update the matching `FAQPage` JSON-LD in `index.html` so schema
   matches visible content.
4. Accuracy rule: Desert Regional Center (DRC) provider certification is **pending**.
   Do not claim certified/approved provider status, placements, rates, or timelines until
   certification is confirmed in writing.
5. Commit and push to `main`; Vercel deploys automatically. Check the deployment in the
   Vercel dashboard if anything looks off.

## Adding a blog later

The homepage is structured so a blog can be added without a rebuild:

1. Create a `blog/` folder with one HTML file per post, e.g. `blog/host-home-nevada-guide.html`,
   plus a `blog/index.html` listing page. Reuse the header/footer markup and
   `assets/styles.css` (adjust relative paths, e.g. `../assets/styles.css`).
2. Each post gets its own SEO metadata: unique `<title>`, meta description, canonical URL
   (`https://www.thrivelivingnv.com/blog/<slug>.html`), Open Graph/Twitter tags, and
   `BlogPosting` JSON-LD (headline, author, datePublished, description).
3. Add a "Blog" link to the header/footer nav in `index.html` and in each post.
4. Add each new URL to `sitemap.xml` with its publish date as `<lastmod>`.
5. Link to posts from relevant homepage sections, and link posts back to the homepage
   sections (host application, families, contact) — internal linking helps SEO/AEO/GEO.
6. Push to `main` to deploy, same as any other change.

## Contact on site

- Email: jer@thrivelivingnv.com
- Phone: (801) 885-6132
- Location shown publicly: Las Vegas, Nevada (no home address)
