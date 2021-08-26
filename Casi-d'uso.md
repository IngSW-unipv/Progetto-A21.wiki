# CD1: SINGLE PLAYER

- Portata: gioco Breakout;

- Livello: obiettivo giocatore;

- Attore primario: player.

- Stakeholders e interessi:
 Player: vuole giocare all'applicazione.

- Scenario principale di successo:
    1. Il player sceglie la modalità (single/multi-player oppure bot-player);
    2. Il player avvia la partita;
    3. Quando la partita finisce il player osserva il suo punteggio e può:
       3a. Iniziare una nuova partita,
       3b. Tornare al menu.

- Requisiti speciali:
    1. tutti i giocatori necessitano di una tastiera e mouse.


# CD2: MULTI-PLAYER
- Portata: gioco Breakout

- Livello: Obiettivo giocatori

- Attore primario: Players

- Stakeholders e interessi:
    1. Host Player: crea una stanza che può ospitare Guest Player,
    2. Guest Player: accede ad una stanza per giocare con altri player.

- Scenario principale di successo:
    1. L'host player apre il gioco,
    2. L'host avvia una sessione di gioco in multiplayer,
    3. L'host sceglie il numero di giocatori,
    4. L'host aspetta l'unione di altri player alla stanza di gioco,
    5. L'host avvia la partita
    6. Al termine della partita:
       6a. I player visualizzano il punteggio totale della squadra,
       6b. I player tornano alla stanza di gioco,
    7. I player possono avviare una nuova partita oppure uscire dalla modalità multiplayer.

- Requisiti speciali:
    1. requisiti single-player; 
    2. connessione di rete.

# CD3: BOT-PLAYER 
Tutte le informazioni scritte nel CD1: SINGLE-PLAYER, valgono anche in questo Caso d'uso (CD3).

Scenario principale di successo:
 Il giocatore dopo aver avviato il gioco gioca con un bot (AI) che aiuta il player a vincere il game.

 NB: il bot non è un NEMICO ma un alleato, quindi il punteggio totale mostrato sia in caso di sconfitta
     o vittoria è il punteggio  complessivo ottenuto da entrambi i giocatori. 

 