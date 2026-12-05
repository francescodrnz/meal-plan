# 0014 — Codici di backup compressi anche per la copia

Stato: decisa il 2026-12-05
Unità: app

## Contesto
"Copia Dati" degli allenamenti produceva base64 di `encodeURIComponent(JSON)`:
con un mese di pesate e 19 sessioni erano circa 49.000 caratteri, scomodi da
incollare. Il backup Telegram usava già il deflate.

## Alternative
- A) Lasciare la copia com'era.
- B) Copia compressa (`DEFLATE_` negli allenamenti, `MP2D_` nel piano pasti),
  scritta negli appunti con un `ClipboardItem` che riceve la promessa della
  compressione, così su Safari il tocco vale ancora come gesto dell'utente.
- C) Chiavi più corte nel JSON: cambia la forma dei dati, serve una migrazione.

## Scelta
B — circa dieci volte più corto senza toccare il formato dei dati; l'import
leggeva già i compressi.

## Conseguenze verificate
- Dati di prova come quelli reali: da 86.164 a 1.116 caratteri. Andata e
  ritorno identica su tutte e due le pagine; i codici vecchi (`MP2_`, base64
  semplice) si importano ancora.
- Non ancora provato sul telefono: se la copia negli appunti fallisce, il
  codice resta nel riquadro da copiare a mano.
