**OBIETTIVO DEL PROGETTO:**

L'obiettivo del progetto è quello di **realizzare una chat udp** nella quale più utenti (CLIENT) possono collegarsi contemporaneamente e comunicare liberamente tra loro(come un semplice gruppo di Whatsapp).

**COME VIENE REALIZZATO:**

Tramite l'utilizzo della base del progetto, realizzata dal professore, abbiamo dovuto apportare 3 modifiche al progetto:

- **l'aggiunta del proprio username** da parte dell'utente, una volta che si connette al server.
- **l'aggiunta di un'interfaccia grafica**, che rende il programma più semplice per l'utente ed inoltre migliora la visibilità e la comprensione da parte di esso.
- la creazione di una funzione che permette ad ogni nuovo utente che si connette al server, di **visualizzare gli ultimi 10 messaggi inviati** dai vari client.

**COME FUNZIONA?**

La connessione tra client e server, viene stabilita tramite un socket, ovvero un canale di comunicazione.

**CLIENT:**

Il client è composto da un sistema multi-threading. I due thread in questione, sono:

- **"ReceiveAndPrint"** che ha la funzione di **rimanere in ascolto del server** e che invierà poi i messaggi inviati dai vari client che scrivono.
- **"SendUserInput"** che ha la funzione di **inviare il messaggio scritto dall'utente al server.**

Questi due thread corrispondono a 2 classi.

-**ReceiveFromServerAndPrint** questa classe corrisponde al primo thread, e si occupa di gestire tutti i messaggi che arrivano dal server,tramite la costruzione di un datagramma, riceve i pacchetti inviati dal server, Il thread rimane in ascolto finché non riceverà un pacchetto il quale verrà convertito in stringa e mandato in output.  
-**SendUserInputToServer** questa classe corrisponde al secondo thread e si occupa di prendere il messaggio dell'utente con relativo username(prima modifica), inserire il messaggio e l'username (convertiti in byte) in un buffer e di spedire il tutto al server tramite la creazione di un DatagramPacket. 
Nel **DatagramPacket** verranno indicati l'indirizzo del server, la porta del server, la lunghezza del buffer e il buffer (che contenente il messaggio e l'username). Una volta completata la creazione del DatagramPacket, quest'ultimo viene inviato.

**SERVER:**

All'interno del server, vengono dichiarati un DatagramPacket ("answer") per la creazione di un pacchetto di risposta a tutti i clients ed un buffer per contenere il messaggio ricevuto o da inviare.
Anch'esso ha un singolo thread necessario per stabile la connessione.

Il server ha una classe **"Clients"** che serve per memorizzare l'indirizzo e la porta dei client che si collegano al server. La memorizzazione dei client è necessaria per poter inviare i messaggi ricevuti da un client a tutti gli altri client connessi e viene effettuata tramite l'utilizzo di una **HashMap** che salva l'indirizzo e la porta del client sotto forma di stringa.

Ogni volta che viene ricevuto un pacchetto viene controllato se il client è già memorizzato o meno all'interno della HashMap. Se la **coppia porta e indirizzo** (identificata come "ClientID") non esiste, allora viene aggiunta nella lista.

Quando il server riceve un pacchetto, esso invia il messaggio al suo interno a tutti i client presenti  all'interno della HashMap. Questo permette di simulare quindi, una chat di gruppo(come Whatsapp).

Il server è in grado anche di inviare gli ultimi 10 messaggi della chat ad ogni nuovo client che si aggiunge alla chat(terza modifica da effettuare). Per fare questo, è stato implementata una **LinkedList** in cui vengono salvati gli **ultimi 10 messaggi da inviare al nuovo client che ha effettuato una richiesta di connessione al server.**

Una volta che la lista ha raggiunto i 10 messaggi, **viene rimosso il primo** che è stato inserito e viene aggiunto per ultimo **il nuovo messaggio inviato in chat.**
Se la LinkedList dovesse contenere meno di 10 messaggi, ai nuovi client connessi vengono comunque inviati gli ultimi messaggi salvati.

**INTERFACCIA GRAFICA** (seconda modifica da effettuare):

L'interfaccia è costituita da un menù (avente un sotto menù per inserire l'username e l'IP del Server), una textarea, un textfield e un bottone.
All'utente è richiesta l'immissione dell'indirizzo IP del Server a cui collegarsi e del proprio username per essere identificabile in chat.
A tutti i componenti del JFrame, tranne per la textarea, è stato aggiunto un ActionListener.
La chat fa utilizzo di un thread che è sempre in ascolto e pronto a ricevere messaggi da altri client.

Come avveniva su console, anche tramite GUI, un nuovo client connesso riceve fino a 10 degli ultimi messaggi inviati in chat.

**CLASSI UTILIZZATE NEL PROGETTO:**

-**InetAddress** - classe necessaria per rappresentare un indirizzo IP.

-**DatagramSocket** - classe che permette la creazione di un Socket.

-**Thread** - classe che permette di gestire contemporaneamente più processi.

-**DatagramPacket** - classe che permette la creazione di pacchetti da inviare o ricevere.

-**Scanner** - classe che consente di prendere gli input da tastiera inseriti dagli utenti.

-**HashMap** - Struttura dati che viene utilizzata in questo caso, per salvare la coppia indirizzo IP, Porta di ciascun client connesso.

-**LinkedList** - Struttura dati utilizzata per salvare gli ultimi 10 messaggi della chat.

-**Client** - classe per la gestione semplificata degli indirizzi IP e delle porte dei client. Viene utilizzata per la creazione dei ClientID necessari per spedire i pacchetti a tutti i client connessi e per essere a conoscenza di quali sono i client connessi al server.

    

**TEORIA**:

Alla base della creazione di una chat UDP tra client e server c'è l'utilizzo dei SOCKET. I socket sono un canale di comunicazione che permette di inviare e ricevere dati tra due o più host. Questo è possibile attraverso una coppia (IP,PORTA).

Nel codice per inizializzare i socket e creare un collegamento bisogna usare la classe DatagramSocket()(fornita in automatico da NetBeans).

Nel caso del server, creo un socket e come parametro passo il numero di porta che serve per capire dove va ricevuto il pacchetto. Nel caso del client invece quando creo un socket non gli passo il numero di porta.

Codice per client: DatagramSocket socket = new DatagramSocket(); 

Codice per server: DatagramSocket socket = new DatagramSocket(port);

**UTILIZZO LINKEDLIST**:
ho utilizzato una linkedlist perchè all'interno del metodo della linkedlist, sono definiti altri metodi che sono utili al programmatore per semplificare e velocizzare il processo di programmazione, dato il fatto che non si devono dichiarare ulteriori metodi a mano, ma possono essere utilizzati direttamente.


**UTILIZZO RUNNABLE**:
ho utilizzato l'interfaccia runnable per poter implementare il multi-threading.
All'interno dell'interfaccia runnable, sono definiti altri metodi tra i quali compare il metodo RUN, questo permette la costruzione del thread.
Subito dopo l'implementazione dell'interfaccia , ho instanziato la classe Thread ed ho richiamato il metodo Start (il quale era definito all'interno dell'interfaccia runnable).
Il metodo start, esegue il codice scritto all'interno della classe Run , questo ci permette di eseguire il multi-threading.

**UTILIZZO DELLA SOCKET**:
Il server richiede al sistema operativo la creazione di una socket, passandogli la sua porta(che servirà poi al client per capire dove inviare il pacchetto).
il client d'altro canto, chiede comunque la creazione della socket al sistema operativo, ma non gli passa la porta, dato il fatto che viene poi inviata all'interno del primo pacchetto che poi verrà inviato al server.
Se una socket è già stata assegnata dal sistema operativo, ma viene comunque richiesta da un altro programma, al programma verrà inviata un'eccezione che lo avverte di dover richiedere una porta diversa.

L'indirizzo IP serve per indirizzare il pacchetto al Computer giusto, dato il fatto che l'ip identifica il computer, la porta invece, identifica il programma che poi deve usufruire del pacchetto

**CODICE SERVER:**

DatagramSocket socket = new DatagramSocket(port);

**CODICE PER INVIO PORTA DAL CLIENT:**

userDatagram = new DatagramPacket(buffer, buffer.length, address, UDP_port);

**CODICE DELLE ECCEZIONI:**

throws SocketException, UnknownHostException

**DIFFERENZE TRA TCP ED UDP (SOCKET)**:

Il protocollo UDP permette il trasferimento di dati tra uno o più client ed un server.
Ciò è possibile perché sfrutta i metodi socket e datagram. 
Il metodo socket in questo protocollo apre la connessione tra un client ed un server, e in esso non vi sono memorizzati i dati ne del destinatario ne del mittente.

Mentre nel metodo datagram vi sono memorizzati i dati del pacchetto di messaggi e i dati del destinatario.
Il destinatario, una volta che riceve i dati da qualcuno, conosce già i dati del mittente e questo accade per opera di un'operazione automatica del sistema operativo dello stesso mittente.
Ma questo protocollo è inaffidabile poiché non vi sono presenti dei controlli, ciò significa che non possiamo sapere se i dati verranno persi, duplicati o altro durante il trasferimento.
Il protocollo TCP invece è detto più affidabile del protocollo UDP perché, appunto, è in grado di effettuare dei controlli.
Tra le differenze più sostanziali c'è anche il fatto che esso è in grado di stabilire una connessione con un solo client verso un solo server utilizzando i flussi invece dei datagram .
Il motivo è l'inizializzazione della socket, ovvero, mentre nel UDP i dati del destinatario venivano memorizzati nei datagram nel TCP vengono memorizzati nella socket.
Perciò se si volesse far comunicare più di un client verso un solo server sarebbe necessario creare più socket ma questa operazione non sarebbe comunque in grado di far comunicare tutti i clients contemporaneamente con il server, bensì uno alla volta.




