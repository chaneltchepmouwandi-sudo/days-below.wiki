```text
==================================================
4. Estensibilità e Integrazione Nuove Funzionalità
==================================================

Il progetto Days Below è stato ingegnerizzato per garantire un alto grado di manutenibilità e scalabilità, permettendo l'aggiunta di nuove feature con un impatto minimo sul codice preesistente.

--------------------------------------------------
Architettura Modulare (Separation of Concerns)
--------------------------------------------------
* Indipendenza della GUI: Grazie al pattern MVC, è possibile introdurre nuove schermate, pop-up o componenti visivi nel package `view` senza alterare in alcun modo la logica di dominio.
* Gestione Centralizzata del Flusso: Il `GameEngine` nel ruolo di Controller permette di agganciare facilmente nuovi listener per intercettare azioni inedite (es. l'introduzione di un sistema di combattimento o minigiochi), instradandole verso il Model.

--------------------------------------------------
Estensione tramite Polimorfismo e OOP
--------------------------------------------------
* Gerarchia delle Risorse: L'organizzazione gerarchica degli oggetti (come `Item` e `Consumable`) sfrutta il polimorfismo. Per introdurre armi, equipaggiamenti speciali o nuovi beni di consumo, è sufficiente creare nuove classi che estendono le entità base, ereditando automaticamente la compatibilità con l'inventario.
* Single Responsibility Principle: L'isolamento delle meccaniche (ad esempio la classe `Dice` per l'RNG) consente di aggiungere nuove formule matematiche o test di abilità istanziando nuovi componenti dedicati, mantenendo il codice pulito.

--------------------------------------------------
Scalabilità dei Contenuti e Struttura Dati
--------------------------------------------------
* Flessibilità del Crafting: L'architettura della classe `Recipe` rende immediata l'integrazione di nuove formule di fabbricazione. È sufficiente istanziare nuove ricette nel Model, e la view dedicata (`RecipeBookDialog`) si aggiornerà di conseguenza in modo dinamico.
* Adattabilità del Salvataggio: L'utilizzo di Gson per la serializzazione JSON permette di aggiungere in futuro nuovi attributi alle classi del Model (es. una nuova statistica vitale per il `Survivor`). Tali attributi verranno serializzati automaticamente nel file di salvataggio senza la necessità di riscrivere complessi parser personalizzati.