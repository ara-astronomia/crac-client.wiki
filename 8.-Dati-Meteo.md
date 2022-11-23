Gli indicatori rappresentano oltre allo stato del valore a cui si riferiscono, anche dei limiti di alert e dei limiti di operabilità.
Negli indicatori sono di solito rappresentati 3 range, ai quali corrispondo la zona di lavoro (bianco), una zona di alert (arancio) e una zona pericolo (rossa).
I valori di velocità del vento, di raffiche e di umidità sono, rispetto a tutti gli altri, altamente vincolanti riguardo all'utilizzo del telesccopio.
In particolare quando uno dei valori di velocità del vento, raffiche o umidità raggiunge la zona rossa (pericolo) CRaC esegue in automatico una serie di operazioni di messa in sicurezza del sistema.
CRaC gestisce i tre range in maniera diversa:
1. **Bianco** permette il normale utilizzo del telescopio 
2. **Arancio** permette l'utilizzo del sistema ma lancia un alert di pericolo
3. **Rosso** Quando uno dei parametri raggiunge questa zona CRaC mette in sicurezza il sistema eseguendo la sequenze di queste operazioni.
* Porta il telescopio in posizione di park
* Abbassa completamente le tende
* Chiude il tetto
Al ritorno alle normali condizioni di lavor sarà possibile riprendere la sessione di lavoro, la sincronizzazione del telescopio non viene persa.
![meteo_wiki_CRaC](https://user-images.githubusercontent.com/29541165/203121496-010b1b30-383f-43b7-88f7-1011e24f8a68.png)
### Vento
questo indicatore pone limiti di operabilità, avvertendo del raggiungimento delle diverse soglie di alert e di pericolo al raggiungimento della quale interviene automaticamente la procedura di messa in sicurezza. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino alla velocità di 15Km/h, in arancione la zona di alert compresa tra 15 e 20Km/h, ed in rosso la zona di pericolo per valori > 20Km/h

### Raffiche di vento
questo indicatore pone limiti di operabilità, avvertendo del raggiungimento delle diverse soglie di alert e di pericolo al raggiungimento della quale interviene automaticamente la procedura di messa in sicurezza. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino alla velocità di 15Km/h, in arancione la zona di alert compresa tra 15 e 20Km/h, ed in rosso la zona di pericolo per valori > 20Km/h

### Temperatura
questo indicatore non pone limiti di operabilità ma avverte solo del raggiungimento di temperature oltre le quali non risulta conveniente lavorare. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino a 25°, in arancione la zona di alert che va dai 25° ai 30°, ed in rosso la zona di pericolo per temperature > 30°

### Umidità
questo indicatore pone limiti di operabilità, avvertendo del raggiungimento delle diverse soglie di alert e di pericolo al raggiungimento della quale interviene automaticamente la procedura di messa in sicurezza. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino alla percentuale dell'80%, in arancione la zona di alert compresa tra 80% e 90%, ed in rosso la zona di pericolo per valori > 90%

### Pioggia
questo indicatore pone l'operabilità a 0

### Barometro
visualizza il valore della pressione atmosferica

### Tendenza Barometro a 3 ore 
questa casella riporta la tendenza della pressione atmosferica a 3 ore, e restituisce le previsioni di massima secondo i dettami della metereologia classica, qui adattate alle esigenze osservative.
- tendenza > -3 mmbar = stabile per le prossime 12 ore
- tendenza compresa tre -3 e -5 mmbar = peggioramento entro le prossime 12 ore
- tendenza <=-5 mmbar = peggioramento in atto

La casella in basso riporta i messaggi di alert 

* [pagina precedente ](https://github.com/ara-astronomia/crac-client/wiki/Stato-Alimentazione---UPS) `     `[pagina iniziale](https://github.com/ara-astronomia/crac-client/wiki/Manuale-di-CRaC-(Control-Roof-and-Curtains-by-ARA))