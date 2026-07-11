# 🖥️ Responsabilità del Sistema

Per garantire un'applicazione robusta, manutenibile e scalabile, lo sviluppo di *ClashCards* è stato basato su una netta **separazione delle responsabilità**. A livello macro-architetturale, il sistema adotta il pattern **MVC (Model-View-Controller)**.

---

## 1. Il Pattern Architetturale MVC

L'architettura del software è divisa in tre macro-componenti indipendenti:

### Il Modello (Model)
* **Responsabilità:** Contiene lo stato del gioco, i dati strutturali e le regole di business della partita. È completamente isolato dalla grafica.
* **Componenti principali:** Le entità che rappresentano i personaggi (`Player`, `Enemy`), e i nemici concreti (`Golem`, `Witch`, `Yeti`) , e la gestione dei parametri (HP, Livelli, EXP, modificatori di danno).

### Il Controllore (Controller)
* **Responsabilità:** Rappresenta il "cervello" del gioco. Riceve gli input dell'utente dalla View, applica la logica di business modificando il Model, e dice alla View di aggiornarsi di conseguenza. Coordina inoltre l'attivazione automatica delle abilità dei nemici.
* **Componenti principali:** Il gestore della battaglia e quello della partita con il ciclo dei turni  (`BattleController`, `GameController` ).

### La Vista (View)
* **Responsabilità:** Gestisce esclusivamente l'Interfaccia Grafica (GUI) e l'interazione visiva con l'utente. Non prende decisioni logiche; si limita a mostrare a schermo i dati che riceve dal Model e a notificare il Controller quando l'utente clicca su un pulsante.
* **Componenti principali:** Le finestre Swing (`MainWindow`, `StartWindow`) e i pannelli di combattimento (`PlayerPanel`, `EnemyPanel`).

---

## 2. Applicazione dei Principi SOLID

Il design delle classi rispetta i criteri di buona progettazione software attraverso i seguenti principi:

### Single Responsibility Principle

Ogni classe del sistema ha una e una sola responsabilità ben definita.
* La logica di **combattimento** è isolata dai flussi di **salvataggio dati**.
* Il caricamento dei mostri da configurazioni esterne (XML) è delegato interamente a un modulo di parsing dedicato, evitando che i dati dei nemici siano inseriti direttamente all'interno della logica dei personaggi. 
* Questa divisione assicura anche che una modifica ai componenti grafici (es. cambiare un colore o un layout in Swing) non rischi in alcun modo di rompere la logica dei turni o del software.

### Open/Closed Principle 

* Grazie all'astrazione di alcune classi, è possibile introdurre nel gioco nuovi character con relative caratteristiche, semplicemente estendendo le classi o i file di configurazione, senza dover modificare o rischiare di compromettere il motore di gioco esistente.

### Liskov Substitution Principle
Le sottoclassi o le implementazioni specifiche possono essere sostituite alle loro astrazioni senza alterare la correttezza del programma.
* Il motore di gioco tratta i nemici in modo polimorfico attraverso le classi `Player` ed `Enemy`. Che il controller si trovi di fronte a un nemico base o ad uno con abilità avanzate, l'interazione avviene tramite gli stessi metodi ereditati, garantendo un comportamento coerente.

### Dependency Inversion Principle

* Nel caricamento dei dati: Il sistema non dipende dall'implementazione specifica del parser XML (EnemyRepository), ma comunica esclusivamente attraverso l'interfaccia astratta EnemyLoader.
* Nel motore di gioco: Il BattleController (modulo di alto livello) non dipende dalle classi concrete dei singoli avversari (es. Golem o Witch), ma interagisce con loro unicamente tramite la classe astratta Enemy. Questo disaccoppia il motore dei turni dai dettagli specifici di ogni creatura.