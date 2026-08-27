# Uso di strumenti di AI

Durante la realizzazione del progetto è stato utilizzato **ChatGPT** come
strumento di supporto. Questa pagina dichiara in quali fasi e con quale scopo.

## In quali fasi

| Fase | Contributo dello strumento |
| --- | --- |
| Analisi della specifica | Chiarimenti e confronto sui requisiti d'esame |
| Architettura | Proposte di suddivisione in package e di interfacce, valutate e adattate prima dell'adozione |
| Scrittura del codice | Generazione di porzioni su indicazione precisa, sempre lette e verificate prima dell'integrazione |
| Revisione | Segnalazione di duplicazioni e di violazioni dei principi SOLID |
| Test | Proposte di casi di prova, verificate eseguendole |
| Documentazione | Supporto alla stesura del README e delle pagine di questa Wiki |

## Interventi della revisione finale

A ridosso della consegna il progetto è stato confrontato con la specifica
d'esame e con gli argomenti del corso. Le correzioni concordate:

**Coerenza e convenzioni**

- allineamento della toolchain a **Java 25 (LTS)**, con aggiornamento del
  README e del commento in `settings.gradle`, che erano rimasti incoerenti;
- correzione di un nome di file sbagliato in `CREDITS.md`
  (`poliedrico.png` → `imprevedibile.png`) e completamento dei crediti audio;
- **uniformazione degli identificatori in inglese**: `Direction`,
  `SceneOutcome`, `MazeSprites.Facing` e gli accessori di `PlayerProfile`, con
  la convenzione annotata in `ProfileTrait`;
- correzione di un commento errato in `RatMaze`, che descriveva le distanze
  fra tane e uscite in modo non corrispondente alla pianta.

**Struttura**

- **riorganizzazione dei package** secondo i livelli `model`, `controller`,
  `view`, `persistence`, `audio`: prima le classi JavaFX e le classi di
  dominio convivevano nello stesso package di ciascun piano;
- allineamento delle dichiarazioni `package` alle cartelle dei piani, rimaste
  indietro rispetto allo spostamento dei file;
- **traduzione in inglese dei nomi dei package e delle classi dei piani**
  (`topi` → `rats`, `buio` → `darkness`, `altezze` → `heights`, e le classi
  `Altezze*` e `BuioFloor` di conseguenza), per chiudere l'ultima eccezione
  alla convenzione sui nomi. I testi mostrati al giocatore, le chiavi dei
  record e le categorie del catalogo restano invariati: sono stringhe, non
  identificatori;
- **traduzione degli ultimi identificatori rimasti**: i metodi factory
  `topi()`, `buio()` e `altezze()` sono diventati `fearEncounter()`,
  `darkRoom()` e `altitudeCrossing()`, e le variabili locali che ne
  raccoglievano il risultato sono passate all'inglese. I campi di `MindState`
  sono stati lasciati in italiano di proposito: la classe è `Serializable` e
  il nome dei campi fa parte del formato dei salvataggi;
- **rimozione dei percorsi delle immagini dal dominio**: `ProfilePortraits`
  nel package `view`, così `PlayerProfile` non conosce più le risorse grafiche;
- **riscrittura di `FloorSceneFactory`** come elenco di abbinamenti
  contenuto → scene, al posto della catena di `instanceof`.

**Argomenti del corso**

- `equals`, `hashCode` e `toString` su `MindState` e `GameSave`, con otto test
  che verificano il contratto descritto a lezione — riflessività, simmetria,
  transitività, coerenza fra i due metodi, confronto con `null`;
- **Stream** al posto dei cicli di accumulo in `FilePlayerRegistry.load()` e
  nel controllo dei null di `DilemmaSequence`;
- **`BackgroundQuestionCatalog`**: lettura del catalogo delle domande su un
  thread separato con `ExecutorService`, `Callable` e `Future`, così
  l'interfaccia non si ferma durante il parsing del JSON.

**Pulizia**

- rimozione di venticinque `import` ridondanti o inutilizzati e di quattro
  regole CSS non più applicate ad alcun elemento;
- **riallineamento alla convenzione sui nomi**: gli identificatori rimasti in
  italiano — nella classe di caricamento del catalogo, in `MindState`, in
  `GameSave` e nelle variabili locali di alcuni test — sono stati riportati in
  inglese, come impone la convenzione annotata in `ProfileTrait`;
- **completamento dei Javadoc incompleti**: i metodi che avevano un commento
  ma non i tag `@param` o `@return` sono stati completati, e la regola è ora
  applicata dal build;
- prima stesura delle pagine di questa Wiki, a partire dal codice esistente.

Ogni modifica è stata verificata ricompilando il progetto ed eseguendo la
suite di test, rimasta verde (**291 test**).

## Cosa non è stato delegato

L'ideazione del gioco — i piani, le meccaniche, i dilemmi, i profili e i testi
narrativi — e le scelte di progettazione sono state svolte in autonomia; gli
strumenti di AI hanno avuto un ruolo di supporto alla realizzazione e di
revisione. La cronologia dei commit ne documenta i passaggi.

La grafica e l'audio non sono generati da strumenti di AI: provengono da
raccolte di asset di terze parti, elaborate per il gioco. Fonti e licenze sono
elencate in [CREDITS.md](https://github.com/Giulieen/mpgc-rpg123465/blob/main/CREDITS.md).
