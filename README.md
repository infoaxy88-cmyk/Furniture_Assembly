# Furniture Assembly

Gioco da browser in cui monti mobili in kit seguendo il manuale, in vista isometrica.

**Gioca online:** https://infoaxy88-cmyk.github.io/Furniture_Assembly/

## Come si gioca

- Il manuale mostra il pezzo da usare: codice, forma e quantità.
- Trascina il pezzo dalla scatola sul mobile (su touch: tocca il pezzo, poi il punto).
- Le viti a stella vanno nei fori marroni: toccale per stringerle.
- Ogni pezzo giusto vale 100 punti, gli errori ne tolgono. Contano anche la serie senza errori e il tempo.
- Alla fine avanzerà qualche pezzo. È normale.

## Livelli

Si sblocca un livello alla volta: il successivo si apre completando quello in corso. Il progresso e i record restano salvati nel browser.

1. Sgabello Pino
2. Libreria Pico
3. Tavolo Brio
4. Comodino Nox
5. Scaffale Kube
6. Scrivania Skrif
7. Letto Sömn
8. Cassettiera Låda
9. Letto a castello Kojan
10. Armadio Stor

Nei livelli 6 e 8 i cassetti sono cavi e vanno montati: allo step del cassetto si apre un riquadro di sotto-montaggio (fondo, retro, due fianchi, frontale, viti a stella) da completare prima di proseguire.

A ogni inizio livello i pezzi della scatola vengono rimescolati con un'animazione e le lettere cambiano a caso: il manuale usa sempre le stesse lettere della scatola in quel momento, quindi bisogna riconoscere il pezzo dal disegno e dal nome, oltre che dal codice.

Quando c'è un pannello posteriore (libreria, comodino, scaffale, scrivania, cassettiera, armadio) il montaggio ha tre passaggi in più: ruotare il mobile a faccia in giù, infilare 4 chiodi negli angoli del pannello e rimettere il mobile in piedi.

## Installare come app

Il gioco è una PWA: aperto da un indirizzo https (per esempio GitHub Pages) si può installare e poi funziona anche senza rete.

- Android / Chrome: compare il pulsante "Installa" in alto, oppure menu ⋮ → Installa app.
- iPhone / Safari: Condividi → Aggiungi alla schermata Home.

## Musica

La colonna sonora smooth jazz (piano elettrico, contrabbasso, spazzole e una melodia che improvvisa sull'armonia) è composta e sintetizzata dal gioco stesso con Web Audio: non ci sono file audio, quindi nessun diritto da gestire e funziona offline. Parte al primo tocco e si silenzia con il pulsante ♪ in alto; la scelta viene ricordata.

## Finnish mode

Completato l'ultimo livello si sblocca la Finnish mode, con una bandierina finlandese in alto. Se la attivi, la musica passa dallo smooth jazz a Ievan polkka (melodia tradizionale finlandese, arrangiata e sintetizzata dal gioco) e compare un pulsante a fumetto "?@#!" che, premuto, dice "Perkele!". Il grido è la registrazione in `audio/perkele.mp3`; se il browser non riesce a riprodurla, il gioco ripiega su una voce sintetizzata.

Con la Finnish mode attiva compare in alto una barra rossa dello stress che si riempie in 30 secondi mentre giochi. Nei primi due terzi non succede nulla; nell'ultimo terzo la vista del mobile si sfuoca sempre di più e appare la scritta `if stressed press "?@#!"`. Premendo il fumetto la barra si azzera e la vista torna nitida.

## Sviluppo

È una singola pagina statica, `index.html`, senza dipendenze né build. Per provarla in locale basta aprirla nel browser.
I font (Bricolage Grotesque e Inter, licenza OFL) sono inclusi nella cartella `fonts/`: il gioco funziona anche offline.
