Il Model Editor è uno strumento che permette di configurare il sistema di Segmentazione ed estrazione valori attraverso pattern matching.

#Modello
Un modello è un insieme di regole che permettono di segmentare (dividere) un documento ed estrarre informazioni. Le regole sono espresse attraverso espressioni regolari che costituiscono i così detti pattern. Il pattern matching è l'azione di controllo della presenza di un certo pattern all'interno di una stringa di caratteri.
In un modello si trovano:
- Dizionari
- Catture
- Segmenti
- Tabelle
- Data providers 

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

#Data providers
Un dataprovider è una sorgente dati che può essere utilizzata per:
- arricchire
- normalizzare
- estrarre informazioni
Un dataprovider può essere istanziato una volta ed essere utilizzato tante volte quanto l'utente desideri. E' sufficiente definire la **Relazione** del dataprovider con il modello.

>La sorgente di un data provider è costituito da un file CSV. Il dataprovider viene poi materializzato all'interno della cartella dell'indice sottoforma di indice di Lucene.

##Menu Data Providers
Cliccando con il tasto destro del mouse sulla voce dell'albero del modello **Data providers** si apre il menu contestualizzato con la voce:
- ![](plug.png) **Aggingi provider**: Aggiungere un nuovo data provider
Cliccando sulla voce si può aggiungere un nuovo dataprovider

##Creazione di un Data Provider
Quando si crea un nuovo dataprovider l'utente deve specificare solo il nome.
Quando un dataprovider è creato appare una nuova sottocartella nella voce **Data providers** del Model Editor.
>**Il nome del dataprovider**: E' la chiave per riconoscere il dataprovider in tutto il modello

##Modifica di un Data Provider
Cliccando con il tasto sinistro del mouse sul nome del dataprovider il pannello centrale di configurazione presenta:
- i dati di configurazione della sorgente del dataprovider
- l'area delle mappature tra colonne e catture
- il pannello per inserire una configurazione.

###Dati di configurazione della sorgente 
Una sorgente di un dataprovider è costituita da una serie di parametri:
- **La codifica dei caratteri usata nel file di sorgente**: UTF-8 o ISO
- **Il file sorgente**
- **Il delimitatore di colonna**
- **Il carattere di escaping**
- **Il carattere di quoting delle stringhe**
- **Il separatore delle righe**

Una volta definita la sorgente l'utente può decidere se procedere manualmente alla mappatura e alla tipizzazione dei campi oppure se vuole chiedere al sistema di leggere l'intestazione del file
Esiste una barra dei pulsanti che permette di:
- ![](bin_closed.png) **Cancellare** la riga di mappatura selezionata nella tabella delle intestazioni sosttostanti
- ![](page_white_wrench.png) **Leggere le intestazioni** del file sorgente, andando a popolare la tabella delle intestazioni
- ![](drive_burn.png) **Caricare nell'indice** il contenuto del file.

Una volta lette le intestazioni del file sorgente, la tabella delle mappature del dataprovider risulterà popolata.

###Tabella di mappatura
La tabella di mappatura è costituita da 4 colonne:
- **Campo**: contiene il nome del campo del dataprovider. Normalmente è il nome trovato nella prima riga del file corrispondente alla colonna
- **Tipo**: tipo del contenuto. Il tipo può essere
  - Testo: campo contenente una sequenza di caratteri
  - Date: campo data (il sistema cercherà di parsare il contenuto)
  - Integer: campo intero
  - Real: campo in virgola mobile
  - Number: numero generico
  - Boolean: true o false
- **Posizione**: posizione del campo nella tabella. Se il campo è la prima colonna la posizione sarà 1.
- **Tabella**: indica la relazione tra il campo del dataprovider e una **Tabella** di modello. 
>Se un campo viene fatto corrispondere ad una tabella di modello esistente, tale tabella non sarà più modificabile dalla sezione **Tabelle** ma sarà automaticamente alimentata dai valori assunti dal campo della tabella di dataprovider assegnato. 

>Questa funzionalità è particolarmente utile quando si vogliono popolare tabelle in modo rapido per poi utilizzarle per normalizzazioni o arricchimenti.

Quando un utente fa click con il tasto sinistro del mouse sul nome di un campo nella tabella di mappatura i valori della singola riga della tabella vengono riportati nel Pannello di Modifica

###Pannello di modifica
Attraverso questo pannello è possibile aggiungere o modificare un campo sulla tabella di mappatura.
Esiste una barra dei pulsanti che permette di:
- ![](add.png) **Nuovo**: partire con la definizione di un nuovo campo
- ![](page_save.png) **Salva**: salvare le modifiche effettuate sul campo

##Menu del dataprovider
Facendo click con il tasto destro del mouse sul nome del dataprovider si apre un menu contestualizzato che permette di
- ![](add.png) **Aggiungi relazione**: Aggiungere una relazione tra dataprovider e cattura
- ![](cross.png) **Elimina**: Eliminare un dataprovider

 