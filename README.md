# Flip 7 — Tabellone LED

Segnapunti a colonne LED per il gioco da tavolo Flip 7. Funziona da telefono o computer, senza installazione.

Pagina pubblica: https://nilomb.github.io/flip7/

## Uso

Apri `index.html` dal link GitHub Pages. I punteggi restano salvati nel browser (`localStorage`).

- Tocca una colonna per inserire il punteggio del round; il tasto − toglie punti
- Dentro la colonna, appena sopra l'ultimo LED acceso, compare il posto in classifica dei primi 3. Se quel punto cade sul nome, il numero sale appena sopra il nome; vicino a 200 si ferma in cima. A parità di punteggio vale lo stesso posto e il successivo salta. Gli altri non mostrano il posto; chi è a 0 non mostra né posto né punteggio. In alto, in azzurro, resta il numero fisso di colonna (ordine di seduta)
- Trascina un giocatore su un'altra colonna per riordinare i posti; i numeri di colonna restano fissi
- ↩ annulla l'ultima azione, ↪ la ripristina
- ☀︎ tiene lo schermo acceso
- 👥 gestisce giocatori (2–18) e backup JSON
- ↺ azzera la partita e conserva i nomi

I nomi stanno dentro la colonna LED, ruotati e allineati a destra, alti quasi quanto la banda. Restano visibili per intero fino a 18 caratteri, anche con 18 giocatori. Se la colonna è molto larga, il nome si rimpicciolisce solo quanto serve per restare tutto nella barra.
