Se avete scelto di integrare direttamente l'Engine nel vostro progetto, sappiate che grazie a questa scelta potrete accedere ai servizi offerti dal motore attraverso API. Questo vi permetterà di avere un ambiente integrato e veloce ed un accesso diretto a tutti i metodi. Dall'altra parte ricordate che questo significa far girare il motore nella stessa VM della vostra applicazione e che dovrete portare con voi tutte le librerie di cui il motore necessita.
Prestate attenzione ad eventuali problemi di compatibilità.

Una volta inserite tutte le librerie di Engine nel vostro progetto sarete pronti per interrogare direttamente il motore.

Di seguito alcuni esempi su come utilizzare i metodi più comuni direttamente tramite API.

## Parser
Il parser è quella componente dell'Engine che permette di estrarre testo dai documenti.
E' stata implementata integrando il progetto [Apache Tika - a content analysis toolkit] (https://tika.apache.org/)

La prima cosa da fare è istanziare il parser. Lo si può fare una volta per tutte all'inizializzazione del software.

`DocumentParser dp = new DocumentParser();`

A questo punto si è pronti per richiedere servizi a questo oggetto.
Se voglio il testo a partire da un file mi basta semplicemente fare

`String text = dp.getTextFromFile(new File("C:\\esempi\\esempio.docx"),"");`

Se voglio sapere la lingua in cui è scritto il testo mi basta fare

`String language = dp.getLanguageFromText(text);`

Se volessi avere la vista formatta (Html) di un testo mi basta fare

`String formattedText = dp.getHtmlFromFile(new File("C:\\esempi\\esempio.docx"));`




