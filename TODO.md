# Da fare

Solo azioni aperte. Quando una è fatta si cancella: l'esito va nel README
dell'unità o in una decisione, e la cronaca resta nel commit. Regole in
CONVENZIONI.md, idee non urgenti in BACKLOG.md.

## Allenamenti

- [M] Scheda Peso (in un'altra sessione, prompt già pronto): voce "Peso" nel
  menu ⋯ di `index.html` che apre `workout.html#peso`; girovita (chiave nuova,
  nei codici di export) con un secondo grafico sotto quello del peso
  (decisione 0013); elenchi di pesate e girovita collassabili.

- [S] Provare sul telefono "Copia Dati" (allenamenti) e "Copia codice" (piano
  pasti): deve uscire il messaggio di copia e il codice deve essere corto
  (decisione 0014); poi reimportarlo.

- [S] Far stare il ✓ delle serie dentro la card a 390 px (esce di ~15 px):
  input un po' più stretti o etichette "reps"/"kg" più piccole.

## Notion

- [S] Controllare con `gh run list --workflow "ricette da notion"` che i giri
  orari partano davvero e con quanto ritardo (decisione 0010). Se restano
  buchi di ore, riaprire la scelta con le alternative lì elencate.

- [S] Quando i valori calcolati ti convincono (decisione 0007): in "Ricette"
  cancellare a mano "Kcal/porzione" e "Proteine/porzione (g)". Lo script
  regge la mancanza; da lì una ricetta con un prodotto senza valori mostra
  "?" invece dei numeri scritti a mano.

- [S] A mano, perché il connettore non può farlo da solo: in "Ingredienti"
  cancellare la vista "Lista spesa" e le proprietà "In lista" e "Porzioni da
  fare (ricetta)"; poi in "Ricette" la proprietà "Porzioni da fare". Nessuna
  serve più: la formula "Porzioni" usa solo le porzioni base, e lo script
  dell'Action non le legge.
