I segmenti sono aree in cui il documento deve essere diviso. Normalmente identificano zone con contenuti precisi e caratterizzati (gli articoli di una legge, le sezioni di un cv). 

Un documento, in fase di analisi viene diviso in  frasi dette sentenze. 

Il sistema analizza le sentenze sequenzialmente e quando una sentenza soddisfa almeno un pattern di definizione di un segmento, divide il documento creando il segmento. 

All'interno del segmento possono essere attivate le **catture** per estrarre le informazioni. 

Un modello può essere configurato per riconoscere da 1 a n segmenti. 

Un segmento può essere marcato come segmento di default, e può essere ricercato una sola volta in un documento o può essere multiplo e quindi identificato più volte. 

In una legge ad esempio le informazioni di testata (tipo di legge, giorno e mese di emssione) sono normalmente racchiuse in unico segmento, mentre i contenuti (Articoli) si ripetono tante volte quanti sono gli articoli della legge.

Un segmento può essere marcato come un segmento sul cui testo può agire il classificatore bayesiano.

#Menu Segmenti
Cliccando con il tasto destro del mouse sulla voce dell'albero del modello **Segmenti** si apre il menu contestualizzato con la voce:
- ![](script.png) **Aggingi segmento**: Aggiungere un nuovo segmento
Cliccando sulla voce si può aggiungere un nuovo segmento

#Creazione di un Segmento
Quando si crea un nuovo segmento l'utente deve specificare solo il nome.
Quando un segmento è creato appare una nuova sottocartella nella voce **Segmenti** del Model Editor.
Ogni **Segmento** contiene sempre due figli:
- **Catture**: le catture che agiscono a livello di segmento
- **Formule**: le formule che agiscono a livello di segmento per combinare assieme il valore delle catture.

#Modifica di un Segmento
Cliccando con il tasto sinistro del mouse sul nome del segmento il pannello centrale di configurazione presenta:
- i dati di configurazione del segmento
- l'elenco dei pattern che servono per identificare il segmento
- il pannello per inserire una configurazione dei pattern

##Dati di configurazione del segmento
Un segmento è costituita da una serie di parametri:
- **Nome**: Nome del segmento
- **Default**: Yes/no. Se Yes il segmento è identificato come il segmento di default. Significa che finché non viene trovato nessun match con nessun altro segmento il documento viene identificato come questo segmento
- **Multiple**: Yes/no. Se Yes il segmento è multiplo. Significa che nel documento possono apparire più segmenti di questo tipo (ad esempio gli articoli di una legge)
- **Classify**: Yes/no. Se Yes il classificatore bayesiano agisce sul testo del segmento.

##Tabella dei pattern
La tabella dei pattern contiene l'elenco di tutti i pattern che definiscono l'inizio di un segmento. Un segmento termina non appena il sistema individua l'inizio di un segmento successivo.
La tabella prevede le seguenti colonne:
- **Pattern**: regex di identificazione del segmento
Quando un utente clicca su un pattern, la definizione del pattern viene riportata nel pannello di definizione dei pattern.

###Barra dei pulsanti
La barra dei pulsanti della tabella  dei pattern è costituita da una serie di pulsanti che **agiscono sempre sul pattern selezionato**
Le funzionalità sono:
- ![] (bin_closed.png) **Elimina**: Elimina il pattern selezionato
- Ci sono poi dei pulsanti che permettono di spostare più in alto o più in basso i pattern.

>Nota:il motore appena trova un match si ferma nell'analizzare la cattura. Questo significa che i pattern più significativi e meno generici devono essere messi per primi.

##Pannello di definizione del pattern
Il pannello è costituito da una serie di campi utili alla costruzione di una definizione e da una barra dei pulsanti.
Quando un pattern è selezionato nella tabella dei pattern il pannello viene popolato con i dati del pattern selezionato.
Il pannello può essere usato anche per inserire un nuovo pattern.
I componenti del pannello sono:
- **Pattern**: espressione regolare che costituisce il pattern
- **Testo di prova**: casella di testo dove è possibile verificare se l'espressione regolare scritta funzioni o meno.

###Barra dei pulsanti
La barra dei pulsanti del pannello di gestione delle definizioni include:
- ![](add.png) **Aggiungi**: per aggiungere una nuova definizione. Di fatto azzera il pannello di gestione della definizione
- ![](page_save.png) **Salva**: salva le modifiche fatte ad un pattern se si tratta di una modifica o inserisce il pattern nella tabella dei pattern se si tratta di una nuova creazione.
- ![](page_white_swoosh.png) **Testa pattern**: testa la correttezza del pattern inserito
- ![](sockets.png) **Verifica match**: testa il pattern inserito sul testo di prova

> Al salvataggio viene sempre verificata la correttezza dell'espressione regolare inserita

##Menu del Segmento
Cliccando con il tasto destro del mouse sul nodo con il nome del segmento si apre il menu contestualizzato con le voci:
- ![](script.png) **Aggingi segmento**: Aggiungere un nuovo sotto segmento che agisce sul testo contenuto nel segmento individuato. Si tratta di una gerarchia. Se volessimo identificare i paragrafi di un testo potremmo pensare che il segmento padre siano i capitoli mentre i sottosegmenti i paragrafi.
- ![](cross.png) **Elimina**: per eliminare un segmento (e tutti i suoi figli)

#Catture
Le catture a livello di segmento si definiscono allo stesso modo delle catture globali. Per maggiori dettagli andare sulla pagina delle [Catture Globali](https://github.com/fiohol/theSemProject2/wiki/Catture)

#Formule
Le formule servono per combinare assieme più catture tra di loro e possono agire prima o dopo la normalizzazione fatta dai data provider.
In sostanza concatenano i contenuti di una o più catture tra loro e formattano il valore risultante.

