# DHVANI — Coming Soon site

A single-page, Bone-palette teaser for **dhvani.agency**, built to host free on **GitHub Pages** and point at your Hostinger domain.

Live preview locally: just open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit `http://localhost:8000`.

---

## What's in here

| File | Purpose |
|------|---------|
| `index.html` | The whole site (HTML + CSS + a little JS, self-contained) |
| `404.html` | Branded "not found" page GitHub Pages serves automatically |
| `CNAME` | Tells GitHub Pages the custom domain is `dhvani.agency` |
| `og-image.jpg` | Link-preview image for WhatsApp / iMessage / X / LinkedIn |
| `favicon.svg`, `apple-touch-icon.png` | Browser + home-screen icons |
| `robots.txt`, `sitemap.xml` | Basic SEO |

**Fonts** are the real brand faces, loaded from Google Fonts: Cormorant Garamond (display), Manrope (text), Tiro Devanagari Hindi (ध्वनि).
**Colours:** Ink `#0E0E14` · Bone `#EDE6D6` · Sindoor `#B23128`.

---

## 1 · Put it on GitHub (free hosting)

Create a new **public** repository on GitHub (any name, e.g. `dhvani-site`). Then, from inside this folder:

```bash
git init
git add -A
git commit -m "Initial commit — DHVANI coming-soon site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Build and deployment → Source: “Deploy from a branch” → Branch: `main` / `/ (root)` → Save.**

Within ~1 minute your site is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

---

## 2 · Point dhvani.agency at it (Hostinger DNS)

The `CNAME` file already sets the custom domain. You just need DNS.

**In GitHub** → Settings → Pages → *Custom domain* → confirm `dhvani.agency` → Save. Tick **Enforce HTTPS** once it becomes available (after DNS resolves).

**In Hostinger** → hPanel → *Domains → DNS / Nameservers → DNS Zone*. Add these records (and remove any default parking `A`/`AAAA` records on `@` that conflict):

| Type | Name | Value |
|------|------|-------|
| A | @ | `185.199.108.153` |
| A | @ | `185.199.109.153` |
| A | @ | `185.199.110.153` |
| A | @ | `185.199.111.153` |
| CNAME | www | `YOUR-USERNAME.github.io` |

Optional IPv6 (recommended) — add four `AAAA` records on `@`:
`2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

DNS propagation takes anywhere from ~10 minutes to a few hours. After it resolves, enable **Enforce HTTPS** in GitHub Pages. Done.

> If you'd rather keep your domain on Hostinger's own nameservers and just verify everything is right, the four `A` records above are the only must-haves for the apex domain.

---

## 3 · Editing later

- **Email / copy / links:** open `index.html`. The headline ("Say less. Resonate longer."), the intro line, and `hello@dhvani.agency` / `@the.dhvani` are all plain text near the top of the `<body>` and in the footer.
- **Share image:** replace `og-image.jpg` (keep it 1200×630).
- Commit and `git push` — GitHub Pages redeploys automatically.

---

## 4 · The enquiry form

Right now the form **opens the visitor's email app** with their message pre-filled to `hello@dhvani.agency` — no backend, nothing to maintain.

Want submissions to land **directly in an inbox** instead? Use [Formspree](https://formspree.io) (free tier):

1. Create a form there; copy your endpoint (looks like `https://formspree.io/f/abcdwxyz`).
2. In `index.html`, change the form tag to:
   ```html
   <form id="enquiry-form" action="https://formspree.io/f/abcdwxyz" method="POST">
   ```
3. Delete the `<script>…mailto…</script>` block at the bottom (so the form posts to Formspree instead of opening the mail app).

---

*Say less. Resonate longer.*
