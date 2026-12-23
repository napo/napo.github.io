---
layout: post
lang: en
title: "Geographic data explosion: analysis of the first OvertureMaps Foundation release in Italy"
date: "2023-09-03 16:53:06"
permalink: "/en/esplosione-di-dati-geografici-analisi-del-primo-rilascio-di-overturemaps-foundation-in-italia/"
translation_of: "/esplosione-di-dati-geografici-analisi-del-primo-rilascio-di-overturemaps-foundation-in-italia/"
ai_translated: true
original_url: "https://de.straba.us/esplosione-di-dati-geografici-analisi-del-primo-rilascio-di-overturemaps-foundation-in-italia/"
render_with_liquid: false
image: "/assets/images/medium/9079063643eeea3b.png"
---

<!-- wp:heading -->
<h2 class="wp-block-heading">The origins and goal of the OvertureMaps Foundation and its first important release </h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>In the ever-evolving landscape of geographic information, the world witnessed <a href="https://napo.medium.com/overturemaps-cos%C3%A8-e-come-si-inserisce-nell-ecosistema-di-openstreetmap-70ce7ea057b3" data-type="link" data-id="https://napo.medium.com/overturemaps-cos%C3%A8-e-come-si-inserisce-nell-ecosistema-di-openstreetmap-70ce7ea057b3">an event of global resonance</a> in December 2022 with the formation of the <a href="https://www.overturemaps.org">OvertureMaps Foundation</a>. This foundation, which boasts the involvement of industry giants such as Amazon, Meta, Microsoft and TomTom, together with prominent new partners such as ESRI, has embraced the ambitious mission of strengthening current and future mapping products. Their goal? To create open, reliable, easy-to-use and interoperable mapping data, casting a shadow of uncertainty over how all this will translate into reality.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Now, in July 2023, the time has come to take a closer look at what represents the <a href="https://overturemaps.org/download/" data-type="link" data-id="https://overturemaps.org/download/">first data release of this initiative</a>. Known as <a href="https://github.com/OvertureMaps/data/#accessing-overture-maps-data" data-type="link" data-id="https://github.com/OvertureMaps/data/#accessing-overture-maps-data">Overture 2023-07-26-alpha.0,</a> this release offers a rich treasure of global geographic information divided into intriguing categories, including administrative boundaries, points of interest, buildings and transport networks. But how do these data compare with expectations and what new things do they offer to the world of geographic information? Let's find out together as we explore the details of this fascinating release.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110679,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/9079063643eeea3b.png" alt="" class="wp-image-110679"/></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2 class="wp-block-heading"><strong>Overture geographic data: the four categories chosen</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The data categories chosen are very "sexy", among the most requested of all, so much so that they have entered the <a href="https://eur-lex.europa.eu/legal-content/IT/TXT/HTML/?uri=CELEX:32019L1024#d1e32-79-1">list of high-value datasets</a> in the <a href="https://eur-lex.europa.eu/legal-content/IT/TXT/HTML/?uri=CELEX:32019L1024#d1e39-56-1">European open data directive</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>After all, they are at the basis of the needs in creating products and services for geographic information. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>If merely listing the categories already increases interest, to understand the data best it is necessary to go and look at them to see how really sexy they are.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>A first clue comes from the OMF (OvertureMaps Foundation) press release, which lists these characteristics: the <strong>administrative boundaries</strong> are at <strong>national and regional</strong> level with <strong>names translated into 40 languages</strong>, the <strong>points of interest</strong> are <strong>59 million</strong> points distributed across the whole globe, the <strong>buildings</strong>, on the other hand, are <strong>780 million</strong> represented in their <strong>perimeter</strong> with information on <strong>heights</strong>, and finally, the <strong>transport network</strong> data are processed and standardised to be used in the best way by software that deals with <strong>route calculation</strong>, thus being able to integrate real-time traffic information or speed limits on individual segments. <br>It also explains what the <strong>main sources</strong> are: data collected, created and held by Meta, Microsoft, ESRI, TomTom and a great deal, a very great deal, from <strong>OpenStreetMap</strong>.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110681,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/fc33320683638396.png" alt="" class="wp-image-110681"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Each dataset is accompanied by detailed documentation, which includes information on the geometry (expressed in WGS84 latitude and longitude) of an object and its properties. These properties are organised into subcategories, allowing greater detail<br>For example:<br>a place is made up of its coordinates (geometry) and has in its properties the name attribute which, in turn, can appear in three alternatives: official name, common name and alternative name, and then have for each the corresponding name in different languages.<br>All this is of course expressed in the syntax of <a href="https://www.json.org/json-it.html">JSON</a> objects.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110680,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/3b468c3a5fa350ff.png" alt="" class="wp-image-110680"/></figure>
<!-- /wp:image -->

<!-- wp:heading -->
<h2 class="wp-block-heading">The distribution format and access via cloud systems</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The data are <a href="https://github.com/OvertureMaps/data/#5-download-the-parquet-files" data-type="link" data-id="https://github.com/OvertureMaps/data/#5-download-the-parquet-files">distributed</a> in the <a href="https://aborruso.github.io/posts/duckdb-intro-csv/#parquet" data-type="link" data-id="https://aborruso.github.io/posts/duckdb-intro-csv/#parquet">parquet</a> format, with a total <a href="https://github.com/OvertureMaps/data/#5-download-the-parquet-files" data-type="link" data-id="https://github.com/OvertureMaps/data/#5-download-the-parquet-files">download</a> of over<strong> 200 GB</strong>. In addition, they can be queried without downloading them using tools such as <a href="https://github.com/OvertureMaps/data/#1-amazon-athena-sql" data-type="link" data-id="https://github.com/OvertureMaps/data/#1-amazon-athena-sql">Amazon Athena</a>, <a href="https://github.com/OvertureMaps/data/#2-microsoft-synapse-sql">Microsoft Synapse</a>,  <a href="https://github.com/OvertureMaps/data/#4-apache-sedona-python--spatial-sql">Apache Sedona</a> and <a href="https://github.com/OvertureMaps/data/#3-duckdb-sql">DuckDB</a>.<br>This solution appears very high-performing and intelligent, even though they are not yet accessible to those who use classic <a href="https://it.wikipedia.org/wiki/Geographic_information_system" data-type="link" data-id="https://it.wikipedia.org/wiki/Geographic_information_system">GIS</a> software.<br>The documentation, especially when using <a href="https://aborruso.github.io/posts/duckdb-intro-csv/" data-type="link" data-id="https://aborruso.github.io/posts/duckdb-intro-csv/">DuckDB</a>, provides clear instructions on how to convert these data into traditional formats such as the old and still widespread ESRI Shapefile, as well as into more modern formats such as geopackage or geoparquet.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110682,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/f9abc4f956b867fe.png" alt="" class="wp-image-110682"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p><br>OvertureMaps' main challenge is to cover the entire globe, and currently, the only source that manages to do so is OpenStreetMap. So it is no surprise that the distributed data follow a schema defined by OMF with a correspondence on the geometries and many of the attributes.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>At present, those that derive entirely from OpenStreetMap are those of the public transport networks. The building data also derive from OpenStreetMap but in turn are integrated with those offered by <a href="https://www.microsoft.com/en-us/maps/bing-maps/building-footprints" data-type="link" data-id="https://www.microsoft.com/en-us/maps/bing-maps/building-footprints">Microsoft</a> and by the <a href="https://daylightmap.org/" data-type="link" data-id="https://daylightmap.org/">DayLightMap</a> distribution (a copy of the OpenStreetMap data revisited and managed by Meta with control and verification tools) where <a href="https://daylightmap.org/2022/12/02/building-heights.html" data-type="link" data-id="https://daylightmap.org/2022/12/02/building-heights.html">they have estimated the heights</a> in some US cities. For this reason, these two categories make use of the <a href="https://it.okfn.org/odbl/index.html" data-type="link" data-id="https://it.okfn.org/odbl/index.html">ODbL</a> licence.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The points of interest and administrative boundaries products, on the other hand, come from the companies that belong to OMF and the licence used is <a href="https://de.straba.us/community-data-license-agreement-permissive-una-licenza-opendata-ben-studiata/">CDLA-Permissive</a> - a very convenient attribution-type licence that overcomes some of the constraints of CC-BY.<br>The points of interest come, for the most part, from Facebook and are all those data in which members of the platform have reported their business, or reported places, restaurants, associations and more in a georeferenceable form such as a street number or a point on a map.<br>The boundaries, on the other hand, are a TomTom product.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Going into more detail, I analysed the data within the Italian boundary by extracting the data with DuckDB once downloaded (this is the solution that takes up the most disk space but with the fastest waiting times).<br>All the commands used and the data converted into geopackage format, divided by region and enriched with ISTAT attributes such as region code, province code, municipality code and name, can be reached at this GitHub page - <a href="https://github.com/napo/overturemaps_italy">https://github.com/napo/overturemaps_italy</a> </p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110683,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/00131beb23bea10f.png" alt="" class="wp-image-110683"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Without going into the details of comparing the objects contained with other data sources with national coverage (in particular in the <a href="https://www.igmi.org/it/dbsn-database-di-sintesi-nazionale" data-type="link" data-id="https://www.igmi.org/it/dbsn-database-di-sintesi-nazionale">DBSN of the Istituto Geografico Militare</a>), the final considerations are as follows:</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading"><strong>A detailed analysis: administrative boundaries, buildings and more</strong></h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><strong>Administrative Boundaries</strong><br>the added value of the resource offered by OvertureMaps is that of having names in more than one language (up to 40), information that is in any case also available from what is offered by <a href="https://www.naturalearthdata.com/downloads/" data-type="link" data-id="https://www.naturalearthdata.com/downloads/">NaturalEarthData</a>.<br>The problem of the accuracy of boundaries and of continuous changes nevertheless remains high.<br>In Italy, in recent years, there have been <a href="https://energia.regione.emilia-romagna.it/notizie/notizie-home/2021/due-comuni-dalle-marche-allemilia-romagna">regions that have changed their boundaries</a>, therefore - if one wants to operate only within the Italian boundary - the resource of the <a href="https://www.istat.it/it/archivio/222527" data-type="link" data-id="https://www.istat.it/it/archivio/222527">ISTAT administrative limits</a> remains much more effective.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Buildings</strong><br>What is fascinating about the OMF press release regarding buildings is the possibility of seeing integrated into what OpenStreetMap already offers also those of Microsoft and, more particularly, the estimated heights. <br>Unfortunately, however, on Italian territory, the available buildings are exactly those of OpenStreetMap with no further addition of information.<br>Therefore, the heights are those entered by those who contribute to the project or that derive from imported data.<br>In the data one can find both the height value in metres and the number of floors. Many are empty.<br>The fact that the community has also started entering the number of floors also depends a lot on the representations that come from <a href="https://streets.gl/#41.89026,12.49309,45.00,0.00,1500.00" data-type="link" data-id="https://streets.gl/">streets.gl</a>: just understand which building it is, go to OpenStreetMap, enter the number of floors and return to streets.gl to see it appear in 3D.<br>The coverage map also highlights where there is a greater concentration of contributions in OpenStreetMap, thus seeing northern Italy and some regions of the south (in particular Puglia) particularly rich in detail and others less rich.<br>Here, the current Italian resource with greater coverage is that of the <a href="https://www.igmi.org/it/dbsn-database-di-sintesi-nazionale" data-type="link" data-id="https://www.igmi.org/it/dbsn-database-di-sintesi-nazionale">DBSN of the Istituto Geografico Militare</a> but it is in any case lacking heights. A very important piece of information that makes it possible to improve city planning in particular on issues such as energy, climate change, noise etc...</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Transport Networks</strong><br>here the resource, as written previously, is entirely based on OpenStreetMap and is divided into two categories: road arcs and connection points.<br>Here the added value that OMF offers is that of the work of subdividing into arcs which thus allows those who work in the transport sector to find themselves faced with a pre-packaged product useful for domain experts.<br>At present attributes such as number of lanes, road width, type of pavement, speed limits, type of vehicles that can access, etc... are present but not in a uniform manner. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Points of Interest</strong><br>Given the premises, the points of interest product appears to be by far the newest, as it captures an everyday need (= knowing a place to reach, whether it is a square, a business or a library or ...) and does so on the basis of the data with which users populate Facebook.<br>One would therefore expect a wide list of points with numerous types, up to date and well maintained.<br>In reality it is not so and the reason is quite simple: when one creates a Facebook page or fills in one's profile, one begins to pay attention to a whole series of information including the address where the business is located. Some enter a point on a map, some settle for the suggestion, also because then one often asks oneself what the significant point to show is (e.g. does a sports club put its registered office or its main playing field?) and therefore then does not complete the registration; moreover, when a business then works, the location data are then "forgotten" and when, unfortunately, it closes (and with covid we have had many) the page continues to remain open.<br>Then there are issues of jokey profiles, non-existent places, redundant places (e.g. a city square) and more.<br>Certainly the main source is not only Facebook (references to Microsoft are also found) and, very probably, it is also data imported from other sources (e.g. the museums of the Ministry of Cultural Heritage); the result, however, is that one has data on non-existent places or businesses that no longer exist or - even worse - badly positioned.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><a href="https://bdon.org/">Brandon Liu </a>has created a <a href="https://bdon.github.io/overture-tiles/places.html#5.17/43.045/12.384">map</a> that shows these data.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110673,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/7ce257cdd6f08fbe.png" alt="" class="wp-image-110673"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The points are so badly positioned that some end up in the sea.... </p>
<!-- /wp:paragraph -->

<!-- wp:image {"align":"center","id":110674,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image aligncenter size-full"><img src="/assets/images/medium/2999b5d819ecbc96.gif" alt="" class="wp-image-110674"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>the data are also complete with a confidence value from 0 to 1 that indicates how much a point really exists ... only that, even if it can give an indication that the place really exists, even on a very high confidence interval (e.g. 0.98) some points continue to remain in the middle of the sea....</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110677,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/2cff3f7be10be335.gif" alt="" class="wp-image-110677"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The data made available in the GitHub repository I created have only the points that are on dry land.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>It is nevertheless a very important resource and one that can definitely be useful.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2 class="wp-block-heading">Conclusion</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><br>This <strong>alpha zero</strong> release of OvertureMaps shows us what is cooking and offers important work of <strong>reorganisation</strong> of <strong>data</strong> sources that the companies that are part of it can access.<br>The attention they are putting into it is also very high in order to create <strong>reusable products;</strong> the <strong>dependence</strong> on <strong>OpenStreetMap</strong> is very <strong>high</strong>, in particular in places such as <strong>Italy</strong>.<br>At present the biggest <strong>work</strong> is in creating a <strong>shared schema</strong>; the next will certainly be that of <strong>integration</strong> between multiple <strong>sources</strong> and of <strong>quality verification</strong> tools.<br>It is a long path in the creation of a new <strong>open data</strong> source that it is hoped will help the movement (starting from those laws that support it), increase quality and continue to give energy to OpenStreetMap. <br>However, regarding this last aspect, it will also be the community's task to assert its own rights</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For those who, in the meantime, want to <strong>poke around</strong> in the data without downloading, the advice is to look at the <a href="https://msbarry.github.io/planetiler-overture-demo/#5.03/43.9/12.37">map</a> created by<strong> </strong><a href="https://twitter.com/msb5014" data-type="link" data-id="https://twitter.com/msb5014">Mike Barry</a>: the data are shown in their raw form with all the available attributes.<br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":110678,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/7f05235d088feb93.png" alt="" class="wp-image-110678"/></figure>
<!-- /wp:image -->

<p><a href="https://medium.com/p/94f2114a25f8">Original version on Medium</a></p>
