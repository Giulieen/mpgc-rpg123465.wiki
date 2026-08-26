# Classi e interfacce

Tutte le classi appartengono al package `it.unicam.cs.mpgc.rpg123465` e ai suoi
sottopackage. Le **interfacce** sono segnate in grassetto.

Gli identificatori sono in inglese, i commenti e i testi mostrati al giocatore
in italiano. Le uniche eccezioni sono i tre tratti `CORAGGIO`, `CURIOSITA` e
`AVVENTURA`, che con quel nome compaiono nel catalogo delle domande, e i nomi
dei metodi di test, scritti come frasi.

## L'albero dei package

```text
it.unicam.cs.mpgc.rpg123465
│
├── MainApp                         avvio: finestra, icona, suoni, navigatore
│
├── model/                          il mondo di gioco e le sue regole
│   ├── Tower, Floor, FloorContent, FloorAttempts
│   ├── GameCharacter, Player
│   ├── MindState, ProfileTrait, PlayerProfile
│   ├── GameEngine, GameFactory
│   │
│   ├── dilemma/                    i dilemmi "Preferiresti"
│   │   └── Dilemma, DilemmaOption, DilemmaSequence,
│   │       QuestionRepository, QuestionCatalogException
│   │
│   └── floors/                     le regole delle prove, un package per piano
│       ├── rats/                   Piano I — I Topi
│       │   └── RatFloors, FearEncounter, FearChoice,
│       │       RatMaze, Rat, GridPosition, Direction
│       ├── darkness/               Piano II — Il Buio
│       │   └── DarknessFloors, DarkRoom, CombinationLockState
│       └── heights/                Piano III — Le Altezze
│           └── HeightsFloors, HeightsConfig, AltitudeCrossing,
│               BridgeRoute, BridgeType, BridgeSpec,
│               ArrowChallenge, ArrowDirection, LevelState
│
├── controller/                     il tramite fra vista e modello
│   └── GameController, OperationResult, RatMazeController,
│       DarkRoomController, HeightsController
│
├── view/                           tutto ciò che si vede (JavaFX)
│   ├── Navigator, FloorScene, FloorSceneFactory, SceneFlow,
│   │   SceneOutcome, WindowFrame, HeaderBar, ProfilePortraits
│   │
│   ├── screens/                    le schermate fuori dai piani
│   │   └── StartMenu, IntroScreen, ProfileGalleryScreen,
│   │       ProfileResultScreen
│   │
│   ├── components/                 elementi grafici riutilizzabili
│   │   └── CountdownClock, DilemmaPrompt, ResultOverlay, TrialStats,
│   │       CloseupOverlay, RoomLighting, FogOverlay, ScreenShake,
│   │       ScrollingBackground, SceneFx
│   │
│   └── floors/                     le scene dei piani
│       ├── rats/                   RatMazeScene, FearEncounterScreen, MazeSprites
│       ├── darkness/               DarkRoomScene, CombinationLockView, DarkRoomWalls
│       └── heights/                HeightsScene, HeightsHud, BridgeBeacons
│
├── persistence/                    ciò che sopravvive alla chiusura
│   ├── save/                       SaveManager, FileSaveManager, GameSave
│   ├── record/                     RecordStore, FileRecordStore, TrialRecord
│   ├── player/                     PlayerRegistry, FilePlayerRegistry
│   └── question/                   JsonQuestionRepository, BackgroundQuestionCatalog
│
└── audio/                          Sound, SoundCue
```

I nomi dei piani mostrati al giocatore restano in italiano — *I Topi*, *Il
Buio*, *Le Altezze* — ma sono testi, non identificatori: vivono nelle stringhe
e nel catalogo delle domande, non nei nomi dei package.

## `model` — il mondo di gioco

| Tipo | Responsabilità |
| --- | --- |
| `Tower` | Custodisce i piani nell'ordine in cui si salgono |
| `Floor` | Un piano: numero, nome e ciò che vi si affronta |
| **`FloorContent`** | Ciò che il giocatore affronta su un piano; il modello non sa *come* si superi una prova |
| `FloorAttempts` | I tentativi disponibili sul piano corrente; si ripristinano a ogni piano |
| `GameCharacter` | Classe astratta: la parte comune di chi abita il gioco |
| `Player` | Il protagonista controllato dal giocatore |
| `MindState` | Memoria invisibile delle risposte: conta i tratti e ne ricava il profilo |
| `ProfileTrait` | I tre tratti — Coraggio, Curiosità, Avventura |
| `PlayerProfile` | I sette profili, con nome e descrizione |
| `GameEngine` | Coordina la salita: a che piano si è e quando la partita è finita |
| `GameFactory` | Costruisce una partita nuova e con essa la Torre dei tre piani |

### `model.dilemma`

| Tipo | Responsabilità |
| --- | --- |
| `Dilemma` | Un dilemma "Preferiresti" con le sue due risposte |
| `DilemmaOption` | Una risposta possibile, con il tratto che le è associato |
| `DilemmaSequence` | Tiene l'ordine dei dilemmi di un piano e impedisce le ripetizioni |
| **`QuestionRepository`** | Estrarre domande casuali da una categoria. L'interfaccia vive qui, l'implementazione in `persistence`: è l'inversione delle dipendenze resa visibile dall'albero |
| `QuestionCatalogException` | Segnala un catalogo mancante, corrotto o incompleto |

### `model.floors` — le regole delle prove

Nessuna di queste classi conosce JavaFX: sono le prove come regole, non come
immagini.

**`model.floors.rats` — Piano I, I Topi**

| Tipo | Responsabilità |
| --- | --- |
| `RatFloors` | Costruisce il contenuto del piano estraendo il dilemma dal catalogo |
| `FearEncounter` | Il contenuto: dilemma, risposte, testi e sfondo |
| `FearChoice` | Una risposta al dilemma del piano |
| `RatMaze` | La pianta della stanza: muri, corridoi, tane, uscite |
| `GridPosition` | Una cella, per riga e colonna |
| `Direction` | Le quattro direzioni di spostamento |
| `Rat` | Un topo che attraversa la stanza verso un'uscita |

**`model.floors.darkness` — Piano II, Il Buio**

| Tipo | Responsabilità |
| --- | --- |
| `DarknessFloors` | Il contenuto predefinito del piano |
| `DarkRoom` | Il contenuto: combinazione, tempo, testi |
| `CombinationLockState` | Lo stato della serratura, indipendente dalla grafica |

**`model.floors.heights` — Piano III, Le Altezze**

| Tipo | Responsabilità |
| --- | --- |
| `HeightsFloors` | Il contenuto predefinito del piano |
| `AltitudeCrossing` | Il contenuto: testi e configurazione della traversata |
| `HeightsConfig` | I parametri bilanciabili: tempo, equilibrio, soglie |
| `BridgeType`, `BridgeSpec` | Le tre tipologie di ponte e i loro parametri |
| `BridgeRoute` | Il cammino: su quale ponte si è e quanto se n'è percorso |
| `ArrowDirection`, `ArrowChallenge` | La prova delle frecce e la direzione da mostrare |
| `LevelState` | Gli stati della traversata e gli input che ciascuno accetta |

## `controller` — il tramite fra vista e modello

Nessun controller conosce JavaFX: si possono verificare tutti senza far partire
un'interfaccia.

| Tipo | Responsabilità |
| --- | --- |
| `GameController` | Espone alle schermate ciò che possono chiedere al gioco: piano corrente, tentativi, salvataggio, profilo |
| `OperationResult` | L'esito di un'operazione, con il messaggio da mostrare |
| `RatMazeController` | Le regole della prova dei Topi: posizioni, catture, esito |
| `DarkRoomController` | Le regole del Buio: la combinazione apre, l'errore costa un tentativo |
| `HeightsController` | Le conseguenze delle Altezze: solo la caduta costa un tentativo |

## `persistence` — ciò che sopravvive alla chiusura

| Package | Tipo | Responsabilità |
| --- | --- | --- |
| `save` | **`SaveManager`** | Salvare, caricare e sapere se esiste una partita |
| `save` | `FileSaveManager` | La stessa cosa su file binario, per serializzazione |
| `save` | `GameSave` | I dati di una partita salvata |
| `record` | **`RecordStore`** | Conservare i migliori risultati; non sa cosa renda un risultato migliore |
| `record` | `FileRecordStore` | I record in un unico file di properties |
| `record` | `TrialRecord` | Il record di una prova, con il verso del confronto |
| `player` | **`PlayerRegistry`** | I nomi già usati su questa installazione |
| `player` | `FilePlayerRegistry` | Gli stessi nomi in un file di testo |
| `question` | `JsonQuestionRepository` | Legge il catalogo dei dilemmi dal JSON nel classpath |
| `question` | `BackgroundQuestionCatalog` | Fa leggere il catalogo su un thread separato, mentre l'interfaccia resta viva |

## `view` — tutto ciò che si vede

| Tipo | Responsabilità |
| --- | --- |
| `Navigator` | Governa la navigazione fra le schermate e costruisce le implementazioni concrete |
| `FloorSceneFactory` | Sceglie le scene con cui mostrare un piano a partire dal suo contenuto |
| **`FloorScene`** | Un momento di un piano: costruisce la vista e dichiara come si prosegue |
| `SceneOutcome` | Come prosegue il cammino dopo una scena: avanti o ripeti |
| `SceneFlow` | Incatena le scene di un piano, una dopo l'altra |
| `WindowFrame` | La cornice della finestra, disegnata dal gioco |
| `HeaderBar` | La barra di stato sempre visibile durante il gioco |
| `ProfilePortraits` | Abbina a ogni profilo la sua figura: scelta della vista, non del modello |

### `view.screens`

`StartMenu` (menu iniziale e validazione del nome), `IntroScreen`
(l'introduzione narrativa), `ProfileGalleryScreen` (i sette profili mostrati
prima di salire), `ProfileResultScreen` (la schermata conclusiva).

### `view.components` — elementi riutilizzabili

`CountdownClock` (conto alla rovescia), `DilemmaPrompt` (l'overlay dei
dilemmi), `ResultOverlay` (il cartello di fine prova), `TrialStats` (il
riepilogo), `CloseupOverlay` (il primo piano su un oggetto), `RoomLighting`
(la luce di una stanza al buio), `FogOverlay` (la nebbia), `ScreenShake` (lo
scuotimento), `ScrollingBackground` (lo sfondo che scorre), `SceneFx` (utilità
grafiche condivise).

### `view.floors` — le scene dei piani

| Package | Classi |
| --- | --- |
| `rats` | `FearEncounterScreen` (il dilemma), `RatMazeScene` (la prova), `MazeSprites` (le immagini) |
| `darkness` | `DarkRoomScene`, `CombinationLockView` (la serratura da vicino), `DarkRoomWalls` (le pareti in binario) |
| `heights` | `HeightsScene`, `HeightsHud` (punteggio e comandi), `BridgeBeacons` (i fari dei ponti) |

## `audio` e avvio

`Sound` (ambienti in loop ed effetti), `SoundCue` (un suono con volume e
ritardo), `MainApp` (entry point: finestra, icona, suoni, poi il Navigator).

## `testing` (solo nei test)

`FakeSaveManager`, `FakeRecordStore`, `FakeQuestionRepository` e `TestTowers`
sostituiscono le implementazioni reali nelle prove: sono la dimostrazione
pratica che il codice dipende dalle astrazioni e non dai file.
