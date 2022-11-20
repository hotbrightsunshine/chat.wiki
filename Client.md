# Client
Il client è suddiviso in due Thread:
- Uno per la **lettura da tastiera** e l'invio di comandi/messaggi al server (**`Client.java`**)
- Uno per la **lettura dal canale di socket** e la gestione dei messaggi dal server (**`ReplyListener.java`**)

## `Client.java`
### Generalità 
- Si connette al server
- Ha un ciclo che consente la lettura continua da tastiera (verrà sostituito e modificato all'implementazione di JavaFX)
- Valida i messaggi scritti dall'utente (String -> Pojo)
- Parsa il Pojo Message in una stringa JSON
- Spedisce il messaggio validato JSON sul canale di Output del Socket
- Ha un metodo per arrestare l'esecuzione
### Metodi utilizzati

#### `Client(Address, Port)`
- Costruttore che avvia in automatico la connessione
- Deve inizializzare le *stream* del socket

#### `send(Message)`
- Metodo che serializza il messaggio e lo invia al Server

### `keyboardlistener(Scanner)`
- Metodo che legge da tastiera e lo salva in uno attributo di tipo String
- Richiama il metodo validate() della classe Message per validare il messaggio
- In caso sia valido il messaggio invia il messaggio con il metodo send() altrimenti stampa a schermo un errore

### `stop()`
-Metodo adibito alla chiusura della connessione