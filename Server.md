Il server permette di esporre come webservice le funzionalità dell'engine.
Di fatto costituisce uno strato on-top dell'engine.
E' separato dal sistema per evitare che il configuratore, che necessita comunque dell'engine, non debba portare con se tutto lo strato di comunicazione non necessario in un utilizzo stand-alone

Il server è un progetto Bootstrap che permette anche la configurazione di uno o più motori che puntano ad indici di classificazione diversi.

Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/server/)