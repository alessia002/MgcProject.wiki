# Funzionalità implementate

## Gestione della partita
- Creazione partita con numero variabile di giocatori (minimo 10)
- Assegnazione casuale dei ruoli in modo proporzionale
- Alternanza tra fase notturna e fase diurna
- Verifica condizioni di vittoria dopo ogni eliminazione

## Ruoli implementati
| Ruolo | Azione base | Potenziamento Livello 2 |
|-------|-------------|------------------------|
| Lupo Mannaro | Elimina una vittima | Fame Nera: doppio attacco |
| Veggente | Scopre il ruolo di un giocatore | Chiaroveggenza: investiga due giocatori |
| Guardia del Corpo | Protegge un giocatore | Riflessi: XP doppi se salva qualcuno |
| Crocerossina | Visita un giocatore | Sesto Senso: 30% di fuga dal Lupo |
| Medium | Vede i ruoli dei morti | Contatto: scopre i Lupi nascosti |
| Contadino | Solo voto diurno | Leader: voto doppio in caso di pareggio |

## Interfaccia grafica
- Schermata di setup per inserire i nomi dei giocatori
- Rivelazione del ruolo segreto a ogni giocatore in privato
- Griglia cliccabile per selezionare bersagli e votare
- Log degli eventi della partita

## Sistema di progressione
- Ogni giocatore accumula XP durante le partite
- A 100 XP il giocatore sale di livello sbloccando poteri potenziati
- I profili vengono salvati nel database tra una partita e l'altra