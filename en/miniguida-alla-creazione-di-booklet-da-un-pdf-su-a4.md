---
layout: post
lang: en
title: "Mini-guide to creating a booklet from a PDF on A4"
date: "2009-06-09 18:12:05"
permalink: "/en/miniguida-alla-creazione-di-booklet-da-un-pdf-su-a4/"
translation_of: "/miniguida-alla-creazione-di-booklet-da-un-pdf-su-a4/"
ai_translated: true
original_url: "https://de.straba.us/miniguida-alla-creazione-di-booklet-da-un-pdf-su-a4/"
render_with_liquid: false
image: "http://de.straba.us/wp-content/uploads/2009/06/booklet1.png"
---

<p>
</p>
<br/><br/><br/><br/>
<strong>Intro</strong>
A booklet is a small book/pamphlet/leaflet the size of an A5 sheet (~half of A4).
You get them by folding one or more A4 sheets in the middle, along the longer side.
In this little guide I show how to turn a document written on one or more A4 sheets (what matters is that the number of pages is a multiple of 4) into a booklet.
The series of tools presented will do the first job; the second depends a lot on the printer and on how it handles double-sided printing

<img class="alignnone size-full wp-image-71" title="booklet" src="http://de.straba.us/wp-content/uploads/2009/06/booklet1.png" alt="booklet" width="452" height="527" />

<strong>For the laziest</strong>
The makers of the "BookletGenerator" software offer a free online service at this address <a href="http://bookletcreator.com/">http://bookletcreator.com/</a>
The service works splendidly: upload the file and it returns the booklet version.
The only doubt: but what happens to my PDF document once it is on the server?

<strong>Scripting with psutils</strong>
<a href="http://www.tardis.ed.ac.uk/~ajcd/psutils/">psutils</a> is a very old collection of command-line tools for manipulating PostScript that can solve our problem.
Among the tools, the good old psbook stands out: on its own it can already prepare the pages for our booklet, but you need to use other tools to make sure the pages are in the right sequence.
Here is a "magic" sequence to solve our problem

<code>psbook in_file.ps | psnup -2 | psresize | pstops '2:0,U1(21cm,29.7cm)' &gt; booklet.ps</code>

<em>in_file.ps</em> is the input PostScript file, while<em> booklet.ps</em> is the result.
<em>psbook</em> creates the booklet, <em>psnup</em> puts two pages per sheet, <em>psresize</em> resizes the pages to A4 and <em>pstops</em> takes care of ordering them on the page.
<code>ps2pdf booklet.ps  booklet.pdf</code> then, to get the PDF version of the booklet ready for printing

The real problem, perhaps, is having a file in PostScript format.
That is taken care of by the <em>pdf2ps</em> utility (use of <span style="text-decoration: underline;">convert</span> from the imagemagik package is <span style="text-decoration: underline;">strongly discouraged</span>).
Alternatively, it is enough to send the PDF document to "Print to file"

<strong>... and if I really cannot get the PostScript?</strong>
If there is really no way to create the PostScript, then you can use the <em>pdfbook</em> utility
It is a program written in C that however makes use of LateX, so without it it cannot work.
Few distributions make it available packaged, but compiling the program is not so complex as to drive a user with a minimum of experience crazy.
Just download the sources from the site <a href="http://www.ctan.org/tex-archive/support/pdfbook/">http://www.ctan.org/tex-archive/support/pdfbook/</a> and compile using gcc (clearly, if it is not on the computer, there is little you can do).
Here is the sequence of commands for the laziest.
<code>
wget http://www.ctan.org/get/support/pdfbook.zip
unzip pdfbook.zip 
cc -o pdfbook pdfbook.c
sudo cp pdfbook /usr/bin
</code>
Then, taking <em>in_file.pdf</em> as the input PDF and <em>booklet.pdf</em> as the result, the command to run boils down to 
<code>pdfbook -2 in_file.pdf booklet.pdf</code>

<strong>Finally ... OpenOffice</strong>
An OpenOffice document can be printed as a booklet by following these commands:
<code>File -> Print -> Properties</code>
Change the sheet from <em>Portrait</em> to <em>Landscape</em>, press <code>Ok</code>
Press <code>Extra</code>, choose the <em>Brochure</em> entry, confirm with an <code>Ok</code> and send it to print

Some reading suggestions
<ul>
	<li>Standard on paper sheet sizes http://it.wikipedia.org/wiki/ISO_216</li>
	<li>Appunti di informatica libera: guide to psutils http://a2.pluto.it/a2273.htm</li>
</ul>
