---
layout: post
lang: en
title: "a look at the open data of the Agenzia del Demanio"
date: "2016-01-11 11:36:12"
permalink: "/en/uno-sguardo-agli-open-data-dellagenzia-del-demanio-2/"
translation_of: "/uno-sguardo-agli-open-data-dellagenzia-del-demanio-2/"
ai_translated: true
original_url: "https://de.straba.us/uno-sguardo-agli-open-data-dellagenzia-del-demanio-2/"
render_with_liquid: false
image: "http://de.straba.us/wp-content/uploads/2016/01/opendtademanio.png?resize=398%2C296"
---

July 2015 - the Agenzia del Demanio launches the open data portal <a href="http://dati.agenziademanio.it/">dati.agenziademanio.it</a> and it is immediately discussed on the <a href="https://groups.google.com/d/msg/spaghettiopendata/3urxhbaSwqk/bG5iTolCCwAJ">Spaghetti Open Data</a> mailing list.
The first thought was "Few ideas but very confused", since the terms of the licence were not clear and, in any case, the data released was terribly aggregated.
The <a href="http://www.agenziademanio.it/export/download/demanio/sala_stampa/15_07_31-Comunicato-stampa-OpenDemanio_Agenzia-del-Demanio.pdf">press release</a> however gave good hope for possible evolutions of the platform.
And so, in early January 2016, finally<img class=" wp-image-100015 alignright" src="http://de.straba.us/wp-content/uploads/2016/01/opendtademanio.png?resize=398%2C296" sizes="(max-width: 398px) 100vw, 398px" srcset="http://de.straba.us/wp-content/uploads/2016/01/opendtademanio.png?resize=300%2C223 300w, http://de.straba.us/wp-content/uploads/2016/01/opendtademanio.png?w=600 600w" alt="opendtademanio" width="105" height="21" /> a much richer new version, with clarity on the licences and with the list of buildings in the State's real estate assets managed by the Agenzia del Demanio across the entire national territory.
A dataset with a full 32,691 entries inside it, for each of which, for every building, it is possible to know the address and the asset category, accompanied by a description and, where possible, also the available square metres.
The only flaw, however: the data update is declared as of 31 December 2014, therefore a dataset that is useful, but which then requires further checks.

The site also presents the data on a map: a certainly useful topic, but one that also highlights some problems such as the precision of the coordinates.
And so, using the various zooms on the map, some imprecisions begin to appear that suggest that the geolocation is calculated by querying a geocoder without a real check that the data is correct (e.g. seeing whether it falls within the declared national/regional/provincial/municipal boundaries).

Querying the map also highlights some attributes that, in the file present in open data, seem to be entirely absent.<img class=" wp-image-100016 alignleft" src="http:///de.straba.us/wp-content/uploads/2016/01/agenziademanio_errore_mappa.png?resize=392%2C281" sizes="(max-width: 392px) 100vw, 392px" srcset="http://de.straba.us/wp-content/uploads/2016/01/agenziademanio_errore_mappa.png?resize=300%2C215 300w, http://de.straba.us/wp-content/uploads/2016/01/agenziademanio_errore_mappa.png?w=599 599w" alt="agenziademanio_errore_mappa" width="195" height="21" />
One of these is the availability of the property (= free or occupied).

From here curiosity pushes one to look at the calls the map makes, and to discover therefore that the data is available through the REST APIs of the Esri ArcGIS product.
Looking therefore at the calls to the <a href="http://dati.agenziademanio.it/arcgis/rest/services/demanio/ricercaPOI/MapServer/0/">Demanio service</a> and the <a href="http://resources.arcgis.com/en/help/rest/apiref/">API documentation</a> it then becomes easy to investigate the data and discover that those present on the server (and therefore on the map) are many more than those available for download (41,782 compared to 32,691).

<img class="wp-image-100019 alignright" src="http://de.straba.us/wp-content/uploads/2016/01/disponibilitaimmobile.png?resize=325%2C289" alt="disponibilitaimmobile" width="325" height="289" />

Moreover, many more attributes are available: at the very least the attributes "<em>DESCRSTATOOCCUPAZIONE</em>" and "<em>DESCRTIPOUTILIZZATORE</em>" make it possible to understand respectively whether the building is free and who makes use of it.

.. and so the good <a href="https://twitter.com/aborruso">Andrea Borruso</a>, anticipating many, had the chance to create a geojson file with all the <a href="https://gist.github.com/aborruso/c0bfd9a19ff5dff58db2">available data</a> which, put on a map, also shows that the geocoder used is not exactly perfect, since many data points fall outside the national borders even though their attributes declare that they represent Italian municipalities.

<img class="wp-image-100018 aligncenter" src="http://de.straba.us/wp-content/uploads/2016/01/demanioandrea.png?resize=741%2C414" sizes="(max-width: 741px) 100vw, 741px" srcset="http://de.straba.us/wp-content/uploads/2016/01/demanioandrea.png?resize=300%2C168 300w, http://de.straba.us/wp-content/uploads/2016/01/demanioandrea.png?resize=768%2C429 768w, http://de.straba.us/wp-content/uploads/2016/01/demanioandrea.png?w=984 984w" alt="demanioandrea" width="584" height="21" />

There is no shadow of a doubt that the work under way by the Agenzia del Demanio is delicate and that the choice, besides having a high moral value, is also courageous.
These small releases give good hope for the arrival of a product that will be increasingly important and strategic.
The watchword is collaboration.
