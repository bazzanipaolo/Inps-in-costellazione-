# Costellazioni dei dati

Interfaccia 3D per esplorare il **catalogo INPS Open Data**: ogni stella e' un dataset, le stelle dello stesso tema
formano una costellazione. Tocca una stella per leggere la scheda del dataset.

**Opera artistica indipendente, non ufficiale e non affiliata all'INPS.** Non e' un servizio dell'Istituto, non usa il suo
logo e non chiede mai dati personali, credenziali o pagamenti. Per informazioni e servizi ufficiali: https://www.inps.it

## Da dove vengono i dati

Dalle API pubbliche del catalogo Open Data INPS (opendata.inps.it). Si leggono solo le schede del catalogo
(titolo, descrizione, formati, licenza). Le condizioni di riuso sono definite dalla licenza **IODL 2.0** di ciascun dataset
(http://www.dati.gov.it/iodl/2.0/). Ogni scheda mostra licenza e fonte.

Se il catalogo non risponde dal browser, la pagina lo dice e offre una **demo con dati inventati**, segnalata come tale.

## Comandi touch

- 1 dito: gira. 2 dita: zoom. Tocco su una stella: seleziona. Doppio tocco sul vuoto: torna alla vista generale.
- I pulsanti in basso portano su un tema; il pulsante "i" spiega fonte e licenza.

## Pubblicarla

E' un solo file HTML: caricalo su GitHub Pages (per esempio in un repository a parte, come `index.html`).

## Licenza

Codice open source con licenza **MIT** (file `LICENSE`). Usa Three.js (MIT), caricata da unpkg.com.
