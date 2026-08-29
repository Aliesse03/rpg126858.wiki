# Dichiarazione di Uso di Strumenti di Intelligenza Artificiale

Indicare **se e come** sono stati utilizzati strumenti di AI (es. ChatGPT, Copilot, ecc.).
Descrivere in modo chiaro **per quali attività** e **con quale livello di intervento personale**.

È importante dimostrare che:
- l'AI è stata usata come **supporto**, non come sostituto

---

## Strumento utilizzato

**Claude** (Anthropic), tramite l'interfaccia di chat.

## Per quali attività

- Utilizzato Claude per:
  - generare una prima versione di alcune delle classi, sulla base delle
    decisioni progettuali prese
  - chiarire concetti (es. perché separare DTO di persistenza dalle classi di
    dominio, come funziona il pattern Strategy, come iniettare dipendenze nei
    Controller JavaFX senza un framework)

- Utilizzato Claude per generare una prima versione del codice, poi:
  - compilata ed eseguita personalmente nel proprio ambiente (IntelliJ + Gradle)
  - testata personalmente eseguendo la suite di test JUnit5
  - corretta insieme all'assistente quando emergevano errori


## Nota di trasparenza

Il codice generato è stato eseguito, testato e verificato passo passo nel
proprio ambiente di sviluppo, correggendo con l'aiuto dell'assistente dove necessario gli errori emersi in fase di compilazione e test. 
