---
layout: post
lang: en
title: "OpenStreetMap conquers the Istituto Geografico Militare too"
date: "2022-09-21 15:46:37"
permalink: "/en/openstreetmap-conquista-anche-listituto-geografico-militare/"
translation_of: "/openstreetmap-conquista-anche-listituto-geografico-militare/"
ai_translated: true
original_url: "https://de.straba.us/openstreetmap-conquista-anche-listituto-geografico-militare/"
render_with_liquid: false
image: "/assets/images/medium/c4ee16ae63989f29.png"
---

<!-- wp:paragraph -->
<p>The crowbar that over this last decade has made it possible to talk to public administrations about releasing data has been the European PSI directive - Public Sector Information.<br>Born in 2003 and implemented in 2008, it put the public information sector at the centre, bringing it to attention as a common good from whose reuse anyone can benefit.<br>Over the years it then underwent several changes until it became, in 2019, the Open Data directive, or rather the directive "<a rel="noreferrer noopener" href="https://eur-lex.europa.eu/legal-content/IT/TXT/HTML/?uri=CELEX:32019L1024&amp;from=EN" target="_blank">on open data and the re-use of public sector information</a>", going so far as to propose, in an annex, the list of HVDs (<a href="https://digital-strategy.ec.europa.eu/en/policies/legislation-open-data">high value datasets</a>): the high-value datasets that every member state must commit to releasing.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The implementation of this directive in Italy identified a series of actors who must take care of releasing these high-value data.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>For geospatial data, the <a rel="noreferrer noopener" href="https://docs.italia.it/AgID/documenti-in-consultazione/lg-opendata-docs/it/bozza/principi-generali/serie-di-dati-di-elevato-valore.html#il-ruolo-dellistituto-geografico-militare-igm" target="_blank">role was identified in the IGM</a> (<a rel="noreferrer noopener" href="https://www.igmi.org/" target="_blank">Istituto Geografico Militare</a>). For many - myself first of all - this choice raised a bit of perplexity, in that, because of the somewhat special nature of the institute itself (to be clear, the "M" in the acronym), it has always been able to dribble around some national constraints.<br>Instead, to great amazement, since 20 September 2022 it has been possible to download as open data a first version of the <a rel="noreferrer noopener" href="https://www.igmi.org/it/dbsn-database-di-sintesi-nazionale" target="_blank">DBSN - National Synthesis Database</a>.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108729,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/c4ee16ae63989f29.png" alt="" class="wp-image-108729"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>It is an archive divided by regions and provinces (at the moment the data for Basilicata, Calabria, Molise and Puglia are present) which present 9 <a rel="noreferrer noopener" href="https://www.igmi.org/boaga_caloger_api4242_rosbind/dbsn/dbsn_specs_redux.html" target="_blank">themes</a>:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>Roads, mobility and transport</li><li>Buildings and human-made features</li><li>Hydrography</li><li>Orography</li><li>Vegetation</li><li>Utility networks</li><li>Significant places and cartographic lettering</li><li>Administrative areas</li><li>Areas of pertinence</li></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>The scale is 1:25,000 and the <a rel="noreferrer noopener" href="https://www.igmi.org/boaga_caloger_api4242_rosbind/dbsn/dbsn_specs_all.html" target="_blank">documentation</a> for interpreting them is rich too.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>It leaves one a little surprised that one has to <a rel="noreferrer noopener" href="https://www.igmi.org/it/dbsn-database-di-sintesi-nazionale/raccolta-richiesta-di-download/++add++planetek.igm_types.consenso_informato" target="_blank">register</a> and that the data are released in a format that is not exactly open (.gdb = ESRI File Geodatabase), even though it is supported by the <a rel="noreferrer noopener" href="https://gdal.org/drivers/vector/openfilegdb.html" target="_blank">GDAL library</a> and consequently by QGIS and other software that rely on it.</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108728,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/ba4d13e7eb5fa43f.png" alt="" class="wp-image-108728"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>The matter can be justified by reasoning about what the infrastructure with which IGM distributes - and has always distributed - its data may be.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Let us get, however, to the most interesting question of all: the licence chosen in releasing the data is the <a href="https://it.okfn.org/odbl/index.html" target="_blank" rel="noreferrer noopener">ODbL</a></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108730,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/09726ee048ad9ef9.png" alt="" class="wp-image-108730"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>In the long and endless list of licences used in open data, this licence is known for being the one adopted by OpenStreetMap and it has a particularity for which, in the case of open government data (= public administration data), it is not recommended: that of obliging one to use the same licence and to keep the database open (but not its derived products) - in technical jargon this is called "share alike" (= sharing in the same way).<br>This is a constraint that means that any aggregation of data to the original database - if significant - has the consequence that it must always be released as open data.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>It therefore becomes a constraint to be resolved for those who, among their services and products, also offer data.<br>The scenarios in which this licence finds its greatest success are mainly two:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>1 - Defending the products created by communities<br>and this is exactly the case of OpenStreetMap, where, in the creation of the collaborative georeferenced database that it develops, the constraint becomes an obligation to participate in the project, with interesting scenarios (at the present time there are large players such as Meta/Facebook, Apple and Microsoft that participate in its development - recommended reading "<a href="https://www.openstreetmap.org/user/Jennings%20Anderson/diary/396271" target="_blank" rel="noreferrer noopener">A 2021 Update on Paid Editing in OpenStreetMap</a>")</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>2 - Offering products under dual licensing<br>here we are looking at a business model whereby a company lets the data of which it is the supplier be used by anyone and instead proposes a change of licence to those who find themselves needing not to be able to respect the constraints</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>What may instead seem strange is that the AgID Guidelines in the "<a rel="noreferrer noopener" href="https://docs.italia.it/italia/daf/lg-patrimonio-pubblico/it/stabile/licenzecosti.html" target="_blank">Licences</a>" section of the chapter "<a rel="noreferrer noopener" href="https://docs.italia.it/italia/daf/lg-patrimonio-pubblico/it/stabile/licenzecosti.html#" target="_blank">Legal aspects and costs"</a> advise against - also on the basis of the European Commission's requests - using "share alike" type licences and instead favour CC-BY (a licence with only the attribution constraint). See the note in <a rel="noreferrer noopener" href="https://docs.italia.it/italia/daf/lg-patrimonio-pubblico/it/stabile/licenzecosti.html" target="_blank">this section.</a></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The question to ask is therefore: "Why did IGM choose ODbL?".<br>Even though the correct answer can only come to us from those who made this choice, in reading the description of the National Synthesis Database, some very important information can be found.</p>
<!-- /wp:paragraph -->

<!-- wp:quote -->
<blockquote class="wp-block-quote"><p><em>To create the DBSN, with the aim of processing ever more complete and up-to-date data, reference was made mainly to regional geotopographic data as the primary source of information. In the initial phase of the project, the data were collected in their most up-to-date version and a structural transformation was carried out to make them homogeneous at national level, maintaining the original level of detail. Subsequently, integration was carried out with data from national public bodies, for example the cadastral maps of the Agenzia delle Entrate, Istat data, data from other Ministries, also considering other information available on the web such as OpenStreetMap (OSM) data. </em><br></p><cite>from https://www.igmi.org/it/dbsn-database-di-sintesi-nazionale</cite></blockquote>
<!-- /wp:quote -->

<!-- wp:paragraph -->
<p>in particular the phrase "also considering other information available on the web such as OpenStreetMap (OSM) data" makes it clear that the database contains data coming from OpenStreetMap and therefore the <strong>ODbL</strong> becomes <strong>an obligatory choice</strong> because of the "share alike" constraint.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The text with which IGM presents DBSN, however, leads to even more interesting reflections: </p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true} -->
<ol><li><strong>A very important public administration recognises the value of OpenStreetMap</strong><br>it is evident that IGM interprets in a more than correct way the role of fundamental actor in the creation of a high-value dataset (as desired by the European Commission), perfectly respecting its mandate and highlighting what its skills are.<br>IGM creates a database of very high value that takes the best of what the Italian public administration offers (= the Regions, the national public bodies, the Agenzia delle Entrate / Cadastre, ISTAT and other ministries), doing a non-trivial job of integration and harmonisation that had never been seen until now (famous is the case of ISTAT which, in the experimental research for the <a rel="noreferrer noopener" href="https://www.istat.it/it/archivio/257382" target="_blank">calculation of indicators for road accidents on the Italian road network, used OpenStreetMap</a> because of the lack of a complete national dataset of Italian roads) and also integrating an important heritage of data such as that of OpenStreetMap, created by the citizens themselves.</li><li><strong>OpenStreetMap data are potentially made available again in a virtuous circle</strong><br>OpenStreetMap has for years now been a source of innovation and of the creation of incredible applications that generate a very long supply chain (to the point that many do not even realise they are using it). The community collects data daily and keeps the map up to date. This operation is done in the most disparate ways: collection on site with a GPS, modification of existing data, tracing from aerial photos for which permissions are granted, ... and from the inclusion of data for which one has permission to import.<br>This last step is often tedious and requires a lot of time <a rel="noreferrer noopener" href="https://wiki.openstreetmap.org/wiki/Import/Guidelines" target="_blank">because of the import rules</a>, which see - rightly - a compatible licence as the first constraint.<br>A problem that, in this case, does not arise and that can therefore facilitate this operation.<br>What therefore happens is that the database created by IGM becomes an authoritative source of strong interest that improves the OpenStreetMap database and which, because IGM itself looks to OpenStreetMap in its updating work, has the potential to be returned with further improvements, thus creating a virtuous circle that has great potential</li><li><strong>How will violations be managed? </strong><br>Despite open data having been talked about for over 10 years and the question of licences always being at the centre of attention of the niche of those who deal with it, there still persist situations in which the common thought is "if the data are online, and what is more they belong to a public administration, then I have no problems reusing them".<br>Even though, in many respects, the concept is correct, unfortunately many people underestimate licences and commit various violations.<br>A CC-BY licence asks, very "banally", to cite the source, and yet it often happens that this is forgotten or that, indeed, it becomes a laborious matter to understand how to report it or when it is the result of a sum of different sources (see the section "<a rel="noreferrer noopener" href="https://docs.italia.it/AgID/documenti-in-consultazione/lg-opendata-docs/it/bozza/aspetti-legali-e-di-costo/licenze-e-condizioni-di-riutilizzo.html" target="_blank">Reference is made, by way of example</a>" in the chapter "<a rel="noreferrer noopener" href="https://docs.italia.it/AgID/documenti-in-consultazione/lg-opendata-docs/it/bozza/aspetti-legali-e-di-costo/" target="_blank">licences and conditions of reuse"</a> of the AgID guidelines on open data).<br>OpenStreetMap already suffers a lot from violations in the reuse of the main map, where one is banally asked to cite the source, but then it happens that this is not done (see the list of <a rel="noreferrer noopener" href="https://github.com/osmItalia/Segnalazioni-Mancata-attribuzione-OSM/issues" target="_blank">missing attributions </a>that Wikimedia Italia takes charge of managing) and the question of the ODbL is often even more laborious to understand.<br>Trying to simplify, one must first distinguish between products and databases.<br>Let us take a map as an example: <br>this is a product derived from the data, so the constraint that the ODbL imposes is to cite the source.<br>If, however, some place names then have the wrong name or are positioned in the wrong place or are missing, one needs to go and modify the source data, with the consequence that a new dataset will be created and this, if made public, will have to use the ODbL again.<br>Up to here everything appears simple, even though then even more complex mechanisms arrive, such as generating data from tracing a map generated in turn from OpenStreetMap, and here many jurists say that one is recreating the OpenStreetMap database and, therefore, the new dataset will have to be under ODbL.<br>There are then very many cases in the "grey" zone where the OpenStreetMap Foundation is giving solutions. I recommend reading this old article "<a rel="noreferrer noopener" href="https://web.archive.org/web/20150123004813/https://www.openstreetmap.it/2014/08/ai-confini-della-licenza" target="_blank">At the boundaries of the licence"</a> to get some idea.<br>Now the question to ask is: <br>Will IGM have to manage potential violations of the licence? Will there be users of the data who understand the meaning of the ODbL?</li></ol>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>This we will discover over time; at the moment it is important to celebrate, to celebrate this action and to look at this operation with the eyes of innovation, which sees prejudices being called into question, aligning with the times and creating a common good for which a strong need is felt.<br>Of course ... now we are waiting to see ANNCSU opened too - the National Archive of house numbers of urban streets.<br>In this operation IGM has taken an action that is anything but trivial: strong in its position, it took all the sources of databases released under licences differing from one another (between versions of the same licence, non-commercial constraints, share-alike constraints and more) to create a new homogeneous, verified and high-quality database, converging into a single licence.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>What has been done is not at all trivial and we are rooting for this to continue not only with coverage of all of Italy but also with continuous updates.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/bfcb889c8a48">Original version on Medium</a></p>
