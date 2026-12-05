# Meal Plan

## A cosa serve

PWA personale da usare sul telefono. Ha due pagine collegate fra loro:
- il piano pasti vegano per una persona, con dispensa e lista della spesa;
- il registro degli allenamenti e del peso corporeo.

Funziona offline e tiene i dati solo sul dispositivo.

## Com'è fatto

File tutti nella radice, serviti da GitHub Pages senza build. `sw.js`,
`manifest.json` e le icone sono condivisi fra le due pagine; la grafica no:
`piano.css` è del piano pasti, `style.css` degli allenamenti.

**Piano pasti** (`index.html` + `script.js` + `piano.css`). Legge le ricette
da `ricette.json` (generato da Notion); niente ricette scritte nel codice.
Grafica e flussi sono quelli del mockup `decisioni/0001-mockup.html`.
- Header col titolo della scheda e ⋮ (menu dal basso: Backup, Prodotti extra,
  Allenamenti); schede Ricette, Piano, Spesa in basso, la scheda attiva in
  `location.hash`. Il badge su Spesa conta le righe ancora da prendere.
  Ricette: "Nel piano" (gli stessi piatti della scheda Piano, decisione
  0006), poi le altre, con l'emoji dell'icona della pagina Notion (🍽️ se
  manca) e le etichette della base e, in verde, della base proteica. In "Aggiungi
  piatto" al posto delle etichette c'è il numero di porzioni.
- **Base proteica** (decisione 0011): quelle dei prodotti della ricetta, senza i
  facoltativi (`basiProteiche`, in `ricetta.baseProteica`). In cima a Ricette il
  filtro a selezione multipla, coi valori presi dai dati: con più scelte basta
  averne una, vale per i due gruppi, sta solo in memoria (si azzera riaprendo
  l'app).
- **Contorno rosso** (decisione 0008) sulle righe di Ricette, Piano e
  "Aggiungi piatto" se la dispensa non basta (`bastaLaDispensa`), e dentro la
  ricetta sulle righe che mancano (`ingredientiMancanti`, da cui viene anche
  l'altro, alle porzioni mostrate): ogni ricetta da sola, alle porzioni del piano
  o, fuori piano, a quelle base; conta i prodotti di `ingredientiContati` (come il
  fabbisogno, senza "Ogni giorno") e le cose di casa non facoltative segnate
  "manca".
- In `script.js` la logica (piano, fabbisogno, dispensa, lista, migrazione,
  import/export) sta sopra; l'interfaccia sotto, con i pulsanti che dicono
  cosa fanno in `data-azione` e un solo gestore di click (`AZIONI`). Pagine a
  tutto schermo (scheda ricetta, Backup, Prodotti extra) e fogli dal basso
  passano dalla cronologia: il tasto indietro li chiude.
- **Piano** = la rotazione di Notion più le modifiche (decisione 0005): la ✕
  toglie un piatto con un tocco (decisione 0012) e lo fa tornare in "+ Aggiungi
  piatto", che offre anche le ricette fuori rotazione (`aggiunte`). Le porzioni
  di un piatto del piano sono quelle della ricetta, o quelle già salvate da
  versioni precedenti. Kcal a pasto = `kcal a porzione × porzioni / ricetta.porzioni`. Giorni =
  somma di `ricetta.porzioni / 2` sui piatti del piano. "Ogni giorno" (di
  partenza latte di soia 250 ml e frutta 2 pz) si moltiplica per i giorni;
  ammette solo prodotti con `siConta`, e a 0 la riga si toglie.
- **Valori nutrizionali** (decisione 0007): kcal, proteine, carboidrati e
  grassi a porzione li calcola `calcolaNutrizione` al caricamento
  (`ricetta.nutrizione`): somma degli ingredienti di `grammi × valore / 100`
  del prodotto. Grammi: g e ml 1:1, cucchiaino 5, cucchiaio 15, pz e
  spicchio × `pesoPezzo`. Non contano spezie (reparto), q.b., facoltativi e
  ingredienti senza prodotto (l'acqua). Se a un ingrediente mancano i
  valori, si ripiega su `kcal` e `proteine` scritti a mano sulla ricetta e la
  scheda lo segnala con ⚠. La scheda ricetta li mostra in quattro riquadri;
  lista e Piano usano kcal e proteine.
- **Fabbisogno**: `quantita × porzioni` degli ingredienti che contano (con
  prodotto e quantità, non facoltativi, prodotto con `siConta` e stessa unità
  del prodotto; con unità diversa l'ingrediente si salta e la scheda lo
  segna ⚠) più "Ogni giorno".
- **Spesa**: lista = fabbisogno meno dispensa, arrotondata a confezioni; i
  prodotti senza `siConta` compaiono solo se segnati "manca"; gli extra
  quando sono sotto la scorta minima; più le cose scritte a mano.
  - "A casa": da comprare (servono, compra, −/+ della dispensa) e ce l'hai
    già, divise per reparto come "Al super"; spezie e cose di casa (c'è/manca), "Tutta la dispensa" a
    scomparsa, le note solo se ce ne sono.
  - "Al super" (si apre lì se c'è già qualcosa spuntato): barra di
    avanzamento, righe per reparto nell'ordine di `ORDINE_REPARTI`, "Nel
    carrello", "Aggiungi altro". "Spesa fatta, metti in dispensa" aggiunge
    le righe spuntate e toglie le cose a mano spuntate.
  - Il −/+ della dispensa va al multiplo successivo del passo (`aPasso`): a
    quarti per pacco, bottiglia e vasetto, interi per panetto, lattina e pz.
- **Scheda ricetta**: parte dalle porzioni del piano o, fuori piano, da quelle
  base. Il −/+ vale solo nella scheda (decisione 0012): cambia le quantità e
  quello che toglie "Cucinata", non piano e spesa; riaprendola si riparte da capo.
  Quantità scalate, spunte di ingredienti e passi (il primo non fatto è
  evidenziato; il pezzo prima del primo punto è il titolo del passo),
  schermo acceso (Wake Lock). Nel piano: "Cucinata" e "Togli dal piano";
  fuori: "Aggiungi al piano" e "Cucinata fuori piano". "Cucinata" toglie gli
  ingredienti e `ricetta.porzioni / 2` giorni di "Ogni giorno", e il piatto
  resta nel piano. "Aggiungi al piano" lo mette alle porzioni base.
- **Migrazione** dalla dispensa vecchia (`mealplan_shop_v1`, grammi per id):
  `migraInventarioV1` la traduce per nome di prodotto Notion (`MAPPA_V1`,
  olio e latte da g a ml 1:1). Tutte le scritture passano da
  `assicuraMigrazione()`: se serve migrare e `ricette.json` non c'è, la
  scrittura si rifiuta e non si scrive nessuna chiave.

**Allenamenti** (`workout.html`, script nella pagina). Schede Allenamento,
Peso, Storico, Info. Registra le sessioni, il peso corporeo e i grafici con
Chart.js.
- La scheda è la costante `SCHEDE` (sessioni A e B, decisione 0009): per ogni
  esercizio nome, serie, ripetizioni, recupero e kg di partenza. Il nome è la
  chiave dello storico: rinominarlo stacca le sessioni passate. Una
  superserie o triserie sono esercizi di fila, ciascuno con la sua card e i
  suoi kg; il campo `nota` prende il posto di "recupero …" sotto il titolo.
- Un esercizio aggiunto in fondo a una sessione allunga le serie di una
  sessione in corso con quella scheda, tenendo quelle già segnate; ogni altro
  cambio nel numero di serie le rifà (restano cronometro e note). Quindi gli
  esercizi nuovi si aggiungono in fondo.
- In alto "Sessione A" / "Sessione B": si propone quella dopo l'ultima
  salvata; cambiarla con serie già segnate chiede conferma. "Concludi" si
  attiva con tutte le serie spuntate.
- Reps e kg in grigio vengono dall'ultima sessione che contiene
  quell'esercizio; senza storia, i kg di partenza della scheda.
- `PROGRAMMA` (accanto a `SCHEDE`) si salva con ogni sessione: quando si
  cambia scheda si aumenta di 1. `etichettaSessione` dà "A"/"B" per il
  programma 1 (anche le sessioni senza il campo), "A2"/"B2" per il 2…
- **Scheda Peso** (decisione 0013): il selettore del periodo comanda riquadri e
  grafico. Tendenza = media mobile esponenziale (`PESO_ALFA` 0,1 al giorno,
  pesata nuova pesata `1 − 0,9^giorni`); dopo una pausa di oltre
  `PAUSA_MAX_GIORNI` (14) riparte dalla media della prima settimana e la linea
  si interrompe. Velocità = retta dei minimi quadrati delle pesate del
  periodo, almeno 4 pesate su 6 giorni; sotto `VELOCITA_MIN_GIORNI` (14) usa
  gli ultimi 14. Bilancio = velocità × 7700 kcal/kg. Variazione = tendenza fine
  − inizio periodo; Oscillazione = scarto tipo delle pesate dalla tendenza;
  "Media 7 giorni" resta fissa. Grafico: pesate a puntini, tendenza come linea
  con sfumatura, gli allenamenti come righe verticali (blu A, verde B, grigio
  senza scheda) disegnate dal plugin `pluginAllenamenti`, con le etichette su
  due file quando sono troppo vicine; colori in `--all-a`, `--all-b`,
  `--peso-punto`.
- **Girovita** (decisione 0013): niente analisi. Secondo grafico, alto 130 px,
  sotto quello del peso con gli stessi giorni (in "Max" dalla prima misura di
  peso o di girovita) e l'asse y largo uguale (`ASSE_Y_PX`), così i giorni
  cadono sugli stessi pixel; nascosto se nel periodo non ci sono misure. Il
  riquadro confronta l'ultima misura con quella più vicina a 28 giorni prima,
  fra 21 e 35. Inserimento come il peso, passo 0,5 cm.
- Pesate e girovita sono in due `<details>` chiusi di partenza ("Pesate (n)");
  il render cambia solo contenuto e numero, quindi dopo ✎ o 🗑 restano aperti.
- `workout.html#peso` apre subito la scheda Peso: ci porta la voce "Peso" del
  menu ⋮ del piano pasti.

**Service worker** (`sw.js`):
- Le pagine (ogni navigazione: `/meal-plan/`, `index.html`, `workout.html`)
  sono network-first: la versione nuova arriva appena c'è rete. In cache
  finiscono solo le risposte riuscite; offline si usa la copia della pagina,
  altrimenti `index.html`.
- Anche `ricette.json` è network-first (vedi sotto).
- All'installazione i file si scaricano con `cache: 'reload'`, saltando la
  cache HTTP: altrimenti il SW nuovo poteva congelare lo `script.js` vecchio.
- Tutto il resto è cache-first: i file in `ASSETS` più quelli presi dalla rete
  al primo uso, cioè Chart.js e i Google Fonts.
- All'attivazione cancella le cache con nome diverso da `CACHE_NAME`.

**Ricette da Notion** (`.github/scripts/ricette.py` +
`.github/workflows/ricette.yml`). Ogni ora, al minuto 17, o a mano da
Actions › "ricette da notion" › Run workflow, lo script legge i database
Notion Ricette, Ingredienti e Prodotti e scrive `ricette.json` nella radice.
Il bot committa su `main` solo se il file è cambiato. L'app lo legge
all'avvio.
- Accesso: connessione Notion interna `meal-plan`, in sola lettura, collegata
  ai tre database. Il suo token sta nel secret `NOTION_TOKEN` del repo e, in
  locale, in `.env` nella radice (ignorato da git).
- `ricette.json` non è in `ASSETS` (lo cambia il bot): in `sw.js`
  è network-first come le pagine, e si mette in cache anche
  all'installazione. Con un errore del server si usa la copia in cache.
- Se una richiesta fallisce, o Notion non restituisce ricette o prodotti, lo
  script esce con errore e il file resta quello di prima. Gli avvisi
  (ingrediente senza prodotto, ricetta senza passi, blocchi non esportati)
  finiscono nel riepilogo del run.
- Formato: `{versione: 1, prodotti, ricette}`, ordinati per nome, senza data
  di generazione, così un giro senza modifiche dà un file identico.
  - prodotto: `id`, `nome`, `reparto`, `unita`, `confezione`,
    `tipoConfezione`, `siConta`, `kcal`, `proteine`, `carboidrati`,
    `grassi` (per 100 g, o 100 ml se il prodotto è in ml), `pesoPezzo` (g),
    `baseProteica` (`null` per quasi tutti). Unità e confezione sono `null` per i prodotti che si segnano solo come
    presenti (spezie, aglio, limone…); i valori nutrizionali sono `null`
    dove su Notion sono vuoti (le spezie).
  - ricetta: `id`, `nome`, `icona` (emoji della pagina, o `null`),
    `rotazione`, `provata` (l'app non la usa più), `porzioni`, `kcal` e
    `proteine` (scritti a mano, solo ripiego; `null` se su Notion non ci sono più),
    `base`, `descrizione`, `ingredienti`, `passi`, `note`.
  - ingrediente: `nome`, `quantita` **per porzione** (`null` se `q.b.`),
    `unita`, `prodotto` (id, `null` per l'acqua), `tipo`, `facoltativo`,
    `nota`.
  - `passi` e `note`: `{testo, sotto?}`, presi dal corpo della pagina sotto i
    titoli "Procedimento" e "Note"; `sotto` sono i sotto-punti, un livello.

**Dati in `localStorage`:**

| Chiave | Pagina | Contenuto |
|---|---|---|
| `mealplan_piano_v2` | piano pasti | `{porzioni: {idRicetta: n}, aggiunte: [idRicetta], ogniGiorno: [{prodotto, quantita}]}`; porzioni solo se diverse dalla ricetta, 0 = tolta; `aggiunte` può mancare |
| `mealplan_dispensa_v2` | piano pasti | `{quantita: {idProdotto: n o true/false, "custom_<id>": n}, note}`; senza `siConta` manca solo se `false` |
| `mealplan_custom_v1` | piano pasti | prodotti extra `[{id, name, unit, storeSize, need, category}]` |
| `mealplan_cucina_v2` | piano pasti | spunte della scheda ricetta, fino a "Cucinata" |
| `mealplan_spesa_v2` | piano pasti | righe spuntate della lista, fino a "Spesa fatta" |
| `mealplan_altro_v1` | piano pasti | cose scritte a mano nella lista `[{chiave, nome}]`, fino a "Spesa fatta"; non vanno nel backup |
| `mealplan_shop_v1` | piano pasti | dispensa vecchia: si legge solo per migrare, mai scritta |
| `mealplan_bulk_v1` | piano pasti | vecchia modalità Bulk: non più usata, non cancellata |
| `workout_sessions` | allenamenti | storico delle sessioni `[{date, scheda?, programma?, duration_seconds, notes, sets: [{exercise, set, reps, kg}]}]`; `scheda` solo dalla 0009, `programma` dalla 0013 (assente = 1) |
| `workout_active` | allenamenti | sessione in corso, con `scheda`; senza (formato vecchio) si rifanno le serie e restano cronometro e note |
| `body_weight_log` | allenamenti | pesate |
| `waist_log` | allenamenti | girovita `[{date, cm}]`, una misura per data |

**Codici di import/export** (piano pasti: menu › Backup; allenamenti:
scheda Info):
- Piano pasti: `{v: 2, piano, dispensa, customs}`, come `MP2D_` + base64 del
  deflate ("Copia codice" e Telegram, decisione 0014); si legge ancora `MP2_` +
  base64 di `encodeURIComponent(JSON)`, creato dalle versioni fino alla v23. L'app vecchia li rifiuta senza toccare niente (`_` non è
  base64). Si importano anche i codici vecchi `{inventory, customs, v: 1}`
  (base64, anche senza `encodeURIComponent`, e `DEFLATE_`): passano dalla
  migrazione e lasciano il piano com'è; senza `ricette.json` si rifiutano.
  Un codice che non è del piano pasti si rifiuta prima della conferma.
- Allenamenti: `{workout_sessions, workout_active, body_weight_log,
  waist_log}`, come
  `DEFLATE_<base64>` (si crea così da 0014); si legge ancora base64 di
  `encodeURIComponent(JSON)`. Un codice senza `waist_log` (prima della v25)
  lascia il girovita salvato com'è.
- La copia negli appunti passa a `ClipboardItem` la promessa della
  compressione, per non perdere il gesto dell'utente su Safari; se fallisce,
  il codice resta nel riquadro.

Il backup su Telegram: il pulsante apre `t.me/botchecontaimessaggibot` con il
codice pronto da inviare, con il comando `/backup_mealplan` o
`/backup_workout`.

## Come si usa

- Indirizzo: https://francescodrnz.github.io/meal-plan/
- Installazione su Android (Chrome): menu › "Installa app".
- Installazione su iOS (Safari): Condividi › "Aggiungi alla schermata Home".
- Per spostare i dati su un altro dispositivo: menu › Backup › Copia codice
  (allenamenti: Info), poi sull'altro dispositivo incolla il codice e
  Importa. L'import del piano pasti sovrascrive dispensa ed extra (e il piano,
  con un codice v2), dopo una conferma.

## Misure

- 2026-12-05: codice di backup degli allenamenti con dati come quelli reali
  (~26 sessioni, 60 pesate): 86.164 caratteri nel formato vecchio, 1.116
  compresso. Il backup reale di quel giorno (19 sessioni, 63 pesate) nel
  formato vecchio era di 49.229.
- 2026-10-23: 10 ricette nell'app, fra 1085 e 1100 kcal ciascuna; cache
  `mealplan-v11`.
- 2026-10-23: lo script `ricette.py` ci mette circa 25 s.
- 2026-10-24: `ricette.json` da Notion: 33 ricette (10 in rotazione), 62
  prodotti, 184 KB.
- 2026-10-24: `ricette.json` con le icone: 33 ricette su 33 hanno l'emoji.
- 2026-10-24: piano standard (10 piatti a 2 porzioni) = 10 giorni; fabbisogno
  di esempio: ceci secchi 1670 g (4 pacchi), latte di soia 2750 ml.
- 2026-10-24: `style.css` da 409 a 144 righe (solo le classi degli
  allenamenti).
- 2026-10-25: valori nutrizionali su 44 prodotti (non sulle 18 spezie);
  33 ricette su 33 calcolate per intero, 958–1206 kcal a porzione, da −8% a
  +11% rispetto ai valori a mano. Cache `mealplan-v17`; lo script ci mette
  circa 33 s.
- 2026-11-06: il cron notturno delle 3:17 UTC è partito fra le 9:36 e le 11:00
  UTC negli 8 giorni prima (29 ottobre – 5 novembre). Lancio a mano: circa 40 s
  di Action, deploy su Pages in circa 40 s. `ricette.json`: 40 ricette (10 in
  rotazione), 74 prodotti.
- 2026-11-06: 6 prodotti con la base proteica; 34 ricette con una base proteica,
  5 con due, 1 senza. Base: Riso 10, Pasta 10, Couscous 5, Altro 4, Polenta 3,
  Farro 3, Quinoa 3, Miglio 2. Cache `mealplan-v20`.

## Limiti e comportamenti noti

- **I giri programmati dell'Action non sono puntuali**: GitHub può avviarli
  in ritardo o saltarne qualcuno. Quando una modifica su Notion serve subito,
  si lancia a mano da Actions › "ricette da notion" › Run workflow.
- **Allenamenti, ✓ tagliato a 390 px**: il pulsante ✓ della serie esce di
  circa 15 px dal bordo destro della card (c'era già prima della scheda A/B).
- **Un piatto tolto a mano resta tolto**: le sue porzioni a 0 restano anche
  se su Notion lo togli e lo rimetti in rotazione. Si rimette da "Aggiungi
  piatto".
- **Porzioni diverse già salvate nel piano**: restano valide ma non si cambiano
  più; si azzerano solo togliendo e rimettendo il piatto.
- **La base proteica non ammette eccezioni per ricetta**: viene dai prodotti,
  quindi conta anche una piccola quantità (curry di ceci e stufato sono anche
  "Lenticchie" per 40 g). Una ricetta senza base proteica (la lasagna) sparisce
  con qualunque filtro.
- **Il contorno rosso guarda una ricetta alla volta**: due piatti che
  insieme finiscono un prodotto restano senza contorno; quanto manca per
  tutto il piano lo dice la Spesa. Con la dispensa vuota è quasi tutto rosso.
- **Un aggiornamento non arriva se non aumenti `CACHE_NAME`**: tutto tranne
  le pagine HTML e `ricette.json` è cache-first, e una pagina nuova con JS o
  CSS vecchi può rompersi. Per un attimo, all'aggiornamento, l'HTML nuovo
  gira con il JS vecchio: il ricaricamento su `controllerchange` lo sistema.
- **I valori nutrizionali sono tipici**, da tabelle standard (carboidrati
  come in etichetta UE, senza fibre), non quelli dei prodotti comprati: si
  correggono su Notion dall'etichetta. Il prodotto è quello come si compra
  (legumi e cereali secchi). Pesi per pezzo stimati (cipolla 110 g,
  tortilla 60 g, spicchio d'aglio 5 g…).
- **La dispensa è una stima**: la tengono aggiornata "Spesa fatta",
  "Cucinata" e i −/+. Gli ingredienti facoltativi non contano.
- **Nomi e id dei prodotti su Notion**: la migrazione cerca i prodotti per
  nome; se un prodotto viene ricreato (id nuovo), la sua quantità in
  dispensa sparisce.
- Senza `ricette.json` (primo avvio offline) l'app mostra solo un avviso, e
  dispensa, extra, import ed export si rifiutano finché la migrazione non è
  fatta.
- Tolti con il rework: modalità Bulk, "ultima ricetta", "Azzera dispensa",
  "Consigliati", la scheda Info con le medie.
- **Il bot committa su `main`**: prima di lavorare e di pushare in locale
  serve `git pull`.
- GitHub sospende i workflow pianificati dopo 60 giorni senza attività sul
  repo: se succede, si riattiva da Actions.
- **Scrivere una ricetta su Notion col connettore MCP:** `create-view` con
  `parent_page_id` aggiunge la vista degli ingredienti in fondo alla pagina.
  Quindi prima si crea la pagina solo con "## Ingredienti" e la sua riga,
  poi la vista, poi Procedimento e Note con `insert_content`. Due
  ordinamenti vanno in un solo `SORT BY "Facoltativo" ASC, "Tipo" ASC`: con
  due `SORT BY` resta solo l'ultimo.
- **Il connettore MCP non legge le formule** (`formulaCode` non supportato) e
  non cancella le viste: le formule si leggono con il token, da
  `GET /v1/data_sources/<id>` (`properties.<nome>.formula.expression`);
  viste e colonne si cancellano a mano da Notion.
- Le 10 ricette portate dall'app su Notion hanno l'acqua stimata a tavolino
  e i legumi passati in pentola a pressione: alla prima volta che si
  cucinano, le dosi d'acqua vanno controllate.

## Comandi utili

Prove senza Chrome collegato: Playwright con `uv run --with playwright
python …` (o in un venv, se c'è: `/tmp/pw-venv/bin/python`), con il browser scaricato in una cartella temporanea:
`PLAYWRIGHT_BROWSERS_PATH=<cartella> python -m playwright install chromium`
(circa 120 MB; per `launch()` senza finestra serve anche
`chromium-headless-shell`, che si installa allo stesso modo). Se c'è già un
browser in `~/.cache/ms-playwright` ma di un'altra versione di Playwright, si
passa il suo eseguibile a `launch(executable_path=…/chrome-headless-shell)`
invece di scaricarlo. Le schede si
cambiano cliccando `[data-scheda=piano]` (cambiare solo l'hash non basta). Al primo avvio la pagina si ricarica da sola quando il SW si
installa: aspettare un paio di secondi prima di toccarla. Se la porta 8000 è
già occupata (risponde 404 a tutto), usarne un'altra. Con `color_scheme='dark'` nel contesto si prova il tema
scuro; per provare un aggiornamento del SW si serve una cartella con un link
`meal-plan` che prima punta a `git archive HEAD` estratto e poi al repo.

```sh
python3 -m http.server 8000   # dalla radice, poi http://localhost:8000
set -a; . ./.env; set +a; python3 .github/scripts/ricette.py   # ricette.json in locale
```

In locale il service worker tiene la cache: per vedere le modifiche aumenta
`CACHE_NAME`, oppure usa DevTools › Application › Update on reload.

`python3 -m http.server` non manda `Cache-Control` e risponde 304 in base alla
data del file: per provare un aggiornamento del SW i file nuovi devono essere
più recenti di quelli già serviti, oppure serve un server con `no-cache`.

Per provare il service worker con lo stesso percorso di GitHub Pages
(`/meal-plan/`), servi una cartella che contiene un link al repo:

```sh
mkdir -p /tmp/www && ln -sfn "$PWD" /tmp/www/meal-plan
python3 -m http.server 8001 --bind 127.0.0.1 -d /tmp/www   # http://localhost:8001/meal-plan/
```

Il service worker parte solo su `localhost` o HTTPS. Da un'altra macchina si
passa da un tunnel SSH (`ssh -L 8001:localhost:8001 <host>`) e si apre
`localhost` lì. In DevTools › Network le richieste fatte dal service worker
verso la rete hanno l'icona ⚙.

## Decisioni collegate

- [0001](decisioni/0001-ricette-su-notion-app-come-tasca.md) — ricette su
  Notion, l'app come tasca. Il rework del piano pasti la realizza.
- [0002](decisioni/0002-pagine-network-first.md) — tutte le pagine
  network-first nel service worker, non solo la radice.
- [0003](decisioni/0003-accesso-a-notion.md) — token Notion in sola lettura
  in `.env` per leggere, connettore MCP per scrivere.
- [0004](decisioni/0004-ricette-tutte-piano-rotazione.md) — la scheda Ricette
  mostra tutte le ricette.
- [0005](decisioni/0005-piano-modificabile.md) — il piano è la rotazione più
  le modifiche fatte dal telefono (`aggiunte`, porzioni a 0).
- [0006](decisioni/0006-ricette-raggruppate-come-il-piano.md) — la scheda
  Ricette raggruppa per "Nel piano", non per la casella di Notion.
- [0007](decisioni/0007-kcal-e-macro-calcolati-dai-prodotti.md) — kcal e
  macro calcolati dai valori dei prodotti; i numeri a mano solo come
  ripiego.
- [0008](decisioni/0008-contorno-rosso-dispensa.md) — contorno rosso:
  ogni ricetta da sola contro la dispensa, alle porzioni del piano.
- [0009](decisioni/0009-scheda-palestra-a-b.md) — scheda palestra A/B
  scritta in `workout.html`, serie sempre quelle della scheda.
- [0010](decisioni/0010-ricette-ogni-ora.md) — `ricette.json` rigenerato ogni
  ora; il lancio a mano resta per quando serve subito.
- [0011](decisioni/0011-base-proteica-dai-prodotti.md) — base proteica ricavata
  dai prodotti, non scritta sulle ricette.
- [0012](decisioni/0012-piano-senza-porzioni.md) — nel Piano si toglie il piatto
  e basta; il −/+ della ricetta serve solo per vedere le quantità.
- [0013](decisioni/0013-analisi-del-peso.md) — tendenza esponenziale, velocità
  dalla retta, allenamenti sul grafico col numero di programma, girovita su un
  grafico a parte.
- [0014](decisioni/0014-codici-compressi.md) — anche "Copia" crea codici
  compressi; i vecchi si importano ancora.
