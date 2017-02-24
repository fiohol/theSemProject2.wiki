Il **Pannello Storage** permette di lavorare su un insieme di documenti contemporaneamente e testare l'effettiva efficacia delle configurazioni di segmentazione e di classificazione.
Una volta creato (o caricato) uno storage è sufficiente cliccare sul pulsante ![Segmenta e Classifica](doc_resize.png) **Segmenta e classifica** per segmentare e classificare tutti i documenti caricati oppure sul pulsante ![Segmenta](text_indent.png) **Segmenta** per limitarsi alla sola segmentazione dei testi

![](Storage01.PNG)

# Creazione di uno storage
Uno storage può essere creato a partire da
- Una cartella (e dalle sue sottocartelle) di file system
- Un foglio excel
- Un singolo file

Creare uno storage significa portare nell'editor il contenuto dei file di una cartella, delle righe di un Excel (ogni una interpretata come un documento) o di un singolo file.

L'importazione fa una prima grande elaborazione sul dataset oggetto di analisi: converte i file (attraverso il modulo di Parsing) estraendone:
- Testo
- Vista formattata HTML
- Lingua del documento

Un file importato costituisce una riga nella tabella del pannello storage.
Una volta importato lo storage è possibile salvarlo, salvandone tutto lo stato di elaborazione per poi riutilizzarlo anche in un secondo momento.
Per salvare uno storage basta cliccare sul pulsante della barra superiore:
- ![Salva](disk.png) **Salva storage**

##Importare uno storage
Per importare un dataset è sufficiente fare click sul pulsante
- ![Carica](drive_go.png) **Carica dati**

Al click si apre un sottomenu con le diverse opzioni:

- ![Carica](database.png) **Carica storage**: per caricare uno storage esistente 
- ![Carica](bookmark_folder.png) **Carica cartella**: per caricare il contenuto di una cartella e di tutte le sottocartelle
- ![Carica](doc_excel_table.png) **Carica excel**: per caricare un file excel
- ![Carica](script.png) **Carica file**: per caricare un singolo file come riga del pannello di storage

###Formato file excel
Se si desidera importare i dati da un file excel, il file excel deve rispettare uno specifico formato:
- I dati possono essere su tutti gli sheet. Tutti gli sheet vengono letti uno di seguito all'altro.
- Non servono intestazioni
- **Colonna A** deve contenere il testo del documento
- **Colonna B** l'eventuale valore di KPI (rappresentato in ultima colonna della tabella di storage) che si vuole dare al documento

#Colonne della tabella di storage
La tabella di storage presenta diverse colonne che assumono valori in funzione dei dati caricati:
- **ID**: Id univoco dato al file (progressivo assegnato dal sistema)
- **File**: Nome del file (nel caso di Excel il nome è il nome del file excel + id di riga)
- **Lingua**: Lingua del documento identificata automaticamente dal parser
- **#Segmenti**: Numero di segmenti identificati nel documento. Appena caricato un documento ha "0" segmenti. Solo dopo l'applicazione della segmentazione il sistema andrà ad aggiornare questo indicatore. 
- **#Seg classificabili**: Numero di segmenti classificabili
- **#Catture**: Numero di valori catturati dal processo di segmentazione
- **#Frasi**: Numero di frasi (sentences) identificate nel documento
- **#Classificazioni**: Numero di classificazioni che un documento ha ricevuto. Se il sistema è ben istruito il numero di classificazioni dovrebbe essere sempre maggiore (ma non troppo) o uguale al numero di Segmenti classificabili.
- **Anteprima testo**: Primi caratteri del testo del documento
- **KPI**: Valore arbitrario inserito dall'utente in fase di definizione dell'excel. Nel caso siano definite delle metriche di Rank dei documenti, il Rank viene inserito in questa colonna.

##Funzioni sulla tabella di storage
La tabella di storage è una tabella molto simile ad un file excel.
Cliccando sulle intestazioni delle colonne è possibile riordinarne il contenuto.
Inoltre cliccando su una singola riga il contenuto di tale riga viene meglio rappresentato nei due pannelli inferiori della pagina.
###Pannello sinistro
- Nel pannello **Segmentazione** viene rappresentato sottoforma di albero navigabile il documento. Ogni segmento diventa una cartella espandibile con all'interno il suo testo e le sue catture
- Nel pannello **Catture** una tabella permette di capire - per ogni segmento - i nomi delle catture funzionanti e il loro valore

###Pannello destro
- Nel pannello **Testo documento** il testo estratto dal documento viene presentato in formato piano (come se fosse Notepad)
- Nel pannello **HTML** il risultato della segmentazione e classificazione viene presentato sottoforma di documento strutturato HTML
- Nel pannello **Testo Formattato** il risultato del parsing viene presentato nel modo più somigliante possibile al documento originario (caratteri, dimensioni etc)

> Selezionando una parola o più parole in uno qualsiasi dei pannelli e cliccando con il tasto destro del mouse appare un menu contestualizzato che permette di inserire la parola (o le parole) selezionata nel dizionario degli scarti della lingua in cui il documento è scritto.

#Barra del **Pannello Storage**
La barra del pannello storage presenta una serie di pulsanti che permettono di lavorare sul contenuto della tabella di storage.
Pulsanti e funzionalità sono:
- ![Carica](drive_go.png) **Carica dati**: Permette di popolare lo storage (come spiegato in precedenza)
- ![Esporta](page_excel.png) **Esporta Excel**: Esporta il contenuto della tabelle Storage, Segmenti e catture in un excel strutturato per fogli
- ![CD](asterisk_orange.png) **Cancella duplicati**: Permette di rimuovere dalla tabella storage tutti i documenti che risultano essere doppi e tenerne uno solo 
- ![Cloud](eye.png) **Tag Cloud**: Esegue il tagcloud usando il testo di tutti i documenti della tabella storage
- ![Frq](microphone.png) **Frequenze**: Permette di estrarre le frequenze delle parole (esclusi gli scarti per lingua) contenute nei documenti. Questa operazione permette di ottenere l'elenco delle parole più frequenti (raggruppate per classe). Una volta ottenuto l'elenco sarà possibile trasferire le parole (o il gruppo di parole) nel vocabolario degli scarti della lingua del documento
- ![Rimuovi](cross.png) **Rimuovi filtri**: Permette di rimuovere tutti i filtri applicati sull'elenco dei documenti.
- ![Non def](nuclear.png) **Catture non definite**: Permette di filtrare un elenco di documenti dove una cattura non ha agito, ovvero i documenti dove questa cattura non è valorizzata.
- ![Cerca](magnifier.png) **Cerca nel testo**: Filtra (ed evidenzia) i documenti nel cui testo è contenuto quanto ricercato.



