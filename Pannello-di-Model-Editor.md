Il Model Editor è uno strumento che permette di configurare il sistema di Segmentazione ed estrazione valori attraverso pattern matching.

![](ModelEditor01.PNG)

#Struttura
La pagina è divisa in 3 aree verticali:
- **L'albero del modello** a sinistra
- **Il pannello di configurazione** centrale
- **L'area di test** a destra

E' inoltre presente una barra dei pulsanti con le seguenti funzionalità:
- ![](application_cascade.png) **Disancora**: fa diventare l'editor una finestra autonoma
- ![](disk.png) **Salva**: salva il modello di segmentazione nell'indice del sistema
- ![](doc_convert.png) **Compila**: compila il modello senza salvarlo (utile per i test)
- ![](text_indent.png) **Segmenta**: applica il modello al testo presente nel pannello **Testo documento** inserendo il risultato nel pannello **HTML**
- ![](arrow_undo.png) **Reset**: resetta le modifiche apportate ricaricando il modello salvato

#Albero del modello
##Modello
Un modello è un insieme di regole che permettono di segmentare (dividere) un documento ed estrarre informazioni. Le regole sono espresse attraverso espressioni regolari che costituiscono i così detti pattern. Il pattern matching è l'azione di controllo della presenza di un certo pattern all'interno di una stringa di caratteri.
In un modello si trovano:
- [Dizionario](https://github.com/fiohol/theSemProject2/wiki/Dizionario)
- [Catture] (https://github.com/fiohol/theSemProject2/wiki/Catture)
- [Segmenti] (https://github.com/fiohol/theSemProject2/wiki/Segmenti)
- [Tabelle] (https://github.com/fiohol/theSemProject2/wiki/Tabelle)
- [Data providers](https://github.com/fiohol/theSemProject2/wiki/Data-providers)

L'albero del modello rappresenta una versione navigabile della configurazione del modello.
Contiene una radice non modificabile e 5 cartelle principali corrispondenti ogni una ai singoli elementi che compongono un modello.

>Cliccando con il tasto sinistro del mouse su ogni una di queste cartelle il pannello centrale riporta le configurazioni (se possibile) dei singoli componenti
Ogni componente può avere o meno "figli". 

>Cliccando con il tasto destro del mouse su ogni una di queste cartelle si apre un menu personalizzato che permette di agire sugli elementi specifici contenuti nella cartella stessa.

#Pannello di configurazione
Il pannello centrale di configurazione contiene informazioni contestualizzate in funzione del nodo selezionato con un click del tasto sinistro sull'albero del modello.

Nelle singole pagine di ogni funzionalità verrà descritto il contenuto del pannello contestualizzato.

>Se il nodo selezionato non prevede configurazione nel pannello di configurazione vengono presentate delle istruzioni semplici da cui è stato tratto questo wiki.

#Area di test
L'area di test permette di testare l'efficacia del segmentatore su un testo.
Il testo può essere inserito direttamente dall'utente nel pannello **Testo Documento**.
Se nel **Pannello Segmentazione** è invece caricato un file, il pannello **Testo Documento** conterrà il testo, sempre modificabile, estratto dal file e il pannello **Testo Formattato** conterrà la versione formattata del file caricato.
Il pannello **HTML** contiene il risultato della segmentazione.

 