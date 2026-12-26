# Arviointirubriikki

Selaimessa toimiva työkalu fysiikan työselostusten arviointiin. Opettaja valitsee rubriikin ja pisteet
itse tai pyytää niistä ehdotuksen PDF:n perusteella.

- `public/index.html` ja `public/rubriikki/`: sivu
- `public/rubriikit/`: rubriikit, ohje tiedostossa [RUBRIIKIT.md](RUBRIIKIT.md)
- `tests/`: testit, `node --test tests/*.cjs` (vaatii verkkoyhteyden)

Kaikki `public`-kansiossa julkaistaan verkossa. Älä laita sinne tunnuksia tai oppilastietoja.

## Julkaisu

Cloudflare julkaisee `main`-haaran komennolla `npx wrangler deploy` (asetukset: `wrangler.jsonc`).

PDF-arvioinnin tekee erillinen palvelu, repo `rubriikki-backend`. Sen osoite on vakiossa `WORKER_ORIGIN`
tiedostossa `public/rubriikki/assessment.js`. Palvelu hyväksyy pyynnöt vain osoitteesta, joka on sen
asetuksessa `PAGES_ORIGIN`, joten vaihda se, jos tämän sivun osoite muuttuu.

Työkalu oli aiemmin repossa `snapplot`, jossa on myös sen vanhempi historia.
