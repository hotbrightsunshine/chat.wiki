I casi d’uso descrivono dettagliatamente cosa il sistema informatico deve essere in grado di fare. Siccome il progetto è composto da due parti, i casi d’uso sono stati divisi per client e server. Naturalmente, ad una azione del client, dovrà corrisponderne una del server, giacché sono interdipendenti. Vengono mostrati di seguito i diagrammi dei casi d’uso con le relative tabelle descrittive.

### Diagramma dei casi d'uso del Client
![caso_uso_client](https://user-images.githubusercontent.com/99255376/202919115-31861f2b-0763-45cb-a195-f47bf149dfee.png)

### Tabelle casi d'uso del Client

Vengono elencate di seguito le tabelle dei vari casi d'uso del **Client**.

| **Caso d'uso**           | Si connette al server                                                                                  |
|--------------------------|--------------------------------------------------------------------------------------------------------|
| **Attori**               | Client                                                                                                 |
| **Precondizioni**        |                                                                                                        |
| **Scenario principale**  | Il client si connette al server tramite Socket TCP ad un server.                                       |
| **Scenario alternativo** | Il client non riesce a connettersi.                                                                    |
| **Postcondizioni**       | Il client possiede una Socket il cui canale di trasferimento dati consente lo scambio di informazioni. |



| **Caso d'uso**           | Inserisce il suo username                                                                                                        |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Client,Server                                                                                                                    |
| **Precondizioni**        | Il client deve essere connesso al server.                                                                                        |
| **Scenario principale**  | Il client invia un comando al server per impostare un nome a scelta dell’utente.                                                 |
| **Scenario alternativo** | Il client non riesce ad inserire un nuovo nome perché il nome scelto è gia in possesso di un altro utente.                       |
| **Postcondizioni**       | Il client possiede un username, lo ha comunicato al Server: gli ha dato conferma positiva: Può comunicare ed inviare i messaggi. |


| **Caso d'uso**           | Invia un messaggio                                                                                                                                                                                     |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Client,Server                                                                                                                                                                                          |
| **Precondizioni**        | Il client ha stabilito una connessione con il server e possiede un username validato da questi.                                                                                                        |
| **Scenario principale**  | Il client invia un messaggio al server indicandone il destinatario, il tipo, e il contenuto.                                                                                                           |
| **Scenario alternativo** | Il client non riesce ad inviare un messaggio perché il destinatario indicato non è presente nella lista degli utenti connessi del server.                                                              |
| **Postcondizioni**       | Il client ha inviato un messaggio ad il destinatario inoltrandolo al server, e non ha ricevuto messaggi di errore.L’utente visualizza il suo messaggio nello storico dei messaggi ricevuti ed inviati. |


| **Caso d'uso**           | Invia un messaggio di broadcast                                                                                                                                          |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Client,Server                                                                                                                                                            |
| **Precondizioni**        | Il client ha stabilito una connessione con il server e possiede un username validato da questi.                                                                          |
| **Scenario principale**  | Il client invia un messaggio al server indicandone il destinatario di broadcast, il tipo, e il contenuto.                                                                |
| **Scenario alternativo** | Il client non riesce ad inviare il messaggio perché non è stato validato correttamente: il suo formato non è riconosciuto dal programma, l’utente ha commesso un errore. |
| **Postcondizioni**       | Il client ha inviato un messaggio ai client inoltrandolo al server.                                                                                                      |



| **Caso d'uso**           | Invia un comando                                                                                                       |
|--------------------------|------------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Client,Server                                                                                                          |
| **Precondizioni**        | Il client ha stabilito una connessione con il server e possiede un username validato da questi.                        |
| **Scenario principale**  | Il client invia un messaggio di tipo comando, indicando nel contenuto gli eventuali argomenti, destinandolo al server. |
| **Scenario alternativo** | Il client riceve un messaggio di errore dal server perché il comando inviato non è stato riconosciuto.                 |
| **Postcondizioni**       | Le modifiche richieste dal comando sono soddisfatte.                                                                   |



### Diagramma dei casi d'uso del Server
![caso_uso_server](https://user-images.githubusercontent.com/99255376/202919163-ee3cc1f0-831f-4c8f-a97c-6cf314e0f367.png)

### Tabelle casi d'uso del Server

Vengono elencate di seguito le tabelle dei vari casi d'uso del **Server**.

| **Caso d'uso**           | Accetta le connessioni                                                                                                                                                        |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Server                                                                                                                                                                        |
| **Precondizioni**        |                                                                                                                                                                               |
| **Scenario principale**  | Ogni volta che un client prova a connettersi, il server crea un Thread per gestirlo.                                                                                          |
| **Scenario alternativo** |                                                                                                                                                                               |
| **Postcondizioni**       | Il server possiede un Thread che gestisce la nuova connessione. Questo è memorizzato all’interno di una lista, assieme all’indirizzo IP del client e l’username assegnatogli. |


| **Caso d'uso**           | Associa ad ogni utente un nickname                                                                                                                                                      |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Server                                                                                                                                                                                  |
| **Precondizioni**        | L’utente in questione è connesso al server ed è memorizzato in una lista. Il server ha ricevuto dal client un comando di cambio nome con allegato il nuovo nome che l’utente desidera.  |
| **Scenario principale**  | Il server controlla se il nome utente è disponibile e lo assegna al client.                                                                                                             |
| **Scenario alternativo** | Il nome utente non è disponibile, e invia al client un messaggio di errore.                                                                                                             |
| **Postcondizioni**       | Il nuovo nome scelto dall’utente è alla fine assegnato.                                                                                                                                 |


| **Caso d'uso**           | Riceve i messaggi dal client e li invia al proprio destinatario                                                                                   |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Server                                                                                                                |
| **Precondizioni**        | Il server riceve un messaggio di tipo messaggio con un destinatario valido, presente nella lista dei client connessi. |
| **Scenario principale**  | Il server inoltra al destinatario il messaggio.                                                                       |
| **Scenario alternativo** | Il server non riconosce l’username, e invia un messaggio di errore.                                                   |
| **Postcondizioni**       | Il messaggio è stato spedito al destinatario.                                                                         |


| **Caso d'uso**           | Riceve i comandi dal client e li interpreta                                                       |
|--------------------------|---------------------------------------------------------------------------------------------------|
| **Attori**               | Server                                                                                            |
| **Precondizioni**        | Il server riceve un messaggio di tipo comando che riconosce.                                      |
| **Scenario principale**  | Dipendentemente da ciò che è disposto dal comando, il server gestisce la richiesta.               |
| **Scenario alternativo** | Il server non riconosce il comando e invia un messaggio di errore.                                |
| **Postcondizioni**       | Ciò richiesto dal comando viene eseguito correttamente; le modifiche sono apportate con successo. |


| **Caso d'uso**           | Comunica l’entrata e l’uscita di un utente da il “gruppo”                                                                                      |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Attori**               | Server                                                                                                                                         |
| **Precondizioni**        | Il server riconosce un cambiamento nella lista degli utenti, oppure, il server ha ricevuto un comando di disconnessione da parte di un client. |
| **Scenario principale**  | Comunica a tutti gli utenti dell’avvenuta disconnesione o connessione di un utente al gruppo di utenti connessi.                               |
| **Scenario alternativo** |                                                                                                                                                |
| **Postcondizioni**       | Viene inviato un messaggio consono al tipo di interazione (uscita o entrata) a tutti gli utenti della chat.                                    |
