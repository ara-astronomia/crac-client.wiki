CRaC (Control Roof and Curtains)

CRaCè il sistema sviluppato in Python dall'ARA (Associazione Romana Astrofili) per il controllo del tetto scorrevole e delle tende antivento della specola dell'Osservatorio Astronomico Virginio Cesarini (157FrassoSabino) di Frasso Sabino (Ri).

![CRaC_start](https://user-images.githubusercontent.com/29541165/157831259-940a2a4f-b61e-4d73-9693-625dec2d8894.png)

### Start
La finestra di controllo presenta una serie di pulsanti, una serie di etichette di testo, una parte grafica per la visualizzazione dello stato della specola e un'altra parte grafica in cui sono riportate le considzioni meteo e lo stato dell'alimentazione gestita dal gruppo di continuità (UPS)
* Pulsanti
> All'avvio dell'applicazione i pulsanti si presentano tutti di colore rosso, ad indicare lo stato di spento/chiuso/inattivo.
> Ogni pulsante genera un cambio di stato del device a cui è dedicato, il cambio di colore evidenzia il cambio di stato del device
* Etichette
> Le etichette indicano lo stato/valori dei device ad esse collegate. Le etichette che indicano valori non cambiano di colore, quelle che inicano lo stato o gli errori/anomalie oltre al testo modificano il loro colore.
* Grafica tetto tende
> La finestra di rappresentazione della specola serve a visualizzare lo stato del tetto (aperto o chiuso) e lo stato delle tende la cui rappresentazione del grado di apertura viene dimamicamente aggiornata in tempo reale.
* Grafica Meteo e Alimentazione
> Gli strumenti (gauge) nella parte bassa della gui indicano in tempo reale le condizioni della temperatura, dell'unidità e del vento registrate dalla centralina meteo, lo strumento dell'alimentazione segnala lo stato della tensione di alimentazione.
Lo scopo di questi strumenti non è solo quella di indicarci i valori letti. Al loro interno sono rappresentati anche dei limiti il cui scopoè spiegato nel capitolo [Gauge](Gauge)  
 

## > 1. Tetto
## > 2. Gauge 


 



