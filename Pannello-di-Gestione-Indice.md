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
 

