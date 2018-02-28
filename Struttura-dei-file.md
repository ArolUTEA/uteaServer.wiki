# Struttura del progetto

La struttura delle cartelle del progetto segue le direttive suggerite dalla
versione di **Meteor 1.4**, ed in particolare non viene sfruttato il caricamento
automatico dei file presenti nella cartella principale.

Tutti i file sono inseriti in cartelle dedicate:

| Cartella | Quando richiamata? |
| -------- | ------------------ |
| `client` | Contiene il codice richiamato automaticamente dall'app _client_ |
| `server` | Contiene il codice richiamato automaticamente dall'app _server_ |
| `imports`| il codice all'interno deve essere esplicitamente incluso |
| `public` | contiene file di risorsa disponibili pubblicamente lato *client* |
| `private`| contiene file di risorsa visibili solo dal lato *server* |

In particolare la cartella `imports` è a sua volta suddivisa nelle seguenti
sottocartelle così gestite:

| `imports/`| |
|---|---|
| `startups/client` | codice richiamato dall'applicativo *client* |
| `startups/server` | codice richiamato dall'applicativo' *server* |
| `startups/both` | codice richiamato entrambi gli applicativi |
| `api/`          | codice di gestione delle *collection* dati|
| `ui/layouts`    | codice di base delle pagine (body) |
| `ui/pages`      | codice relativo alle diverse pagine gestite dal *Router* |
| `ui/components` | contiene le componenti delle pagine con i *template*|
| `ui/stylesheets`| codice CSS delle pagine che ne descrive la veste grafica |


## Albero delle chiamate relative al progetto Client


|  client/  | imports/startups/   |   | imports/ui/| |
| --- | --- | --- | --- | --- |
| main.js | client/index.js | ./routes.js | layouts/body/body.js | ` ./body.html `|
|         |                 |           | pages/home/home.js |
|         |                 |           | pages/not-found/not-found.js |
