# PowerShow (PRSW)

Editor web di presentazioni animate, nato per andare oltre Keynote: ogni elemento porta con sé le sue animazioni, la timeline mostra tempi e fotogrammi chiave e il codice HTML/CSS/JS si genera da solo (e si può modificare).

### ▶ [Apri PowerShow Studio](https://thomasvallegro.github.io/PowerShow/studio/)

All'avvio scegli **Continua** (il progetto salvato nel browser), **Crea nuovo** (presentazione, sito o animazione) oppure **Crea da modello** (la guida a tutte le funzioni e quattordici modelli da modificare).

La versione stabile 0.5.5 resta all'indirizzo principale del sito finché lo Studio non la sostituisce.

Tutto sta in un unico file `index.html`, senza installazioni né server: si apre nel browser.

## Funzioni (v0.5)

**v0.5.5 (5 dicembre 2026):** Esporta PDF ha un nuovo motore **Fedele**, ora predefinito: la presentazione parte nella scheda e ogni pagina è una foto dello schermo, identica alla proiezione (bagliori, ombre, spazi tra le parole). Il browser chiede una volta il permesso di catturare la scheda (in Safari la finestra). Resta il motore **Rapido**, senza permessi, che in Safari può sbagliare ombre e spazi.

**v0.5.4 (5 dicembre 2026):** nel PDF e nel video fotogramma per fotogramma compaiono anche i tracciati disegnati a mano e le frecce: i colori del tema dentro gli SVG ora vengono risolti prima della cattura.

**v0.5.3 (5 dicembre 2026):** Esporta → Esporta PDF… cattura le slide come appaiono in presentazione: ogni pagina contiene sfondo, effetti, titoli, grafici, foto e contatori al valore finale. Una pagina per slide (dopo tutti i clic) o una per ogni clic, qualità normale o alta (2×). Prima la stampa del browser perdeva sfondi, grafici e immagini.

**v0.5.2 (4 dicembre 2026):** ▶ Riproduci apre la presentazione in una nuova finestra, da portare sul proiettore (F schermo intero, Esc per chiuderla); con «Relatore» la presentazione va nella finestra e in questa scheda restano slide attuale, successiva, note, orologio e comandi. Se il browser blocca le finestre, la presentazione si apre dentro la pagina come prima.

**v0.5.1 (4 dicembre 2026), correzioni:** il doppio clic su un testo animato a lettere o a parole apre di nuovo la modifica (prima il testo veniva spostato); un testo con sfumatura e animazione «Onda» non sparisce più.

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

## PowerShow Studio (anteprima)

Versione in sviluppo, separata da quella principale: l'editor v0.5.5 qui sopra resta com'è finché lo Studio non è pronto a sostituirlo. Lo stesso progetto si apre in **tre studi**, scelti dal selettore in basso al centro (⌥1 ⌥2 ⌥3):

- **Slide** (giallo): le presentazioni di sempre, più le novità qui sotto.
- **Sito** (azzurro): pagine web animate. Ogni pagina è una tela continua divisa in sezioni con la loro altezza; la larghezza è responsive con vincoli come in Figma (sinistra, centro, destra, allunga, scala) e c'è un'impaginazione separata per il telefono. Gli elementi si animano quando entrano nello schermo e hanno effetti al passaggio del mouse. **File → Scarica il sito (.zip)** prepara le pagine `.html`, la cartella delle risorse e, se indichi il dominio, `sitemap.xml` e `robots.txt`: si carica così com'è sull'hosting.
- **Movimento** (blu): composizioni animate con una durata ciascuna, da esportare in video MP4 o in HTML a ciclo, o da inserire come gruppo animato in una slide o in una sezione.

- **PDF sfogliabile nel PDF esportato** (Studio e beta): nell'esportazione PDF il documento non è più la foto del visore dal vivo (che usciva spostato, con la barra del visore), ma la pagina scelta disegnata con [PDF.js](https://mozilla.github.io/pdf.js/) (Mozilla, licenza Apache 2.0, caricato da jsDelivr solo durante l'esportazione): intera, dritta e centrata nel riquadro. Se PDF.js non si carica resta il visore come prima.
- PDF «una pagina per slide»: la slide viene catturata quando è più piena (dopo i clic che fanno entrare, prima di quelli che fanno uscire), non più a fine clic.
- Linea vera (Forme → Linea): continua, tratteggiata, puntini, tratto-punto, ondulata, zig-zag, catena, simboli/emoji; doppia o tripla; un colore, sfumatura o sequenza di 2-4 colori; estremità (frecce, cerchio, quadrato, barretta) e punta del tratto. I rettangoli sottili hanno il pulsante «Trasforma in linea» (anche nelle altre slide).
- Magic Move senza calo di luminosità: la slide che si lascia resta piena sotto, svaniscono solo i suoi elementi, e lo sfondo della nuova entra come strato che si dissolve sopra. Le immagini con fusione (moltiplica ecc.) si fondono con ciò che c'è sotto anche durante la transizione, senza mostrare il riquadro.
- **Quiz nel PDF** (Studio e beta): Esporta PDF aggiunge, dopo la slide di un video interattivo, una pagina per ogni domanda del quiz con le risposte giuste segnate (spunta «Domande dei quiz nei video con le soluzioni», attiva di base). Vale per il motore Fedele e per il Rapido. Se una domanda è lunga o ha tante risposte, la carta del quiz rimpicciolisce il testo (e se serve mette le risposte su due colonne) per stare tutta nel video, senza barra di scorrimento.
- **Stile dei quiz e più domande nello stesso momento** (Studio e beta): Documento › «Stile dei quiz nei video» con stili pronti (Tema, Chiaro, Scuro, Vetro, Lavagna, In basso come un sottotitolo), posizione, colori della carta, del testo, dell'accento, di giusto e sbagliato (anche dal tema), carta di vetro, angoli, bordo, velo e sfocatura sul video, ombra, carattere e grandezza, con anteprima; ogni video può avere il suo stile. Più domande con lo stesso tempo escono di fila («+ qui»); se se ne sbaglia una, lo spezzone riparte dal punto di stop precedente a quel momento.
- **Video interattivi con quiz** (Studio e beta, Slide e Sito; video da file e YouTube): nel pannello del video o dell'elemento YouTube, «Quiz nel video» aggiunge domande a tempi precisi (minuti:secondi), a scelta multipla, a più risposte giuste o Vero/Falso. Il video si ferma e mostra la domanda: se è giusta prosegue, dopo i tentativi sbagliati (3 di base) rivede lo spezzone dal punto di stop precedente; non si può saltare avanti oltre una domanda non superata; alla fine un riepilogo (giuste al primo tentativo, tentativi, spezzoni rivisti). YouTube usa l'API IFrame, anche attraverso la pagina ponte `yt.html`.
- **YouTube nella finestra di presentazione** (Studio e beta): risolto l'errore 153 «Video player configuration error». La finestra di presentazione ha un indirizzo blob: e YouTube rifiuta il lettore senza un indirizzo web; ora in quei casi (anche un file .html aperto dal disco) il video passa dalla pagina ponte `yt.html` su GitHub Pages. I siti pubblicati su un dominio vero non cambiano.

**29 dicembre 2026 · la beta entra nello Studio.** Tutto quello che è elencato sotto in «PowerShow Studio beta» (Sito con master, modelli, navbar con logo e immagini, menu ☰, blog, lingue, cookie, anteprima e QR per l'iPhone; Vetro 2 e transizioni col vetro; motion graphic, rigging e disegno nello studio Movimento) ora è anche qui. I progetti salvati nello Studio restano e si aprono come prima; l'anteprima dal vivo sull'iPhone usa la copia dello Studio su Claude.

### Novità dello studio Slide

- **Master delle slide**: logo, intestazione e numero di pagina messi una volta sola compaiono in tutte le slide (Documento → Master). Nei testi `{n}` è il numero della slide, `{tot}` il totale, `{titolo}` il titolo. Ogni slide può nasconderlo.
- **Copia e incolla le animazioni** da un elemento ad altri (`⌥⇧⌘C` / `⌥⇧⌘V` o tasto destro): entrata, uscita, animazione continua, fotogrammi, percorso ed effetto al passaggio del mouse.
- **Magic Move per lettere**: nei testi con lo stesso nome, le lettere uguali si spostano a formare la parola nuova (Transizione → Magic Move → «Per lettere»).
- **Formule in LaTeX** (Inserisci › Formula), impaginate con KaTeX in MathML: il file esportato contiene la formula già pronta.
- **Grafici a torta, ciambella e linee**, oltre a colonne e barre, tutti con l'entrata «Cresce».
- **168 icone** (Inserisci › Icona, con ricerca in italiano) che si colorano come le forme e con l'entrata «Si disegna» vengono tracciate.
- **Frecce tra due elementi** (selezionane due → Inserisci › Freccia tra due): dritte, curve o a gomito, seguono gli elementi quando li sposti.
- **Quattordici modelli** (all'avvio → Crea da modello, oppure File → Nuovo o da modello…): assemblea d'istituto, Magic Move a fondo, testo che racconta, lezione interattiva e quiz, dati che si muovono, profondità, immagini e sfondi. Ogni slide dice in basso come è fatta, e **Assemblea da 2 ore** (scaletta di 120 minuti con orari, regole, tre punti, pausa, interventi, votazione, decisioni, barra del tempo che cresce).
- Correzione: un testo con sfumatura e animazione «Onda» non spariva più.
- **Pillola con curvatura regolabile** (da angoli vivi a estremi semicircolari) e lati curvi a scelta: entrambi, solo a sinistra, solo a destra.
- **Riproduci in una nuova finestra**, anche per l'anteprima del sito; il doppio clic sui testi animati a lettere o parole apre la modifica.
- **PDF come cattura delle slide** (Esporta → Esporta PDF…): ogni pagina è l'immagine della slide come appare in presentazione, con sfondo, effetti, grafici, foto e contatori al valore finale. Una pagina per slide (stato dopo tutti i clic) oppure una per ogni clic; qualità normale o alta (2×). Prima la stampa del browser perdeva sfondi, grafici e immagini. Due motori: **Fedele** (predefinito, foto dello schermo durante la presentazione, chiede il permesso una volta) e **Rapido** (senza permessi).
- **Master sulle slide che scegli tu e numerazione da 0**: nel pannello del master c'è l'elenco delle slide con una spunta ciascuna (più «Tutte» / «Nessuna»): il master compare solo su quelle spuntate. «La prima slide è la n.» (es. 0: la copertina è la 0, la seconda è la 1); il numero di pagina conta tutte le slide, anche quelle senza master.
- **Modifica maschera delle immagini**: doppio clic su una foto (o «Modifica maschera» nel pannello) e la foto si sposta dentro la cornice; la parte fuori cornice si vede in trasparenza e si ingrandisce dagli angoli o con la rotella. Nel pannello: Scala foto, Foto X, Foto Y (in % della cornice) e «Centra foto». Invio o Esc per finire. Vale anche per i video e resta uguale in presentazione, HTML, PDF e video.
- **Emoji come grafiche** (Media → Emoji): 1900 emoji con ricerca in italiano. «Grafica» la trasforma in un'immagine PNG disegnata dal carattere emoji del computer (su Mac quelle Apple), che resta uguale su qualsiasi computer e accetta maschere, filtri, fisica e particelle; «Testo» la inserisce come carattere. Le emoji più recenti compaiono solo se il sistema le sa disegnare. Nomi da Emojibase (MIT).
- **Gruppi animati come un elemento solo**: selezionato un gruppo, la scheda Anima mostra una sola animazione per tutto il gruppo. Zoom, rotazioni, rimbalzi, fotogrammi e animazioni continue avvengono attorno al centro del gruppo; maschere, tendine e iride scorrono sul riquadro del gruppo; con la gravità il gruppo cade tutto insieme. Le animazioni dei singoli membri vengono sostituite (⌘Z annulla); «Separa» li rende di nuovo indipendenti.
- **Nomi e livelli come in Procreate**: il nome dell'elemento si cambia in cima al pannello Formato (o con doppio clic nei Livelli) ed è anche il nome per Magic Move. Nei Livelli i gruppi sono cartelle con nome (doppio clic per rinominarle), si aprono e si chiudono, si nascondono, si bloccano e si spostano interi con ↑ ↓; i membri di un gruppo restano sempre vicini, all'altezza del membro più in alto.
- **Indietro con le animazioni al contrario**: tornando indietro di un clic le entrate di quel clic si riavvolgono e le uscite rientrano; tornando alla slide precedente si riavvolge la transizione con cui si era arrivati (anche Magic Move), e la slide riappare com'era alla fine, con le animazioni continue attive.
- **Salva sullo stesso file e salvataggio automatico** (Chrome ed Edge): ⌘S chiede dove salvare la prima volta e poi sovrascrive sempre lo stesso file .json; ⇧⌘S salva con nome; ⌘O apre un progetto e lo collega, così «Salva» riscrive quel file. «Salvataggio automatico nel file» (menu File) lo aggiorna dopo ogni modifica. In alto, sotto il titolo, si vede il file e l'ora dell'ultimo salvataggio. In Safari e Firefox, che non permettono di riscrivere file, ⌘S scarica una copia; il progetto resta comunque salvato da solo nel browser a ogni modifica.
- **Colore delle singole lettere**: doppio clic sul testo, seleziona le lettere e scegli un colore del tema o uno libero nella barra che compare sopra il testo (anche grassetto, corsivo, evidenziato e «Togli colore»). Nel testo diventa `{{accento2|parola}}` o `{{#ff2600|parola}}`; resta anche con l'animazione a lettere e nell'HTML esportato.
- **PDF sfogliabile** (Media → PDF): il documento entra nel progetto e in presentazione si sfoglia dal vivo con il visore del browser (rotella, pagine, zoom), senza colonna delle miniature; si sceglie la pagina di partenza. Dopo un clic nel PDF le frecce cambiano ancora slide. Nel PDF esportato e nelle miniature si vede la copertina (se c'è) o il nome. Anche i livelli mostrano i testi senza i codici di formato.
- **Modifiche dal vivo**: con la presentazione nell'altra finestra (▶ Riproduci) l'editor resta usabile; con la vista relatore c'è «✎ Modifica dal vivo». In alto compare la barra rossa IN ONDA: slide e clic in proiezione, ◀ ▶, «Vai alla slide in onda» e «Manda in onda (n)» (⌥↩) che manda le modifiche accumulate, oppure «Subito» per mandarle a ogni modifica. La proiezione resta alla slide e al clic a cui era arrivata: la slide in onda cambia con una dissolvenza, le altre senza che si veda; si possono anche aggiungere, togliere o spostare slide.
- **Ricolora tutto** (Formato › Slide › Ricolora tutto): un clic su uno dei dieci colori (Blu, Azzurro, Verde, Smeraldo, Giallo, Arancio, Rosso, Rosa, Viola, Grigio) o su un colore libero porta il colore principale del documento sulla nuova tinta: tema, colori scritti a mano, sfumature, motivi e lettere colorate, in ogni slide. La luminosità resta la stessa, quindi contrasti e chiaroscuri non cambiano. Con «Solo il colore principale» gli altri colori (per esempio gli accenti rossi) restano com'erano; con «Tutti i colori» ruotano tutte le tinte. Grigi, bianco, nero e immagini non cambiano. ⌘Z annulla.
- Correzione: la barra IN ONDA restava visibile anche senza presentazione aperta, perché lo stile della barra annullava l'attributo che la nasconde. Stessa protezione per la barra dei colori del testo.
- Correzione: nella versione pubblicata la finestra di presentazione e la vista relatore avevano il titolo «PowerShow Studio · anteprima» invece del titolo della presentazione: la pubblicazione cambiava per errore tutti i titoli del file, non solo quello dell'editor.
- **Testo curvo** (Formato › Testo › Testo curvo): su arco (piega regolabile, anche verso il basso), cerchio o ellisse (lettere verso l'esterno o l'interno; «Cerchio perfetto» lo tiene rotondo anche se il riquadro non è quadrato), onda (ampiezza e numero di onde) o **su un tracciato** disegnato con la Penna o su un'icona; si sposta lungo la curva e può scorrere da solo.
- **Contorno e ombra del testo**: contorno di qualsiasi colore, anche «solo contorno» (lettere vuote); ombre morbida, netta, lunga (scia) e rilievo 3D, con colore, lunghezza e direzione.
- **Sfumature più ricche** per testi, forme e sfondi: lineare, radiale (con centro), conica e mesh a macchie, con un terzo colore in mezzo.
- **Sfondo statico della slide**: sfumatura, motivo (puntini, righe, diagonali, quadretti, scacchi) con colore, passo e intensità, grana da pellicola e vignettatura.
- Correzione: con lo zoom forte il palco si sgranava (soprattutto in Safari). Ora l'editor ingrandisce con la proprietà CSS `zoom` invece di `transform: scale`, così testi e forme vengono ridisegnati alla risoluzione dello zoom.
- **Testo che si ingrandisce in proporzione**: trascinando un angolo del riquadro il testo (e le formule) crescono insieme, con contorno e ombra; trascinando un lato cambia solo la larghezza e il testo va a capo, come in Canva. Con ⌥ l'angolo cambia solo il riquadro.
- **Scalare un gruppo in proporzione**: con più elementi selezionati (o un gruppo) compaiono le maniglie agli angoli; trascinandole crescono insieme posizioni, misure, testi, angoli, bordi, contorni e ombre (⌥ dal centro).
- **Palette modificabile dal pannello della slide** (Formato › Slide › Palette): clic su uno dei sei colori del tema per cambiarlo; cambiano tutti gli elementi che lo usano, sia con il nome del colore sia scritto a mano con lo stesso valore (es. #e32400), in tutte le slide, nel master e negli altri studi. ⌘Z annulla anche i colori del tema.
- **Sette stili di impaginazione** come temi e modelli pronti (Crea da modello → «Stile · …»): **Collage** (blu elettrico e nero su carta, foto ritagliate, segni a pennarello), **Cromato** (argento su grigio scuro, sfondo shader), **Esports** (viola e azzurro neon), **Portfolio** (bianco, foto in bianco e nero, un pallino rosso), **Editoriale rosso**, **Rivista** (blu notte e crema), **Oliva**. Ogni modello ha sette slide: copertina, indice, sezione, tre punti, numeri, citazione, chiusura. I caratteri dei temi (Anton, Bebas Neue, Unbounded, Archivo Black) si caricano da soli.
- PDF Rapido e video: i caratteri di Google ora vengono incorporati anche quando la cattura da sola non ci riesce.
- **Pacchetto offline** (Esporta → Pacchetto offline): un solo file .html con dentro i caratteri di Google Fonts usati (solo alfabeti latini) e le immagini prese dal web, per proiettare anche senza internet.
- **Trasformazione delle forme** con Magic Move: icone e tracciati con lo stesso nome si rimodellano punto per punto, le forme passano da un contorno all'altro (cerchio → stella, rombo → freccia).
- **Fisica**: entrata «Gravità» (cade, rimbalza schiacciandosi e si assesta, anche lettera per lettera) e uscita «Cade via».
- **Particelle**: entrata «Particelle» (il testo o la forma si compone da centinaia di punti che arrivano da tutto il palco, con i suoi colori) e uscita «Esplode in particelle».
- **Musica e ritmo** (Documento › Musica e ritmo): brano di sottofondo che parte al primo clic ed entra nel video MP4, rilevamento dei BPM e del primo colpo, «Allinea le animazioni al ritmo», animazione continua «A tempo di musica».
- **Sfondi shader** (WebGL): Plasma, Nebbia e Liquido neon, con i colori del tema, che seguono il mouse, la voce (M) e il battito della musica.
- **Aggancio come in Canva** mentre sposti e ridimensioni: guide rosa corte tra gli oggetti allineati (bordi e centri, anche del palco), **spazi uguali** con la misura in pixel, aggancio dei bordi e alla **stessa larghezza o altezza** di un altro oggetto, misura «larghezza × altezza» durante il ridimensionamento, rotazione che si ferma da sola a 0°, 45°, 90°. Nuove maniglie sui lati. ⌥ sospende l'aggancio; ⌘K → «Aggancio agli oggetti» lo spegne.
- **Bagliore neon** (Formato › Stile › Effetti, oppure `⌥N` o ⌘K → «Bagliore neon»): luce a più strati dello stesso colore su testi, forme, immagini, icone, tracciati e grafici, con intensità e colore regolabili. Insieme all'animazione continua «Neon» o all'entrata «Insegna al neon» sembra un'insegna vera; una forma senza riempimento con il bordo diventa un tubo di luce.
- Correzione: nel PDF e nel video comparivano senza colore le icone, i tracciati e le frecce.

## PowerShow Studio beta

### ▶ [Apri PowerShow Studio beta](https://thomasvallegro.github.io/PowerShow/studio-beta/)

Copia separata per le funzioni grandi in sviluppo: le novità si provano qui e poi passano nello Studio (l'ultima volta il 29 dicembre 2026). La beta salva i progetti nel browser in un archivio suo («powershow-beta»), quindi non tocca quelli dello Studio; i file .json si aprono in tutte e due.

- **Vetro liquido** (stile Apple «Liquid Glass») su forme e testi, in Slide, Sito e Movimento: Forma → «Vetro», oppure Formato › Stile › Effetti › Vetro liquido, oppure ⌘K. Tinta e sua intensità, sfocatura, rifrazione, saturazione del fondo, bordo di luce, riflesso diagonale, angoli (testi). La rifrazione (il fondo che si deforma verso i bordi, come in una lente) usa un filtro SVG dentro `backdrop-filter`, che funziona in Chrome ed Edge; Safari e Firefox mostrano il vetro sfocato con bordo e riflesso. Con il vetro la tavola si ingrandisce con `zoom` invece di `transform: scale`, perché sotto `scale` Chrome prendeva male lo sfondo dietro al vetro. Il PDF Rapido in Chrome lo disegna.
- **Sito · web vero**: i link sono `<a href>` veri, che Google segue e che si aprono con ⌘ clic o con il tasto destro. Si mettono sugli elementi (Al clic: pagina, indirizzo, sezione, email, telefono) e dentro i testi con `[parola](destinazione)` o con 🔗 nella barra del testo. I testi diventano titoli `h1`–`h3` (Formato › Testo › Ruolo nella pagina, automatico o a mano). Ci sono anche favicon (emoji o immagine), immagine per le anteprime social (sito e pagina), nome del sito, pagina 404, immagini caricate solo quando servono, e sezioni **in tutte le pagine** (intestazione in cima o piè di pagina in fondo, modificate in un posto solo). La prima sezione può restare **fissa in alto** mentre si scorre.
- **Sito · responsive**: ci sono tre impaginazioni, computer, **tablet** (da 701 a 1180 px, disegnata su 834) e telefono (fino a 700 px, disegnata su 390). Tablet e telefono all'inizio si impilano da soli, poi si sistemano a mano. Sotto la larghezza della pagina il computer si rimpicciolisce invece di tagliare i bordi. **Disponi in griglia** (selezione multipla): colonne uguali con spazio regolabile, e i testi sopra le schede si spostano con loro.
- **Sito · funzioni di Slide**: **Magic Move tra le pagine** (Documento › Sito › Tra le pagine): gli elementi con lo stesso nome volano da una pagina all'altra. Usa le View Transitions tra documenti, che funzionano in Chrome, Edge e Safari 18.2 o più recenti, sul sito pubblicato. In alternativa c'è la dissolvenza. Ci sono poi gli **effetti allo scorrimento** (Anima › Allo scorrimento della pagina): parallasse lenta o veloce, scivola di lato, si ingrandisce, ruota, si mette a fuoco, con la forza regolabile. Si possono avere animazioni **ogni volta che un elemento rientra** nello schermo e la **barra di avanzamento della lettura**. Funzionano nel sito anche testo curvo, lettere colorate, gruppi animati come un solo elemento, particelle, fisica, vetro liquido e PDF.
- **Sito · moduli e servizi**: **modulo di contatto** (Media → Modulo) con campi a scelta e consenso facoltativo. Si collega a Formspree (i messaggi arrivano per email), a Netlify Forms o al programma di posta di chi scrive, e l'invio avviene senza cambiare pagina. C'è la **mappa da un indirizzo** (Media → Mappa, Google Maps senza chiavi) e il **video di sfondo della sezione** (muto, in loop, dietro a tutto). **Pubblica online** è una guida passo passo per Netlify Drop e GitHub Pages. Un nuovo sito parte dall'esempio della beta: intestazione fissa e condivisa, parallasse, vetro liquido, modulo nei Contatti e piè di pagina condiviso.
- **Sito · menu (navbar)** (Documento › Menu): quattro stili pronti, **pillola**, **barra intera**, **vetro liquido** e **solo testo**. Si regolano posizione (in alto o in basso, a sinistra, al centro o a destra), marchio, colori di sfondo (con opacità), testo e pagina attiva, segno della pagina attiva (pillola piena, sottolineato, colore), carattere, dimensione e peso. Il menu può nascondersi scorrendo giù e tornare scorrendo su, e diventare più compatto dopo l'inizio della pagina. Sul telefono diventa una barra in basso oppure un pulsante ☰ con il menu a tutto schermo. Nelle **voci** ci sono le pagine (in ordine a scelta, rinominabili, nascondibili) e i link liberi (web, email, #sezione), con «★ Evidenzia» per un pulsante pieno. Lo stile **«Libero»** usa il principio del master: il menu è l'intestazione condivisa e fissa, che si disegna come una sezione qualsiasi. «Disegnalo da te…» la crea con marchio, voci e pulsante, e la voce della pagina aperta prende da sola il colore della pagina attiva.
- **Movimento · motion graphic**: nei fotogrammi chiave, oltre a spostamento, scala, rotazione, opacità e sfocatura, ci sono **scala X e Y separate**, **inclinazione**, **colore** (riempimento o testo), **angoli**, **rivela** (tendina da un lato, dal centro o a iride) e **tratto** (inizio e fine della linea di tracciati e icone, il trim path). Ogni fotogramma ha una **curva disegnata** trascinando due punti. Il **punto di ancoraggio** (mirino ⊕ sul palco o griglia 3×3) decide attorno a cosa l'elemento ruota e si ingrandisce, anche fuori dall'elemento. **Maschere (track matte)**: una forma con «Ritaglia i suoi figli» mostra gli elementi messi dentro (selezione → «Metti nella maschera») solo nella sua sagoma, e li porta con sé quando si muove.
- **Movimento · rigging**: si sceglie il **genitore** di ogni elemento (Anima › Gerarchia e ossa). Il figlio segue i fotogrammi del genitore ruotando attorno alla sua articolazione, cioè al punto di ancoraggio, a qualsiasi profondità (busto → braccio → avambraccio → mano). Sul palco le **ossa** sono le linee viola tra le articolazioni. Con **Posa con IK** si trascina una mano o un piede: le due ossa prima (braccio e avambraccio) si piegano da sole e le rotazioni diventano fotogrammi chiave alla testina. Con **Personaggio d'esempio** arriva un omino già montato che saluta.
- **Movimento · cartooning**: c'è un nuovo elemento **Disegno** (Forma → «Disegno» o ⌘K) per l'animazione fotogramma per fotogramma. Si disegna a mano con pennello (colore, spessore) e gomma, e con **onion skin** (il fotogramma precedente in rosso, il successivo in verde). Si possono aggiungere, duplicare, riordinare ed eliminare fotogrammi, e scegliere fotogrammi al secondo e ciclo. Anche le **immagini** (PNG da Procreate o Affinity) possono diventare fotogrammi. **Scambio di disegni**: «Mostra il n° X dalla testina» scrive un fotogramma chiave che sceglie quale disegno si vede (bocche, occhi, mani). **Lip sync da audio**: il volume della voce sceglie la bocca 12 volte al secondo e l'audio entra nella composizione. Va a volume, non legge le sillabe.
- **Movimento · deformazione con spilli** (Anima › Deformazione con spilli, su foto, PNG e disegni animati): con 📍 Spilli un clic mette uno spillo, trascinarlo alla testina scrive un fotogramma chiave e ⌥ clic lo toglie. La figura si piega attorno agli spilli fermi con i «moving least squares» rigidi (griglia di 14×14 celle, disegnata su una tela) e può uscire dal riquadro. Le curve sono quelle dei fotogrammi chiave.
- **Sfondo della pagina** (fix): le sezioni hanno lo sfondo «Come la pagina» (⧉), quindi il colore scelto in «Sfondo della pagina» si vede davvero; le sezioni fisse prendono il colore pieno della pagina. Le sezioni già colorate come la pagina vengono convertite all'apertura.
- **Master del sito** (◆ Master nella lista Pagine): intestazione, menu e piè di pagina si disegnano una volta in una tavola a parte e valgono per tutte le pagine; ogni sezione del master va «in cima» o «in fondo». Nell'editor le pagine mostrano il master sopra e sotto il contenuto (clic su «◆ Master · Modifica» per aprirlo); una pagina può nasconderlo. Le sezioni «in tutte le pagine» dei progetti vecchi si spostano nel master all'apertura; il menu libero nasce nel master. Pulsanti «Nel master, in cima/in fondo» per spostarci una sezione della pagina.
- **Sfondi delle sezioni**: oltre al colore, ogni sezione può avere un'immagine (punto fermo, «ferma» mentre la pagina scorre), un velo di colore per leggere il testo, sfumatura, motivo, grana e vignettatura (pannello della sezione › «Immagine, sfumatura, motivo…»). Valgono anche nel master e nel sito esportato.
- **Modelli**: «+ Aggiungi sezione…» (e il pulsante Nuova) apre 13 sezioni pronte da modificare: apertura, apertura con foto, tre schede, galleria, numeri, citazione, prezzi, domande frequenti, squadra, invito all'azione, contatti e modulo, mappa, piè di pagina. Nella schermata iniziale, 4 siti interi da modello (Portfolio, Evento, Attività locale, Associazione o lista) con pagine, menu e piè di pagina già nel master.
- **Sequenza con lo scroll** (Inserisci › Media › Sequenza scroll, solo Sito): fotogrammi che avanzano mentre si scorre, stile pagine Apple. Si caricano immagini numerate oppure un video (l'editor estrae 30–180 fotogrammi WebP). Nel sito l'immagine resta ferma a tutto schermo (sticky) e GSAP ScrollTrigger lega lo scorrimento al fotogramma; senza rete funziona con lo scroll del browser. L'altezza dell'elemento decide quanto dura (menu «Scorrimento» in schermate).
- **Velocità, SEO, accessibilità**: pannello «Controllo del sito» (Documento) che trova testi poco leggibili (con «Correggi» e «Correggi tutti i contrasti»), immagini senza Alt, riquadri foto vuoti, pagine senza descrizione, file pesanti, dominio mancante. Il sito esportato riduce le foto in WebP alla misura che serve, scarica solo i caratteri usati (con preconnect), ha titolo «Pagina · Nome del sito», dati strutturati schema.org, link «Salta al contenuto», focus visibile da tastiera e la voce del menu attiva sempre leggibile. Portfolio d'esempio: Lighthouse 97 prestazioni, 100 accessibilità, 100 buone pratiche, 100 SEO.
- **Blog**: «+ Nuovo articolo» crea una pagina articolo (data, autore, copertina, riassunto); la sezione «Elenco articoli» mostra da sola gli ultimi articoli in schede; nel sito esportato feed.xml (RSS) e dati strutturati BlogPosting.
- **Più lingue**: Documento › Lingue › «Aggiungi una lingua» copia tutte le pagine (-en, -fr…) con i collegamenti già girati sulle copie e un ◆ Master per lingua; nel sito html lang giusto, hreflang per Google e selettore della lingua.
- **Privacy e statistiche**: Plausible (senza cookie) o Google Analytics 4 (parte solo dopo «Accetta»), banner dei cookie con testo e link all'informativa; un link a «#cookie» lo riapre.
- **Pagine**: Duplica e sposta ◀ ▶ (la home resta prima).
- **Menu ☰ e sezioni** (beta, Sito): voci del menu che portano alle sezioni della pagina (+ Sezioni / + Voci per le sezioni), voce accesa mentre la sezione è sullo schermo; ☰ anche per il menu libero disegnato nel ◆ Master (spunta «Nel menu ☰» sugli elementi); dispositivi del ☰ scelti nel pannello Menu (Mai / Solo telefono / Telefono e tablet / Sempre); lista pagine e sezioni dell'editor richiudibile con ☰; anteprima in un iPhone 17 Pro (402 × 874) dal pulsante iPhone.
- **Sito sull'iPhone col QR** (beta, Sito): nell'anteprima iPhone e in Esporta › «Apri sull'iPhone (QR)…» c'è un QR che apre la beta su Claude nel telefono; il Mac gli manda la pagina (a pezzi, con ripresa di quelli persi) e le foto compresse una volta sola, il telefono la mostra a tutto schermo, segue i link tra le pagine e si aggiorna a ogni modifica. Usa la «room» dell'artifact: funziona solo nella copia su Claude, con l'iPhone collegato allo stesso account. Generatore QR: qrcode-generator di Kazuhiko Arase (MIT).
- **Navbar** (beta, Sito, Documento › Menu e «Aspetto del menu»): logo da immagine (con o senza testo accanto), versione per sfondi scuri scelta da sola e versione per telefono; 6 stili pronti per tipo di sito (Portfolio, Evento, Attività, Associazione, Editoriale, Minimale) e «Salva come mio stile» per riusarli negli altri progetti del browser; «Usa colori e caratteri del tema»; forma (angoli, spazio interno, distanza dal bordo, misure delle voci), bordo, ombra, sfocatura, testo delle voci (carattere anche Google, maiuscolo, spaziatura), effetto al passaggio (pillola che segue, sottolineatura che scorre, colore); la navbar si vede sulla tela dell'editor, anche in Tablet e Telefono, e un clic apre il pannello.
- **Immagini nella navbar** (beta, Sito, Documento › Menu › «+ Immagine»): immagini cliccabili che portano a una pagina o a una sezione del sito, ognuna con la sua altezza, tra le voci o in fondo alla navbar; nel ☰ e nella barra in basso del telefono hanno accanto il loro nome (che serve anche a chi usa un lettore di schermo).
- **Vetro 2** (beta, Slide, Sito, Movimento, navbar «Vetro liquido»): rifrazione calcolata sulla forma di ogni elemento (angoli e spessore del bordo), dispersione dei colori ai bordi, riflesso che segue il mouse (e l'inclinazione su Android), tinta automatica chiara o scura secondo lo sfondo (anche foto), grana; preset Chiaro, Scuro, Trasparente, Smerigliato, Automatico; Safari e Firefox mostrano bordo, spessore e colori disegnati; «Più fluido» sospende la rifrazione durante le animazioni; rispetta «Riduci trasparenza» e «Riduci movimento». Transizioni: «Vetro (lastra che passa)» tra slide, «Vetro» tra pagine del sito, entrata/uscita «Dal vetro», e con Magic Move il vetro si trasforma con un rimbalzo mantenendo la rifrazione. Il vetro dei progetti esistenti resta identico (pulsante «Passa al Vetro 2»).
- Vetro 2: la tinta automatica guarda solo la parte di foto o sfondo che sta sotto il vetro, nella stessa slide o pagina.
- **Colori** (beta e Studio, ovunque): ogni campo colore mostra il colore scelto e il suo nome («Accento · tema», «#3A7BD5 · 40%», «Come la pagina»); al clic si apre un pannello con i colori del tema con i loro nomi, «Come la pagina» e «Nessuno» spiegati, colori usati nel documento e di recente, selettore, codice #RGB/#RRGGBB/#RRGGBBAA o rgb(…), trasparenza (anche per i colori del tema) e contagocce (Chrome ed Edge). Ogni scelta si vede subito su tela e pannello; un solo ⌘Z annulla. Nel Sito «Colore della pagina» e «Colore della sezione» al posto di due «Sfondo».

## Esempi

- `esempi/Computer_Networks_and_the_Internet.json` — ricostruzione in PowerShow del deck HTML «Computer Networks & the Internet» (31 slide, tema «Neon Network»: Unbounded, Outfit, JetBrains Mono). Si apre con **Apri progetto** in Studio o Studio beta. Usa CSS e JavaScript personalizzati per la rete di particelle delle slide di apertura e per il clic sulle risposte del quiz.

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
index.html         l'editor v0.5.5 (motore delle animazioni + interfaccia)
guida/index.html   la guida esportata da PowerShow
studio/index.html  PowerShow Studio, anteprima con i tre studi
```

Il motore (`<script id="motore">`) è lo stesso codice che finisce dentro ogni presentazione esportata.

## Librerie incluse

Per l'esportazione video il file include [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) 5.2.2 e [html-to-image](https://github.com/bubkoo/html-to-image) 1.11.13, entrambe con licenza MIT.

PowerShow Studio include anche [KaTeX](https://katex.org) 0.19.1 (licenza MIT) per le formule e una selezione di icone [Lucide](https://lucide.dev) 1.87 (licenza ISC, © Lucide Icons and Contributors). Lo Studio e la beta includono anche [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 di Kazuhiko Arase (licenza MIT) per il QR dell'anteprima su iPhone.

## Licenza

MIT, vedi [LICENSE](LICENSE).
