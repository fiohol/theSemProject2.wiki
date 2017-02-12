Se avete scelto di utilizzare il server per poter usufruire dei servizi del motore, quello che dovrete integrare nella vostra applicazione è semplicemente il client per accedere ai servizi del server.
Il progetto del Client è stato studiato per permettere agli sviluppatori di utilizzare il un Server remoto come se si trattasse di integrare una libreria locale, senza occuparsi di gestire strutture XML complesse.

Il client è stato pensato come un "driver" da installare in applicazione e da utilizzare. Il numero di librerie a corredo è minimo. Necessita naturalmente del progetto Commons.

## Prerequisiti
I prerequisiti per far funzionare il sistema sono
* Commons compilato
* Engine compilato
* Server compilato e correttamente deployato su Tomcat
* Almeno un ambiente sul server attivo
* Client compilato ed integrato nel proprio progetto

## Istanziare il client
Come prima cosa è necessario istanziare il client nella propria applicazione. Questa è una operazione che si può fare  una volta per tutte durante il ciclo di vita del software. 
Per istanziare il client è necessario conoscere URL e porta su cui il server gira. Non serve specificare nessun protocollo. Può essere utilizzato sia il nome che l'indirizzo IP.

`SemClientService scs = new SemClientService("localhost:8084");`

Per ottenere la lista di "istanze" che sono attive sul server la chiamata è

`String[] servers = scs.getServers();`

Il nome del "server" ovvero dell'istanza deve essere sempre utilizzato come parametro quando si chiedono servizi al server.

`String server = servers[0]; `

A questo punto tutto è molto semplice perché non ci si deve preoccupare di istanziare Parser, Classificatori, Segmentatori etc. Tutto è gestito dal server. Lato client ci si deve preoccupare solo di chiedere servizi.

## Parser
Il parser è quella componente dell'Engine che permette di estrarre testo dai documenti.
E' stata implementata integrando il progetto [Apache Tika - a content analysis toolkit] (https://tika.apache.org/)

A questo punto si è pronti per richiedere servizi a questo oggetto.
Se voglio il testo a partire da un file mi basta semplicemente fare

`String text = scs.getText(servers, new File("C:\\esempi\\esempio.docx"));`

Naturalmente la cartella "C:\esempi" del client deve essere conosciuta con lo stesso nome anche dal server.
Se client e server risiedono su macchine diverse, è possibile interrogare il server non passando il file ma passando un byte[] del contenuto del file. La stessa operazione presentata precedentemente può essere fatta nel seguente modo:

`String text = scs.getText(servers, content);`

Dove **content** è un byte[] che può essere ottenuto come:

`RandomAccessFile raf = new RandomAccessFile(file, "r");`
`byte[] content = new byte[(int) raf.length()];`
`raf.read(content);`
`raf.close();`

Se voglio sapere la lingua in cui è scritto il testo mi basta fare

`String language = scs.getLanguage(server, text);`

Se volessi avere la vista formatta (Html) di un testo mi basta fare

`String formattedText = scs.getFormattedHtml(server, new File("C:\\esempi\\esempio.docx"));`

oppure 

`String formattedText = scs.getFormattedHtml(server, content);`

Il file in Input può essere uno qualsiasi dei file trattati da Tika. Se avete installato anche il software di OCR può essere anche un'immagine o un PDF contenente immagini.

## Classificatore
Per ottenere la struttura di classificazione posso chiedere:

`NodeData root = scs.getClassificationTree(server);`

Se voglio classificare un testo mi basta fare:

`List<ClassificationPath> cps = scs.getClassifications(server, "testo da classificare");`

Se voglio classificare un file:

`List<ClassificationPath> cps = scs.getClassifications(server, new File("C:\\esempi\\esempio.docx"));`

Se voglio classificare un contenuto:

`List<ClassificationPath> cps = scs.getClassifications(server, content);`

Dato che posso avere più di una classificazione il risultato è una lista. 

`for (ClassificationPath cp : cps) {`

Per la versione compatta posso usare:

`  System.out.println(cp.toSmallClassString());`

Per la versione compatta ma con le %

`  System.out.println(cp.toSmallString()); `

Per la versione completa del classification path

`  System.out.println(cp.toString());`

Per avere il path di classificazione

`  String[] path = cp.getPath(); `

Per avere i punteggi di ogni livello

`  double[] score = cp.getScore(); `

Per avere la tecnologia di classificazione utilizzata

`  String technology = cp.getTechnology(); 
}
`

## Segmentatore
Il segmentatore può funzionare autonomamente o abbinato al classificatore. Il classificatore viene attivato se nel file di segmentazione c'è un segmento marcato come classificabile (la configurazione è fatta attraverso il Configurator).

Il modello deve essere scritto con il configurator. Normalmente si trova nella stessa cartella dell'indice.
Se voglio segmentare un testo (senza classificare) mi basta fare:

`json = scs.getSegmentation(server, text);`

un file:

`json = scs.getSegmentation(server, new File("C:\\esempi\\esempio.docx"));`

un contenuto:

`json = scs.getSegmentation(server, content);`

## Timeline
Come fare ad avere una timeline. Basta passare il risultato della segmentazione.

`String htmlTimeline = SegmentationUtils.getHtmlDurations(results);`

L'html viene costruito in modo molto semplice. Se non si vuole usare l'html generato si può usare la Duration

`DurationsMap durations = DurationsMap.getDurations(results);`

Una volta che si ha la duration si possono fare le varie operazioni. Prima di tutto si possono estrarre le chiavi (ovvero le prime due colonne della tabella). La prima colonna è la tipologia, la seconda colonna è il valore.

`List<Pair<String, String>> keys = durations.keySet();`

Per avere l'elenco degli anni basta chiederli alla duration. Un metodo analogo fornisce l'elenco dei mesi

`List<String> years = durations.getYearsList();`

A questo punto ho la possibilità di definire tutte le colonne quindi mi basta scorrere per riga e vedere per ogni colonna cosa posso scrivere
        
`for (Pair<String, String> key : keys) {`

Qui so se l'esperienza in questione era abiliatata per l'anno

`Set<String> enabledYears = durations.getYears(key);`
`for (String year : years) { `

Scorro gli anni e faccio vedere se l'esperienza è ok...

`if (enabledYears.contains(year))
Do something
}
}
`

## Immagini e contenuti
Immagini e contenuti extra sono binari presenti nei file originari. La loro estrazione è un processo parallelo perché, specie per i PDF il processo potrebbe essere lento. Per avere un'immagine la cosa più semplice è chiederla al parser chiedendo di avere il contenuto di tipo immagine più grande 

`BufferedImage image = dp.getLargestImageFromFile(new File("C:\\esempi\\esempio.docx"));`

Buffer image è un oggetto swing che può essere usato per fare streaming delle immagini.

Da una BufferedImage si può salvare facilmente una immagine

`File outputfile = new File("image.jpg");`
`ImageIO.write(image, "jpg", outputfile);`

Se si vogliono tutti i contenuti sottoforma di byte

`Map<String, byte[]> map = dp.getInlinesContentFromFile(new File("C:\\esempi\\esempio.docx"));`

Il primo parametro della mappa è un fileName fittizio con tanto di estensione. In base all'estensione si può capire il tipo di contenuto

## Tag Cloud
IL tag cloud è stato pensato per fare tagcloud su un testo o su più testi. La struttura è tread safe quindi può essere usata anche su più processi in parallelo. Per fare tagcloud per prima cosa si deve instanziare l'oggetto che conterrà la relazione parole, frequenze

`TagCloudResults result = new TagCloudResults();`

Se voglio fare un lavoro su un solo documento mi basta prendere il testo del documento e la sua lingua. Poi prosso prendermi l'analizzatore sintattico dal motore di classificazione.

`MyAnalyzer analyzer = me.getAnalyzer(language);`

Quindi tokenizzare il testo attraverso il Tokenizer

`Tokenizer.getTagClasses(result, text, "", analyzer);`

In result troverò i risultati. Se voglio tokenizzare più di un documento mi basta inizializzare il "result" una volta e poi ciclicamente chiamare il tokenizer

`        for (int i = 0; i < 100; i++) {`
            `Tokenizer.getTagClasses(result, "testo dell'i.esimo documento", "Identificativo_del_documento", analyzer);`
        `}`

Una volta ottenuto il result posso chiedere il Cloud (in formato OpenCloud). Il 100 passato come parametro identifica il numero massimo di tag che si vogliono. Se ci sono tanti documenti un numero ragionevole è tra i 150 e i 200. Su un documento singolo 50 dovrebbe essere ok.

`        Cloud cloud = result.getCloud(100);`
        `for (Tag tag : cloud.tags()) {`
            `String parolaDaStampare = tag.getName();`

Poi c'è lo score che può essere int, double, normalizzato o no

`            int normScoreInt = tag.getNormScoreInt();`
            `double normScoreDouble = tag.getNormScore();`
            `int scoreInt = tag.getScoreInt();`

E se serve anche il peso

`            double weigth = tag.getWeight(); `

I pesi possono essere usati per la grandezza del carattere ma possono essere usati anche per la colorazione in funzione dell'algoritmo di presentazione che si decide di scegliere.

L'oggetto Tag Class contiene una serie di info aggiuntive oltre la frequenza

`            TagClass tc = result.getTagClass(tag);`

Ad esempio l'elenco di tutti i documentId che afferiscono a quel tag specifico

`            Set<String> docIds = tc.getDocumentsId();`

Oppure l'elenco delle parole che sono state normalizzate nel tag (ad esempio Consulenza e Consulenze sono sotto Consulenza)

`            String toolTip = tc.getWordsString();`
            `if (docIds.size() > 1) {`
                `//DO Something (tipo metto il link)...`
            `}`

Faccio qualche cosa del tag tipo stamparlo a video....

