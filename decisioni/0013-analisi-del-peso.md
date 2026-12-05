# 0013 — Analisi del peso e allenamenti sul grafico

Stato: decisa il 2026-12-05
Unità: app

## Contesto
Con le pesate quotidiane la scheda Peso mostrava solo la media degli ultimi 7
giorni contro i 7 prima. Servivano numeri che dicano la direzione al netto
delle oscillazioni di acqua e cibo, e sul grafico i giorni di allenamento con
la scheda, in un modo che regga quando la scheda cambierà.

## Alternative
- Tendenza: A) media semplice degli ultimi 7 giorni; B) media mobile
  esponenziale al 10% per giorno, che reagisce prima e regge i giorni saltati.
- Velocità: A) differenza fra due medie; B) retta dei minimi quadrati sulle
  pesate del periodo scelto.
- Allenamenti: A) lettere nuove a ogni scheda (C/D…); B) numero di programma
  salvato con la sessione, etichetta "A"/"B" per il programma 1, "A2"/"B2"…
- Girovita (chiesto dopo): A) secondo asse sullo stesso grafico; B) secondo
  grafico sotto, con gli stessi giorni.

## Scelta
B in tutti e quattro. Il doppio asse fa sembrare legate o slegate due misure a
seconda di come si scelgono le scale; la retta usa tutte le pesate invece di
due medie; il numero di programma non esaurisce le lettere.

## Conseguenze verificate
- Con i dati reali (63 pesate, pausa luglio–novembre) la tendenza partita dalla
  prima pesata dopo la pausa (89,5, alta) dava variazione −0,3 kg contro
  velocità +0,25 kg/sett sullo stesso mese: si riparte dalla media della prima
  settimana dopo pause di oltre 14 giorni, e i due numeri tornano coerenti.
- Su 7 giorni la retta dava +0,8 kg/sett (+880 kcal): solo rumore. Sotto i 14
  giorni velocità e bilancio usano gli ultimi 14.
- Provato con Playwright a 390 px, chiaro e scuro, e sul telefono (v24).
