# Funzionalità implementate

## L'ambito di questa versione

Tower of Self è qui alla sua **prima release**: tre piani, sette dilemmi, sette
profili raggiungibili, salvataggio e record. Le funzionalità elencate in questa
pagina sono complete e giocabili; il progetto è però dichiaratamente una
**demo** della Torre immaginata, che di piani ne prevede di più.

Da qui discende una scelta che si vede giocando: la schermata finale non
annuncia un verdetto. Dice *"il tuo profilo sta andando verso"* e invita a
completare la Torre. Con sette dilemmi il profilo indica una **tendenza**, non
un esito definitivo: più piani porterebbero più risposte e quindi un ritratto
più marcato. Il gioco lo presenta quindi per quello che è.

I punti previsti per aggiungere piani, prove e dilemmi — limitando le modifiche
ai punti di estensione previsti — sono descritti in
[Estendere il gioco](Estendere-il-gioco).

## Il giro di una partita

1. **Menu iniziale** — nuova partita o ripresa di quella salvata. Il nome del
   giocatore viene validato (lunghezza, caratteri ammessi) e confrontato con
   quelli già usati su questa installazione: due partite non possono
   presentarsi con lo stesso nome.
2. **Introduzione narrativa** — il bosco, la Torre, la premessa del viaggio.
3. **Galleria dei profili** — i sette esiti possibili, mostrati prima di
   cominciare: il giocatore sa fin dall'inizio che le risposte contano.
4. **I tre piani**, ognuno con il proprio dilemma e la propria prova.
5. **Schermata finale** — la direzione verso cui il profilo del
   giocatore si sta orientando, con l'invito a completare la Torre.

## I piani della Torre

### Piano I — I Topi

Un dilemma "Preferiresti" precede la prova. Poi il labirinto: il giocatore si
muove nella stanza con le frecce e deve **catturare 12 topi** prima che troppi
raggiungano le uscite. I topi compaiono dalle tane e puntano ognuno a un'uscita
sorteggiata; il loro numero cresce con le catture, così la pressione aumenta
insieme all'abilità dimostrata.

Record conservato: **tempo impiegato** (`topi.tempo`, vince il più basso).

### Piano II — Il Buio

Una stanza chiusa da una porta con serratura a quattro cifre. Su ogni parete è
scritto un numero **in binario**, e si rivela solo al passaggio della torcia:
il giocatore muove la luce sulle pareti, traduce le quattro cifre e le compone
sulla serratura in senso orario partendo dall'alto, entro un minuto. Tre
dilemmi accompagnano la prova.

Record conservato: **tempo impiegato** (`buio.tempo`, vince il più basso).

### Piano III — Le Altezze

La traversata di un abisso su ponti sospesi. Il giocatore sceglie fra tre ponti,
ognuno con un proprio ritmo e una propria tolleranza, e mantiene l'equilibrio
rispondendo alle frecce che compaiono mentre avanza. Quando il percorso cede
bisogna cambiare ponte entro un tempo limite. Tre dilemmi scandiscono la
traversata.

Record conservato: **punteggio** (`altezze.punteggio`, vince il più alto).

## Meccaniche trasversali

- **Tentativi.** Ogni piano concede 3 tentativi (`FloorAttempts.MAX`), che si
  ripristinano al piano successivo: un piano è una prova autonoma e quello che
  è costato il precedente non pesa sul seguente.
- **Dilemmi "Preferiresti".** 7 in tutta la partita (1 + 3 + 3), estratti a
  caso e senza ripetizioni dal catalogo, divisi per categoria. Ogni risposta è
  associata a un tratto nascosto — Coraggio, Curiosità o Avventura — che il
  giocatore non vede.
- **Il profilo che emerge.** Dai conteggi dei tre tratti nasce uno dei sette
  profili: tre "puri" (Coraggioso, Curioso, Avventuriero), tre "misti"
  (Esploratore, Risoluto, Visionario) e uno di equilibrio (Imprevedibile). I
  profili hanno finalità narrativa: sono l'esito del gioco, non una valutazione
  di chi lo gioca. Le difficoltà della prova non vi contribuiscono — sbagliare
  una combinazione non incide sul risultato.
- **Salvataggio a checkpoint.** Si salva l'ingresso di un piano, non un istante
  qualsiasi: ricaricando si riparte dall'inizio dello stesso piano, senza che
  le risposte già date su quel piano vengano contate due volte.
- **Record personali.** Sopravvivono a "Nuova partita", perché rispondono a una
  domanda diversa dal salvataggio: non "dove ero arrivata" ma "qual è il mio
  miglior risultato su questa installazione".
- **Interfaccia.** Finestra senza decorazioni di sistema, disegnata dal gioco;
  ambienti sonori in loop ed effetti; nebbia, illuminazione dinamica,
  scuotimento dello schermo e primi piani sugli oggetti.
