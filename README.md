# AfiaCloud — SvelteKit Template

SvelteKit + adapter-static project for AfiaCloud Hosting.

## Quick Start
```bash
npm install
npm run build   # outputs to /build
```

## Deploy to AfiaCloud
1. Go to **Dashboard → Hosting → Create**
2. Select **SvelteKit** framework
3. Upload this folder or paste your GitHub repo URL
4. AfiaCloud auto-detects: `npm run build` → `/build`

## Key Config
- `svelte.config.js`: Uses `@sveltejs/adapter-static`
- `+layout.ts`: `export const prerender = true`
- Output directory: `/build`
