---
layout: post
lang: en
title: "Creating dashboards with Superset"
date: "2017-08-15 11:20:26"
permalink: "/en/creare-dashboard-con-superset/"
translation_of: "/creare-dashboard-con-superset/"
ai_translated: true
original_url: "https://de.straba.us/creare-dashboard-con-superset/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2017/08/Selezione_206.png"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2017/08/Selezione_206.png" alt="Creating dashboards with Superset" /></figure>

<h2>A tutorial to learn how to use Superset starting from a csv file</h2>

<h3 class="graf graf--h4"><strong class="markup--strong markup--h4-strong">Introduction</strong></h3>

<p class="graf graf--p"><a class="markup--anchor markup--p-anchor" href="http://airbnb.io/projects/superset/" target="_blank" rel="noopener" data-href="http://airbnb.io/projects/superset/">Apache Superset</a> is an open source product created by the labs of <a class="markup--anchor markup--p-anchor" href="http://airbnb.io/" target="_blank" rel="noopener" data-href="http://airbnb.io/">AirBnB engineering &amp; data science</a> to create interactive dashboards via the web. The project started more than a year ago from a hackathon, taking the name Caravel, then Panoramix and finally Superset. The interest that then grew around the project means that the project is now hosted in the <a class="markup--anchor markup--p-anchor" href="https://github.com/apache/" target="_blank" rel="noopener" data-href="https://github.com/apache/">Apache Foundation GitHub space</a>.</p>

<figure><img src="/assets/images/medium/34d958f54ebbe618.png" alt="" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*fdIIpdmzdIVMFm8aWwaG9A.png" data-image-id="1*fdIIpdmzdIVMFm8aWwaG9A.png" data-width="738" data-height="494" /></figure>

<h3 class="graf graf--h4"><strong class="markup--strong markup--h4-strong">Installation</strong></h3>

<p class="graf graf--p">Superset is developed using <a class="markup--anchor markup--p-anchor" href="http://flask.pocoo.org/" target="_blank" rel="noopener" data-href="http://flask.pocoo.org/">Flask</a> a very lean Python framework for web development. The part that generates the interactive charts instead makes use of <a class="markup--anchor markup--p-anchor" href="http://nvd3.org/" target="_blank" rel="noopener" data-href="http://nvd3.org/">NVD3</a> - a javascript library built on <a class="markup--anchor markup--p-anchor" href="https://d3js.org/" target="_blank" rel="noopener" data-href="https://d3js.org/">D3.js</a>. Installing Superset takes <a class="markup--anchor markup--p-anchor" href="https://superset.incubator.apache.org/installation.html#getting-started" target="_blank" rel="noopener" data-href="https://superset.incubator.apache.org/installation.html#getting-started">very few steps</a> on a machine where Python is already installed (whether version 2.7 or version 3.5 makes no difference - AirBnB uses version 2.7 for its products in production) and some <a class="markup--anchor markup--p-anchor" href="https://superset.incubator.apache.org/installation.html#os-dependencies" target="_blank" rel="noopener" data-href="https://superset.incubator.apache.org/installation.html#os-dependencies">system dependencies</a>.
Once installed, you need to define an administration user through which to initialise some configurations and, possibly, load some example data. The <a class="markup--anchor markup--p-anchor" href="https://superset.incubator.apache.org/installation.html#os-dependencies" target="_blank" rel="noopener" data-href="https://superset.incubator.apache.org/installation.html#os-dependencies">instructions</a> are available for the most common operating systems (GNU/Linux distributions, Windows and MacOSX).
For lazy users who use Ubuntu I made <a class="markup--anchor markup--p-anchor" href="http://de.straba.us/install_superset.sh" target="_blank" rel="noopener" data-href="http://de.straba.us/install_superset.sh">this script</a> which collects all the commands to run (you will be asked for the administrator password to install the libraries and for the details to create the user who will administer Superset).
To use it, just follow these steps from the shell
<code>wget href="http://de.straba.us/install_superset.sh</code>
<code>chmod 755 install_superset.sh</code>
<code>./install_superset</code>
NOTE: the script installs superset by creating the folder "<em class="markup--em markup--p-em">superset</em>" in the user's home (e.g. <em class="markup--em markup--p-em">/home/napo/superset</em>).
Once the installation is done, the program is started by activating the python environment created during the installation
The operations the script performs are:</p>

<ul>
    <li class="graf graf--p">defining a directory in the user's home named superset
<code>destdir="$HOME/superset"</code></li>
    <li class="graf graf--p">installing the system libraries
<code>sudo apt-get install build-essential libssl-dev libffi-dev python-dev python-pip libsasl2-dev libldap2-dev</code></li>
    <li class="graf graf--p">creating a python environment in the user's home named superset
<code>virtualenv $destdir</code></li>
    <li class="graf graf--p">activating the python environment
<code>cd $destdir
. bin/activate</code></li>
    <li class="graf graf--p">installing superset and dependent libraries
<code>pip install superset</code>/li&gt;</li>
    <li class="graf graf--p">creating an administration user
<code>fabmanager create-admin --app superset</code></li>
    <li class="graf graf--p">database setup
<code>superset db upgrade</code></li>
    <li class="graf graf--p">loading the example data
<code>superset load_examples</code></li>
    <li class="graf graf--p">final configuration
<code>superset init</code></li>
    <li class="graf graf--p">exiting the python environment
<code>deactivate</code></li>
</ul>

<p class="graf graf--p">Once superset is installed, you need to activate the python environment and then launch it with the command:
<em class="markup--em markup--p-em">superset</em> <em class="markup--em markup--p-em">runserver</em>
In the case of the Ubuntu user above who used the script, this boils down to these shell operations</p>

<ul>
    <li class="graf graf--p">running the python environment with superset
<code>source bin/activate</code></li>
    <li class="graf graf--p">starting superset
<code>superset runserver</code></li>
</ul>

From here you leave the shell to use the browser and open it at the address <a class="markup--anchor markup--p-anchor" href="http://localhost:8088" target="_blank" rel="noopener" data-href="http://localhost:8088">http://localhost:8088</a>
[if you want to shut down the service, then press <em class="markup--em markup--p-em">CTRL-C</em> and exit with the command <em class="markup--em markup--p-em">deactivate]</em>

<h3 class="graf graf--h4">The basic functions of Superset</h3>

<p class="graf graf--p">The login page will be shown and, once you have entered the credentials chosen during installation, you will access a page with the list of pre-installed dashboards (assuming you made that choice during setup).</p>

<figure><img src="/assets/images/medium/46ee991f17e9c22d.png" alt="the Superset page after authentication with the demo configurations installed" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*uQjqXC967X6i4rnFm-mL1w.png" data-image-id="1*uQjqXC967X6i4rnFm-mL1w.png" data-width="761" data-height="450" /></figure>
the Superset page after authentication with the demo configurations installed

<p class="graf graf--p">Just choose any one of them to be amazed by the potential of this tool.</p>

<figure><img src="/assets/images/medium/efb57ee44dec47cf.png" alt="dashboard created with superset on the population data offered by World Bank - the filter function highlighted" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*O-HSbk4OLn1RwaCS9IpBEw.png" data-image-id="1*O-HSbk4OLn1RwaCS9IpBEw.png" data-width="841" data-height="568" />

<figcaption class="imageCaption">dashboard created with superset on the population data offered by World Bank - the filter function highlighted</figcaption>

</figure>

<p class="graf graf--p">Any dashboard created with Superset is made up of a series of panels (called slices). Each of these can be resized, moved relative to the others or shown full screen.
In addition, every dataset represented in a chart can also be exported in csv or json format, or you can also get the SQL query from it.
The "slices" are created from a table present in the data sources that Superset is able to handle.
The filter slice also changes the visualisations on the fly in relation to the chosen parameters.</p>

<p class="graf graf--p">Superset uses all the <a class="markup--anchor markup--p-anchor" href="http://docs.sqlalchemy.org/en/rel_1_0/core/engines.html" target="_blank" rel="noopener" data-href="http://docs.sqlalchemy.org/en/rel_1_0/core/engines.html">relational databases</a> supported by the python library <a class="markup--anchor markup--p-anchor" href="https://www.sqlalchemy.org/" target="_blank" rel="noopener" data-href="https://www.sqlalchemy.org/">SQLAlchemy</a>. Among these it is worth mentioning SQLite, MySQL, PostgreSQL, Microsoft SQL Server and Oracle.
It also offers complete integration with <a class="markup--anchor markup--p-anchor" href="http://druid.io" target="_blank" rel="noopener" data-href="http://druid.io">Druid</a>: an open source java project for a distributed column-oriented datastore able to quickly handle large amounts of data (several petabytes) in <em class="markup--em markup--p-em">real time</em> (trillions of events).
Dashboards created with Superset are therefore able to represent data in real time. Provided that the table being queried has a field (a column) containing a date (possibly complete with hour, minutes, seconds and milliseconds).
Here too, interfacing with databases is well explained in the <a class="markup--anchor markup--p-anchor" href="https://superset.incubator.apache.org/tutorial.html#connecting-to-a-new-database" target="_blank" rel="noopener" data-href="https://superset.incubator.apache.org/tutorial.html#connecting-to-a-new-database">official documentation</a>.</p>

<h3 class="graf graf--h4">Using a CSV in Superset through CSVKit and SQLite</h3>

<p class="graf graf--p">CSV is (alas) the most widely used format in the release of Open Data.
These are often periodic extractions from databases (when it would be better to have them available in real time) that give rise to very many "dialects" in their structure (e.g. the choice of the field separator character) or that do not report some vital metadata such as the meaning of the fields, the type of data they take (integer, real, string, date …), the handling of missing values, how number or date values are formatted, the possible expected values (e.g. in categorical variables) and - an often forgotten topic - the character encoding.
Most of these shortcomings can be "guessed" by looking at the data itself and from there populating a database table.
The suite that does this wonderful job is <a class="markup--anchor markup--p-anchor" href="https://csvkit.readthedocs.io/en/1.0.2/" target="_blank" rel="noopener" data-href="https://csvkit.readthedocs.io/en/1.0.2/">CSVKit</a>: a python library with several scripts able to handle and extract value from files in CSV format.
As an example, let's take a CSV file from the <a class="markup--anchor markup--p-anchor" href="http://dati.consip.it/" target="_blank" rel="noopener" data-href="http://dati.consip.it/">CONSIP Open Data</a> section.
This portal offers some updated datasets but the metadata leaves something to be desired (but they still have the ability to produce <a class="markup--anchor markup--p-anchor" href="http://www.fabiodisconzi.com/webzine/opendata/30/societa-opendata-trasparenza-problemi/index.html" target="_blank" rel="noopener" data-href="http://www.fabiodisconzi.com/webzine/opendata/30/societa-opendata-trasparenza-problemi/index.html">headaches</a>).
Among the available datasets, let's take one that contains at least one column with a date, namely the most up-to-date one in the "<a class="markup--anchor markup--p-anchor" href="http://dati.consip.it/dataset/dataset-bandi-e-gare" target="_blank" rel="noopener" data-href="http://dati.consip.it/dataset/dataset-bandi-e-gare">Calls for Bids and Tenders</a>" section. The file <a class="markup--anchor markup--p-anchor" href="http://dati.consip.it/dataset/934b3e63-c83b-4185-bb06-60c04d209bc6/resource/377784b5-bb11-4a3e-a3a7-e1e48d122892/download/bandiegare2017.csv" target="_blank" rel="noopener" data-href="http://dati.consip.it/dataset/934b3e63-c83b-4185-bb06-60c04d209bc6/resource/377784b5-bb11-4a3e-a3a7-e1e48d122892/download/bandiegare2017.csv">bandiegare2017.csv</a>. Opening it with LibreCalc you can start investigating it and discover that the character encoding is ISO-8859-15.</p>

<figure><img src="/assets/images/medium/b6d5d7ed1bf605b1.png" alt="importing the bandiegari2017.csv file into LibreCalc" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*zkkrfktBAq77ZxAdKyAYpg.png" data-image-id="1*zkkrfktBAq77ZxAdKyAYpg.png" data-width="693" data-height="648" />

<figcaption class="imageCaption">importing the bandiegari2017.csv file into LibreCalc</figcaption>

</figure>

<p class="graf graf--p">a further check on the quality of the csv can be done using the online tool <a class="markup--anchor markup--p-anchor" href="http://cvslint.it" target="_blank" rel="noopener" data-href="http://cvslint.it">CSVLint</a>.</p>

<p class="graf graf--p">But let's come to using CSVKit: the first action to carry out is the installation.
My advice is to use the python pip command, launching it from the environment where you have installed superset.
Therefore, if you made use of the script above, the console commands to run are these:</p>

<ul>
    <li class="graf graf--p">go to the directory where superset is present
<code>cd $HOME/superset</code></li>
    <li class="graf graf--p">activate the python environment
<code>source ./bin/activate</code></li>
    <li class="graf graf--p">install CSVKit
<code>pip install csvkit</code></li>
</ul>

If the last command succeeded, once you have downloaded the csv file
<code>wget http://dati.consip.it/dataset/934b3e63-c83b-4185-bb06-60c04d209bc6/resource/377784b5-bb11-4a3e-a3a7-e1e48d122892/download/bandiegare2017.csv</code>
You will be able to obtain statistics on the csv data through the csvstat command enriched with the character encoding information.
Therefore the instruction
<code>csvstat -e iso8859-15 bandiegare2017.csv</code>
will give as output statistics for each column of the file.
And so we come to transforming the file into a table of a relational database.
The CSVKit command able to do this operation is csvsql and it too is able to interface with countless relational databases.
In our case, for convenience, simplicity and performance, we will create an SQLite file that will contain the table <em class="markup--em markup--p-em">bandiegare2017</em>.
Here is the command
<code>csvsql --db sqlite:///consip.db --insert -e ISO-8859-15 bandiegare2017.csv</code>
Where "<em class="markup--em markup--p-em">consip.db</em>" is the name of the SQLite file that CSVKit will create and that will be in the same directory that hosts <em class="markup--em markup--p-em">bandiegare2017.csv.</em>

<p class="graf graf--p"><em class="markup--em markup--p-em">
</em>At this point let's relaunch Superset and configure this new resource.
Following the path in the menu <a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/databaseview/list/" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/databaseview/list/"><em class="markup--em markup--p-em">Sources -&gt; Databases</em>,</a> pressing the "+" icon, you can add the new resource and from there add the name of the database (in our case "consip") and the information on how to reach the SQLite file (entry "<em class="markup--em markup--p-em">SQLAlchemy URI</em>").
In the case of SQLite, it is a matter of creating a string made up of "<em class="markup--em markup--p-em">sqlite:///</em>" and the absolute path of the file.
Example
<em class="markup--em markup--p-em">sqlite:////home/napo/superset/consip.db
</em>Then pressing the "<em class="markup--em markup--p-em">Test Connection</em>" button you can check that you have made the connection correctly.
(enabling instead <em class="markup--em markup--p-em"> Expose in SQL Lab</em> and <em class="markup--em markup--p-em">Allow CREATE TABLE AS)</em> you can do more complex operations)</p>

<figure><img src="/assets/images/medium/c840063b6b2d2516.png" alt="Example of an SQLite connection" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*HDJNsD1JYbGmQZh4q91Kog.png" data-image-id="1*HDJNsD1JYbGmQZh4q91Kog.png" data-width="734" data-height="319" /></figure>
Example of an SQLite connection

<p class="graf graf--p">Once the connection to the database is made, you now need to tell Superset which table to use.
The menu path to follow this time is <a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/tablemodelview/list/" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/tablemodelview/list/"><em class="markup--em markup--p-em">Source -&gt; Tables</em></a>
Again pressing on "+" you get the form where you enter the information, which consists of the name of the database and the name of the table.</p>

<figure><img src="/assets/images/medium/0910b16ea5b5f879.png" alt="adding new tables in Superset" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*2YM0FKqOScm957EF3Kyzmg.png" data-image-id="1*2YM0FKqOScm957EF3Kyzmg.png" data-width="702" data-height="392" />

<figcaption class="imageCaption">adding new tables in Superset</figcaption>

</figure>

<p class="graf graf--p">Once the table is saved, you return to the <a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/tablemodelview/list/" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/tablemodelview/list/">list of available tables</a>.</p>

<figure class="graf graf--figure graf--layoutOutsetLeft"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*7vamEaQAB9ELDz_2l0_eQw.png" data-image-id="1*7vamEaQAB9ELDz_2l0_eQw.png" data-width="331" data-height="103" /></figure>

<p class="graf graf--p">The list shows, next to the name of each table, three buttons: <em class="markup--em markup--p-em">show record</em>, <em class="markup--em markup--p-em">edit record</em> e <em class="markup--em markup--p-em">delete record</em>.
Before creating the "slice" it is a good idea to change the settings of the fields (= columns) of the table ("<em class="markup--em markup--p-em">edit record</em>")</p>

<figure><img src="/assets/images/medium/a2bf283c76ea7dde.png" alt="the possible options on the table columns" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*jN8UYI4EgzfBtsW4Zo_OBw.png" data-image-id="1*jN8UYI4EgzfBtsW4Zo_OBw.png" data-width="932" data-height="361" />

<figcaption class="imageCaption">the possible options on the table columns</figcaption>

</figure>

<p class="graf graf--p">In this section all the columns present in the table will be shown, row by row, and, for each one, the various ways in which the values can be aggregated in order to create the visualisations.
The first two columns contain respectively the name of the column and the type of data contained (and here you can also see the "magic" of the work done by CSVKit in identifying it automatically). The following ones instead show how the values can be treated for visualisation:
- <em class="markup--em markup--p-em">Groupable</em>: if you want the values to be grouped by the values they contain (e.g. to create charts such as treemaps or pies)
- <em class="markup--em markup--p-em">Filterable</em>: if you want to have the option of filtering the data by one or more values contained in that column
- <em class="markup--em markup--p-em">Count Distinct</em>: if you want to have the total number of occurrences
- <em class="markup--em markup--p-em">Sum</em>: if you want to have the total (= the sum) of the values contained in that column (this only applies to columns containing numeric values)
- <em class="markup--em markup--p-em">Min</em>: if you want to know the minimum value among all those contained in that column
- <em class="markup--em markup--p-em">Max</em>: if you want to know the maximum value among all those contained in that column
- <em class="markup--em markup--p-em">Is Temporal</em>: if the column contains a temporal value (day, month, year, hours, minutes…)
Superset automatically assigns the correct properties in relation to the declared data type. Here you can decide to change them or increase the details.</p>

<p class="graf graf--p">Particular attention must be paid to date-type columns. The formatting and the order of day, month and year can change.
Superset lets you customise these formats thanks to all the combinations that can be created with the <a class="markup--anchor markup--p-anchor" href="https://docs.python.org/2/library/datetime.html#strftime-strptime-behavior" target="_blank" rel="noopener" data-href="https://docs.python.org/2/library/datetime.html#strftime-strptime-behavior">date handling in python</a>.
In the specific case of the data table we are analysing, it should be noted that CSVKit automatically identified the columns containing dates and then formatted them following the <em class="markup--em markup--p-em">year-month-day standard. </em>This formatting, in superset, is defined like this:<em class="markup--em markup--p-em"> %Y-%m-%d </em></p>

<figure><img src="/assets/images/medium/6ade324ef53c0587.png" alt="definition of the date format" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*QM06JkVpzG_ZCSUcI9etDw.png" data-image-id="1*QM06JkVpzG_ZCSUcI9etDw.png" data-width="1162" data-height="249" />

<figcaption class="imageCaption">definition of the date format</figcaption>

</figure>

<p class="graf graf--p"> The "<em class="markup--em markup--p-em">List metrics</em>" section also lets you have further calculations such as the average of the values (<em class="markup--em markup--p-em">avg</em>) or other SQL functions that the relational database is able to calculate (e.g. <a class="markup--anchor markup--p-anchor" href="https://sqlite.org/lang_corefunc.html" target="_blank" rel="noopener" data-href="https://sqlite.org/lang_corefunc.html">SQLite functions</a>).
For those who know the SQL language, in particular the SELECT syntax, all this looks very simple.
A good guide to get started can be found on <a class="markup--anchor markup--p-anchor" href="https://www.w3schools.com/sql/default.asp" target="_blank" rel="noopener" data-href="https://www.w3schools.com/sql/default.asp">W3Schools</a> (English) and on <a class="markup--anchor markup--p-anchor" href="http://www.html.it/guide/guida-linguaggio-sql/" target="_blank" rel="noopener" data-href="http://www.html.it/guide/guida-linguaggio-sql/">HTML.it</a> (Italian)</p>

<h3 class="graf graf--p"><strong class="markup--strong markup--p-strong">Creating a Dashboard</strong></h3>

<p class="graf graf--p">Once you are sure about the settings you have made, you can move on to creating the slices (= the individual charts) by going back to the<a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/tablemodelview/list/" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/tablemodelview/list/">list of tables</a> and clicking on the table we are interested in ("<em class="markup--em markup--p-em">bandiegare2017</em>").</p>

<figure><img src="/assets/images/medium/6eb5ddddc077f9f1.png" alt="the interface for creating slices" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*7wvHm5kSKtpslzvjaPRyVA.png" data-image-id="1*7wvHm5kSKtpslzvjaPRyVA.png" data-width="1342" data-height="450" />

<figcaption class="imageCaption">the interface for creating slices</figcaption>

</figure>

<p class="graf graf--p">The interface presents a column on the left with all the possible operations and the area on the right with the visualisation of what to represent.
The table visualisation is immediately proposed, showing the first value of the available metrics and of the value taken in the first temporal column in the list.
What you get, at first glance, leaves you a bit perplexed since you do not see a chart and the reported value is often null.</p>

<figure class="graf graf--figure graf--layoutOutsetLeft"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*pz8sUiaLaAhNwYECkGhKtw.png" data-image-id="1*pz8sUiaLaAhNwYECkGhKtw.png" data-width="429" data-height="459" />

<figcaption class="imageCaption">the column for selecting the data to display</figcaption>

</figure>

<p class="graf graf--p">Scrolling down the column, however, you quickly discover that the value shown is based on the last seven days starting from today.
Just change the value of "<em class="markup--em markup--p-em">Since</em>" to "<em class="markup--em markup--p-em">100 years ago</em>" and then press the query button at the top of the column, to see the value change.
If you then want to investigate one or more variables, just choose under "<em class="markup--em markup--p-em">Metrics</em>" which variable(s) to investigate and possibly group them.</p>

<figure><img src="/assets/images/medium/88e25bd184d1da61.png" alt="" /></figure>

<figure><img src="/assets/images/medium/f51962907f95d137.png" alt="" /></figure>

<figure><img src="/assets/images/medium/8eeacd4ca9e09ba9.png" alt="" /></figure>

<figure><img src="/assets/images/medium/5e1f717953adfaab.png" alt="The list of interactive charts that can be created with Superset" /></figure>

<figure class="graf graf--figure graf--layoutOutsetRow is-partialWidth"></figure>
<figure class="graf graf--figure graf--layoutOutsetRowContinue is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/533/1*zN2XiagGO1qqkOO5gawkgg.png" data-image-id="1*zN2XiagGO1qqkOO5gawkgg.png" data-width="879" data-height="479" /></figure>
<figure class="graf graf--figure graf--layoutOutsetRowContinue is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/533/1*-W6mGufi52DZ-A0fP6PTPg.png" data-image-id="1*-W6mGufi52DZ-A0fP6PTPg.png" data-width="875" data-height="475" /></figure>
<figure class="graf graf--figure graf--layoutOutsetRow is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*FTGvuRQCWW9duPawX3nomw.png" data-image-id="1*FTGvuRQCWW9duPawX3nomw.png" data-width="884" data-height="479" /></figure>
<figure class="graf graf--figure graf--layoutOutsetRowContinue is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*A0Vk8HDKYrdHjeOVEXo5DA.png" data-image-id="1*A0Vk8HDKYrdHjeOVEXo5DA.png" data-width="901" data-height="587" />

<figcaption class="imageCaption">The list of interactive charts that can be created with Superset</figcaption>

</figure>

<p class="graf graf--p">The type of chart is chosen from a list of 33 alternatives, which you reach by clicking on the label of the chosen chart under the entry "<em class="markup--em markup--p-em">Visualization Type</em>".
In some cases the settings column changes depending on the type of chart.</p>

<figure><img src="/assets/images/medium/1568e82eca4fd2ea.png" alt="" /></figure>

<figure><img src="/assets/images/medium/54c72f7d35005078.png" alt="how Superset's “Word Count” visualisation looks using the consip data by product category" /></figure>

<figure class="graf graf--figure graf--layoutOutsetRow is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*77vQD9aG-34CWf3k2MrT9A.png" data-image-id="1*77vQD9aG-34CWf3k2MrT9A.png" data-width="886" data-height="446" /></figure>
<figure class="graf graf--figure graf--layoutOutsetRowContinue is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/533/1*u0IRtbtLDejQE7V2K_iv4Q.png" data-image-id="1*u0IRtbtLDejQE7V2K_iv4Q.png" data-width="418" data-height="402" />

<figcaption class="imageCaption">how Superset's “Word Count” visualisation looks using the consip data by product category</figcaption>

</figure>

<p class="graf graf--p">The "<em class="markup--em markup--p-em">goods and tenders 2017</em>" dataset from Consip contains a column named <em class="markup--em markup--p-em">Categoria_Merceologica</em> whose meaning is self-explanatory
Suppose we want to create the tag cloud of the product categories.
The operations to perform are:
- choose the type of visualisation (<em class="markup--em markup--p-em">Word cloud</em>)
- define the time column in the interval of 100 years from now
- under the entry <em class="markup--em markup--p-em">Series</em> select the field <em class="markup--em markup--p-em">Categoria_Merceologica</em>
- in order to calculate the occurrences of a word, you need to choose as the metric (<em class="markup--em markup--p-em">Metric</em>) the value <em class="markup--em markup--p-em">COUNT(*)</em>
- finally choose as you like the ordering modes (<em class="markup--em markup--p-em">flat, random, square</em>) and the sizes the character must have from the smallest value to the largest.
Pressing the <em class="markup--em markup--p-em">Query</em> button at the top left will give you the requested visualisation</p>

<figure><img src="/assets/images/medium/dd2c0aeff29ca3ac.png" alt="how Superset's &quot;Word Count&quot; visualisation looks using the consip data by product category" /></figure>

<figure class="graf graf--figure graf--layoutOutsetCenter"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1333/1*R85ed2x0P7w9SjfltxpL5A.png" data-image-id="1*R85ed2x0P7w9SjfltxpL5A.png" data-width="615" data-height="601" />

<figcaption class="imageCaption">how Superset's "Word Count" visualisation looks using the consip data by product category</figcaption>

</figure>

<p class="graf graf--p">If you want to exclude some value, or define an interval or something else, you need to enter the parameters in the "<em class="markup--em markup--p-em">Filters</em>" section in the area dedicated to querying the data.</p>

<figure class="graf graf--figure graf--layoutOutsetLeft"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*0v6IYUSVkCtGuM5Y0rqgxQ.png" data-image-id="1*0v6IYUSVkCtGuM5Y0rqgxQ.png" data-width="424" data-height="139" /></figure>

<p class="graf graf--p"><strong class="markup--strong markup--p-strong">Example</strong>
you do not want to show the value "<em class="markup--em markup--p-em">ND</em>" (which I suppose means "<strong class="markup--strong markup--p-strong">n</strong>ot <strong class="markup--strong markup--p-strong">a</strong>vailable").
In the Filters section, you choose the "<em class="markup--em markup--p-em">Add Filter</em>" button, select the field "<em class="markup--em markup--p-em">Categoria_Merceologica</em>", enter the condition "<em class="markup--em markup--p-em">!=</em>" (which means "different from"), add the value you do not want to take into account (<em class="markup--em markup--p-em">ND</em>) and rerun the query. The value "ND" will no longer appear in the Word Cloud.</p>

<p class="graf graf--p">If the result is the one you want to use for the dashboard you want to create, it will be enough to choose the "<em class="markup--em markup--p-em">Save</em>" button at the top left.
From here a dialog window will ask what name to assign and whether to save the "slice" or assign it to a previously created dashboard or assign it to a dashboard to be created.</p>

<figure><img src="/assets/images/medium/8463e9cb04ee1d44.png" alt="page save dialog window" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*LcgKabybyiV0Cnz5WsY6LA.png" data-image-id="1*LcgKabybyiV0Cnz5WsY6LA.png" data-width="611" data-height="358" />

<figcaption class="imageCaption">page save dialog window</figcaption>

</figure>

<p class="graf graf--p">the pattern for building further slices works in the same way, always paying attention to what you want to represent and what message you want to give.</p>

<figure><img src="/assets/images/medium/b55369bc93956624.png" alt="heatmap calendar" /></figure>

<figure class="graf graf--figure graf--layoutOutsetCenter"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1333/1*aoUIN4BfXB2WeCjF0QXVCA.png" data-image-id="1*aoUIN4BfXB2WeCjF0QXVCA.png" data-width="1364" data-height="446" />

<figcaption class="imageCaption">heatmap calendar</figcaption>

</figure>

<p class="graf graf--p">There is also the possibility of creating simple or complex tables (such as pivot tables) and of creating filters that can be selected from the dashboard.
The creation of the dashboard itself happens either during creation (of the slices, by adding or creating new dashboards) or from the <a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/dashboardmodelview/list/" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/dashboardmodelview/list/">dedicated menu</a></p>

<figure><img src="/assets/images/medium/a97ec4585a9867db.png" alt="using filters from the dashboard with influence on the other charts" /></figure>

<figure class="graf graf--figure graf--layoutOutsetRow is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*kSIGUt2mdZmUcEa5VB0KnA.png" data-image-id="1*kSIGUt2mdZmUcEa5VB0KnA.png" data-width="1186" data-height="776" /></figure>
<figure class="graf graf--figure graf--layoutOutsetRowContinue is-partialWidth"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*KEKmV5_aw-k-iQsLZjCK7Q.png" data-image-id="1*KEKmV5_aw-k-iQsLZjCK7Q.png" data-width="1179" data-height="788" />

<figcaption class="imageCaption">using filters from the dashboard with influence on the other charts</figcaption>

</figure>
<figure class="graf graf--figure graf--layoutOutsetLeft"><img class="graf-image" src="https://cdn-images-1.medium.com/max/800/1*A1ATlXth4niP1Gp05ouZSA.png" data-image-id="1*A1ATlXth4niP1Gp05ouZSA.png" data-width="400" data-height="111" /></figure>

<p class="graf graf--p">in the database configuration it is possible to extend their use in the "<a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/superset/sqllab#" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/superset/sqllab#"><em class="markup--em markup--p-em">SQL Lab</em></a>" function of Superset.
This function lets you investigate the tables of a database and create complex queries (e.g. joins between several tables) from which to then create secondary tables that can then be exposed as slices and therefore in dashboards.</p>

<figure><img src="/assets/images/medium/26d7d336063ec0ef.png" alt="the SQL Lab function of Superset" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*75l9-zXTDWj1myVvWvjVpQ.png" data-image-id="1*75l9-zXTDWj1myVvWvjVpQ.png" data-width="1354" data-height="508" />

<figcaption class="imageCaption">the SQL Lab function of Superset</figcaption>

</figure>

<p class="graf graf--p"><strong class="markup--strong markup--p-strong">Superset in production</strong>
Superset can be run locally (on your own computer) or on a remote server as a web service.
The documentation for installation on a remote server is Flask's.
<a class="markup--anchor markup--p-anchor" href="http://flask.pocoo.org/docs/0.12/deploying/" target="_blank" rel="noopener" data-href="http://flask.pocoo.org/docs/0.12/deploying/">The step-by-step instructions</a> are offered both for relying on remote services such as <a class="markup--anchor markup--p-anchor" href="https://github.com/kamalgill/flask-appengine-template" target="_blank" rel="noopener" data-href="https://github.com/kamalgill/flask-appengine-template">Google AppEngine</a> or <a class="markup--anchor markup--p-anchor" href="https://devcenter.heroku.com/articles/getting-started-with-python" target="_blank" rel="noopener" data-href="https://devcenter.heroku.com/articles/getting-started-with-python">Heroku</a>, and for installation on your own server through <a class="markup--anchor markup--p-anchor" href="http://flask.pocoo.org/docs/0.12/deploying/mod_wsgi/" target="_blank" rel="noopener" data-href="http://flask.pocoo.org/docs/0.12/deploying/mod_wsgi/">Apache</a> or <a class="markup--anchor markup--p-anchor" href="http://flask.pocoo.org/docs/0.12/deploying/uwsgi/#configuring-nginx" target="_blank" rel="noopener" data-href="http://flask.pocoo.org/docs/0.12/deploying/uwsgi/#configuring-nginx">Nginx</a>.</p>

<p class="graf graf--p"><strong class="markup--strong markup--p-strong">Configuring public access to a dashboard</strong>
Every object created in Superset has a unique web address.
So it is easy to imagine that, by sharing the url, you automatically share the created dashboard or anything else.
This, in reality, is a wrong idea.
The Superset developers have created a very advanced access management system (ACL) that lets you define read, write, edit and delete rights at various levels.
To get familiar with these features, let's see how to set up anonymous viewing (that is, read-only and without needing authentication) of a dashboard created from our example dataset.</p>

<figure><img src="/assets/images/medium/d2d909d541632891.png" alt="defining read permissions for the created dashboard" /></figure>

<figure class="graf graf--figure"><img class="graf-image" src="https://cdn-images-1.medium.com/max/1067/1*IflV3iSzmVNhKSV3n4bN1g.png" data-image-id="1*IflV3iSzmVNhKSV3n4bN1g.png" data-width="511" data-height="461" />

<figcaption class="imageCaption">defining read permissions for the created dashboard</figcaption>

</figure>

<p class="graf graf--p">The operations are carried out from the <em class="markup--em markup--p-em">Security</em> menu.
In the specific case of public access, you need to go and change the permissions for the "public" role under the entry <a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/roles/list/" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/roles/list/"><em class="markup--em markup--p-em">List Roles</em></a> and, here, configure access to:
- the dashboard
<em class="markup--em markup--p-em">can dashboard on Superset</em>
- the database and the related tables that the dashboard uses in the form [databasename].[tablename]
<em class="markup--em markup--p-em">datasource access on [consip].[bandiegare2017](id:8)</em>
- the json generated by the queries that populate the dashboard slices
<em class="markup--em markup--p-em">can explore json on Superset
</em>At this point, by providing the unique address of the created dashboard, it will also be visible to an anonymous user.</p>

<p class="graf graf--p">The list of all Superset permissions is in the "<a class="markup--anchor markup--p-anchor" href="http://0.0.0.0:8088/permissions/list/" target="_blank" rel="noopener" data-href="http://0.0.0.0:8088/permissions/list/"><em class="markup--em markup--p-em">List Base Permissions</em></a>" menu. When you are in the tab where permissions are defined, it is enough to start typing the keywords (e.g. <em class="markup--em markup--p-em">access, explore, json, datasource, consip</em> ..) and all the possible combinations to choose from appear in the box.</p>

<p class="graf graf--p"><strong class="markup--strong markup--p-strong">The config.py file</strong>
The customisations are countless, especially considering that it is only at version 0.19, and that Superset is attracting the attention of more and more players (among the <a class="markup--anchor markup--p-anchor" href="https://github.com/apache/incubator-superset#who-uses-apache-superset-incubating" target="_blank" rel="noopener" data-href="https://github.com/apache/incubator-superset#who-uses-apache-superset-incubating">names of the organisations</a> that use it, one notices Zalando, Yahoo!, FBK and, obviously, AirBnB) its evolution will surely bring more and more improvements.
Meanwhile, anyone who needs to fine-tune some operations (e.g. using the platform in other languages, configuring the SMTP server, changing the configuration path, etc.) must move to the superset installation directory (e.g. <em class="markup--em markup--p-em">$HOME/superset</em>) and from there to the directory of the same name inside the libraries of the created python sub-installation (e.g. <em class="markup--em markup--p-em">$HOME/superset/lib/python2.7/site-packages/superset</em> ) and edit - with a text editor - the file <em class="markup--em markup--p-em">config.py</em>.</p>

<h3 class="graf graf--p"><strong class="markup--strong markup--p-strong">"quick&amp;dirty" summary</strong></h3>

<ul>
    <li class="graf graf--p"> <a class="markup--anchor markup--p-anchor" href="http://airbnb.io/projects/superset/" target="_blank" rel="noopener" data-href="http://airbnb.io/projects/superset/">Superset</a> is an open source product created by AirBnB to create data dashboards with charts that make use of D3 directly from the browser</li>
    <li class="graf graf--p">the <a class="markup--anchor markup--p-anchor" href="https://superset.incubator.apache.org/installation.html" target="_blank" rel="noopener" data-href="https://superset.incubator.apache.org/installation.html">installation</a> takes just a few steps</li>
    <li class="graf graf--p">Superset is able to handle various <a class="markup--anchor markup--p-anchor" href="https://github.com/apache/incubator-superset#database-support" target="_blank" rel="noopener" data-href="https://github.com/apache/incubator-superset#database-support">relational databases</a> as well as <a class="markup--anchor markup--p-anchor" href="http://druid.io" target="_blank" rel="noopener" data-href="http://druid.io">Druid</a></li>
    <li class="graf graf--p"> <a class="markup--anchor markup--p-anchor" href="https://csvkit.readthedocs.io/en/1.0.2/" target="_blank" rel="noopener" data-href="https://csvkit.readthedocs.io/en/1.0.2/">CSVKit</a> is an excellent tool for <a class="markup--anchor markup--p-anchor" href="https://csvkit.readthedocs.io/en/1.0.2/tutorial/3_power_tools.html#csvsql-and-sql2csv-ultimate-power" target="_blank" rel="noopener" data-href="https://csvkit.readthedocs.io/en/1.0.2/tutorial/3_power_tools.html#csvsql-and-sql2csv-ultimate-power">populating a table </a>of a relational database starting from a .csv file</li>
    <li class="graf graf--p">A table, in order to be used in Superset, must first be checked (in particular for the columns containing dates)</li>
    <li class="graf graf--p">Once a dashboard has been defined, if you want to make it public, you need to define access for the "<em class="markup--em markup--p-em">Public</em>" role, taking care with access to the table</li>
    <li class="graf graf--p">the service can be put into production according to the <a class="markup--anchor markup--p-anchor" href="http://flask.pocoo.org/docs/0.12/deploying/#deployment" target="_blank" rel="noopener" data-href="http://flask.pocoo.org/docs/0.12/deploying/#deployment">documentation</a> provided by <a class="markup--anchor markup--p-anchor" href="http://flask.pocoo.org/" target="_blank" rel="noopener" data-href="http://flask.pocoo.org/">Flask</a></li>
</ul>

<p><a href="https://medium.com/p/4e576fa42807">Original version on Medium</a></p>
