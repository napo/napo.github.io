---
layout: post
lang: en
title: "Free software and sustainability: the story of SpatiaLite and Alessandro Furieri"
date: "2020-08-05 15:26:17"
permalink: "/en/software-libero-e-sostenibilita-la-storia-di-spatialite-e-alessandro-furieri/"
translation_of: "/software-libero-e-sostenibilita-la-storia-di-spatialite-e-alessandro-furieri/"
ai_translated: true
original_url: "https://de.straba.us/software-libero-e-sostenibilita-la-storia-di-spatialite-e-alessandro-furieri/"
render_with_liquid: false
image: "/assets/images/medium/d33757977570c555.png"
---

<!-- wp:heading -->
<h2>PREMISE</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Alessandro Furieri is a brilliant Italian developer who created the Spatialite project: a geospatial extension to SQLite that contributes to a great many successful projects.<br>The latest version of <a href="https://www.gaia-gis.it/gaia-sins/index.html">Spatialite</a> took a long time to come out for various reasons that Alessandro wrote about in the mailing list connected to the project.<br>What he wrote is in English, and with his permission I made my translation into Italian.<br>I believe this is an important story, one to reflect on, which helps us understand how much free software projects need competent people and sustainability in order to exist.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The original story can be found here <a rel="noreferrer noopener" href="https://groups.google.com/g/spatialite-users/c/vKLokX4aSVU/m/qNDZDBoSAwAJ" target="_blank">https://groups.google.com/g/spatialite-users/c/vKLokX4aSVU/m/qNDZDBoSAwAJ</a></p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator"/>
<!-- /wp:separator -->

<!-- wp:heading -->
<h2>What has happened to SpatiaLite in recent years</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>or also "<strong>the Spatialite business model</strong>", or also "<strong>the professional career of an open source developer</strong>"</p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>I suppose many of you are curious to know why the development of SpatiaLite slowed down sharply in recent years, and worst of all was completely frozen in the last two years.<br>Here is the full story; it is a long story, so get ready for a rather long read.</p><cite>Alessandro Furieri</cite></blockquote>
<!-- /wp:quote -->

<!-- wp:heading {"level":4} -->
<h4>The distant past</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>I started working as a freelance C developer and software consultant in the early 1980s. <br>Until the end of the last century my main clients were always small municipalities, outlying hospitals and small transport companies located mainly in Tuscany.<br>They all had very little money to spend on buying software systems and I was able to offer ultra-cheap solutions based on low-cost Xenix or SCO Unix: a single PC, two to five dumb terminals and a couple of dot matrix printers were enough to meet the requirements of these small and unsophisticated organisations.<br>Even though the software required was fairly simple to develop and was managed by a single person (yours truly), it was exactly what my clients expected to solve their problems.<br>Many of these installations of mine ran uninterrupted for 10-15 years and when they came to the end of their course, abandoned and replaced by new industrial solutions, they left many users prey to nostalgia and regrets.<br>By the early 2000s it had become very difficult to withstand competition from Windows and so all this work of mine had to come to an end.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4>New experiences</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>In the first 10 years of the new century I was hired as a software consultant by the Transport Department of the Tuscany Region; my initial task was to design and administer a rather large and complex database containing all the bus and train timetables and service calendars covering the whole region.<br>Only later did the request emerge to complete the database by integrating all the geographic data relating to stops, routes and the road network.<br>That was my first contact with geospatial data.<br>Again, I had to face the problem of unbearable costs: the licence costs of ESRI and Oracle Spatial software were completely beyond the available resources and the alternative open source solutions at the time were rather immature and unreliable and / or extremely complex, so I decided to write my own application software from scratch.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>My first attempts were based on MS Access, but it was clear that it was too crude and limited a solution. Later, however, I discovered the wonderful SQLite with its intelligent architecture that allows you to add endless SQL functions … and finally <em>SpatiaLite was born.</em></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108406,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/d33757977570c555.png" alt="" class="wp-image-108406"/><figcaption>the spatialite logo</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>After an initial period of spread limited to within the Tuscan community of public transport service planners, I understood that SpatiaLite could have a more general field of application, so I finally decided to release a full-fledged <em>open source </em>project.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4>The following years</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>At the end of my contract with the transport department I was able to continue the development of SpatiaLite for two or three years using my savings: my previous income was good enough to allow me this solution, also thanks to the fact that, being a rather thrifty person, I did not have large expenses.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>It then happened that SpatiaLite attracted the attention of the Territorial and Environmental Information System of the Tuscany Region, with the consequence that it began to generously fund the project for several years.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>That I can consider the <em>Golden Age</em> of SpatiaLite; in fact the software became a robust, complete and powerful processing tool for processing huge amounts of geospatial data in a surprisingly efficient way without losing its intrinsic simplicity and lightness.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Unfortunately, like every good thing in life, it was absolutely clear that such a magical combination could not last forever: a new source of funding was absolutely necessary.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4>New experiences</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Around 2014 a new job opportunity unexpectedly emerged: the Tuscany Region had decided to launch a revolutionary reform of its public transport system.<br><br>Instead of continuing with the well-established historical system based on many independent local companies (mainly owned by Municipalities and Provinces) operating under conditions of protected monopoly, it decided that all public transport services across the whole region now had to be managed by a single integrated company operating according to EU free-market competition rules.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>As a result, a European public tender was launched to identify the new company in charge of managing all public transport networks in Tuscany for the following 11 years.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I will give a few numbers to better understand the context; it is about 5,500 workers and 3,000 means of transport, for a total monetary value of over 4 billion euros.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>As later emerged, this was by far the most important and richest public tender ever launched in Europe for the public transport sector.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><em>The two contenders</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>at the end of the day, only two bids ended up competing in the tender: one made up of the coalition of all the historic Tuscan operators, the other instead by the French RATP  (the operator of metro and bus services in Paris and the fifth transport company in the world), which already managed the Florence tram network.<br>The French were obviously at a strong disadvantage since they lacked direct first-hand experience of the Tuscan territory, but they quickly made up for it by creating a team of senior local consultants. I was hired into that team to support all the project activities by managing a spatial database of all bus services.<br>It was more or less the same role I had had in my previous experience, and initially it seemed a very reasonable commitment, well paid and not requiring extraordinary effort.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The initial agreement was for six months to support my colleagues in preparing the industrial project and financial planning; in case of victory, I expected to support the transition process during the first year of operations.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>As you can understand, it was a very reasonable commitment and was fully compatible with continuing the development of <em>SpatiaLite</em>: unfortunately no forecast ever proved more fallacious than this one, as I will explain to you later.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><em>The dispute</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>At the end of the public tender the Tuscany Region chose the French bid, mainly because it had more solid financial stability and stronger industrial experience at an international level.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>As a result, my colleagues and I began carefully planning what appeared, on the surface, to be an imminent transition process to quickly start our operations. We unfortunately discovered, however, that many <em>unforeseen obstacles </em>were present everywhere.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Simply put, our competitors simply refused to accept the final outcome of the public tender and started an endless series of judicial appeals at every possible level, starting from the Tuscan Administrative Court, passing through the Italian Council of State and arriving as far as the Court of Justice of the European Union.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>All their <em>appeals</em> were regularly <em>rejected</em>, but in the meantime the years passed and nothing happened while waiting for the end of all the judicial proceedings.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>From my limited personal point of view this meant that what was expected to be a short commitment lasting no more than a couple of years unexpectedly ended up being a not-so-simple long-term commitment of six years (so far).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>But the worst of the story is yet to come.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><em>The last two years and Spatialite</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Starting from the last months of 2018 it was fairly clear that the endless series of judicial proceedings was finally reaching its natural end, so we were preparing for an imminent transition.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The French management had become nervous, because time was passing and future prospects were still unclear, so in trying to compensate for all this it devised an endless series of constantly updated emergency plans so as to be ready to face any possible future scenario.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For me it was a real tragedy, because being the only member of staff able to extract useful data from our spatial database I was continually overwhelmed by endless requests, one more urgent than the other.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>All our efforts were in vain; our competitors simply refused to start the transition process as required by Tuscany, so the handover date was continually postponed month by month.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I was forced to <em>leave</em> <em>SpatiaLite</em> to its fate simply because <em>I had no free time</em> to devote to software development. For many long months I was no longer a software developer, I had simply become an SQL machine crushing one query after another at a frantic pace.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Given that I had already been burned by previous bad experiences, when any forecast about the future development of SpatiaLite had soon proved unrealistic because of the pressure of external events completely outside my personal control, I decided to <em>interrupt</em> any <em>interaction</em> with the <em>community</em>, reserving the right to <em>return</em> once again in <em>better times </em>and only when I finally had some tangible result to show.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108405,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/0bad4a496e806e35.jpg" alt="" class="wp-image-108405"/><figcaption><a href="https://www.flickr.com/people/28293006@N05">Martin SoulStealer</a> - <a href="https://commons.wikimedia.org/wiki/Flickr">Flickr</a>: <a href="https://www.flickr.com/photos/28293006@N05/8144747570">Mexican Standoff</a><br>Scene from a "steampunk" convention, The Asylum, Lincoln, England, September 2012 CC-BY</figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":4} -->
<h4>The current state</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>In the meantime the "<em>Tuscan bus war</em>" had become a major political case, with far-right nationalist and anti-EU "<em>Italexit</em>" parties protesting against the announced "<em>French invasion</em>" and the consequent "<em>betrayal of national interests conferring precious strategic value to Italy's worst enemies </em>”.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Finally we have now reached a situation of perfect stalemate. It is the most classic "<a href="https://it.wikipedia.org/wiki/Stallo_alla_messicana" target="_blank" rel="noreferrer noopener">Mexican standoff</a>" in which nobody has the slightest idea of the final outcome of this hard confrontation.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>All the administrative courts insist that Tuscany should quickly materialise the practical effects of the public tender.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The national antitrust authority is threatening our competitors, announcing exemplary punishments for their dilatory behaviour aimed at prolonging their monopoly privileges forever.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>On the other side, accepting our competitors' complaints, the public prosecutor of Florence is accusing the president of Tuscany of fraud and forgery for illegally favouring the French victory for political reasons.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This spring the Coronavirus emergency simply added a final touch of further madness.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><em>And now ...</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Fortunately, starting from the beginning of last July an unexpected miracle happened; a sudden "<em>armed truce</em>" began when it became absolutely evident to everyone that the stalemate will continue at least until the next election of a new president of Tuscany scheduled for next 20 September.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I immediately took advantage of a whole month of unexpected peace and relaxation and the <a rel="noreferrer noopener" href="https://www.gaia-gis.it/fossil/libspatialite/index" target="_blank">Release Candidate of SpatiaLite 5.0..0 </a>is finally ready.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I have absolutely no idea about the future; the "<em>Tuscan bus war"</em> can easily start again once more in the coming weeks, any possible forecast is simply impossible.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For now I am fairly satisfied to have been able to reach such a critical point and such a long-awaited milestone.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>… and this is the end of the story (at least, for now)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph {"align":"right"} -->
<p class="has-text-align-right">Alessandro Furieri</p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/19b5993e1b83">Original version on Medium</a></p>
