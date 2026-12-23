# Fiato e Ferro · Ciclo 2

Webapp statica che mostra la scheda di allenamento del giorno. Si apre da Safari su iPhone e si aggiunge alla schermata Home (Condividi → Aggiungi alla schermata Home).

URL: https://advfmosca.github.io/fiato-e-ferro/

## Come si cambia il programma

Tutti i dati stanno in `program.json`: esercizi, serie, ripetizioni, carichi, recuperi, calendario, regole, cibo e integratori.

- Per cambiare un carico basta modificare il campo `load` dell'esercizio. Un carico ancora da confermare ha `"flags": ["proposal"]`: quando arriva il numero vero si aggiorna `load` e si toglie `proposal`.
- Aggiorna anche `version` (data della modifica): compare in fondo all'app.
- Pump: un esercizio con il blocco `"pump": { "fromWeek": 2, "toWeek": 8, "rest": "45 s", "text": "…" }` mostra il tag «Pump», usa quel recupero e la nota sul drop set dalla settimana `fromWeek` fino alla `toWeek` (facoltativa). Nelle settimane di scarico e nella pausa festiva il pump si spegne da solo. Nella mail l'esercizio ha `pump: true`.
- `program.json` non richiede di alzare la versione del service worker: l'app lo chiede alla rete e usa la copia in cache solo offline.

## Quando si cambia il codice

Se cambiano `index.html`, `app.js`, `style.css` o le icone, alza `VERSION` in `sw.js`: al primo avvio dopo il deploy l'app scarica i file nuovi e si ricarica da sola.

## Registro

I kg e le ripetizioni registrati restano nel `localStorage` del telefono (chiave `fef.v1`). Non arrivano a Claude da soli: il pulsante «Copia il riepilogo della settimana» nella sezione Registro prepara il testo da incollare in chat.

## Invio a Claude

A fine seduta il tasto «Invia a Claude» apre Mail con la seduta già scritta; nel Registro c'è lo stesso per la settimana. L'indirizzo lo inserisce l'utente nell'app e resta nel telefono, non nel codice.

- Oggetto: `[Fiato e Ferro] Seduta <giorno gg/mm> · Scheda X` oppure `[Fiato e Ferro] Settimana <date>`.
- Corpo: riepilogo leggibile, poi i dati in JSON tra le righe `---DATI---` e `---FINE---`.
- Seduta (`kind: "session"`): data, settimana, blocco, scarico/pausa, scheda, versione, stato (`done`/`skipped`), spalla, nota ed elenco esercizi con previsto (`plan`, `load`), fatto (`kg`, `reps`, `sets` su `of`) e `done`.
- Campi lasciati vuoti valgono come previsti: in quel caso `kg`/`reps` riportano il previsto e `kgDefault`/`repsDefault` sono `true`.
- Seduta extra (`extra: true`): in pausa festiva, nei giorni senza seduta e mai la domenica, da Oggi si può aggiungere una scheda, con serie piene o ridotte. Non si può scegliere la scheda già fatta il giorno prima o il giorno dopo. La scheda in calendario il giorno dopo si può anticipare (`early: true`, senza `extra`): vale come quella del calendario e il giorno dopo diventa riposo.
- Settimana (`kind: "week"`): le sedute dei giorni con dati, i giorni saltati e le misure del sabato.

Per ricalibrare: cercare in Gmail `subject:"[Fiato e Ferro]"`, leggere i blocchi JSON e aggiornare `program.json`.

## Prova in locale

```bash
python3 -m http.server 8765
```

Poi apri `http://localhost:8765/?data=2026-12-14` per simulare una data qualsiasi.
