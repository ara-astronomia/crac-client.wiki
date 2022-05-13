Gli strumenti rappresentano oltre allo stato del valore a cui si riferiscono, anche dei limiti di alert e dei limiti di operabilità.
Negli strumenti sono di solito rappresentati 3 range, ai quali corrispondo la zona di lavoro (bianco), una zona di alert (arancio) e una zona pericolo (rossa) raggiunta la quale CRaC esegue in automatico una serie di operazioni di messa in sicurezza del sistema.
CRaC gestisce i tre range in maniera diversa:
1. **Bianco** permette il normale utilizzo del telescopio 
2. **Arancio** permette l'utilizzo del sistema ma lancia un alert di pericolo e cambiando il colore della gui in arancione
3. **Rosso** Quando uno dei parametri raggiunge questa zona CRaC mette in sicurezza il sistema eseguendo la sequenze di queste operazioni.
* Porta il telescopio in posizione di park
* Abbassa completamente le tende
* Chiude il tetto
Al ritorno alle normali condizioni di lavor sarà possibile riprendere la sessione di lavoro, la sincronizzazione del telescopio non viene persa.

Nei gauge sono rappresentati anche altri due valori.
Il valore letto (in bianco) e sotto un triangolo affiancato ad secondo valore. 
Questo secondo valore sta a rappresentare la differenza del valore letto rispetto alla soglia di pericolo (zona rossa), ed è rappresentato nei seguenti modi:
* triangolo con un vertice rivolto verso il basso e valore con il segno meno davanti di colore verde. ci dice che siamo in perfetta operabilità e quanto sotto la soglia di pericolo
* triangolo con un vertice rivolto verso l'alto e valore di colore rosso. Ci dice che siamo in zona di pericolo e quanto al di sopra della soglia

![dati_meteo-CRaC](https://user-images.githubusercontent.com/29541165/168231253-a958d209-961d-4195-ab4e-0939067e9001.png) 
### Temperatura
questo strumento non pone limiti di operabilità ma avverte solo del raggiungimento di temperature oltre le quali non risulta conveniente lavorare. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino a 25°, in arancione la zona di alert che va dai 25° ai 30°, ed in rosso la zona di pericolo per temperature > 30°

### Umidità
questo strumento pone limiti di operabilità, avvertendo del raggiungimento delle diverse soglie di alert e di pericolo al raggiungimento della quale interviene automaticamente la procedura di messa in sicurezza. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino alla percentuale dell'80%, in arancione la zona di alert compresa tra 80% e 90%, ed in rosso la zona di pericolo per valori > 90%

### Velocità del vento
questo strumento pone limiti di operabilità, avvertendo del raggiungimento delle diverse soglie di alert e di pericolo al raggiungimento della quale interviene automaticamente la procedura di messa in sicurezza. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino alla velocità di 15Km/h, in arancione la zona di alert compresa tra 15 e 20Km/h, ed in rosso la zona di pericolo per valori > 20Km/h


* [pagina precedente ](https://github.com/ara-astronomia/crac-client/wiki/Status-CRaC) `     `[pagina successiva](https://github.com/ara-astronomia/crac-client/wiki/Video-Camera)