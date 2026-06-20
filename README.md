# EyeCareHub — Static HTML Template

Professional directory-website UI for an eye-care clinic database.
Built with **Tailwind CSS (CDN)** + **Google Fonts (Fraunces + Inter)** — no build step required.

## Pages included (11)

| File | Purpose |
|---|---|
| `index.html` | Home / landing |
| `country.html` | Browse by country (13 countries) |
| `state.html` | India → states grid |
| `city.html` | City listing page (Patan) — hospital list, filters, map, lead form |
| `specialty.html` | Specialty × city (LASIK in Patan) — cost table, clinics, quote form |
| `hospital.html` | Hospital detail page (Ami Eye Hospital) — gallery, doctors, hours, reviews, JSON-LD schema |
| `claim.html` | For Hospitals — claim profile / pricing plans |
| `about.html` | About / editorial principles / team |
| `contact.html` | Contact form & details |
| `blog.html` | Insights index |
| `blog-post.html` | Blog article template |

## Design system

- **Display:** Fraunces (serif, editorial)
- **Body:** Inter
- **Palette:** Ink #0a2424 · Teal scale · Coral #e8624a · Cream #faf7f2
- **AdSense slots:** marked with hashed `ad-slot` placeholders (leaderboard, 300×250 rectangle, mobile anchor)

## SEO baked in

- Per-page `<title>`, meta description, OG tags
- Breadcrumbs on every nested page
- Sample `MedicalBusiness` JSON-LD on the hospital detail page
- Clean directory-style routing pattern (`/india/gujarat/patan/ami-eye-hospital`)

## How to use

Open any `.html` file in a browser — that's it. To deploy, upload the folder to any static host (Netlify, Vercel, Cloudflare Pages, S3 + CloudFront).

To wire up real data, replace the mock hospital cards with templated output from your database (Django, Next.js, etc.) keeping the existing HTML/CSS class structure.
