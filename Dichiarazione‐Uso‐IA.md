# Dichiarazione di Uso di Strumenti di Intelligenza Artificiale

## Strumento utilizzato

Claude (Anthropic), tramite l'interfaccia di chat, come assistente nella
progettazione e stesura del codice.

## In cosa è stato usato

- **Progettazione architetturale**: discussione e definizione della
  suddivisione in package/responsabilità (`domain`, `persistence`,
  `service`, `gui`), dei pattern da applicare (Strategy per `Action` e
  `MonsterAI`, Observer per `BattleObserver`, MVC per la GUI) e di come
  rispettare i principi SOLID.
- **Generazione del codice sorgente**: la maggior parte delle classi è
  stata scritta da Claude sulla base delle decisioni progettuali
  condivise, poi rivista, compilata, testata ed eseguita da me.
- **Debug**: assistenza nella lettura e risoluzione di errori di build
  e di test emersi durante la compilazione (es. dipendenza
  `junit-platform-launcher` mancante, correzione di un bug nel metodo
  `main` di `RpgLauncher`, correzione di un dato errato in un test).
- **Guida operativa**: istruzioni passo-passo per l'installazione degli
  strumenti (JDK, IntelliJ), la configurazione di Gradle/Git, e la
  pubblicazione su GitHub.

## In cosa NON è stato usato

- Le decisioni finali su quali funzionalità includere sono state prese
  dalla studentessa.
- [DA COMPLETARE: descrivi qui eventuali parti che hai scritto o
  modificato personalmente, letto e compreso, o le scelte per cui hai
  chiesto modifiche rispetto a quanto proposto — es. "ho rivisto
  personalmente la logica di X", "ho scelto io il tipo di RPG da
  realizzare (combattimento a turni testuale) tra le opzioni proposte".]

## Nota di trasparenza

Il codice generato è stato eseguito, testato e verificato passo passo
dalla studentessa nel proprio ambiente di sviluppo, correggendo insieme
all'assistente gli errori emersi in fase di compilazione e test. La
comprensione delle scelte architetturali (responsabilità delle classi,
pattern utilizzati, principi SOLID applicati) è stata parte integrante
del processo di sviluppo, come documentato nelle altre pagine di questa
Wiki.
