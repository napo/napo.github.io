---
layout: post
lang: en
title: "You do know that CAP codes are not open data, right?"
date: "2021-04-02 22:31:00"
permalink: "/en/lo-sai-vero-che-i-cap-non-sono-open-data/"
translation_of: "/lo-sai-vero-che-i-cap-non-sono-open-data/"
ai_translated: true
original_url: "https://de.straba.us/lo-sai-vero-che-i-cap-non-sono-open-data/"
render_with_liquid: false
image: "/assets/images/medium/cd26a2217f5ff474.png"
---

<!-- wp:paragraph -->
<p>CAP - Codice di Avviamento Postale (postal code) is one of the best-known acronyms of all, since it is one of those answers you have to give on most of the forms we fill in when we deal with the public administration (and not only). It is a piece of information we are asked for so many times and for which - if we do not have the answer - we always find someone able to give it to us (or at worst we go to the <a href="https://www.poste.it/cerca/index.html#/risultati-cerca-cap/">Poste Italiane</a> website) that it is normal to consider it public domain. It is therefore quite natural to think that if you need the CAP data (as a download) these are open data.<br>The sad truth, however, is that this perception is completely wrong: CAP data are not open data (according to the definition in the <a href="https://docs.italia.it/italia/piano-triennale-ict/codice-amministrazione-digitale-docs/it/v2018-09-28/_rst/capo5_sezione1_art52.html">CAD</a>). A first clue is the fact that, on the page dedicated to <a href="https://www.poste.it/cerca/index.html#/risultati-cerca-cap/">searching for CAP codes</a>, the reCAPTCHA <em>"I am not a robot"</em> appears, as a first obstacle for anyone wanting to do scraping.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108515,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/cd26a2217f5ff474.png" alt="" class="wp-image-108515"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>then, relying on a search engine, you arrive in the <a href="https://business.poste.it/professionisti-imprese/prodotti/cap-zone-dati-integrabili-in-sistemi-geografici-gis.html?wt.ac=1473808657679">Business section of Poste Italiane</a> to find wonderful resources on CAP codes managed by Poste Italiane with no download and clearly for a fee (whose costs and purchasing methods are delegated to a "contact us")</p>
<!-- /wp:paragraph -->

<!-- wp:image {"align":"center","id":108516,"sizeSlug":"large","linkDestination":"none"} -->
<div class="wp-block-image"><figure class="aligncenter size-large"><img src="/assets/images/medium/14b55c5b53e6b760.png" alt="" class="wp-image-108516"/><figcaption>the CAP-based products of Poste Italiane</figcaption></figure></div>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The product '<a href="https://business.poste.it/professionisti-imprese/prodotti/cap-zone-dati-integrabili-in-sistemi-geografici-gis.html?wt.ac=1473808657679">CAP Zone</a>" is certainly the one expected by all the people who ask the question "<em>Where can I get a file with the geometries of the geographical areas of Italy's CAP codes?</em>".<br>And the expectation is therefore to have a file, in a geographical format (e.g. ESRI Shapefile) containing the polygons of the more than 4,600 CAP areas of Italy. And this product answers exactly that question, and the only file publicly available (with no information on the terms of reuse) is the one with the <a href="https://business.poste.it/business/files/1476497631594/banchedati-cap-zone-demo-database.zip">CAP codes of Milan</a>.<br>The description of the dataset explains, with a few keywords, the relevance of the reuse scenarios of what can be done with these data</p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>"The classification of the territory can be used in contexts of logistics, marketing, sales and emergency management."</p><cite>Cap Zone - Poste Italiane</cite></blockquote>
<!-- /wp:quote -->

<!-- wp:paragraph -->
<p>Moreover, the <a href="https://business.poste.it/business/files/1476497594035/banchedati-cap-zone-scheda-prodotto.pdf">technical documentation</a> shows the amount of data that Poste Italiane has: for each CAP area, information is available such as the number of homes, shops and offices present, updated every two months.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Each of Poste Italiane's CAP-related products leaves you even more surprised. In particular the product "<a href="https://business.poste.it/professionisti-imprese/prodotti/cap-delivery-points.html?wt.ac=1473808657679">Cap Delivery Points</a>" which contains<em> "the list of letter boxes associated with street numbers for each municipality"</em> in Italy with "<em>more than 15 million street-number points, with latitude and longitude, and 1 million streets</em>" with two updates a year.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Street numbers!!!<br>One of the most requested databases of all, which AgID and Team Digitale <a href="https://docs.italia.it/italia/daf/pianotri-schede-bdin/it/stabile/anncsu.html">identify</a> in ANNCSU - Archivio Nazionale dei Numeri Civici delle Strade Urbane (National Archive of Street Numbers of Urban Roads), rightly considering it to be of national interest ... and which we have not yet seen available (not even with a screenshot).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Now, we know very well that Poste Italiane is a private company, and therefore those datasets can be considered company assets, but we must also look at what the role of this company is, its history, how it is composed (it is a state-owned company in which <a href="https://it.wikipedia.org/wiki/Cassa_depositi_e_prestiti">Cassa Depositi e Prestiti</a> and the <a href="https://it.wikipedia.org/wiki/Ministero_dell%27economia_e_delle_finanze">Ministry of Economy and Finance</a> also appear) and more besides.<br>Characteristics that clearly justify its important role and legitimacy over postal codes, but which, at the same time, frame this company as one of those to which the <a href="https://eur-lex.europa.eu/legal-content/IT/TXT/?uri=CELEX:32019L1024">European PSI directive</a> (the one that sees the opening of the public information heritage) is addressed in the obligation to release data.<br>It cannot therefore be that this remains unobserved for much longer.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Probably one of the fears of whoever can take the decision on this opening is the loss of the sustainability that selling these data manages to give to that maintenance process, even though several variables are missing to form a concrete idea (very simply, how much do they cost?). What is certain is that Poste Italiane is in any case the data provider and can therefore decide on the release of those data by playing on variables such as update frequency, quantity, detail attributes and more, with which to decide what is open and what is not.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Of course, many reasons can be sought that try to justify why this resource has not yet been released as open data, except that<a href="https://web.archive.org/web/20071018194112/http://mail.fsfeurope.org/pipermail/press-release-it/2006q4/000137.html"> 15 years after the first data release action</a> taken by <a href="https://twitter.com/smaffulli">Stefano Maffull</a>i with the Free Software Foundation Europe and the ever more frequent requests for CAP codes on <a href="https://forum.italia.it/t/elenco-di-basi-di-dati-chiave-come-mai-non-ci-sono-piu-i-cap/1049">forums</a>, <a href="https://groups.google.com/g/spaghettiopendata/c/sCczOlYUONQ?pli=1">mailing lists </a>and <a href="https://www.facebook.com/groups/1417918208513933/search/?q=CAP">social networks</a> makes one think that by now they are only alibis.<br>It is then disconcerting to discover that, back in 2009, the <a href="https://de.straba.us/download/cap_istat_06042009_cc_by_nc.zip">CAP </a>data were made available by ISTAT in its <a href="https://blog.spaziogis.it/index.html_p=1173.html">Administrative Atlas</a>, (a <a href="https://web.archive.org/web/20101113224228if_/http://www.istat.it/dati/catalogo/20090728_00/cartografia.zip">136mb zip</a> with administrative boundaries, postal codes, prefectures, ports ...)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>It is therefore no coincidence that, as an April Fool's joke in 2021, an animated gif appeared showing the presence of postal codes as open data on dati.gov.it </p>
<!-- /wp:paragraph -->

<figure><img src="/assets/images/medium/5973d8d89a65a5b5.gif" alt="" /></figure>

<!-- wp:image {"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="http://de.straba.us/download/datigovit_cap.gif" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>An image whose <a href="https://twitter.com/napo/status/1377535523485532161">reactions</a> were first of joy and then became bitter once the irony was understood  </p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108518,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/8bdb1f15ec7533c3.png" alt="" class="wp-image-108518"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>What do we need to do for this to really happen?</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Some curiosities:<br>- Italian postal codes also include the subdivision of Vatican City and San Marino.<br>- Campione d'Italia has a Swiss code and Domodossola both an Italian and a Swiss one<br>- from wikidata/wikipedia it is possible to extract the postal codes, but without the geographical entities of the street directories<br>- in openstreetmap the geometries of the postal codes are not present, it is possible to do a reconstruction with voronoi diagrams starting from the points where they are associated with street numbers (except that there are still few of them)<br>- <a href="https://github.com/matteocontrini">matteo contrini,</a> on GitHub<a href="https://github.com/matteocontrini/comuni-json">, keeps a json with the postal codes up to date</a> (always without geographical coordinates)</p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/f40402915a6">Original version on Medium</a></p>
