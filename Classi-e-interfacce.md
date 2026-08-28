# Classi e interfacce

Tutte le classi appartengono al package `it.unicam.cs.mpgc.rpg123465` e ai suoi
sottopackage. Le **interfacce** sono segnate in grassetto.

Gli identificatori sono in inglese, i commenti e i testi mostrati al giocatore
in italiano. Le eccezioni sono tre, tutte motivate:

- i tratti `CORAGGIO`, `CURIOSITA` e `AVVENTURA`, che con quel nome compaiono
  nel catalogo delle domande: cambiarli significherebbe cambiare il JSON;
- i campi di `MindState` che li contano (`coraggio`, `curiosita`, `avventura`).
  `MindState` è `Serializable` e finisce nel file di salvataggio: il nome dei
  campi fa parte del formato, e rinominarli renderebbe illeggibili le partite
  già salvate;
- i nomi dei metodi di test, scritti come frasi italiane, perché il nome di un
  test *è* la specifica che quel test verifica.

## L'albero dei package

La forma delle cartelle è la forma dell'architettura: ogni package dipende
solo da quelli che gli stanno sotto.

```text
it.unicam.cs.mpgc.rpg123465
│
├── MainApp                      l'avvio: finestra, icona, suoni, Navigator
│
├── model                  (11)  il mondo di gioco e le sue regole
│   ├── dilemma             (5)  i dilemmi “Preferiresti”
│   └── floors                   le regole delle prove, un package per piano
│       ├── rats            (7)  Piano I — I Topi
│       ├── darkness        (3)  Piano II — Il Buio
│       └── heights         (9)  Piano III — Le Altezze
│
├── controller              (5)  il tramite fra la vista e il modello
│
├── view                    (8)  tutto ciò che si vede (JavaFX)
│   ├── screens             (4)  le schermate fuori dai piani
│   ├── components         (11)  elementi grafici riutilizzabili
│   └── floors                   le scene dei piani, una cartella per piano
│       ├── rats            (3)  il dilemma, il labirinto, le immagini
│       ├── darkness        (3)  la stanza, la serratura, le pareti
│       └── heights         (3)  la traversata, il punteggio, i fari
│
├── persistence                  ciò che sopravvive alla chiusura
│   ├── save                (3)  la partita in corso
│   ├── record              (3)  i migliori risultati
│   ├── player              (2)  i nomi già usati
│   └── question            (2)  il catalogo dei dilemmi
│
└── audio                   (4)  musiche in loop ed effetti sonori
```

Fra parentesi il numero di classi del package, senza contare i sottopackage:
in tutto 87, di cui 32 nella vista. `floors` e `persistence` non ne hanno di
proprie, raccolgono soltanto i package figli.

I nomi delle singole classi non compaiono qui ma nelle tabelle che seguono,
una per package: l'albero mostra la struttura, le tabelle le responsabilità.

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
| `DilemmaSequence` | Tiene l'ordine dei dilemmi di un piano e impedisce che lo stesso dilemma venga risolto due volte |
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
scuotimento), `ScrollingBackground` (lo sfondo che scorre), `KeyboardBinding` (tiene la
tastiera agganciata alla scena corrente e la rilascia a fine piano),
`SceneFx` (utilità grafiche condivise).

### `view.floors` — le scene dei piani

| Package | Classi |
| --- | --- |
| `rats` | `FearEncounterScreen` (il dilemma), `RatMazeScene` (la prova), `MazeSprites` (le immagini) |
| `darkness` | `DarkRoomScene`, `CombinationLockView` (la serratura da vicino), `DarkRoomWalls` (le pareti in binario) |
| `heights` | `HeightsScene`, `HeightsHud` (punteggio e comandi), `BridgeBeacons` (i fari dei ponti) |

## `audio` e avvio

**`SoundPlayer`** (il servizio audio visto da chi lo usa), `JavaFxSoundPlayer`
(la sua realizzazione: `AudioClip` per gli effetti, `MediaPlayer` per gli
ambienti), `Sound` (facciata statica che delega al servizio installato),
`SoundCue` (un suono con volume e ritardo), `MainApp` (entry point: finestra,
icona, suoni, poi il Navigator).

## `testing` (solo nei test)

`FakeSaveManager`, `FakeRecordStore`, `FakeQuestionRepository`,
`FakeSoundPlayer` e `TestTowers` sostituiscono le implementazioni reali nelle
prove: sono la dimostrazione
pratica che il codice dipende dalle astrazioni e non dai file.
