# Officina Logica

[![Licenza codice: GPL-3.0-or-later](https://img.shields.io/badge/licenza_codice-GPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Licenza contenuti: CC BY-SA 4.0](https://img.shields.io/badge/licenza_contenuti-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/deed.it)
![Versione 1.2](https://img.shields.io/badge/versione-1.2-informational)
![HTML5, file unico](https://img.shields.io/badge/HTML5-file_unico-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-senza_framework-F7DF1E?logo=javascript&logoColor=black)
![Dipendenze: nessuna](https://img.shields.io/badge/dipendenze-nessuna-brightgreen)
![Lingua: italiano](https://img.shields.io/badge/lingua-italiano-green)

**Officina Logica** è un'applicazione didattica per imparare le porte logiche, i circuiti combinatori e l'addizionatore binario, pensata per la scuola secondaria di primo e secondo grado. Fa parte della serie **Officina degli Enigmi** (Machina N° 015).

Funziona interamente nel browser: è un unico file HTML, con font e script incorporati, che non carica nulla da Internet e si può usare anche senza connessione.

[Puoi usarla qui](https://tagtthespellcaster.github.io/Officina-Logica/)

## Contenuto

| Sezione | Descrizione |
|---|---|
| **Storia** | 12 tappe, da Aristotele e Leibniz fino al microprocessore, passando per Boole, Shannon, il transistor e il circuito integrato, divise in 4 schermate singole. |
| **Tutorial** | 15 passi interattivi: NOT, AND, OR, XOR, NAND, NOR, XNOR, tabelle di verità, circuiti combinatori, conteggio in binario, semisommatore, sommatore completo, sommatore a 4 bit con propagazione animata del riporto, e una piccola ALU (somma, sottrazione in complemento a due, operazioni logiche). |
| **Esercizi** | 15 esercizi a difficoltà crescente, di cinque tipi: portare la lampada nello stato richiesto, completare una tabella di verità, costruire un circuito, correggere un circuito difettoso, eseguire somme binarie. Ogni esercizio ha suggerimento e, dove serve, soluzione. |
| **Laboratorio** | Modalità libera con 7 porte, 3 blocchi (selettore MUX, semisommatore, sommatore completo), interruttori, lampade e segnali fissi. Include 14 circuiti pronti con spiegazione, tabella di verità ed espressione booleana calcolate dal circuito. |

### Come vengono mostrati i risultati

- I fili accesi cambiano colore e le lampade si illuminano.
- La tabella di verità evidenzia la riga corrispondente agli interruttori e segna le righe già provate.
- Sotto i circuiti che sommano compare la lettura numerica (binario e decimale), con la distinzione tra somma e riporto.
- Negli esercizi di costruzione il pulsante **Verifica** prova tutte le combinazioni di ingresso e confronta il risultato atteso con quello ottenuto, riga per riga.

### Vincoli dell'editor

- Sono rifiutati i collegamenti che formano un anello: il programma tratta solo logica combinatoria, senza memoria.
- La tabella di verità nel laboratorio è mostrata fino a 5 ingressi (32 righe).
- Un ingresso non collegato vale 0.

## Uso

Aprire `officina-logica.html` con un browser recente (Chrome, Edge, Firefox o Safari aggiornati). Funziona sia con il mouse sia al tocco; su schermi stretti i circuiti più larghi dello schermo si fanno scorrere trascinando lo sfondo.

I progressi (esercizi risolti, passo del tutorial, scheda aperta) sono salvati nel browser tramite `localStorage` e restano sul dispositivo in uso.

## Sorgenti e compilazione

Il file HTML è generato a partire dai sorgenti, senza dipendenze esterne oltre a Node.js:

```
core.js        motore: porte, valutazione, tabelle di verità, espressioni, verifica
editor.js      disegno SVG dei circuiti e interazione (mouse e touch)
content.js     storia, passi del tutorial, circuiti pronti, esercizi
tutorial.js    gestione del tutorial e dei suoi widget
exercises.js   gestione degli esercizi
lab.js         modalità libera
ui.js          schede e funzioni comuni
style.css      stile
template.html  pagina di base
fonts/         font incorporati, con le relative licenze (vedi Licenze)
build.js       unisce tutto nel file HTML finale
```

Per rigenerare il file:

```
node build.js
```

Il comando scrive `officina-logica.html` nella cartella dei sorgenti.

## Licenze

* **Codice** (file HTML e script): GNU GPL versione 3 o successive (`GPL-3.0-or-later`), testo completo nel file `LICENSE`. Ogni file sorgente e il file HTML generato riportano l'identificatore SPDX e l'avviso di licenza in intestazione.
* **Testi e contenuti** (introduzione storica, testi del tutorial, testi degli esercizi, descrizioni dei circuiti pronti, contenuti in `content.js`): [Creative Commons Attribuzione – Condividi allo stesso modo 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.it) (CC BY-SA 4.0).
* **Immagini**: il progetto non contiene immagini raster. Simboli delle porte, circuiti e icone sono disegnati in SVG dal codice e seguono la licenza del codice.
* **Font** incorporati, ciascuno con la propria licenza (SIL Open Font License 1.1, testi in `fonts/OFL-*.txt`): [Cinzel](https://github.com/NDISCOVER/Cinzel), [Cormorant Garamond](https://github.com/CatharsisFonts/Cormorant) e [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono).
