Architettura di base - minimum requirement
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
PHP >= 5.4
Mode rewrite attivo sarebbe ottimo ma non necessario
--------------------------------------------------------------------------
​L'applicazione gira su apache. Tramite un htaccess tutte le richieste vengono intercettate e riscritte sullo index.php.
Composer è un package manager a livello PHP
Slim Framework, micro php framework, si occupa di gestire rotte, servizi API e ogni logica serverside.
Easy RDF Framework permette l'interfacciamento e il pescaggio di dati in triple format (molto del lavoro sporco è stato fatto)
Twig è un template engine in php. Renderizza viste e rende agevole il passaggio di dati alle viste stesse. Il contributo di twig è dato dal pattern organizzativo delle viste che granularizza i concetti dell'app in più frammenti dividendo un grosso concetto in piccole parti
Bower è un package manager tipicamente utilizzato per caricare risorse front
Angular domina l'architettura funzionale a frontend, memorizzando dati nel dom, interagendo con le API esposte tramite slim, aggiornando viste e modelli in tempo reale. In sostanza, ricopre egregiamente tutto il lavoro sporco.
Bootstrap domina anch'esso il frontend occupandosi dell'aspetto visuale e presentativo e adattando la grafica alle varie risoluzioni richieste dal visualizzatore (client).
jQuery è un js framework integrato in questa app per completezza, per sopperire ad alcune complessità tecniche di Angular e a supporto di bootstrap (modali, alert, srollfix, accordion ecc)
