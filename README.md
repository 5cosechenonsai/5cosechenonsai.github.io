# DEMO ● REC

Sito ufficiale DEMO: storie di rap italiano, quiz "Vero o falso? Rap italiano" e classifica locale.

© 2026 Andrea / DEMO. Testi e immagini di Andrea / DEMO, tutti i diritti riservati. Non è consentito copiare, ripubblicare o riutilizzare testi, immagini e contenuti di questo repository senza autorizzazione scritta.

## Ticker notizie del giorno

In homepage le notizie sono solo la striscia rossa scorrevole in alto, sotto
l'header DEMO REC (niente sezione/card notizie). Il ticker legge i `titolo`
da `notizie.json`: per l'aggiornamento quotidiano (produzione serale 21:45,
video alle 09:00) si modifica solo quel file — fino a 5 `notizie` con
`luogo`, `data`, `titolo`, `testo`, `fonte`, `fonteUrl` (solo https). Se il
file non si carica, resta il ticker statico di riserva in `index.html`.
