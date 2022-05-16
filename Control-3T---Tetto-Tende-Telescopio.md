![Controllo 3T](https://user-images.githubusercontent.com/29541165/168598575-49b24a34-68a3-4d5c-a84e-d372568b7119.png)

All'interno di questa sezione ci sono 3 gruppi di controllo, ognuno dei quali dedicato ad un dispositivo.
I dispositivi sono Tetto, Tende e Telescopio.
> Tetto:
* La funzione del pulsante è quella di aprire e chiudere il tetto scorrevole. Il pulsante puo assumere due stati, Chiuso (rosso) e Aperto (verde), durante le fasi di apertura e chiusura essendo questi stati intermedi viene disabilitato e non è cliccabile.
* Alla pressione del pulsante Rosso-Chiuso, il tetto si apre, il pulsante diventa verde ed appare lo status di Aperto. La visualizzazione della grafica evidenzia un cielo stellato.

* Una volta che l'apertura è completata è possibile richiudere il tetto premendo di nuovo il pulsante.

Il sistema è dotato di una serie di sicurezze, per cui la chiusura del tetto dipende sempre dallo stato di queste ultime.
* La prima sicurezza è costituita da coppie di fotocellule che controllano lo stato delle [tende](https://github.com/ara-astronomia/crac-client/wiki/Tende) e che intervengono nel caso in cui queste non risultassero completamente chiuse o possano in qualsiasi modo risultare d'intralcio allo scorrimento del tetto. E' una sicurezza hardware esterna a CRaC che agisce direttamente sul motore del tetto. In questo caso il pulsante di chiusura del tetto risulterebbe attivo.
* La seconda sicurezza è costituita dalla lettura del valore di apertura delle tende che deve essere uguale a 0 . E' una sicurezza interna a CRaC, per tanto in questa condizione il pulsante di comando del tetto è disabilitato.
* La terza sicurezza è costituita da micro-interruttori di fine corsa, che indicano se le tende sono completamente chiuse. E' una sicurezza interna a CRaC, per tanto in questa condizione  il pulsante di comando del tetto è disabilitato.
* La quarta sicurezza deriva dalla lettura dell'altezza del telescopio. Qualora questa risulti essere maggiore dell'altezza di sicurezza il pulsante di comando del tetto resterà disabilitato e il tetto non potrà essere chiuso.
***
> Telescopio:

Allo stato del tetto è collegato anche il controllo delle tende.
Lo stato di chiuso del tetto non permette l'attivazione delle tende
***
pippo

* [pagina precedente ](https://github.com/ara-astronomia/crac-client/wiki/Start) `     `[pagina seguente](https://github.com/ara-astronomia/crac-client/wiki/Telescopio)
