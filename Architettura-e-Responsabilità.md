# Architettura e Responsabilità delle Classi

## Visione d'insieme

Il progetto è organizzato in quattro livelli, ciascuno con una
responsabilità ben definita e separata dalle altre, in modo che ogni livello
possa essere modificato (o sostituito) senza costringere a modificare gli
altri:

```
gui  (View + Controller, pattern MVC)
  │  dipende da
  ▼
service  (facciata applicativa)
  │  dipende da
  ▼
domain  (regole di gioco)      persistence  (salvataggio/caricamento)
```

`domain` non dipende da nient'altro nel progetto: è "puro" Java, senza
alcun riferimento a JavaFX o al modo in cui i dati vengono salvati. Questo è
intenzionale (Dependency Inversion Principle) e rende il dominio
riusabile da un front-end diverso (es. una futura versione web) e
testabile senza avviare né una finestra né un file system reale.

## Package `domain.character`

| Classe | Responsabilità |
|---|---|
| `Stats` | Value object immutabile: HP massimi, attacco, difesa. Solo dati, nessuna logica di gioco. |
| `Character` (astratta) | Mantiene nome, statistiche, HP correnti; gestisce danno, cura, stato di difesa. Trattata in modo uniforme da tutto il resto del sistema (Liskov Substitution): il motore di combattimento non distingue mai tra `PlayerCharacter` e `Monster`. |
| `PlayerCharacter` | Estende `Character` aggiungendo livello ed esperienza. |
| `Monster` | Estende `Character` aggiungendo la ricompensa in esperienza. |

## Package `domain.action` — pattern Strategy

`Action` è un'interfaccia con un solo metodo `execute(actor, target)`.
Ogni mossa di combattimento (`AttackAction`, `DefendAction`) è una classe
che la implementa. Il motore di combattimento (`Battle`) non conosce i
dettagli di nessuna mossa specifica: aggiungere una nuova azione (una
cura, un incantesimo) significa scrivere una nuova classe che implementa
`Action`, senza toccare `Battle` (Open/Closed Principle).

## Package `domain.party`

`Party` gestisce la composizione della squadra e sa rispondere a "è ancora
in grado di combattere?" (almeno un membro vivo). Non conosce le regole
di combattimento.

## Package `domain.battle`

| Classe/Interfaccia | Responsabilità |
|---|---|
| `Battle` | Orchestra il combattimento: applica le azioni, fa agire i mostri, verifica vittoria/sconfitta, notifica gli osservatori. È l'unica classe che "sa" come si svolge una battaglia. |
| `BattleObserver` | Interfaccia (pattern Observer) per ricevere gli eventi di battaglia. La GUI la implementa per aggiornare il log a schermo, ma `Battle` non sa nulla di GUI: potrebbe notificare qualsiasi cosa implementi questa interfaccia. |
| `MonsterAI` / `RandomTargetAI` | Strategy per la scelta del bersaglio da parte di un mostro. Oggi è casuale; si possono aggiungere altre implementazioni (es. "attacca il più debole") senza modificare `Battle`. |
| `EncounterGenerator` / `SimpleEncounterGenerator` | Strategy per generare l'elenco di mostri di un incontro. |
| `BattleState` | Enum: `ONGOING`, `VICTORY`, `DEFEAT`. |

## Package `persistence`

| Classe/Interfaccia | Responsabilità |
|---|---|
| `GameRepository` | Interfaccia: salva/carica una `Party` dato un nome. Punto di estensione principale per la persistenza (vedi [Persistenza](Persistenza)). |
| `JsonFileGameRepository` | Implementazione concreta su file JSON (libreria Gson). |
| `PlayerCharacterData` / `SaveGameData` | DTO (Data Transfer Object): rappresentazione "piatta" pensata solo per la serializzazione, separata di proposito dalle classi di dominio. |
| `GameStateMapper` | Converte tra classi di dominio e DTO, in un unico punto. |
| `GameRepositoryException` | Eccezione dedicata per errori di salvataggio/caricamento. |

## Package `service`

| Classe/Interfaccia | Responsabilità |
|---|---|
| `GameService` | Facciata applicativa: l'unico punto da cui la GUI (o un futuro front-end) accede a dominio e persistenza. |
| `GameServiceImpl` | Implementazione di default. Riceve le proprie dipendenze (`GameRepository`, `EncounterGenerator`, `MonsterAI`) dall'esterno tramite il costruttore (Dependency Injection), invece di crearle da sola: questo la rende facilmente testabile con implementazioni finte, e permette di sostituire ogni dipendenza senza modificare questa classe. |
| `StartingPartyFactory` | Crea la squadra di partenza per una nuova partita. |

## Package `gui` — pattern MVC

- **Model**: le classi di `domain` (solo tramite `GameService`).
- **View**: i file FXML in `src/main/resources/fxml` (`main-menu.fxml`,
  `battle.fxml`) — struttura grafica, nessuna logica.
- **Controller**: `MainMenuController`, `BattleController`. Traducono gli
  eventi generati dall'utente (click sui bottoni) in chiamate a `GameService`, e
  aggiornano la View in base allo stato del Model. Non contengono regole di gioco.
- **`RpgApplication`**: il *composition root* — l'unico punto del
  progetto dove si decide quali implementazioni concrete usare
  (`JsonFileGameRepository`, `SimpleEncounterGenerator`,
  `RandomTargetAI`) e le si collega insieme.
- **`SceneNavigator`**: gestisce il passaggio da una vista FXML all'altra.
- **`AppAware`**: interfaccia che permette di iniettare `GameService` e
  `SceneNavigator` nei Controller (JavaFX li istanzia con un costruttore
  vuoto, quindi le dipendenze vengono passate subito dopo tramite questo
  meccanismo).

## Principi SOLID applicati

- **Single Responsibility**: ogni classe elencata sopra ha un unico
  motivo per cambiare (es. `GameStateMapper` cambia solo se cambia il
  formato di conversione dominio↔DTO).
- **Open/Closed**: nuove `Action`, `MonsterAI` o `EncounterGenerator` si
  aggiungono senza modificare il codice esistente.
- **Liskov Substitution**: `PlayerCharacter` e `Monster` sono sempre
  intercambiabili ovunque sia richiesto un `Character`.
- **Interface Segregation**: le interfacce (`Action`, `MonsterAI`,
  `BattleObserver`, `GameRepository`, `GameService`) espongono solo i
  metodi realmente necessari a chi le usa.
- **Dependency Inversion**: i livelli alti (`gui`, `service`) dipendono da
  astrazioni (`GameService`, `GameRepository`), mai da implementazioni
  concrete; le implementazioni concrete vengono collegate una sola volta,
  in `RpgApplication`.
