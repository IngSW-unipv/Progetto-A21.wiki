## VERIFICA

Durante tutta la durata del progetto sono stati effettuati test visivi sia su singole classi che su sottosistemi per verificare il corretto funzionamento e i risultati attesi, ogni programmatore ha eseguito test funzionali e visivi per assicurarsi che ogni singola unità di sviluppo assolva le sue funzioni seguendo i requisiti.

E' stato utilizzato un Framework di Java (JUnit) per eseguire test di unità con input specifici.

In particolare sono state create 2 classi di test che seguono il framework:

# Classe di test 

## BreakoutGameTest

Nome classe: BreakoutGameTest

Questo test si riferisce alla creazione di una lobby in modalità multiplayer. Permette di controllare se il numero di giocatori mancanti viene aggiornato in maniera corretta passando dal controllore di gioco, ovvero BreakoutGame. 

Prima di iniziare il test, (@Before) viene inizializzato il controller e viene creato il pannello dedicato alla lobby. 
Il test inizia decrementando una variabile (i) che simula il numero di giocatori mancanti. 

i = 3 ... 2 ... 1

Il test ha successo se il controllore inoltra correttamente l'aggiornamento dei giocatori mancanti all'interfaccia grafica che deve essere aggiornata in maniera corretta.

Il test fallisce se il numero di giocatori mancanti al termine del test è diverso da 1, in quando significa che gli aggiornamenti non arrivano a destinazione in maniera corretta.


assertTrue("SUCCESS", (p.getnMissingPlayer() == 1));



## ScoreAdvisorTest

Questa classe ha lo scopo di testare la gestione del punteggio in single player. 
In pratica il punteggio è dinamico e varia sia in base al numero di brick distrutti ed al tempo impiegato per vincere.
Più tempo trascorre più il punteggio viene ridotto. 

Il test è stato eseguito quanto segue:

Inizializzazione partita con start dello ScoreAdvisor, così che incominci a contare il tempo trascorso dall'inizio della partita.
Viene sospeso il thread per 60 secondi (durata ipotetica partita) e poi viene richiamato il punteggio totale di partita.
Se il punteggio è uguale a quello di partenza allora il test fallisce in quanto deve essere inferiore se è trascorso del tempo.





