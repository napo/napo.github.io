---
layout: post
lang: en
title: "Regione Abruzzo and Open Data: a bit of confusion about concepts"
date: "2015-08-11 10:29:55"
permalink: "/en/regione-abruzzo-e-open-data-un-po-di-confusione-di-concetti/"
translation_of: "/regione-abruzzo-e-open-data-un-po-di-confusione-di-concetti/"
ai_translated: true
original_url: "https://de.straba.us/regione-abruzzo-e-open-data-un-po-di-confusione-di-concetti/"
render_with_liquid: false
image: "http://de.straba.us/wp-content/uploads/2015/08/licenze_regione_abruzzo.png"
---

If at the supermarket I ask for cooked ham and they wrap up mortadella for me (or vice versa), I am certainly not happy. The shop assistant might even have the nerve to say "<em>Come on! What difference does it make! They are both good, with a few small differences</em>".
Nobody doubts that, but definitions are always important.
The buzzword "open data" has been around for a long time now, a very long time, and many actions have been taken in recent years, and yet, despite everything, there are still those who confuse mortadella with cooked ham.
The confused party this time is the <a href="http://opendata.regione.abruzzo.it/">open data portal of Regione Abruzzo</a> where, in the <a href="http://opendata.regione.abruzzo.it/content/normativa-di-riferimento">"Normativa di riferimento"</a> section, it presents a history of the regulations that have driven open data in Italy.
Among these is also the CAD (Digital Administration Code), where, in <a href="http://www.agid.gov.it/cad/analisi-comparativa-soluzioni">article 68</a>, paragraph 3b1, it says

<blockquote>[...]
b) open-type data, data that present the following characteristics:
1) are available under the terms of a licence that allows their use by anyone, including for <strong>commercial</strong> purposes, in disaggregated format;
[...]</blockquote>

In fact, that <i>for <strong>commercial</strong> purposes</i> has always ruled out licences such as cc-by-nc (nc = non-commercial).
<a href="http://opendata.regione.abruzzo.it/catalog/"><img class="  wp-image-99915 alignright" src="http://de.straba.us/wp-content/uploads/2015/08/licenze_regione_abruzzo.png" alt="licenze_regione_abruzzo" width="254" height="237" /></a>

Yet the catalogue of the Regione Abruzzo open data portal seems to strongly support this licence.

To sum up, of the current 157 available datasets there are:

<ul>
    <li>100 datasets released under a CC-BY-NC licence</li>
    <li>47 datasets released under a CC-BY licence</li>
    <li>9 datasets released under an IODL 2.0 licence</li>
    <li>1 dataset with no licence</li>
</ul>

Considering that IODL 2.0 is an attribution licence equivalent to CC-BY, and that if the licence is not defined, under article 52 of the CAD the dataset is to be considered open data (and, according to the AgID guidelines, under a CC-BY 4.0 licence), the result is that <strong>64% of the datasets</strong> exposed by the <strong>Regione Abruzzo</strong> open data portal <strong>are NOT open data</strong>.

<img class="  wp-image-99917 aligncenter" src="http://de.straba.us/wp-content/uploads/2015/08/distribuzione_licenze_portale_opendata_abruzzo.png" alt="distribuzione_licenze_portale_opendata_abruzzo" width="512" height="434" />

Looking at the details, these 100 datasets, all of a territorial type (geodata):
range from <a href="http://opendata.regione.abruzzo.it/tema/istituzione?page">school buildings</a>, with all the information about their safety, to <a href="http://opendata.regione.abruzzo.it/content/piano-di-volo-2011-regione-abruzzo">aerial photos</a> (and even with some <a href="http://opendata.regione.abruzzo.it/content/dbtr-regione-abruzzo-scala-125000-edizione-2007-formato-ecw">datasets in a proprietary format</a>).

It really is a great shame because many of those datasets are of strong reuse interest (first and foremost in OpenStreetMap), but they greatly restrict the scenarios.

#fail

Thanks to <a href="https://twitter.com/__sabas">Stefano Sabatini</a> for reporting this.
