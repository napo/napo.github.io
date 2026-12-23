---
layout: post
lang: en
title: "Forget London and Berlin, Rome's public transport is the top of open data"
date: "2014-02-05 23:47:14"
permalink: "/en/altro-che-londra-e-berlino-il-trasporto-pubblico-di-roma-e-il-top-dellopendata/"
translation_of: "/altro-che-londra-e-berlino-il-trasporto-pubblico-di-roma-e-il-top-dellopendata/"
ai_translated: true
original_url: "https://de.straba.us/altro-che-londra-e-berlino-il-trasporto-pubblico-di-roma-e-il-top-dellopendata/"
render_with_liquid: false
image: "/assets/images/wordpress/2014/01/pavia_mapnificent-300x245.png"
---

<p style="text-align: justify">Every time I travel to large cities I always try to plan my trip using public transport and, often, very often, I come away satisfied.<br />
Among the cities where I have easily found planning systems managed directly by the transport company are Berlin, Prague, London. But the one that never ceases to amaze me is Rome.</p>

<p style="text-align: justify"><strong> I know well that someone will already be wondering if I have gone mad, I also admit </strong>that most of my trips are planned well in advance and that, for the most part, they require travelling to well-served places. Knowing then that it is a distant trip, I arm myself with patience, aware that the whole day will be dedicated to the whole trip.</p>

I admit, however, that sometimes I have waited several times for the bus at the stop in vain, since some runs had been skipped. In planning my trips I have always made use of official sources, and therefore, in this case, the <a href="http://www.agenziamobilita.roma.it">Rome mobility agency</a>.

<p style="text-align: justify"><strong>Currently the service is based on Google, which, however excellent a </strong>service it may be<strong>,</strong> is in any case based on cartography whose updating and contents that appear are not managed directly by the public administration.<br />
Among other things, to join this service, transport companies must package the data according to the GTFS format (whose <a href="https://developers.google.com/transit/gtfs/reference?hl=it">specifications</a> are made public by Google), an effort that brings several advantages (first of all to Mountain View), including being able to make use of various applications.</p>

<p style="text-align: justify"><strong>One of these is Mapnificent which, given a point, makes it possible to view what </strong>the area covered by public transport within a given time interval is.<br />
<a href="http://www.chefuturo.it/wp-content/uploads/2014/01/pavia_mapnificent.png"><img class="aligncenter  wp-image-28484" alt="pavia_mapnificent" src="/assets/images/wordpress/2014/01/pavia_mapnificent-300x245.png" width="520" height="400" /></a> The service covers the whole world and, currently, is available for only two Italian cities: <a href="http://www.mapnificent.net/torino/">Turin</a> (among the first in Italy to open this type of data) and <a href="http://www.mapnificent.net/pavia">Pavia</a> (instead among the recent cases).<br />
There are several open source applications able to handle this data, among them: <a href="https://github.com/paulgb/gtfs-gexf">gtfs-gefx</a>, the converter to the gefx format that makes it possible - through the <a href="https://gephi.org">Gephi</a> software - to apply social network analysis algorithms on the graph of connections between bus stops; <a href="http://opentripplanner.com/">opentripplaner</a>, which totally replaces Google's product (thus extending multimodal transport scenarios); <a href="https://github.com/UlmApi/livemap">livemap</a>, which allows a <a href="http://live.ulmapi.de/map">visualisation</a> in pseudo-real time of where the buses are, etc&#8230;</p>

<p style="text-align: justify"><strong>Many and varied applications that explore the scenarios of the transport world</strong>, all possible by having access to the data, and even more easily when the open data paradigm is embraced.<br />
And so, last month, at Rome's mobility agency, they sniffed out this opportunity, and - without making big announcements - they opened up an important resource such as transport data.</p>

<p style="text-align: justify"><img class="aligncenter  wp-image-28485" alt="odataroma" src="/assets/images/wordpress/2014/01/odataroma.png" width="489" height="584" /></p>

<p style="text-align: justify">Going to the page <a href="http://www.agenziamobilita.roma.it/servizi/open-data/">http://www.agenziamobilita.roma.it/servizi/open-data/</a> you access the open data section of the site.</p>

The initial slogan, after the welcome, presents itself with the phrase &#8220;<em>You don't need to know how to program to use our infomobility services.</em>&#8220;.<br />
The page is titled &#8220;Open Data&#8221;, but the resources on display are many more than simple data:

<ul style="text-align: justify">
<li><a href="http://www.agenziamobilita.roma.it/it/strumenti-per-i-webmaster.html">tools for webmasters:</a> a series of mini applications to insert into your own website to enrich it with map functions for planning transport and more.</li>
<li><a href="http://www.agenziamobilita.roma.it/it/dataset.html">dataset</a>: the real open data section, updated when necessary with data accompanied by geographical coordinates such as <a href="http://dati.muovi.roma.it/gtfs/google_transit.zip">the Local Public Transport network</a> (the same dataset that is supplied to Google), the boundaries and gates of the ZTL (limited traffic zones), traffic light systems, etc&#8230;</li>
<li><a href="http://www.agenziamobilita.roma.it/it/api-real-time.html">real-time API</a>: web services - aimed at developers - that enable the creation of applications able not only to plan routes, but also to obtain real-time information from what is monitored by the public transport network (very simply, knowing whether a bus is arriving).</li>
<li><a href="http://www.agenziamobilita.roma.it/codice-sorgente.html">source code</a>: that is, the source code of most of the software that governs the services offered<br />
by the agency. A very important choice, able to create knowledge-sharing networks and to offer broad transparency on how the delicate IT system of local public transport is managed.</li>
</ul>

<p style="text-align: justify"><strong>This is a far from trivial choice, an excellent example of open data that does not</strong> stop at merely publishing the data but also provides a wide range of tools that favour its reuse.</p>

<blockquote>
<p style="text-align: justify">Such a courageous choice is, from my point of view, an indication of transparency and confidence in the work being done.</p>
</blockquote>

<p style="text-align: justify"><strong>Currently very few mobility agencies have made a</strong> similar choice. Virtuous cases are those of <a href="http://www.tper.it/tper-open-data">TPer of the Emilia Romagna Region</a>, <a href="http://www.5t.torino.it/">5T of Turin</a> and <a>SASA of Bolzano</a> (side note: absolutely worth seeing is the <a href="http://bus.meran.eu/">real-time bus application of Merano</a>), where however such a complete list of resources as the Roman one is not presented; often APIs and data are presented (sometimes <a href="http://opensasa.info/doku.php?id=it:start">not exactly open data</a>) but very rarely also widgets and <a href="http://sasabus.org/it/home">source code</a>.</p>

<p style="text-align: justify">The release of this data generated, at the time, small experiments by people who amused themselves identifying which are the <a href="http://de.straba.us/2013/12/13/i-dati-dei-trasporti-di-roma-sono-opendata/">most connected stops</a>, or those <a href="http://www.forsi.it/node/143">closest</a> to each other.</p>

The public transport sector is a much-discussed topic full of complaints, but data are objective descriptions of facts and free of ambiguity. Access to them makes it possible to verify problems, understand new scenarios, identify new routes and therefore help.<br />
Therefore, the wish I make for Rome is that its <a href="http://www.romafaschifo.com/2013/12/polizia-municipale-di-roma-capitale.html">Roman civic hackers</a> get moving soon in order to use this heritage for the purpose of improving the city.

<p style="text-align: justify">Trento, 5 February 2014<br />
Maurizio Napolitano</p>
