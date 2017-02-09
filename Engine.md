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

## Classification
Il package di classification si compone di classi al supporto della classificazione di un testo attraverso una versione custom del classificatore Bayesiano (e del classificatore KNN) offerti da Apache Lucene.
* IndexManager: Classe per la gestione di tutti gli accessi (in scrittura e non solo) all'indice di lucene L'indice di lucene è utilizzato per classificare e per indicizzare i contenuti dell'istruzione. Il sistema non gestice un solo indice ma gestisce n indici, uno per lingua, memorizzati come sottocartelle nella cartella di struttura.
* MulticlassEngine: Motore di classificazione statistico basato su Lucene. Il motore è stato strutturato per ottimizzare i tempi di classificazione. Dato che l'albero di classificazione è gerarchico, tutti i livelli sono istruiti. Il sistema prima prova a classificare sul primo livello, poi se il testo supera la soglia, il sistema prova a classificare sul secondo livello e quindi sul terzo...
* MyAnalyzer: Analizzatore sintattico multilingua. E' stato ottenuto mettendo assieme i sorgenti degli analizzatori per lingua presenti in lucene ed adattandoli per utilizzare il MyFilter
* MyFilter: Tokenizer filter che esclude parole di lunghezza inferiore a 3 caratteri e i numeri (cose non utili all'indicizzazione ai fini della classificazione)
* NothingFilter: Filtro che non fa nulla E' utilizzato dal MyAnalyzer in funzione della lingua. Questo perché unendo in un unico filtro MyFilter i filtri base, con relative stopwords e stemming, di ogni lingua, alcuni filtri, come si può vedere dai sorgenti lucene, hanno un workflow a 3 passi, alcuni a 4 (per l'Italiano ad esempio si tolgono scarti ma si fa uno stemming avanzato, per l'inglese no). Dato che il MyFilter doveva essere uguale per tutti, la soluzione era far fare a tutte le lingue lo stesso numero di passi, implementando un filtro che "non fa nulla" per tutte quelle lingue dove nel passo "x" non era previsto nulla.
* Tokenizer: Tokenizzatore di testi utilizzando l'analizzatore sintattico multilingua 
* TrainableNodeData: Questo oggetto rappresenta un nodo gerarchico di classificazione con i relativi figli e i classificatori bayesiano e knn. Estende il NodeData presente nella libreria Commons.


## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/engine/)