# PowerShow (PRSW)

Editor web di presentazioni animate, nato per andare oltre Keynote: ogni elemento porta con sé le sue animazioni, la timeline mostra tempi e fotogrammi chiave e il codice HTML/CSS/JS si genera da solo (e si può modificare).

- **Editor:** https://thomasvallegro.github.io/PowerShow/
- **Guida interattiva** (una presentazione che dimostra ogni funzione): https://thomasvallegro.github.io/PowerShow/guida/

Tutto sta in un unico file `index.html`, senza installazioni né server: si apre nel browser.

## Funzioni (v0.3)

**Elementi**: testo, forme (rettangolo, cerchio, pillola, triangolo, rombo, esagono, stella, freccia, fumetto), tracciati a mano libera, immagini, video, audio, contenuti incorporati (YouTube, Vimeo, Google Slides, pagine web) e grafici animati.

**Animazioni**
- 25 entrate (anche 3D, glitch, iride, macchina da scrivere, «si disegna», «cresce» per i grafici)
- Testo cinetico: lettera per lettera, parola per parola, decodifica, contatore numerico, con ordine e sfalsamento
- Curve di velocità: preset, molla fisica, bezier disegnata a mano
- Timeline con fotogrammi chiave e registrazione, percorsi disegnati, 11 animazioni continue
- Passi a clic e uscite al clic
- 13 transizioni (Magic Move, cubo 3D, liquido, glitch…) e tela infinita con telecamera

**Stile**: 8 temi con colori a token, sfumature (anche nel testo), modi di fusione, CSS aggiuntivo per elemento, font propri o Google Font, formati 16:9 · 4:3 · 1:1 · 4:5 · 9:16 · A4.

**Editor**: livelli (nascondi, blocca, ordina), griglia con aggancio, guide magnetiche, annulla/ripeti, codice HTML e CSS modificabile con «Applica», CSS+ e JS+ personalizzati.

**In presentazione**: vista relatore con note e timer, puntatore laser, lavagna, schermo nero, elementi che reagiscono al microfono, pulsanti interattivi, parallasse 3D, barra di avanzamento, avanzamento automatico.

**Esportazione**: unico file `.html` autonomo, `index.html` pronto per Netlify o GitHub Pages, sito a scorrimento, PDF dalla stampa del browser, progetto `.json` con tutte le risorse incluse.

## Comandi

| Editor | | Presentazione | |
|---|---|---|---|
| `T` | nuovo testo | `→` / spazio / clic | avanti |
| `P` | penna | `←` | indietro |
| `G` | griglia | `F` | schermo intero |
| `⌘Z` / `⇧⌘Z` | annulla / ripeti | `R` | vista relatore |
| `⌘D` | duplica | `L` | puntatore laser |
| `⌘↩` | presenta | `D` | lavagna (`C` cancella) |
| `spazio` | riproduci la timeline | `B` / `W` | schermo nero / bianco |
| `?` | tutte le scorciatoie | `M` | microfono |

## Salvataggio

Il progetto si salva da solo nel browser (IndexedDB), insieme a immagini, video, audio e font. Per spostarlo su un altro computer: **File → Salva progetto (.json)** e poi **File → Apri progetto**.

## Struttura

```
index.html        l'editor (motore delle animazioni + interfaccia)
guida/index.html  la guida esportata da PowerShow
```

Il motore (`<script id="motore">`) è lo stesso codice che finisce dentro ogni presentazione esportata.

## Licenza

MIT, vedi [LICENSE](LICENSE).
