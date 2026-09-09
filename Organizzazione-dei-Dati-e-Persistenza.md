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

--------------------------------------------------
Garanzia della Persistenza tramite Gson
--------------------------------------------------
* Serializzazione JSON: Per garantire la persistenza dei dati su disco locale, il progetto integra la libreria esterna **Gson** (Google JSON). Al momento del salvataggio, l'intero stato del Model viene serializzato in una stringa di testo strutturata in formato JSON e scritta su un file di testo.
* Deserializzazione (Caricamento): Quando il giocatore sceglie di caricare una partita, Gson si occupa di parsare il file JSON e di ricostruire automaticamente l'albero degli oggetti Java in memoria, ripristinando in modo preciso l'inventario, le statistiche e il giorno corrente.

--------------------------------------------------
Gestione del Flusso di I/O
--------------------------------------------------
* Il ruolo di `SaveManager`: Le operazioni fisiche di Input/Output (I/O) sul file system non sono mescolate con le logiche di gioco. Sono state delegate interamente alla classe `SaveManager` (nel package `controller`), che funge da strato di interfaccia tra l'applicazione e il disco.
* Sicurezza dei Dati: Il sistema di salvataggio gestisce le eccezioni di I/O (come file mancanti, permessi negati o dati corrotti) per evitare crash imprevisti dell'applicazione durante la lettura o la scrittura del file di salvataggio.