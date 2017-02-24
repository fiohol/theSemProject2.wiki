Il Pannello Segmenti permette di lavorare su un insieme di segmenti estratti dai documenti presenti nel Pannello Storage dopo l'azione di un'azione di Segmentazione e Classificazione o solo di Segmentazione.
Obbiettivo di questa funzione è quello di permettere all'utente di valutare la qualità della segmentazione e della classificazione dei segmenti stessi. 
E' possibile infatti confermare le classificazioni, oppure usare i segmenti generati come training set per altre categorie, nonché estrarre dai segmenti stessi pattern di espressioni regolari per popolare regole di cattura.

![](Segment01.PNG)

#Struttura 
Il pannello è diviso in due grandi sezioni:
- L'albero di classificazione a destra
- L'area dei segmenti a sinistra

#Albero di classificazione
L'albero di classificazione è l'insieme dei Nodi all'interno dei quali è possibile classificare un segmento di testo.
Ogni nodo è istruito da **Esempi** contenuti nell'indice del classificatore.

L'albero può essere navigato e può essere Filtrato per ricercare un nodo per nome.
La ricerca può essere limitata ai soli nodi istruiti (cioè i nodi che hanno esempi) oppure a tutti i nodi. Il flag **Istruite** vicino alla casella di ricerca permette di stabilire il comportamento desiderato.

I nodi **istruiti** appaiono in colore **Nero**, i nodi non istruiti in colore **Blu**.

Cliccando sul simbolo **'+'** vicino al nome di ogni nodo si può espandere il sottoramo.

Cliccando sul tasto destro del mouse sul nome di ogni nodo appare un menu contestualizzato che permette di fare diverse operazioni su un nodo:
- ![Elimina](cross.png) **Elimina [nome_del_nodo]**: Permette di eliminare un nodo e tutto l'eventuale sottoramo (e cancellare dall'indice tutti i documenti di esempio per quel nodo e sottoramo)
- ![Add](add.png) **Aggiungi nodo**: permette di aggiungere un nodo figlio al nodo corrente. Attenzione: i nomi dei nodi sono chiave. Non è possibile avere due nodi con lo stesso nome.
- ![Istruisci](flag_blue.png) **Istruisci**: appare solo quando è selezionato almeno un segmento. Utilizza il segmento, o i segmenti selezionati, per istruire il nodo. Nell'indice di istruzione vengono creati tanti documenti associati al nodo quanto è il numero specificato nella casella **Peso Istruzione** della barra superiore.

#Area dei segmenti
L'area dei segmenti è un'area che contiene:
- Una barra dei pulsanti, in alto
- La tabella dei segmenti, al centro
- Il pannello di classificazione, in basso a sinistra
- I pannelli dei testi e dei tokens, in basso a destra

##Barra dei pulsanti
La barra dei pulsanti dell'area dei segmenti è una barra che contiene un insieme di pulsanti che permettono di lavorare sui segmenti
- ![](bug.png) **Classifica**: Lancia la classificazione del segmento o dei segmenti selezionati. Attenzione: se sono state fatte operazioni sull'indice la selezione di questo pulsante porta al reinit del sistema. La classificazione che verrà applicata è solo la **Bayesiana**. E' una funzione utile in fase di istruzione dell'indice per capire al meglio gli effetti di un esempio dato in pasto ad un nodo. Non viene riapplicato l'algoritmo di segmentazione.
- ![](microphone.png) **Frequenze**: Estrae le frequenze delle parole (al netto degli scarti) contenuti nel segmento o nei segmenti selezionati. Se nessun segmento è selezionato l'analisi viene applicata a tutti i segmenti presenti nella tabella dei segmenti.
- ![](doc_page.png) **Categoria**: Filtra i segmenti classificati nel nodo dell'albero selezionato. Perché il sistema funzioni è necessario che dall'albero di classificazione venga selezionato un nodo. Il filtro viene combinato con un eventuale filtro sui testi.
- ![](ui_slider_2.png) **Livello 1**: Filtra i segmenti la cui classificazione si è fermata al primo livello. Il sistema classifica i segmenti in modo gerarchico. Prima sul primo livello dell'albero, poi seleziona i nodi più attendibili (determinati come i nodi la cui probabilità di correttezza data dall'algoritmo bayesiano è maggiore di 1/numero_di_nodi_istruiti_nel_sottoramo. A questo punto l'algoritmo di classificazione viene applicato ai figli del nodo o dei nodi selezionati, fino ad arrivare ad una classificazione di foglia. Quando il sistema incontra classificazioni con probabilità inferiori alla soglia o comunque molto basse e molto lontane tra loro si ferma. 
- ![](application_add.png) **Non marcati**: Filtra tutti i segmenti la cui classificazione non è ancora stata certificata dall'utente. Quando l'utente scorre i segmenti nella tabella dei segmenti può marcare un segmento come **Corretto**, **Da ignorare** o semplicemente togliere al segmento qualsiasi marcatura. 

> La marcatura viene determinata usando i tasti 
> **F1** per marcare come **corretto**, 
> **F3** per togliere ogni marcatura, 
> **F5** per marcare come **Ignorato**. 
> La marcatura consiste in una lettera inserita nell'ultima colonna della tabella dei segmenti. La lettera **X** indica la corretta classificazione, la lettera **I** indica che il segmento va ignorato.

- ![](application_delete.png) **Ignorati**: Filtra i segmenti la cui classificazione deve essere ignorata. Normalmente un segmento ignorato è un segmento che contiene testo poco significativo ma che è stato estratto comunque dal segmentatore.
- ![](application_edit.png) **Cambiati**: Filtra i segmenti la cui classificazione è cambiata nell'ultimo ciclo di classificazione (Lettera **C** nell'ultima colonna della tabella dei segmenti).
- ![](application_error.png) **Allerta**: Filtra i segmenti in stato di allerta. Un segmento va in stato di allerta quando, a seguito di una ri-segmentazione e ri-classificazione, cambia classificazione ma era precedentemente marcato con **X** ovvero la sua classificazione precedente era stata definita corretta dall'utente. 

>Al termine di un processo di riclassificazione questo filtro viene selezionato automaticamente.

- ![](cross.png) **Cancella filtri**: Rimuove tutti i filtri
- ![](magnifier.png) **Ricerca nel testo**: Cerca nel testo una particolare parola o espressione regolare. Se si utilizza la sintassi:
**__Class1:testo__** ricerca il testo nella prima colonna della classificazione. 
**__Class2:testo__** cerca il testo nella seconda colonna della classificazione.

> Il filtro non funziona se è in corso un processo di riclassificazione

##Tabella dei segmenti
La tabella dei segmenti contiene tutti i segmenti generati a partire dai documenti presenti nella tabella storage attraverso il processo di segmentazione (e classificazione)
Le colonne sono:
- **ID**: Identificativo del segmento costituito da [codice_documento].[progressivo_segmento]
- **Class1**: Classificazione primaria
- **Class2**: Classificazione secondaria
- **Lingua**: Lingua del segmento
- **Testo**: Testo del segmento 
- **File**: Nome del file
- **Chk**: Check del segmento. 

> I valori che la colonna **Chk** può assumere sono: 
> - **X** - Marcato come corretto
> - **I** - Ignorato
> - **C** - Cambiato
> - **A** - Allerta

Cliccando con il tasto sinistro o selezionando un singolo segmento i pannelli inferiori (classificazione e testi e tokens) vengono contestualizzati con i valori del segmento selezionato.
Automaticamente il pannello 
Con un doppio click il singolo segmento viene riclassificato.

##Pannello della classificazione
Il pannello della classificazione presenta in forma di albero navigabile i percorsi di classificazione per ogni classificazione valida ottenuta dal segmento classificato. 

>Cliccando sul nome della categoria l'albero delle categorie viene filtrato 

##Pannello dei Testi e Tokens
Questo pannello è costituito da due Pannelli.
###Pannello del Testo
Questo pannello contiene il testo originale del segmento.
Il pannello contiene una barra degli strumenti con  i pulsanti:
- ![](text_letter_omega.png) **Estrai Pattern**: genera una espressione regolare a partire dal testo selezionato. Se il testo non è selezionato genera una espressione regolare a partire da tutto il testo. L'espressione regolare può poi essere utilizzata per istruire una cattura selezionando la stessa dall'elenco delle catture.
- ![](stop.png) **Estrai Stop Word**: sposta la parola selezionata o le parole selezionate nel dizionario degli scarti per lingua
- ![](html.png) **Google Translator**: traduce il testo selezionato con google translator

>Anche in questo pannello cliccando con il tasto destro su una parola o un insieme di parole è possibile inserirle nel dizionario degli scarti

###Pannello dei Token
Questo pannello contiene la versione tokenizzata del segmento.

>Anche in questo pannello cliccando con il tasto destro su una parola o un insieme di parole è possibile inserirle nel dizionario degli scarti
