# Responsabilità e architettura

## Le responsabilità individuate

Progettando il gioco sono emerse cinque responsabilità distinte, e i package di
primo livello le rispecchiano una a una.

| Responsabilità | Package | Domanda a cui risponde |
| --- | --- | --- |
| Rappresentare il mondo e le sue regole | `model` | Che cos'è una Torre, un piano, un profilo? Quali sono le regole di una prova? |
| Mediare fra interfaccia e modello | `controller` | Cosa può chiedere una schermata al gioco? |
| Mostrare e far interagire | `view` | Come appare tutto questo e come si naviga? |
| Conservare i dati | `persistence` | Cosa sopravvive alla chiusura, e dove? |
| Dare voce agli ambienti | `audio` | Che cosa si sente? |

Dentro `model` e `view` la suddivisione prosegue per argomento — `model.floors`
e `view.floors` hanno un sottopackage per ciascun piano — così ogni prova resta
raccolta in un punto solo, ma senza mai mescolare le regole con la grafica.
L'albero completo è nella pagina [Classi e interfacce](Classi-e-interfacce).

## La divisione fondamentale: regole e rappresentazione

La scelta architetturale principale è che **le regole non sanno di essere
disegnate**.

> **55 delle 84 classi di `src/main` non contengono una sola `import javafx`,**
> **e JavaFX compare soltanto dentro `view`, `audio` e `MainApp`.**

Sono senza JavaFX il modello, i controller, la persistenza e — soprattutto — la
logica delle tre prove: `RatMazeController` e `RatMaze` conoscono il labirinto e
i topi senza sapere come si disegnano, `CombinationLockState` conosce la
serratura senza sapere come appare, `BridgeRoute` e `ArrowChallenge` conoscono
la traversata senza sapere che esiste uno schermo.

Questo è il motivo per cui le regole della prova dei Topi sono verificate da
34 test (`RatMazeControllerTest` e `RatMazeTest`) che girano senza far partire
alcuna interfaccia, ed è anche ciò che rende realistica un'estensione ad altri
dispositivi: una versione web o mobile riscriverebbe i 31 file di `view` e
riuserebbe gli altri 53.

I due conteggi non coincidono perché contano insiemi diversi: 53 sono le classi
fuori da `view`, 55 quelle che non importano JavaFX. La differenza sta ai due
estremi — `MainApp` e `Sound` stanno fuori da `view` ma usano JavaFX, mentre
`Navigator`, `FloorSceneFactory`, `ProfilePortraits` e `SceneOutcome` stanno in
`view` senza importarlo.

## Il pattern Model-View-Controller

- **Model** — `model`: la Torre, i piani, il giocatore, i profili, il motore
  della partita e le regole delle prove. Non dipende da nient'altro che dalla
  libreria standard di Java.
- **View** — `view`: le schermate, le scene dei piani e i componenti
  riutilizzabili. Costruiscono ciò che si vede e dichiarano, con un
  `SceneOutcome`, come si prosegue.
- **Controller** — `controller`: `GameController` per la partita, più un
  controller per piano (`RatMazeController`, `DarkRoomController`,
  `HeightsController`). Traducono i gesti del giocatore in cambiamenti del
  modello.

Le dipendenze puntano tutte nella stessa direzione, e si possono verificare
guardando gli `import`:

```text
  view          ──►  controller, persistence, model, audio     usa JavaFX
  controller    ──►  persistence, model                        niente JavaFX
  persistence   ──►  model                                     niente JavaFX
  model         ──►  (nulla del progetto)                      niente JavaFX
  audio         ──►  (nulla del progetto)                      usa JavaFX
```

Si legge dal basso: `model` non importa nessun altro package del progetto,
`persistence` conosce solo il modello, `controller` non contiene una sola riga
di JavaFX, e la grafica sta tutta sopra. Nessuna freccia punta all'indietro:
non ci sono dipendenze circolari.

La navigazione fra schermate è isolata in `Navigator`: è l'unico punto che
conosce l'ordine delle schermate e che costruisce le implementazioni concrete
della persistenza.

## I principi SOLID nel progetto

Di seguito, per ciascun principio, un punto del progetto in cui è stato
applicato. Non sono una verifica formale: sono le scelte che quel principio
ha guidato, con il codice a cui si riferiscono.

**S — Responsabilità singola.** Un'applicazione del principio è la scomposizione della
persistenza in tre archivi invece di uno: `SaveManager` (la partita in corso),
`RecordStore` (i migliori risultati) e `PlayerRegistry` (i nomi usati) hanno
tempi di vita diversi — il primo viene sostituito da "Nuova partita", gli altri
due devono sopravvivergli — e tenerli separati impedisce che una regola
contamini l'altra. Sullo stesso principio, ogni piano separa il contenuto (i
dati e i testi), il controller (le regole) e la scena (la rappresentazione).

**O — Aperto/chiuso.** Il principio ha guidato la costruzione delle scene:
aggiungere un piano non richiede di modificare la logica che le sceglie, ma solo
di registrare il nuovo abbinamento. `FloorSceneFactory` tiene un elenco di
abbinamenti contenuto → scene, popolato in `registerFloors()`, e il metodo che
lo consulta, `scenesFor`, resta invariato. Allo stesso modo `SceneFlow`
incatena un numero qualsiasi di scene senza sapere quali siano.

**L — Sostituzione di Liskov.** La scelta segue il principio là dove i test
sostituiscono le implementazioni reali: `FakeSaveManager`, `FakeRecordStore` e
`FakeQuestionRepository` prendono il posto delle versioni su file senza che il
codice che le usa se ne accorga. Nelle implementazioni presenti nessun metodo
dell'interfaccia è lasciato inattivo o solleva
`UnsupportedOperationException`.

**I — Segregazione delle interfacce.** Le interfacce sono piccole e mirate:
`RecordStore` ha due metodi, `PlayerRegistry` due, `FloorContent` uno,
`FloorScene` uno. Nessuna classe è costretta a implementare metodi che non le
servono. In particolare `RecordStore` non sa cosa renda un risultato migliore
di un altro — per un tempo vince il più basso, per un punteggio il più alto:
il confronto vive in `TrialRecord`, l'unico che conosce il significato del
numero.

**D — Inversione delle dipendenze.** Il progetto applica il principio
attraverso l'iniezione da costruttore: il `GameController` riceve
`GameEngine`, `SaveManager` e `QuestionRepository`, cioè le astrazioni, non
`FileSaveManager` e `JsonQuestionRepository`; le implementazioni concrete vengono scelte in un
unico punto, `Navigator`, e iniettate dal costruttore. Le scene dipendono
dall'astrazione del catalogo e non dal fatto che le domande stiano in un JSON.

## Design pattern

Sono elencati solo i pattern effettivamente applicati, con la classe che li
realizza. Dove la struttura somiglia a un pattern senza esserlo, è detto.

| Pattern | Dove | Cosa risolve |
| --- | --- | --- |
| **MVC** | i package `model`, `view`, `controller` | Separa le regole dalla rappresentazione; è il pattern portante, descritto nella sezione dedicata più sopra |
| **Repository** | `QuestionRepository`, `SaveManager`, `RecordStore`, `PlayerRegistry` | L'interfaccia sta nel livello che ne ha bisogno, l'implementazione in `persistence`: il modello non sa che esistono i file |
| **Factory / Simple Factory** | `GameFactory` | Centralizza la costruzione di una nuova partita e della Torre |
| **Registro di costruttori** | `FloorSceneFactory` | Una `Map<Class<? extends FloorContent>, Function<…>>` al posto di una catena di `instanceof`: aggiungere un piano è aggiungere una riga, non modificare un `if` |
| **Decorator** | `BackgroundQuestionCatalog` | Implementa `QuestionRepository` e ne incapsula un altro, spostando la lettura su un thread separato senza che nessuno dei chiamanti cambi una riga |
| **Dependency Injection** | tutti i costruttori | Le dipendenze si passano da fuori, non si cercano da dentro. Nessun singleton: per questo i test possono sostituirle con i fake di `testing` |

Tre strutture che *sembrano* pattern e non lo sono, per evitare equivoci:

- `LevelState` è una macchina a stati, non il pattern **State**: è una `enum`
  senza comportamento, gli stati non sono oggetti polimorfi.
- `SceneFlow` mostra le scene di un piano una dopo l'altra: è un sequenziatore,
  non una **Chain of Responsibility** — nessuno passa una richiesta al
  successivo finché qualcuno la gestisce.
- I `Consumer` e i `Runnable` passati alle scene sono callback. L'unico
  **Observer** del progetto è quello di JavaFX (`sceneProperty().addListener`),
  che il gioco usa senza implementarlo.

## Convenzioni di codice

- **Identificatori in inglese, commenti e testi in italiano.** L'unica
  eccezione è il vocabolario del gioco: i tratti `CORAGGIO`, `CURIOSITA` e
  `AVVENTURA` restano in italiano perché con quel nome compaiono nei profili
  che ne derivano e nel catalogo `questions.json`, che associa ogni risposta al
  proprio tratto. La convenzione è annotata in `ProfileTrait`.
- **Nomi dei test in italiano.** È l'unica altra eccezione, ed è voluta: un
  test si chiama `salvareDopoUnCheckpointScriveLoStatoDIngresso` perché il suo
  nome *è* la specifica che verifica, e va letto come una frase. Le variabili
  al loro interno restano in inglese come ovunque.
- **Javadoc che spiega il perché.** I commenti non ripetono la firma del
  metodo: motivano la scelta, così una modifica futura sa cosa non deve
  rompere.
- **Documentazione controllata dal build.** Il task `javadoc` gira con
  `-Xdoclint:all,-missing`: i tag presenti devono essere corretti e completi,
  e un `@param` che non corrisponde al parametro fa rumore. Non viene invece
  preteso un commento su ogni membro pubblico, perché documentare costanti
  come `UP` e `DOWN` aggiungerebbe righe che ripetono il nome senza spiegare
  nulla — il commento inutile che il Clean Code invita a evitare.
- **Validazione nei costruttori.** Gli oggetti non esistono in uno stato non
  valido: parametri nulli o fuori intervallo sollevano
  `IllegalArgumentException` alla costruzione.
- **Metodi corti, che fanno una cosa sola.** Sui 463 metodi del progetto la
  lunghezza mediana è di 6 righe: l'86% sta entro le venti, uno solo supera le
  sessanta. Le classi della vista sono lunghe, ma perché contengono molti
  metodi brevi, non metodi lunghi.
- **Pochi argomenti, con una deroga dichiarata.** Nessun costruttore supera i
  tre parametri e nessun metodo di `model`, `controller` o `persistence` ne ha
  più di due. Quindici metodi della sola vista li superano, e sono tutti
  posizionamenti grafici: là i quattro numeri di una dimensione e di un punto
  restano sciolti, come JavaFX stessa li tratta in `setPrefSize` e nei
  costruttori delle forme. Il raggruppamento dei dati correlati — il *data
  clumping* del Clean Code — è stato applicato dove i valori sono un'entità del
  dominio: `GridPosition` sostituisce riga e colonna nel labirinto, `BridgeSpec`
  raccoglie i parametri di un ponte.

## Il caricamento del catalogo non blocca lo schermo

Il file `questions.json` va aperto e analizzato prima che la prima partita
possa cominciare. Farlo nel momento del bisogno significava fermare
l'interfaccia proprio mentre il giocatore aveva appena cliccato: il thread
grafico di JavaFX è uno solo, e finché legge non ridisegna nulla.

`BackgroundQuestionCatalog` implementa `QuestionRepository` e avvolge la
lettura vera. Manda il lavoro a un `ExecutorService` a thread singolo appena
il navigatore viene costruito — mentre il menu si sta ancora disegnando — e
conserva il `Future` che ne rappresenta il risultato. Quando qualcuno chiede
le domande, il lavoro è quasi sempre già finito e la richiesta non attende;
se non lo fosse, attende, e il comportamento torna identico a una lettura
immediata.

Due dettagli servono a non peggiorare nulla:

- il thread è **daemon**, così chiudere la finestra non aspetta la fine della
  lettura;
- un **fallimento non viene memorizzato**. Se il file è rotto l'errore
  riemerge dove veniva già intercettato e diventa un messaggio a schermo, e la
  richiesta successiva rilegge il file: chi corregge il catalogo può riprovare
  senza riavviare il gioco.

Il vantaggio architetturale è che nessun altro se ne accorge. `Navigator`,
`GameController` e i piani continuano a vedere un `QuestionRepository`, e non
sanno se dietro ci sia una lettura immediata o differita. È la condizione
che il principio di sostituzione di Liskov richiede: il decoratore si comporta
come l'oggetto che avvolge, salvo il momento in cui il lavoro viene svolto.
