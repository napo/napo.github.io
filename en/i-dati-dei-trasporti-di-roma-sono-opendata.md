---
layout: post
lang: en
title: "Rome's transport data is #opendata"
date: "2013-12-13 19:51:07"
permalink: "/en/i-dati-dei-trasporti-di-roma-sono-opendata/"
translation_of: "/i-dati-dei-trasporti-di-roma-sono-opendata/"
ai_translated: true
original_url: "https://de.straba.us/i-dati-dei-trasporti-di-roma-sono-opendata/"
render_with_liquid: false
image: "/assets/images/wordpress/2013/12/rete_autobus_roma1-300x118.png"
---

<a href="/assets/images/wordpress/2013/12/rete_autobus_roma1.png"><img class="aligncenter size-medium wp-image-91240" alt="rete_autobus_roma" src="/assets/images/wordpress/2013/12/rete_autobus_roma1-300x118.png" width="300" height="118" /></a>
The coloured cloud in this image represents the network of connections between Rome's bus stops.
It is not a geographic layout, but distance between connections.
The image was processed with gephi, the colouring happens through the modularity class algorithm, while the sizes of the various circles and labels are scaled in relation to the number of connections between the various nodes.
The stops are the nodes, the connections instead are the stops reachable from that node.
In total there are 1162 nodes, which generate 5625 arcs (= connections) between them.
Zooming in a bit you can see it better.
<a href="/assets/images/wordpress/2013/12/zoomnetromabus.png"><img class="aligncenter size-medium wp-image-91241" alt="zoomnetromabus" src="/assets/images/wordpress/2013/12/zoomnetromabus-300x170.png" width="300" height="170" /></a>
From this network graph you can understand which are the most important nodes.
Just to give an example, the stop "<a href="http://www.openstreetmap.org/node/1468207589">TEATRO MARCELLO- ARA COELI</a>", near the Campidoglio<a href="http://www.openstreetmap.org/node/1468207589#map=18/41.89337/12.48167"><img class="aligncenter size-medium wp-image-91242" alt="map2" src="/assets/images/wordpress/2013/12/map2-300x219.png" width="300" height="219" /></a>
turns out to be the most connected node from which you can reach another 27 stops (in the terms of <a href="http://en.wikipedia.org/wiki/Social_network_analysis">social network analysis</a> its <a href="http://en.wikipedia.org/wiki/Degree_centrality">degree</a> is 27).
The average value per stop is 9.682.
This is the top 10.
<ol>
	<li><a href="http://www.openstreetmap.org/node/1468207589">TEATRO MARCELLO- ARA COELI</a></li>
	<li><a href="http://www.openstreetmap.org/node/561193781">ACRI- ARDIGO'</a></li>
	<li><a href="http://www.openstreetmap.org/node/1793880283">BERTINAZZI</a></li>
	<li><a href="http://www.openstreetmap.org/node/1678479960">VIALE SOMALIA- MASCAGNI</a></li>
	<li><a href="http://www.openstreetmap.org/node/1686425671">COLLI PORTUENSI- ARTOM</a></li>
	<li><a href="http://www.openstreetmap.org/node/1800051997">DAL VERME- GATTAMELATA</a></li>
	<li><a href="http://www.openstreetmap.org/node/1271055500">DALLA CHIESA</a></li>
	<li><a href="http://www.openstreetmap.org/node/1665325189">DEL FIOCCO- VALLE GIULIA</a></li>
	<li><a href="http://www.openstreetmap.org/node/1410071634">PIAZZA DELLA ROVERE</a></li>
	<li><a href="http://www.openstreetmap.org/node/1759727113">TUSCOLANA- CENTRALE ENEL</a></li>
</ol>
(note that they are all on openstreetmap).
Through other indicators you can identify other characteristics.
The calculations of the attributes are available at this address
<a href="http://de.straba.us/fermate_autobus_roma_sna/attributi_sna_fermate_roma.csv">http://de.straba.us/fermate_autobus_roma_sna/attributi_sna_fermate_roma.csv</a>
While at the page <a href="http://de.straba.us/fermate_autobus_roma_sna/autobus_roma.gexf">http://de.straba.us/fermate_autobus_roma_sna/autobus_roma.gexf</a> you can download the gefx file and at this address
<a href="http://de.straba.us/fermate_autobus_roma_sna/">http://de.straba.us/fermate_autobus_roma_sna/</a>
view the data (the file is large, so it takes a while to load, the advice is to search for a stop, for example <em>TERMINI</em>, in the appropriate box).
This data is released as open data in <a href="http://creativecommons.org/publicdomain/zero/1.0/">CC0</a>.
This calculation was done through the python script <a href="https://github.com/paulgb/gtfs-gexf">gtfs-gefx</a> starting by processing the data of the <a href="http://www.agenziamobilita.roma.it/servizi/open-data/">Rome mobility agency</a> which recently released this heritage as open data (cc-by licence).

The Rome mobility agency website also offers several very interesting resources, besides the file in gtfs format with the <a href="http://dati.muovi.roma.it/gtfs/google_transit.zip">very up-to-date transport timetables</a> (and it is the same one used by google transit), there are lots of geographic <a href="http://www.agenziamobilita.roma.it/servizi/open-data/dataset.html">datasets</a> (limited traffic zone gates, traffic lights, park-and-ride car parks ...) each accessible via <a href="http://www.esri.com/industries/landing-pages/geoservices/geoservices">GeoServices REST</a> complete with <a href="http://hub.qgis.org/wiki/17/Arcgis_rest?version=3">instructions on how to use them with software like qgis</a> and also <a href="http://www.agenziamobilita.roma.it/servizi/open-data/servizi-real-time.html">APIs to query the position of buses</a> in real time.
Finally, much of the technology used by the agency is also available with its <a href="http://www.agenziamobilita.roma.it/servizi/open-data/codice-sorgente.html">source code.</a> (GPL 2.0 licence).
Definitely an example to follow.
