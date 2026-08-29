# Persistenza dei Dati

## Scelta progettuale

La persistenza è isolata dietro l'interfaccia `GameRepository`
(package `persistence`), seguendo lo stesso principio del "layer di
persistenza" visto a lezione: il resto dell'applicazione (`service`,
`gui`) dipende solo da questa interfaccia, mai dal modo in cui i dati
vengono effettivamente scritti su disco.

```java
public interface GameRepository {
    void saveParty(String saveName, Party party);
    Party loadParty(String saveName);
    List<String> listSaves();
}
```

## Implementazione attuale: JSON su file

`JsonFileGameRepository` implementa `GameRepository` salvando ogni
partita come un file `<nome>.json` leggibile, usando la libreria Gson.
I salvataggi sono in `~/.rpg126858/saves/` (fuori dalla cartella del
progetto, così non finiscono per errore nel repository Git e
sopravvivono a una ricompilazione).

**Nota**: le slide del corso presentano principalmente `Serializable`
nativo di Java e JDBC/JPA per basi di dati. Abbiamo scelto JSON con Gson
come alternativa moderna e più leggibile/debuggabile, mantenendo però lo
stesso principio architetturale (layer di persistenza dietro
un'interfaccia) mostrato a lezione.

## Perché i dati salvati non sono le classi di dominio

Non serializziamo direttamente `PlayerCharacter`/`Party`. Usiamo invece
due DTO dedicati:

```java
public record PlayerCharacterData(
    String name, int maxHp, int attack, int defense,
    int currentHp, int level, int experience) {}

public record SaveGameData(
    String saveName, long savedAtEpochMillis,
    List<PlayerCharacterData> partyMembers) {}
```

e una classe `GameStateMapper` che converte in entrambe le direzioni.
Questo disaccoppia il formato di salvataggio dal modello di dominio: se
in futuro `Character` cambiasse struttura interna, i salvataggi esistenti
continuerebbero a essere leggibili (basterebbe aggiornare il mapper), e
viceversa il formato di salvataggio può evolvere senza toccare le regole
di gioco.

## Cosa viene salvato

Per ogni membro della squadra: nome, statistiche base (HP massimi,
attacco, difesa), HP correnti, livello, esperienza. Non viene salvato lo
stato di una battaglia in corso (i mostri, il log): ogni volta che si
carica una partita, viene generato un nuovo incontro casuale con la
squadra recuperata.

## Come si estenderebbe in futuro

Grazie all'interfaccia `GameRepository`, sarebbe possibile aggiungere
un'implementazione alternativa — ad esempio una basata su database
tramite JDBC o JPA/Hibernate, come mostrato a lezione — senza modificare
`GameServiceImpl` né alcuna classe di dominio: basterebbe scrivere una
nuova classe che implementa `GameRepository` e passarla al costruttore di
`GameServiceImpl` al posto di `JsonFileGameRepository` (l'unico punto da
cambiare è `RpgApplication`, dove le implementazioni concrete vengono
scelte).
