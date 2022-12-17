# Server
Il server è suddiviso in quattro Classi:
- Server
- RequestListener
- Handler
- HandlerException
## `Server`
### Generalità

### `Server(int)`
- Costruttore del Server che prende in ingresso un oggetto di tipo int
### `accept()`
- Metodo per l'accettazione delle connessioni in input 
- Accetta di continuo le connessioni creando per loro dei thread

### `getusUrnames()`
- Metodo che ritorna la lista di username dei Client connessi con username validato
- Aggiunge alla lista tutti gli username convalidati

## `RequestListener`
### Generalità



### `RequestListener(Server,Socket)`
### `run()`
- Metodo che gestisce la comunicazione tra Client e Server
- Inizialmente richiede l'username al Client appena connesso
- Ascolta i messaggi ricevuti dal Client e li invia deserializzati al metodo handle()

### `handle()`
- Metodo che gestisce il messaggio ricevuto in base ad esso
- Controlla il tipo di messaggio e in caso il destinatario

### `sendList()`
- Metodo che invia al Client la lista degli utenti connessi 


### `send()`
- Metodo adibito all'invio del messaggio al Client

### `isAllowedToRun()`

### `setAllowedToRun(boolean)`

## `Handler`
### Generalità
- Contiene tutti i metodi necessari per l'inoltro e la gestione dei messaggi
- I metodi vengono richiamati dalla Classe RequestListener

### `handleMessage(Message)`
- Metodo che controlla la validità del destinatario ed invia un messaggio in base alla validazione
- Il messaggio inviato è un'eccezione di tipo HandlerException e viene inviato in caso l'username non sia validato

### `handleCommand(Message)`
- Metodo che gestisce un comando e lo invia in caso sia valido
- In caso il comando non sia valido stampa un messaggio di eccezione di tipo HandlerException


## `HandlerException`
### Generalità
- Estende la classe Exception
- Viene utilizzata dalla classe Handler per inviare un messaggio di eccezione nei suoi metodi

## `Cartella Log`
### Generalità
La cartella log è una cartella contenente due classi adibite alla gestione del registro del server

### `LogType.java`
- 
-
