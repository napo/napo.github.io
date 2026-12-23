---
layout: post
lang: en
title: "analysing a dataset with a single line of python"
date: "2019-11-05 17:28:13"
permalink: "/en/analizzare-un-dataset-con-una-sola-riga-di-python/"
translation_of: "/analizzare-un-dataset-con-una-sola-riga-di-python/"
ai_translated: true
original_url: "https://de.straba.us/analizzare-un-dataset-con-una-sola-riga-di-python/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2019/11/Peek-2019-11-05-17-21.gif"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2019/11/Peek-2019-11-05-17-21.gif" alt="analysing a dataset with a single line of python" /></figure>

<!-- wp:paragraph -->
<p>Over the past few days I have been sent a fair number of datasets in shapefile format (so geographic ones) to analyse.<br>As in all these cases, many data are incomplete, the categorical variables differ and have lots of synonyms, there are anomalous values in the distribution (after all, if someone enters lengths in metres and others in centimetres in the same field, what can happen?) and much more besides.<br>As a good &quot;tinkerer&quot; I started looking at the data one at a time, opening them with QGIS.<br>But having to look at the attribute tables too, it all convinced me to use python with the classic data scientist setup: (geo)pandas in a jupyter notebook.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>From there a whole series of instructions</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group=""># import dei moduli necessari
import geopandas as gpd
import numpy as np
# caricamento dello shapefile del Comune di Trento con gli incidenti in un geodataframe (geopandas)
incidenti = gpd.read_file("http://webapps.comune.trento.it/cartografia/gis/dbexport?db=base&amp;sc=vigili&amp;ly=incidenti&amp;fr=shp")
# informazioni sulle colonne
incidenti.info()
# descrizione delle colonne
incidenti.describe()
# descrizione delle colonne testuali
incidenti.describe(include=np.object)</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:paragraph -->
<p>with the aim of understanding how the dataset of <a href="http://webapps.comune.trento.it/cartografia/gis/dbexport?db=base&amp;sc=vigili&amp;ly=incidenti&amp;fr=shp">georeferenced accidents of the Municipality of Trento</a> released as open data is structured, in order to reach a first conclusion, having a statistic on the number of accidents per year.</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">incidenti['anno'] = incidenti['anno'].fillna(0).astype({"anno":'int64'})
incidenti.groupby('anno').size().plot.bar(figsize=(15,15))</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:image {"id":108240} -->
<figure class="wp-block-image"><img src="/assets/images/medium/07ae41d0f29defd1.png" alt="" class="wp-image-108240"/><figcaption>number of accidents per year recorded by the Municipality of Trento</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>and from there then carry on creating intensity maps</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">from colorcet import fire
import datashader as ds
from datashader import transfer_functions as tf
agg = ds.Canvas().points(incidenti, 'x_gps', 'y_gps')
tf.set_background(tf.shade(agg, cmap=fire),"black")</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:image {"id":108241} -->
<figure class="wp-block-image"><img src="/assets/images/medium/8660c0ecca31ac14.png" alt="" class="wp-image-108241"/><figcaption>intensity of the accident points in Trento from 2002 to 2019</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>or interactive ones</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">import folium
x = incidenti.to_crs({"init": "epsg:4326"}).unary_union.envelope.centroid.x
y = incidenti.to_crs({"init": "epsg:4326"}).unary_union.envelope.centroid.y
m = folium.Map([y,x], zoom_start=11, tiles="stamenterrain")
for index, row  in incidenti.to_crs({"init": "epsg:4326"}).iterrows():
  folium.CircleMarker(
    location=[row.geometry.y,row.geometry.x],
    radius=1,
    color='red',
    fill=True,
    fill_color='orange'
  ).add_to(m)
folium.LayerControl(collapsed=False).add_to(m)
m</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:image {"id":108242} -->
<figure class="wp-block-image"><img src="/assets/images/medium/5f3a6b5e9eaaecd8.png" alt="" class="wp-image-108242"/><figcaption>map  tiles by Stamen Design - under cc-by 3.0 - data © OpenStreetmap contributors</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The analysis to investigate the data can thus carry on through calling various pandas and geopandas functions.<br></p>
<!-- /wp:paragraph -->

<!-- wp:heading -->
<h2>Pandas Profiling</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The problem is however common to anyone who wants to investigate data and, if the .describe() method already says something useful, surely someone has already thought of a set of functions to put in a battery to produce a report.<br>And so, today, I discovered <a href="https://pandas-profiling.github.io/pandas-profiling/docs">pandas-profiling</a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Its use is immediate:<br>once the package is installed</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"shell"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="shell" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">pip install pandas_profiling</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:paragraph -->
<p>it is enough to add the <em>.profile_report()</em> method to a dataframe and magically an entire HTML page appears with a very complete report!!!</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>in my case I am looking at a geodataframe produced by geopandas and, therefore, I have to &quot;downgrade&quot; it to a dataframe using pandas and giving up the geometries column</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">import pandas as pd
import pandas_profiling
df = pd.DataFrame(incidenti.drop(columns='geometry'))
df.profile_report(title='Incidenti a Trento',style={'full_width':True})</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:paragraph -->
<p>You can also decide to save the output to an .html file <br>here is the <a href="http://de.straba.us/report_incidenti_trento.html">result</a> </p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108243} -->
<figure class="wp-block-image"><img src="/assets/images/medium/3703b425607c508f.gif" alt="" class="wp-image-108243"/><figcaption>animated gif with the report created by pandas_profiling</figcaption></figure>
<!-- /wp:image -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">profile = df.profile_report(title='Report dataset incidenti Trento')
profile.to_file(output_file="output.html")</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:paragraph -->
<p>and an even more wonderful note is that the shell command has also been produced<br><code>pandas-profiling</code></p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3>Note for Google Colab users</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>if you use it from <a href="http://colab.research.google.com">Google Colab</a> the module installation command must be done with this syntax:</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">!pip install -U pandas-profiling</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:heading -->
<h2>Ok! But with one line of python?</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Let us now see how to put it all into practice with &quot;one&quot; line of python in a jupyter notebook environment that already has the pandas and pandas_profiling packages installed.<br>The starting example is that of the csv with the Pharmacies of the <a href="https://dati.trentino.it/dataset/farmacie-pat">Autonomous Province of Trento</a>.<br>Whose file can be retrieved at this address <a href="http://servizi.apss.tn.it/opendata/FARM001.csv">http://servizi.apss.tn.it/opendata/FARM001.csv</a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In python it is enough to follow these instructions</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"python"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="python" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">import pandas
import pandas_profiling
pd.read_csv("http://servizi.apss.tn.it/opendata/FARM001.csv").profile_report()</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:html -->
the instruction
<p style="font-family: monospace">
pd.read_csv("<span style="color:purple">http://servizi.apss.tn.it/opendata/FARM001.csv</span>").profile_report()
</p>
is the one that produces the entire report
<!-- /wp:html -->

<!-- wp:paragraph -->
<p><strong>note</strong>: <br>looking carefully at the report produced, an error in the data is discovered:<br>there are 175 pharmacies and, for each one, latitude and longitude values are associated.<br>You would expect to have 175 unique values for each latitude and longitude value, instead there are 158.<br>Therefore it is very likely that there are several pharmacies whose coordinates turn out to be the same.<br></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/1b79958c38c2">Original version on Medium</a></p>
