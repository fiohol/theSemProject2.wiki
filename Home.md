Benvenuti nel wiki di The Sem Project 2, un progetto completamente open source creato con lo scopo di mettere a disposizione un classificatore bayesiano per la classificazione di testi e un sistema di pattern matching per l'estrazione di informazioni strutturate.

Il progetto è composto da cinque distinti elementi:
- **[commons](https://github.com/fiohol/theSemProject2/wiki/Commons)**: oggetti di base ed utilities. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/commons/)
- **[engine](https://github.com/fiohol/theSemProject2/wiki/Engine)**: classificatore bayesiano, sistema di sentence boundary detection e pattern matching. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/engine/)
- **[configurator] (https://github.com/fiohol/theSemProject2/wiki/Configurator)**: gui per istruire il classificatore bayesiano e definire le regole di segmentazione e pattern matching [apidocs](https://fiohol.github.io/theSemProject2-apidocs/configurator/)
- **[server](https://github.com/fiohol/theSemProject2/wiki/Server)**: sistema per esporre i metodi dell'engine come webservices. Permette la delocalizzazione del motore e il suo utilizzo in cloud. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/server/)
- **[client](https://github.com/fiohol/theSemProject2/wiki/Client)**: driver per accedere al server in modo trasparente all'utente, con un uso minimale di librerie in modo da essere integrato in tutti i progetti. [apidocs](https://fiohol.github.io/theSemProject2-apidocs/client/)

