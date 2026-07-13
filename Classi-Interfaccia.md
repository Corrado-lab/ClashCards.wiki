# 🗂️ Classi ed Interfacce Sviluppate

Di seguito viene mappata la struttura interna del codice di *ClashCards*, organizzata per package logici, con le relative responsabilità specifiche di ogni componente.

---

## Package: `model` (Logica di Gioco e Dominio)

Questo package custodisce lo stato dei personaggi e le regole matematiche dei combattimenti.

### `GameCharacter` *(Classe Astratta)*
* **Responsabilità:** Entità base del gioco. Centralizza lo stato condiviso (nome, HP correnti/massimi, danno base) e i metodi core di combattimento (`attack`, `takeDamage`, `heal`), integrando controlli di sicurezza per impedire valori negativi o azioni da defunti. Impone il metodo astratto `useAbility`.

### `Player` *(Classe Concreta)*
* **Responsabilità:** Modella il protagonista (*Warden*). Gestisce la progressione (livelli ed esperienza) e implementa un'abilità di tipo "buff" che prepara il personaggio a raddoppiare il danno del proprio attacco.

### `Enemy` *(Classe Astratta)*
* **Responsabilità:** Base per tutti i mostri del gioco. Introduce la ricompensa in esperienza (XP) rilasciata alla morte e definisce il metodo astratto `takeTurn`, obbligando i nemici concreti a implementare la propria IA.

### `Golem` *(Classe Concreta)*
* **Responsabilità:** Nemico di tipo "Tank" (alti HP, basso danno). Implementa un'**Intelligenza Artificiale ciclica (Cooldown)**: alterna attacchi normali a un colpo speciale con danno triplicato seguendo una cadenza di turni prevedibile.

### `Witch` *(Classe Concreta)*
* **Responsabilità:** Nemico di tipo strategico. Implementa un'**Intelligenza Artificiale reattiva**: monitora la propria salute e, in fin di vita, attiva un evento unico in cui si cura sacrificando permanentemente una parte del proprio danno base.

### `Yeti` *(Classe Concreta)*
* **Responsabilità:** Implementa un'**Intelligenza Artificiale probabilistica**: ad ogni turno calcola tramite `Math.random` la probabilità di entrare in uno stato di "furia" e sferrare un doppio colpo critico casuale.

---

## Package: `controller` (Motore e Flusso di Gioco)

Questo package orchestra gli eventi e fa da ponte tra i dati e l'interfaccia.

### `BattleController` *(Classe Concreta)*
* **Responsabilità:** Arbitro del singolo scontro. Gestisce l'alternanza dei turni tra `Player` ed `Enemy`, esegue i comandi di attacco/abilità inviati dall'utente, innesca l'azione automatica del mostro e decreta la vittoria o la sconfitta.

### `GameController` *(Classe Concreta)*
* **Responsabilità:** Gestisce il ciclo globale della partita. Inizializza l'eroe, tiene traccia dello stage attuale, richiede la generazione del nemico corretto in base a questo e rileva la vittoria finale del gioco.

---

## Package: `persistence` (Caricamento Dati)

Isola il motore di gioco dalle logiche di lettura e scrittura su file esterni.

### `EnemyLoader` *(Interfaccia)*
* **Responsabilità:** Definisce il contratto astratto tramite il metodo `loadEnemies()`, permettendo al sistema di dipendere da un'astrazione per il reperimento dei dati dei mostri.

### `EnemyRepository` *(Classe Concreta)*
* **Responsabilità:** Implementazione XML di `EnemyLoader`. Apre il file di configurazione `enemies.xml`, ne esegue il parsing tramite tecnologie `XPath` e mappa le stringhe di testo nelle istanze reali delle classi Java (`Golem`, `Witch`, `Yeti`) pronte per i Controller.

### `GameRepository` *(Classe Concreta)*
* **Responsabilità:** Gestore della persistenza dello stato della partita. Si occupa di salvare e caricare l'oggetto globale dello stato del gioco su un file locale, orchestrando la libreria Google Gson per la conversione in formato JSON.

### `EnemyTypeAdapter` *(Classe Concreta)*
* **Responsabilità:** Componente di estensione personalizzato per Gson. Risolve il problema del **polimorfismo durante la serializzazione JSON**: assicura che quando il gioco viene salvato, il tipo specifico di nemico (`Golem`, `Witch` o `Yeti`) venga annotato nel file e, in fase di caricamento, venga ricostruito con la sua esatta sottoclasse e la rispettiva Intelligenza Artificiale, evitando la perdita di informazioni dovuta all'astrazione della classe base `Enemy`.

## Package: `view.window` (Finestre Principali)

### `StartWindow` *(Classe Concreta)*
* **Responsabilità:** Finestra di ingresso al gioco. Gestisce l'acquisizione del nome utente per le nuove partite e comunica con la persistenza per verificare l'esistenza di salvataggi precedenti, permettendo il ripristino della sessione.

### `MainWindow` *(Classe Concreta)*
* **Responsabilità:** Schermata principale dell'arena di combattimento. Gestisce il layout complessivo della UI.

---

## Package: `view.panels` (Componenti Grafici Modulari)

### `PlayerPanel` *(Classe Concreta)*
* **Responsabilità:** Pannello grafico (card) interamente dedicato alla rappresentazione visiva dell'eroe.

### `EnemyPanel` *(Classe Concreta)*
* **Responsabilità:** Pannello grafico (card) simmetrico dedicato alla rappresentazione visiva dei mostri.