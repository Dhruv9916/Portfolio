# Dhruv Kumar — Portfolio

Personal portfolio site. Plain HTML, CSS and JavaScript: no framework, no build step.

## Files

| File | Purpose |
|---|---|
| `index.html` | All page content (edit text here) |
| `styles.css` | Styling, light and dark themes |
| `script.js` | Theme toggle, mobile menu, scroll animations, copy-email |
| `favicon.svg` | Browser tab icon |
| `vercel.json` | Clean URLs, security and cache headers |
| `og-image.png` | 1200×630 link-preview image (LinkedIn, WhatsApp, X) |
| `resume.pdf` | **Add this yourself.** The "Resume" button links to it |

## Before deploying

1. Copy your resume PDF into this folder and name it `resume.pdf`.
   Consider exporting a version **without your phone number**, because this file will be public.
2. Open `index.html` in a browser to check it.

## Preview locally

```bash
cd ~/dhruv-portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy to Vercel

### Option A — GitHub + Vercel dashboard (recommended, auto-deploys on every push)

```bash
cd ~/dhruv-portfolio
git init
git add .
git commit -m "Portfolio site"
# create an empty repo named "portfolio" on GitHub, then:
git branch -M main
git remote add origin https://github.com/Dhruv9916/portfolio.git
git push -u origin main
```

Then go to vercel.com → **Add New → Project** → import the `portfolio` repo, and use these settings:
- Framework preset: **Other**
- Build command: *(leave empty)*
- Output directory: *(leave empty)*

Click **Deploy**.

### Option B — Vercel CLI

```bash
npm i -g vercel
cd ~/dhruv-portfolio
vercel          # first time: log in and answer the prompts (no build command)
vercel --prod   # publish to production
```

## After the first deploy: make link previews work

LinkedIn and WhatsApp need an **absolute** image URL. In `index.html`, replace every `/og-image.png`
and the `og:url` value `/` with your live URL, for example:

```html
<meta property="og:image" content="https://dhruv-kumar.vercel.app/og-image.png" />
<meta property="og:url" content="https://dhruv-kumar.vercel.app/" />
<meta name="twitter:image" content="https://dhruv-kumar.vercel.app/og-image.png" />
```

Push again, then check the preview at https://www.linkedin.com/post-inspector/ (this also refreshes LinkedIn's cache).

## Custom domain (optional)

In Vercel, open **Project → Settings → Domains** and add your domain (e.g. `dhruvkumar.dev`).
After that, put the URL in your resume header and your LinkedIn contact info.
