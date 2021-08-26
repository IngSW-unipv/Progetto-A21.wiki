L'architettura è stata predisposta seguendo i principi del Model-View-Controller che permette una migliore separazione delle competenze.
Mentre per il multiplayer, ovvero la modalità che permette di giocare online con altri utenti, è basata su un approccio client-server secondo lo schema allegato.

### MODEL

Il modello è diviso in 3 modalità: 
1. single player
2. single player bot mode
3. multiplayer ONLINE

le prime due fanno riferimento ad un gestore di gioco offline (Screen) che detiene tutte le informazioni sulla partita corrente, gestisce la sconfitta e la perdita e mantiene il punteggio globale di partita. 

Per la modalità multiplayer invece è necessario che i singoli player si registrino dal server diventando così client effettivi. Una volta che la connessione è stata stabilita e dopo di che tutti i client sono entrati nella lobby, la partita inizia. La gestione della logica del gioco è affidata al server che invia continuamente tutti i dati della partita al client che grazie al gestore del multiplayer (MultiplayerScreen) li elabora permettendo alla view poi di disegnarli. 

## VIEW

In questo progetto esistono 2 approcci di rappresentazione delle informazioni agli utenti. 
Il primo fa riferimento alla rappresentazione dei vari menu (JPanel); prende in considerazione componenti statiche con cui l'iterazione da parte dell'utente è utile al fine della configurazione della partita. 
Il secondo modello invece prende in considerazione il render di tutti gli oggetti grafici variabili (ScreenItem) che vengono disegnati 
dalla classe Drawer controllata dal gestore del gioco (Screen). 

## CONTROLLER
La gestione dell'interfaccia riguardo i menu viene gestita grazie al controller (BreakoutGame) che, seguendo il pattern controller, fa da mediatore tra l'interfaccia e i gestori del gioco. Mentre la gestione della grafica durante una partita viene effettuata dal gestore del gioco passando i vari oggetti da disegnare al Drawer.



# CLIENT - SERVER SCHEMA

![nb](https://cdn.discordapp.com/attachments/880214894337720341/880220482908069898/ARCHITETTURA-CLIENT-SERVER.png)
