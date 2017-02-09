Il client è una libreria che permette a qualsiasi applicazione di interrogare il server senza preoccuparsi dello strato di comunicazione e di mappatura delle classi.

Questa libreria è stata concepita per poter lavorare con il minimo numero di librerie possibili ed essere facilmente integrata in progetti custom.

Se uno sviluppatore desidera integrare il motore ha così tre possibilità:
* Importare [engine](https://github.com/fiohol/theSemProject2/wiki/Engine) (e tutte le sue librerie) nel suo progetto. Le chiamate sono attraverso API e il tutto può girare nella stessa VM
* Installare il [server](https://github.com/fiohol/theSemProject2/wiki/Server) e comunicare direttamente con il server
* Installare il [server](https://github.com/fiohol/theSemProject2/wiki/Server) ed integrare nella propria applicazione il [Client](https://github.com/fiohol/theSemProject2/wiki/Client) (e i [commons](https://github.com/fiohol/theSemProject2/wiki/Commons)) in modo da non dover gestire direttamente la comunicazione

## Esempio di utilizzo
`SemClientService scs = new SemClientService("server:porta"); //Apre il canale con il server`

`String[] servers = scs.getServers(); // Lista dei server`

`for (int i = 0; i < servers.length; i++) { //Per ogni server testa tutti i metodi`

    `File file = new File("C:\\temp\\test.pdf"); //File PDF su cui testare le cose`

    `System.out.println("Test server: " + servers[i]);`

    `System.out.println("Details: " + scs.getServerDetails(servers[i])); //Dettagli sullo stato del server`

    `System.out.println("Lingua(it): " + scs.getLanguage(servers[i], "Uno due tre la peppina fa il caffé")); //Test 
per verificare il riconoscimento della lingua italiana`

    `System.out.println("Lingua(en): " + scs.getLanguage(servers[i], "Not sure which exam to take? Try our online test 
to find out which English exam is right for you. It's quick, free and gives an instant score.")); //Test per 
verificare il riconoscimento dell'inglese`

    `NodeData root = scs.getClassificationTree(servers[i]); //Si fa dare l'albero di classificazione`

    `System.out.println("Albero:\n" + NodeData.getCSVDocument(root)); //Stampa l'albero per righe`

    `System.out.println("Test con file condiviso...");`

    `String text = scs.getText(servers[i], file); //Estrae il testo`

    `System.out.println("Testo: " + text);`

    `System.out.println(scs.getFormattedHtml(servers[i], file)); //Estrae l'HTML formattato`

    `System.out.println(scs.getSegmentation(servers[i], file).toString(4)); //Si fa dare il risultato della 
segmentazione in formato JSON`

    `BufferedImage bufferedImage = scs.getPicture(servers[i], file); //Si fa dare l'immagine principale`

    `File outputfile = new File("C:\\temp\\temp-file-image.jpg");`

    `ImageIO.write(bufferedImage, "jpg", outputfile);`

    `Map<String, BufferedImage> images = scs.getImages(servers[i], file); //Si fa dare tutte le immagini`

    `for (String name : images.keySet()) {`

        `outputfile = new File("C:\\temp\\" + name + "-temp-file-image.jpg");`

        `ImageIO.write(images.get(name), "jpg", outputfile);`

    `}`

    `System.out.println("------------------------------------------------------------------------");`

    `System.out.println("Test con byte[]...");`

    `RandomAccessFile raf = new RandomAccessFile(file, "r");`

    `byte[] content = new byte[(int) raf.length()];`

    `raf.read(content);`

    `raf.close();`

    `text = scs.getText(servers[i], content);`

    `System.out.println("Testo: " + text);`

    `System.out.println(scs.getFormattedHtml(servers[i], content));`

    `System.out.println(scs.getSegmentation(servers[i], content).toString(4));`

    `bufferedImage = scs.getPicture(servers[i], content);`

    `outputfile = new File("C:\\temp\\temp-bytes-image.jpg");`

    `ImageIO.write(bufferedImage, "jpg", outputfile);`

    `images = scs.getImages(servers[i], content);`

    `for (String name : images.keySet()) {`

        `outputfile = new File("C:\\temp\\" + name + "-temp-bytes-image.jpg");`

        `ImageIO.write(images.get(name), "jpg", outputfile);`

    `}`

    `System.out.println("------------------------------------------------------------------------");`

    `System.out.println("Test con testo...");`

    `System.out.println(scs.getFormattedHtml(servers[i], text));`

    `System.out.println(scs.getSegmentation(servers[i], text).toString(4));`

    `List<ClassificationPath> cpl = scs.getClassifications(servers[i], "Lorem ipsum dolor sit amet, consectetur 
adipisci elit, sed eiusmod tempor incidunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrum 
exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur. Quis aute iure 
reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint obcaecat cupiditat non 
proident, sunt in culpa qui officia deserunt mollit anim id est laborum"); //Si fa dare la classificazione sul testo`

    `for (int j = 0; j < cpl.size(); j++) {`

        `System.out.println("\t" + cpl.get(j).toString());`

    `}`

    `Cloud c = scs.tagCloud(servers[i], text, 100); //Fa fare il tagclouding del testo`

    `List<Tag> tags = c.allTags();`

    `for (Tag t : tags) {`

        `System.out.println(t.getName() + " " + t.getLink() + " " + t.getScore() + " " + t.getWeight());`

    `}`

    `List<String> txts = new ArrayList<>();`

    `txts.add(text);`

    `txts.add(text);`

    `txts.add(text);`

    `c = scs.tagCloud(servers[i], txts, 100);`

    `tags = c.allTags();`

    `for (Tag t : tags) {`

        `System.out.println(t.getName() + " " + t.getLink() + " " + t.getScore() + " " + t.getWeight());`

    `}`

    `scs.addEvaluation(servers[i], "test", "Cattura", IRankEvaluator.EQUALS, "M", 0, 0, 0, "", 100); //Inserisce un 
valutatore`

    `System.out.println(scs.getServerDetails(servers[i])); //Controlla i dettagli per vedere se il valutatore va`

    `System.out.println(scs.getSegmentation(servers[i], content).toString(4)); //Si fa dare il risultato in formato 
JSON così si può vedere se c'è il valore del rank`

    `System.out.println(scs.getServerDetails(servers[i])); //Controlla i dettagli`

    `scs.clearEvaluations(servers[i], "test"); //toglie il valutatore`

    `System.out.println(scs.getServerDetails(servers[i])); //Controlla i dettagli`

`}`



## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/client/)