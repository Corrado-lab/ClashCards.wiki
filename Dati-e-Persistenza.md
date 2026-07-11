# 💾 Organizzazione Dati e Persistenza

Il sistema di gestione dati di *ClashCards* è suddiviso in due canali distinti: il caricamento della configurazione iniziale dei mostri (**XML**) e il sistema di salvataggio/ripristino della partita (**JSON**).

---

## 1. Configurazione dei Nemici (XML)

Per evitare l'*hardcoding* e facilitare il bilanciamento del gioco, le statistiche dei nemici sono esternalizzate in un file di configurazione statico.

* **File di riferimento:** `src/main/resources/enemies.xml`
* **Dati memorizzati:** Per ogni tipologia di mostro vengono definiti Nome (`name`), Salute massima (`maxHealth`), Danno base (`attack`) ed Esperienza rilasciata (`rewardExperience`).

### Meccanismo di Acquisizione (DOM & XPath)
Il caricamento è gestito in modo disaccoppiato attraverso l'interfaccia `EnemyLoader` e la sua implementazione concreta `EnemyRepository`:
1. **Lettura Robusta:** Il file viene letto come stream tramite il `ClassLoader` (`getResourceAsStream`). Questo garantisce che la risorsa venga rintracciata correttamente sia nell'IDE, sia all'interno del file eseguibile `.jar`.
2. **Parsing & Interrogazione:** Vengono utilizzate le librerie standard Java per il parsing DOM unite alle espressioni **XPath**. Questo permette di navigare agilmente l'albero XML ed estrarre i nodi in modo mirato.
3. **Object Mapping:** Una volta estratti i dati, la repository mappa i nodi istanziando dinamicamente la classe Java specifica (`Golem`, `Witch`, `Yeti`) in base al nome letto dal file (tramite uno switch case).

---

## 2. Salvataggio e Persistenza della Partita (JSON)

Mentre il file XML gestisce dati statici in sola lettura, il salvataggio dello stato corrente della partita necessita di una persistenza dinamica.

* **Tecnologia Utilizzata:** **Google Gson** (Serializzazione/Deserializzazione JSON).
* **Oggetto persistito:** Il salvataggio viene gestito tramite una classe interna privata chiamata `GameSave` (all'interno di `GameRepository`). Questa struttura dati racchiude l'istanza del `Player`, il livello corrente (`currentStage`), lo stato della battaglia e il nemico attuale.

### Soluzione al Polimorfismo: `EnemyTypeAdapter`
Il problema principale della persistenza di dati polimorfi in JSON è la perdita dell'identità della sottoclasse.

Per risolvere questo problema, il sistema implementa un **`EnemyTypeAdapter`** personalizzato, registrato nel `GsonBuilder`:
* **In scrittura (Serializzazione):** Analizza l'istanza e inietta nel JSON una proprietà aggiuntiva `"type"` (es. `"GOLEM"`, `"WITCH"`).
* **In lettura (Deserializzazione):** Legge la stringa `"type"` e delega a Gson l'istanziazione della classe concreta corrispondente.

Questo accorgimento garantisce che, al caricamento della partita, il nemico mantenga intatta la propria sottoclasse e il proprio comportamento specifico in combattimento.