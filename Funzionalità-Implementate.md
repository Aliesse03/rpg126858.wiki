# Funzionalità Implementate

## Menu principale

- **Nuova Partita**: avvia una battaglia con una squadra fissa di 3 eroi
  (Guerriero, Maga, Chierico) contro un gruppo di 1-3 mostri generati a caso.
- **Carica Partita**: mostra l'elenco dei salvataggi disponibili e permette
  di riprendere una squadra precedentemente salvata (in una nuova battaglia,
  generata a sua volta a caso).

## Combattimento a turni

- La squadra sceglie liberamente, per ciascun membro vivo, tra due azioni:
  - **Attacca**: infligge danno a un mostro bersaglio scelto dal giocatore
    (attacco dell'esecutore meno difesa del bersaglio, minimo 1 danno).
  - **Difendi**: dimezza il prossimo danno subito dal personaggio.
- Il turno dei mostri è automatico ("Turno Mostri"): ogni mostro vivo
  attacca un membro scelto a caso tra quelli vivi della squadra.
- La battaglia termina in:
  - **Vittoria**, quando tutti i mostri sono sconfitti;
  - **Sconfitta**, quando tutta la squadra è a 0 HP.
- Un log testuale mostra in tempo reale ogni azione ("Guerriero attacca
  Goblin infliggendo 8 danni", ecc.).

## Salvataggio e caricamento

- **Salva Partita**: salva lo stato della squadra (nomi, HP correnti,
  livello, esperienza) con un nome scelto dal giocatore, in qualsiasi
  momento durante o dopo una battaglia.
- I salvataggi sono file JSON leggibili, uno per partita, conservati in
  `~/.rpg126858/saves/`.
- Salvataggi con lo stesso nome vengono sovrascritti.

## Funzionalità previste ma non ancora implementate

Per trasparenza, elenchiamo cosa manca rispetto a un gioco di ruolo
completo — vedi [Estendibilità](Estendibilità) per come verrebbero
aggiunte senza stravolgere l'architettura esistente:

- Creazione personalizzata dei personaggi (nome, distribuzione statistiche)
- Oggetti/inventario (il package `domain.item` esiste già come punto di
  estensione, ma è vuoto)
- Progressione di livello che modifica le statistiche
- Più tipi di azione oltre Attacco/Difesa (es. magie, cure)
- IA dei mostri più sofisticata (oggi sceglie il bersaglio a caso)
