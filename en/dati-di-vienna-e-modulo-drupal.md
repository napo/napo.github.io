---
layout: post
lang: en
title: "Vienna data and a Drupal module"
date: "2011-12-14 17:43:20"
permalink: "/en/dati-di-vienna-e-modulo-drupal/"
translation_of: "/dati-di-vienna-e-modulo-drupal/"
ai_translated: true
original_url: "https://de.straba.us/dati-di-vienna-e-modulo-drupal/"
render_with_liquid: false
image: "/assets/images/wordpress/2011/12/logo_vienna.png"
---

<img class="alignleft  wp-image-1138" title="logo_vienna" src="/assets/images/wordpress/2011/12/logo_vienna.png" alt="" width="96" height="82" />
The municipality of Vienna today reports - <a href="http://data.wien.gv.at/apps/drupal-modul.html" target="_blank">http://data.wien.gv.at/apps/drupal-modul.html</a> - an initiative by the Austrian community of Drupal developers - <a href="http://www.drupal-austria.at/" target="_blank">http://www.drupal-austria.at/</a>

It is a Drupal module on Vienna's open data.
<img class="alignright" src="http://data.wien.gv.at/apps/images/drupalmodul-kl.jpg" alt="" width="256" height="144" />The project was born during the second DrupalCamp held in Vienna and makes it possible to represent, on a map (which uses OpenStreetMap as background) some geodata of the city (bike sharing stations, hospitals and universities).

At first glance it may seem like something simple, but, going into the details you discover that each piece of data is provided with a definition of the content type.
Type mapped onto the Schema.org vocabularies - <a href="http://www.schema.org" target="_blank">http://www.schema.org</a>
An operation that therefore makes it possible to distribute the data in <a href="http://en.wikipedia.org/wiki/RDFa" target="_blank">RDFa</a> format (therefore <a href="http://it.wikipedia.org/wiki/Dati_collegati" target="_blank">Linked Open Data</a>) complete with an endpoint <a href="http://it.wikipedia.org/wiki/SPARQL" target="_blank">SPARQL</a> service - <a href="http://austria.drupaldata.com/sparql" target="_blank">http://austria.drupaldata.com/sparql</a>

The demo of the Drupal module is on the site <a href="http://austria.drupaldata.com" target="_blank">http://austria.drupaldata.com</a> from which it is also possible to access the data catalogue in RDFa -<a href="http://austria.drupaldata.com/vienna/datasources" target="_blank"> http://austria.drupaldata.com/vienna/datasources</a>
In addition to Vienna's data, those of Linz are also available (another Austrian city that has opened its data - <a href="http://data.linz.gv.at/daten" target="_blank">http://data.linz.gv.at/daten</a>).

The module - although still under development - is available at this address <a href="http://drupal.org/project/odv" target="_blank">http://drupal.org/project/odv</a>
