Questa sezione elenca alcune soluzioni ai problemi e quesiti che ci siamo trovati ad affrontare durante il processo di progettazione.

# Scelte progettuali
## Il messaggio: input e serializzazione

I messaggi scambiati tra le entità del progetto debbono possedere un formato particolare che sia decifrabile da entrambi i lati e che non mostri falle: utilizzare un formato dove campi e attributi non sono standardizzati, rischia di rivelarsi una scelta fallace. Ho deciso di utilizzare il formato JSON, utilizzato da moltissimi sviluppatori, che conferisce al messaggio un formato flessibile e adatto a cambiamenti.
L’altra scelta disponibile, sarebbe stata l’utilizzo dell’XML, che però è prolisso e non flessibile. Siccome la struttura del Messaggio non è definita e cambia da tipo a tipo (e.g. un messaggio NAME_OK non porta con sé nessun contenuto; al contrario, un messaggio MESSAGE bisogna di un contenuto che è difatti il messaggio da inviare) la scelta migliore è quella di utilizzare un formato JSON.

*Ma quale sintassi viene data ai comandi affinché possano essere correttamente codificati in un formato JSON? E quali sono i campi di quest’ultimo?* Dato che non vi è alcuna regola sulla sintassi dei comandi, giacché si tratta di un artificio che il programmatore crea per facilitare la loro gestione, mi sono permesso di adottare quella che più mi piaceva. 

Prima di spiegare però la struttura del messaggio JSON, è importante definire la struttura dell'input testuale. 

### Il messaggio

| **Prefisso** |                 **Destinario**                |        **Contenuto**       |
|:------------:|:---------------------------------------------:|:--------------------------:|
|       @      | `everyone` oppure l’username di un altro utente | Il contenuto del messaggio |

Esempio di messaggio: 
- **a tutti**: `@everyone Ciao a tutti!`
- **al singolo**: `@marco Ciao marco, come stai?`


### Il comando

| **Prefisso** |   **Nome comando**       |         **Argomenti**         |
|:------------:|:------------------------:|:-----------------------------:|
|       /      | `stop`, `nick`, et.cet.  | Dipendono dal tipo di comando |

Esempi: 
- `/nick marco`
- `/stop`

### Serializzazione

La serializzazione del messaggio viene risolta dalla libreria Jackson, facendo il parsing di un oggetto `Message` che può essere coniugato nei modi che sono stati previo spiegati.

#### Struttura dei messaggi JSON `COMMAND`

`COMMAND` è un tipo di messaggio che descrive il comando, cioè una richiesta da un Client ad un Server per apportare una modifica. Ogni comando deve essere rivolto al Server, ed ogni comando, ha il tipo `COMMAND`. Gli argomenti del comando sono due: il primo è il tipo, il secondo è l’argomento, che è opzionale e non necessario per tutti i comandi (non a caso Disconnessione non ha nessun argomento). 

| **Tipo di comando** | **Command Type**   | **Argomento** |
|:-------------------:|:------------------:|:-------------:|
|     Cambio nome     |   `CHANGE_NAME`    |   Nuovo nome  |
|    Disconnessione   |    `DISCONNECT`    |               |

qualche esempio:
- `{“type”:”COMMAND”, “from”:”A”, “to”:”server”, “args”:[“CHANGE_NAME”, “nikola21”]}`
- `{“type”:”COMMAND”, “from”:”A”, “to”:”server”, “args”:[“DISCONNECT”,]}`

##### Il comando di cambio nome: alcuni dettagli

È importante sottolineare alcune cose sul comando di cambio nome. Innanzitutto, nessun utente può scegliere un nome uguale a `“everyone”` in quanto è riservato all’inoltro di messaggi in broadcast. 
Il server si troverebbe in difficoltà: se un utente si chiama `“everyone”` allora tutti i messaggi inviati a questo saranno inviati in broadcast; oppure, ogni messaggio mandato in broadcast potrebbe essere inviato solamente a lui.
La questione è analoga per la stringa `“server”`: nessun utente può averla come nickname, per le stesse motivazioni di prima: è riservata ad altri scopi.

#### Struttura dei messaggi JSON `MESSAGE`
`MESSAGE` è il tipo di messaggio che serve all’invio di informazioni tra un Client ed un altro. È destinato all’invio del server per lo smistamento, ma deve chiaramente essere inviato al destinatario.
L’argomento è solo uno, ed è il contenuto del messaggio. 

- `{“from”:”A”, “to”:”B”, “type”:”MESSAGE”, “args”:{“Ciao B, come stai?”,}}`

#### Struttura dei messaggi JSON `SERVER_ANN`
`SERVER_ANN` è l’abbreviazione di Server Announcement ed è il Messaggio scambiato unicamente dal Server al Client. Serve a comunicare informazioni, errori, o avvertimenti
da parte del Server ad un utente. Come il `COMMAND`, ha un tipo ed un argomento.

|         **Descrizione**         | **SERVER_ANN Type**   |        **Argomento**        |
|:-------------------------------:|:---------------------:|:---------------------------:|
|      Entra un nuovo utente      |        `JOINED`       |  Username del nuovo utente  |
|   Esce un utente già connesso   |         `LEFT`        | Username dell’utente uscito |
|        Il nome inserito è corretto      |       `NAME_OK`       |                             |
| Il nome inserito non è corretto |     `NAME_NOT_OK`     |                             |
|     L'utente non ha un nome     |      `NEED_NAME`      |                             |
| Lista utenti connessi al server |        `LIST`         | La lista di utenti connessi |

Alcuni esempi di parsing JSON del `SERVER_ANN`:

- `{"type": "SERVER_ANN", "from":"server", "to":"everyone", "args":["JOINED", "Maria"]}`
- `{"type": "SERVER_ANN", "from":"server", "to":"everyone", "args":["LIST", "Maria",  "Efisio"]}`

# Funzionamento del Server e del Thread RequestListener
Il Server come prima cosa attende che un Client si connetta. Una volta connesso il client, viene utilizzata la primitiva di `accept()` - Quella primitiva che si occupa di dedicare
un socket ad ogni Client che richiede la connessione.
In questa maniera si avvia un `RequestListener` per ogni Socket, che legge l'input del Socket e lo gestisce in base al tipo di messaggio letto, esso può essere un comando o un
messaggio indirizzato ad un altro client o in broadcast.
Il `RequestListener` inoltre si occupa di scrivere il messaggio all'output serializzandolo, inoltre salva e stampa la lista di utenti connessi al Server, essa viene inviata dal Server insieme alla richiesta di inserire un nome appena viene creato il Socket per la connessione al Client. 
Il Server esegue vari controlli su ciò che viene scritto dal Client, infatti in caso di errore viene lanciata un'eccezione in base al tipo di errore, queste eccezioni sono gestite
e situate in una cartella nominata `exceptions`, esse vengono scaturite per errori per quanto riguarda l'errore nella digitazione del comando, oppure l'errore per quanto riguarda la digitazione errata del destinatario. Inoltre esse vengono lanciate a causa di errori nella disconnessione, per la necessità che l'utente digiti il nickname e `HandlerException` della quale sono estese tutte le altre eccezioni è quindi un tassello fondamentale per il meccanismo del Server. 
Oltre a gestire gli errori il Server comunica all'utente gli eventi nel Socket salvandosi l'orario e ciò che è accaduto, possono accadere tre avvenimenti: 
`Warning` - in caso ci sia un problema serio
`INFO` - che rappresenta l'informazione di ciò che ha eseguito il Client
`ERROR` - in caso avvenga un errore da sistemare.
# Meccanismi di smistamento dei messaggi
 
Il Server, appena il Client si connette, invia i suoi primi messaggi: un messaggio di richiesta del nome ed un messaggio contenente la lista di utenti connessi.
Questi, come tutti i messaggi inviati da Client e Server, vengono gestiti in base al loro tipo da un metodo chiamato `handle()`. I messaggi per essere inviati vengono prima serializzati sia nel caso del Server che nel caso del Client. Per la lettura invece essi effettuano l'operazione inversa quindi deserializzano i messaggi e ne prendono il contenuto.
Ogni messaggio può essere inviato al Server, ad un altro Client o a tutti i Client connessi. Ciò viene gestito deserializzando il messaggio e controllando il destinatario insieme al tipo di messaggio, per poi controllarne il contenuto.
Quando un messaggio arriva al Server viene eseguito un ciclo per il quale il messaggio viene inviato a chi al mittente e al destinatario: viene inviato anche 
al primo perchè egli non può sapere se il messaggio che ha scritto è corretto. Se invece glielo manda il Server è sicuro che sia corretto e quindi può salvarlo.
# Alcune problematiche

Durante la progettazione abbiamo riscontrato varie problematiche, sia nella gestione del tempo che nella programmazione della nostra chat.
## JavaFx & Lanterna
Una delle maggiori problematiche è stata l'implementazione di `JavaFx` all'interno del progetto: inizialmente pensavamo che fosse semplice ma, 
durante l'implementazione, ci siamo accorti che i nostri casi d'uso non erano adatti al tipo di lavoro che avevamo intenzione di realizzare. La 
nostra poca destrezza con JavaFx non ci ha permesso di rispettare i tempi dettati per la consegna, a causa di ciò abbiamo deciso di provare `Lanterna`: 
una libreria Java che permette di creare delle interfacce testuali.
Purtroppo la community di sviluppo non è particolarmente attiva: abbiamo riscontrato problemi per quanto riguarda la chiusura del terminale. La sua chiusura non chiudeva in realtà il programma, né vi era un metodo che consentisse di gestirlo. Abbiamo scoperto come questa problematica fosse comune nelle [`issues`](https://github.com/mabe02/lanterna/issues/391) del progetto. Come altri utenti abbiamo riportato il nostro problema ma abbiamo constatato che parecchi utenti negli anni non hanno ricevuto risposta.

## Discrepanze con i casi d'uso iniziali
Come primo atto del progetto ci siamo organizzati per la strutturazione della documentazione, difatti ci siamo riuniti per dar vita ad 
un diagramma dei casi d'uso comune.
Con l'implementazione di JavaFx e la successiva di Lanterna, abbiamo denotato una forte discrepanza con i casi d'uso che abbiamo ideato. Infatti il nostro diagramma avrebbe dovuto subire pesanti modifiche ed aggiunte. A causa dei problemi sopracitati abbiamo deciso di attenerci al diagramma iniziale 
abbandonando queste librerie.
E' stato dunque più semplice progettare la nostra chat attenendoci al diagramma comune ideato inizialmente: la nostra preventiva strutturazione della 
documentazione è stata dunque fondamentale per rispettare i tempi dettati.


## Interruzione di un thread mentre è in corso l’acquisizione da tastiera

*Divisione del processo client in due Thread: come chiudere il processo durante l’acquisizione da tastiera da parte di un sottoprocesso?* Documentandomi online, questo problema non ha trovato soluzione in quanto l’acquisizione da tastiera è un processo che avviene a livello del sistema operativo. O meglio esprimendosi, non ha una soluzione se si pretende che la conferma di chiusura debba essere ricevuta dal server.
Se l’utente sta digitando da tastiera, il termine del processo può essere svolto solamente dopo che l’utente ha battuto invio. Una soluzione è questa: il metodo send del client esegue un controllo sull’input da tastiera: se l’utente digita `/stop`, l’esecuzione può fermarsi senza problemi; dopotutto, è il protocollo TCP che si occupa di garantire una avvenuta ricezione del messaggio dal destinatario, per cui il client non ha bisogno di conferme dal server per spegnersi, perché vengono già inviate alla chiusura del Socket.

