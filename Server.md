Il server permette di esporre come webservice le funzionalità dell'engine.
Di fatto costituisce uno strato on-top dell'engine.
E' separato dal sistema per evitare che il configuratore, che necessita comunque dell'engine, non debba portare con se tutto lo strato di comunicazione non necessario in un utilizzo stand-alone

Il server è un progetto Bootstrap che permette anche la configurazione di uno o più motori che puntano ad indici di classificazione diversi.

Compilato come un unico war può essere deployato su un Tomcat 8 ed è autoconsistente.
Le configurazioni vengono salvate dentro WEB-INF in un file XML.

Il server può gestire più indici (ovvero più engine). Si tratta quindi di un servizio multi-istanza.
Le istanze possono essere configurate dalla consolle di amministrazione

Ogni interrogazione tramite webservice deve riportare come parametro il nome dell'istanza di riferimento

Una volta attivo il server sarà raggiungibile in due modi:
* Consolle di configurazione all'indirizzo http://server/ (o meglio http://server/controller/administration)
* Webservices all'indirizzo http://server/SemService e quindi WSDL all'indirizzo http://server/SemService?WSDL

***

## SemServer
* **SemServer**: openSemServer. Interfaccia l'engine e ne esporta i metodi
* **SemServerConfiguration**: Gestisce i server attivi nel sistema
* **SemServerController**: Controller bootstrap per la gestione dell'interfaccia di configurazione
* **SemServerInit**: Sistema di inizializzazione del server, leggendo il file di configurazione, e lo shutdown chiudendo tutti gli indici di Lucene. 
* **SemServerLog**: Gestione del log del server, con log diretto sul Log commons e sul log del contesto servlet
* **SemServerLoginBean**: Elemento di login a sistema
* **SemServerPwdBean**: Bean per la gestione del cambio password
* **SemService**: Interfaccia Webservice di openSemServer, interfaccia SemServer e ne espone i metodi come WebServices. Tutti i metodi di processing sono stati pensati per lavorare su Testo piano, Stream binario, File condiviso. In questo caso client e server devono essere sullo stesso server o devono condividere con lo stesso nome il percorso per arrivare al file. I metodi esposti via webservice sono descritti nel [javadoc](https://fiohol.github.io/theSemProject2-apidocs/server/org/thesemproject/server/SemService.html) della classe SemService 

***

## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/server/)