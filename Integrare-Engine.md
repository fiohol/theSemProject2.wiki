Se avete scelto di integrare direttamente l'Engine nel vostro progetto, sappiate che grazie a questa scelta potrete accedere ai servizi offerti dal motore attraverso API. Questo vi permetterà di avere un ambiente integrato e veloce ed un accesso diretto a tutti i metodi. Dall'altra parte ricordate che questo significa far girare il motore nella stessa VM della vostra applicazione e che dovrete portare con voi tutte le librerie di cui il motore necessita.
Prestate attenzione ad eventuali problemi di compatibilità.

Una volta inserite tutte le librerie di Engine nel vostro progetto sarete pronti per interrogare direttamente il motore.

Di seguito alcuni esempi su come utilizzare i metodi più comuni direttamente tramite API.

***

## Prerequisiti
I prerequisiti per far funzionare il sistema sono
* Commons compilato
* Engine compilato
* Almeno un indice istruito e regole di segmentazione create

***

## Parser
Il parser è quella componente dell'Engine che permette di estrarre testo dai documenti.
E' stata implementata integrando il progetto [Apache Tika - a content analysis toolkit] (https://tika.apache.org/)

La prima cosa da fare è istanziare il parser. Lo si può fare una volta per tutte all'inizializzazione del software.
```java
DocumentParser dp = new DocumentParser();
```

A questo punto si è pronti per richiedere servizi a questo oggetto.
Se voglio il testo a partire da un file mi basta semplicemente fare
```java
String text = dp.getTextFromFile(new File("C:\\esempi\\esempio.docx"),"");
```
Se voglio sapere la lingua in cui è scritto il testo mi basta fare
```java
String language = dp.getLanguageFromText(text);
```
Se volessi avere la vista formatta (Html) di un testo mi basta fare
```java
String formattedText = dp.getHtmlFromFile(new File("C:\\esempi\\esempio.docx"));
```
Il file in Input può essere uno qualsiasi dei file trattati da Tika. Se avete installato anche il software di OCR può essere anche un'immagine o un PDF contenente immagini.

***

## Classificatore
Per istanziare il classificatore (posso farlo una sola volta nel ciclo di vita del software)
```java     
MulticlassEngine me = new MulticlassEngine();
```
Per istruire il classificatore devo passargli un indice di lucene, Dizionario delle stop words, lingua dell'analizzatore sintattico e fattore K del classificatre KNN
```java
String indexFolder = "C:\\esempi\\indiceDiLucene";
int knnFactor = 1;
```
L'inizializzazione può essere fatta una volta per tutte nel ciclo di vita del programma
```java
me.init(indexFolder, knnFactor);
```
Se voglio classificare il documento mi basta fare:
```java
List<ClassificationPath> cps = me.bayesClassify(text, dp.getLanguageFromText(text));
```
Dato che posso avere più di una classificazione il risultato è una lista. Notate come la lingua del classificatore (secondo parametro) può essere facilmente estratta dal testo originario, semplicemente utilizzando il parser.
```java
for (ClassificationPath cp : cps) {
```
Per la versione compatta posso usare:
```java
  System.out.println(cp.toSmallClassString());
```
Per la versione compatta ma con le %
```java
  System.out.println(cp.toSmallString()); 
```
Per la versione completa del classification path
```java
  System.out.println(cp.toString());
```
Per avere il path di classificazione
```java
  String[] path = cp.getPath();
```
Per avere i punteggi di ogni livello
```java
  double[] score = cp.getScore();
```
Per avere la tecnologia di classificazione utilizzata
```java
  String technology = cp.getTechnology();
}
```

***

## Segmentatore
Il segmentatore può funzionare autonomamente o abbinato al classificatore. Il classificatore viene attivato se nel file di segmentazione c'è un segmento marcato come classificabile (la configurazione è fatta attraverso il Configurator).
Come Parser e Classificator anche questo può essere instanziato una volta per tutte
```java
SegmentEngine se = new SegmentEngine();
```
Il modello deve essere scritto con il configurator. Normalmente si trova nella stessa cartella dell'indice, ma ovviamente, potete dire al sistema di usare il file di configurazione della segmentazione che più preferite:
```java
String model = "C:\\esempi\\segment.xml";
```
La prima cosa da fare è inizializzare il segmentatore. Posso reinizializzarlo quante volte voglio. Con l'inizializzazione il sistema calcola e ottimizza i pattern delle espressioni regolari.
```java
se.init(model, me);
```
Se voglio segmentare un testo (senza classificare) mi basta fare:
```java
Map<SegmentConfiguration, List<SegmentationResults>> results = se.getSegments(text, dp.getLanguageFromText(text));
```
Se voglio segmentare e classificare i segmenti marcati come classificabili:
```java
Map<SegmentConfiguration, List<SegmentationResults>> results2 = se.getSegments(text, me, dp.getLanguageFromText(text));
```
Passare i risultati non è immediato. Ma ci sono delle utilities per farlo. Per avere il tagging in HTML
```java
String html = SegmentationUtils.getHtml(results, language);
```
Per avere in JSON gerarchico
```java
JSONObject document = SegmentationUtils.getDocument(document, results2);
```
In ogni caso basta visualizzare il sorgente di **SegmentsUtils** per vedere come trattare i result.

***

## Timeline
Come fare ad avere una timeline. Basta passare il risultato della segmentazione.
```java
String htmlTimeline = SegmentationUtils.getHtmlDurations(results);
```
L'html viene costruito in modo molto semplice. Se non si vuole usare l'html generato si può usare la Duration
```java
DurationsMap durations = DurationsMap.getDurations(results);
```
Una volta che si ha la duration si possono fare le varie operazioni. Prima di tutto si possono estrarre le chiavi (ovvero le prime due colonne della tabella). La prima colonna è la tipologia, la seconda colonna è il valore.
```java
List<Pair<String, String>> keys = durations.keySet();
```
Per avere l'elenco degli anni basta chiederli alla duration. Un metodo analogo fornisce l'elenco dei mesi
```java
List<String> years = durations.getYearsList();
```
A questo punto ho la possibilità di definire tutte le colonne quindi mi basta scorrere per riga e vedere per ogni colonna cosa posso scrivere
```java        
for (Pair<String, String> key : keys) {
```
Qui so se l'esperienza in questione era abiliatata per l'anno
```java
   Set<String> enabledYears = durations.getYears(key);
   for (String year : years) { 
```
Scorro gli anni e faccio vedere se l'esperienza è ok...
```java
   if (enabledYears.contains(year))
      Do something
   }
}
```

***

## Immagini e contenuti
Immagini e contenuti extra sono binari presenti nei file originari. La loro estrazione è un processo parallelo perché, specie per i PDF il processo potrebbe essere lento. Per avere un'immagine la cosa più semplice è chiederla al parser chiedendo di avere il contenuto di tipo immagine più grande 
```java
BufferedImage image = dp.getLargestImageFromFile(new File("C:\\esempi\\esempio.docx"));
```
Buffer image è un oggetto swing che può essere usato per fare streaming delle immagini.
Da una BufferedImage si può salvare facilmente una immagine
```java
File outputfile = new File("image.jpg");
ImageIO.write(image, "jpg", outputfile);
```
Se si vogliono tutti i contenuti sottoforma di byte
```java
Map<String, byte[]> map = dp.getInlinesContentFromFile(new File("C:\\esempi\\esempio.docx"));
```
Il primo parametro della mappa è un fileName fittizio con tanto di estensione. In base all'estensione si può capire il tipo di contenuto

***

## Tag Cloud
IL tag cloud è stato pensato per fare tagcloud su un testo o su più testi. La struttura è tread safe quindi può essere usata anche su più processi in parallelo. Per fare tagcloud per prima cosa si deve instanziare l'oggetto che conterrà la relazione parole, frequenze
```java
TagCloudResults result = new TagCloudResults();
```
Se voglio fare un lavoro su un solo documento mi basta prendere il testo del documento e la sua lingua. Poi prosso prendermi l'analizzatore sintattico dal motore di classificazione.
```java
MyAnalyzer analyzer = me.getAnalyzer(language);
```
Quindi tokenizzare il testo attraverso il Tokenizer
```java
Tokenizer.getTagClasses(result, text, "", analyzer);
```
In result troverò i risultati. Se voglio tokenizzare più di un documento mi basta inizializzare il "result" una volta e poi ciclicamente chiamare il tokenizer
```java
for (int i = 0; i < 100; i++) {
   Tokenizer.getTagClasses(result, "testo dell'i.esimo documento", "Identificativo_del_documento", analyzer);
}
```
Una volta ottenuto il result posso chiedere il Cloud (in formato OpenCloud). Il 100 passato come parametro identifica il numero massimo di tag che si vogliono. Se ci sono tanti documenti un numero ragionevole è tra i 150 e i 200. Su un documento singolo 50 dovrebbe essere ok.
```java
Cloud cloud = result.getCloud(100);
for (Tag tag : cloud.tags()) {
   String parolaDaStampare = tag.getName();
```
Poi c'è lo score che può essere int, double, normalizzato o no
```java
   int normScoreInt = tag.getNormScoreInt();
   double normScoreDouble = tag.getNormScore();
   int scoreInt = tag.getScoreInt();
```
E se serve anche il peso
```java
   double weigth = tag.getWeight(); 
```
I pesi possono essere usati per la grandezza del carattere ma possono essere usati anche per la colorazione in funzione dell'algoritmo di presentazione che si decide di scegliere.

L'oggetto Tag Class contiene una serie di info aggiuntive oltre la frequenza
```java
   TagClass tc = result.getTagClass(tag);
```
Ad esempio l'elenco di tutti i documentId che afferiscono a quel tag specifico
```java
   Set<String> docIds = tc.getDocumentsId();
```
Oppure l'elenco delle parole che sono state normalizzate nel tag (ad esempio Consulenza e Consulenze sono sotto Consulenza)
```java
   String toolTip = tc.getWordsString();
   if (docIds.size() > 1) {
      //DO Something (tipo metto il link)...
   }
}
```
Faccio qualche cosa del tag tipo stamparlo a video....