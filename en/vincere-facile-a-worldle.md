---
layout: post
lang: en
title: "Winning easily at Worldle"
date: "2022-02-17 22:07:09"
permalink: "/en/vincere-facile-a-worldle/"
translation_of: "/vincere-facile-a-worldle/"
ai_translated: true
original_url: "https://de.straba.us/vincere-facile-a-worldle/"
render_with_liquid: false
image: "/assets/images/medium/6036505530b5d8e6.png"
---

<!-- wp:paragraph -->
<p>WARNING: this post is like a spoiler for a series, so read at your own risk</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>if the last post provided a method for understanding how to identify, through a map, how to identify a nation starting from its administrative borders, this time I propose a not very clean solution where you do not even need to have basic notions of geography.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Let us start from this puzzle</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108647,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/6036505530b5d8e6.png" alt="" class="wp-image-108647"/><figcaption>the country to discover on Worldle on 17/02/2022</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>For many this is very easy because it is New Zealand - the country at the antipodes of Italy which, in the various interpretations, vaguely recalls the boot. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In any case, looking at a map of the world and possibly following the indications proposed in the post "<a href="https://de.straba.us/come-risolvo-worldle/">How I solve Worldle</a>" it is not that difficult.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>But what is the least elegant way, one that forces you not to look at a map?<br>Well ... the answer is by looking beyond what the site shows, that is, its source code.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>And, to tell the truth, you do not even need to go that far. Just move the mouse over the image to solve, press the right button and choose commands such as "Open image in new tab" or "Copy image link" to discover that the image alone can be reached at the address:</p>
<!-- /wp:paragraph -->

<!-- wp:code -->
<pre class="wp-block-code"><code>https:&#47;&#47;worldle.teuteuf.fr/images/countries/nz/vector.svg</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph -->
<p>looking at this string, the two keywords that help solve the problem are "countries" and "nz". In other words: "nz is the country code of New Zealand".</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>In fact, if in the address above, you replace "it" with "nz" you get this address</p>
<!-- /wp:paragraph -->

<!-- wp:code -->
<pre class="wp-block-code"><code>https:&#47;&#47;worldle.teuteuf.fr/images/countries/it/vector.svg</code></pre>
<!-- /wp:code -->

<!-- wp:paragraph -->
<p>... which, when you go and visit it, returns this image</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108648,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/917cf7913179445e.png" alt="" class="wp-image-108648"/><figcaption>it is the country code of Italy</figcaption></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p>since IT is the country code of Italy.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Therefore, how will I be able to solve - without knowing geography - the next puzzle?</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Simply by going to look up the relevant country code on a site like <a href="https://countrycode.org">countrycode.org</a></p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":108649,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full"><img src="/assets/images/medium/d692e507906de9ee.png" alt="" class="wp-image-108649"/></figure>
<!-- /wp:image -->

<!-- wp:paragraph -->
<p><br></p>
<!-- /wp:paragraph -->

<p><a href="https://medium.com/p/6ad027adab1f">Original version on Medium</a></p>
