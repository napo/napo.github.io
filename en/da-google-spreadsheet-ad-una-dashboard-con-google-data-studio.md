---
layout: post
lang: en
title: "From Google Spreadsheet to a dashboard with Google Data Studio"
date: "2018-12-27 13:15:23"
permalink: "/en/da-google-spreadsheet-ad-una-dashboard-con-google-data-studio/"
translation_of: "/da-google-spreadsheet-ad-una-dashboard-con-google-data-studio/"
ai_translated: true
original_url: "https://de.straba.us/da-google-spreadsheet-ad-una-dashboard-con-google-data-studio/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2018/12/1owc3_bMSxnEG4d_t2-HXxg.gif"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2018/12/1owc3_bMSxnEG4d_t2-HXxg.gif" alt="From Google Spreadsheet to a dashboard with Google Data Studio" /></figure>

<!-- wp:heading -->
<h2 id="8291">An example with patient data from the emergency departments of the Autonomous Province of&nbsp;Trento</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The Provincial Agency for Health Services offers the “<a rel="noreferrer noopener" href="https://servizi.apss.tn.it/statops/" target="_blank">StatOPS</a>” service, which displays information on the status of Trentino's emergency departments.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108101} -->
<figure class="wp-block-image"><img src="/assets/images/medium/9d3f687941e7d6e7.png" alt="" class="wp-image-108101"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The data displayed on the site are <a href="https://dati.trentino.it/dataset/visualizzazione-presenze-nei-pronto-soccorso" rel="noreferrer noopener" target="_blank">available as open data</a> through an <a href="https://servizi.apss.tn.it/opendata/STATOPS001.xml" rel="noreferrer noopener" target="_blank">XML file</a>, which is updated every 10 minutes.</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*cPCkz7dHlknPLQXYbUgJYQ.png" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The structure of the file is made up of the root <em>&lt;STATOPS&gt; </em>which contains the tags &lt;<em>DATA_AGGIORNAMENTO</em>&gt; and &lt;<em>PRONTO_SOCCORSO</em>&gt;.<br>The
first contains the date and time of the last update and is present 
only once, while the second is repeated as many times as the number
 of emergency departments in Trentino. For each emergency department there are then 
a series of tags giving descriptive information (e.g. “<em>&lt;PS&gt;</em>” contains the name of the emergency department) and others instead that report how many people received a code <em>&lt;BIANCO&gt;</em> o &lt;VERDE&gt; o <em>&lt;GIALLO&gt;</em> o <em>&lt;ROSSO&gt;</em> respectively in the states of <em>&lt;ATTESA&gt;, &lt;AMBULATORIO&gt;,&lt;OSSERVAZIONE&gt;.</em></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Converting this XML into a tabular format is an operation that can be
 done in various ways with some basic knowledge of <a href="https://it.wikipedia.org/wiki/XPath" rel="noreferrer noopener" target="_blank">XPath</a><br>If you then want to obtain updated data, it is enough to rerun the transformation operation periodically.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>There are many solutions; the one I propose here is based on Google Spreadsheet, using the <a href="https://support.google.com/docs/answer/3093342?hl=it" rel="noreferrer noopener" target="_blank">IMPORTXML</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Creating the table inside the spreadsheet is very simple and requires only a little patience.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108102} -->
<figure class="wp-block-image"><img src="/assets/images/medium/144e7c160425eab7.png" alt="" class="wp-image-108102"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Suppose
 we structure the table with columns concerning: the code of the 
emergency department, the locality, the name, the date of the update of the 
data, the number of patients in a waiting state by code (white, 
green, yellow and red), that of those in the clinic (always by 
code) and of those under observation.<br>Each of these pieces of information corresponds to a path in the XML tree</p>
<!-- /wp:paragraph -->

<!-- wp:code -->
<pre class="wp-block-code"><code>[csv src=https://gist.githubusercontent.com/napo/9a721c8a20e33debac0ed3e068a4a247/raw/a085dfa04b222f6f44be94a70292a683562204a9/percorsi_xml_statops.csv]</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph {"fontSize":"small"} -->
<p class="has-small-font-size">Note: the first path starts with   "//" as it selects nodes in the document from the main node ( = the  root) that match the selection, regardless of where it  is</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The operation to perform is therefore to provide, for each column, the IMPORTXML command with the relevant XPath path.<br>Where the tag contains no sub-tag, the content of that tag will be shown in the column</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108103} -->
<figure class="wp-block-image"><img src="/assets/images/medium/fb107bc5dcd64e28.gif" alt="" class="wp-image-108103"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>where
instead the tag (e.g. &lt;ATTESA&gt; or &lt;AMBULATORIO&gt; or 
&lt;OSSERVAZIONE&gt;) contains further sub-tags, the values will be 
shown for each column after the one where the command is 
executed</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108104} -->
<figure class="wp-block-image"><img src="/assets/images/medium/92b66c3c4c6d7d49.gif" alt="" class="wp-image-108104"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>At  this point you can automate the updating of the data and also the  related creation of charts, as explained in the article <a href="http://de.straba.us/2018/12/27/automatizzare-la-raccolta-e-analisi-dei-dati-con-google-fogli/" target="_blank" rel="noreferrer noopener" aria-label=" (opens in a new tab)">"Automating data collection and analysis with Google Sheets"</a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The
result obtained with this procedure is already sufficient to 
create interactive charts or static images to make public.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108105,"linkDestination":"custom"} -->
<figure class="wp-block-image"><img src="/assets/images/medium/28264fe36d527833.png" alt="" class="wp-image-108105"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>If,
 however, you want to create a more complex panel, complete, for example, 
with a table accompanied by a chart and the possibility of 
filtering the values in relation to a variable, the Google suite offers 
a further very simple and fascinating tool: <a href="https://datastudio.google.com" rel="noreferrer noopener" target="_blank">Google Data Studio</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Data
 Studio offers basic panels (which can also be exported 
as a pdf for printing) on which to "place" the various elements that our 
dashboard must display.<br>You can start with a pre-made template or create one from scratch.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108106} -->
<figure class="wp-block-image"><img src="/assets/images/medium/67cbf5afa2b8cfda.png" alt="" class="wp-image-108106"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The first step consists of selecting or creating a data source in a few clicks.<br>In
 this case you need to choose the spreadsheet in Google 
Spreadsheet with the table created from transforming the xml file.</p>
<!-- /wp:paragraph -->

<figure><img src="/assets/images/medium/6e592900eb4d0c37.gif" alt="" /></figure>

<!-- wp:image -->
<figure class="wp-block-image"><img src="blob:http://de.straba.us/7d8f8630-83f6-4c06-85ca-a5f7d03650f0" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>and from there connect (using the "add to report" button) the database to the panel where the dashboard will be created</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108108} -->
<figure class="wp-block-image"><img src="/assets/images/medium/0dfa695996261237.png" alt="" class="wp-image-108108"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>From
here on you will work in the panel where you place the various objects you 
want to see represented in the report, such as, for example, a table.</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*RLSWaqwJ-VSiNaJnZS-LMw.gif" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>In each of these cases we will also choose which data to represent, also allowing various changes to the style</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*66bycM4DgFh8f940IRvCyg.png" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>and then continue creating the report, adding further charts as well</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*Iimt2KxfiELflawQwmgGDg.gif" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>In addition to the existing data, it is possible to create secondary data.<br>The
chosen bar chart lets you understand how many people are in a 
waiting state; to get the total, however, it is enough to create a 
new variable containing the sum of the values.</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*WmG-s4vSvWONIcdHTPe45w.gif" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Since it is a dashboard, you also need to add at least one filter.<br>For example, the list of emergency departments with the total number of people waiting alongside it</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*owc3_bMSxnEG4d_t2-HXxg.gif" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Switching to view mode, you can then see the result of the dashboard created</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*AX7IvivueHz06UASx-s5aQ.gif" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>which can then be <a href="https://datastudio.google.com/open/1VaKi7ef4RAFF84ywFpTHu7c-8gEZhVnB" rel="noreferrer noopener" target="_blank">shared</a> with others using the classic sharing methods offered by Google.</p>
<!-- /wp:paragraph -->

<!-- wp:image -->
<figure class="wp-block-image"><img src="https://cdn-images-1.medium.com/max/800/1*CXboK31zY-PYkj14jaHZNQ.png" alt=""/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>Have fun!!!</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>PS:<br>this is meant to be just a tutorial to guide the creation, certainly not an effective dashboard&nbsp;:)</p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/2aa69f6af8e8">Original version on Medium</a></p>
