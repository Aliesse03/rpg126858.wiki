# Estendibilità del Progetto

La consegna richiede che l'applicazione sia progettata per future
estensioni (nuove funzionalità, nuovi front-end) senza che tutto debba
essere già presente nella prima release. Questa pagina elenca i punti di
estensione concreti già predisposti nell'architettura.

## Nuove azioni di combattimento

`Action` (package `domain.action`) è un'interfaccia (pattern Strategy).
Aggiungere una cura, una magia o qualunque nuova mossa significa creare
una nuova classe che la implementa:

```java
public class HealAction implements Action {
    @Override
    public String getName() { return "Cura"; }

    @Override
    public String execute(Character actor, Character target) {
        int healed = target.heal(10);
        return actor.getName() + " cura " + target.getName() + " di " + healed + " HP";
    }
}
```

Nessuna modifica è necessaria a `Battle`, `BattleController` (basta
aggiungere un pulsante nella view FXML) o altrove.

## Nuovi comportamenti dei mostri

`MonsterAI` è un'altra Strategy. Oggi esiste solo `RandomTargetAI`; si
potrebbe aggiungere `WeakestTargetAI` (attacca sempre il membro con meno
HP) implementando la stessa interfaccia, e passarla al costruttore di
`GameServiceImpl` in `RpgApplication` — un'unica riga da cambiare.

## Nuovi tipi di incontro

`EncounterGenerator` permette di sostituire `SimpleEncounterGenerator`
con generatori più sofisticati (basati su un'area di gioco, sul livello
della squadra, ecc.) senza toccare `Battle` né `GameService`.

## Oggetti e inventario

Il package `domain.item` esiste già nella struttura del progetto come
punto di estensione dedicato (vedi `package-info.java`), pronto ad
accogliere classi `Item` e `Inventory` in una prossima iterazione, che si
integrerebbero con `Action` (un oggetto usato è, concettualmente,
un'altra implementazione di `Action`).

## Nuova persistenza (es. database)

Vedi [Persistenza](Persistenza): basta una nuova implementazione di
`GameRepository`.

## Nuovi front-end (mobile, web)

Tutta la logica applicativa è raggiungibile solo tramite l'interfaccia
`GameService`, che non ha alcuna dipendenza da JavaFX. Un ipotetico
front-end web (o mobile) dovrebbe solo implementare i propri
Controller/endpoint che chiamano `GameService`, riusando integralmente
`domain`, `persistence` e `service` così come sono.
