### Data Scraping
***

* ​classe Data_Scraper all'interno della folder app/models che funge da container per i vari metodi di scraping
* metodo ad hoc per ogni sorgente dato. Utilizzare xpath costruite appositamente per ogni sorgente all'interno del singolo metodo
  * dLibScraping
  * rivistaStatisticaScraping
  * ecc.....
* i metodi ad hoc rendono comprensibile il flusso (dLipScraping farà scraping su dLib)
* i vari metodi danno in output lo stesso tipo di dato (json)
* i metodi sono statici per cui non serve instanziare in modo esplicito la classe
* è un modello a tutti gli effetti per cui è utilizzabile all'interno dell'applicazione e utilizzabile dal client tramite un API
