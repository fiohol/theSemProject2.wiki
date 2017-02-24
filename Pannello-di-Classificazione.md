Il pannello di classificazione è un pannello "Demo" dove si può testare la qualità del classificatore bayesiano.
E' costituito da due sezioni:
- Albero navigabile di classificazione
- Area del testo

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
- ![Istruisci](flag_blue.png) **Istruisci**: appare solo quando è selezionato almeno un segmento. Utilizza il segmento, o i segmenti selezionati, per istruire il nodo. Nell'indice di istruzione vengono creati tanti documenti associati al nodo quanto è il numero specificato nella casella **Peso Istruzione** della barra superiore.

#Area del testo
L'area del testo prevede tre sezioni:
- Testo da classificare
- Testo tokenizzato
- Risultato della classificazione.