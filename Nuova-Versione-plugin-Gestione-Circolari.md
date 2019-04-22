## Shortcode
**`[VisCircolari]`**<br />
### Parametri
* `archivio` [**_Mese_**|**_All_**] indica se visualizzare l'elenco delle circolari del mese corrente **_Mese_**, o tutte le circolari **_All_** 
* `numcircolari` [_**num**_.] permette di specificare il numero di circolari da visualizzare nel caso in cui si sia scelto `archivio="Mese"` le atre circolari saranno accessibili tramite paginazione

## Gruppi di utenti
La gestione dei gruppi di utenti è stata rivista, Adesso un utente può essere associato a più gruppi
 

Archivio
Nella gestione dell'archivio delle circolari nel backend adesso  è possibile rimuovere la firma/adesione, logicamente solo fino alla scadenza della firma.
 

Dall'elenco delle circolari cliccando sull'ultima icona è possibile visualizzare il log delle operazioni effettuate dagli utenti per quella circolare. Il file viene memorizzato wp-content/Circolari/Firme.log. La registrazione si rende necessaria per certificare eventuali mancanze di firme/adesioni.
 


Interfaccia pubblica
anche in questo caso si è sostituita l'iconografia delle immagini con quella del font http://fontawesome.io
 
 Tipi di circolari
 
In questa nuova versione è possibile definire dinamicamente tipi di circolari arbitrariamente, in modo da superare le limitazioni dei tipi standard e delle risposte standard.
Per compatibilità, sono state riorganizzate i precedenti tipi, che vengono riportate come
•	NoFirma	
•	Sciopero	
•	Firma	 
•	Assemblea
 
