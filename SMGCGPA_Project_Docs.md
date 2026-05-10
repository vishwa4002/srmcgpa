# SMGCGPA Calculator - Project Documentation

## Live URL
https://smgcgpa.online (after deployment)

## Local Dev
```bash
npm run dev       # http://localhost:3000
npm run build     # Production build
npm run start     # Production server
```

---

## Project Structure

```
smgcgpacalculator/
├── app/                          # Next.js App Router pages
│   ├── layout.tsx                # Root layout (SEO, fonts, providers)
│   ├── page.tsx                  # Homepage
│   ├── globals.css               # Design system CSS
│   ├── sitemap.ts                # Auto XML sitemap
│   ├── robots.ts                 # robots.txt
│   ├── not-found.tsx             # Custom 404
│   ├── gpa-calculator/page.tsx   # GPA Calculator page
│   ├── cgpa-calculator/page.tsx  # CGPA Calculator page
│   ├── gpa-to-percentage/page.tsx
│   ├── cgpa-to-percentage/page.tsx
│   ├── srm-grading-system/page.tsx
│   ├── how-gpa-works/page.tsx
│   ├── how-cgpa-works/page.tsx
│   ├── blog/page.tsx             # Blog listing
│   ├── faq/page.tsx              # FAQ page (schema)
│   ├── about/page.tsx
│   ├── contact/page.tsx          # Contact form
│   ├── privacy-policy/page.tsx
│   ├── terms/page.tsx
│   ├── disclaimer/page.tsx
│   ├── cookie-policy/page.tsx
│   └── sitemap-page/page.tsx
├── components/
│   ├── layout/
│   │   ├── Header.tsx + Header.module.css  # Sticky nav, dark mode, mobile menu
│   │   └── Footer.tsx + Footer.module.css  # Footer with all links
│   ├── calculators/
│   │   ├── GPACalculator.tsx     # Full GPA calculator
│   │   ├── CGPACalculator.tsx    # CGPA with semester rows
│   │   └── PercentageCalculator.tsx  # GPA/CGPA to %
│   ├── ui/
│   │   ├── FAQAccordion.tsx      # Reusable FAQ accordion
│   │   ├── CookieBanner.tsx      # GDPR cookie consent
│   │   └── ScrollProgress.tsx    # Top progress bar
│   └── providers/
│       ├── ThemeProvider.tsx     # Dark/light mode context
│       └── ServiceWorkerRegistration.tsx  # PWA SW
└── public/
    ├── manifest.json             # PWA manifest
    └── sw.js                     # Service worker
```

---

## SRM Grading System (Implemented)

| Grade | Points | Marks Range |
|-------|--------|-------------|
| O     | 10     | 91–100      |
| A+    | 9      | 81–90       |
| A     | 8      | 71–80       |
| B+    | 7      | 61–70       |
| B     | 6      | 56–60       |
| C     | 5      | 50–55       |
| F     | 0      | Below 50    |
| Ab    | 0      | Absent      |

**GPA Formula:** `GPA = Sum(Grade Points × Credits) / Sum(Credits)`  
**CGPA Formula:** `CGPA = Sum(Semester GPA × Semester Credits) / Total Credits`  
**Percentage:** `Percentage = GPA or CGPA × 9.5`

---

## SEO Implementation

- **Metadata** — Per-page title, description, canonical, OG, Twitter card
- **Schema Markup** — Organization, WebSite, SoftwareApplication, FAQPage, BreadcrumbList, WebApplication
- **Sitemap** — Auto-generated at `/sitemap.xml` via `app/sitemap.ts`
- **robots.txt** — Auto-generated via `app/robots.ts`
- **Breadcrumbs** — On every tool and content page
- **Semantic HTML** — `<article>`, `<section>`, `<nav>`, `<header>`, `<footer>`, `<main>`, `<time>`, `<ol>` for breadcrumbs
- **H1-H6 hierarchy** — One H1 per page, logical nesting

---

## AdSense Compliance Checklist

- [x] About Us page
- [x] Contact page with form
- [x] Privacy Policy page
- [x] Terms & Conditions
- [x] Disclaimer (non-affiliation clearly stated)
- [x] Cookie Policy
- [x] Original educational content on every page
- [x] No thin/scraped content
- [x] Fast loading (Next.js optimized)
- [x] GDPR cookie consent banner
- [x] Proper navigation
- [x] No misleading content

### Recommended Ad Placements
1. **Below hero section** on homepage — `<div id="ad-hero-bottom">`
2. **Below calculator results** — After result-box is shown
3. **Between content sections** on blog posts
4. **Sidebar** on desktop calculator pages (if sidebar added)
5. **In-article** — Within educational blog content
6. **Footer area** — Above disclaimer

---

## PWA Setup

- `public/manifest.json` — App manifest with name, icons, shortcuts
- `public/sw.js` — Service worker with cache-first strategy
- `ServiceWorkerRegistration.tsx` — Registers SW on client load
- Offline fallback to homepage cached version

### Adding PWA Icons
Create icon PNG files in `public/icons/`:
- icon-72x72.png, icon-96x96.png, icon-128x128.png
- icon-144x144.png, icon-152x152.png, icon-192x192.png
- icon-384x384.png, icon-512x512.png

Use a tool like realfavicongenerator.net to generate all sizes.

---

## Analytics Setup

### Google Analytics 4
Add to `app/layout.tsx` head:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Google Search Console
- Add `verification: { google: 'YOUR_CODE' }` to layout.tsx metadata (already placeholder present)

### Microsoft Clarity
```html
<script>
  (function(c,l,a,r,i,t,y){...})(window, document, "clarity", "script", "YOUR_ID");
</script>
```

---

## Security Headers (Implemented via next.config.ts)
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

---

## Deployment to Vercel (Recommended)

```bash
npm install -g vercel
vercel --prod
```

Set environment variables in Vercel dashboard if needed.

### cPanel / Shared Hosting (Static Export)
To deploy to shared hosting:
1. Add `output: 'export'` to `next.config.ts`
2. Run `npm run build`
3. Upload contents of `out/` folder to `public_html`
4. Add `.htaccess` for clean URLs

---

## Maintenance & Scaling

### Adding New Blog Posts
1. Create `app/blog/[slug]/page.tsx` with article schema
2. Add slug to `app/sitemap.ts` blogPosts array
3. Add post to `app/blog/page.tsx` blogPosts array

### Adding New Universities
1. Create `app/[university-name]-gpa-calculator/page.tsx`
2. Create grading constants file in `lib/grading/`
3. Update sitemap and navigation

### Future Features Roadmap
- [ ] Student login with saved semester history
- [ ] Grade prediction calculator
- [ ] Subject-wise improvement tracker
- [ ] Scholarship eligibility checker
- [ ] PDF report generation
- [ ] SGPA vs CGPA comparison charts
