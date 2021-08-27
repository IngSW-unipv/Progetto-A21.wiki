# 1. Requisiti funzionali 

 Il programma deve:

 - Gestire la grafica permettendo al giocatore di muovere il paddle, il movimento della pallina e la distruzione dei mattoni;
 - Gestire la configurazione del gioco e le modalità (single/multi/bot-player);
 - Permettere la visualizzazione del punteggio finale;
 - Permette di giocare fino a 4 giocatori real-time online;
 - Permette di giocare con giocatore artificiale.


# 2. Requisiti non funzionali

## 2.1 Requisiti di prodotto
 - Deve avere una grafica user-friendly;
 - Gioco Free To Play;
 - Deve essere il più stabile possibile, evitando bug e perdite di connessione.
 - Nel caso di perdita di connessione con uno o più giocatori la partita deve poter continuare senza problemi 
   per i giocatori ancora attivi;


## 2.2 Requisiti organizzativi
 - Sviluppato in Java;
 - Architettura Client-Server.
 - Architettura MVC

## 3. Requisiti di dominio 
 - Da 1 fino ad un massimo di 4 giocatori possono giocare a Breakout;
 - Un giocatore non può giocare a più di una partita simultaneamente;
 - Il giocatore, nel multiplayer, può essere host o joiner, non entrambi.
