# PowerShow (PRSW)

Editor web di presentazioni animate, nato per andare oltre Keynote: ogni elemento porta con sé le sue animazioni, la timeline mostra tempi e fotogrammi chiave e il codice HTML/CSS/JS si genera da solo (e si può modificare).

- **Editor:** https://thomasvallegro.github.io/PowerShow/
- **Guida interattiva** (una presentazione che dimostra ogni funzione): https://thomasvallegro.github.io/PowerShow/guida/

Tutto sta in un unico file `index.html`, senza installazioni né server: si apre nel browser.

## Funzioni (v0.5)

**Elementi**: testo formattato, forme (rettangolo, cerchio, pillola, triangolo, rombo, esagono, stella, freccia, fumetto), tracciati a mano libera, immagini, video, audio, contenuti incorporati (YouTube, Vimeo, Google Slides, pagine web), grafici e tabelle animati.

**Layout pronti** per le nuove slide (freccina ▾ accanto a «+ Slide»): titolo, elenco, foto e testo, citazione, numero grande, due colonne, tabella, grafico, divisore di sezione.

**Testo formattato**: `**grassetto**`, `*corsivo*`, `==evidenziato==`, `[[colore accento]]`; una riga che inizia con `- ` diventa un punto elenco.

**Animazioni**
- Oltre 30 entrate (anche 3D, glitch, neon, spirale, elastico, cartolina, macchina da scrivere, «si disegna», «cresce» per i grafici)
- Testo cinetico: lettera per lettera, parola per parola, riga per riga, decodifica, contatore numerico, con ordine e sfalsamento
- Tabelle che entrano riga per riga
- Curve di velocità: preset, molla fisica, bezier disegnata a mano
- Timeline con fotogrammi chiave e registrazione, percorsi disegnati, 15 animazioni continue
- Passi a clic e uscite al clic
- 19 transizioni (Magic Move, cubo 3D, liquido, pagina 3D, zoom attraverso, glitch…) e tela infinita con telecamera
- Magic Move anche da e verso elementi lasciati fuori dal palco

**Stile**: 8 temi con colori a token, sfumature (anche nel testo), modi di fusione, CSS aggiuntivo per elemento, font propri o Google Font, formati 16:9 · 4:3 · 1:1 · 4:5 · 9:16 · A4.

**Immagini**: maschere a forma (cerchio, stella, esagono…), filtri (bianco e nero, seppia, duotono con i colori del tema…), effetto Ken Burns, riquadri segnaposto su cui trascinare le foto.

**Sfondi animati** per ogni slide: aurora, sfumatura che scorre, particelle, cielo stellato, bolle, griglia neon, onde, raggi.

**Editor**: selezione multipla (⇧ clic o riquadro), gruppi, allinea e distribuisci, zoom e spostamento con righelli, elementi fuori dal palco come su PowerPoint, livelli (nascondi, blocca, ordina), griglia con aggancio, guide magnetiche, annulla/ripeti, codice HTML e CSS modificabile con «Applica», CSS+ e JS+ personalizzati.

**In presentazione**: vista relatore con note e timer, puntatore laser, lavagna, schermo nero, elementi che reagiscono al microfono, pulsanti interattivi, parallasse 3D, barra di avanzamento, avanzamento automatico.

**Esportazione**: unico file `.html` autonomo, `index.html` pronto per Netlify o GitHub Pages, sito a scorrimento, PDF, progetto `.json` con tutte le risorse incluse e **video MP4**: scegli la durata totale e il tempo viene diviso fra le slide (in parti uguali o secondo i contenuti, senza mai tagliare un'animazione), i clic vengono eseguiti da soli. Due motori: fotogramma per fotogramma (H.264 con WebCodecs, risoluzione esatta, nessun permesso) oppure registrazione fedele della scheda.

**Interfaccia**: tema chiaro e scuro (segue il sistema, ⇧⌘L per cambiarlo), barra con icone ed etichette, ispettore Formato · Anima · Documento con sezioni richiudibili, numeri che si cambiano trascinando l'etichetta, galleria degli effetti con anteprima animata, comandi rapidi ⌘K, menu del tasto destro, timeline ridimensionabile con zoom.

**Cerca foto** (Inserisci › Media): foto con licenza libera da Openverse e Wikimedia Commons, inserite con il credito dell'autore. Funziona dal sito, non dentro l'anteprima di Claude.

## Comandi

| Editor | | Presentazione | |
|---|---|---|---|
| `T` | nuovo testo | `→` / spazio / clic | avanti |
| `P` | penna | `←` | indietro |
| `G` | griglia | `F` | schermo intero |
| `⌘Z` / `⇧⌘Z` | annulla / ripeti | `R` | vista relatore |
| `⌘D` | duplica | `L` | puntatore laser |
| `⌘A` / `⇧` clic | seleziona tutto / aggiungi | | |
| `⌘G` / `⇧⌘G` | raggruppa / separa | | |
| `⌘+` `⌘−` `⌘0` | zoom / adatta | | |
| `⌘K` | comandi rapidi | | |
| `⇧⌘L` | tema chiaro / scuro | | |
| spazio + trascina | sposta la vista | | |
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

## Librerie incluse

Per l'esportazione video il file include [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) 5.2.2 e [html-to-image](https://github.com/bubkoo/html-to-image) 1.11.13, entrambe con licenza MIT.

## Licenza

MIT, vedi [LICENSE](LICENSE).
