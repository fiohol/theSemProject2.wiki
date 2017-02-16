La libreria di Engine contiene gli elementi per
* Classificare
* Arricchire
* Parsare
* Segmentare
un testo.

La classificazione può avvenire su un intero testo o su una parte di un testo lungo.
Il testo può essere spezzato in Segmenti attraverso il motore di segmentazione opportunamente configurato.
Il testo è estratto da file attraverso il Parser
L'arricchimento permette di incrociare informazioni strutturate con le non strutturate presenti nel testo.

***

## Classification
Il package di classification si compone di classi al supporto della classificazione di un testo attraverso una versione custom del classificatore Bayesiano (e del classificatore KNN) offerti da Apache Lucene.
* **IndexManager**: Classe per la gestione di tutti gli accessi (in scrittura e non solo) all'indice di lucene. L'indice di lucene è utilizzato per classificare e per indicizzare i contenuti dell'istruzione. Il sistema non gestice un solo indice ma gestisce n indici, uno per lingua, memorizzati come sottocartelle nella cartella di struttura.
* **MulticlassEngine**: Motore di classificazione statistico basato su Lucene. Il motore è stato strutturato per ottimizzare i tempi di classificazione. Dato che l'albero di classificazione è gerarchico, tutti i livelli sono istruiti. Il sistema prima prova a classificare sul primo livello, poi se il testo supera la soglia, il sistema prova a classificare sul secondo livello e quindi sul terzo...
* **MyAnalyzer**: Analizzatore sintattico multilingua. E' stato ottenuto mettendo assieme i sorgenti degli analizzatori per lingua presenti in lucene ed adattandoli per utilizzare il MyFilter
* **MyFilter**: Tokenizer filter che esclude parole di lunghezza inferiore a 3 caratteri e i numeri (cose non utili all'indicizzazione ai fini della classificazione)
* **NothingFilter**: Filtro che non fa nulla E' utilizzato dal MyAnalyzer in funzione della lingua. Questo perché unendo in un unico filtro MyFilter i filtri base, con relative stopwords e stemming, di ogni lingua, alcuni filtri, come si può vedere dai sorgenti lucene, hanno un workflow a 3 passi, alcuni a 4 (per l'Italiano ad esempio si tolgono scarti ma si fa uno stemming avanzato, per l'inglese no). Dato che il MyFilter doveva essere uguale per tutti, la soluzione era far fare a tutte le lingue lo stesso numero di passi, implementando un filtro che "non fa nulla" per tutte quelle lingue dove nel passo "x" non era previsto nulla.
* **Tokenizer**: Tokenizzatore di testi utilizzando l'analizzatore sintattico multilingua 
* **TrainableNodeData**: Questo oggetto rappresenta un nodo gerarchico di classificazione con i relativi figli e i classificatori bayesiano e knn. Estende il NodeData presente nella libreria Commons.

***

## Segmentation
Il package contiene tutte le classi per il motore di segmentazione.
Il motore mira ad implementare un sistema di "Sentence Boundary Detection" e, attraverso un insieme di pattern regex di configurazione di spezzare il testo in quelli che definiamo "Segmenti". I Segmenti poi possono essere a loro volta analizzati e da essi può essere estratta informazione strutturata.
La configurazione del SegmentEngine è fatta attraverso l'editor di Modello, presente nell'editor GUI che si trova nel progetto Configurator.
* **SegmentEngine**: Motore di segmentazione.
* **SegmentationResults**: Gestisce i risultati di un processo di segmentazione su un segmento.
* **SegmentationUtils**: Utility per trattare i segmentationResults e renderli visibili
* **SegmentConfiguration**: Gestisce la configurazione di un segmento. In pratica in questo oggetto sono definite le regole su come identificare un tipo di segmento all'interno di un testo. Le regole sono espressioni regolari. 
Un segmento al suo interno può avere sottosegmenti e catture. La definizione è ricorsiva.
* **CaptureConfiguration**: Gestisce la confiugrazione di una cattura di informazione da un testo. Le catture sono pattern di espressioni regolari che possono agire all'interno di un singolo segmento, all'interno di altre catture a livello ricorsivo o in modo globale. Le catture sono tipizzate e possono normalizzare il risultato.
* **CapturePattern**: Questo oggetto rappresenta un pattern di cattura.
* **FormulaConfiguration**: Gestisce la configurazione di una formula. Le formule possono agire sui risultati delle catture al fine di formattarli o di combinare tra loro valori. Le formule possono essere definite a livello globale o a livello di singolo segmento
* **DataProviderConfiguration**: Rappresenta la configurazione di un dataprovider. Un dataprovider è una fonte di informazioni esterna. Si pensi al caso in cui si voglia arricchire il documento con le informazioni di Città, Comune, Regione, una volta individuato il CAP. Il data provider sarà configurato come una sorgente avente i campi CAP, Comune, Regione, Città. A tale configurazione, attraverso il l'editor di Modello, dovrà essere fatta corrispondere una sorgente dati che verrà materializzata all'interno della cartella di indice, anche essa come indice di lucene. Le informazioni di un DataProvider possono poi essere utilizzate per normalizzare campi o per arricchire catture.
* **DataProviderRelationship**: Rappresenta un oggetto che mette in relazione il dataprovider e un segmento dove il dataprovider agisce.

All'interno del package di Segmentation sono presenti due sottopackage che contengono le classi per la gestione della misurazione della durata e del rank.

Questi due KPI si sono resi necessari per gestire i casi in cui a fronte di un documento che contenga l'indicazioni di periodi temporali, si voglia misurare per quanti mesi (o quanti anni) un determinato segmento o elementi presenti in più segmenti, durino.

Il sottopackage GUI contiene invece tutte le classi per rappresentare graficamente (nell'editor di Configurazione) gli elementi di configurazione del motore. Queste classi sono in questo progetto e non nel progetto di configurator perché per ottimizzare i tempi, al momento dell'inizializzazione del sistema o al momento della lettura della configurazione da file, gli oggetti grafici vengono inizializzati contestualmente agli oggetti veri e propri ottimizzando tempo e memoria. Una possibile evoluzione del sistema potrebbe essere quella di spostare questo package nel package del Configurator gestendo tutta la parte di inizializzazione.

***

## Parser
Il Parser è un package di interfacciamento verso il progetto Apache TIKA con il fine di mettere a disposizione API semplici per la conversione in testo di documenti complessi.
* **DocumentParser**: Parser basato su TIKA per estrarre contenuto da documenti
* **SemEmbeddedDocumentsExtractor**: Estrattore di contenuti binari da un documento (immagini, OLE embedded)
* **TesseractOCRConfig**: Configurazione per accedere al Tesseact-OCR
* **TesseractOCRParser**: TesseractOCRParser powered by tesseract-ocr engine (con qualche personalizzazione e bypass)

***

## Enrichment
Il package, formato al momento da una sola classe, permette di definire vari "driver" per leggere formati di sorgenti dati diverse che possono essere utilizzate come dataprovider durante la segmentazione.
Al momento è implementata solo la lettura da file CSV.
* **CSVFileParser**: Impelementa il parsing di un file CSV basato su org.apache.commons.csv

***

## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/engine/)