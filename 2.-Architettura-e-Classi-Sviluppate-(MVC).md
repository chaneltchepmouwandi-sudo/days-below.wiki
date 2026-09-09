```text
==================================================
2. Architettura e Classi Sviluppate (MVC)
==================================================

L'architettura del sistema si fonda sul pattern Model-View-Controller (MVC) per garantire il disaccoppiamento e una rigida separazione dei compiti. Di seguito sono elencate le responsabilità associate alle classi sviluppate nei rispettivi package.


+-------+     Azioni utente     +------------+
| View  | --------------------> | Controller |
| (GUI) |                       |  (Flusso)  |
+-------+                       +------------+
    ^                                 |
    |      Aggiorna stato / dati      v
    +--------------------------+----------+
                               |  Model   |
                               +----------+

--------------------------------------------------
Model (Logica di Dominio)
--------------------------------------------------
Il package `model` incapsula lo stato del gioco, i dati e la logica di business:
* Survivor: Gestisce le statistiche vitali del personaggio (salute, fame, sete, energia) e il loro decadimento.
* Bunker: Rappresenta la base operativa e il ciclo temporale (giorni trascorsi).
* Item / Consumable: Modellano gli oggetti fisici, le risorse di gioco e i beni consumabili.
* Recipe: Contiene la struttura dati per il sistema di crafting.
* Dice: Implementa la logica probabilistica legata al lancio dei dadi per la risoluzione degli eventi.

[Package: model]

      (Generazione Eventi)          (Ciclo Temporale)
            +------+                   +--------+
            | Dice |                   | Bunker |
            +------+                   +--------+
               |                            |
               v                            v
+------------------------------------------------------+
|                       Survivor                       |
|   (Statistiche Vitali e Gestione dell'Inventario)    |
+------------------------------------------------------+
               |                            |
         (Consuma/Usa)                (Sintetizza)
               v                            v
         +------------+                +---------+
         | Consumable | ---[Estende]-> |  Item   |
         +------------+                +---------+
                                            ^
                                            | (Richiede)
                                       +--------+
                                       | Recipe |
                                       +--------+

--------------------------------------------------
View (Presentazione GUI)
--------------------------------------------------
Il package `view` contiene esclusivamente i componenti visivi in Java Swing e non esegue calcoli sui dati:
* Finestra Principale: `GameWindow` funge da frame contenitore per l'intera applicazione.
* Pannelli (Panels): `TitlePanel`, `ProloguePanel`, `MenuPanel`, `TopStatsPanel`, `ExplorationMapPanel` ed `ExploringPanel` gestiscono l'interfaccia di navigazione, le mappe e l'HUD delle statistiche.
* Finestre di Dialogo (Dialogs): `InventoryDialog`, `RecipeBookDialog`, `RadioCraftingDialog`, `MissionsDialog`, `GuideDialog`, `VictoryDialog` e `GameOverDialog` gestiscono i pop-up interattivi e la risposta visiva agli eventi.
* Utilità: `UIUtils` fornisce metodi di supporto centralizzati per il rendering grafico.

[GameWindow]
 |
 |-- (Pannelli Fissi)
 |   |-- TopStatsPanel (HUD Costante)
 |   +-- ExploringPanel (Area di Gioco Principale)
 |
 +-- (Dialogs a Scomparsa / Pop-up)
     |-- InventoryDialog  (Tasto I)
     |-- RecipeBookDialog (Tasto R)
     +-- MissionsDialog   (Tasto M)

--------------------------------------------------
Controller (Coordinamento e Flusso)
--------------------------------------------------
Il package `controller` intercetta gli input dell'utente e aggiorna i dati:
* GameEngine: È il nucleo operativo (gestore del flusso). Inoltra le interazioni della View al Model, verifica l'esito delle azioni e orchestra il cambio di schermate.
* SaveManager: Si occupa della logica di I/O per il salvataggio e caricamento della partita (persistenza dei dati).

+----------------+     Avvia Partita      +----------------+
|   MenuPanel    | ---------------------> | ExploringPanel |
+----------------+                        +----------------+
        ^                                    |         |
        | Torna al Menu                      |         |
        |                                    v         |
+----------------+      Punti Vita = 0    +-----+      |
| GameOverDialog | <--------------------- | RNG | <----+ Interazione
+----------------+      (Check Parametri) +-----+      / Evento

--------------------------------------------------
Struttura del Progetto (Directory)
--------------------------------------------------
src/
|-- main/
|   |-- java/
|   |   |-- it/unicam/cs/mpgc/rpg129668/
|   |   |   |-- controller/
|   |   |   |-- model/
|   |   |   +-- view/
|   |   +-- Main.java
|   +-- resources/
+-- build.gradle