# Responsabilità delle classi e interfacce

## Model
| Classe/Interfaccia | Responsabilità |
|--------------------|----------------|
| `Giocatore` | Gestisce stato, XP, livello e voto del giocatore |
| `Partita` | Contiene i giocatori e lo stato della partita |
| `Narratore` | Coordina le fasi di gioco e verifica la vittoria |
| `FaseNotte` | Risolve le azioni notturne nell'ordine corretto |
| `FaseGiorno` | Gestisce il conteggio voti ed elimina il più votato |
| `AssegnaRuoliCasuale` | Assegna i ruoli casualmente in modo proporzionale |
| `Lupo` | Implementa l'attacco notturno e Fame Nera |
| `Veggente` | Implementa la visione e Chiaroveggenza |
| `GuardiadelCorpo` | Implementa la protezione e Riflessi |
| `Crocerossina` | Implementa la visita e Sesto Senso |
| `Medium` | Implementa la visione dei morti e Contatto |
| `Contadino` | Implementa il voto e Leader |

## Interfacce
| Interfaccia | Responsabilità |
|-------------|----------------|
| `Ruolo` | Astrazione comune per tutti i ruoli |
| `AzioneNotte` | Definisce il metodo `eseguiPotere()` |
| `Fase` | Definisce il metodo `elabora()` per le fasi |
| `AssegnaRuoli` | Definisce il metodo `assegna()` per l'assegnazione ruoli |

## Service e Controller
| Classe | Responsabilità |
|--------|----------------|
| `PartitaService` | Fa da ponte tra controller e model, gestisce il DB |
| `PartitaController` | Gestisce gli eventi della UI e li delega al service |
| `GiocatoreRepository` | Salva e carica i profili dei giocatori dal database |

## View
| Classe | Responsabilità |
|--------|----------------|
| `MainApp` | Entry point JavaFX |
| `Launcher` | Entry point Java per compatibilità |
| `MainViewController` | Gestisce la UI e i turni dei giocatori |