# Arviointirubriikki

Selaimessa toimiva työkalu fysiikan työselostusten arviointiin. Opettaja valitsee rubriikin ja pisteet
itse tai pyytää niistä ehdotuksen PDF:n perusteella.

- `index.html` ja `rubriikki/`: sivu
- `rubriikit/`: rubriikit, ohje tiedostossa [RUBRIIKIT.md](RUBRIIKIT.md)
- `tests/`: testit, `node --test tests/*.cjs` (vaatii verkkoyhteyden)

Kaikki repon tiedostot ovat julkisia. Älä lisää niihin tunnuksia tai oppilastietoja.

## Julkaisu

GitHub Pages julkaisee `main`-haaran juuren osoitteessa <https://pimpbot9000.github.io/arviointirubriikki/>.

PDF-arvioinnin tekee erillinen palvelu, repo `rubriikki-backend`. Sen osoite on vakiossa `WORKER_ORIGIN`
tiedostossa `rubriikki/assessment.js`. Palvelu hyväksyy pyynnöt vain osoitteesta, joka on sen
asetuksessa `PAGES_ORIGIN`, joten vaihda se, jos tämän sivun osoite muuttuu.

Työkalu oli aiemmin repossa `snapplot`, jossa on myös sen vanhempi historia.
