# 🛠️ Estendibilità

L'architettura del gioco è progettata per essere estesa con nuovi contenuti o modifiche tecnologiche toccando solo i moduli specifici interessati, senza il rischio di compromettere il motore logico centrale.

---

## 1. Nuove Entità (Personaggi e Nemici)
L'introduzione di nuovi tipi di mostri o di eroi giocabili sfrutta l'ereditarietà. Per aggiungerli basta creare la nuova classe estendendo rispettivamente `Enemy` o `GameCharacter` (per definirne i comportamenti specifici) e aggiornare il file di configurazione `enemies.xml` con le nuove statistiche. Il motore di combattimento gestirà le nuove entità in automatico a runtime grazie al polimorfismo.

## 2. Cambio della Sorgente Dati
Il sistema si interfaccia con i dati esterni esclusivamente tramite l'interfaccia `EnemyLoader`. Se in futuro si volesse sostituire il file XML con un database o un'API online, basterà creare una nuova classe che implementi questa interfaccia con la nuova logica di lettura. Il resto dell'applicazione continuerà a funzionare senza alcuna modifica.

## 3. Evoluzione dell'Interfaccia Grafica
Grazie alla netta separazione imposta dal pattern MVC, la logica di business e i dati sono totalmente indipendenti dall'interfaccia grafica Java Swing. Qualsiasi modifica estetica, aggiunta di animazioni o riscrittura completa del front-end avverrà esclusivamente all'interno del package `view`, lasciando il codice di gioco completamente intatto.