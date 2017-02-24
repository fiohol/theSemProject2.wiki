Un dataprovider è una sorgente dati che può essere utilizzata per:
- arricchire
- normalizzare
- estrarre informazioni
Un dataprovider può essere istanziato una volta ed essere utilizzato tante volte quanto l'utente desideri. E' sufficiente definire la **Relazione** del dataprovider con il modello.

>La sorgente di un data provider è costituito da un file CSV. Il dataprovider viene poi materializzato all'interno della cartella dell'indice sottoforma di indice di Lucene.

#Menu Data Providers
Cliccando con il tasto destro del mouse sulla voce dell'albero del modello **Data providers** si apre il menu contestualizzato con la voce:
- ![](plug.png) **Aggingi provider**: Aggiungere un nuovo data provider
Cliccando sulla voce si può aggiungere un nuovo dataprovider

#Creazione di un Data Provider
Quando si crea un nuovo dataprovider l'utente deve specificare solo il nome.
Quando un dataprovider è creato appare una nuova sottocartella nella voce **Data providers** del Model Editor.
>**Il nome del dataprovider**: E' la chiave per riconoscere il dataprovider in tutto il modello

#Modifica di un Data Provider
Cliccando con il tasto sinistro del mouse sul nome del dataprovider il pannello centrale di configurazione presenta:
- i dati di configurazione della sorgente del dataprovider
- l'area delle mappature tra colonne e catture
- il pannello per inserire una configurazione.

##Dati di configurazione della sorgente 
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

##Tabella di mappatura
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

##Pannello di modifica
Attraverso questo pannello è possibile aggiungere o modificare un campo sulla tabella di mappatura.
Esiste una barra dei pulsanti che permette di:
- ![](add.png) **Nuovo**: partire con la definizione di un nuovo campo
- ![](page_save.png) **Salva**: salvare le modifiche effettuate sul campo

##Menu del dataprovider
Facendo click con il tasto destro del mouse sul nome del dataprovider si apre un menu contestualizzato che permette di
- ![](connect.png) **Aggiungi relazione**: Aggiungere una relazione tra dataprovider e cattura
- ![](cross.png) **Elimina**: Eliminare un dataprovider

#Relazioni del dataprovider
Una relazione del dataprovider è una mappatura tra i campi del dataprovider e una o più catture.
I campi del dataprovider possono essere marcati come:
- Campi chiave in relazione ad una cattura
- Campi di importazione
- Campi ignorati

Il sistema funziona in questo modo: definiti i campi chiave della relazione, il segmentatore controlla se i valori rilevati in un segmento - dove la relazione agisce - nelle catture indicate in relazione con i campi chiave, corrispondono ai valori contenuti in una riga del dataprovider. In caso di successo importa i campi flaggati come importazione.
>Si tratta di fatto di un **Cerca verticale** che usa come chiave i valori trovati nel segmento e come valor i valori marcati come importati

##Creazione di una relazione
Per creare una relazione è sufficiente specificarne il nome. La relazione appare come figlio del dataprovider nell'albero del modello.

##Modifica di una relazione di dataprovider
La modifica di una relazione avviene attraverso il pannello centrale.
I dati della relazione vengono caricati nel pannello centrale quando l'utente clicca sul nome della relazione con il tasto sinistro del mouse.

###Dati di configurazione della relazione
Una relazione è costituita da una serie di parametri:
- **Il segmento di azione**: segmento in cui la relazione agisce
- **Prevalenza sulle catture**: decide chi vince tra dataprovider o cattura quando, a seguito di un match il valore contenuto nel dataprovider contrasta con il valore già presente in cattura.

La tabella di mappatura risulterà già compilata con tutti i campi del dataprovider.

Quello che deve fare l'utente è, per ogni campo, decidere se il campo è 
- Chiave
- Importato (non contrasta con il fatto di essere chiave)
- Ignorato
e decidere quali siano le catture che il campo del dataprovider deve matchare o sostituire.

Cliccando con il tasto sinistro su una riga della tabella di mappatura, il pannello di configurazione sottostante assume i valori definiti nella riga e permette di modificarli.

Ogni modifica deve essere confermata con la pressione del tasto ![](page_save.png) **Salva**.

##Menu della relazione
Facendo click con il tasto destro del mouse sul nome della relazione nell'albero del modello, appare il menu che permette di:
- ![](cross.png) **Elimina**: Eliminare la relazione