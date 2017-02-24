Il dizionario è una collezione di **definizioni**. 
Il dizionario è unico per tutto il modello. Cliccando con il tasto sinistro sul Nodo del Dizionario nell'albero del modello, nel pannello centrale appare il pannello di gestione del dizionario.

#Definizione
Una definizione o termine di dizionario, è costituita da un nome e da un pattern. Una definizione può essere utilizzata come oggetto atomico nella costruzione di altri pattern, rendendo così la scrittura dei pattern stessi, ricorsiva.
> Una definizione può essere riferita con la sintassi #nome_definizione. 

#Menu Dizionario
Il Dizionario non ha menu contestualizzato. Cliccando con il tasto destro sul nodo non succede nulla.

#Pannello centrale
Il pannello centrale è costituito da:
- Tabella delle definizioni, con relativa barra dei pulsanti
- Pannello di gestione della definizione, con relativa barra dei pulsanti

##Tabella delle definizioni
La tabella delle definizioni contiene l'elenco delle definizioni presenti nel dizionario.
La tabella è formata da due colonne:
- **Nome**: nome della definizione, è chiave ed indentifica la definizione in tutto il modello
- **Pattern**: espressione regolare che definisce il termine di dizionario.

Cliccando su un termine di dizionario il pannello di gestione della definizione viene popolato con i dati della definizione selezionata

###Barra dei pulsanti
La barra dei pulsanti della tabella delle definizioni include:
- ![](application_edit.png) **Rinomina**: pulsante per rinominare un termine (non attivo)
- ![](bin_closed.png) **Cancella**: Cancella il termine selezionato e lo rimuove da tutti i pattern che ne fanno riferimento
- ![](cross.png) **Elimina filtri**: elimina tutti i filtri di visualizzazione
- ![](magnifier.png) **Cerca**: Cerca nella tabella delle definizioni le definizioni che matchano il testo

##Pannello della gestione della definizione
Il pannello è costituito da una serie di campi utili alla costruzione di una definizione e da una barra dei pulsanti.
Quando una definizione è selezionata nella tabella delle definizioni il pannello viene popolato con i dati della definizione selezionata.
Il pannello può essere usato anche per inserire una nuova definizione.
I componenti del pannello sono:
- **Nome**: il nome della definizione (non modificabile)
- **Pattern**: espressione regolare associata alla definizione
- **Testo di prova**: casella di testo dove è possibile verificare se l'espressione regolare scritta funzioni o meno.

###Barra dei pulsanti
La barra dei pulsanti del pannello di gestione delle definizioni include:
- ![](add.png) **Aggiungi**: per aggiungere una nuova definizione. Di fatto azzera il pannello di gestione della definizione
- ![](page_save.png) **Salva**: salva le modifiche fatte ad una definizione se si tratta di una modifica o inserisce la definizione nel dizionario se si tratta di una nuova creazione.

> Al salvataggio viene sempre verificata la correttezza dell'espressione regolare inserita

- ![](page_white_swoosh.png) **Testa pattern**: testa la correttezza del pattern inserito
- ![](sockets.png) **Verifica match**: testa il pattern inserito sul testo di prova




