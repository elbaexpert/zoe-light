# ZOE LIGHT — stato tecnico

Aggiornamento: 2026-12-04

## Release
- Applicazione statica, nessun servizio a pagamento introdotto.
- Ramo di staging: `staging/zoe-luganese-20261204`.
- Commit applicativo pubblicato nel ramo principale: `d3e6b8ed8c24ea9d3c3c330d532a88bb378ffc57`.
- Checkpoint precedente alla revisione: `5285b423983d7f2baaa3ec24a94e58d907e23261`. Per rollback, ripristinare il solo index.html da tale commit, dopo verifica delle modifiche concorrenti. Non azzerare localStorage.

## Dati
- 166 contatti territoriali per candidature spontanee (46 beauty, 61 moda, 13 cosmetica, 13 eventi, 21 reception, 12 musica). Sono contatti, non posti di lavoro aperti; directory secondarie e schede precedenti richiedono riconferma.
- 0 offerte completamente verificate; 7 piste non confermate separate dagli annunci attivi; 0 eventi datati pertinenti confermati.
- La pagina usa 3 array JSON: `jobs`, `prospects`, `recruitEvents`. Per un annuncio usare `verification: "verified"` solo con prova di data recente, candidatura ancora aperta, fonte originale specifica, mansioni e trasporto compatibili. Altrimenti `verification: "pending"`, con motivo. Campo `checked` data ISO.
- Conservare ID, chiave localStorage e dati già salvati. Non pubblicare CV, documenti o dati personali. I contatti professionali devono provenire da fonti pubbliche.

## Test e operatività
- PASS: parsing JavaScript, rendering simulato DOM, contatori, filtri per settore/località/stato, distinzione verified/pending, persistenza simulata di preferiti/visti/stati, ID univoci e preesistenti, lettura dopo scrittura staging e ramo principale.
- NON VERIFICATO: rendering su browser reale e pubblicazione HTTP (accesso pubblico non riuscito dall'ambiente di controllo); orari e tragitti individuali non certificati. Link ai trasporti pubblici e raggruppamenti geografici non equivalgono a itinerari cronometrati.
- Il controllo giornaliero è stato configurato; la prima esecuzione della nuova configurazione non è ancora collaudata.

## Aggiornamenti successivi
Leggere sempre index.html dal ramo corrente prima di cambiare dati. Non sostituire la struttura con versioni precedenti; verificare fonti, date, duplicati e filtri. Fare test e usare SHA corrente; rileggere il risultato. Non presentare una ricerca generica o una candidatura spontanea come posto aperto.
