# Showrov Ghosh Roy — Portfolio

Modern minimal portfolio inspired by the Portavia design direction: light & dark themes, smooth scroll reveals, sticky-stacking project cards, custom cursor, and a big contact CTA. Pure HTML/CSS/JS — no build step.

## 1. Add your assets

- Copy your photo to `assets/images/picture.jpg` (from your old repo's assets folder). If it's missing, the site shows an "SGR" placeholder automatically.
- Add project screenshots as `assets/images/project-1.jpg`, `project-2.jpg`, `project-3.jpg`. Until then, each card shows a clean gradient placeholder.

## 2. Edit your content

Everything lives in `index.html`:

- **Projects** — replace the three placeholder cards in the `#work` section with your real case studies (titles, years, descriptions, tags).
- **Experience** — adjust the dates/roles in the `#experience` section.
- **Links** — your CV, email, phone, and socials are already wired in from your old site.

## 3. Deploy free on Vercel

Easiest way (no terminal needed):

1. Push this folder to a GitHub repo (e.g. `portfolio`).
2. Go to [vercel.com](https://vercel.com) → sign in with GitHub.
3. Click **Add New → Project**, import your repo.
4. Framework preset: **Other** (it's a static site) → click **Deploy**.
5. Done — you get a free `your-name.vercel.app` URL. Every push to GitHub auto-redeploys.

Or with the CLI:

```bash
npm i -g vercel
cd portfolio
vercel --prod
```

## 4. Optional

- Change the accent color in `assets/css/style.css` (`--accent` in both theme blocks).
- The theme toggle remembers the visitor's choice; it defaults to their system preference.
