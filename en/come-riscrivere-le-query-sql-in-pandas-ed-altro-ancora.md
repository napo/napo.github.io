---
layout: post
lang: en
title: "How to rewrite SQL queries in Pandas and more"
date: "2018-03-19 23:21:58"
permalink: "/en/come-riscrivere-le-query-sql-in-pandas-ed-altro-ancora/"
translation_of: "/come-riscrivere-le-query-sql-in-pandas-ed-altro-ancora/"
ai_translated: true
original_url: "https://de.straba.us/come-riscrivere-le-query-sql-in-pandas-ed-altro-ancora/"
render_with_liquid: false
image: "http://de.straba.us/wp-content/uploads/2018/03/1gKYCyrcudAeE5e5KAbRhBQ.jpeg"
---

<blockquote>translation of the article "<a href="https://codeburst.io/how-to-rewrite-your-sql-queries-in-pandas-and-more-149d341fc53e">How to rewrite your SQL queries in Pandas, and more</a>" by <a href="https://codeburst.io/@itruong">Irina Truong</a></blockquote>

<img src="http://de.straba.us/wp-content/uploads/2018/03/1gKYCyrcudAeE5e5KAbRhBQ.jpeg" alt="" width="800" height="450" class="aligncenter size-full wp-image-107932" />

Fifteen years ago, there were only a few skills that a software developer needed to know well.
With that knowledge you had the chance to find a job position in 95% of cases.
Those skills were:

<ul>
    <li>object-oriented programming</li>
    <li>scripting languages</li>
    <li>javascript, and ...</li>
    <li>SQL</li>
</ul>

SQL is a useful tool whenever you need to take a quick look at some data and draw preliminary conclusions that could, in the end, lead to a report or an application being written. This is called exploratory analysis.

Now, however, data comes in various forms and formats and is no longer synonymous with "relational database". You can come across CSV files, plain text, Parquet, HDF5 and who knows what else. And this is where the Pandas library shines.

<h2>What is Pandas?</h2>

Python Data Analysis Library, acronym for Pandas, is a Python library created for data analysis and manipulation. It is an open source product and supported by Anaconda. It is particularly suited to structured data (in tabular format).
More information is available at the site <a href="http://pandas.pydata.org/pandas-docs/stable/index.html">http://pandas.pydata.org/pandas-docs/stable/index.html</a>

<h2>What can I do with it?</h2>

All the queries you used to make to data in SQL, and much more besides!

<h2>Great! Where do I start?</h2>

This is the part that can frighten those who are used to querying data via SQL.

SQL is a declarative programming language: <a href="https://it.wikipedia.org/wiki/Programmazione_dichiarativa">https://it.wikipedia.org/wiki/Programmazione_dichiarativa</a>.

With SQL, you declare what you want in a sentence that seems almost like English.

The syntax of <strong>Pandas</strong> is very different from SQL. In <strong>Pandas</strong>, you apply operations on datasets and chain them together, in order to transform and reshape the data as you wish

We need a <strong>phrasebook</strong>!

<h2>The anatomy of an SQL query</h2>

An SQL query is made up of some important keywords. Through those keywords you add the exact specifications of which data you want to know.
This is a skeleton without those specifications:

SELECT… FROM… WHERE…

GROUP BY… HAVING…

ORDER BY…

LIMIT… OFFSET…

There are other terms. These are the most important ones. How do these terms translate into Pandas?

First of all you need to load some data into Pandas, as it is not present in the database.
Here is how:

<pre class="EnlighterJSRAW" data-enlighter-language="python">import pandas as pd
airports = pd.read_csv('data/airports.csv')
airport_freq = pd.read_csv('data/airport-frequencies.csv')
runways = pd.read_csv('data/runways.csv')</pre>

<span style="font-size: xx-small;">source <a href="https://gist.github.com/j-bennet/5fa3ff10a51127feae88ede9a012b83e#file-load_data_pd-py">file-load_data_pd-py</a></span>

I took this data from <a href="http://ourairports.com/data/">http://ourairports.com/data/</a>

<h2>SELECT, WHERE, DISTINCT, LIMIT</h2>

Here are some SELECT statements. The results are truncated with LIMIT and filtered with WHERE. DISTINCT is used to remove duplicate results.

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select * from airports</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select * from airports limit 3</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports.head(3)</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select id from airports where ident = 'KLAX'</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports[airports.ident == 'KLAX'].id</pre>
</td>
</tr>
<tr>
<td><pre class="EnlighterJSRAW" data-enlighter-language="sql">select distinct type from airport</pre></td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports.type.unique()</pre>
</td>
</tr>
</tbody>
</table>

<h2>SELECT with multiple conditions</h2>

We combine multiple conditions with an &amp;. If instead we only want a subset of columns from the table, then that subset is obtained by declaring another pair of square brackets.

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select * from airports where iso_region = 'US-CA' and type = 'seaplane_base'</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports[(airports.iso_region == 'US-CA') &amp; (airports.type == 'seaplane_base')]</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select ident, name, municipality from airports where iso_region = 'US-CA' and type = 'large_airport'</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports[(airports.iso_region == 'US-CA') &amp; (airports.type == 'large_airport')][['ident', 'name', 'municipality']]</pre>
</td>
</tr>
</tbody>
</table>

<h2>ORDER BY</h2>

By default, Pandas sorts data in ascending mode. To get the reverse sorting, you must use the <em>ascending == False</em> option

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select * from airport_freq where airport_ident = 'KLAX' order by type</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airport_freq[airport_freq.airport_ident == 'KLAX'].sort_values('type')</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select * from airport_freq where airport_ident = 'KLAX' order by type desc</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airport_freq[airport_freq.airport_ident == 'KLAX'].sort_values('type', ascending=False)</pre>
</td>
</tr>
</tbody>
</table>

<h2>IN… NOT IN</h2>

Now we know how to filter on a value, but when it concerns a list of values present in an <strong>IN</strong> condition? In Pandas, this operation happens through the <strong>.isin()</strong> method. To have instead any reverse condition (the negation) the ~ symbol must be used.

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select * from airports where type in ('heliport', 'balloonport')</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports[airports.type.isin(['heliport', 'balloonport'])]</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select * from airports where type not in ('heliport', 'balloonport')</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports[~airports.type.isin(['heliport', 'balloonport'])]</pre>
</td>
<td></td>
</tr>
</tbody>
</table>

<h2>GROUP BY, COUNT, ORDER BY</h2>

Grouping is simple: you get it with the <strong>.groupby()</strong> operator. There is a subtle semantic difference between COUNT in SQL and that in Pandas. In Pandas, <strong>.count()</strong> returns the number of unique values. To get the same result as SQL COUNT, instead <strong>.size()</strong> must be used.

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select iso_country, type, count(*) from airports group by iso_country, type order by iso_country, type</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports.groupby(['iso_country', 'type']).size()</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select iso_country, type, count(*) from airports group by iso_country, type order by iso_country, count(*) desc</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports.groupby(['iso_country', 'type']).size().to_frame('size').reset_index().sort_values(['iso_country', 'size'], ascending=[True, False])</pre>
</td>
</tr>
</tbody>
</table>

Below is how you group on more than one field. Pandas, by default, sorts the data following the list of fields, therefore it is not necessary to use <strong>.sort_values()</strong> as in the first example. If you instead want to use different fields for sorting, or with <strong>DESC</strong> instead of <strong>ASC</strong>, as in the second example, then you must be more explicit:

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select iso_country, type, count(*) from airports group by iso_country, type order by iso_country, type</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports.groupby(['iso_country', 'type']).size()</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select iso_country, type, count(*) from airports group by iso_country, type order by iso_country, count(*) desc</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports.groupby(['iso_country', 'type']).size().to_frame('size').reset_index().sort_values(['iso_country', 'size'], ascending=[True, False])</pre>
</td>
</tr>
</tbody>
</table>

What is the trick with <strong>.to_frame()</strong> and <strong>.reset_index()</strong> for? Having to sort by the new calculated field (<strong>size</strong>), it is necessary to transform it into a <strong>DataFrame</strong>. After applying the grouping operation in Pandas, you get a new type called <strong>GroupByObject</strong>. Therefore it is necessary to convert it back into a <strong>DataFrame</strong>. Through <strong>.reset_index()<strong>, the row numbering for the dataframe is reapplied.</strong></strong>

<h2>HAVING</h2>

In SQL, it is possible to filter grouped data using the HAVING condition. In Pandas, you can use <strong>.filter()</strong> and provide a Python function (or a lambda) that will return <strong>True</strong> if the group should be included in the result.

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select type, count(*) from airports where iso_country = 'US' group by type having count(*) &gt; 1000 order by count(*) desc</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">airports[airports.iso_country == 'US'].groupby('type').filter(lambda g: len(g) &gt; 1000).groupby('type').size().sort_values(ascending=False)</pre>
</td>
</tr>
</tbody>
</table>

<h2>The first N records</h2>

Suppose you have made some preliminary queries and now have a dataframe called <strong>by_country</strong>, which contains the number of airports per country:

<img class="size-full wp-image-107952 aligncenter" src="http://de.straba.us/wp-content/uploads/2018/03/07BtzYznnc0Eu5Ghv.png" alt="" width="546" height="298" />

The next example sorts the list by <strong>airport_count</strong> and selects only the first 10 countries with the highest count.
The second example is the one with the more complicated case, in which you want to sort "the next 10 after the first 10":

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select iso_country from by_country order by size desc limit 10</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python">by_country.nlargest(10, columns='airport_count')</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select iso_country from by_country order by size desc limit 10 offset 10</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="python"><code>by_country.nlargest(20, columns='airport_count').tail(10)</code></pre>
</td>
</tr>
</tbody>
</table>

<h2>aggregation functions (MIN, MAX, MEAN)</h2>

now, starting from this dataframe (runways)

<img class="aligncenter size-full wp-image-107953" src="http://de.straba.us/wp-content/uploads/2018/03/0dl1ZaGt2fYUDlfIL.png" alt="" width="412" height="168" />

the minimum, maximum, mean and median length of the runways field is calculated in this way:

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select max(length_ft), min(length_ft), mean(length_ft), median(length_ft) from runways</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">runways.agg({'length_ft': ['min', 'max', 'mean', 'median']})</pre>
</td>
</tr>
</tbody>
</table>

You can note that while in SQL, each statistic is represented in a column, in Pandas instead they are represented on each row.

<img class="aligncenter size-full wp-image-107953" src="http://de.straba.us/wp-content/uploads/2018/03/0dl1ZaGt2fYUDlfIL.png" alt="" width="412" height="168" />

There is nothing to worry about: you can easily transpose the dataframe with <strong>.T</strong> to get the result in columns:

<img class="aligncenter size-full wp-image-107954" src="http://de.straba.us/wp-content/uploads/2018/03/05uJqmyB2KdwpsoY5.png" alt="" width="155" height="136" />

<h2>JOIN</h2>

Through <strong>.merge()</strong> you join Pandas dataframes. To do this you need to indicate which is the column to join (left_on and right_on), and the type of join: <strong>inner</strong> (default), <strong>left</strong> (which corresponds to LEFT OUTER in SQL), <strong>right</strong> (RIGHT OUTER), or <strong>outer</strong> (FULL OUTER).

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select airport_ident, type, description, frequency_mhz from airport_freq join airports on airport_freq.airport_ref = airports.id where airports.ident = 'KLAX'</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">airport_freq.merge(airports[airports.ident == 'KLAX'][['id']], left_on='airport_ref', right_on='id', how='inner')[['airport_ident', 'type', 'description', 'frequency_mhz']]</pre>
</td>
</tr>
</tbody>
</table>

<h2>UNION ALL and UNION</h2>

you use <strong>pd.concat()</strong> to get the UNION ALL function between two dataframes:

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">select name, municipality from airports where ident = 'KLAX' union all select name, municipality from airports where ident = 'KLGB'</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">pd.concat([airports[airports.ident == 'KLAX'][['name', 'municipality']], airports[airports.ident == 'KLGB'][['name', 'municipality']]])</pre>
</td>
</tr>
</tbody>
</table>

To deduplicate the results (the equivalent of &lt;strong&lt;UNION), you must also add <strong>.drop_duplicates()</strong>.

<h2>INSERT</h2>

Up to here it has been shown how to query data, but, in the process of exploratory analysis, you may also need to modify it.
What should you do to add missing records?

In Pandas there is no such thing as <strong>INSERT</strong>. Therefore it is necessary to create a new dataframe containing the new records and then concatenate it with the other one:

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">create table heroes (id integer, name text);</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">df1 = pd.DataFrame({'id': [1, 2], 'name': ['Harry Potter', 'Ron Weasley']})</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">insert into heroes values (1, 'Harry Potter');</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">df2 = pd.DataFrame({'id': [3], 'name': ['Hermione Granger']})</pre>
</td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">insert into heroes values (2, 'Ron Weasley');</pre>
</td>
<td></td>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">insert into heroes values (3, 'Hermione Granger');</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">pd.concat([df1, df2]).reset_index(drop=True)</pre>
</td>
</tr>
</tbody>
</table>

<h2>UPDATE</h2>

and now how to correct some erroneous data in the original dataframe:

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">update airports set home_link = 'http://www.lawa.org/welcomelax.aspx' where ident == 'KLAX'</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">airports.loc[airports['ident'] == 'KLAX', 'home_link'] = 'http://www.lawa.org/welcomelax.aspx'</pre>
</td>
</tr>
</tbody>
</table>

<h2>DELETE</h2>

The simplest way (and the most readable) to "delete" data from a Pandas dataframe is to split the dataframe into the rows to keep. Alternatively, you can get the indices of the rows to delete and use them with <strong>.drop()</strong>:

<table>
<tbody>
<tr>
<th>SQL</th>
<th>Pandas</th>
</tr>
<tr>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">delete from lax_freq where type = 'MISC'</pre>
</td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">lax_freq = lax_freq[lax_freq.type != 'MISC']</pre>
</td>
</tr>
<tr>
<td></td>
<td>
<pre class="EnlighterJSRAW" data-enlighter-language="sql">lax_freq.drop(lax_freq[lax_freq.type == 'MISC'].index)</pre>
</td>
</tr>
</tbody>
</table>

<h2>Immutability</h2>

One important thing must be said: immutability. By default, most operators applied to a Pandas dataframe return a new object. Some operators accept an <strong>inplace = True</strong> parameter, so you can work with the original dataframe. For example, here is how to reset an index in its place:

<pre class="EnlighterJSRAW" data-enlighter-language="python">df = df.reset_index(drop=True, inplace=True)</pre>

However, the <strong>.loc</strong> operator shown in the previous example for UPDATE identifies the indices of the records for the updates and the values are modified in place.
In addition, if you have updated all the values in a column:

<pre class="EnlighterJSRAW" data-enlighter-language="python">df['url'] = 'http://google.com'</pre>

or add a new calculated column:

<pre class="EnlighterJSRAW" data-enlighter-language="python">df['total_cost'] = df['price'] * df['quantity']</pre>

all this happens in place.

<strong>And more</strong>
The nicest thing about Pandas is that it is more than a simple data query engine. You can do many other things with the data, such as:

<ul>
    <li>
<pre class="EnlighterJSRAW" data-enlighter-language="python"> 
df.to_csv(...) # file csv
df.to_hdf(...) # file HDF5
df.to_pickle(...) # oggetti serializzati
df.to_sql(...) # su un database SQL
df.to_excel(...) # su foglio Excel
df.to_json(...) # in una stringa JSON
df.to_html(...) # rappresentati in un tabella HTML
df.to_feather(...) # binario feather-format
df.to_latex(...) # tabella d'ambiente tabulare
df.to_stata(...) # file binari in Stata
df.to_msgpack(...) # oggetto (serializzato) msgpack
df.to_gbq(...) # in una tabella Google BigQuery
df.to_string(...) # in un output tabella console-friendly tabular
df.to_clipboard(...) # appunti che possono essere copiati in Excel
</pre>
</li>
    <li>Draw them
<pre class="EnlighterJSRAW" data-enlighter-language="python">
top_10.plot(
    x='iso_country',
    y='airport_count',
    kind='barh',
    figsize=(10, 7),
    title='Top 10 countries with most airports')
</pre>
so as to have really nice graphs!

<img class="aligncenter size-full wp-image-107959" src="http://de.straba.us/wp-content/uploads/2018/03/0wiV3vIJWP7_c3sT7.png" alt="" width="603" height="421" /></li>
    <li>Share
The best way to share Pandas query results, graphs and things like this are Jupyter notebooks (<a href="http://jupyter.org/">http://jupyter.org/</a>). So much so that some people (such as the surprising Jake Vanderplas) publish entire books as Jupyter notebooks: <a href="https://github.com/jakevdp/PythonDataScienceHandbook">https://github.com/jakevdp/PythonDataScienceHandbook</a>. It is so easy to create a new notebook:
<pre class="EnlighterJSRAW" data-enlighter-language="shell">$ pip install jupyter
$ jupyter notebook</pre>
Then:
<ul>
    <li>open the web address localhost:8888</li>
    <li>press "New" and give the notebook a name</li>
    <li>query and visualise the data</li>
    <li>create a GitHub repository and add the notebook (the file with the .ipynb extension)</li>
</ul>
GitHub has a fantastic built-in viewer for Jupyter notebooks with Markdown formatting.</li>
</ul>

<h2>And now let the journey with Pandas begin!</h2>

I hope I have now convinced you that the Pandas library can be useful to you and to your old friend SQL for the purposes of exploratory data analysis - and in some cases, even better. 
The time has come to get your hands on some data to query!

<a href="http://coderburst.io"><img src="http://de.straba.us/wp-content/uploads/2018/03/1i3hPOj27LTt0ZPn5TQuhZg.png" alt="" width="1000" height="37" class="aligncenter size-full wp-image-107961" /></a>
Article by Irina Truong
