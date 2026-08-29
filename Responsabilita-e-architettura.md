# Responsabilità e architettura

## Le responsabilità individuate

Progettando il gioco sono emerse cinque responsabilità distinte, e i package
di primo livello le rispecchiano una a una.

| Responsabilità | Package | Domanda a cui risponde |
| --- | --- | --- |
| Rappresentare il mondo e le sue regole | `model` | Che cos'è una Torre, un piano, un profilo? Quali sono le regole di una prova? |
| Mediare fra interfaccia e modello | `controller` | Cosa può chiedere una schermata al gioco? |
| Mostrare e far interagire | `view` | Come appare tutto questo e come si naviga? |
| Conservare i dati | `persistence` | Cosa sopravvive alla chiusura, e dove? |
| Dare voce agli ambienti | `audio` | Che cosa si sente? |

Dentro `model` e `view` la suddivisione prosegue per argomento —
`model.floors` e `view.floors` hanno un sottopackage per ciascun piano — così
ogni prova resta raccolta in un punto solo, ma senza mai mescolare le regole
con la grafica. L'albero completo è nella pagina [Classi e
interfacce](Classi-e-interfacce).

## La divisione fondamentale: regole e rappresentazione

La scelta architetturale principale è che **le regole non sanno di essere
disegnate**.

> **57 delle 87 classi di `src/main` non contengono una sola `import javafx`,**
> **e JavaFX compare soltanto dentro `view`, `audio` e `MainApp`.**

Sono senza JavaFX il modello, i controller, la persistenza e — soprattutto —
la logica delle tre prove: `RatMazeController` e `RatMaze` conoscono il
labirinto e i topi senza sapere come si disegnano, `CombinationLockState`
conosce la serratura senza sapere come appare, `BridgeRoute` e
`ArrowChallenge` conoscono la traversata senza sapere che esiste uno schermo.

Questo è il motivo per cui le regole della prova dei Topi sono verificate da
34 test (`RatMazeControllerTest` e `RatMazeTest`) che girano senza far partire
alcuna interfaccia, ed è anche ciò che rende realistica un'estensione ad altri
dispositivi: una versione web o mobile dovrebbe riscrivere i 32 file di `view`,
mentre gran parte delle altre 55 classi — quelle che non dipendono dal toolkit
grafico — sarebbe riutilizzabile.

I due conteggi non coincidono perché contano insiemi diversi: 55 sono le
classi fuori da `view`, 57 quelle che non importano JavaFX. La differenza sta
ai due estremi — `MainApp` e `JavaFxSoundPlayer` stanno fuori da `view` ma
usano JavaFX,
mentre `Navigator`, `FloorSceneFactory`, `ProfilePortraits` e `SceneOutcome`
stanno in `view` senza importarlo.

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
applicato. Non sono una verifica formale: sono le scelte che quel principio ha
guidato, con il codice a cui si riferiscono.

**S — Responsabilità singola.** Un'applicazione del principio è la
scomposizione della persistenza in tre archivi invece di uno: `SaveManager`
(la partita in corso), `RecordStore` (i migliori risultati) e `PlayerRegistry`
(i nomi usati) hanno tempi di vita diversi — il primo viene sostituito da
"Nuova partita", gli altri due devono sopravvivergli — e tenerli separati
impedisce che una regola contamini l'altra. Sullo stesso principio, ogni piano
separa il contenuto (i dati e i testi), il controller (le regole) e la scena
(la rappresentazione).

**O — Aperto/chiuso.** Il principio ha guidato la costruzione delle scene:
aggiungere un piano non richiede di modificare la logica che le sceglie, ma
solo di registrare il nuovo abbinamento. `FloorSceneFactory` tiene gli
abbinamenti contenuto → scene in una `Map<Class<? extends FloorContent>,
Function<…>>`, popolata in `registerFloors()`, al posto di una catena di
`instanceof`: il metodo che la consulta, `scenesFor`, resta invariato. Allo
stesso modo `SceneFlow` incatena un numero qualsiasi di scene senza sapere
quali siano.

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
`FileSaveManager` e `JsonQuestionRepository`; le implementazioni concrete
vengono scelte in un unico punto, `Navigator`, e iniettate dal costruttore. Le
scene dipendono dall'astrazione del catalogo e non dal fatto che le domande
stiano in un JSON. Nel progetto non esistono singleton né accessi statici a un
archivio: è la ragione per cui i test possono sostituire ogni dipendenza con
un finto equivalente. Anche il suono, che per comodità si raggiunge dalla
facciata statica `Sound`, dietro è un `SoundPlayer`: `Sound.use(...)` ne
installa un altro, ed è così che `SoundTest` verifica gli effetti senza avviare
il motore multimediale.

## Il suono: due meccanismi, due esigenze

Gli effetti e gli ambienti hanno bisogni opposti, e il progetto li tratta in
modo diverso invece di cercare una via unica.

| | Formato | Meccanismo JavaFX | Perché |
| --- | --- | --- | --- |
| Effetti legati a un gesto | WAV PCM | `AudioClip` | Il PCM non richiede la decompressione dei formati compressi e l'intero suono sta in memoria: parte senza ritardo percepibile, che è ciò che serve quando risponde a un tasto |
| Ambienti e tracce lunghe | MP3 | `MediaPlayer` | Riproduce mentre legge: per una traccia di minuti sarebbe uno spreco tenerla tutta in memoria, e qualche millisecondo all'avvio non si nota |

La distinzione è nata da un problema reale su macOS, dove gli effetti in MP3
arrivavano in ritardo rispetto al tasto premuto. Per lo stesso motivo gli
effetti vengono preparati all'avvio con `SoundPlayer.preload(...)`, che avanza
di un file per volta invece di caricarli tutti nello stesso istante: costruire
un `AudioClip` va fatto sul thread grafico, e farlo in blocco produrrebbe una
pausa proprio mentre il menu si disegna.

`JavaFxSoundPlayer` è l'unica classe che conosce questi dettagli. Chi produce
suoni vede solo `SoundPlayer`.

### Perché `Sound` è rimasta una facciata statica

L'astrazione è `SoundPlayer`, l'implementazione JavaFX è `JavaFxSoundPlayer`, e
`Sound` è la facciata che vi delega. La sostituibilità resta: `Sound.use(...)`
installa un'altra implementazione, ed è così che `SoundTest` verifica gli
effetti con un `FakeSoundPlayer`, senza motore multimediale e ripristinando il
servizio originale al termine di ciascuna prova.

Il suono si raggiunge da nove classi con cinquanta chiamate, spesso da dentro
un gestore d'evento annidato: iniettarlo per costruttore aggiungerebbe un
parametro a nove classi e costringerebbe `FloorSceneFactory` a trasportarne uno
che non usa. Va inoltre osservato che otto di quelle nove classi importano
JavaFX e non si possono comunque costruire in una prova automatica senza
avviare il toolkit.

È quindi un compromesso consapevole fra l'iniezione completa e la comodità
d'uso, non un esempio di inversione delle dipendenze applicata fino in fondo.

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
- **Metodi corti, che fanno una cosa sola.** La quasi totalità dei metodi sta
  entro una ventina di righe. Le classi della vista sono lunghe, ma perché
  contengono molti metodi brevi, non metodi lunghi.
- **Pochi argomenti, con deroghe dichiarate.** Cinquantotto costruttori su
  sessantaquattro stanno entro i tre parametri, e nessun metodo di `model`,
  `controller` o `persistence` ne ha più di due. Le sei eccezioni sono le
  quattro scene dei piani, `FloorSceneFactory` e `GameSave`. Una scena è il
  punto in cui un piano si compone, e riceve il contenuto, il controller, il
  catalogo delle domande, l'archivio dei record e i due gesti che la collegano
  al resto del gioco — salvare e uscire: raggrupparli in un oggetto unico
  nasconderebbe quali dipendenze servono davvero a quel piano, senza toglierne
  nessuna. I pochi metodi che superano i tre parametri stanno nella vista e
  sono posizionamenti grafici: là i quattro numeri di una dimensione e di un
  punto restano sciolti, come JavaFX stessa li tratta in `setPrefSize` e nei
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
le domande, il lavoro è quasi sempre già finito e la richiesta non attende; se
non lo fosse, attende, e il comportamento torna identico a una lettura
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
sanno se dietro ci sia una lettura immediata o differita. È la condizione che
il principio di sostituzione di Liskov richiede: il decoratore si comporta
come l'oggetto che avvolge, salvo il momento in cui il lavoro viene svolto.
