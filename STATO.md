# Stato del progetto

Aggiornato il 2026-12-10.

App pubblicata su GitHub Pages da `main`
(https://francescodrnz.github.io/meal-plan/). Cache del service worker:
`mealplan-v26`. L'interfaccia nuova del piano pasti e il backup `MP2D_` col
bot Telegram sono stati provati sul telefono; i valori nutrizionali, il
contorno rosso e i ritocchi della v20 solo in locale con Playwright.

- **Piano pasti** (`index.html`, `script.js`, `piano.css`): grafica e flussi
  del mockup della decisione 0001 (`decisioni/0001-mockup.html`). Schede
  Ricette (raggruppata "Nel piano" / altre, decisione 0006; con le etichette
  della base e della base proteica e il filtro multiplo per base proteica,
  decisione 0011), Piano, Spesa in basso, emoji delle ricette da Notion. Piano =
  rotazione più le modifiche dal telefono (decisione 0005): "Aggiungi piatto", ✕
  per togliere; il −/+ della scheda ricetta serve solo per vedere le quantità
  (decisione 0012). Spesa "A casa" (da comprare e ce l'hai già divise per
  reparto) / "Al super" con "Aggiungi altro". Dispensa stimata, migrazione
  e codici `MP2_` / `MP2D_` invariati. Kcal, proteine, carboidrati e grassi
  a porzione calcolati dai valori dei prodotti (decisione 0007), con i
  numeri scritti a mano solo come ripiego. Contorno rosso sulle ricette
  per cui la dispensa non basta (decisione 0008), e nella scheda ricetta sui
  singoli ingredienti che mancano. Provato in locale con Playwright a 390 px,
  chiaro e scuro, compreso l'aggiornamento dalla v19 con dati e codici vecchi.
- **Allenamenti** (`workout.html`): scheda palestra a rotazione A/B
  (decisione 0009), con la sessione da scegliere in alto; sessioni, peso
  corporeo e grafici con Chart.js; `style.css` contiene solo le sue classi.
  Sessione B con la scheda nuova: leg press a una gamba per prima e, in
  fondo, la triserie al cavo curl + pushdown + alzate laterali (12–15,
  partenza 5 kg), recupero 1:30 dopo il giro, come tre card (campo `nota`).
  Rep range ristretti (v26): lat machine, leg curl e rematore seduto 8–10,
  reverse fly 10–12; non ancora visti sul telefono.
  Scheda A/B provata in locale con Playwright a 390 px, non ancora sul
  telefono. Scheda Peso con tendenza, velocità, bilancio stimato,
  variazione e oscillazione sul periodo scelto, e gli allenamenti A/B sul
  grafico (decisione 0013); girovita (`waist_log`, nei backup) con un
  secondo grafico allineato sotto quello del peso e il confronto a 4
  settimane; pesate e girovita in elenchi chiusi di partenza; la voce "Peso"
  del menu ⋮ del piano pasti apre `workout.html#peso`. Tutto provato sul
  telefono (v25). Ogni sessione salva il
  numero di programma (`PROGRAMMA = 1`); salvataggio non ancora provato
  sul telefono.
- **Codici di backup:** "Copia" crea quelli compressi su tutte e due le
  pagine (decisione 0014); provati con Playwright, non ancora sul telefono.
- **Service worker:** pagine e `ricette.json` network-first (decisione
  0002), il resto cache-first; all'installazione scarica con
  `cache: 'reload'`.
- **Notion** (decisione 0001): 40 ricette, 10 in rotazione, tutte con
  l'icona emoji, e 74 prodotti; 53 con kcal per 100 g/ml (le spezie
  no), valori tipici da tabelle; 6 con la base proteica. Base delle ricette: Riso,
  Pasta, Couscous, Polenta, Farro, Quinoa, Miglio, e Altro dove non c'è un
  cereale. Le quantità nelle pagine sono per le
  porzioni base: "Porzioni da fare" non è più usata, restano da cancellare a
  mano la proprietà, le due colonne che ne dipendono e la vista "Lista
  spesa". In "Standard ricette" curcuma, paprika dolce e alloro sono segnate
  come da comprare.
- **`ricette.json`:** lo genera ogni ora la GitHub Action "ricette da
  notion" (decisione 0010, con `icona`, i valori nutrizionali e la base proteica
  dei prodotti); il bot committa su `main` solo se il file
  cambia. Il giro orario non è ancora stato osservato; il lancio a mano funziona.

Prossimo passo: provare sul telefono la copia dei
codici compressi e il salvataggio di una sessione; la sessione B con la
triserie in palestra; controllare che i giri orari partano; poi la pulizia a
mano su Notion.
