I segmenti sono aree in cui il documento deve essere diviso. Normalmente identificano zone con contenuti precisi e caratterizzati (gli articoli di una legge, le sezioni di un cv). 

Un documento, in fase di analisi viene diviso in  frasi dette sentenze. 

Il sistema analizza le sentenze sequenzialmente e quando una sentenza soddisfa almeno un pattern di definizione di un segmento, divide il documento creando il segmento. 

All'interno del segmento possono essere attivate le **catture** per estrarre le informazioni. 

Un modello può essere configurato per riconoscere da 1 a n segmenti. 

Un segmento può essere marcato come segmento di default, e può essere ricercato una sola volta in un documento o può essere multiplo e quindi identificato più volte. 

In una legge ad esempio le informazioni di testata (tipo di legge, giorno e mese di emssione) sono normalmente racchiuse in unico segmento, mentre i contenuti (Articoli) si ripetono tante volte quanti sono gli articoli della legge.

Un segmento può essere marcato come un segmento sul cui testo può agire il classificatore bayesiano.

