---
layout: post
lang: en
title: "transport data: but why only for Google?"
date: "2011-12-28 18:04:33"
permalink: "/en/dati-dei-trasporti-ma-perche-solo-per-google/"
translation_of: "/dati-dei-trasporti-ma-perche-solo-per-google/"
ai_translated: true
original_url: "https://de.straba.us/dati-dei-trasporti-ma-perche-solo-per-google/"
render_with_liquid: false
image: "/assets/images/wordpress/2011/12/google_transit-300x220.png"
---

<img class="alignleft size-medium wp-image-1148" title="google_transit" src="/assets/images/wordpress/2011/12/google_transit-300x220.png" alt="" width="300" height="220" />For a long time now Google has been offering the Google Transit service - <a href="http://transit.google.com">http://transit.google.com</a>
It is a very useful service:

which bus/train/tram should you take to get as quickly as possible from one point of a city to another, also reaching one of the respective stops/stations on foot?

<img src="http://maps.google.com/help/maps/transit/partners/images/walk-64.png" alt="" width="38" height="38" /><img src="http://maps.google.com/help/maps/transit/partners/images/bus-64.png" alt="" width="38" height="38" /><img src="http://maps.google.com/help/maps/transit/partners/images/rail-64.png" alt="" width="38" height="38" /><img src="http://maps.google.com/help/maps/transit/partners/images/tram-64.png" alt="" width="38" height="38" />

The user enters the address where they are and the one they want to reach, and the system returns all the information needed, also in relation to the time of day when they are travelling.

To do this, Google needs data from the transport agencies. The "Google Transit Partner Program" - <a href="http://maps.google.com/help/maps/transit/partners/">http://maps.google.com/help/maps/transit/partners/</a> requires the data to be structured according to the GTFS format - General Transit Feed Specification, for which Google provides specifications and tools - <a href="http://code.google.com/intl/it-IT/transit/spec/transit_feed_specification.html">http://code.google.com/intl/it-IT/transit/spec/transit_feed_specification.html</a> - with open licences with very few constraints (CC-BY for the documentation and Apache License 2.0 for the software tools - <a href="http://code.google.com/p/googletransitdatafeed/">http://code.google.com/p/googletransitdatafeed/</a>).

<img class="alignright" src="http://www.gtfs-data-exchange.com/static/logo.png" alt="GTFS Logo" width="220" height="88" />Some of the GTFS feeds (= the resources from which to download the transport information of the various agencies) are made public on the site <a href="http://www.gtfs-data-exchange.com">http://www.gtfs-data-exchange.com</a>. Some of these data are released directly by the official sources, others are the result of scraping operations by users.

Browsing through the data available for Italy - <a href="http://www.gtfs-data-exchange.com/agencies/bylocation">http://www.gtfs-data-exchange.com/agencies/bylocation</a> - the list contains only Turin (from official sources) and the Sardinia region (from unofficial sources).
On the official Google Transit site - <a href="http://www.google.com/intl/it/landing/transit/text.html#eu">http://www.google.com/intl/it/landing/transit/text.html#eu</a> - the list is much longer, however: there are as many as 12 agencies:
<ul>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=45.536115,10.224066&amp;spn=0.04,0.1&amp;dirflg=r">Brescia</a> Brescia Trasporti SpA</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=45.88,9.4&amp;spn=0.6,0.97&amp;dirflg=r">Como</a> ASF Autolinee</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=44.413674,8.934374&amp;spn=0.047453,0.083513&amp;dirflg=r">Genova</a> AMT Genova</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=44.227634,9.803687&amp;spn=0.364502,0.600017&amp;dirflg=r">La Spezia</a> ATC</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=43.201172,13.601418&amp;spn=0.27179,0.518074&amp;dirflg=r">Marche</a> TRASFER</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=44.542092,10.889469&amp;spn=0.79969,0.801316&amp;dirflg=r">Modena</a> ATCM S.p.A. - Azienda Trasporti Collettivi e Mobilità</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=40.84,14.22&amp;spn=0.15,0.36&amp;lci=transit_comp">Naples</a> Transit layer only</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=44.62085,10.545194&amp;spn=0.746789,0.741183&amp;dirflg=r">Reggio Emilia</a> ACT</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=45.069399,7.687683&amp;spn=0.075651,0.136642&amp;dirflg=r">Torino</a> Gruppo Torinese Trasporti</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=43.46,11.05&amp;spn=3.55,5.84&amp;dirflg=r">Toscana</a> Trasporti Regionali</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=23.071897,3.41418&amp;spn=46.142457,15.541&amp;dirflg=r">Trentino</a> Trentino trasporti S.p.A. Servizio Urbano Trento</li>
	<li><a href="http://www.google.com/maps?ie=UTF8&amp;ll=45.548675,11.55021&amp;spn=0.187977,0.221751&amp;dirflg=r">Vicenza</a> AIM</li>
</ul>
At this point it is only natural to wonder where the GTFS feeds of these agencies are, and why they are available only to Google and not to anyone.
We are dealing with a public service whose information must be available to everyone (otherwise who is going to catch the bus if they do not know when it passes?).
<img src="/assets/images/wordpress/2011/12/opentripplannerlogo-300x56.png" alt="" title="opentripplannerlogo" width="300" height="56" class="alignleft size-medium wp-image-1159" />Allowing third parties to use these data too can give life to new services, to new ideas, probably better scaled to the reality of those who live in that city.
Besides the tools proposed by Google itself for interacting with the GTFS format, there are third parties who have developed similar applications.
Among these, OpenTripPlanner is worth mentioning - <a href="http://opentripplanner.org">http://opentripplanner.org</a>, software released under the LGPL licence, already used by several transport agencies too.

This is not something to keep hidden: these are PUBLIC transport data, and it is not acceptable that the only one to benefit most from them is a single company.
It is called Open Data, it is not difficult, they have already shown they have taken a good step forward by providing the data in GTFS; all that is needed is to make these addresses public and declare that they are in the public domain.
... let us hope something changes soon ...
