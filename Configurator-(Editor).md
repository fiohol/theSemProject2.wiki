Il configurator è l'editor grafico per configurare il motore di classificazione e di segmentazione.
L'editor permette infatti di configurare e gestire:
- gli indici di classificazione del classificatore Apache Lucene
- il file di configurazione del segmentatore
- le configurazioni dei datasource di arricchimento

L'editor agisce anche da "vestito grafico" del motore. Questo permette di utilizzare l'editor come strumento Client per utilizzare il motore per scopi molto limitati.

Il sorgente dell'editor può essere molto utile per chi intenda integrare direttamente il motore nel suo sistema perché fornisce una serie interessante di esempi di utilizzo funzionante.
# Prerequisiti
I prerequisiti per utilizzare l'editor sono:
- Commons compilato
- Engine compilato
- Configurator compilato

La compilazione del Configurator da luogo ad un jar che ricerca tutte le sue dipendenze nella sottocartella .\lib.
L'editor può essere fatto partire semplicemente cliccando due volte sul jar generato.
Per usi intensivi si consiglia di creare un piccolo script di start al fine di aumentare la memoria heap a disposizione dell'applicazione.
```
java -Xmx6G -Xms6G -XX:+UseCompressedOops -jar openSem-configurator-1.0.jar
```
# La struttura del Configurator Editor
Il configurator è contemporanamente un tool di:
- Uno strumento di configurazione del motore di classificazione
- Uno strumento di configurazione del motore di segmentazione
- Uno strumento di lavoro
- Uno strumento di test e demo

Tutte le funzionalità messe a disposizione dell'editor sono state pensate per gestire queste aree.

Le varie funzionalità sono nate in tempi diversi, con scopi diversi.
Fin dall'inizio si è pensato allo strumento come ad uno strumento di test per testare la qualità della classificazione bayesiana a partire da un indice di esempi, attraverso il motore di Apache Lucene. Lo strumento si è evoluto nel tempo integrando varie estensioni con lo scopo di dare massima copertura a tutte le funzionalità.

# Avvio dell'applicazione
All'avvio dell'applicazione appare quella che è la consolle di lavoro che permette di gestire documenti da segmentare e classificare.
La pagina iniziale presenta il pannello dello Storage. 

![HomePage](primaPagina.png)

Definiamo Storage un insieme di documenti (files) che si intende processare attraverso il motore.

## Inserimento della configurazione
La prima cosa da fare per iniziare ad utilizzare il Configurator è l'inizializzazione del sistema: dire al sistema dove si trova la cartella dell'indice e dire dove si trova la cartella dove il sistema OCR (Se installato) salva i suoi file di scambio.
Per inizializzare il sistema è sufficiente fare click sul pulsante "Configurazione" in alto a destra.

![](books.png) **Configurazione**

Si apre una popup che permette di inserire percorso dell'indice e percorso dell'OCR (non obbligatorio).

> Nota: Il sistema ricorda le ultime selezioni effettuate. Questo significa che alla riapertura del Configurator le impostazioni risulteranno quelle compilate all'ultimo utilizzo.

Per inizializzare il sistema basta fare click sul pulsante "Inizializza".

![Pannello Configurazione](cfgPanel.png)

Nel pannello esistono anche due flag:
- Solo segmentatore: Se selezionato il sistema non inizializza il classificatore bayesiano
- Reindex: Se selezionato il sistema ricostruisce l'indice di lucene durante l'inizializzazione. Questo porta ad un rallentamento dell'attività ma ha come vantaggio la ricostruzione ottimizzata dell'indice di lucene.

Una volta cliccato il pulsante "Inizializza" diventa attivo il pannello denominato "System" (ultimo a destra) dove viene sempre presentato il log di sistema


Una volta inizializzato il sistema, il Configurator è pronto per essere utilizzato.

# Strumenti e pannelli
L'editor è stato pensato come una collezione di Pannelli di lavoro. 
Ad ogni pannello corrisponde uno specifico scopo ed una specifica funzionalità.
La barra dei pulsanti in alto permette di gestire le funzionalità trasversali del configuratore.

![Pannello Superiore](topPanel.png)

>Nota: I pulsanti della barra superiore non sono attivi fintantoché il sistema non è inizializzato.

## Barra Superiore
I pulsanti contenuti nella barra superiore rappresentaziono funzionalità trasversali del configuratore.
I pulsanti e i controli sono:

![](books.png) **Configurazione**: per aprire il pannello di configurazione ed inizializzare il sistema

![](disk.png) **Salva Storage**: per salvare il lavoro in formato .ser (oggetto java serializzato)

![](doc_resize.png) **Segmenta e Classifica**: applica le regole di segmentazione a tutti i documenti presenti nel pannello Storage e applica la classificazione a tutti i segmenti ottenuti dalla segmentazione

![](text_indent.png) **Segmenta**: applica le regole di segmentazione a tutti i documenti presenti nel pannello Storage

![](zone_money.png) **Rank**: apre il pannello per configurare i parametri di ranking

![](bomb.png) **Interrompi**: Interrompe una azione di classificazione o segmentazione in corso (si attiva solo se c'è attiva una operazione lunga)

![](ruler_crop.png) **Livello di classificazione**: Permette di scegliere il livello dell'albero da cui il sistema di classificazione deve partire a classificare

![](inbox.png) **Fattore K**: fattore K per il classificatore KNN

![](ui_saccordion.png) **Peso istruzione**: Quando dal pannello Segmentazione o dal pannello indice si identifica un testo che deve essere usato come esempio per il classificatore bayesiano il testo viene utilizzato tante volte quanto il fattore di istruzione. Questo significa che se il fattore è 10 ogni documento darà vita a 10 esempi nell'indice.

![](cog.png) **Processori**: Definisce il livello di parallelismo che l'applicazione deve tenere

**Memoria**: Da lo stato attuale della memoria

![](compass.png) **Garbage Collector**: Permette di forzare un GC

## Pannello Storage
Come già detto il pannello storage permette di gestire un insieme di documenti da segmentare e classificare.
Ogni documento letto verrà segmentato dal sistema secondo la configurazione inserita nel "Model Editor" ed ogni segmento marcato come classificabile verrà classificato attraverso il classificatore Bayesiano.
>Questo è uno strumento che rientra nella categoria degli Strumenti di Lavoro.

Maggiori dettagli alla pagina del [Pannello Storage] (https://github.com/fiohol/theSemProject2/wiki/Pannello-Storage)

## Pannello Segmenti
Il pannello segmenti permette di lavorare sui segmenti generati dalla segmentazione dei documenti presenti nel pannello di storage.
Come già detto, non è il documento ad essere classificato ma lo sono i suoi segmenti. Attraverso questo pannello è possibile verificare la qualità della segmentazione e la qualità della classificazione dei singoli segmenti.
E' possibile inoltre utilizzare i segmenti stessi come istruzione dell'albero delle categorie di classificazione, gestire l'albero, creare nuove categorie o rimuovere le esistenti
>Questo è uno strumento che rientra nella categoria degli Strumenti di Lavoro. In parte è anche uno Strumento di Configurazione di Classificatore e Segmentatore

Maggiori dettagli alla pagina del [Pannello Segmenti](https://github.com/fiohol/theSemProject2/wiki/Pannello-Segmenti)

## Pannello Cambiamenti
Il pannello Cambiamenti permette di tenere traccia dei cambiamenti che si verificano a livello di segmentazione, classificazione, cattura valori tra un ciclo e l'altro di segmentazione.
Si supponga di aver segmentato e classificato uno storage. Si supponga di aver lavorato nel pannello segmenti e di aver agito sull'indice di Lucene. Si supponga infine di aver raffinato alcune regole nel "Model Editor".
Alla pressione del tasto "Segmenta e Classifica" necessariamente alcune cose varieranno. Nel pannello Cambiamenti tutto ciò che cambia viene evidenziato.
>Questo è uno strumento che rientra nella categoria degli Strumenti di Lavoro

Maggiori dettagli alla pagina del [Pannello Cambiamenti] (https://github.com/fiohol/theSemProject2/wiki/Pannello-Cambiamenti)

## Pannello Copertura Catture
Il pannello sintetizza a livello di Documento e di Segmento il tipo e i valori dei dati catturati attraverso le configurazioni inserite nel Model Editor, applicando la tecnica del Pattern Matching.
>Questo è uno strumento che rientra nella categoria degli Strumenti di Lavoro.

Maggiori dettagli alla pagina del [Pannello Copertura Catture] (https://github.com/fiohol/theSemProject2/wiki/Pannello-Copertura-Catture)

## Pannello di Classificazione
In questo strumento interattivo è possibile inserire una descrizione libera e verificarne la classificazione.
Si tratta di uno strumento molto utile per testare il comportamento del classificatore di Lucene e per fare qualche piccola Demo di Prodotto.
>Questo è uno strumento che rientra nella categoria degli Strumenti di Test e Demo.

Maggiori dettagli nella pagina del [Pannello di Classificazione] (https://github.com/fiohol/theSemProject2/wiki/Pannello-di-Classificazione)

## Pannello di Segmentazione
In questo strumento interattivo è possibile verificare gli effetti della segmentazione e della classificazione su un singolo Documento a partire da un file o da un testo.
E' possibile anche elaborare in modalità batch il contenuto di una intera cartella.
>Questo è uno strumento che rientra nella categoria degli Strumenti di Test e Demo.

Maggiori dettagli nella pagina del [Pannello di Segmentazione]
(https://github.com/fiohol/theSemProject2/wiki/Pannello-di-Segmentazione)

## Pannello di Model Editor
Il Model Editor è uno strumento che permette di configurare il sistema di Segmentazione ed estrazione valori attraverso pattern matching.
### Modello
Un modello è un insieme di regole che permettono di segmentare (dividere) un documento ed estrarre informazioni.
Le regole sono espresse attraverso espressioni regolari che costituiscono i così detti pattern pattern. 
Il pattern matching è l'azione di controllo della presenza di un certo pattern all'interno di una stringa di caratteri.
In un modello si trovano dizionari, tabelle, segmenti, catture e dataproviders con le loro relazioni.
>Questo è uno strumento che rientra nella categoria degli Strumenti di Configurazione Segmentatore

Maggiori dettagli nella pagina del [Model Editor](https://github.com/fiohol/theSemProject2/wiki/Pannello-di-Model-Editor)

## Pannello di Gestione Indice
Costituito da tre sottopannelli la funzionalità permette di configurare e manutenere l'indice di lucene utilizzato dal classificatore.
Dato che il sistema gestisce contemporanamente più lingue, il pannello permette di agire su ogni indice di ogni lingua.
### Stopwords
Il sottopannello Stopwords permette di gestire le parole di scarto per la lingua selezionata
### Documenti Indice
Il sottopannello permette di visualizzare, filtrare e cancellare (o spostare) i documenti che sono presenti nell'indice e che agiscono da esempio di classificazione per il motore Bayesiano.
### Costruzione Indice
Attraverso questa funzionalità è possibile istruire massivamente un indice di Lucene a partire da un foglio Excel strutturato.
>Questo è uno strumento che rientra nella categoria degli Strumenti di Configurazione Classificatore

Maggiori dettagli nella pagina del [Pannello Gestione Indice](https://github.com/fiohol/theSemProject2/wiki/Pannello-di-Gestione-Indice)

## Pannello System
Il pannello di sistema è un pannello per la visualizzazione del log e degli eventi di sistema.
Nella barra dei pulsanti sono presenti i pulsanti per:
- ![](chart_curve.png) **Info Sistema**: Ottenere le info di sistema sul log
- ![](compass.png) **Garbage collector**: Forzare il garbage collector



