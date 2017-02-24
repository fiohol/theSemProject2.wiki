Le catture sono una collezione di pattern che, in caso di match positivo permettono di estrarre informazioni da una o più sentenze. Quando una cattura viene definita deve essere indicato anche la posizione del sotto-pattern che deve essere estratto. Le catture possono agire a livello di intero testo di segmento oppure a livello di singola sentenza. 
Le catture possono agire anche sul risultato di un'altra cattura, attraverso una definizione gerarchica. 
Una cattura può essere configurata anche per classificare un segmento in un particolare sottoramo di classificazione. 
Il valore estratto da una cattura è tipizzato e può essere normalizzato con valori fissi o attraverso una sintassi propria del componente String Formatter di java. 
>Informazione disponibili all'indirizzo https://docs.oracle.com/javase/7/docs/api/java/util/Formatter.html.

#Menu catture
Cliccando con il tasto destro del mouse sulla voce dell'albero del modello **Catture** si apre il menu contestualizzato con le voci:
- ![](doc_tag.png) **Aggiungi cattura**: per aggiungere una nuova cattura
- ![](compress.png) **Comprimi catture**: per comprimere sotto un'unica cattura regole diverse che catturano lo stesso tipo di dati. Utile se si definiscono ad esempio due regole per la cattura "Pippo". Questa funzionalità permette, anziché avere due nodi denominati "Pippo" avere un nodo con più pattern di definizione. E' una funzionalità storica perché inizialmente il modello era una configurazione XML che veniva scritta a mano e quindi poteva dare atto ad una serie incontrollata di doppioni
- ![](package.png) **Aggiungi gruppo catture**: per aggiungere un gruppo di catture come contenitore di catture dello stesso tipo. I gruppi non hanno nessuna funzionalità effettiva se non quella di creare ordine nell'albero del modello. Chiudendo un gruppo si nascondono tutte le catture in esso contenute.
- ![](page_paste.png) **Incolla cattura**: per incollare una cattura precedentemente tagliata. Appare solo se prima viene tagliata una cattura

#Creazione di una cattura
Quando si crea una nuova cattura l'utente deve specificare solo il nome. Quando una cattura è creata appare una nuova sottocartella nella voce Catture dell'albero del modello (o una nuova voce sotto il gruppo di catture).

#Modifica cattura
Cliccando con il tasto sinistro del mouse sul nome della cattura il pannello centrale di configurazione presenta:
- i dati di configurazione della cattura e relativa barra dei pulsanti
- la tabella dei pattern e relativi pulsanti
- il pannello per la definizione dei pattern

##Dati di configurazione della cattura
I dati di configurazione della cattura sono:
- **Nome**: non modificabile. E' il nome della cattura
- **Tipo**: tipo dei dati catturati. Una cattura può essere di tipo:
  - Text
  - Data
  - Real
  - Integer
  - Number
  - Boolean
- **Format**: pattern di tipo String.format per formattare il valore catturato
- **Scope**: può assumere i valori **Local** o **Sentence** a seconda che si desideri che la cattura funzioni per "riga" o per "frase".
- **Temporanea**: se flaggato la cattura perde il suo valore appena termina la fase di segmentazione. Una cattura temporanea è utile quando si vuole poi lavorare ulteriormente sul suo valore. E' possibile infatti creare **catture figlie di catture** ovvero catture che agiscono (a questo punto solo a livello local) sul valore estratto da una cattura più ampia. In questo caso le catture foglia sono materializzate e quelle ai livelli intermedi normalmente sono temporanee.


##Menu della cattura

#Creazione di un gruppo

#Modifica del gruppo

##Menu del gruppo

> Le catture definite sotto il nodo **Catture** sono catture globali e possono agire su un numero definito di segmenti