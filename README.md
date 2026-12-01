# PONDEROSA Presentation

Scrollable presentation deck for explaining PONDEROSA, the SacMEGA case study, code patches, results, and PONDEROSA V3 direction.

## Local development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Deploy (Vercel)

Connect this repo in the Vercel dashboard, or:

```bash
npx vercel
```

Build output: `dist/`

## Presenting

- Scroll or use `↓` / `↑` / `j` / `k` / `Space` to move between sections
- Click section titles in the left nav to jump
- Desktop / projector friendly

## PONDEROSA V3 results

The site root now opens the V3 results presentation (SacMEGA, 1000 Genomes, macaques), served at `/v3-results`. The original deck is still available at `/original`. See [`v3-results-src/`](v3-results-src/) for how to edit it.
