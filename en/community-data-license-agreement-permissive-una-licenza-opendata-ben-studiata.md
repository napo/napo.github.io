---
layout: post
lang: en
title: "Community Data License Agreement - Permissive: a well-designed open data licence"
date: "2018-08-22 00:02:16"
permalink: "/en/community-data-license-agreement-permissive-una-licenza-opendata-ben-studiata/"
translation_of: "/community-data-license-agreement-permissive-una-licenza-opendata-ben-studiata/"
ai_translated: true
original_url: "https://de.straba.us/community-data-license-agreement-permissive-una-licenza-opendata-ben-studiata/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2018/08/cdla_logo-1.png"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2018/08/cdla_logo-1.png" alt="Community Data License Agreement - Permissive: a well-designed open data licence" /></figure>

From a <a href="https://whosonfirst.org/blog/2018/08/21/license-change/">post</a> on the blog of the open source project <a href="https://whosonfirst.org/">Who's On First</a> I only learn today about the project<a href="https://cdla.io/"> CDLA - Community Data License Agreement</a> of the <a href="https://www.linuxfoundation.org/projects/">Linux Foundation</a> <a href="https://www.linuxfoundation.org/press-release/2017/10/linux-foundation-debuts-community-data-license-agreement/">born in October 2017.</a>

&nbsp;

<img class="size-medium wp-image-108055 aligncenter" src="/assets/images/medium/89f32727c696e802.png" alt="" width="300" height="59" />

&nbsp;

CDLA presents itself as a collaborative licensing project to enable access to, sharing and use of open data among individuals and organisations.

&nbsp;

<h3>Creative Commons vs Open Data Commons</h3>

Put like that it sounds like something already seen in projects such as <a href="http://creativecommons.org">Creative Commons</a> or <a href="https://opendatacommons.org/">Open Data Commons</a>; in reality the project aims to offer a much more pragmatic solution, closer to the real use of data.
Open Data Commons was born to overcome the limit of the sui generis right (= the right over databases), which is not present in Creative Commons, and it had its success with the adoption, by the <a href="http://www.openstreetmap.org">OpenStreetMap</a> project, of the <a href="https://it.okfn.org/odbl/">ODbL</a> licence.
ODbL has proved to be an interesting licence in the copyleft world, in that it introduces a concept not yet applied to data: a dataset released under ODbL can be used for any purpose, with the obligation, however, to give back all modifications under the same terms of the licence and to cite the source in derivative products. Put <a href="https://www.openstreetmap.org/copyright">in the specific case of OpenStreetMap:</a> modifications to the data must always be accessible to anyone and never closed, while the creation of maps can use any type of licence, provided it cites the source with the wording "© OpenStreetMap contributors".

One that offers a good compromise between the obligation to keep the database always op<a href="https://blog.openstreetmap.org/2017/03/17/use-of-cc-by-data/#"><img class="alignright wp-image-108045 size-medium" src="/assets/images/medium/2e25ca906ab2798d.png" alt="" width="300" height="161" /></a>en and its reuse.
In the meantime the Creative Commons licences, used more and more often for data too, from version 4.0 have inserted references to the sui generis right and have satisfied the many who loudly asked to be able to use the CC-BY licence (the one with the sole constraint of attribution) on data, becoming, at least for Italy, the most widely used open data licence.

On the other hand, the evolutions of Creative Commons have not kept pace with ODbL (which in fact has stayed there, standing still), even going so far as to create an <a href="https://blog.openstreetmap.org/2017/03/17/use-of-cc-by-data/">incompatibility</a> between the two, thus creating a step backwards for which, now, it is necessary to ask permission to import data ...

<h3>CDLA: pragmatic licences for data reuse</h3>

The premises of CDLA arise instead from a purely pragmatic discussion of the need to reuse data, and the fact that it is the Linux Foundation that takes it on is very emblematic.
CDLA in fact presents itself by saying
open source software communities have demonstrated the power of open collaboration by creating the most important software resources in the world.
There are also communities seeking to collaboratively build databases that can be shared and developed in a model very similar to that of software.
For example, machine learning and artificial intelligence systems that need a large amount of training data.
Governments are also looking for solutions to establish data sharing between the public and private sectors.

The project immediately highlights the need to have data licences capable of replicating what software licences are, clear about the fact that intellectual property in these cases is very different precisely because of the object being dealt with (= software development versus the creation/distribution of data).

Community Data License Agreement therefore proposes two solutions to mirror what are the constraints of the two macro-categories of software licences: permissive licences (e.g. apache) and copyleft ones (e.g. gpl), creating respectively <a href="https://www.cdla.io/permissive-1-0/">CDLA-Permissive</a> and <a href="https://www.cdla.io/sharing-1-0/">CDLA-Sharing</a>

<h3>the definitions present in the texts of the CDLA licences</h3>

<a href="https://cdla.io/permissive-1-0/"><img class="alignleft size-medium wp-image-108046" src="/assets/images/medium/667c42af278a8318.png" alt="" width="300" height="243" /></a>Licences usually begin by creating the definition of the terms needed to specify who releases the data, who is going to reuse it and all the cases of how to reuse it.
Well, in the various "hows" we find words such as "<em>Add</em>", "<em>Computational Use"</em>, "<em>Enhanced</em> <em>Data</em>", "<em>Modify</em>", "<em>Publish</em>","<em>Receive</em>", "Results" ... all "actions" that anyone who finds themselves handling data (in particular data scientists) performs in the continuous transformations, integrations and distributions in their work.
Together with these it is also worth citing two other definitions: that of "<em>data</em>" where it is specified <em>"information (including copyright information, such as images or text), collective or individual, created or collected by a data provider or by an entity acting on its behalf [...]"</em> and that of<em> "sui generis database right"</em> with the precise reference to the European directive that introduced it.
This need to introduce these definitions makes it clear, right from the start, that the licence is well designed and centred on the real reuse of data, avoiding the creation of unnecessary discussions and complex legal problems.

<h3>The case of CDLA Permissive</h3>

WOF - Who's On First is a project that provides a gazetteer of geographical places that can be queried via API.
The project was born from an idea of the startup Mapzen and proposed itself from the beginning on releasing data in CC0, then to evaluate releasing it in CC-BY because of the continuous integration between different data sources.
With the <a href="https://web.archive.org/web/20180102171848/https://mapzen.com/blog/shutdown/">closure of Mapzen</a>, WOF found in the Linux Foundation the sponsor to continue the activity and, from there, they received the proposal to evaluate the move from CC-BY to CDLA Permissive.
The considerations that the WOF team makes are reported in the blog post "<a href="https://whosonfirst.org/blog/2018/08/21/license-change/">Proposed change to the Who's On First data license</a>" and are based mainly on the <a href="https://cdla.io/faq/">FAQ</a> of the CDLA project.
Reading it convinces me immediately for its pragmatism in balancing attribution issues with those of reuse precisely in the data field.
Here is a summary of the considerations in this regard:

<ul>
    <li>CDLA is a licence based on the attribution constraint that satisfies the obligations towards our data sources.</li>
    <li>CDLA covers databases as a whole and individual record, while CC-BY is not optimised for data or databases.</li>
    <li>CDLA unequivocally covers the rights to use and publish data in a permissive way.</li>
    <li>CDLA establishes that "enhanced data" (data enhanced) are not considered a common authorship. This clearly means that mixing data with data that make use of other licences is guaranteed, and it encourages a wider circulation of the data distributed with this licence, avoiding the discussion about collective or derivative databases.</li>
    <li>CDLA explicitly distinguishes between data provided with the CDLA licence, and the "results" obtained by processing or analysing such data, without imposing obligations or restrictions on the results. This establishes beyond any doubt that the use of Who's On First (or similar) in geocoding applications does not pollute the geocoding results.</li>
</ul>

Datasets released with this licence, which offers these reuse terms, allow reuse by anyone (even large institutions and companies), eliminating a great many uncertainties.

<h3>Conclusions</h3>

The Who's On First blog post concludes by saying "it is true that we are now part of the Linux Foundation and that this licence is the one they have set as the default for releasing datasets, but it is also true that we are not obliged to change licences, even if these terms convince us a great deal that this is the way to follow".

And personally I too, after all these years of discussions between choosing a creative commons licence (cc-by) or an Italian one (iodl 2.0) or the continuous discussion about the legal validity of cc0, really believe that this case is by far the most interesting, if only because, finally, we are faced with a data licence text designed precisely for all the actions of reusing data.
I believe in it.

<p><a href="https://medium.com/p/140dacc83cf8">Original version on Medium</a></p>

<figure><img src="/assets/images/medium/f74d4ae0d7b62b55.png" alt="" /></figure>
