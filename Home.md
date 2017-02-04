Benvenuti nel wiki di The Sem Project 2, un progetto completamente open source creato con lo scopo di mettere a disposizione un classificatore bayesiano per la classificazione di testi e un sistema di pattern matching per l'estrazione di informazioni strutturate.

Il progetto è composto da cinque distinti elementi:
- **[commons](https://github.com/fiohol/theSemProject2/wiki/Commons)**: oggetti di base ed utilities
- **[engine](https://github.com/fiohol/theSemProject2/wiki/Engine)**: classificatore bayesiano, sistema di sentence boundary detection e pattern matching
- **[configurator] (https://github.com/fiohol/theSemProject2/wiki/Configurator)**: gui per istruire il classificatore bayesiano e definire le regole di segmentazione e pattern matching
- **[server](https://github.com/fiohol/theSemProject2/wiki/Server)**: sistema per esporre i metodi dell'engine come webservices. Permette la delocalizzazione del motore e il suo utilizzo in cloud
- **[client](https://github.com/fiohol/theSemProject2/wiki/Client)**: driver per accedere al server in modo trasparente all'utente, con un uso minimale di librerie in modo da essere integrato in tutti i progetti

Tutte le classi sviluppate nel progetto sono documentate e ampiamente commentate.
Nella cartella target di ogni sottoprogetto si trova la cartella apidocs con il javadoc generato.
## Per partire
Come prima cosa scaricate l'intero progetto.
Se utilizzate Netbeans il progetto è già configurato come 5 progetti indipendenti.
### Commons ed Engine
Come prima cosa compilate il progetto **Commons**. Nessun altro progetto progetto può essere compilato senza Commons.
Quindi compilate **Engine**. A questo punto avete a disposizione un sistema di classificazione e segmentazione di testi.
### Configurator
Perché l'**Engine** possa funzionare correttamente è necessario configurare il sistema. 
La consolle di configurazione è realizzata attraverso il progetto **Configurator**
Attraverso il **Configurator** è possibile generare e manutenere l'**Indice**.
#### Indice
L'indice è una cartella di filesystem dove vengono memorizzate tutte le configurazioni per far funzionare il sistema.
Nella cartelle di indice vengono memorizzati:
- Un indice di lucene per ogni lingua (una cartella per ogni lingua)
- I file dei vocabolari delle stopword
- Il file di configurazione della struttura di classificazione
- Il file di configurazione delle regole di segmentazione
- La cartella dei datasources per l'arricchimento
- La cartella dei backup




 