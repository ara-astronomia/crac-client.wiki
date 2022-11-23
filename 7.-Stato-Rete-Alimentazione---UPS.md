In questa sezione viene visualizzato lo stato della tensione di alimentazione e la percentuale di carica degli accumulatori.

![ups_wiki_CRaC](https://user-images.githubusercontent.com/29541165/203545395-9ef50585-5c08-4ae1-a7cf-daf64ca95ab6.png)

Questa sezione rappresenta lo stato dei due _**UPS**_, quello dedicato alla gestione degli utilizzatori della Cupola e quello degli utilizzatori della Control Room.
I due UPS sono evidenziati dai titoli dei frames, con i nomi _**Cupola**_ e _**Control Room**_. 
Nei frames troviamo gli status di parmentri degli UPS, Batterie, Tensione e Alimentazione di Rete
### _**Batterie**_
viene indicato il valore percentuale della carica della batteria dell'UPS. La barra di stato e il valore numerico cambiano di colore in funzione del valore raggiunto. 
### _**Tensione**_
viene indicato il valore della tensione di rete stabilizzata dall'UPS. La barra di stato e il valore numerico cambiano di colore in funzione del valore raggiunto.
### _**Alimentazione di Rete**_ (titolo frame)
Viene indicata la presenza o l'assenza dell'Alimentazione di Rete

## Specifiche delle soglie di intervento e dei colori
### Soglie
* _**Carica batterie**_
1. carica maggiore del 60%. Condizione di normale ultilizzo, colore verde
1. carica compresa tra il 30% e il 60%. Condizione di alert, colore arancio
1. carica inferiore al 30%. Condizione critica, colore rosso

* _**Tensione**_
1. tensione stabilizzata = a 230V +- 5%. Condizione di normale utilizzo, colore verde
1. tensione stabilizzata = a 230V +- >5%. Condizione critica, colore rosso
* _**Alimentazione di Rete**_
1. Presenza di alimentazione. Condizione di normale utilizzo, colore verde
1. Assenza di alimentazione. Condizione critica, colore rosso

### Colori
* **Verde**, rappresenta la normalità di utilizzo.
* **Arancio**, rappresenta la condizione di alert
* **Rosso**, rappresenta la condizione critica che prevede la chiusura automatica del sistema o l'impossibilità di inizio di una sessione di lavoro.

Lo stato **_alert_** (arancio) genera una condizione di avviso, ma non limita l'utilizzo di CRaC.
Lo stato _**critico**_ (rosso) fa si che CRaC metta in sicurezza il sistema, provvedendo ad una serie di operazioni:
* il telescopio viene mandato nella posizione di park
* le tende vengono chiuse
* il tetto viene chiuso

### Colori titolo frame
* **Verde**, indica la presenza di _Alimentazione di Rete_. Il sistema può essere utilizzato
* **Rosso**, indica l'assenza di _Alimentazione di Rete_. Il sistema, qualora si trovasse in fase attiva, verrà messo a ricovero una volta raggiunta la soglia critica della percentuale di carica delle batterie, diversamente sarà inibito all'utilizzo 

Al ripristino delle normali condizioni sarà nuovamente possibile ricominciare ad utilizzare il telescopio

***


* [pagina precedente ](https://github.com/ara-astronomia/crac-client/wiki/Video-Camere)  * [pagina successiva](https://github.com/ara-astronomia/crac-client/wiki/Dati-Meteo)