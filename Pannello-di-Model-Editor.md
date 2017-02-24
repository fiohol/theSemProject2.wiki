Il Model Editor è uno strumento che permette di configurare il sistema di Segmentazione ed estrazione valori attraverso pattern matching.

#Modello
Un modello è un insieme di regole che permettono di segmentare (dividere) un documento ed estrarre informazioni. Le regole sono espresse attraverso espressioni regolari che costituiscono i così detti pattern. Il pattern matching è l'azione di controllo della presenza di un certo pattern all'interno di una stringa di caratteri.
In un modello si trovano:
- Dizionari
- Catture
- Segmenti
- Tabelle
- [Data providers](https://github.com/fiohol/theSemProject2/wiki/Data-providers)

#Dizionario
Il dizionario è una collezione di definizioni. Una definizione è costituita da un nome e da un pattern. Una definizione può essere utilizzata come oggetto atomico nella definizione di altri pattern, rendendo così la definizione dei pattern stessi, ricorsiva.
> Una definizione può essere riferita con la sintassi #nome_definizione. 
Il dizionario è unico per tutto il modello.

#Segmenti
I segmenti sono aree in cui il documento deve essere diviso. Normalmente identificano zone con contenuti precisi e caratterizzati (gli articoli di una legge, le sezioni di un cv). 
Un documento, in fase di analisi viene diviso in  frasi dette sentenze. 
Il sistema analizza le sentenze sequenzialmente e quando una sentenza soddisfa almeno un pattern di definizione di un segmento, divide il documento creando il segmento. 
All'interno del segmento possono essere attivate le **catture** per estrarre le informazioni. 
Un modello può essere configurato per riconoscere da 1 a n segmenti. 
Un segmento può essere marcato come segmento di default, e può essere ricercato una sola volta in un documento o può essere multiplo e quindi identificato più volte. 
In una legge ad esempio le informazioni di testata (tipo di legge, giorno e mese di emssione) sono normalmente racchiuse in unico segmento, mentre i contenuti (Articoli) si ripetono tante volte quanti sono gli articoli della legge.
Un segmento può essere marcato come un segmento sul cui testo può agire il classificatore bayesiano.

#Catture
Le catture sono una collezione di pattern che, in caso di match positivo permettono di estrarre informazioni da una o più sentenze. Quando una cattura viene definita deve essere indicato anche la posizione del sotto-pattern che deve essere estratto. Le catture possono agire a livello di intero testo di segmento oppure a livello di singola sentenza. 
Le catture possono agire anche sul risultato di un'altra cattura, attraverso una definizione gerarchica. 
Una cattura può essere configurata anche per classificare un segmento in un particolare sottoramo di classificazione. 
Il valore estratto da una cattura è tipizzato e può essere normalizzato con valori fissi o attraverso una sintassi propria del componente String Formatter di java. 
>Informazione disponibili all'indirizzo https://docs.oracle.com/javase/7/docs/api/java/util/Formatter.html.

#Tabelle
Ogni tabella, riferibile tramite nome è una lista finita di valori fissi o espressioni regolari che caratterizzano un oggetto. Una tabella può essere costituita, per esempio, un elenco di nomi propri di persona che possono essere utlizzati per individuare il nome scritto in una particolare zona del documento. Avere queste liste, che possono essere caricate anche da file .csv, permette di andare a ricercarcare particolari elementi nel testo, quando questi possono assumere un numero finito e ben identificabili di valori. Come le definizioni del dizionario le tabelle possono essere utilizzate come elemento atomico nella definizione di altri pattern all'interno di segmenti o catture. >Una tabella può essere riferita con la sintassi #nome_tabella .


 