Il progetto commons mette a disposizione gli oggetti base usati in tutte le altre librerie

La libreria è divisa in quattro package:
- classification che contiene gli oggetti necessari per gestire nodo di classificazione e percorso di classificazione
- segmentation che contiene l'interfaccia per gestire i rank di valutazione
- tagcloud che contiene gli elementi per gestire il tagclouding
- utils che contiene elementi di utilità per tutti gli altri progetti

***

## Classification
il package classification contiene le classi:
* **ClassificationPath**: Identifica il percorso di classificazione di un documento
* **NodeData**: Rappresenta un nodo della struttura di classificazione

***

## Segmentation
* **IRankEvaluator**: Interfaccia per il valutatore dei parametri estratti in un documento

***

## TagCloud
contiene le classi
* **TagClass**: Gestisce una classe che rappresenta una parola nella nuvoletta
* **TagCloudResults**: Gestice i risultati di una operazione di tag cloud

***

## Utils
* **BSonUtils**: Utility per gestire il Document base di MongoDB (ed in generale JSON)
* **CommonUtils**: Utility varie per gestire XML e CSV
* **DateUtils**: Utility per la gestione e il parsing delle date
* **FinalBoolean**: Boolean final per essere utilizzato nei thread
* **Log**: La classe gestisce il logging di piattaforma attraverso Log4J
* **LogGui**: Gestisce il log grafico e il log su Log4J
* **Message**: Gestisce il messaggio di ritorno di un webservice che verrà convertito in JSON
* **ParallelProcessor**: Questa classe gestisce l'esecuzione in parallelo di piu' threads parallelizzabili distribuendoli sui processori del sistema (o su un numero di thread paralleli deciso dall'utente) Per gestire le cose si usa il componente standard Java ExecutorService come dettagliatamente descritto nella documentazione ufficiale Oracle https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ExecutorService.html
* **StringUtils**: Utility per gestire stringhe
* **SystemInfo**: Gestisce le informazioni di sistema

***

## Interning
* **InternPool**: Classe per gestire la versione internizzata di un oggetto Dettaglio dell'esempio implementato si trovano all'indirizzo https://javax0.wordpress.com/2014/03/11/object-interning/

***

## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/commons/)