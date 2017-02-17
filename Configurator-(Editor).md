Il configurator è l'editor grafico per configurare il motore di classificazione e di segmentazione.
L'editor permette infatti di:
- Gestire gli indici di classificazione del classificatore Lucene
- Gestire il file di configurazione del segmentatore
- Gestire le configurazioni dei datasource di arricchimento

L'editor agisce anche da "vestito grafico" del motore. Questo permette di utilizzare l'editor come strumento Client per utilizzare il motore per scopi molto limitati.

Il sorgente dell'editor può essere molto utile per chi intenda integrare direttamente il motore nel suo sistema perché fornisce una serie interessante di esempi di utilizzo funzionante.
# Prerequisiti
I prerequisiti per utilizzare l'editor sono:
- Commons compilato
- Engine compilato
- Configurator compilato

La compilazione del Configurator da luogo ad un jar che ricerca tutte le sue dipendenze nella sottocartella .\lib.
L'editor può essere fatto partire semplicemente cliccando due volte sul jar generato.
Per usi intensivi si consiglia di creare un piccolo script di start al fine di aumentare la memoria heap a disposizione dell'applicazione.
```
java -Xmx6G -Xms6G -XX:+UseCompressedOops -jar openSem-configurator-1.0.jar
```
# La struttura del Configurator Editor
Il configurator è contemporanamente un tool di:
- Uno strumento di configurazione del motore di classificazione
- Uno strumento di configurazione del motore di segmentazione
- Uno strumento di lavoro
- Uno strumento di test e demo

Queste tre aree vengono ritrovate in tutte le funzionalità messe a disposizione dell'editor.

