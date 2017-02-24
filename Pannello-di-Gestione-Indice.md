Costituito da tre sottopannelli la funzionalità permette di configurare e manutenere l'indice di lucene utilizzato dal classificatore. Dato che il sistema gestisce contemporanamente più lingue, il pannello permette di agire su ogni indice di ogni lingua.
La seleziona della lingua avviene attraverso il selettore:

- ![](world.png) **Lingua analizzatore sintattico**: Permette di selezionare la lingua con cui funzionano i pannelli. 

>Il cambio lingua a volte richiede l'attesa di un po' di tempo per il caricamento dell'indice.

#Stopwords
Il sottopannello Stopwords permette di gestire le parole di scarto per la lingua selezionata.
Il pannello è costituito da 
- Barra dei pulsanti
- Tabella dei termini

## Barra dei pulsanti
- ![](add.png) **Aggiungi stop word**: aggiunge una parola
- ![](bin_closed.png) **Cancella Selezionati**: cancella la parola selezionata
- ![](cross.png) **Resetta filtri**: rimuove tutti i filtri 
- ![](magnifier.png) **Cerca**: cerca una parola in tabella

#Documenti Indice
Il sottopannello permette di visualizzare, filtrare e cancellare (o spostare) i documenti che sono presenti nell'indice e che agiscono da esempio di classificazione per il motore Bayesiano.

La pagina è divisa in due parti:
- **Albero delle categorie**
- **Pannello dei documenti dell'indice**

##Albero delle categorie
L'albero di classificazione è l'insieme dei Nodi all'interno dei quali è possibile classificare un segmento di testo.
Ogni nodo è istruito da **Esempi** contenuti nell'indice del classificatore.

L'albero può essere navigato e può essere Filtrato per ricercare un nodo per nome.
La ricerca può essere limitata ai soli nodi istruiti (cioè i nodi che hanno esempi) oppure a tutti i nodi. Il flag **Istruite** vicino alla casella di ricerca permette di stabilire il comportamento desiderato.

I nodi **istruiti** appaiono in colore **Nero**, i nodi non istruiti in colore **Blu**.

Cliccando sul simbolo **'+'** vicino al nome di ogni nodo si può espandere il sottoramo.

Cliccando sul tasto destro del mouse sul nome di ogni nodo appare un menu contestualizzato che permette di fare diverse operazioni su un nodo:
- ![Elimina](cross.png) **Elimina [nome_del_nodo]**: Permette di eliminare un nodo e tutto l'eventuale sottoramo (e cancellare dall'indice tutti i documenti di esempio per quel nodo e sottoramo)
- ![Add](add.png) **Aggiungi nodo**: permette di aggiungere un nodo figlio al nodo corrente. Attenzione: i nomi dei nodi sono chiave. Non è possibile avere due nodi con lo stesso nome.
- ![Istruisci](flag_blue.png) **Istruisci**: appare solo quando è selezionato almeno un documento. Utilizza il documento, o i documenti selezionati, per istruire il nodo. Nell'indice di istruzione vengono creati tanti documenti associati al nodo quanto è il numero specificato nella casella **Peso Istruzione** della barra superiore.

###Barra superiore
La barra dei pulsanti dell'albero dei nodi prevede le funzionalità:
- ![] (arrow_in.png) **Importa**: Importa la struttura da un file 
- ![] (arrow_out.png) **Esporta**: Esporta la tabella su un file
- ![] (magnifier.png) **Cerca**: Permette di filtrare l'albero dei nodi


> I nodi ricercati possono essere tutti oppure solo quelli istruiti (con documenti associati). La modalità di ricerca dipende dal flag **Istruite**.




#Costruzione Indice
Attraverso questa funzionalità è possibile istruire massivamente un indice di Lucene a partire da un foglio Excel strutturato.

>La costruzione dell'indice va in aggiunta all'indice esistente. Questo significa che l'indice e l'elenco delle stopwords vengono uniti.

Per istruire il sistema è necessario selezionare:
- **Cartella dell'indice**: posizione dove si vuole memorizzare l'indice
- **File delle stopwords**: file delle stopwords da integrare. Se non viene specificato vengono usate le stopwords esistenti. Se specificato le stopwords vengono unite alle esistenti.
- **File Excel**: sorgente excel

Attraverso la pressione del pulsante
- ![](page_white_stack.png) **Istruisci**

>Se viene flaggato il flag **Usa nomi categorie** anche i nomi delle categorie viene usato come documento di istruzione.

##Formato del file Excel

Il formato del file excel deve essere:
- Level1: Primo livello
- Level2: Secondo livello
- Level3: Terzo livello
- Level4: Quarto livello
- Level5: Quinto livello
- Level6: Sesto livello
- Testo: Testo

>Se la classificazione prevede meno di 6 livelli le colonne devono essere lasciate vuote (NON CANCELLATE)
 

