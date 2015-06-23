### Minimum requirement

***

PHP >= 5.4

Mode rewrite attivo sarebbe ottimo ma non necessario
***

### Architettura di base

***

1. ​L'applicazione gira su apache. Tramite un htaccess tutte le richieste vengono intercettate e riscritte sullo index.php.
1. Composer è un package manager a livello PHP
1. Slim Framework, micro php framework, si occupa di gestire rotte, servizi API e ogni logica serverside.
1. Easy RDF Framework permette l'interfacciamento e il pescaggio di dati in triple format (molto del lavoro sporco è stato fatto)
1. Twig è un template engine in php. Renderizza viste e rende agevole il passaggio di dati alle viste stesse. Il contributo di twig è dato dal pattern organizzativo delle viste che granularizza i concetti dell'app in più frammenti dividendo un grosso concetto in piccole parti
1. Bower è un package manager tipicamente utilizzato per caricare risorse front
1. Angular domina l'architettura funzionale a frontend, memorizzando dati nel dom, interagendo con le API esposte tramite slim, aggiornando viste e modelli in tempo reale. In sostanza, ricopre egregiamente tutto il lavoro sporco.
1. Bootstrap domina anch'esso il frontend occupandosi dell'aspetto visuale e presentativo e adattando la grafica alle varie risoluzioni richieste dal visualizzatore (client).
1. jQuery è un js framework integrato in questa app per completezza, per sopperire ad alcune complessità tecniche di Angular e a supporto di bootstrap (modali, alert, srollfix, accordion ecc)

##Frontend Resources

  >[Angular js](https://angularjs.org/)

  >[Bower package manager for the web](http://bower.io/)

  >[Bootstrap css & js](http://getbootstrap.com/getting-started/)

  >[jQuery](https://jquery.com/)
  
##Backend Resources
  
  >[Easy RDF](http://www.easyrdf.org/)
  
  >[SLIM php light framework](http://docs-new.slimframework.com/)
  
  >[Twig template](http://twig.sensiolabs.org/)
  
  >[Composer](https://getcomposer.org/)

##Data scraping flow
![Data scraping flow](https://lh5.googleusercontent.com/ztwPaLL7R93scfsOKNOUar46ZFMaqYoZ8jNOhUOg0XuFI8J52lngPmH8oeJqki3x6PSb6DRuc-7UcTg=w1576-h655-rw)

  >[Drawing](https://drive.google.com/open?id=0B_eywyl-dZ9oNVNQSXozV2lNZUk&authuser=0)