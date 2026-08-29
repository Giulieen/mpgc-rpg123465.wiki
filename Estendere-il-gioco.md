# Estendere il gioco

La specifica chiede che sia chiaro *come* si integrano nuove funzionalità,
anche se non sono nella prima release. Questa pagina elenca i punti previsti
per farlo.

## Aggiungere un piano alla Torre

Servono tre passaggi. I primi due aggiungono file nuovi; il terzo aggiunge due
righe ai punti di registrazione previsti, senza intervenire sul codice dei
piani già presenti né su quello che li mostra.

**1. Il contenuto.** Un record che implementa `FloorContent`, nel proprio
sottopackage di `model.floors`:

```java
public record MirrorHall(String title, String intro, int seconds)
        implements FloorContent { }
```

**2. Le scene.** Una o più classi che implementano `FloorScene`: costruiscono la
vista e, quando hanno finito, dichiarano con un `SceneOutcome` come si
prosegue. Un piano può essere fatto di più scene — il Piano I ne usa due, il
dilemma e la prova — e `SceneFlow` le incatena da sé.

**3. Due registrazioni.**

```java
// in GameFactory.createTower()
Floor fourthFloor = new Floor(4, "Gli Specchi", MirrorFloors.mirrorHall());

// in FloorSceneFactory.registerFloors()
register(MirrorHall.class, hall -> List.of(new MirrorHallScene(hall, controller)));
```

`FloorSceneFactory` tiene un elenco di abbinamenti contenuto → scene invece di
una catena di controlli sul tipo: il metodo che lo consulta,
`scenesFor(FloorContent)`, resta invariato. Aggiungere un piano richiede quindi
la nuova logica, la relativa scena e le due registrazioni, senza intervenire
sulla logica dei piani esistenti: `Tower`, `GameEngine`, `SceneFlow`, la barra
di stato, i tentativi e il salvataggio non conoscono i piani concreti.

## Aggiungere dilemmi o una categoria

Basta il file `questions.json`: una nuova voce nell'array di una categoria
esistente, o una categoria nuova, che il piano richiederà per nome. Il codice
non cambia: serve solo rigenerare le risorse, cosa che `./gradlew build` fa da
sé, perché il catalogo viene letto dal classpath.

## Cambiare il modo in cui si conservano i dati

Ogni archivio è dietro un'interfaccia, e l'implementazione concreta viene
scelta in un unico punto, il `Navigator`:

```java
private final RecordStore records = new FileRecordStore(RECORDS_PATH);
private final PlayerRegistry players = new FilePlayerRegistry(PLAYERS_PATH);
```

Passare a un database o a un servizio remoto significa scrivere
`SqlRecordStore implements RecordStore` e cambiare quella riga: i percorsi dei
file sono dichiarati solo qui, e il resto del gioco vede le interfacce. Lo stesso vale per `SaveManager` e per
`QuestionRepository`.

Che la sostituzione funzioni davvero non è un'ipotesi: nei test
`FakeSaveManager`, `FakeRecordStore` e `FakeQuestionRepository` prendono il
posto delle versioni su file senza che il codice che le usa se ne accorga.

## Portare il gioco su altri dispositivi

È l'estensione che la specifica cita per prima, ed è la ragione della divisione
principale del progetto: **57 delle 87 classi di `src/main` non contengono una
sola `import javafx`**.

Restano indipendenti dal toolkit grafico il dominio, il motore, il controller,
la persistenza, il catalogo delle domande e — soprattutto — le regole delle tre
prove: `RatMazeController`, `CombinationLockState`, `BridgeRoute`,
`ArrowChallenge`. Una versione web o mobile dovrebbe riscrivere i 32 file della
vista, mentre gran parte delle altre 55 classi sarebbe riutilizzabile: la
separazione riduce la quantità di codice legato alla tecnologia grafica. I due
numeri contano insiemi diversi — 55 le classi fuori da `view`, 57 quelle senza
JavaFX — come spiegato in
[Responsabilità e architettura](Responsabilita-e-architettura).

I due confini da rispettare, se si aggiunge codice, sono:

- il **dominio non conosce le risorse grafiche** — per questo l'abbinamento fra
  un profilo e la sua figura vive in `ProfilePortraits`, nel package `view`, e
  non dentro `PlayerProfile`;
- le **regole di una prova non conoscono JavaFX** — la scena decide *quando*
  chiamarle (`advanceRats()`, `spawnRat()`), il controller decide *cosa*
  succede.

## Aggiungere un suono o un effetto

`Sound` gestisce ambienti in loop ed effetti singoli; `SoundCue` descrive un
suono con volume e ritardo. Gli effetti nuovi si aggiungono fra le risorse e si
dichiarano nel `preload` di `MainApp` se devono partire senza latenza al primo
utilizzo.

Gli elementi visivi ricorrenti — conto alla rovescia, overlay dei dilemmi,
cartello di fine prova, nebbia, scuotimento, primo piano su un oggetto — sono
già isolati in `view.components` e riutilizzabili da qualsiasi scena nuova.
