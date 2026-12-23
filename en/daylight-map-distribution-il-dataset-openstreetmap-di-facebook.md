---
layout: post
lang: en
title: "Daylight Map Distribution - Facebook's OpenStreetMap dataset"
date: "2020-03-10 23:48:17"
permalink: "/en/daylight-map-distribution-il-dataset-openstreetmap-di-facebook/"
translation_of: "/daylight-map-distribution-il-dataset-openstreetmap-di-facebook/"
ai_translated: true
original_url: "https://de.straba.us/daylight-map-distribution-il-dataset-openstreetmap-di-facebook/"
render_with_liquid: false
image: "/assets/images/medium/4b025f35d774e819.gif"
---

<!-- wp:paragraph -->
<p>When you look at a Facebook page that contains a map, that map is built with OpenStreetMap data.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108306,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/4b025f35d774e819.gif" alt="" class="wp-image-108306"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>for some years Facebook has made this choice, finding in OpenStreetMap the solution for having independence from map providers and control over the data.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This choice meant that Zuckerberg's company also became an active part in enriching OpenStreetMap data.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The most interesting project is <a rel="noreferrer noopener" aria-label="MapwithAI (opens in a new tab)" href="https://mapwith.ai/#13/36.70335/67.07788/0/55" target="_blank">MapwithAI</a> where, through the use of deeplearning techniques, data such as roads and buildings are extracted from satellite images, to then make them available to the community, which can integrate them directly into the database.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108314,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/4f1a33e920607d93.png" alt="" class="wp-image-108314"/><figcaption>summary diagram of how Map With AI works (source: Facebook)</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Alongside this tool, the Facebook team also developed a "continuous ingestion" platform presented at the <a href="https://2019.stateofthemap.org">2019 edition of State of the Map</a> - the annual international conference of OpenStreetMap users.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The presentation <a href="https://2019.stateofthemap.org/sessions/3WQKAX/">"Keepin' it fresh (and good)!” - Continuous Ingestion of OSM Data at Facebook</a> presents the <a href="https://engineering.fb.com/ml-applications/mars/">MaRS</a> service - Machine-augmented automatic Review System - which queues a series of checks on OpenStreetMap data before importing them into their own database, from which they then generate their maps.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The classic approach to importing data from OpenStreetMap to generate other services (maps, geocoding, routing...) is to create a copy of the data on your own machine, which is then progressively updated.<br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108308,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/903f508231acca52.jpg" alt="" class="wp-image-108308"/><figcaption>classic example of a work workflow on reusing openstreetmap data (source: Facebook)</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>In the case of MaRS, instead, the data are first checked by various algorithms that classify whether they are valid or not with respect to certain logics (e.g. possible errors or vandalism), to then be verified again and thus decide whether to import them or not</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108309,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/d475fcb02ed7ea8d.jpg" alt="" class="wp-image-108309"/><figcaption>the MaRS validation diagram (source: Facebook)</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>hence a more complex workflow that makes it possible to identify errors and improve the data and then facilitate the manual verification work.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108310,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/452ef6717abeb285.jpg" alt="" class="wp-image-108310"/><figcaption>the MaRS workflow (source: Facebook)</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>from 10 March 2020 - <a href="https://www.openstreetmap.org/user/migurski">Michal Migurski</a> of Facebook <a href="https://www.openstreetmap.org/user/migurski/diary/392416">announces</a> - on his OpenStreetMap page the "Daylight Map Distribution" resource </p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108311,"sizeSlug":"large"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/b64424e567fb31e5.jpg" alt="" class="wp-image-108311"/><figcaption>the current logo of Dalylight Map Distribution (source: Michal Migurski)<br></figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>A <a href="https://daylight-map-distribution.s3.amazonaws.com/pbf/planet-v0.1.osm.pbf">file in pbf format of 42gb</a> composed 100% of OpenStreetMap data extracted on 6 March 2020, which reflects the same characteristics as its parent (<a href="https://planet.openstreetmap.org">planet</a>) - and therefore also the same licence (ODbL) - with the only difference of containing data validated by Facebook.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>... a contribution that will surely change the way of seeing OpenStreetMap</p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/c14befeb2867">Original version on Medium</a></p>
