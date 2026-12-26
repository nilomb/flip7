# Flip 7 — Tabellone LED

Segnapunti a colonne LED per il gioco da tavolo Flip 7. Funziona da telefono o computer, senza installazione.

Pagina pubblica: https://nilomb.github.io/flip7/

## Uso

Apri `index.html` dal link GitHub Pages. I punteggi restano salvati nel browser (`localStorage`).

- Tocca una colonna per inserire il punteggio del round; il tasto − toglie punti
- Il punteggio sale con la barra: sta sui LED accesi, 2 pixel sotto l'ultimo. Con pochi punti, quando la barra è più bassa delle cifre, resta in fondo alla colonna
- Appena sopra la barra compare il posto in classifica, dal 1º al 4º. A parità di punteggio vale lo stesso posto e il successivo non salta: 1, 1, 2, 3, 4. Lo stesso numero è ripetuto nello spazio tra nomi e LED; quando i due si toccano resta solo quello in alto. Gli altri non mostrano il posto; chi è a 0 non mostra né posto né punteggio. In alto, in azzurro, resta il numero fisso di colonna (ordine di seduta)
- Trascina un giocatore su un'altra colonna per riordinare i posti; i numeri di colonna restano fissi
- **Classifica** compare prima di ↩ quando qualcuno arriva a 200 e mostra le colonne dal punteggio più alto, a sinistra, al più basso. Il pulsante diventa **Tavolo** e riporta all'ordine impostato, che non cambia mai: in classifica ogni colonna tiene il numero del suo posto e il trascinamento è disattivato. Se nessuno è più a 200, o con ↺, si torna da soli all'ordine del tavolo
- ↩ annulla l'ultima azione, ↪ la ripristina
- ☀︎ tiene lo schermo acceso
- 👥 gestisce giocatori (2–18), nomi a colori alternati (sì/no) e backup JSON
- **Esporta JSON** fa scegliere dove salvare: con la finestra di salvataggio in Chrome ed Edge, da Condividi > Salva su File su iPhone e iPad. Safari su Mac e Firefox salvano nella cartella dei download impostata nel browser
- ↺ azzera la partita e conserva i nomi

I nomi stanno in una fascia in alto, lunga quanto il nome più lungo; LED, posizione e punteggio restano sotto la fascia, anche a 200. Chi arriva a 200 vede WIN in cima alla colonna, al posto del suo numero. I nomi sono visibili per intero fino a 18 caratteri, anche con 18 giocatori. La fascia occupa al massimo il 38% dell'altezza: con colonne larghe o nomi lunghi i caratteri si rimpiccioliscono quanto serve.
