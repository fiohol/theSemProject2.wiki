Se avete scelto di utilizzare il server per poter usufruire dei servizi del motore, quello che dovrete integrare nella vostra applicazione è semplicemente il client per accedere ai servizi del server.
Il progetto del Client è stato studiato per permettere agli sviluppatori di utilizzare il un Server remoto come se si trattasse di integrare una libreria locale, senza occuparsi di gestire strutture XML complesse.

Il client è stato pensato come un "driver" da installare in applicazione e da utilizzare. Il numero di librerie a corredo è minimo. Necessita naturalmente del progetto Commons.

***

## Prerequisiti
I prerequisiti per far funzionare il sistema sono
* Commons compilato
* Engine compilato
* Server compilato e correttamente deployato su Tomcat
* Almeno un ambiente sul server attivo
* Client compilato ed integrato nel proprio progetto

***

## Istanziare il client
Come prima cosa è necessario istanziare il client nella propria applicazione. Questa è una operazione che si può fare  una volta per tutte durante il ciclo di vita del software. 
Per istanziare il client è necessario conoscere URL e porta su cui il server gira. Non serve specificare nessun protocollo. Può essere utilizzato sia il nome che l'indirizzo IP.
```java
SemClientService scs = new SemClientService("localhost:8084");
```
Per ottenere la lista di "istanze" che sono attive sul server la chiamata è
```java
String[] servers = scs.getServers();
```
Il nome del "server" ovvero dell'istanza deve essere sempre utilizzato come parametro quando si chiedono servizi al server.
```java
String server = servers[0]; 
```
A questo punto tutto è molto semplice perché non ci si deve preoccupare di istanziare Parser, Classificatori, Segmentatori etc. Tutto è gestito dal server. Lato client ci si deve preoccupare solo di chiedere servizi.

***

## Parser
Il parser è quella componente dell'Engine che permette di estrarre testo dai documenti.
E' stata implementata integrando il progetto [Apache Tika - a content analysis toolkit] (https://tika.apache.org/)

A questo punto si è pronti per richiedere servizi a questo oggetto.
Se voglio il testo a partire da un file mi basta semplicemente fare
```java
String text = scs.getText(servers, new File("C:\\esempi\\esempio.docx"));
```
Naturalmente la cartella "C:\esempi" del client deve essere conosciuta con lo stesso nome anche dal server.
Se client e server risiedono su macchine diverse, è possibile interrogare il server non passando il file ma passando un byte[] del contenuto del file. La stessa operazione presentata precedentemente può essere fatta nel seguente modo:
```java
String text = scs.getText(servers, content);
```
Dove **content** è un byte[] che può essere ottenuto come:
```java
RandomAccessFile raf = new RandomAccessFile(file, "r");
byte[] content = new byte[(int) raf.length()];
raf.read(content);
raf.close();
```
Se voglio sapere la lingua in cui è scritto il testo mi basta fare
```java
String language = scs.getLanguage(server, text);
```
Se volessi avere la vista formatta (Html) di un testo mi basta fare
```java
String formattedText = scs.getFormattedHtml(server, new File("C:\\esempi\\esempio.docx"));
```
oppure:
```java
String formattedText = scs.getFormattedHtml(server, content);
```
Il file in Input può essere uno qualsiasi dei file trattati da Tika. Se avete installato anche il software di OCR può essere anche un'immagine o un PDF contenente immagini.

***

## Classificatore
Per ottenere la struttura di classificazione posso chiedere:
```java
NodeData root = scs.getClassificationTree(server);
```
Se voglio classificare un testo mi basta fare:
```java
List<ClassificationPath> cps = scs.getClassifications(server, "testo da classificare");
```
Se voglio classificare un file:
```java
List<ClassificationPath> cps = scs.getClassifications(server, new File("C:\\esempi\\esempio.docx"));
```
Se voglio classificare un contenuto:
```java
List<ClassificationPath> cps = scs.getClassifications(server, content);
```
Dato che posso avere più di una classificazione il risultato è una lista. 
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

Il modello deve essere scritto con il configurator. Normalmente si trova nella stessa cartella dell'indice.
Se voglio segmentare un testo (senza classificare) mi basta fare:
```java
json = scs.getSegmentation(server, text);
```
oppure in HTML:
```java
String html = scs.getFormattedHtml(server, text);
```
un file:
```java
json = scs.getSegmentation(server, new File("C:\\esempi\\esempio.docx"));
```
oppure in HTML:
```java
String html = scs.getFormattedHtml(server, new File("C:\\esempi\\esempio.docx"));
```
un contenuto:
```java
json = scs.getSegmentation(server, content);
```
oppure in HTML:
```java
String html = scs.getFormattedHtml(server, content);
```
***

## Timeline
Le informazioni di Duration sono inserite all'interno del JSON o nell'HTML risultanti dalla segmentazione.

***

## Immagini e contenuti
Immagini e contenuti extra sono binari presenti nei file originari. La loro estrazione è un processo parallelo perché, specie per i PDF il processo potrebbe essere lento. Per avere un'immagine la cosa più semplice è chiederla al parser chiedendo di avere il contenuto di tipo immagine più grande 
```java
BufferedImage image = scs.getPicture(server, new File("C:\\esempi\\esempio.docx"));
```
da un contenuto:
```java
BufferedImage image = scs.getPicture(server, content);
```
Buffer image è un oggetto swing che può essere usato per fare streaming delle immagini.
Da una BufferedImage si può salvare facilmente una immagine
```java
File outputfile = new File("image.jpg");
ImageIO.write(image, "jpg", outputfile);
```
Se si vogliono tutti i contenuti sottoforma di byte
```java
Map<String, byte[]> map = scs.getImages(servers[i], new File("C:\\esempi\\esempio.docx"));
```
oppure a partire dal contenuto:
```java
Map<String, byte[]> map = scs.getImages(servers[i], content);
```
Il primo parametro della mappa è un fileName fittizio con tanto di estensione. In base all'estensione si può capire il tipo di contenuto

***

## Tag Cloud
Il tagcloud può essere chiamato su un testo o su un insieme di testi.
```java
Cloud c = scs.tagCloud(server, text, 100);
List<Tag> tags = c.allTags();
for (Tag t : tags) {
   System.out.println(t.getName() + " " + t.getLink() + " " + t.getScore() + " " + t.getWeight());
}
```
Per maggiori dettagli, fate riferimento alla pagina dove viene spiegato come integrare la parte server.

## Rank
Il rank può essere istanziato nel server, aggiungendo o rimuovendo valutatori sul server di riferimento.
Per aggiungere un rank:
```java
scs.addEvaluation(server, "test", "Nome_Cattura", IRankEvaluator.EQUALS, "M", 0, 0, 0, "", 100);
```
Per togliere un rank:
```java
scs.clearEvaluations(server, "test");
```
I risultati della valutazione sono inclusi nel JSON o nell'HTML risultanti dalla segmentazione.

## Informazioni del server
Per avere informazioni del server basta utilizzare il metodo:
```java
scs.getServerDetails(server);
```

