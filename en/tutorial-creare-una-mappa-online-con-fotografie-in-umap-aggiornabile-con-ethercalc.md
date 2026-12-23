---
layout: post
lang: en
title: "TUTORIAL: creating an online map with photographs in uMap, updatable with EtherCalc"
date: "2015-05-22 22:09:15"
permalink: "/en/tutorial-creare-una-mappa-online-con-fotografie-in-umap-aggiornabile-con-ethercalc/"
translation_of: "/tutorial-creare-una-mappa-online-con-fotografie-in-umap-aggiornabile-con-ethercalc/"
ai_translated: true
original_url: "https://de.straba.us/tutorial-creare-una-mappa-online-con-fotografie-in-umap-aggiornabile-con-ethercalc/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2015/05/mappa_foto2.png"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2015/05/mappa_foto2.png" alt="TUTORIAL: creating an online map with photographs in uMap, updatable with EtherCalc" /></figure>

<h1>What uMap is</h1>
<a href="http://de.straba.us/wp-content/uploads/2015/05/umap.png"><img class=" size-medium wp-image-99840 alignright" src="http://de.straba.us/wp-content/uploads/2015/05/umap-300x253.png" alt="umap" width="300" height="253" /></a>
<a href="http://umap.openstreetmap.fr/it/">uMap</a> is very powerful software for creating online maps, to be inserted in your own site, that make use of <a href="http://osm.org">OpenStreetMap</a> as a background.
The software is created by the Italian-French <a href="http://yohanboniface.me/">Yohan Boniface</a>, <a href="https://github.com/yohanboniface/uMap">released as open source</a> under the "<a href="https://github.com/yohanboniface/uMap/blob/master/LICENSE">do what the fuck you want to public license</a>", written in <a href="https://www.djangoproject.com/">django</a> and <a href="http://leafletjs.com/">leaflet</a>, and made available on the spaces of <a href="http://www.openstreetmap.fr">OpenStreetMap France</a> - <a href="http://umap.openstreetmap.fr">http://umap.openstreetmap.fr</a>.
The interface for creating maps is very intuitive and the results you obtain give immediate satisfaction.
As soon as you press the "<a href="http://umap.openstreetmap.fr/it/map/new">Create a map</a>" button it becomes very simple to start inserting points, lines or polygons on the map, defining their styles, the ways in which to open an information window on click or to create an automatic slideshow of them.
The default background map is that of OpenStreetMap in French, but the software offers several alternatives <img class="wp-image-99841 size-full" src="http://de.straba.us/wp-content/uploads/2015/05/cambialayers.png" alt="cambialayers" /> as well as the possibility of uploading <img class="alignnone size-full wp-image-99842" src="http://de.straba.us/wp-content/uploads/2015/05/upload.png" alt="upload" width="24" height="24" /> files with geographical coordinates in latitude and longitude (WGS84) that come in the formats: <a href="https://it.wikipedia.org/wiki/GeoJSON">geojson</a>, <a href="https://it.wikipedia.org/wiki/GPS_eXchange_Format">gpx</a>, <a href="https://it.wikipedia.org/wiki/Keyhole_Markup_Language">kml</a>, <a href="https://it.wikipedia.org/wiki/GeoRSS">georss</a>, <a href="http://wiki.openstreetmap.org/wiki/IT:OSM_XML">osm</a> and <a href="https://it.wikipedia.org/wiki/Comma-separated_values">csv</a>.
All the properties contained in the uploaded file automatically become data that uMap is able to manage, except for the CSV format.
In this case uMap needs to have a minimum of rules: the file can use as a separator the comma or the tab or the semicolon, it can contain only geographical entities made of points, and these must be defined inside the "lat" and "lon" columns (respectively latitude and longitude). At that point uMap is able to represent the points and will use all the other columns as attributes of the data to be displayed.
Moreover, in uMap, user registration is optional (the maps created obtain a unique address to memorise, with the possibility of also having one dedicated to configuration), and the data generated can be downloaded and redistributed.
<h1>uMap and Overpass-turbo</h1>
<figure class="wp-caption"><a href="http://overpass-turbo.eu/s/9x5"><img class="wp-image-99843" src="http://de.straba.us/wp-content/uploads/2015/05/fontanelle_acqua-300x225.png" alt="fontanelle_acqua" width="220" height="165" /></a> the drinking fountains of Trentino taken from OpenStreetMap thanks to overpass-turbo.eu</figure>

<figure class="wp-caption"><a href="http://overpass-api.de/api/interpreter?data=%0A%5Bout%3Axml%5D%5Btimeout%3A25%5D%3B%0Aarea%283600045756%29-%3E.searchArea%3B%0A%28%20node%5B%22amenity%22%3D%22drinking_water%22%5D%28area.searchArea%29%3B%0A%29%3B%0Aout%20body%3B%0A%3E%3B%0Aout%20skel%20qt%3B"><img class="wp-image-99844" src="http://de.straba.us/wp-content/uploads/2015/05/esporta_overpassapi-212x300.png" alt="esporta_overpassapi" width="156" height="221" /></a> export function of overpass-turbo.eu</figure>

Support for the .osm format was designed to be able to obtain, directly from uMap, the representation on the fly of a set of data that are inserted in OpenStreetMap from a query to <a href="http://overpass-api.de">overpass-api</a> (an <a href="https://github.com/drolbr/Overpass-API">open source</a> product that offers advanced APIs for querying osm data).
The result is that, every time a piece of data is inserted in OpenStreetMap, it can also be displayed by the uMap map created.
Let us take as an example the drinking fountains present in Trentino.
The query to overpass to do this operation is easily achievable through the <a href="https://github.com/tyrasd/overpass-turbo">open source</a> front-end <a href="http://overpass-turbo.eu">overpass-turbo</a> specifying the output in xml (for simplicity, see here <a href="http://overpass-turbo.eu/s/9x3">http://overpass-turbo.eu/s/9x3</a>).
<img class=" wp-image-99849 size-medium alignleft" src="http://de.straba.us/wp-content/uploads/2015/05/carica_remoto-300x225.png" alt="carica_remoto" width="300" height="225" />The query created can in turn also be exported to be used in uMap.
<ul>
	<li>create a new map from umap</li>
	<li>go to the layer management box on the left (<img class="alignnone wp-image-99845 size-full" src="http://de.straba.us/wp-content/uploads/2015/05/icona_layers.png" alt="icona_layers" width="25" height="22" />)</li>
	<li>modify the properties of the layer</li>
	<li>and in the settings select "Remote data" adding as URL the one to the call to the overpass-api generated by overpass-turbo.eu</li>
</ul>
&nbsp;

&nbsp;
<h1>Loading dynamic data with overpass-api</h1>
At this point uMap will load the data, whose representation can be changed both in the classic icon view

<img class=" size-medium wp-image-99846 aligncenter" src="http://de.straba.us/wp-content/uploads/2015/05/scegli-300x272.png" alt="scegli" width="300" height="272" />
or the clustered one
<img class=" wp-image-99848 size-medium aligncenter" src="http://de.straba.us/wp-content/uploads/2015/05/raggruppa-300x272.png" alt="raggruppa" width="300" height="272" />
or the density one
<img class=" size-medium wp-image-99847 aligncenter" src="http://de.straba.us/wp-content/uploads/2015/05/densita-300x272.png" alt="densita" width="300" height="272" />

Thanks to the fact that the data are loaded remotely, the result is that, every time a piece of data of type "<em>amenity=drinking_water</em>" is inserted in the geographical area of Trentino, it will also be presented in the map when reloaded.
<h1>Dynamic loading of data in uMap using Ethercalc</h1>
<img class="alignleft size-medium wp-image-99850" src="http://de.straba.us/wp-content/uploads/2015/05/ethercal-300x143.png" alt="ethercal" width="300" height="143" />Dynamic loading of data in uMap actually requires that a data source takes care of keeping a file updated in the various supported formats, to then load it every time you access your map.
Therefore a georss (an xml feed of georeferenced news) can appear perfectly well on uMap, as can a geojson that is updated periodically on a webserver.
A simple solution can be to create an online table (a spreadsheet) to be kept updated collaboratively.
All in all, it is a matter of following the basic rules of how a .csv file must be fed to uMap (therefore the two "<em>lat</em>" and "<em>lon</em>" columns).
Ethercalc is a collaborative <a href="https://github.com/audreyt/ethercalc">open source</a> product usable from the site <a href="http://ethercalc.org">http://ethercalc.org</a> without any need for registration.
Every spreadsheet generated can be exported in .csv format by simply adding the string .csv to the address.
E.g. if the url generated by ethercal is <a href="https://ethercalc.org/ridy7cf5er">https://ethercalc.org/ridy7cf5er</a>, with <a href="https://ethercalc.org/ridy7cf5er.csv">https://ethercalc.org/ridy7cf5er.csv</a> you will obtain the .csv file of the table described.
<h1>preparing a table in ethercalc</h1>
Let us suppose the scenario of wanting to have the photographs of a city inserted, collaboratively, with their descriptions.
The first job to do is define the fields. For example: <em>name</em> for the name, <em>desc</em> for description, <em>url</em> for the web address of the image, <em>lat</em> for latitude and <em>lon</em> for longitude.
Once this operation is done, you start filling in the subsequent rows.
The photographs can be uploaded to sites such as flickr or commons or archive or postimg (which does not require registration), respecting copyrights, however.
The coordinates can be retrieved in several ways: <a href="http://regex.info/exif.cgi">extracting the information from the photo metadata</a> (if present), detecting them on site with a gps, or obtaining them from an online service.
In this last case, you can use the website that hosts the OpenStreetMap map by creating a marker on the screen, using the sharing function present on the toolbar on the left (<img class=" size-full wp-image-99853 alignnone" src="http://de.straba.us/wp-content/uploads/2015/05/osm_share.png" alt="osm_share" width="18" height="15" />) and reporting the coordinates that are displayed in the navigation bar.
For convenience, an example is reported based on the information retrieved from the <a href="https://it.wikipedia.org/wiki/Trento">Trento</a> page present in Wikipedia.
<a href="https://ethercalc.org/ridy7cf5er"><img class="aligncenter wp-image-99854" src="http://de.straba.us/wp-content/uploads/2015/05/ethercalc_table.png" alt="ethercalc_table" width="470" height="221" /></a>
<a href="http://de.straba.us/wp-content/uploads/2015/05/setup.png"><img class="alignright size-medium wp-image-99856" src="http://de.straba.us/wp-content/uploads/2015/05/setup-143x300.png" alt="setup" width="143" height="300" /></a>From here you repeat the steps seen above to dynamically connect uMap to an overpass-api query, simply by inserting the ethercalc url followed by .csv, taking care to select the "<em>csv</em>" format and enable the "<em>Dynamic</em>" and "<em>Proxy request</em>" variables.
On the map the data inserted in the table will appear immediately, which, being dynamically connected, however, will update every time a row is added.

Now you can move on to customising the map.
Let us start by inserting a new background map provider, such as, for example, one of those offered by Mapbox.
Entering the settings <img class="alignnone size-full wp-image-99857" src="http://de.straba.us/wp-content/uploads/2015/05/setting.png" alt="setting" width="24" height="24" /> of uMap, following the "<em>Custom background</em>" entry, it is enough to assign a name and add a url according to the supported scheme (e.g. <em>http://{s}.tiles.mapbox.com/v3/tmcw.map-7s15q36b/{z}/{x}/{y}.png</em>).
The icons can be changed globally under the "<em>Preset properties</em>" entry.
To make an information page appear on click instead, you need to operate under the "<em>Default popup options</em>" entry.
If nothing is defined, uMap uses the "name" field.
In our case we want to have a popup that shows: the name of the place, with the link to the description and an image.
To do this you need to use the syntax required by uMap, which follows this formatting

<code>
<span style="font: small;">
*asterisk for italics*
**two asterisks for marked text**
# one hash for the main heading
## two hashes for second-level headings
### three hashes for a third-level heading
Simple link: [[http://example.com]]
Link with text: [[http://example.com|link text]]
Images: {{http://image.url.com}}
Image with custom width (in px): {{http://immagine.url.it|width}}
Iframe: {{{http://iframe.url.com}}}
Iframe with custom height (in px): {{{http://iframe.url.com|height}}}
--- for a horizontal line</span></code>

In the case presented this translates as follows

<code>[[{desc}|{name}]]
{{{url}}}
</code>

Once the map is saved you can immediately test it and see the result.

<a href="http://umap.openstreetmap.fr/it/map/mappa-senza-titolo_40807#16/46.0701/11.1233"><img class="aligncenter wp-image-99860" src="http://de.straba.us/wp-content/uploads/2015/05/mappa_foto1.png" alt="mappa_foto" width="500" height="363" /></a>

At this point the address for edits can be protected (<img class="alignnone size-full wp-image-99862" src="http://de.straba.us/wp-content/uploads/2015/05/private.png" alt="private" width="26" height="12" />) and with the sharing function <img class="alignnone size-full wp-image-99863" src="http://de.straba.us/wp-content/uploads/2015/05/share.png" alt="share" width="24" height="24" />) it is possible to obtain: the iframe code to embed the map in a site, the simplified url and the download of the dataset.
