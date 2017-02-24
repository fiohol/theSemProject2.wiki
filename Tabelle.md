Ogni tabella, riferibile tramite nome è una lista finita di valori fissi o espressioni regolari che caratterizzano un oggetto. 

Una tabella può essere costituita, per esempio, un elenco di nomi propri di persona che possono essere utilizzati per individuare il nome scritto in una particolare zona del documento. Avere queste liste, che possono essere caricate anche da file .csv, permette di andare a ricercare particolari elementi nel testo, quando questi possono assumere un numero finito e ben identificabili di valori. 

Come le definizioni del dizionario le tabelle possono essere utilizzate come elemento atomico nella definizione di altri pattern all'interno di segmenti o catture. 

>Una tabella può essere riferita con la sintassi #nome_tabella.

#Menu Tabelle
Cliccando con il tasto destro del mouse sulla voce dell'albero del modello **Tabelle** si apre il menu contestualizzato con la voce:
- ![](table.png) **Aggingi tabella**: Aggiungere una nuova tabella
Cliccando sulla voce si può aggiungere una nuova tabella

#Creazione di un Tabella
Quando si crea una nuova tabella l'utente deve specificare solo il nome.
Quando la tabella è creata appare una nuova sottocartella nella voce **Tabelle** del Model Editor.
>**Il nome della tabella**: E' la chiave per riconoscere la tabella in tutto il modello

#Modifica di una tabella
Cliccando con il tasto sinistro del mouse sul nome della tabella il pannello centrale di configurazione presenta:
- l'elenco dei valori della tabella
- la barra dei pulsanti della tabella

##Barra dei pulsanti della tabella
Le funzionalità sono:
- ![] (bin_closed.png) **Elimina**: Elimina il valore selezionato
- ![] (arrow_in.png) **Importa**: Importa la tabella da un file 
- ![] (arrow_out.png) **Esporta**: Esporta la tabella su file
- ![] (cross.png) **Elimina filtri**: Rimuove tutti i filtri
- ![] (magnifier.png) **Cerca**: cerca nell'elenco dei pattern

> Se il flag **Tabella da dataprovider** è selezionato, la tabella non risulta modificabile perché i suoi valori sono alimentati direttamente dal dataprovider. Se il flag è selezionato e viene poi de-selezionato, il contenuto della tabella viene cancellato

#Menu tabella
Cliccando con il tasto destro del mouse sulla voce dell'albero del modello che contiene il nome della tabella si apre il menu contestualizzato con le voci:
- ![] (application_edit.png) **Rinomina tabella**: Rinomina la tabella
- ![] (cross.png) **Elimina tabella**: Elimina tabella
