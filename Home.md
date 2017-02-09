Benvenuti nel wiki di The Sem Project 2, un progetto completamente open source creato con lo scopo di mettere a disposizione un classificatore bayesiano per la classificazione di testi e un sistema di pattern matching per l'estrazione di informazioni strutturate.

Il progetto è composto da cinque distinti elementi:
- **[commons](https://github.com/fiohol/theSemProject2/wiki/Commons)**: oggetti di base ed utilities. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/commons/)
- **[engine](https://github.com/fiohol/theSemProject2/wiki/Engine)**: classificatore bayesiano, sistema di sentence boundary detection e pattern matching. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/engine/)
- **[configurator] (https://github.com/fiohol/theSemProject2/wiki/Configurator)**: gui per istruire il classificatore bayesiano e definire le regole di segmentazione e pattern matching [apidocs](https://fiohol.github.io/theSemProject2-apidocs/configurator/)
- **[server](https://github.com/fiohol/theSemProject2/wiki/Server)**: sistema per esporre i metodi dell'engine come webservices. Permette la delocalizzazione del motore e il suo utilizzo in cloud. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/server/)
- **[client](https://github.com/fiohol/theSemProject2/wiki/Client)**: driver per accedere al server in modo trasparente all'utente, con un uso minimale di librerie in modo da essere integrato in tutti i progetti. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/client/)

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
Quando compilate, il progetto genera nella cartella target il jar di progetto e tutte le librerie necessarie nella sottocartella \lib. Il jar è già configurato per far partire il configuratore.
E' tuttavia consigliabile generare uno script di startup per assegnare al sistema una memoria minima di 3GB.
### Server
Il server fa per voi se integrare l'**Engine** nella vostra applicazione diventa impossibile a causa di una compatibilità di librerie o, meglio, se volete avere un'architettura applicativa basata su servizi.
Compilatelo, si genererà automaticamente il .war che potete pubblicare su un semplice Tomcat 
### Client
Il client è una libreria minimale che potete integrare nella vostra applicazione per accedere al server in modo del tutto trasparente. Compilatelo e poi integratelo nella vostra applicazione.
### Indice
L'indice è una cartella di filesystem dove vengono memorizzate tutte le configurazioni per far funzionare il sistema.
Nella cartelle di indice vengono memorizzati:
- Un indice di lucene per ogni lingua (una cartella per ogni lingua)
- I file dei vocabolari delle stopword
- Il file di configurazione della struttura di classificazione
- Il file di configurazione delle regole di segmentazione
- La cartella dei datasources per l'arricchimento
- La cartella dei backup

### OCR
Il sistema utilizza Apache TIKA per trasformare documenti in testo.
Il sistema di riconoscimento testo da documenti risultati da una scansione è il software Tesseract-OCR
In fase di configurazione (sia del server che del configurator) viene richiesta la cartella dove Tesseract-OCR salva i file dopo aver fatto la conversione.

La versione di Tessart-OCR è disponbilile nel repository https://github.com/tesseract-ocr/tesseract
Nel sito di progetto si rimanda anche alla versione scaricabile per Windows.
 