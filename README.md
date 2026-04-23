# InsightAI Dashboard

Modern SaaS dashboard UI for an AI-powered ecommerce review intelligence platform.

## Local Development

Install dependencies:

```bash
npm install
```

Run dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

## Deploy to Vercel

This repository includes `vercel.json` configured for Vite output and SPA rewrites.

### Option 1: Deploy via Vercel Dashboard

1. Push this project to GitHub.
2. In Vercel, click **Add New Project** and import the repo.
3. Confirm settings:
	- Framework Preset: `Vite`
	- Build Command: `npm run build`
	- Output Directory: `dist`
4. Click **Deploy**.

### Option 2: Deploy via Vercel CLI

```bash
npm i -g vercel
vercel
vercel --prod
```

If prompted, link to the existing project and keep the detected Vite defaults.
