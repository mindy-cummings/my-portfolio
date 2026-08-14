# Mindy Cummings — Portfolio

Personal portfolio site for **Mindy Cummings**, AI Data Annotation & Model Evaluation Specialist.

Static HTML/CSS/JS — no build step, no dependencies, no framework. Deploys straight to GitHub Pages.

---

## Live site

Once Pages is enabled: **https://mindy-cummings.github.io/my-portfolio/**

---

## Deploying to GitHub Pages

From the folder containing these files:

```bash
git init
git add .
git commit -m "Add portfolio site"
git branch -M main
git remote add origin https://github.com/mindy-cummings/my-portfolio.git
git push -u origin main --force
```

> `--force` is only needed the first time, to replace the repo's initial README commit.

Then on GitHub:

1. Go to the repo → **Settings** → **Pages**
2. Under *Build and deployment* → **Source**: `Deploy from a branch`
3. **Branch**: `main`, folder: `/ (root)` → **Save**
4. Wait ~60 seconds, then reload. The URL appears at the top of that page.

---

## Custom domain (optional)

1. Buy a domain (e.g. `mindycummings.com`)
2. At your registrar, add DNS records:
   - Four `A` records for the apex domain pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` for `www` pointing to `mindy-cummings.github.io`
3. In repo **Settings → Pages → Custom domain**, enter the domain and save
4. Tick **Enforce HTTPS** once the certificate is issued (can take up to 24h)

---

## File structure

```
my-portfolio/
├── index.html                      # entire page — all content lives here
├── assets/
│   ├── styles.css                  # all styling
│   ├── script.js                   # nav, scroll reveal, footer year
│   └── Mindy-Cummings-Resume.pdf   # linked from the hero "Download résumé" button
├── robots.txt
├── sitemap.xml
├── .nojekyll                       # tells Pages to serve files as-is
└── README.md
```

---

## Editing content

All text is in `index.html`, in plain HTML, in the order it appears on the page. Search for the
section you want in the comment banners (`<!-- ====== ABOUT ====== -->`) and edit the text between
the tags. No compiling — save, commit, push, and the live site updates in about a minute.

**Common edits:**

| What | Where |
|---|---|
| Email address | Search `mindyc.198@outlook.com` — appears twice |
| Availability badge | The `.hero-meta` list in the hero section |
| Add a job | Copy a whole `<li class="tl-item">` block in the timeline |
| Add a skill tag | Add an `<li>` inside any `<ul class="tags">` |
| Colors | `:root` variables at the top of `assets/styles.css` |
| Replace résumé | Overwrite `assets/Mindy-Cummings-Resume.pdf` (keep the filename) |

To change the accent color site-wide, edit these three lines in `styles.css`:

```css
--accent:#b45309;        /* main accent — links, headings, buttons on hover */
--accent-soft:#fef3c7;   /* tinted backgrounds */
--accent-line:#fcd34d;   /* bullets and small details */
```

---

## Local preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. (Or just double-click `index.html`.)

---

## Notes

- Home street address is intentionally omitted — the site shows "Aubrey, Texas · Remote" only.
- Responsive down to 320px; tested layout breakpoints at 980px and 760px.
- Accessible: skip link, keyboard-navigable menu, visible focus rings, honors
  `prefers-reduced-motion`, semantic landmarks.
- Includes a print stylesheet — the page prints cleanly as a résumé-style document.
- No analytics, cookies, trackers, or external requests. Fully self-contained.

---

### Suggested next steps

- Add a professional headshot to the hero
- Add 2–3 anonymized case studies ("a rubric I designed", "an annotation error class I caught")
- Add LinkedIn / GitHub links to the contact section
