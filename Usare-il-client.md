Se avete scelto di utilizzare il server per poter usufruire dei servizi del motore, quello che dovrete integrare nella vostra applicazione è semplicemente il client per accedere ai servizi del server.
Il progetto del Client è stato studiato per permettere agli sviluppatori di utilizzare il un Server remoto come se si trattasse di integrare una libreria locale, senza occuparsi di gestire strutture XML complesse.

Il client è stato pensato come un "driver" da installare in applicazione e da utilizzare. Il numero di librerie a corredo è minimo. Necessita naturalmente del progetto Commons.

## Prerequisiti
I prerequisiti per far funzionare il sistema sono
* Commons compilato
* Engine compilato
* Server compilato e correttamente deployato su Tomcat
* Almeno un ambiente sul server attivo
* Client compilato ed integrato nel proprio progetto

## Istanziare il client
Come prima cosa è necessario istanziare il client nella propria applicazione. Questa è una operazione che si può fare  una volta per tutte durante il ciclo di vita del software. 
Per istanziare il client è necessario conoscere URL e porta su cui il server gira. Non serve specificare nessun protocollo. Può essere utilizzato sia il nome che l'indirizzo IP.

`SemClientService scs = new SemClientService("localhost:8084");`

Per ottenere la lista di "istanze" che sono attive sul server la chiamata è

`String[] servers = scs.getServers();`

Il nome del "server" ovvero dell'istanza deve essere sempre utilizzato come parametro quando si chiedono servizi al server.
