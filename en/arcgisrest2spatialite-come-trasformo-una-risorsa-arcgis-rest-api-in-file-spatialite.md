---
layout: post
lang: en
title: "arcgisrest2spatialite: how I turn an ArcGIS Rest API resource into a spatialite file"
date: "2015-01-15 19:32:32"
permalink: "/en/arcgisrest2spatialite-come-trasformo-una-risorsa-arcgis-rest-api-in-file-spatialite/"
translation_of: "/arcgisrest2spatialite-come-trasformo-una-risorsa-arcgis-rest-api-in-file-spatialite/"
ai_translated: true
original_url: "https://de.straba.us/arcgisrest2spatialite-come-trasformo-una-risorsa-arcgis-rest-api-in-file-spatialite/"
render_with_liquid: false
image: "http://de.straba.us/wp-content/uploads/2015/01/fabbricato_umbria_wgs84-300x276.png"
---

Because of <a href="https://twitter.com/aborruso">Andrea Borruso</a> and <a href="https://twitter.com/simonecortesi">Simone Cortesi</a> I started looking at the<a href="http://resources.arcgis.com/en/help/arcgis-rest-api/index.html"> ArcGIS Rest API.</a>

It was all because of this blog post<a href="http://de.straba.us/wp-content/uploads/2015/01/fabbricato_umbria_wgs84.png"><img class=" size-medium wp-image-94656 alignright" src="http://de.straba.us/wp-content/uploads/2015/01/fabbricato_umbria_wgs84-300x276.png" alt="fabbricato_umbria_wgs84" width="300" height="276" /></a>
<a href="http://blog.spaziogis.it/2014/12/29/take-the-best-use-the-rest/">http://blog.spaziogis.it/2014/12/29/take-the-best-use-the-rest/</a>

from which I started investigating the house numbers and buildings of the Umbria Region to create a <a href="http://www.gaia-gis.it/gaia-sins/">spatialite</a> file
<a href="https://github.com/osmItalia/dati-umbria">https://github.com/osmItalia/dati-umbria</a>

starting first from a <a href="https://github.com/osmItalia/dati-umbria/blob/master/download_civici_umbria.sh">bash script</a> and then creating a <a href="https://github.com/osmItalia/dati-umbria/blob/master/download_dati_umbria.py">python script</a> rewriting the code of <a href="https://github.com/Schwanksta/python-arcgis-rest-query">another project</a>

Having fun, I discovered that there are many geoportals that use this technology.
Here is a list obtained from a simple query on <a href="https://www.google.it/search?&amp;q=arcgis%2Frest++site:.it">google</a>
<ul>
	<li>Umbria
<a href="http://geo.umbriaterritorio.it/ArcGIS/rest/services">http://geo.umbriaterritorio.it/ArcGIS/rest/services</a></li>
        <li>Puglia
<a href="http://webapps.sit.puglia.it/arcgis/rest/services">http://webapps.sit.puglia.it/arcgis/rest/services</a></li>
	<li>Lombardia
<a href="http://www.cartografia.regione.lombardia.it/ArcGIS10P/rest/services">http://www.cartografia.regione.lombardia.it/ArcGIS10P/rest/services</a>
<a href="http://www.cartografia.regione.lombardia.it/ArcGIS10/rest/services">http://www.cartografia.regione.lombardia.it/ArcGIS10/rest/services</a></li>
	<li>Sicilia
<a href="http://map.sitr.regione.sicilia.it/ArcGIS/rest/services"> http://map.sitr.regione.sicilia.it/ArcGIS/rest/services</a></li>
	<li>Val D'Aosta
<a href="http://prep-mappe.regione.vda.it/ARCGIS/REST/services/"> http://prep-mappe.regione.vda.it/ARCGIS/REST/services/</a></li>
	<li>Province of Bologna
<a href="http://cst.provincia.bologna.it/ArcGIS/rest/services/"> http://cst.provincia.bologna.it/ArcGIS/rest/services/</a></li>
	<li>Province of Brescia
<a href="http://sit.provincia.brescia.it/arcgis/rest/services"> http://sit.provincia.brescia.it/arcgis/rest/services</a></li>
	<li>Province of Cremona
<a href="http://geoportale.provincia.cremona.it/ArcGIS/rest/services"> http://geoportale.provincia.cremona.it/ArcGIS/rest/services</a></li>
	<li>Province of Foggia
<a href="http://sportellotelematico.provincia.foggia.it/arcgis/rest/services/"> http://sportellotelematico.provincia.foggia.it/arcgis/rest/services/</a></li>
	<li>Province of Trapani
<a href="http://www.provincia.trapani.sitr.it/ArcGIS/rest/services/"> http://www.provincia.trapani.sitr.it/ArcGIS/rest/services/</a></li>
	<li>Province of Enna
<a href="http://www.provincia.enna.sitr.it/ArcGIS/rest/services"> http://www.provincia.enna.sitr.it/ArcGIS/rest/services</a></li>
	<li>Province of Napoli
<a href="http://sit.provincia.napoli.it/arcgis/rest/services"> http://sit.provincia.napoli.it/arcgis/rest/services</a></li>
	<li>Province of Sondrio
<a href="http://geoportale.provinciasondrio.gov.it/ArcGIS/rest/services"> http://geoportale.provinciasondrio.gov.it/ArcGIS/rest/services</a></li>
	<li>Province of Ravenna
<a href="http://gis.provincia.ra.it/ArcGIS/rest/services"> http://gis.provincia.ra.it/ArcGIS/rest/services</a></li>
	<li>Municipality of Bologna
<a href="http://sitmappe.comune.bologna.it/arcgis/rest/services"> http://sitmappe.comune.bologna.it/arcgis/rest/services</a></li>
	<li>Municipality of Venezia
<a href="http://sit.comune.venezia.it:6080/arcgis/rest/services"> http://sit.comune.venezia.it:6080/arcgis/rest/services</a></li>
	<li>Municipality of Pavia
<a href="http://webgis.comune.pv.it/arcgis/rest/services"> http://webgis.comune.pv.it/arcgis/rest/services</a></li>
</ul>
... the nation<a href="http://de.straba.us/wp-content/uploads/2015/01/arcgis2spatialite.png"><img class=" size-medium wp-image-94657 alignleft" src="http://de.straba.us/wp-content/uploads/2015/01/arcgis2spatialite-246x300.png" alt="arcgis2spatialite" width="246" height="300" /></a>al cartographic portal <a href="http://www.pcn.minambiente.it/arcgis/rest/services">http://www.pcn.minambiente.it/arcgis/rest/services</a> and <a href="http://ags.globogis.it/ArcGIS/rest/services">private parties who work with the public sector</a>

From here came the idea of <a href="https://github.com/napo/arcgisrest2spatialite">arcgisrest2spatialite</a>, an object written in python accompanied by some <a href="https://github.com/napo/arcgisrest2spatialite/tree/master/bin">command-line scripts</a> to lower the threshold of difficulty of use, all released under an open source licence.
The little project is here <a href="https://github.com/napo/arcgisrest2spatialite">https://github.com/napo/arcgisrest2spatialite</a>

I have included a bit of documentation on how to install everything.

There are many things still to do and, surely there is some bug ... but meanwhile, to start with, I would say it is fine.

Any feedback is welcome
