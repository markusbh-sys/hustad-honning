# Hustad Honning – Nettside (oppdatert)

Denne pakken inneholder oppdatert nettside med galleri, forbedret bokseksjon og plass for ekte bilder/logo.

## Hvor legger jeg mine faktiske bilder?
Legg dine bildefiler i `assets/uploads/` og gi dem disse navnene (eller oppdater referanser i `index.html`):
- `bokforside.jpg` → (erstatt `bokforside.svg`)
- `om_sittende.jpg` → (erstatt `om_sittende.svg`)
- `honning1.jpg`, `honning2.jpg` → (erstatt `honning1.svg`, `honning2.svg`)
- `galleri_1.jpg` … `galleri_4.jpg` → (erstatt tilsvarende `.svg`)

> Midlertidig har vi lagt inn plassholder-SVG-filer slik at siden fungerer uten faktiske bilder.

## Publisering
- Netlify / Vercel / GitHub Pages – last opp mappen.
- Kontakt-skjema kan håndteres av Netlify Forms.

## Betaling
- `assets/app.js` inneholder en eksempel-URL for Stripe Checkout. Bytt til ekte URL når klar.

## Logo
- Filen `assets/logo.svg` brukes i header og footer. Når du har SVG/PNG-logo, erstatt denne.

