---
layout: post
lang: en
title: "OpenStreetMap and SVG (aka processing the OSM map in Illustrator)"
date: "2017-06-28 23:46:41"
permalink: "/en/openstreetmap-e-svg-aka-elaborare-la-mappa-di-osm-in-illustrator/"
translation_of: "/openstreetmap-e-svg-aka-elaborare-la-mappa-di-osm-in-illustrator/"
ai_translated: true
original_url: "https://de.straba.us/openstreetmap-e-svg-aka-elaborare-la-mappa-di-osm-in-illustrator/"
render_with_liquid: false
image: "http://de.straba.us/wp-content/uploads/2017/06/Selezione_032.png"
---

<h1>The problem</h1>

A recurring request I hear from people working in the graphics world is

<blockquote>"But how can I bring the OpenStreetMap map into Illustrator?".</blockquote>

The simplest and most effective answer is

<blockquote>"Just export the data as SVG!".</blockquote>

This immediately lights up a smile of joy on the lips of the person asking, who then comes back with the second question

<blockquote>"And how do you do that?".</blockquote>

Browsing <a href="http://wiki.openstreetmap.org">wiki.openstreetmap.org</a> you can find many answers to this question. Simply searching for the word SVG leads to a <a href="http://wiki.openstreetmap.org/wiki/SVG">page full of answers</a>, with references also to the case of those who use <a href="http://wiki.openstreetmap.org/wiki/Exporting_to_Adobe_Illustrator">Illustrator</a> instead of <a href="https://inkscape.org/it/">Inkscape</a>.
The need to have a vector format (e.g. SVG) instead of a raster one (e.g. a jpg image) comes from the need to be able to change all the objects represented on the map.
Usually a (not very smart) graphic designer takes a screenshot of the screen and then starts tracing what they see (or what they are interested in having) and defining its colors.
If instead you have a vector format, this all becomes much easier, since every object that makes up the map can be modified either in shape or in the way it is represented.
Additional note: an expert in geographic information systems, on the other hand, wants to have the data in a geographic format (generally an esri shapefile) and then do the same operation.

<h1>Exporting to SVG from www.openstreetmap.org</h1>

<img class="size-full wp-image-107851 alignright" src="http://de.straba.us/wp-content/uploads/2017/06/Selezione_032.png" alt="" width="283" height="495" />Getting back, however, to the problem of converting an OpenStreetMap map into a format suitable for Illustrator, there are several solutions: <a href="http://www.avenza.com/resources/blog/2011/06/28/how-get-open-street-map-data-adobe-illustrator-mapublisher">proprietary plugins for Illustrator</a>, libraries such as <a href="http://kartograph.org/docs/kartograph.py/osm.html">kartograph</a>, software such as <a href="http://www.qgis.org">QGIS</a> or <a href="https://tilemill-project.github.io/tilemill/">TileMill</a> or <a href="https://www.mapbox.com/mapbox-studio/">Mapbox</a> or ... which, after converting OpenStreetMap data into gis formats and defining the representation styles, allow export to SVG, or, finally, online services such as <a href="https://www.lokaler.de/editor/">Lokaler</a> or <a href="http://sharemap.org/">Sharemap</a>, etc..

The most immediate route, however, comes from the OpenStreetMap map itself, which offers an export function in various formats (and which many people do not notice exists).
You simply click on the share icon (represented by a square with an arrow coming out of it) and ... magic! Among the various available formats, SVG also appears and you can proceed with the download.
The command actually calls the <a href="http://render.openstreetmap.org//cgi-bin/export?">render.openstreetmap.org</a> service, to which the values of the coordinate extremes of the square containing the map (bbox), the scale (scale) and the format (format=svg) are passed.
Here is an <a href="http://render.openstreetmap.org/cgi-bin/export?bbox=11.10346555709839,46.06474494674703,11.127283573150637,46.07227791246789&amp;scale=6003&amp;format=svg">example</a>
The file you get is not always handled well by Illustrator, and moreover, in several cases, very large areas are chosen, so the file takes too long to be generated and the server therefore refuses the call.
In these cases it is useful to use one of the solutions listed above.

<h1>Exporting for Adobe Illustrator from Maperitive</h1>

What I consider the simplest route for those coming from the graphics world is given by <a href="http://maperitive.net/">Maperitive</a>: it is proprietary software (= the sources are not available) distributed, however, free of charge. The program is written in .NET C#, and - for this reason - can be run on Windows (natively), Linux and MacOSX (in both cases by installing mono and launching the Maperitive.sh file)
The motto of this software is "<em>Paint the World</em>" (= "paint the world").
The basic idea is very simple:
1. select an area
2. download the data from OpenStreetMap
3. optionally download other data (e.g. contour lines)
4. optionally also download the map as an image (tile) from OpenStreetMap or other available renderings use rules to define the styles of the objects to be represented
6. optionally create new ones or modify the existing ones
7. export the result to svg or to images or in 3D format or ...

To satisfy the request of having an .svg file to feed to Illustrator based on OpenStreetMap data, four steps are enough in this specific case (1, 2, 5 and 7).
Let us suppose the area to be considered is that of the historic centre of Trento.

<img class="aligncenter wp-image-107853 size-large" src="http://de.straba.us/wp-content/uploads/2017/06/Selezione_033-1024x462.png" alt="" width="1024" height="462" />

we can select this area either by navigating the map on Maperitive or by going to look at the coordinates of the rectangle containing it by pressing "export" from the OpenStreetMap map.

Maperitive has the advantage of being usable both through the graphical interface and from a command prompt line available below the map.

<h2>Maperitive graphical interface</h2>

From the graphical interface it is enough to follow these steps:

<h3>1. navigate the map to the area of interest</h3>

<img class="aligncenter wp-image-107864 size-full" src="http://de.straba.us/wp-content/uploads/2017/06/first.png" alt="" width="571" height="635" />

<h3>2. remove the map image</h3>

<img class="aligncenter wp-image-107857 size-full" src="http://de.straba.us/wp-content/uploads/2017/06/remove.png" alt="" width="386" height="230" />

<h3>3. download the data from OpenStreetMap via overpass-api</h3>

<img class="aligncenter wp-image-107858 size-full" src="http://de.straba.us/wp-content/uploads/2017/06/download.png" alt="" width="572" height="372" />

<h3>4. apply a style</h3>

<img class="aligncenter wp-image-107859 size-full" src="http://de.straba.us/wp-content/uploads/2017/06/rules.png" alt="" width="667" height="437" />

<h3>5. export for Adobe Illustrator</h3>

<img class="aligncenter wp-image-107860 size-full" src="http://de.straba.us/wp-content/uploads/2017/06/export.png" alt="" width="624" height="406" />

<h2>Maperitive: all from the command line</h2>

The "quick&amp;dirty" command line version instead looks like this sequence:
<code>
remove-source 1
download-osm-overpass bounds=11.1321,46.0635,11.1104,46.0711
apply-ruleset 1
export-svg file=/tmp/output.svg zoom=14 ai-autorescale=true compatibility=illustrator
</code>

<strong><em>remove-source 1</em></strong>
Maperitive starts up by loading the map from OpenStreetMap. Through this command the map is removed.
This operation is necessary because the image would be embedded in the SVG, when instead it is not needed.
<strong><em>download-osm-overpass bounds=11.1321,46.0635,11.1104,46.0711</em></strong>
this command downloads the data from OpenStreetMap through overpass-api.
The coordinates are retrieved by looking at the "export" button from OpenStreetMap and starting from the rightmost value proceeding clockwise.
<strong> <em>apply-rulset 1</em></strong>
Maperitive offers several data representation styles. When it is installed, style number 1 is the one used on the OpenStreetMap map. If you wanted one in Google Maps style, just choose 3.
<strong> <em>export-svg file=/tmp/output.svg zoom=14 ai-autorescale=true compatibility=illustrator</em></strong>
This is the command that exports the map in an svg format compatible with Adobe Illustrator (see the last parameter).
The generated file is created according to what is defined by the variable of the same name. Further parameters are the zoom level and a setting to improve the output for Illustrator.

<h1>Remember to cite the source!</h1>

As you can see, it is very, very simple.
Just a closing note for all graphic designers:
using OpenStreetMap data in this way counts as a derivative work of the data, therefore, following the constraints of the ODbL licence (the one the data is distributed under), it is important to remember to write on the map
<strong>"Map Data © OpenStreetMap contributors"</strong>
Simple, right? It is just good manners!
