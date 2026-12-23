---
layout: post
lang: en
title: "TRAVIC - Transit Visualization Client"
date: "2014-11-09 00:21:56"
permalink: "/en/travic-transit-visualization-client/"
translation_of: "/travic-transit-visualization-client/"
ai_translated: true
original_url: "https://de.straba.us/travic-transit-visualization-client/"
render_with_liquid: false
image: "/assets/images/wordpress/2014/11/travic.png"
---

<figure class="featured-image"><img src="/assets/images/wordpress/2014/11/travic.png" alt="TRAVIC - Transit Visualization Client" /></figure>

<blockquote>"What if we took all the GTFS sources that are publicly available and created a service out of them?"</blockquote>
That is very probably the question the development team at <a href="http://geops.de/" target="_blank">geOps</a> asked themselves in a discussion with the <a href="https://ad.informatik.uni-freiburg.de/" target="_blank">University of Freiburg</a>, from which the <a href="http://tracker.geops.ch/" target="_blank">TRAVIC</a> project was then born.
TRAVIC stands for Transit Visualizatio<a href="/assets/images/wordpress/2014/11/travic_world.png"><img class="alignright wp-image-94120" src="/assets/images/wordpress/2014/11/travic_world-300x203.png" alt="travic_world" width="500" height="340" /></a>n Client, and its purpose is to visualize transport data stored according to the "General Transit Feed Specification - <a href="https://developers.google.com/transit/gtfs/" target="_blank">GTFS</a>" specifications, the format <a href="http://maps.google.com/help/maps/mapcontent/transit/" target="_blank">required by Google from public transport agencies in order to appear</a> on the <a href="http://maps.google.com/intl/it/landing/transit/#dmy" target="_blank">Google Transit</a> service.
The <a href="http://maps.google.com/landing/transit/cities/index.html" target="_blank">coverage of Google Transit</a> has become almost global, but still few public transport agencies release the data for other purposes.
The TRAVIC development team decided to use the one on this wiki page -<a href="https://code.google.com/p/googletransitdatafeed/wiki/PublicFeeds" target="_blank"> https://code.google.com/p/googletransitdatafeed/wiki/PublicFeeds</a>, thus obtaining 202 data sources.
The application shows, according to the timetables, the expected position of a public transport vehicle at the same time as you are accessing the service.
It is therefore a forecast and not the actual value, but it is already an excellent service.
There are several similar applications; one of the first was the one created for the <a href="http://linz.faehrt.at/" target="_blank">public transport of Linz</a>, from which several experiments were then born, including the <a href="https://github.com/UlmApi/livemap" target="_blank">livemap</a> project.
The problems, however, have always been those of managing to bring a lot of information into the browser.
From here, the TRAVIC team had a brilliant idea: create a leaner system that brings to the client only the information associated with the area being visited, along the lines of what is the <a href="http://wiki.openstreetmap.org/wiki/Vector_tiles" target="_blank">vector tiles technology</a>, but scaled instead to the GTFS format.
From here was born the <a href="https://github.com/geops/trajserver" target="_blank">open source "trajserver" server</a>, equipped with everything needed to process the data and provide it to the client.

The client offers a very intuitive interface based on <a href="http://openlayers.org/" target="_blank">OpenLayers3</a>; as the zoom increases, coloured dots in motion appear, representing the public transport vehicles expected in that area at that given moment, using as background the "<a href="http://www.opencyclemap.org/" target="_blank">open cycle map</a>" rendering created on OpenStreetMap data.

<a href="http://tracker.geops.ch/?z=14&amp;s=1&amp;x=1239278.2080&amp;y=5790057.2758"><img class="aligncenter wp-image-94119 size-full" src="/assets/images/wordpress/2014/11/travic_bus5.png" alt="travic_bus5" width="824" height="652" /></a>

Clicking on each of them gives information on the name of the line (trains are also present), the highlighted route, and a summary diagram of the route expected to reach each stop.
It is also possible to speed up the animation to get an idea of possible changes.

The source code <a href="https://github.com/geops/TRAVIC" target="_blank">is available on github</a>; the service is experimental, but it remains in any case an excellent example of data reuse through open formats.
Another sign of Google's cleverness, but also of the obtuseness of public transport agencies that release data only to the big G and do not embrace the open data paradigm.
For now TRAVIC shows data from Turin, Rome, Trentino and some Austrian-German trains crossing our country.
Who knows if this will be an incentive to report other Italian GTFS sources that are currently open (e.g. Tuscany, Pavia, Palermo, Bari, Emilia-Romagna ...) and to have the map even richer with those who are still wondering whether it is worth opening the data.
