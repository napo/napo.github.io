---
layout: post
lang: en
title: "Adding a watermark to PDF pages"
date: "2021-08-31 16:24:35"
permalink: "/en/aggiungere-la-firma-in-jpg-alle-pagine-pdf/"
translation_of: "/aggiungere-la-firma-in-jpg-alle-pagine-pdf/"
ai_translated: true
original_url: "https://de.straba.us/aggiungere-la-firma-in-jpg-alle-pagine-pdf/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2021/08/Selection_185.png"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2021/08/Selection_185.png" alt="Adding a watermark to PDF pages" /></figure>

<!-- wp:paragraph -->
<p>The PDF with the contract arrives and they ask me to sign it.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I point out that I have a digital signature and that I can therefore create a PDF with a signature (<a href="https://www.bucap.it/news/approfondimenti-tematici/firma-digitale/firma-pades.htm">PAdES</a>), but they inform me that they want me to show that I have read every page and have put my signature on it.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>The PDF is nothing other than a long table of items that are part of the purchase and that, quite rightly, I am asked to check one by one.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I read, I check and I get my signature ready but ... the supplier wants there to be the image declaring that I have read every page.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>So I decide to do the operation with a bash script, <a href="https://www.pdflabs.com/tools/pdftk-the-pdf-toolkit/">pdftk</a> and <a href="https://imagemagick.org/index.php">imagemagik</a>, following these steps</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>there are 15 pages and so with pdftk I extract one page at a time</li><li>convert does not want to let me convert the pdf into jpg, so I first go through the ppm format, taking one page at a time</li><li>I create a directory where I will put the files created with the signature (signed)</li><li>through imagemagik I insert at the bottom right an image (in this case my signature in png with a transparent background) on every single page</li><li>I join all the files into a single file (documento_firmato.pdf) which I will then instead sign with a digital signature</li></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>Here is the script</p>
<!-- /wp:paragraph -->

<!-- wp:enlighter/codeblock {"language":"shell"} -->
<pre class="EnlighterJSRAW" data-enlighter-language="shell" data-enlighter-theme="" data-enlighter-highlight="" data-enlighter-linenumbers="" data-enlighter-lineoffset="" data-enlighter-title="" data-enlighter-group="">for i in `seq 1 15`; 
do 
 pdftk documento.pdf cat "$i" output "$i.pdf"; 
done

for i in `seq 1 15`; 
do 
  pdftoppm $i.pdf &amp;gt; $i.ppm; 
done

mkdir signed

for i in `seq 1 15`; 
do 
  convert "$i.ppm" ~/Documents/me/firma.png -density 600 -quality 100  -gravity southeast -geometry +20+20 -composite signed/"$i"_signed.jpg; 
done

pdftk signed/*.pdf cat output documento_firmato.pdf</pre>
<!-- /wp:enlighter/codeblock -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->
