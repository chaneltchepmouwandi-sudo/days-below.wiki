```text
==================================================
1. Funzionalità Implementate 
==================================================

Days Below offre un set di meccaniche mirate a simulare un'esperienza GDR di sopravvivenza in 2D. Le principali funzionalità includono:

--------------------------------------------------
Gestione Risorse, Inventario e Crafting
--------------------------------------------------
* Gestione dinamica dell'inventario a slot: logica di raccolta, immagazzinamento e consumo delle risorse di prima necessità.
* Sistema di crafting: sintesi di nuovi strumenti e materiali di sopravvivenza tramite l'impiego di ricette.

--------------------------------------------------
Meccaniche GDR e Sopravvivenza
--------------------------------------------------
* Engine probabilistico: risoluzione degli eventi di gioco e dell'esito delle azioni tramite algoritmi basati sul lancio di dadi (RNG).
* Tracking dello stato vitale: monitoraggio e aggiornamento persistente dei parametri del personaggio (salute, fame, sete, energia).

--------------------------------------------------
Esplorazione e Missioni
--------------------------------------------------
* Mappa interattiva: interfaccia di esplorazione per la navigazione delle aree esterne al bunker.
* Sistema di incarichi: attivazione e completamento di missioni per l'approvvigionamento di beni.

--------------------------------------------------
Progressione Temporale
--------------------------------------------------
* Ciclo di vita: tracciamento dei giorni trascorsi e progressione delle fasi di gioco.
* Decadimento parametrico: calcolo del deterioramento delle statistiche vitali del personaggio in proporzione allo scorrere del tempo.

--------------------------------------------------
Persistenza e Salvataggio
--------------------------------------------------
* Serializzazione dello stato: salvataggio e caricamento della partita in formato JSON (tramite Gson).
* Conservazione dei progressi: mantenimento dell'inventario, delle statistiche vitali e del giorno corrente tra le diverse sessioni di esecuzione.