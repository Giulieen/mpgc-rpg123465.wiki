# Tower of Self

RPG psicologico a piani, scritto in Java con JavaFX.

Il giocatore sale una Torre. Ogni piano è una prova diversa — riflessi, memoria,
equilibrio — e fra una prova e l'altra deve rispondere a dei dilemmi
"Preferiresti" che non hanno una risposta giusta. Le prove mettono alla prova le
sue abilità; i dilemmi, invece, orientano il ritratto narrativo che il gioco
compone alla fine, scegliendo fra sette profili.

Questa è la **prima release**: tre piani giocabili, sette profili
raggiungibili. È una demo della Torre immaginata, e per questo la schermata
finale mostra la *direzione* che il profilo sta prendendo anziché un verdetto.
L'ambito è descritto in
[Funzionalità implementate](Funzionalita-implementate).

## Indice della documentazione

| Pagina | Contenuto |
| --- | --- |
| [Funzionalità implementate](Funzionalita-implementate) | Cosa fa il gioco, piano per piano |
| [Responsabilità e architettura](Responsabilita-e-architettura) | Come è diviso il sistema e perché |
| [Classi e interfacce](Classi-e-interfacce) | Elenco completo con la responsabilità di ciascuna |
| [Organizzazione dei dati e persistenza](Organizzazione-dei-dati-e-persistenza) | Cosa si salva, dove e in che formato |
| [Estendere il gioco](Estendere-il-gioco) | I punti previsti per aggiungere funzionalità |
| [Uso di strumenti di AI](Uso-di-strumenti-di-AI) | Dichiarazione dettagliata |

## Come eseguire

Su macOS e Linux:

```bash
./gradlew build
./gradlew run
```

Su Windows:

```bash
gradlew.bat build
gradlew.bat run
```

**Usare sempre il Gradle Wrapper incluso nel repository**, non un Gradle
installato sul computer: è il wrapper a procurare la versione di Gradle
prevista dal progetto e il JDK con cui va compilato. Le versioni precedenti a
Gradle 9 possono fallire prima ancora che i controlli del progetto vengano
eseguiti, con un errore che non indica la causa reale.

L'unico prerequisito è un JDK fra la 21 e la 25, che serve solo ad avviare il
wrapper. Tutto il resto se lo procura Gradle: la propria distribuzione, JavaFX
25 e il JDK 25 con cui il progetto viene compilato ed eseguito. Quest'ultimo è
dichiarato in `gradle/gradle-daemon-jvm.properties`, che elenca da dove
scaricarlo per ciascuna piattaforma — Windows, macOS Intel e macOS Apple
Silicon compresi — e il foojay-resolver di `settings.gradle` fa lo stesso per
la toolchain di compilazione.

## Numeri del progetto

| | |
| --- | --- |
| Classi e interfacce (`src/main`) | 87 |
| Classi in `src/test` | 32: 27 di test e 5 di supporto (i *fake* e `TestTowers`) |
| Test automatici | 305, tutti superati nell'ultima esecuzione |
| Classi indipendenti da JavaFX | 57 su 87 |
| Piani della Torre | 3 |
| Profili raggiungibili | 7 |
