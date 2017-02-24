Costituito da tre sottopannelli la funzionalità permette di configurare e manutenere l'indice di lucene utilizzato dal classificatore. Dato che il sistema gestisce contemporanamente più lingue, il pannello permette di agire su ogni indice di ogni lingua.

![](GestioneIndice01.PNG)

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

##Pannello dei documenti dell'indice
Il pannello dell'indice dei documenti è diviso in tre parti:
- Barra dei pulsanti
- Tabella dei documenti 
- Anteprima del testo

###Barra dei pulsanti
La barra dei pulsanti contiene i pulsanti
- ![](table.png) **Ricarica**: Ricarica l'indice nella tabella
- ![](arrow_out.png) **Esporta**: Esporta l'indice su file excel (nello stesso formato utilizzabile per l'importazione)
- ![](microphone.png) **Frequenze selezionati**: Ricava le frequenze delle parole presenti, al netto degli scarti, nei documenti selezionati. Se non è selezionato nessun documento, calcola le frequenze su tutti i documenti.
- ![](doc_page.png) **Categoria**: Filtra i documenti in funzione della categoria dell'albero selezionata (combinando i filtri con il filtro sul testo)
- ![](bug.png) **Classifica**: Classifica i documenti selezionati. Se nessun documento è selezionato, classifica tutti i documenti. E' una funzione utile per giudicare la qualità dell'indice. Si verifica se i documenti vengono classificati nelle stesse cartelle di cui sono esempio di istruzione.
- ![](spellcheck.png) **Conferma cambiamenti**: Quando a seguito di un test di classificazione, un documento viene classificato su un Nodo diverso da quello di cui è esempio di istruzione, attraverso questo pulsante si può spostare l'esempio dalla cartella originaria a quella consigliata dal sistema
- ![](link_break.png) **Non confermare**: Quando a seguito di un test di classificazione, un documento viene classificato su un Nodo diverso da quello di cui è esempio di istruzione, attraverso questo pulsante si può riconfermare l'esempio usandolo ulteriormente come esempio (cioè duplicando gli esempi per rafforzare la cosa)
- ![](bin_closed.png) **Cancella selezionati**: Cancella i documenti selezionati dall'indice
- ![](cross.png) **Elimina filtri**: Cancella i filtri attivi
- ![](magnifier.png) **Cerca**: Cerca nel testo o nella classificazione quanto specificato dall'utente. Se non viene specificato nulla la ricerca avviene  in tutte le colonne in contemporanea. La sintassi per cercare nelle colonne è:
  - level1: per cercare nel livello 1
  - level2: per cercare nel livello 2
  - level3: per cercare nel livello 3
  - level4: per cercare nel livello 4
  - level5: per cercare nel livello 5
  - level6: per cercare nel livello 6
  - testo: per cercare nel testo tokenizzato
  - origine: per cercare nel testo originario

###Tabella dei documenti
La tabella dei documenti presenta l'elenco di tutti i documenti presenti nell'indice.
Le colonne sono:
- **Testo**: testo tokenizzato
- **Originale**: testo origine
- **Level1..Level6**: livelli di classificazione
- **Class1**: prima classificazione data dal motore durante la riclassificazione
- **Class2**: seconda classificazione data dal motore durante la riclassificazione

> In Class1 e Class2 viene messo il valore della classificazione se diversa da quella per cui il documento è usato come esempio di istruzione, viene messo il valore **OK** se è uguale.

Quando un documento viene selezionato sulla tabella, il pannello dei testi viene aggiornato con testo originario e testo tokenizzato.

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
 

