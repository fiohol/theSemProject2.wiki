Il pannello di classificazione è un pannello "Demo" dove si può testare la qualità del classificatore bayesiano.

![](Classificazione01.PNG)

E' costituito da due sezioni:
- Albero navigabile di classificazione
- Area del testo

Inoltre è presente la barra dei pulsanti

#Barra dei pulsanti
La barra dei pulsanti prevede tre pulsanti:
- ![](doc_excel_table.png) **Batch**: processa (classifica) i valori contenuti in un file excel. La colonna con la descrizione è selezionabile in fase di apertura del file
- ![](bug.png) **Classifica**: tokenizza e classifica quanto scritto nella casella del testo da classificare
- ![](arrow_undo.png) **Reset**: Ripulisce tutte le caselle

#Albero navigabile di classificazione
L'albero di classificazione è l'insieme dei Nodi all'interno dei quali è possibile classificare un segmento di testo.
Ogni nodo è istruito da **Esempi** contenuti nell'indice del classificatore.

L'albero può essere navigato e può essere Filtrato per ricercare un nodo per nome.
La ricerca può essere limitata ai soli nodi istruiti (cioè i nodi che hanno esempi) oppure a tutti i nodi. Il flag **Istruite** vicino alla casella di ricerca permette di stabilire il comportamento desiderato.

I nodi **istruiti** appaiono in colore **Nero**, i nodi non istruiti in colore **Blu**.

Cliccando sul simbolo **'+'** vicino al nome di ogni nodo si può espandere il sottoramo.

Cliccando sul tasto destro del mouse sul nome di ogni nodo appare un menu contestualizzato che permette di fare diverse operazioni su un nodo:
- ![Elimina](cross.png) **Elimina [nome_del_nodo]**: Permette di eliminare un nodo e tutto l'eventuale sottoramo (e cancellare dall'indice tutti i documenti di esempio per quel nodo e sottoramo)
- ![Add](add.png) **Aggiungi nodo**: permette di aggiungere un nodo figlio al nodo corrente. Attenzione: i nomi dei nodi sono chiave. Non è possibile avere due nodi con lo stesso nome.

#Area del testo
L'area del testo prevede tre sezioni:
- Testo da classificare
- Testo tokenizzato
- Risultato della classificazione.

##Testo da classificare
E' un'area di testo dove l'utente può scrivere il testo che vuole classificare. Se nella tabella dei segmenti viene selezionato un segmento la casella viene popolata con il testo del segmento

##Testo tokenizzato
E' l'area dove viene inserita la tokenizzazione del testo contenuto in Testo da classificare dopo la pressione del pulsante **Classifica**

##Risultato della classificazione
Contiene, sottoforma di alberi navigabili, il risultato della classificazione.

