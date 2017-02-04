Il client è una libreria che permette a qualsiasi applicazione di interrogare il server senza preoccuparsi dello strato di comunicazione e di mappatura delle classi.

Questa libreria è stata concepita per poter lavorare con il minimo numero di librerie possibili ed essere facilmente integrata in progetti custom.

Se uno sviluppatore desidera integrare il motore ha così tre possibilità:
- Importare engine (e tutte le sue librerie) nel suo progetto. Le chiamate sono attraverso API e il tutto può girare nella stessa VM
- Installare il server e comunicare direttamente con il server
- Installare il server ed integrare nella propria applicazione il Client (e i commons) in modo da non dover gestire direttamente la comunicazione
