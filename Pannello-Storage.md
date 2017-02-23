Il **Pannello Storage** permette di lavorare su un insieme di documenti contemporaneamente e testare l'effettiva efficacia delle configurazioni di segmentazione e di classificazione.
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


- L'intestazione delle colonne deve essere sulla prima riga (che non viene così importata)
- 

