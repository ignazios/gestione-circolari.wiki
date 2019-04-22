## Shortcode
**`[VisCircolari]`**<br />
### Parametri
* `archivio` [**_Mese_**|**_All_**] indica se visualizzare l'elenco delle circolari del mese corrente **_Mese_**, o tutte le circolari **_All_** 
* `numcircolari` [_**num**_.] permette di specificare il numero di circolari da visualizzare nel caso in cui si sia scelto `archivio="Mese"` le atre circolari saranno accessibili tramite paginazione
![Shortcode](http://www.eduva.org/img_git_wiki/CircolariNew_1.png)
## Nuova interfaccia della gestione circolari
Ho preferito compattare ed utilizzare una comunicazione iconografica rispetto a quela descrittiva, che è comunque visibile passando sopra con il puntatore del mouse
![Nuova Grafica](http://www.eduva.org/img_git_wiki/CircolariNew_2.png)


come si può vedere da questo screeshot
![Nuova Grafica PopUp](http://www.eduva.org/img_git_wiki/CircolariNew_3.png)


## Gruppi di utenti
La gestione dei gruppi di utenti è stata rivista, Adesso un utente può essere associato a più gruppi
 ![Gestione Gruppi](http://www.eduva.org/img_git_wiki/CircolariNew_4.png)![Assegnazioni Gruppi](http://www.eduva.org/img_git_wiki/CircolariNew_5.png)

## Archivio
Nella gestione dell'archivio delle circolari nel backend adesso è possibile rimuovere la firma/adesione, logicamente solo fino alla scadenza della firma.
![Archivio](http://www.eduva.org/img_git_wiki/CircolariNew_6.png)

## Log
![Log della Circolare](http://www.eduva.org/img_git_wiki/CircolariNew_7.png)<br /> Dall'elenco delle circolari cliccando sull'ultima icona è possibile visualizzare il log delle operazioni effettuate dagli utenti per quella circolare. Il file viene memorizzato wp-content/Circolari/Firme.log. La registrazione si rende necessaria per certificare eventuali mancanze di firme/adesioni.

<br />dettaglio del log
![Dettaglio Log](http://www.eduva.org/img_git_wiki/CircolariNew_8.png)
## Interfaccia pubblica
anche in questo caso si è sostituita l'iconografia delle immagini con quella del font http://fontawesome.io
![Interfaccia Pubblica](http://www.eduva.org/img_git_wiki/CircolariNew_9.png) 
## Tipi di circolari
![Tipi di Circolari](http://www.eduva.org/img_git_wiki/CircolariNew_10.png)
In questa nuova versione è possibile definire dinamicamente tipi di circolari arbitrariamente, in modo da superare le limitazioni dei tipi standard e delle risposte standard.
Per compatibilità, sono state riorganizzate i precedenti tipi, che vengono riportate come
•	NoFirma	
•	Sciopero	
•	Firma	 
•	Assemblea
![Nuovo Tipo Circolare](http://www.eduva.org/img_git_wiki/CircolariNew_11.png)
![Nuova Risposta](http://www.eduva.org/img_git_wiki/CircolariNew_12.png)
