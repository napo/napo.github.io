---
layout: post
lang: en
title: "The environmental benefits of Trento's trees in euros"
date: "2022-07-22 17:47:13"
permalink: "/en/i-benefici-ambientali-degli-alberi-di-trento-in-euro/"
translation_of: "/i-benefici-ambientali-degli-alberi-di-trento-in-euro/"
ai_translated: true
original_url: "https://de.straba.us/i-benefici-ambientali-degli-alberi-di-trento-in-euro/"
render_with_liquid: false
image: "/assets/images/medium/0bcd074e45178456.jpg"
---

<!-- wp:heading {"level":3} -->
<h3>Introduction</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>In these days of great heat everyone is looking for a cool space and, trees are among the first places of shelter people look for outdoors</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The message that trees are important for everyone's well-being and that we must take action to plant more and more of them in cities is among those that are often repeated and that it is very hard not to believe.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>All of us appreciate all the benefits that trees bring, not only on the environmental front (lowering temperatures, reducing PM 2.5, reducing noise, drainage) but also on the ornamental one, like the effect of golden carpets left by the leaves of the <a href="https://www.mangiaviviviaggia.com/ginkgo-biloa-tempio-buddhista-cina/">ginkgo biloba</a> in autumn.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108683,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/0bcd074e45178456.jpg" alt="" class="wp-image-108683"/><figcaption>the thousand-year-old ginkgo biloba that every year creates a golden carpet in a Chinese Buddhist temple at the foot of Mount Zhongnan</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>We also know that there is the other side of the coin, the one where branches (or whole trees) fall, roots break pavements, leaves in autumn make people trip, or the husks of horse chestnuts, which besides falling on the heads of those walking along the tree-lined street, also contribute to puncturing bicycle tyres ...</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Issues that must also help us reflect on the fact that trees do not look after themselves and that care and monitoring are necessary and important costs.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Trees are therefore an important infrastructure (highly recommended are the articles "Trees as infrastructure: <a rel="noreferrer noopener" href="https://www.climate-kic.org/opinion/trees-as-infrastructure-pt-1/" target="_blank">part one</a> and part two" by <a rel="noreferrer noopener" href="https://darkmatterlabs.org/" target="_blank">Dark Matters Lab </a>and the <a rel="noreferrer noopener" href="https://treesasinfrastructure.com/#/" target="_blank">TreesAI</a> project) and so a legitimate question to ask is </p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Calculating the eco benefit</h3>
<!-- /wp:heading -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p>"but how much should we pay them for the work they do? What is the value of this eco benefit?"</p></blockquote>
<!-- /wp:quote -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108685,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/993b1abc13705c87.jpg" alt="" class="wp-image-108685"/><figcaption>the services that trees can provide to a city - Dark Matters Lab</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Over time, many people have asked themselves this question and, therefore, tools already exist such as the <a rel="noreferrer noopener" href="https://github.com/OpenTreeMap/otm-ecoservice" target="_blank">ecoservice</a> of <a rel="noreferrer noopener" href="https://opentreemap.github.io/" target="_blank">OpenTreetMap</a> or <a rel="noreferrer noopener" href="https://www.itreetools.org/tools/i-tree-eco" target="_blank">i-Tree-Eco</a> by <a rel="noreferrer noopener" href="https://www.itreetools.org/" target="_blank">I-Tree-Tools</a> which, on the basis of the scientific literature, starting from some important tree data such as species, height, circumference, crown width, geographical coordinates ... carry out the calculation of this work and, from there, associate the "price" with a series of (eco) benefits that trees produce.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Our representation</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>I therefore decided to think about how to represent this eco-benefit.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In this I invited Giacomo Cattelan - a student at the University of Trento - to do an internship at FBK on this topic.<br>In the spring of 2020 I had collected data from the<a rel="noreferrer noopener" href="https://gis.comune.trento.it/it/map/cartografia-generale/qdjango/22/" target="_blank"> webgis services of the Municipality of Trento</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Incomplete data but still useful for the purpose and on which, with Giacomo, we worked to clean them, harmonise them and fill in, where possible, plausible information on the basis of the attributes present (e.g. we estimated the crown width starting from the tree species, its height and the trunk diameter. Where this was not possible we chose not to consider the records.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Our table was thus reduced to 12.511 points: a reasonable and significant number to develop our project.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For calculating the eco benefit we went in the direction of i-Tree-Eco, while, for visualisation we researched various existing solutions and, the one that seemed most interesting to us is the one adopted by the city of <a rel="noreferrer noopener" href="https://tree-map.nycgovparks.org/" target="_blank">New York</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108686,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/7a633ce267454b73.png" alt="" class="wp-image-108686"/><figcaption>the platform that shows the value of the trees of the city of New York</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The result of Giacomo's work is therefore a map reachable at the address <a rel="noreferrer noopener" href="http://dcl.fbk.eu/trentotreesecobenefit/" target="_blank">http://dcl.fbk.eu/trentotreesecobenefit/</a> which highlights the value of part of the trees managed by the Municipality of Trento in 2020 (with the pros and cons described above) starting from its administrative subdivision, down to the level of the social hubs and of a single tree, or selecting an area as one pleases.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108689,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/0e7b3b266a229313.png" alt="" class="wp-image-108689"/><figcaption>what the application looks like</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>we thus discover that the 12.511 trees surveyed, belonging to 224 species (of which Celtis Australis - also called Bagolaro - is the most present with 1028 units), remove 1,801 kg of pollution, absorb 71,714 kg of CO2 and retain 2,270 kg of water.<br>Giving a cost to each of these activities we arrive at € 25.099.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Certainly with more precise and complete data - at least in terms of number of units - we would arrive at much larger values.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The map immediately highlights that the "Centro Storico Piedicastello" district is the one with the most trees surveyed (and after all also the most urban area and where there is also the need to have more greenery under management).</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>As the zoom increases, the subdivision also increases, showing the "suburbs / social hubs" of Trento, such as Cristo Re, Piedicastello, San Giuseppe, Santissimo, Bolghera ....</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108692,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/2776a8c15f8464a9.png" alt="" class="wp-image-108692"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>by clicking on each of these, the eco benefit calculations of the surveyed trees present in the area are repeated, until these "boundaries" disappear and we arrive at the individual trees</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108693,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/5c4281a695ee3c4f.png" alt="" class="wp-image-108693"/><figcaption>the value of a single tree</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Here, moreover, those who visit the site, through the polygon creation function, can also obtain the calculation for a single zone</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108694,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="/assets/images/medium/9a39e077a84892e2.png" alt="" class="wp-image-108694"/><figcaption>the calculation of the eco benefit of the trees in the area of the Maso Ginocchio park - at the top right, in yellow, the tools for creating the polygon</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The application is a prototype and there is certainly a lot to do to improve it, make it more usable, get the messages across more incisively in communicating and to ... have more up-to-date data.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This is a beginning and what we hope is to contribute to dialogue on the topic.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Further ideas</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Some random reflections at the end:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>the calculation is not difficult, but managing the data describing the trees is onerous and investment is also needed in people who take care of the management. The software solutions are various, such as the already mentioned OpenTreeMap or <a rel="noreferrer noopener" href="https://www.r3gis.com/it/greenspaces" target="_blank">GreenSpaces</a> (proprietary product of <a rel="noreferrer noopener" href="https://www.r3gis.com/" target="_blank">R3GIS</a>, among the most widespread in Italy)</li><li>it would be nice to subtract from these calculations the costs that the public administration has for public greenery (an item whose value everyone understands but often one of the first to suffer cuts)</li><li>further examples for giving back the value of a city's trees come from the <a rel="noreferrer noopener" href="https://verdevale.eu/" target="_blank">Verde Vale</a> and <a rel="noreferrer noopener" href="https://www.mantovacittaverde.it/" target="_blank">Mantova Città Verde</a> projects</li><li>planting a tree is not enough, you need to look after it, wait for the moment when it starts to "pay off" and also know where to plant it - on this last point see the work of Iacopo Testi - <a rel="noreferrer noopener" href="https://storymaps.arcgis.com/stories/708e395ca43a4da491afaf5fa1462d30" target="_blank">Urban Forestry Science</a> which, starting from the calculation of a "discomfort" index calculated from high temperatures, carbon monoxide, noise pollution, etc... identifies the best areas where to plant trees and thus lower this discomfort.</li></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/ffd94d6b495e">Original version on Medium</a></p>
