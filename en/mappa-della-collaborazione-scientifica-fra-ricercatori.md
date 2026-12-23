---
layout: post
lang: en
title: "Map of scientific collaboration among researchers"
date: "2011-02-08 17:55:08"
permalink: "/en/mappa-della-collaborazione-scientifica-fra-ricercatori/"
translation_of: "/mappa-della-collaborazione-scientifica-fra-ricercatori/"
ai_translated: true
original_url: "https://de.straba.us/mappa-della-collaborazione-scientifica-fra-ricercatori/"
render_with_liquid: false
image: "/assets/images/wordpress/2011/02/collabo1-150x150.jpg"
---

<a href="http://olihb.com/about/">Olivier H. Beauchesne</a> - a researcher at <a href="http://www.science-metrix.com/">Science-Metrix</a> - after seeing the <a href="http://de.straba.us/2010/12/14/visualizzazione-rete-di-relazioni-di-amicizie-in-facebook/">map of Facebook friendship relationships</a> created by <a href="http://www.facebook.com/paulgb">Paul Butler</a> (an intern at Facebook), immediately became convinced that, with the data held by the company he works for, he could create something similar.

<figure class="wp-caption"><a href="/assets/images/wordpress/2011/02/collabo1-150x150.jpg"><img class="size-full wp-image-704" title="mappa collaborazione fra ricercatori - Europa" src="/assets/images/wordpress/2011/02/collabo1-150x150.jpg" alt="" width="150" height="150" /></a></figure>

Science-Metrix creates metrics on the impact of scientific publications around the world based on bibliographic citations; therefore, having access to scientific journal sites such as Elsevier's Scopus and Thomson Reuter's Web of Science, they can reconstruct citation networks, authors and their affiliations, abstracts, etc.
From this data Olivier was thus able to create aggregates of scientific collaboration between cities all over the world.
In other words, if a researcher at UCLA (University of California, Los Angeles) collaborated with a researcher at the University of Tokyo, he noted that there had been a connection, at least once, between the city of Los Angeles and that of Tokyo.
If this situation was then repeated for other researchers from other institutions in the same cities, he simply repeated this relationship as many times as he identified it.
Once the list was complete, he obtained, via <a href="http://geonames.org">geonames.org</a>, the coordinates of each city in his dataset.
In the following steps he did nothing but replicate the work done by Paul Butler, so he used a Mercator projection to project the geographic coordinates onto the map and the <a href="http://it.wikipedia.org/wiki/Ortodromia ">great-circle</a> algorithm to trace the lines of collaboration between cities.
The brightness value of the lines, instead, is the result of the logarithm of the number of collaborations between the two cities and the logarithm of the distance between those same two cities.
<p style="text-align: left;">

<figure class="wp-caption"><a href="/assets/images/wordpress/2011/02/collabo_links1.jpg"><img class="size-large wp-image-706 " title="rete di collaborazione fra ricercatori" src="/assets/images/wordpress/2011/02/collabo_links1-1024x512.jpg" alt="" width="717" height="358" /></a></figure>

</p>
<p style="text-align: left;">The map, as in the Facebook one, highlights the borders of the nations most involved.</p>
<p style="text-align: left;">As can be seen, there is strong collaboration among researchers from European states, the USA and Japan, with China, India and Brazil following behind.</p>
<p style="text-align: left;">It is a pity that <a href="http://olihb.com/about/">Beauchesne</a> did not release the dataset with the addition of temporal data. A further development could be to make temporal snapshots of it in order to see how some nations have evolved.</p>
<p style="text-align: left;">The jpg file of the map is available at this address <a href="http://collabo.olihb.com/collabo_links.jpg">http://collabo.olihb.com/collabo_links.jpg</a> (10Mb 9000x4500), while at the site <a href="http://collabo.olihb.com">http://collabo.olihb.com </a>the map can be explored using zoom tools.</p>
<p style="text-align: left;"></p>
<p style="text-align: left;"></p>
<p style="text-align: left;"></p>
