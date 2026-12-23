---
layout: post
lang: en
title: "How to create a video showing a route on a map with OpenStreetMap data"
date: "2021-09-08 16:15:51"
permalink: "/en/come-creare-un-video-che-mostra-un-percorso-su-un-mappa-con-i-dati-di-openstreetmap/"
translation_of: "/come-creare-un-video-che-mostra-un-percorso-su-un-mappa-con-i-dati-di-openstreetmap/"
ai_translated: true
original_url: "https://de.straba.us/come-creare-un-video-che-mostra-un-percorso-su-un-mappa-con-i-dati-di-openstreetmap/"
render_with_liquid: false
image: "/assets/images/medium/a7279d28d6d3e521.png"
---

<!-- wp:heading -->
<h2>Epilogue</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p><strong>Matteo</strong> - "<em>Hi! Did you see that the European cycling championships are in Trento? We would like to make an animated map of the routes. Can you give us a hand?</em>"</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><strong>Napo</strong> - "<em>Gladly! Send me the information, as I am out and about right now</em>"</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>On WhatsApp, after 15 minutes, I get the message </p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>"Hi, Matteo told me you can make the maps for us. You will find the directions on the Municipality of Trento website on the page .... Thanks, Renzo".</p></blockquote>
<!-- /wp:quote -->

<!-- wp:paragraph -->
<p>You can see the result in the video in the article "<a href="https://www.ladige.it/video/europei-di-ciclismo-ci-siamo-il-calendario-della-chiusura-delle-strade-e-la-videomappa-del-percorso-1.2988671">European cycling championships, here we are: the road closure calendar and the video map of the route" </a></p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>HOWTO</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The "recipe" for creating the video with the map is in itself fairly simple, so much so that even Google Earth 5 has its own function for doing this <a href="https://support.google.com/earth/answer/148174?hl=it">operation</a>, starting from the "Add -&gt; Tour" menu, which can be done manually or through a GPX track.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The GPX track contains the route in its temporal sequence, stretch by stretch.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Google Earth is not the only software able to do this. An excellent alternative, with the possibility of changing backgrounds (except for the 3D part, though), comes from <a href="https://gpx-animator.app/">GPX Animator</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>A further advantage of GPX Animator is that you can arbitrarily define the values of the temporal sequences of the stretches of a GPX track.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>So the steps are 2:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>create the road graph</li><li>use GPX Animator to create the video</li></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>Here is how I did it in this specific case</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>create the road graph</h3>
<!-- /wp:heading -->

<!-- wp:image {"align":"left","id":108569,"width":252,"height":230,"sizeSlug":"full","linkDestination":"none"} -->
<div class="wp-block-image"><figure class="alignleft size-full is-resized"><img src="/assets/images/medium/a7279d28d6d3e521.png" alt="" class="wp-image-108569" width="252" height="230"/><figcaption>the information page on the Municipality of Trento website</figcaption></figure></div>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The Municipality of Trento created a <a href="https://www.comune.trento.it/Citta/Campionati-europei-di-ciclismo-8-12-settembre-2021/Viabilita">page</a> to let citizens know which areas will be affected by the route, this information, together with that of the official routes </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The routes are described day by day and I started from the one for 8 September 2021, where it reads</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator"/>
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p><strong>Wednesday 8 September</strong></p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li><strong>from 8.30 to 12 and from 13.45 to 17:&nbsp;</strong><em>corso del Lavoro e della Scienza, via Sanseverino, via Jedin, via al Desert, via del Ponte, via Stella, strada provinciale 90 </em>(as far as the Aldeno roundabout and back)<em>, strada provinciale 21 via della Gotarda, via Nazionale, via S. Vincenzo, via Madonna Bianca, via Degasperi, via Monte Baldo, via Olivetti</em>.</li></ul>
<!-- /wp:list -->

<!-- wp:separator -->
<hr class="wp-block-separator"/>
<!-- /wp:separator -->

<!-- wp:paragraph -->
<p>A costly solution, however, since you then have to look at each geometry, find the intersections, cut out what is not needed, etc... <br>A more successful alternative, then, is to have routing software calculate the route, choosing the various intersections as stops to reach.<br></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The choice thus fell quite naturally on OpenRouteService since, among its many features, it also allows the routes created to be exported in various formats (geojson and gpx first and foremost).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>And so I started building the route from the starting point, adding the various stops (in this case intersections)</p>
<!-- /wp:paragraph -->

<!-- wp:video {"id":108581} -->
<figure class="wp-block-video"><video controls src="https://de.straba.us/wp-content/uploads/2021/09/ors.mp4"></video><figcaption>how to use openrouteservice</figcaption></figure>
<!-- /wp:video -->

<!-- wp:paragraph -->
<p>As the type of vehicle I chose the car since, this being a professional cycling race, the roads used by the riders are exactly the same as those used by cars.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>From there I downloaded the file in format and processed it in <a href="http://umap.openstreetmap.fr/en/map/camponati-europei-ciclismo-2021-mercoledi-8-settem_653160#12/46.0235/11.1348">uMap</a>, doing a bit of cleaning up and to put the generated track online, also choosing styles, popup messages and more.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108586,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/1197560f422dd1ad.png" alt="" class="wp-image-108586"/><figcaption>from openrouteservice to umap</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>alternatively I could also have used <a href="https://gpx.studio/">GPX.studio</a>, giving up publishing the map, though, but obtaining some processing such as - for example - the elevation profile (a clip that is in any case useful for a possible video edit)<br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108591,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/58cf268a6bdb035f.png" alt="" class="wp-image-108591"/><figcaption>the GPX track seen with GPX.studio</figcaption></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3>create the video</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>at this point the work is all downhill, starting from downloading the track in GPX format from the uMap project created (or from GPX Studio).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The software used for the video is <a href="https://gpx-animator.app/">GPX Animato</a>r - software written in java and therefore multi-platform.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Installation goes without much trouble.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The first operation to carry out is to insert the track (Add Track) and configure it with the settings we prefer.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>My configuration chose the colour red for the track (1), a duration of one minute and therefore seconds for each stretch (2), a definition of 7 minutes to do the whole route (3) and finally I added the little bicycle icon to give the idea of the route (I took the default one and simply modified it).</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108593,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/a2c1d89dce6b8230.png" alt="" class="wp-image-108593"/><figcaption>the configuration of a GPX Animator track</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>As for the background map, we are spoilt for choice among all those used by those who collaborate on the OpenStreetMap project (from the various official renderings to the more specific ones such as OpenTopoMap, to orthophoto maps with global coverage such as Mapbox/ESRI/Maxar, to the more specific country-by-country ones for which reuse permission has been given).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Once I had obtained the rendering button, in a few minutes I had my video.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>... a video which I then rotated by 90 degrees using video editing software (<a href="http://avidemux.sourceforge.net/" target="_blank" rel="noreferrer noopener">a</a><a rel="noreferrer noopener" href="http://avidemux.sourceforge.net/" target="_blank">videmux</a>) since Trento stretches along an east-west axis, but maps are oriented towards the north.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108596,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/1862d363691cb7c9.gif" alt="" class="wp-image-108596"/><figcaption>a zoom on one area of the route</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>GPX Animator already does many nice things on its own (choice of scale level, framing on a geographical area, inserting an image, choice of logos, etc...) and, judging by its <a href="https://github.com/zdila/gpx-animator">github</a> repository, increasingly interesting developments will soon be seen.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Happy (videomap) hacking :)</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Links to the products used</h3>
<!-- /wp:heading -->

<!-- wp:list -->
<ul><li><a href="https://maps.openrouteservice.org">OpenRouteService</a>:  to create the routes</li><li><a href="https://umap.openstreetmap.fr">uMap</a>: to have a navigable map</li><li><a href="https://gpx.studio">GPX.studio</a>: to clean up the gpx file and the elevation profile</li><li><a href="https://gpx-animator.app/">GPX Animator</a>: to create the video with the GPX track drawn</li><li>.. the video editing software you prefer</li></ul>
<!-- /wp:list -->

<p><a href="https://medium.com/p/619720f15188">Original version on Medium</a></p>
