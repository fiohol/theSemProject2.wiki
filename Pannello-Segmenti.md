Il Pannello Segmenti permette di lavorare su un insieme di segmenti estratti dai documenti presenti nel Pannello Storage dopo l'azione di un'azione di Segmentazione e Classificazione o solo di Segmentazione.
Obbiettivo di questa funzione è quello di permettere all'utente di valutare la qualità della segmentazione e della classificazione dei segmenti stessi. 
E' possibile infatti confermare le classificazioni, oppure usare i segmenti generati come training set per altre categorie, nonché estrarre dai segmenti stessi pattern di espressioni regolari per popolare regole di cattura.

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
- ![]() **Classifica**:
- ![]() **Frequenze**:
- ![]() **Categoria**:
- ![]() **Livello 1**:
- ![]() **Non marcati**:
- ![]() **Ignorati**:
- ![]() **Cambiati**:
- ![]() **Allerta**:
- ![]() **Cancella filtri**:
- ![]() **Ricerca nel testo**: