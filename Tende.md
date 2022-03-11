Lo stato delle tende è gestibile e controllabile in tre parti della gui.
* i Pulsanti:
Sono presenti due pulsanti, uno relativo all'attivazione e uno alla calibrazione.

 ![button_tende](https://user-images.githubusercontent.com/29541165/157862528-02872494-5a20-49dd-8107-6ce6071e622a.png)

L'attivazione delle tende rende attivi i comandi sui motori che ne controllano l'apertura/chiusura e gli encoder di lettura di posizione (grado di apertura delle tende).
Una volta attivate le tende, CRaC legge la posizione del telescopio, comanda l'azionamento dei motori, scrive il valore di apertura raggiunto (aggioranamento dinamico)  nella sezione "Tende" (etichette "Est" e "Ovest") 

![altezza_tende](https://user-images.githubusercontent.com/29541165/157862774-5f532b53-869d-443e-8599-55326bffc8ba.png)

e scrive lo status nelle etichette "Tenda Ovest" e "Tenda Est" nella sezione "Status Crac".

![status_tende](https://user-images.githubusercontent.com/29541165/157862902-a0b54932-8679-42e9-8210-061708844996.png)

I pulsanti sono attivi solo se lo status del Tetto è Aperto.
L'attivazione delle tende non è vincolante per l'utilizzo di tutti gli altri controlli presenti in CRaC.

Il pulsante calibrazione provvede la lettura del valore degli encoder nella posizone di chiusura e in quella di apertura massima.
E' una procedura di check e di ripristino dei corretti valori min e max.
Qualora questi non corrispondano a quelli impostati CraC provvederà al loro ripristino.
Si è pensato con questa procedura di ovviare ad eventuali errori di posizione derivanti da accumuli di errori meccanici. 

* [pagina precedente ](https://github.com/ara-astronomia/crac-client/wiki/Telescopio) `     `[pagina seguente](https://github.com/ara-astronomia/crac-client/wiki/Power-Telescopio)
