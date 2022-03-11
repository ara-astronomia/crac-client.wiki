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
 
### Temperatura
questo strumento non pone limiti di operabilità ma avverte solo del raggiungimento di temperature oltre le quali non risulta conveniente lavorare. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino a 25°, in arancione la zona di alert che va dai 25° ai 30°, ed in rosso la zona di pericolo per temperature > 30°

![temp](https://user-images.githubusercontent.com/29541165/157837083-49c1cd92-ab7f-4b24-ad33-1d10ed1e9345.png)

### Umidità
questo strumento pone limiti di operabilità, avvertendo del raggiungimento delle diverse soglie di alert e di pericolo al raggiungimento della quale interviene automaticamente la procedura di messa in sicurezza. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino alla percentuale dell'80%, in arancione la zona di alert compresa tra 80% e 90%, ed in rosso la zona di pericolo per valori > 90%

![humidity](https://user-images.githubusercontent.com/29541165/157840729-f2f5f423-3d7c-47a6-9844-0af4ef40db1a.png)

### Velocità del vento
questo strumento pone limiti di operabilità, avvertendo del raggiungimento delle diverse soglie di alert e di pericolo al raggiungimento della quale interviene automaticamente la procedura di messa in sicurezza. In particolare nell'immagine vengono rappresentate in bianco la zona di lavoro fino alla velocità di 15Km/h, in arancione la zona di alert compresa tra 15 e 20Km/h, ed in rosso la zona di pericolo per valori > 20Km/h

![wind](https://user-images.githubusercontent.com/29541165/157844027-cdc23cb5-f219-4b42-83ae-2686c7c419c8.png)

### Tensione di Alimentazione
questo strumento pone limiti di operabilità indiretta, le soglie non verranno raggiunte se non quando il gruppo di continuità avrà esaurito la riserva di carica.
Per questo non appena l'UPS comunicherà a CRaC la mancanza della tensione della rete di distribuzione, il sistema verrà messo in sicurezza secondo la procedura descritta

![volt](https://user-images.githubusercontent.com/29541165/157845758-4d9dacfa-2e1f-4e2e-b58d-b2a32db3bddd.png)

* [pagina precedente ](https://github.com/ara-astronomia/crac-client/wiki/Status-CRaC) `     `[Inizio](https://github.com/ara-astronomia/crac-client/wiki/Manuale-di-CRaC-(Control-Roof-and-Curtains-by-ARA))