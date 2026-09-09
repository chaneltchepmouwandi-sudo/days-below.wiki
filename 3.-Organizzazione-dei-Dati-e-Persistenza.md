```text
==================================================
3. Organizzazione dei Dati e Persistenza
==================================================

La gestione dello stato della partita e la sua conservazione tra le diverse sessioni di gioco sono garantite tramite un sistema di serializzazione strutturata.

--------------------------------------------------
Organizzazione Logica dei Dati in Memoria
--------------------------------------------------
* Rappresentazione a Oggetti: Durante l'esecuzione, l'intero stato del gioco risiede all'interno delle istanze del package `model`. I parametri vitali sono mantenuti in `Survivor`, l'avanzamento temporale in `Bunker`, e le risorse in liste di oggetti `Item` e `Consumable`.
* Isolamento del Dominio: I dati sono rigorosamente separati dalla logica di presentazione (View) e dal motore di gioco (Controller). Questa indipendenza rende gli oggetti del Model dei perfetti "contenitori" di dati (simili ai POJO - Plain Old Java Object), facilmente esportabili.

[Entità Base]
   |-- Item (Proprietà condivise: ID, Nome, Descrizione)
   |
[Specializzazioni / Ereditarietà]
   |-- Consumable (Aggiunge: Valori di ripristino per Fame/Sete/Salute)
   +-- Recipe     (Aggrega: Lista di Item richiesti + Item risultante

--------------------------------------------------
Garanzia della Persistenza tramite Gson
--------------------------------------------------
* Serializzazione JSON: Per garantire la persistenza dei dati su disco locale, il progetto integra la libreria esterna **Gson** (Google JSON). Al momento del salvataggio, l'intero stato del Model viene serializzato in una stringa di testo strutturata in formato JSON e scritta su un file di testo.
* Deserializzazione (Caricamento): Quando il giocatore sceglie di caricare una partita, Gson si occupa di parsare il file JSON e di ricostruire automaticamente l'albero degli oggetti Java in memoria, ripristinando in modo preciso l'inventario, le statistiche e il giorno corrente.

[Oggetti Java in Memoria]                         [Formato Testuale JSON]
+-----------------------+   Serializzazione       +-----------------------+
| Survivor (health: 80) | ----------------------> | {                     |
| Bunker (day: 5)       |                         |   "health": 80,       |
| Inventory (items: 3)  | <---------------------- |   "day": 5            |
+-----------------------+   Deserializzazione     | }                     |
                            (Libreria Gson)       +-----------------------+

--------------------------------------------------
Gestione del Flusso di I/O
--------------------------------------------------
* Il ruolo di `SaveManager`: Le operazioni fisiche di Input/Output (I/O) sul file system non sono mescolate con le logiche di gioco. Sono state delegate interamente alla classe `SaveManager` (nel package `controller`), che funge da strato di interfaccia tra l'applicazione e il disco.
* Sicurezza dei Dati: Il sistema di salvataggio gestisce le eccezioni di I/O (come file mancanti, permessi negati o dati corrotti) per evitare crash imprevisti dell'applicazione durante la lettura o la scrittura del file di salvataggio.

Flusso di Salvataggio (Write):
[Model in RAM] ---> [SaveManager] ---> [Libreria Gson] ---> [File .json su Disco]

Flusso di Caricamento (Read):
[File .json su Disco] ---> [SaveManager] ---> [Libreria Gson] ---> [Model in RAM]

--------------------------------------------------
Rappresentazione Strutturale del Salvataggio
--------------------------------------------------
Di seguito un esempio semplificato della struttura dell'albero JSON generato da Gson durante la serializzazione dello stato di gioco:

{
  "save_file": {
    "bunker_state": {
      "current_day": 14
    },
    "survivor_state": {
      "health": 100,
      "hunger": 45,
      "inventory": [
        { "id": "item_water", "quantity": 2 },
        { "id": "item_medkit", "quantity": 1 }
      ]
    }
  }
}