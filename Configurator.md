Il configurator è una GUI java che permette:
* di istruire con esempi il classificatore bayesiano e di gestire gli indici di istruzione in più lingue
* di configurare il motore di segmentazione
* di lavorare direttamente sui file presenti in una o più cartelle locali in modo da poter testare l'efficienza delle configurazioni e poter migliorare la qualità di classificazione dell'indice

***

## Gui
La parte di GUI è completamente generata da Netbeans, editor con cui l'intero progetto è scritto.
Il codice autogenerato non è tra i più belli, non rispetta parttern canonici e per far usare i metodi anche da altre classi in modo da non avere un monolite da 10.000 righe sono stati introdotti metodi e variabili.
* **SemGui**: Gestisce l'interfaccia grafica della tecnologia SEM.
* **ModelEditor**.ModelEditor: Editor del modello di segmentazione (usato da SemGui)
* **SemDocument**: Gestisce l'oggetto documento costruito in memoria a partire da un file.
* **SemConfiguration**: Gestisce il salvataggio su file .ini dei parametri dell'interfaccia grafica (cartella di struttura, soglia, k factor, percorso segments.xml...)
* **ImagePanel**: Pannello per gestire la visualizzazione di una immagine.
* **ExtensionFileFilter**: Gestisce il filtro sul file dialog
* **CapturesCoverage**: Gestisce la rappresentazione grafica del converage delle catture
* **BurnToStorageDialog**: Implementa il dialog con scrollbar da mostrare mentre un file csv impostato come data provider viene indicizzato
* **AutoSuggestor**: Implementa un suggeritore alla digitazione.
* **TagCloudPanel**: Pannello per il tag clouding

***

### Process
Package con utility per parallelizzare i processi e gestire code di alimentazione per processi in parallelo che scrivono una unica coda di risultati.
* **ReadClassifyWrite**: Implementa un processo a doppia coda per gestire la lettura da Excel, la classificazione e la scrittura dei risultati
* **ReadExcelToTable**: Legge un excel e lo carica nella tabella dei files
* **ReadFolderToTable**: Gestisce il caricamento di tutti i documenti contenuti in una cartella di sistema operativo (e dei suoi figli) come righe della tabella files.
* **ReadSegmentWrite**: Impelementa un processo a doppia coda per leggere i documenti, applicare il segmentatore in parallelo e scrivere il risultato
* **SegmentationExcelWriter**: Scrive il risultato della segmentazione su un file excel.

***

### Utils
Package con utility per gestire i progessi legati alla pressione dei vari pulsanti di SemGui.
* **CapturesUtils**: Gestisce tutti gli eventi grafici relativi alle catture
* **ChangedUtils**: Gestisce gli eventi sul pannello dei cambiati
* **DataProvidersUtils**: Gestisce gli eventi su dataprovider e dataprovider relationship
* **DictionaryUtils**: Utility per gestire il dizionario
* **FilesAndSegmentsUtils**: Gestisce gli eventi legate alla tabella dei files e dei segmenti
* **GuiUtils**: Vari metodi gestiti dalla GUI messi a fattor compune
* **LuceneIndexUtils**: Gestione grafica della manutezione dell'indice di lucene
* **PatternsUtils**: Utility per la gestione degli eventi grafici legati ai patterns
* **RankUtils**: Classe che gestisce gli eventi della tabella di definizione del rank
* **SegmentsUtils**: Gestisce gli eventi di segmentazione
* **StopWordsUtils**: Gestisce gli eventi grafici del pannello stopwords
* **TablesUtils**: Gestisce gli eventi grafici sulla tabella

***

## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/configurator/)