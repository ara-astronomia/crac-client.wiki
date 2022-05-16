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
in questa sezione sono presenti quattro pulsanti.
* Connessione: Permette la connessione di CRaC (server) al client (TheSkyX o Ekos). Rimane disabilitato fino all'accensione degli alimentatori. Il suo stato di on è evidenziato dal colore arancio.

* Sync: permette la sincronizzazione del telescopio alla prima accensione. Si basa sul calcolo del tempo trascorso dall'accensione per Power Telescopio (FS2) al momento della pressione del tasto Sync, partendo dall'assunto che il telescopio sia rimasto nella posizione di park raggiunta in occasione dell'ultimo utilizzo. È un metodo che probabilmente non verrà usato, ma che è stato pensato prima dell'istallazione di All Sky Plate Solve, attualmente in fase di test ma che sta dando i risultati auspicati. In futuro potrebbe essere eliminato

* Flat: permette al telescopio di raggiungere la posizione di Flat. Al raggiungimento mette il telescopio nella condizione di No_tracking (velocità 0) e resta in questa condizione fino alla pressione del tasto Power Flat, per dare il tempo di impostare le sequenze di ripresa per i file di calibrazione.

* Park: porta il telescopio nella posizione di park e lo mette nella condizione di No_tracking (velocità 0)

* I pulsanti Sync, Park e Flat non cambiano di colore essendo delle condizioni volatili.
Nella sezione Status Crac


* Allo stato del tetto è collegato anche il controllo del movimento delle tende. Lo stato di chiuso del tetto non permette l'attivazione delle tende
***
> Tende:
Lo stato delle tende è gestibile e controllabile in tre parti della gui.

Sono presenti due pulsanti, uno relativo all'attivazione e uno alla calibrazione.

L'attivazione delle tende rende attivi i comandi sui motori che ne controllano l'apertura/chiusura e gli encoder di lettura di posizione (grado di apertura delle tende). Una volta attivate le tende, CRaC legge la posizione del telescopio, comanda l'azionamento dei motori, scrive il valore di apertura raggiunto (aggioranamento dinamico) nella cornice "Tende" (etichette "Est" e "Ovest") della sezione grafica Stato Tende e visualizza graficamente il grado di apertura.

![Stato Tende](https://user-images.githubusercontent.com/29541165/168603845-e8294e14-5f87-4b5c-99d4-a412bd897971.png)

e ne scrive lo status nelle etichette "Tenda Ovest" e "Tenda Est" nella sezione "Status Crac".

![Stato di CRaC](https://user-images.githubusercontent.com/29541165/168604362-b102ceb6-a7d4-4ad1-8b99-fda360a66254.png)

I pulsanti sono attivi solo se lo status del Tetto è Aperto. L'attivazione delle tende non è vincolante per l'utilizzo di tutti gli altri controlli presenti in CRaC.

Il pulsante calibrazione provvede la lettura del valore degli encoder nella posizone di chiusura e in quella di apertura massima. E' una procedura di check e di ripristino dei corretti valori min e max. Qualora questi non corrispondano a quelli impostati CraC provvederà al loro ripristino. Si è pensato con questa procedura di ovviare ad eventuali errori di posizione derivanti da accumuli di errori meccanici.

* [pagina precedente ](https://github.com/ara-astronomia/crac-client/wiki/Start) `     `[pagina seguente](https://github.com/ara-astronomia/crac-client/wiki/Telescopio)
