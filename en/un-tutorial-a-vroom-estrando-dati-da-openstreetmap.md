---
layout: post
lang: en
title: "A VROOM tutorial extracting data from OpenStreetMap"
date: "2019-05-02 16:35:44"
permalink: "/en/un-tutorial-a-vroom-estrando-dati-da-openstreetmap/"
translation_of: "/un-tutorial-a-vroom-estrando-dati-da-openstreetmap/"
ai_translated: true
original_url: "https://de.straba.us/un-tutorial-a-vroom-estrando-dati-da-openstreetmap/"
render_with_liquid: false
image: "/assets/images/medium/000972b58635a4c6.png"
---

<!-- wp:heading -->
<h2>When Andrea asked me for the best route to visit the pastry shops of Trento</h2>
<!-- /wp:heading -->

<!-- wp:heading {"level":3} -->
<h3>The travelling salesman problem<br></h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Andrea is a friend who, every time he comes to visit me in Trento, is passionate about gastronomic products. His curiosity is not only in the product itself, but, more generally, in all the care of retail shops: what products are displayed, how they are produced, where the premises are located, how they present themselves, what colours he finds, scents and more besides.<br><br>This time Andrea has decided that he wants to visit all the pastry shops in the city by taking a drive around.<br>His need is therefore to have the list of all the individual pastry shops in Trento and then to find the optimal route to visit them all.<br>A classic need for those who deal with logistics, which is categorised as the travelling salesman problem.<br><br>The ingredients to solve this problem are:<br>- the list of points to visit<br>- a road graph to move on<br>- the algorithm that solves it<br>- a map showing the route to take<br><br>In the world of free software and open data this is solved using OpenStreetMap data analysed with <a href="http://vroom-project.org/">VROOM - Vehicle Routing Open-source Optimization Machine.</a><br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108131,"align":"right"} -->
<div class="wp-block-image"><figure class="alignright"><img src="/assets/images/medium/000972b58635a4c6.png" alt="" class="wp-image-108131"/></figure></div>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>VROOM is very powerful and fast software whose demo can be tried at the site <a href="http://map.vroom-project.org">http://map.vroom-project.org </a><br>The demo already offers everything needed to solve Andrea's problem.<br>All the software, the OpenStreetMap road graph data plus reverse geocoding are already loaded.<br>The user can decide to enter the data that Vroom will have to calculate either with a series of clicks on the map, or by uploading a .json file according to the <a href="https://github.com/VROOM-Project/vroom/blob/master/docs/API.md">proposed specifications</a>, or, even more simply, by uploading a .csv file where each row contains latitude and longitude divided by a comma</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<!-- wp:html -->
<h3>How to find the coordinates of the pastry shops in Trento</h3>
<!-- /wp:html -->

<!-- wp:paragraph -->
<p>In OpenStreetMap pastry shops are categorised with the tag <a href="https://wiki.openstreetmap.org/wiki/Tag:shop%3Dpastry">shop=pastry</a>.<br>With <a href="http://overpass-turbo.eu">Overpass Turbo</a> it therefore becomes very easy, using the wizard, to obtain the code needed to query the OpenStreetMap APIs to download this list.<br><br>On clicking "Wizard" it will be enough to write "<a href="https://wiki.openstreetmap.org/wiki/Tag:shop%3Dpastry">shop=pastry in Trento</a>"</p>
<!-- /wp:paragraph -->

<!-- wp:gallery {"ids":[108126]} -->
<ul class="wp-block-gallery columns-1 is-cropped"><li class="blocks-gallery-item"><figure><img src="http://de.straba.us/wp-content/uploads/2019/05/Selection_999346-1024x690.png" alt="" data-id="108126" data-link="http://de.straba.us/?attachment_id=108126" class="wp-image-108126"/></figure></li></ul>
<!-- /wp:gallery -->

<!-- wp:paragraph -->
<p>and thus obtain the map with all the pastry shops in the city </p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108127} -->
<figure class="wp-block-image"><img src="/assets/images/medium/effca25d4f2aeb18.png" alt="" class="wp-image-108127"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>using the Export button it is possible to export the data in various formats.<br>Except that, among these, there is not the CSV format required by Vroom.<br>It is therefore necessary to revise the query that overpass-turbo generates so that the output is a csv file.<br>The syntax is well described on this page -<a href="https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL#CSV_output_mode"> https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL#CSV_output_mode</a> <br>In practice it is a matter of replacing the output line (number 6) as follows:</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"md"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="md" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">[out:csv(::lat,::lon;false; ",")][timeout:25];</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:paragraph -->
<p>where <br><em>::lat</em> =&gt; extracts the latitude information<br><em>::lon </em>=&gt; extracts the longitude information<br><em>false</em> =&gt; declares that the header row must not be printed<br><em>","</em> =&gt; declares what the separator character is</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>a further consideration must in any case be made:<br>in OpenStreetMap the data are not always represented with points, indeed, very often objects such as commercial activities can be represented as polygons (used to describe the building).<br>In this case the problem arises of having a single reference point.<br>The stopgap solution (even if not entirely congenial) is to ask the overpass APIs to return the centroid of the polygons (where there is one).<br>This is done by changing the value of <em>out</em> from <em>body</em> to <em>center</em> (line 17)</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock -->
<pre class="EnlighterJSRAW" data-enlighter-language="generic" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">out center;</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:image {"id":108147} -->
<figure class="wp-block-image"><img src="/assets/images/medium/841363ef65f84430.png" alt="" class="wp-image-108147"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>and deleting the last instruction (<em>out skel qt;</em>) otherwise both the centroid points and the polygons would appear) <br><br>Once the code has been run, overpass-turbo will no longer show the map but the <a href="http://overpass-turbo.eu/s/IDd">list of coordinates structured in csv format</a>.<br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108129} -->
<figure class="wp-block-image"><img src="/assets/images/medium/1be81e641fff1eda.png" alt="" class="wp-image-108129"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>to obtain the file it is enough to choose the "<strong>Export</strong>" button and the menu item "<em>raw data directly from <strong>Overpass API</strong></em>"<br></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108130} -->
<figure class="wp-block-image"><img src="/assets/images/medium/f687397c0f96966b.png" alt="" class="wp-image-108130"/></figure>
<!-- /wp:image -->

<!-- wp:heading {"level":3} -->
<h3>Calculating the route</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Calculating the route thus becomes a very simple thing<br>From the <a href="http://map.vroom-project.org/">Vroom demo site</a> you upload the file and immediately on the map the data will appear, also enriched with the information of the nearest street number present. </p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108132} -->
<figure class="wp-block-image"><img src="/assets/images/medium/4b5c8295c7ba8509.png" alt="" class="wp-image-108132"/></figure>
<!-- /wp:image -->

<!-- wp:image {"id":108135,"align":"right"} -->
<div class="wp-block-image"><figure class="alignright"><img src="http://de.straba.us/wp-content/uploads/2019/05/gears.png" alt="" class="wp-image-108135"/></figure></div>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>then pressing the button to perform the calculation you obtain the optimal route</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108133} -->
<figure class="wp-block-image"><img src="/assets/images/medium/7a094c9052b8041b.png" alt="" class="wp-image-108133"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The points on the map can also be added manually or modified or deleted or chosen as a starting or arrival point</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108136} -->
<figure class="wp-block-image"><img src="/assets/images/medium/69cf4b10c6dfde70.png" alt="" class="wp-image-108136"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>so as to then be able to create the route again</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108137} -->
<figure class="wp-block-image"><img src="/assets/images/medium/4671848b3fbb29c9.png" alt="" class="wp-image-108137"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>In Andrea's case, he decided to delete those in the historic centre because he had already visited them on foot.<br><br>Then, however, he asked me to write this tutorial because he wants to repeat the same experience in other cities :)<br><br>For my part, I also pointed out that he must also thank the OpenStreetMap community for keeping the pastry shop data up to date and that, in his travelling, he can always continue to contribute to the project :)<br></p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/d26db202d551">Original version on Medium</a></p>
