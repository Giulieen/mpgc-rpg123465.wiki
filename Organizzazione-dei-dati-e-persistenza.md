# Organizzazione dei dati e persistenza

Il gioco tratta quattro insiemi di dati, con tempi di vita diversi, e per
ciascuno usa il formato adatto alla sua natura. Uno solo è di sola lettura — il
catalogo dei dilemmi, che fa parte del gioco — mentre gli altri tre sono
archivi scritti durante la partita.

| Dato | Dove | Formato | Vive quanto |
| --- | --- | --- | --- |
| Il catalogo dei dilemmi | `src/main/resources/data/questions.json` | JSON (Gson) | Sola lettura: fa parte del gioco |
| La partita in corso | `saves/save.dat` | Serializzazione Java | Fino alla partita successiva |
| I record delle prove | `saves/records.properties` | Properties | Oltre le singole partite, finché il file resta |
| I nomi già usati | `saves/players.txt` | Testo, un nome per riga | Oltre le singole partite, finché il file resta |

La cartella `saves/` è esclusa dal repository: contiene dati di esecuzione, non
codice.

## Perché tre archivi e non uno

È la conseguenza diretta della responsabilità singola. Un salvataggio è *una
partita* e viene sostituito iniziandone un'altra; un record è il *miglior
risultato mai ottenuto* e deve sopravvivere a "Nuova partita"; un nome usato
resta usato anche quando la partita che lo portava non c'è più. Tre domande
diverse, tre archivi, tre interfacce:

- **`SaveManager`** — `save`, `load`, `exists`
- **`RecordStore`** — `best(key)`, `save(key, value)`
- **`PlayerRegistry`** — `isTaken(name)`, `register(name)`

## Il catalogo delle domande

`questions.json` raccoglie i dilemmi divisi per categoria — `topi`, `buio`,
`altezze` — e ogni risposta porta con sé il tratto che le è associato:

```json
{
  "topi": [
    {
      "id": 26,
      "question": "Preferiresti vivere in una casa infestata da topi o vivere per strada?",
      "first":  { "text": "Vivere in una casa infestata da topi", "trait": "CORAGGIO" },
      "second": { "text": "Vivere per strada", "trait": "AVVENTURA" }
    }
  ]
}
```

`JsonQuestionRepository` legge il file una sola volta, alla costruzione, e ne
tiene in memoria le categorie; poi estrae domande a caso, senza ripetizioni, nella quantità che il piano chiede. Un catalogo
mancante, illeggibile o troppo povero non fa cadere l'applicazione: solleva una
`QuestionCatalogException`, che il `Navigator` trasforma in un messaggio a
schermo e in un nuovo tentativo alla partita seguente.

Le scene dipendono dall'interfaccia `QuestionRepository`, non dal JSON: passare
a un database vorrebbe dire scrivere una seconda implementazione e cambiare la
riga che la costruisce.

## Il salvataggio della partita

`GameSave` è l'oggetto serializzato e contiene il nome del giocatore, il piano
raggiunto, se la partita è conclusa e il `MindState` con le risposte date fino
a lì. Non contiene i tentativi: all'ingresso di un piano sono per definizione
al massimo, e ricalcolarli è più sicuro che conservarli.

Due decisioni meritano di essere spiegate.

**Si salva un checkpoint, non un istante qualsiasi.** Il `GameController`
conserva lo stato d'ingresso del piano corrente e salva quello: chi salva
durante un minigioco, ricaricando, riparte dall'inizio dello stesso piano.
Altrimenti le risposte già date su quel piano verrebbero contate due volte.

**Un file corrotto è un messaggio, non un crash.** In `FileSaveManager` lo
stream del file è dichiarato come risorsa a sé, così un `ObjectInputStream` che
fallisce non lascia il file bloccato; e un contenuto che si deserializza ma non
è un `GameSave` diventa una `IOException` con un messaggio comprensibile,
invece di una `ClassCastException` che risalirebbe fino al gestore d'evento
JavaFX senza che nessuno la traduca.

Il `serialVersionUID` è a `3L`: il formato è cambiato due volte durante lo
sviluppo, e i salvataggi precedenti sono dichiarati incompatibili invece di
essere caricati a metà.

## I record

`FileRecordStore` conserva coppie chiave/valore in un file di properties:
`topi.tempo`, `buio.tempo`, `altezze.punteggio`.

L'archivio **non sa cosa renda un risultato migliore di un altro**: per un
tempo vince il valore più basso, per un punteggio il più alto. Il confronto
appartiene a `TrialRecord`, costruito dal piano con `lowerIsBetter` o
`higherIsBetter` — l'unico che conosce il significato del numero. L'archivio si
limita a conservare.
