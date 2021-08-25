il progetto Breakout è sviluppato tramite un architettura Client-Server.

((*Server*))
Nel lato Server la nostra architettura è progettata tramite una logica MVC (Model-View-Controller), ovvero:
 
((*Model*))
 inserire le classi che descrivono il model (classi che implementano THREAD lato server)

((*View*))
 La classe Screen si occupa di disegnare sullo schermo tutti i componenti e li tiene aggiornati.
 Nella gestione della presentazione dei dati all' utente fa parte anche tutto il package 'GUI.menu.Graphics'

Controller


https://cdn.discordapp.com/attachments/880214894337720341/880220482908069898/ARCHITETTURA-CLIENT-SERVER.png