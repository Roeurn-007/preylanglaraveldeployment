# Deploying this repo to Vercel

This repo contains the document `Laravel Deployment (Preylang).pdf` and a simple static `index.html` that embeds the PDF so it can be viewed in the browser.

Quick steps to deploy on Vercel:

1. Install the Vercel CLI (optional):

```bash
npm i -g vercel
```

2. From the project root run:

```bash
vercel --prod
```

3. When prompted, choose the current directory as the project root and accept defaults. No build step is required.

After deployment the root URL will load `index.html` and display the embedded PDF.
