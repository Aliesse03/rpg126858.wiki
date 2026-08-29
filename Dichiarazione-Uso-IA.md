# Dichiarazione di Uso di Strumenti di Intelligenza Artificiale

Indicare **se e come** sono stati utilizzati strumenti di AI (es. ChatGPT, Copilot, ecc.).
Descrivere in modo chiaro **per quali attività** e **con quale livello di intervento personale**.

È importante dimostrare che:
- il codice è stato **compreso**
- l'AI è stata usata come **supporto**, non come sostituto

---

## Strumento utilizzato

**Claude** (Anthropic), tramite l'interfaccia di chat.

## Per quali attività

- Utilizzato Claude per:
  - discutere e definire l'architettura del progetto: suddivisione in package
    (`domain`, `persistence`, `service`, `gui`), responsabilità di ogni classe,
    scelta dei pattern (Strategy per `Action`/`MonsterAI`/`EncounterGenerator`,
    Observer per `BattleObserver`, MVC per la GUI) e verifica del rispetto dei
    principi SOLID
  - generare una prima versione di gran parte delle classi, sulla base delle
    decisioni progettuali condivise
  - chiarire concetti (es. perché separare DTO di persistenza dalle classi di
    dominio, come funziona il pattern Strategy, come iniettare dipendenze nei
    Controller JavaFX senza un framework)

- Utilizzato Claude per generare una prima versione del codice, poi:
  - compilata ed eseguita personalmente nel proprio ambiente (IntelliJ + Gradle)
  - testata personalmente eseguendo la suite di test JUnit5
  - corretta insieme all'assistente quando emergevano errori (es. dipendenza
    `junit-platform-launcher` mancante per l'esecuzione dei test con Gradle 9,
    un bug nel metodo `main` di `RpgLauncher`, un dato errato in un test che ha
    fatto fallire un'asserzione)

- Utilizzato Claude per assistenza operativa: installazione e configurazione
  di JDK, IntelliJ IDEA, generazione del Gradle Wrapper, primo push su GitHub
  con autenticazione tramite Personal Access Token

## Livello di intervento personale

[DA COMPLETARE PERSONALMENTE: descrivi con le tue parole cosa hai capito,
cosa hai verificato/modificato tu, e le scelte progettuali che hai fatto
tu tra le opzioni proposte — es. "ho scelto io il tipo di RPG da realizzare
(combattimento a turni testuale) tra le opzioni che mi sono state proposte",
"ho eseguito personalmente ogni build e ogni test, individuando io stessa
[eventuali problemi che hai notato/segnalato]", ecc.]

## Nota di trasparenza

Il codice generato è stato eseguito, testato e verificato passo passo nel
proprio ambiente di sviluppo, correggendo insieme all'assistente gli errori
emersi in fase di compilazione e test. La comprensione delle scelte
architetturali (responsabilità delle classi, pattern utilizzati, principi
SOLID applicati) è documentata nelle altre pagine di questa Wiki.
