Il client è una libreria che permette a qualsiasi applicazione di interrogare il server senza preoccuparsi dello strato di comunicazione e di mappatura delle classi.

Questa libreria è stata concepita per poter lavorare con il minimo numero di librerie possibili ed essere facilmente integrata in progetti custom.

Se uno sviluppatore desidera integrare il motore ha così tre possibilità:
* Importare [engine](https://github.com/fiohol/theSemProject2/wiki/Engine) (e tutte le sue librerie) nel suo progetto. Le chiamate sono attraverso API e il tutto può girare nella stessa VM
* Installare il [server](https://github.com/fiohol/theSemProject2/wiki/Server) e comunicare direttamente con il server
* Installare il [server](https://github.com/fiohol/theSemProject2/wiki/Server) ed integrare nella propria applicazione il [Client](https://github.com/fiohol/theSemProject2/wiki/Client) (e i [commons](https://github.com/fiohol/theSemProject2/wiki/Commons)) in modo da non dover gestire direttamente la comunicazione

## Esempio di utilizzo

`

try {
            SemClientService scs = new SemClientService("localhost:8084");

            String[] servers = scs.getServers();

            ObjectMapper mapper = new ObjectMapper();

            for (int i = 0; i < servers.length; i++) {

                File file = new File("C:\\temp\\test.pdf");

                System.out.println("Test server: " + servers[i]);

                System.out.println("Details: " + scs.getServerDetails(servers[i]));

                System.out.println("Lingua(it): " + scs.getLanguage(servers[i], "Uno due tre la peppina fa il caffé"));

                System.out.println("Lingua(en): " + scs.getLanguage(servers[i], "Not sure which exam to take? Try our online test to find out which English exam is right for you. It's quick, free and gives an instant score."));

                NodeData root = scs.getClassificationTree(servers[i]);

                System.out.println("Albero:\n" + NodeData.getCSVDocument(root));

                System.out.println("Test con file condiviso...");

                String text = scs.getText(servers[i], file);

                System.out.println("Testo: " + text);

                System.out.println(scs.getFormattedHtml(servers[i], file));

                System.out.println(scs.getSegmentation(servers[i], file).toString(4));

                BufferedImage bufferedImage = scs.getPicture(servers[i], file);

                File outputfile = new File("C:\\temp\\temp-file-image.jpg");

                ImageIO.write(bufferedImage, "jpg", outputfile);

                Map<String, BufferedImage> images = scs.getImages(servers[i], file);

                for (String name : images.keySet()) {

                    outputfile = new File("C:\\temp\\" + name + "-temp-file-image.jpg");

                    ImageIO.write(images.get(name), "jpg", outputfile);

                }

                System.out.println("------------------------------------------------------------------------");

                System.out.println("Test con byte[]...");

                RandomAccessFile raf = new RandomAccessFile(file, "r");

                byte[] content = new byte[(int) raf.length()];

                raf.read(content);

                raf.close();

                text = scs.getText(servers[i], content);

                System.out.println("Testo: " + text);

                System.out.println(scs.getFormattedHtml(servers[i], content));

                System.out.println(scs.getSegmentation(servers[i], content).toString(4));

                bufferedImage = scs.getPicture(servers[i], content);

                outputfile = new File("C:\\temp\\temp-bytes-image.jpg");

                ImageIO.write(bufferedImage, "jpg", outputfile);

                images = scs.getImages(servers[i], content);

                for (String name : images.keySet()) {

                    outputfile = new File("C:\\temp\\" + name + "-temp-bytes-image.jpg");

                    ImageIO.write(images.get(name), "jpg", outputfile);

                }

                System.out.println("------------------------------------------------------------------------");

                System.out.println("Test con testo...");

                System.out.println(scs.getFormattedHtml(servers[i], text));

                System.out.println(scs.getSegmentation(servers[i], text).toString(4));

                List<ClassificationPath> cpl = scs.getClassifications(servers[i], "segretaria di direzione, impegata contabile, addetta al centralino");

                for (int j = 0; j < cpl.size(); j++) {

                    System.out.println("\t" + cpl.get(j).toString());

                }

                Cloud c = scs.tagCloud(servers[i], text, 100);

                List<Tag> tags = c.allTags();

                for (Tag t : tags) {

                    System.out.println(t.getName() + " " + t.getLink() + " " + t.getScore() + " " + t.getWeight());

                }

                List<String> txts = new ArrayList<>();

                txts.add(text);

                txts.add(text);

                txts.add(text);

                c = scs.tagCloud(servers[i], txts, 100);

                tags = c.allTags();

                for (Tag t : tags) {

                    System.out.println(t.getName() + " " + t.getLink() + " " + t.getScore() + " " + t.getWeight());

                }

                scs.addEvaluation(servers[i], "test", "A_Sesso", IRankEvaluator.EQUALS, "M", 0, 0, 0, "", 100);

                System.out.println(scs.getServerDetails(servers[i]));

                System.out.println(scs.getSegmentation(servers[i], content).toString(4));

                System.out.println(scs.getServerDetails(servers[i]));

                scs.clearEvaluations(servers[i], "test");

                System.out.println(scs.getServerDetails(servers[i]));

            }

        } catch (Exception e) {

            System.out.println(e);

            e.printStackTrace();

        }

        System.exit(0);
`

## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/client/)