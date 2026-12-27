# DEMO ● REC

Sito ufficiale DEMO: storie di rap italiano, quiz "Vero o falso? Rap italiano" e classifica locale.

© 2026 Andrea / DEMO. Testi e immagini di Andrea / DEMO, tutti i diritti riservati. Non è consentito copiare, ripubblicare o riutilizzare testi, immagini e contenuti di questo repository senza autorizzazione scritta.

## Banner "Oggi su DEMO" (notizie del giorno)

La sezione notizie in homepage legge `notizie.json`: per l'aggiornamento
quotidiano (produzione serale 21:45, video alle 09:00) si modifica solo quel
file — `data`, `domanda` e fino a 5 `notizie` con `luogo`, `data`, `titolo`,
`testo`, `fonte`, `fonteUrl` (solo https). Se il file non si carica, la pagina
mostra il contenuto statico di riserva già presente in `index.html`.
