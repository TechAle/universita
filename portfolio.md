---
name: Pipeline di Continuous Integration per Sistemi Cyber-Fisici
tagline: Validare il software di un treno, versione per versione
description: Piattaforma per validare le versioni del software safety-critical di un treno, con artefatti, sequenze di test e tracciabilità verso i requisiti. Backend Python e FastAPI, database relazionale e concorrenza gestita a mano. Nata da uno stage industriale, è la mia tesi.
highlight: Tracciabilità · asincrono · tesi
stack:
  linguaggi: [Python, JavaScript]
  backend: [FastAPI, API]
  database: [SQLite]
  devops: [Docker]
types: [backend, frontend, fullstack, devops, ci-cd, concorrenza]
priority: 0
status: finished
start_date: 2026-06
end_date: 2026-09
---

Un posto solo per validare ogni versione del software di un treno, invece di cartelle e fogli di calcolo sparsi.

## Contesto

Durante lo stage ho lavorato su un progetto più ampio: il software di controllo di motrici ferroviarie, quindi software safety-critical, dove ogni versione va validata prima di essere approvata. I test di certificazione sono complessi e difficili da far girare in una pipeline di integrazione continua, e i dati che servono, gli eseguibili da validare e le sequenze di test, vivevano in cartelle e fogli di calcolo separati.

La tesi è la piattaforma che ho costruito per risolvere quel problema: un posto solo dove depositare gli artefatti, importare le sequenze di test, tenerne le versioni e la tracciabilità verso i requisiti.

## Il mio ruolo

Progetto interamente mio: analisi dei requisiti, schema del database, back-end, front-end, API e documentazione. Nato come tesi di laurea, con relatore e co-relatore del dipartimento di Informatica.

È il progetto in cui ho fatto la parte che nelle aziende conta di più: API asincrone, uno schema di database pensato per la tracciabilità e la concorrenza gestita a mano, invece di sperare che non si rompa.

## Cosa fa

- **Artifact Repository**: caricamento, download, rinomina e cancellazione degli artefatti, cioè gli eseguibili e i file da validare, organizzati in contenitori a un solo livello.
- **Test Sequence Repository**: le sequenze di test che mettono alla prova quegli eseguibili; import di un archivio ZIP con i fogli Excel dei test e i CSV di tracciabilità; gestione delle versioni e delle relazioni tra test sequence, feature, test case e requisiti. Le sequenze di test sono migliaia, e i file che le compongono pesano diversi MB l'uno: il sistema deve reggere un carico elevato senza rallentamenti.
- **Versioni identificate dall'hash**: ogni revisione di un file di test è una versione con la sua impronta, collegata alla precedente, così la storia si ricostruisce senza numeri progressivi da tenere allineati.
- **API REST** con prefissi separati per i due domini, `/ar/` e `/ts/`, e risposte sempre nello stesso formato.
- **Due dashboard web**, una per gli artefatti e una per i test, con caricamento dei file, validazione degli errori, tabelle e strumenti di prova delle API.

## Architettura

Python 3.10 con FastAPI e SQLite, su tre livelli: `main.py` gestisce rotte e risposte HTTP, i repository di dominio contengono la logica, `SQLManager` e `FileManager` si occupano della persistenza. I file binari stanno sul file system, i metadati e le relazioni nel database: nessun BLOB, il database resta leggero e il file system fa il suo mestiere.

Il modello relazionale è costruito attorno alla tracciabilità: le test sequence si collegano in molti-a-molti alle coppie feature e test case, che a loro volta si collegano ai requisiti, con indici sulle chiavi esterne per le query di join più frequenti.

Il front-end è JavaScript puro con Bootstrap 5, organizzato secondo MVC: uno stato centrale come unica fonte di verità, moduli separati per le chiamate API, renderer per le tabelle e handler per gli eventi. Niente framework, per scelta.

## Scelte tecniche

- **FastAPI invece di Flask**: Flask gestisce le richieste in modo sincrono, e con i volumi di questo progetto avrebbe serializzato il lavoro. FastAPI è asincrono e valida i dati in ingresso da solo.
- **Concorrenza gestita esplicitamente**: SQLite è aperto con `check_same_thread=False`, quindi la sincronizzazione è a carico dell'applicazione. Per il database ho usato un lock lettori-scrittori equo, che evita la starvation; per il file system un lock per singolo percorso, con conteggio dei riferimenti, così due file diversi si scrivono in parallelo mentre lo stesso file resta protetto.
- **Download in streaming a blocchi da 1 MB**: un artefatto grande non finisce in memoria e il lock resta preso per tutta la durata del trasferimento, non solo per l'apertura.
- **Risposta uniforme**: ogni endpoint restituisce codice e dati nello stesso formato, così il front-end gestisce gli errori in un punto solo.
- **Moduli attivabili da configurazione**: ogni repository si può spegnere senza toccare le rotte, e in quel caso risponde 404.

## Stato e limiti

La tesi è discussa e il progetto ha soddisfatto i requisiti concordati, ma non è in produzione: prima dell'integrazione serve un deployment pilota in un ambiente ridotto, per far emergere i problemi dei flussi reali.

I limiti li ho scritti nella tesi e li ripeto qui: manca un sistema di autenticazione, quindi la paternità di artefatti e test è tracciata ma non garantita; l'aggiornamento delle test sequence dal portale dell'agenzia ferroviaria è ancora manuale; e alcune parti del livello di persistenza hanno ridondanze che andrebbero rifattorizzate. La relazione completa, con lo schema del database e la documentazione di tutte le API, è nel repository.
