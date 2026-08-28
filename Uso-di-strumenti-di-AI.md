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
  contenuto → scene, al posto della catena di `instanceof`;
- **nomi delle cartelle delle risorse in inglese** (`images/profili` →
  `images/profiles`, le cartelle del Piano I divise per contenuto in `tiles`,
  `player` e `rats`), con i percorsi aggiornati nel codice e nei test;
- **rimozione di due costanti mai raggiunte** dall'enum `LevelState`;
- **audio dietro un'interfaccia**: la logica è passata da `Sound` a
  `JavaFxSoundPlayer`, che realizza `SoundPlayer`; `Sound` resta come facciata
  che delega, così le cinquanta chiamate esistenti non sono cambiate e il
  comportamento è rimasto identico. Le prove installano al suo posto un
  `FakeSoundPlayer`;
- **aggancio della tastiera raccolto in `KeyboardBinding`**: era copiato in
  quattro blocchi identici fra `RatMazeScene` e `HeightsScene`.

**Argomenti del corso**

- `equals`, `hashCode` e `toString` su `MindState` e `GameSave`. Il contratto
  descritto a lezione — riflessività, simmetria, transitività, coerenza fra
  `equals` e `hashCode`, confronto con `null` — è verificato da otto test in
  `MindStateTest`; su `GameSave` i due metodi sono esercitati indirettamente
  dai test del salvataggio;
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
- **verifica delle licenze degli asset**: la voce degli sprite dei topi
  riportava nome, autore e URL errati, corretti sulla pagina dell'autore, che
  richiede esplicitamente la citazione;
- **dichiarazione dell'ambito della release** nel README e nella Wiki: la
  documentazione presentava il profilo finale come definitivo, mentre il gioco
  lo mostra come una tendenza;
- prima stesura delle pagine di questa Wiki, a partire dal codice esistente, e
  loro revisione finale contro il codice: numeri, nomi di metodi e affermazioni
  tecniche sono stati verificati uno per uno.

Ogni modifica è stata verificata ricompilando il progetto ed eseguendo la
suite di test, rimasta verde (**302 test**).

## Cosa non è stato delegato

L'ideazione del gioco — i piani, le meccaniche, i dilemmi, i profili e i testi
narrativi — è stata svolta in autonomia. Sulle scelte di progettazione lo
strumento ha proposto alternative e sollevato obiezioni, ma la valutazione, la
scelta fra le alternative, l'integrazione nel codice e la verifica finale sono
state fatte da me: una proposta è entrata nel progetto solo dopo essere stata
compresa e provata. La cronologia dei commit ne documenta i passaggi.

La grafica e l'audio non sono generati da strumenti di AI: provengono da
raccolte di asset di terze parti, elaborate per il gioco. L'unica eccezione è
l'immagine del cancello, rielaborata con ChatGPT a partire da una fotografia di
Pixabay, come indicato nei crediti. Fonti e licenze sono
elencate in [CREDITS.md](https://github.com/Giulieen/mpgc-rpg123465/blob/main/CREDITS.md).
