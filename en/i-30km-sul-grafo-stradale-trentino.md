---
layout: post
lang: en
title: "The 30km on the Trentino road graph"
date: "2021-03-09 17:39:45"
permalink: "/en/i-30km-sul-grafo-stradale-trentino/"
translation_of: "/i-30km-sul-grafo-stradale-trentino/"
ai_translated: true
original_url: "https://de.straba.us/i-30km-sul-grafo-stradale-trentino/"
render_with_liquid: false
image: "/assets/images/medium/c5cef6c48a20e773.png"
---

<!-- wp:heading -->
<h2>Introduction</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>It was mid-December 2020 and the &quot;<a href="https://www.gazzettaufficiale.it/eli/id/2020/12/18/20G00196/s" data-type="URL" data-id="https://www.gazzettaufficiale.it/eli/id/2020/12/18/20G00196/s">Christmas Decree</a>&quot; was coming out, defining yellow, orange and red days with the rules on movement.<br>In the decree a sibylline sentence that reads &quot;<em>movement is also permitted from municipalities with a population not exceeding 5,000 inhabitants and for a distance not exceeding 30 kilometres from their respective boundaries, excluding in any case movement towards provincial capitals.</em>&quot;<br>from there, together with my friends <a href="https://twitter.com/aborruso">Andrea Borruso </a>and <a href="https://twitter.com/totofiandaca">Salvatore Fiandaca </a>we gave life to the &quot;<a href="https://ondata.github.io/30cappa/">30Cappa</a>&quot; project: interpreting, on the basis of open data and geospatial analysis, how to calculate these 30km.<br>Reading and re-reading the decree <a href="https://ondata.github.io/30cappa/#faq4">we decided</a> to do the calculation as the crow flies (helped also by a slide from Prime Minister Conte).<br>The project, born for fun and well explained by the <a href="https://ondata.github.io/30cappa/#faq">FAQ</a> and by the <a href="https://medium.com/tantotanto/il-decreto-di-natale-in-chilometri-8af38744a7d5">article</a> that launched it, received many visits and, with the evolution of the emergency measures with the yellow, orange and red zone issues, then became a reference point on the subject.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Controversy was never lacking (and often for not having read the <a href="https://medium.com/tantotanto/il-decreto-di-natale-in-chilometri-8af38744a7d5">published</a> documentation all the way through).<br>And many turned up their noses at the as-the-crow-flies calculation.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The Autonomous Province of Trento, at the moment it became an orange zone, took up the decree again and specified the <a href="https://www.ufficiostampa.provincia.tn.it/Comunicati/Zona-arancione-le-regole-per-gli-spostamenti">&quot;rules</a>&quot; better.<br>In particular it was specified that the calculation must be done <em>&quot;on the basis of the chosen route and not as the crow flies&quot;</em>, starting however always from the municipal boundaries.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>There is no shadow of a doubt that seeing the distances calculated on aerial distance is surprising for the amount of space covered; moreover, it can make you smile seeing that the mountains are covered too.<br>Our initial work was precisely meant to highlight this problem, like that of enclaves (= municipalities made up of several geographical areas that are not contiguous with each other).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The calculation by distance travelled on the road graph is therefore certainly more correct as a parameter to adopt, bearing in mind that - precisely because of this nature - the main arterial roads can also be in an area where it is forbidden to arrive (the provincial capital municipality and the neighbouring regions)  but necessary to move in order to reach a place.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>The calculation on the road graph</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The steps to calculate the traversable area go through these 4 steps<br><br><strong>1 . identifying the municipalities with up to 5,000 inhabitants</strong><br>as done in the previous work, this is calculated by taking the administrative boundaries offered by ISTAT, to which the demographic data are then associated according to the latest data available from the site <a href="http://demo.istat.it">demo.istat.it</a> (data from January 2020).<br>From there it is just a matter of filtering where the population value is up to 5,000 inhabitants.<br><br><strong>2. identifying the access points to the municipality on the boundary</strong><br>The only open data resource available for this is OpenStreetMap.<br>The steps are:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>downloading the OpenStreetMap road graph <br>(an excellent resource is the data export service offered by the HOT project - Humanitarian OpenStreetMap Team).</li><li>transforming the geometries of the municipal boundaries from polygons to lines</li><li>identifying the intersection points</li></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>these operations can be done with any geospatial analysis software (QGIS, Spatialite, Postgis, Geopandas, Mapshaper ...)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>3. calculating the isodistances starting from the identified access points</strong><br>by isodistance we mean a line drawn on a map that connects the points reachable on a road graph at the same distance starting from a starting point.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This operation can also be done by any geospatial analysis software, just as it can be calculated by online services among the most famous: iso4app, openrouteservice, mapbox...</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>4. defining the area allowed by the provincial resolution</strong><br>once the area of the 30km isodistance has been obtained, the subsequent steps are:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>union with the municipal area</li><li>clipping inside the provincial boundary</li><li>possible clipping of the area of the municipality of Trento as it is the provincial capital.</li></ul>
<!-- /wp:list -->

<!-- wp:heading -->
<h2>The Trentino case</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>In Trentino the total number of municipalities is 166, of which 146 (about 88%) are those with up to 5,000 inhabitants.<br>These represent almost 226,000 inhabitants (41% of the population) and cover 64% of the territory</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108494,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/c5cef6c48a20e773.png" alt="" class="wp-image-108494"/><figcaption>the areas in blue represent the municipalities of Trentino with up to 5,000 inhabitants</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Many of these have very large boundaries. For example, the surface area of Valdaone  (1166 inhabitants) is 177 km² (that of Palermo is 159).<br>Such a large extent therefore allows a citizen of Valdaone to go far.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Valdaone<br></h3>
<!-- /wp:heading -->

<!-- wp:image {"id":108495,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/b3d2d7bdefdb2f98.png" alt="" class="wp-image-108495"/><figcaption>in red the municipal boundary of Valdaone, in black that of the Autonomous Province of Trento <br>background map @OpenStreetMap</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Most of Valdaone, however, is sparsely inhabited</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108497,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/f38c9bc1c23d1248.png" alt="" class="wp-image-108497"/><figcaption>the municipal boundary of Valdaone on a Wikipedia map @OpenStreetMap</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>consequently, its road connections are also tied to the orography of the place.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108498,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/3891f6a377de3069.png" alt="" class="wp-image-108498"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>and this is well confirmed by the calculation of the 30km isodistance</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108499,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/c536b63493ca9cb4.png" alt="" class="wp-image-108499"/><figcaption>in ochre colour it defines the area of 30km of traversability from the municipal boundaries</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>from this isodistance you then have to proceed as described previously for the calculation of the complete area.<br>The geojson file can be downloaded <a href="https://raw.githubusercontent.com/napo/pat30k/main/data/022232.geojson">here</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Tre Ville</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>An extremely interesting case is that of the Municipality of Tre Ville, whose territorial extent is over two areas very distant from each other, and the area with the smaller surface area turns out to be the most inhabited one  (hamlets of Ragoli and Preore).</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108500,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/255161297dfb720a.png" alt="" class="wp-image-108500"/><figcaption>the extent of the Municipality of Tre Ville (in red) made up of 2 enclaves</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>in this case too the area with the larger surface area (Palù) is largely mountain, but with an important detail: it is part of the area of the Madonna di Campiglio cable car facilities - a place of great tourist attraction</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108501,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/c56961e792eefc12.png" alt="" class="wp-image-108501"/><figcaption>the two enclaves of Tre Ville</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Here, therefore, the calculation must take into consideration the perimeters of both areas and, moreover, since it lies along the route of some important connecting arteries of the Trentino road graph, the area that can be reached in 30km on the road graph turns out to be very large.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108502,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/7033a22c98f7a7bb.png" alt="" class="wp-image-108502"/><figcaption>the area of the 30km isodistance covered by the Municipality of Tre Ville</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>in this case the only operation to do to complete the area is to also join the Palù enclave into the area. <br>Here is the geojson file for the <a href="https://raw.githubusercontent.com/napo/pat30k/main/data/022247.geojson">download</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Terre d'Adige</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Choosing instead a municipality of the Piana Rotaliana - therefore very close to the &quot;centre of gravity&quot; of Trentino - the result is even more interesting.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The case is that of Terre d'Adige. This too is a municipality over two areas, but very close to each other.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108503,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/b38fe72c3a50e8b9.png" alt="" class="wp-image-108503"/><figcaption>the boundary (in red) of Terre D'Adige</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The result of the calculation of the isodistance area covers a very significant area of Trentino (more or less, almost all the municipalities with the most inhabitants are reached).</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108504,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/2e1123ebad452b12.png" alt="" class="wp-image-108504"/><figcaption>the area of the 30km isodistance covered by the Municipality of Terre d'Adige</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>What immediately catches the eye is the fact that the area goes outside the provincial boundary and also passes through the provincial capital municipality (Trento).<br>While on the one hand one would think that these areas should be subtracted from the <a href="https://raw.githubusercontent.com/napo/pat30k/main/data/022251.geojson">isodistance</a> created, on the other it is right to ask the question of whether it is allowed to transit through them to arrive in the municipalities where it is instead allowed to arrive.</p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>Conclusions.</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The purpose of this analysis is not to encourage travelling the famous 30km; the advice always remains to respect the rules so that all this no longer makes any sense.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The main purpose is to answer those who, until now, have raised the question of the calculation on the road graph and to show, once again, how much it all still needs clarification.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The fact remains that the rule of common sense applies, as does checking with law enforcement.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I will make the code of what was developed to do this calculation public as soon as possible.<br>As for setting up a service that shows the areas, as was done for 30Cappa with Andrea and Salvatore, I prefer to postpone it to another time or - even better - to never, because, like everyone, I am rooting for a return to that everyday life we had more than a year ago.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/bbc05945ecbe">Original version on Medium</a></p>
