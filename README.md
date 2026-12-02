# Abass Sulaimon — Portfolio

A static portfolio site. Plain HTML, CSS and a few lines of JavaScript. No build step.

## Files

- `index.html` — home page
- `work/totalpay.html`, `work/retail-erp.html`, `work/panaceamed.html` — case studies
- `404.html` — not-found page (Vercel serves it automatically)
- `styles.css` — all styles (dark theme)
- `script.js` — mobile menu

## App images

App icons load straight from the Google Play listings, so there is nothing to download.
If a listing changes its images, the matching picture here will stop loading. To avoid that, save the
images into an `images/` folder and point each `<img src>` at the local file.

## Run locally

```bash
npx serve .
```

## Deploy to Vercel

Import the folder or repository into Vercel and deploy with no build command.

## Still to fill in

Search the files for `TODO` and `[` to find every placeholder.

- **Featured visuals**: the three featured apps use drawn diagrams (inline SVG in the HTML), so no screenshots are needed. Swap in real screenshots later if you want.
- **Photo** (optional): swap the `AS` avatar in the hero for your photo.
- **Results**: one line per case study, with real numbers only.
- **Retail ERP**: app name and store links, in `index.html` and `work/retail-erp.html`.
- **Résumé**: add `resume.pdf` to this folder and add a link to it in the header nav.
- **Social preview**: once the site has a domain, add `og:url` and an `og:image` (1200×630) to each page.

Do not publish client screenshots or source code without permission.
