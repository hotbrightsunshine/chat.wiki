Il progetto ha subito diversi cambiamenti durante la fase di sviluppo, alcuni dei quali hanno rallentato e impedito il processo di sviluppo. 

Inizialmente, al contrario di quanto stabilito nei primi documenti, si era considerato di implementare le librerie di JavaFX per creare una interfaccia grafica piacevole e user-friendly.

Successivamente però, è stata implementata una interfaccia testuale. Quindi, mentre l'inizio dello sviluppo e l'adattamento di una interfaccia grafica avessero impiegato più di due settimane -- senza ottenere una grafica funzionante --, l'ultima parte dello sviluppo, più sintetica e semplice, ha occupato solamente una settimana.

Di seguito sono inserite alcune generalità sulla versione più recente del codice.

# Tecnologie utilizzate

Per la finalizzazione del progetto, sono state utilizzate alcune tecnologie rilevanti:

- **Socket TCP** – Un’astrazione che si basa sul protocollo di trasporto TCP della pila ISO–OSI, e rappresenta la connessione e il suo relativo canale dati tra due end point.
- **Jackson** - Un parser POJO - JSON.
- **Maven** – Un gestore di dipendenze, o build tool, per progetti Java.

Di supporto, sono state utilizzate altre tecnologie native, come la programmazione concorrente, realizzata la classe **Thread** di Java.

Queste sono implementate dalle librerie native di Java. Lo sviluppo sarà realizzato con il Java Development Kit alla versione 17 LTS, distribuito da OpenJDK.

Quanto agli ambienti di sviluppo, aspetto meno rilevante, sono stati utilizzati i software [Visual Studio Code](https://code.visualstudio.com/), la sua alternativa FOSS e Telemetry-free [Codium](https://github.com/VSCodium/vscodium) e il potente [IntelliJ IDEA Community](https://www.jetbrains.com/idea/) di supporto per il refactoring.

# Definizioni preliminari

Prima di procedere con la spiegazione del progetto, è opportuno definire alcuni termini usati nella relazione:

- **Client**: Il programma che invia i messaggi o comandi al server, ed agisce per conto dell’utente.
- **Server**: Il programma che smista i messaggi in arrivo dal client, o interpreta i comandi del client. È autonomo e non necessita di input da parte dell'utente.
- **Messaggio**: È una stringa di testo, allegata con il nome utente del destinatario, pensato all’inoltro al server.
- **Comando**: È un messaggio che non contiene destinatari, ed è pensato per ordinare al server un’azione. E.g. un comando di cambio nome, che serve per chiedere al server di cambiare il nome dell'utente.
- **Username** o **nickname**: Una stringa di testo univoca utilizzata per identificare un client. È associato ad un indirizzo IP, e di conseguenza, ad un Socket TCP.
- **Utente**: Utilizzatore del sistema Client.
