# Subhojit Sarkar — Portfolio

A static website: plain HTML, CSS and JavaScript. No build step, no dependencies.

## Run locally

Easiest: double-click `index.html`.

Better (behaves exactly like the live site):

    cd portfolio
    python -m http.server 8000      # then open http://localhost:8000

(or `npx serve .` if you use Node)

## Deploy (free, takes about a minute)

Upload this folder as-is — the site root is the folder that contains `index.html`.

- **Netlify** – app.netlify.com/drop → drag the folder onto the page.
- **Vercel** – `npm i -g vercel`, then run `vercel` inside the folder (framework: "Other").
- **Cloudflare Pages** – Create project → Direct upload → select the folder.
- **GitHub Pages** – push the folder to a repo → Settings → Pages → deploy from `main` / root.

## What's inside

    index.html                         the whole site (styles + scripts inline)
    assets/
      Subhojit-Sarkar-Resume.pdf       opened by the "Resume" buttons, downloaded by "Download Résumé"
      Subhojit-Sarkar-Resume.png       PNG version of the résumé
      aws-cloud-foundations-certificate.pdf   opens when the AWS card is clicked
      hardware-certificate.pdf                opens when the hardware card is clicked
      *-thumb.jpg                      previews shown on the certificate cards
      favicon.svg
    resume-source/resume.html          editable source of the résumé (see below)

## Editing

- **Text / links** – edit `index.html` directly.
- **Colours** – the light and dark themes are the two blocks of CSS variables at the top of `index.html`
  (`:root` and `:root[data-theme="dark"]`). The animated background reads its own matching palette from the
  `PAL` object in the script near the bottom.
- **Intro speed** – `DUR` in the `runIntro` function (milliseconds). Click / Esc / Enter skips it.
- **Résumé** – edit `resume-source/resume.html`, open it in Chrome, Print → "Save as PDF" (A4, margins: None,
  Background graphics: on) and save over `assets/Subhojit-Sarkar-Resume.pdf`. For the PNG, screenshot the page.
- **New certificate** – copy one of the `.cert` cards in `index.html`, change the text, the PDF path and the thumbnail.

Fonts (Space Grotesk, Inter, JetBrains Mono) load from Google Fonts; the site falls back to system fonts offline.
