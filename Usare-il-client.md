Se avete scelto di utilizzare il server per poter usufruire dei servizi del motore, quello che dovrete integrare nella vostra applicazione è semplicemente il client per accedere ai servizi del server.
Il progetto del Client è stato studiato per permettere agli sviluppatori di utilizzare il un Server remoto come se si trattasse di integrare una libreria locale, senza occuparsi di gestire strutture XML complesse.

Il client è stato pensato come un "driver" da installare in applicazione e da utilizzare. Il numero di librerie a corredo è minimo. Necessita naturalmente del progetto Commons.

## Prerequisiti
I prerequisiti per far funzionare il sistema sono
* Commons compilato
* Engine compilato
* Server compilato e correttamente deployato su Tomcat
* Almento un ambiente sul server attivo
* Client compilato ed integrato nel proprio progetto

## Instanziare il client
Come prima cosa è necessario istanziare il client nella propria applicazione. Questa è una operazione che si può fare 