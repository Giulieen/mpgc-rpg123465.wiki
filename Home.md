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

```bash
./gradlew build
./gradlew run
```

Su Windows `gradlew.bat` al posto di `./gradlew`. Basta avere un JDK dalla 21 alla 25
(Gradle 9 non supporta ancora le successive): il codice viene compilato con Java 25, che Gradle scarica da sé alla
prima compilazione grazie al foojay-resolver dichiarato in `settings.gradle`.

## Numeri del progetto

| | |
| --- | --- |
| Classi e interfacce (`src/main`) | 84 |
| Classi in `src/test` | 28: 24 di test e 4 di supporto (i *fake* e `TestTowers`) |
| Test automatici | 291, tutti superati nell'ultima esecuzione |
| Classi indipendenti da JavaFX | 55 su 84 |
| Piani della Torre | 3 |
| Profili raggiungibili | 7 |
