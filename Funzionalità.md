# 🚀 Funzionalità Implementate

La pagina offre una panoramica dettagliata delle funzionalità core di *ClashCards*, descrivendo le meccaniche di gioco e i flussi logici che guidano l'applicazione.

---

## 1. Flusso di Gioco e Progressione (Stage)
Il gioco si articola in una struttura a **livelli sequenziali (stage)** a difficoltà variabile.
* All'avvio, il giocatore (Warden) inizia dal primo stage(stage 0).
* Ogni stage presenta un nemico unico estratto dinamicamente dal file di configurazione del gioco.
* **Condizione di Vittoria:** Sconfiggendo il nemico, il giocatore guadagna esperienza potendo così aumentare di livello e avanza allo stage successivo. Il gioco termina con la vittoria totale una volta superati tutti gli stage previsti.
* **Condizione di Sconfitta:** Se i punti vita (HP) del Warden scendono a zero, la partita termina immediatamente (Game Over).

---

## 2. Sistema di Combattimento a Turni
Il cuore del gameplay è un sistema di combattimento basato su turni alternati:

### Fase del Giocatore (Player Turn)
* Il giocatore visualizza lo stato corrente (HP propri e del nemico) e può selezionare un bottone per sferrare l'attacco o precedentemente attivare la propria abilità.

### Fase del Nemico (Enemy Turn)
* Una volta conclusa l'azione del giocatore, il controllo passa automaticamente all'Intelligenza Artificiale del nemico.
* Il nemico esegue la propria mossa in base a un pattern logico integrato e predefinito (gestito dal motore di gioco).

---

## 3. Gestione delle Carte e delle Abilità
Le carte rappresentano l'unico strumento di interazione nel mondo di gioco e sono caratterizzate da **Abilità specifiche**:

* **Scelta Attiva del Giocatore:** Durante il proprio turno, il giocatore valuta lo stato della battaglia e sceglie attivamente se attivare la propria abilità, modificando i propri parametri di gioco.
* **Attivazione Automatica dei Mostri:** I nemici non scelgono manualmente come il giocatore; le loro abilità speciali sono **integrate e automatizzate** nel loro ciclo di intelligenza. Il motore di gioco calcola l'azione del mostro in base alla sua specifica abilità (es. attacchi critici, rigenerazione, attacchi doppi) per personalizzare ogni sfida.

---

## 4. Persistenza dello Stato (Salvataggio/Caricamento)
In qualunque momento della partita, l'utente può interagire con il sistema di salvataggio:
* **Salvataggio dello Stato:** Viene istantaneamente congelato lo stato del Warden, l'identità del nemico corrente, i rispettivi HP attuali e lo stage corrente.
* **Ripresa della Partita:** All'avvio del software, il giocatore può scegliere di riprendere la battaglia esattamente dall'ultimo turno salvato, ricostruendo fedelmente l'interfaccia grafica e i dati logici.