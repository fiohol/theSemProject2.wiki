Se avete scelto di integrare direttamente l'Engine nel vostro progetto, sappiate che grazie a questa scelta potrete accedere ai servizi offerti dal motore attraverso API. Questo vi permetterà di avere un ambiente integrato e veloce ed un accesso diretto a tutti i metodi. Dall'altra parte ricordate che questo significa far girare il motore nella stessa VM della vostra applicazione e che dovrete portare con voi tutte le librerie di cui il motore necessita.
Prestate attenzione ad eventuali problemi di compatibilità.

Una volta inserite tutte le librerie di Engine nel vostro progetto sarete pronti per interrogare direttamente il motore.

Di seguito alcuni esempi su come utilizzare i metodi più comuni direttamente tramite API.

## Parser
Il parser è quella componente dell'Engine che permette di estrarre testo dai documenti.
E' stata implementata integrando il progetto [Apache Tika - a content analysis toolkit] (https://tika.apache.org/)



