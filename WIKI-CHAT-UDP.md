OBIETTIVO DEL PROGETTO:

L'obiettivo del progetto è quello di realizzare una chat udp nella quale più utenti (CLIENT) possono collegarsi contemporaneamente e comunicare liberamente tra loro(come un semplice gruppo di whatsapp).

COME VIENE REALIZZATO:

tramite l'utilizzo della base del progetto, realizzata dal professore, noi abbiamo dovuto apportare 3 modifiche al suddetto progetto,per renderlo utilizzabile come chat con più client.
le varie modifiche effettuate , sono state:
- l'aggiunta del proprio username da parte dell'utente, una volta connesso al server.
- l'aggiunta di un'interfaccia grafica, che rende il programma più semplice per l'utente ed inoltre migliora la visibilità e la comprensione da parte di esso.
- la creazione di una funzione che permette ad ogni nuovo utente che si connette al server di visualizzare gli ultimi 10 messaggi inviati dai vari client .

COME FUNZIONA?

La connessione tra client e server, viene stabilita tramite un socket, ovvero un canale di comunicazione.

CLIENT:

il client è composto da un sistema multi-threading, ovvero più thread che lavorano 