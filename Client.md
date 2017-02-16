Il client è una libreria che permette a qualsiasi applicazione di interrogare il server senza preoccuparsi dello strato di comunicazione e di mappatura delle classi.

Questa libreria è stata concepita per poter lavorare con il minimo numero di librerie possibili ed essere facilmente integrata in progetti custom.

Se uno sviluppatore desidera integrare il motore ha così tre possibilità:
* Importare [engine](https://github.com/fiohol/theSemProject2/wiki/Engine) (e tutte le sue librerie) nel suo progetto. Le chiamate sono attraverso API e il tutto può girare nella stessa VM
* Installare il [server](https://github.com/fiohol/theSemProject2/wiki/Server) e comunicare direttamente con il server
* Installare il [server](https://github.com/fiohol/theSemProject2/wiki/Server) ed integrare nella propria applicazione il [Client](https://github.com/fiohol/theSemProject2/wiki/Client) (e i [commons](https://github.com/fiohol/theSemProject2/wiki/Commons)) in modo da non dover gestire direttamente la comunicazione

I metodi esposti sono esattamente quelli del SemService del Server

***

## Javadoc
Accedi direttamente alla documentazione [apidocs](https://fiohol.github.io/theSemProject2-apidocs/client/)