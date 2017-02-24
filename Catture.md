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
- **Format**: pattern di tipo String.format per formattare il valore catturato. Se la cattura è di tipo Boolean il valore specificato nel campo FORMAT viene assunto come valore nel caso di "true".
- **Scope**: può assumere i valori **Local** o **Sentence** a seconda che si desideri che la cattura funzioni per "riga" o per "frase".
- **Temporanea**: se flaggato la cattura perde il suo valore appena termina la fase di segmentazione. Una cattura temporanea è utile quando si vuole poi lavorare ulteriormente sul suo valore. E' possibile infatti creare **catture figlie di catture** ovvero catture che agiscono (a questo punto solo a livello local) sul valore estratto da una cattura più ampia. 
- **Inizio periodo**: si attiva solo se la cattura è di tipo DATA. Se flaggato la data catturata è identificata come data di inizio periodo.
- **Fine periodo**: si attiva solo se la cattura è di tipo DATA. Se flaggato la data catturata è identificata come data di fine periodo.
- **Non sovrascrivere**: se flaggato non sovrascrive il valore della cattura se già valorizzato.

>Una cattura esiste in quanto esistono i suoi pattern che la definiscono. Una cattura senza pattern definiti non è una cattura.

##Barra dei pulsanti della cattura
La barra dei pulsanti della definizione cattura prevede:
- ![](application_link.png) **Segmenti**: Permette di definire su quali segmenti o sottosegmenti la cattura agisce
- ![](cross_shield.png) **Blocchi**: Permette di definire quali catture l'eventuale valorizzazione della cattura in oggetto vada a bloccare. Ci possono essere casi, infatti, in cui le catture possano avere pattern ambigui o essere una specifica dell'altra. Se si verifica la situazione più specifica, si può bloccare la situazione più generica
- ![](sitemap.png) **Classificazione**: Permette di selezionare un Nodo dell'albero di classificazione dove classificare il segmento se la cattura ha successo

##Definizione dei pattern
La definizione dei pattern di cattura permette di definire i pattern (e l'ordine di azione degli stessi) per catturare i dati da un testo. I pattern sono espressioni regolari
I pattern vengono gestiti attraverso:
- Tabella dei pattern, che ne contiene l'elenco
- Pannello di definizione dei pattern
- Barra dei pulsati dei pattern

###Tabella dei pattern
La tabella dei pattern contiene l'elenco di tutti i pattern che definiscono la cattura
La tabella prevede le seguenti colonne:
- **Pattern**: regex di cattura
- **#**: posizione del valore catturato nella regex. Se posto a 0 il sistema cattura come valore tutto ciò che matcha la regex. Se la regex è costituita da una sequenza di pattern racchiusi tra parentesi l'indice di cattura permette di catturare solo la parte che matcha il sottopattern
- **Norm**: versione normalizzata del valore. Una volta catturato un valore questo può essere normalizzato con un valore fisso

Quando un utente clicca su un pattern, la definizione del pattern viene riportata nel pannello di definizione dei pattern.

####Barra dei pulsanti
La barra dei pulsanti della tabella di definizione dei pattern è costituita da una serie di pulsanti che **agiscono sempre sul pattern selezionato**
Le funzionalità sono:
- ![] (bin_closed.png) **Elimina**: Elimina il pattern selezionato
- ![] (arrow_in.png) **Importa**: Importa la tabella dei pattern da un file 
- ![] (arrow_out.png) **Esporta**: Esporta la tabella dei pattern su file
- ![] (cross.png) **Elimina filtri**: Rimuove tutti i filtri
- ![] (magnifier.png) **Cerca**: cerca nell'elenco dei pattern
- Ci sono poi dei pulsanti che permettono di spostare più in alto o più in basso i pattern.

>Nota:il motore appena trova un match si ferma nell'analizzare la cattura. Questo significa che i pattern più significativi e meno generici devono essere messi per primi.

###Pannello di definizione del pattern
Il pannello è costituito da una serie di campi utili alla costruzione di una definizione e da una barra dei pulsanti.
Quando un pattern è selezionato nella tabella dei pattern il pannello viene popolato con i dati del pattern selezionato.
Il pannello può essere usato anche per inserire un nuovo pattern.
I componenti del pannello sono:
- **Pattern**: espressione regolare che costituisce il pattern
- **Cattura**: indice della cattura (0 se si vuole catturare tutto ciò che matcha)
- **Normalizzata**: eventuale valore normalizzato da inserire nella cattura in caso di match
- **Testo di prova**: casella di testo dove è possibile verificare se l'espressione regolare scritta funzioni o meno.

> Per chiarire meglio il funzionamento dell'indice di cattura si consideri questo esempio. Si supponga di dover estrarre il mese da una data nel formato gg/mm/aaaa. Il pattern di cattura potrà essere scritto come (\d\d)/(\d\d)/(\d\d\d\d). Se l'indice di cattura è 0 viene estratto come valore l'intera data. Se l'indice di cattura è 1 viene estratto il giorno, se è 2 viene estratto il mese...

####Barra dei pulsanti
La barra dei pulsanti del pannello di gestione delle definizioni include:
- ![](add.png) **Aggiungi**: per aggiungere una nuova definizione. Di fatto azzera il pannello di gestione della definizione
- ![](page_save.png) **Salva**: salva le modifiche fatte ad un pattern se si tratta di una modifica o inserisce il pattern nella tabella dei pattern se si tratta di una nuova creazione.
- ![](page_white_swoosh.png) **Testa pattern**: testa la correttezza del pattern inserito
- ![](sockets.png) **Verifica match**: testa il pattern inserito sul testo di prova

> Al salvataggio viene sempre verificata la correttezza dell'espressione regolare inserita

##Menu della cattura
Cliccando con il tasto destro del mouse sul nodo con il nome della cattura si apre il menu contestualizzato con le voci:
- ![](doc_tag.png) **Aggiungi cattura**: per aggiungere una nuova cattura figlia della cattura stessa. Una cattura figlia agisce sul valore catturato dalla cattura padre. E' possibile costruire una gerarchia senza limiti.
- ![](page_copy.png) **Copia cattura**: copia la cattura
- ![](cut.png) **Taglia cattura**: taglia la cattura
- ![](page_paste.png) **Incolla cattura**: per incollare una cattura precedentemente tagliata. Appare solo se prima viene tagliata una cattura
- ![](application_edit.png) **Rinomina cattura**: per rinominare una cattura
- ![](cross.png) **Elimina**: per eliminare una cattura (e tutti i suoi figli)

#Creazione di un gruppo
I gruppi non hanno nessuna funzionalità effettiva se non quella di creare ordine nell'albero del modello. Chiudendo un gruppo si nascondono tutte le catture in esso contenute.
Per creare un gruppo basta selezionare **Aggiungi gruppo catture** dal menu contestualizzato sul nodo **Catture** e specificarne il nome. I nodi dei gruppi hanno il nome racchiuso tra parentesi graffe.

##Menu del gruppo
Cliccando con il tasto destro del mouse sulla voce dell'albero del modello che contiene il nome del gruppo si apre il menu contestualizzato con le voci:
- ![](doc_tag.png) **Aggiungi cattura**: per aggiungere una nuova cattura
- ![](compress.png) **Comprimi catture**: per comprimere sotto un'unica cattura regole diverse che catturano lo stesso tipo di dati. Utile se si definiscono ad esempio due regole per la cattura "Pippo". Questa funzionalità permette, anziché avere due nodi denominati "Pippo" avere un nodo con più pattern di definizione. E' una funzionalità storica perché inizialmente il modello era una configurazione XML che veniva scritta a mano e quindi poteva dare atto ad una serie incontrollata di doppioni
- ![](application_edit.png) **Rinomina gruppo catture**: per rinominare un gruppo di catture.
- ![](page_paste.png) **Incolla cattura**: per incollare una cattura precedentemente tagliata. Appare solo se prima viene tagliata una cattura

> Le catture definite sotto il nodo **Catture** sono catture globali e possono agire su un numero definito di segmenti