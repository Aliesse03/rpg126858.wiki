# Funzionalità Implementate

## Menu principale

- **Nuova Partita**: permette di avviare una battaglia con una squadra composta da 3   eroi (Guerriero, Maga, Chierico) contro un gruppo che può includere da 1 a 3 mostri     generati a caso.
- **Carica Partita**: fa vedere l'elenco dei salvataggi disponibili e permette
  di riusare una squadra salvata in precedenza (in una nuova battaglia, generata a   sua volta a caso).

## Combattimento a turni

- La squadra può scegliere di eseguire due azioni per ciascun membro vivo:
  - **Attacca**: infligge un danno ad un cattivo scelto dal giocatore
    (attacco dell'esecutore meno difesa del bersaglio, minimo 1 danno).
  - **Difendi**: dimezza il prossimo danno subito dal personaggio.
- Il turno dei cattivi è automatico ("Turno cattivi"): ogni cattivo vivo
  attacca un membro scelto a caso tra quelli vivi della squadra.
- La battaglia termina in:
  - **Vittoria**, quando tutti i cattivi sono sconfitti;
  - **Sconfitta**, quando tutta la squadra è a 0 HP.
- Un log testuale mostra in tempo reale ogni azione ("Guerriero attacca
  Goblin infliggendo 8 danni", ecc.).

## Salvataggio e caricamento

- **Salva Partita**: salva lo stato della squadra (nomi, HP correnti,
  livello, esperienza) con un nome scelto dal giocatore, durante o dopo una   battaglia.
- I salvataggi sono file JSON leggibili, uno per partita, conservati in
  `~/.rpg126858/saves/`.
- I salvataggi con lo stesso nome vengono sovrascritti.

