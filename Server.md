# Server
Il server è suddiviso in due Classi:
- 
-
## `Server`
### Generalità

### `Server(int)`
- Costruttore del Server che prende in ingresso un oggetto di tipo int
### `accept()`
- Metodo per l'accettazione delle connessioni in input 
- Accetta di continuo le connessioni creando per loro dei thread

### `getusUrnames`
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