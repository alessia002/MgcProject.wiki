# Organizzazione dei dati e persistenza

## Tecnologia utilizzata
La persistenza è implementata tramite **Hibernate ORM** con database **H2**.

## Dati salvati
Viene salvato il profilo di ogni giocatore con:
- `nome` — chiave primaria
- `livello` — livello attuale del giocatore
- `xp` — punti esperienza accumulati

I dati legati alla partita (ruolo, stato vivo/morto, voto) sono marcati con `@Transient` e non vengono salvati perché cambiano ad ogni partita.

## Quando vengono salvati i dati
- Al termine di ogni partita i profili vengono aggiornati automaticamente
- La fazione vincitrice riceve +50 XP
- La fazione perdente torna al livello 1

## Quando vengono caricati i dati
- All'avvio di una nuova partita il sistema cerca i profili esistenti nel DB
- Se un giocatore ha già giocato, il suo livello e XP vengono ripristinati

## File di configurazione
Il file `hibernate.cfg.xml` in `src/main/resources` configura:
- Driver H2
- URL del database: `jdbc:h2:file:./lupus_db`
- Creazione automatica delle tabelle (`hbm2ddl.auto=update`)