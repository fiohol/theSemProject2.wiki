Il configurator è l'editor grafico per configurare il motore di classificazione e di segmentazione.
L'editor permette infatti di configurare e gestire:
- gli indici di classificazione del classificatore Apache Lucene
- il file di configurazione del segmentatore
- le configurazioni dei datasource di arricchimento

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

Tutte le funzionalità messe a disposizione dell'editor sono state pensate per gestire queste aree.

Le varie funzionalità sono nate in tempi diversi, con scopi diversi.
Fin dall'inizio si è pensato allo strumento come ad uno strumento di test per testare la qualità della classificazione bayesiana a partire da un indice di esempi, attraverso il motore di Apache Lucene. Lo strumento si è evoluto nel tempo integrando varie estensioni con lo scopo di dare massima copertura a tutte le funzionalità.

# Avvio dell'applicazione
All'avvio dell'applicazione appare quella che è la consolle di lavoro che permette di gestire documenti da segmentare e classificare.

## Inserimento della configurazione
La prima cosa da fare è inserire la configurazione
