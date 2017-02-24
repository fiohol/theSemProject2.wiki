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


