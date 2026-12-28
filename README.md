# Burraco Segnapunti — sito

Le pagine pubbliche dell'app **Burraco Segnapunti**, per Android e iPhone.
Online: https://paolo-cardoni.github.io/burraco/

Le pagine:

- `index.html` — presentazione dell'app
- `come-si-contano-i-punti.html` — le regole del conteggio, con un esempio
- `segnapunti-da-stampare.html` — i segnapunti in PDF e la versione per i circoli
- `scarica.html` — il link unico: porta all'App Store o al Play Store secondo il telefono
- `privacy.html` — l'informativa sulla privacy richiesta dagli store
- `termini.html` — le avvertenze sull'utilizzo e la limitazione di responsabilità

I PDF: `guida-rapida.pdf` (la guida completa all'app), `regole-e-punteggi.pdf`,
`segnapunti-burraco-a5.pdf` e `segnapunti-burraco-a4-doppio.pdf`.

`icona-app.png` è l'icona delle pagine e l'immagine che si vede quando si manda
il link della home o di `scarica.html`. `sitemap.xml` e `google9fa179084a554fcc.html` servono a Google.

Sono file HTML senza dipendenze: si aprono anche facendo doppio clic e in rete
stanno su GitHub Pages senza niente da compilare.

## Dove si correggono

- Le prime tre pagine le genera `burraco-promo/costruisci-sito.mjs`: si corregge
  lì e poi si copiano qui. Il programma dice se le pagine qui sono uguali.
- `regole-e-punteggi.pdf` lo genera `burraco-promo/fai-regole-pdf.mjs`.
- Il testo di `termini.html` ha due copie nell'app: `src/app/avvertenze.tsx` e
  `docs/dichiarazione-responsabilita.md`. Si cambiano insieme.
- Quando cambia una pagina si aggiorna la sua data in `sitemap.xml`.

© 2026 Paolo Cardoni
