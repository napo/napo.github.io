---
layout: post
lang: en
title: "LongoMatch - the digital coach review"
date: "2010-11-29 18:26:39"
permalink: "/en/longomatch-the-digital-coach/"
translation_of: "/longomatch-the-digital-coach/"
ai_translated: true
original_url: "https://de.straba.us/longomatch-the-digital-coach/"
render_with_liquid: false
image: "/assets/images/wordpress/2010/11/longomatch_logo.jpg"
---

<h2>What is it?</h2>
LongoMatch, as its own slogan says "The digital coach", is software designed for sports analysis, useful to coaches of any sport but also to television commentators and to anyone, more generally, who needs to extract fragments from a video to then associate them with people/things represented in it.
The program can be found at this address <a href="http://longomatch.ylatuya.es/">http://longomatch.ylatuya.es/</a> and is developed in C# through the <a href="http://www.mono-project.com/Main_Page">mono</a> platform and other cross-platform support libraries.
Thanks to this choice, LongoMatch is able to run on GNU/Linux, Windows and MacOSX (for the latter the download is not however available).
<img src="/assets/images/wordpress/2010/11/longomatch_logo.jpg" alt="" title="longomatch_logo" width="400" height="132" class="alignright size-full wp-image-456" /> It is free/open source software, distributed with a <a href="http://it.wikipedia.org/wiki/GPL">GPL</a> licence, so anyone can study it, modify it, redistribute it and expand it (always however respecting the constraints of citing the author, giving back the modifications and not closing the software).
Therefore if something is missing, and one has the skills, one just needs to step forward :)

<h2>the story</h2>
The creator of the program is the Spaniard <a href="http://es.linkedin.com/in/andonimorales">Andoni Morales</a> who, in addition to being a free software developer at <a href="http://www.flumotion.net/">Flumotion</a> (a company expert in the development of streaming systems) also has a past as a professional field hockey player (third at the under21 world championships with the Spanish national team).
Combining the two passions, in the academic year 2007/2008 (faculty of engineering of the "la Sapienza" university of Rome), Morales graduated with a thesis entitled "<a href="https://forja.rediris.es/docman/view.php/96/852/tesi.pdf">LongoMatch: a sports video analysis tool based on Free Software</a>".
The world of field hockey immediately became the "test laboratory" so much so as to have been adopted by the A1 teams of Roma and Lazio and by some Spanish teams (often as an alternative to proprietary products such as <a href="http://www.nacsport.com/">http://www.nacsport.com/</a>).
Interest then expanded elsewhere thus stimulating Andoni to carry forward its development.
Anyone who finds errors or wants to suggest new functions can do so through the forum <a href="http://longomatch.ylatuya.es/forum/index.php">http://longomatch.ylatuya.es/forum/index.php</a>.
<h2>How it is used</h2>
The functioning of LongoMatch is very simple: during the viewing of a video source (live or a recorded film), the user does not have to do anything other than press buttons present on the screen (or use a key combination) to thus catalogue pieces of film.

<img src="/assets/images/wordpress/2010/11/longomatch-300x236.png" alt="" title="longomatch" width="300" height="236" class="alignleft size-medium wp-image-467" />

Let us take as an example the case of a volleyball match. The interest is to be able to extract, from the video, all the sequences in which a player has performed a serve, or a reception, or a set, or an attack, or a block or a defence etc... or to identify particular situations on the schemes applied in certain moments of the match (example position of the setter in the reception situation ... p1, p2 ... p6).
The LongoMatch user does nothing other than load the video, create these categories of actions to want to annotate and start viewing. At that point, every time the actions of interest are seen on video, one will do nothing other than press the relative button or the set key combination.
From time to time the chosen video snippets (the clips) will end up under the appropriate category.

The user will then be able, at any moment, to select the category and watch the various clips contained in it and associate notes with it.
<img src="/assets/images/wordpress/2010/11/aggiungi_lista_azioni-150x150.jpg" alt="" title="aggiungi_lista_azioni" width="150" height="150" class="alignleft size-thumbnail wp-image-461" />
In the "review" of the clips the user will then be able to associate the relative video with the players present in the images.
Thanks to this function it will therefore be possible to view the various clips by "browsing" them by player.
Further tags can then also be added (e.g. "parallel", "down the line", "error"...).
Using then the "ListaAzioniGioco" function (playlist) it is also possible to export a sequence of actions into a single video.
<img src="/assets/images/wordpress/2010/11/salva_lista_azioni-150x150.jpg" alt="" title="salva_lista_azioni" width="150" height="150" class="alignleft size-thumbnail wp-image-463" />
In addition, at any moment, it is possible to freeze the video and, on the chosen image, use a drawing function with which to highlight technical and tactical problems through arrows, circles, lines, crosses with dashes and different colours.
<img src="/assets/images/wordpress/2010/11/lavagna_longomatch-300x225.png" alt="" title="lavagna_longomatch" width="300" height="225" class="alignleft size-medium wp-image-459" />
 The created image can then be exported to a file or inserted into the videoclip (the effect that will be obtained during viewing will be that of freezing on the drawing until a key is pressed).
This function is very useful not only for tactics but also in teaching techniques: the coach can propose a series of training exercises, to analyse at a later moment and give back to individual athletes with the details necessary to make them better understand which movements were done correctly and what and how to correct.
<img src="/assets/images/wordpress/2010/11/export_csv1.jpg" alt="" title="export_csv" width="180" height="80" class="alignright size-full wp-image-484" />
For statistics enthusiasts then the software is also able to export the project (= what has been recorded up to that moment) in CSV format (comma separated value).
Importing this file into a spreadsheet (e.g. Microsoft Excel or OpenCalc) one will obtain a table with the collected data complete with acquisition times and duration, from there to arriving at processing some calculations (e.g. points/errors, positivity percentages etc...) the step is short.<img src="/assets/images/wordpress/2010/11/longomatch2-300x244.png" alt="" title="longomatch - clip duration" width="300" height="244" class="alignright size-medium wp-image-487" />
If it is necessary to adjust the duration of individual videoclips it is sufficient to go into analysis mode and from there access a grid from which to modify the duration of the viewing times of each single video.
The management system of the categories of events to record is very simple and functional.
Through the relative manager it is possible to: define the name of the category, associate a colour with it, decide its duration in seconds before and after having used the command (e.g. the two seconds before and the two seconds after the attack action, with the result of having a 4-second video) and define a key combination.
The key combination (shortcut key) is made by pressing one of the ALT or SHIFT keys followed by a second key (e.g. "ALT a" to associate pressing this combination with the "attack" category), if instead the CTRL key is used, one obtains that it will be necessary to press only the associated key.
Example: if the shortcut key "CTRL b" is created to define the "serve" category, during viewing of the video it will be sufficient to press the "b" key to extract that videoclip.
The player manager allows entering personal data, height, weight, jersey number, role and photograph; with the consequence that in the area dedicated to teams each videoclip can appear under the player's name and relative photo.
<a href="http://longomatch.ylatuya.es/screenshots.php"><img src="/assets/images/wordpress/2010/11/foto_giocatori-150x150.png" alt="" title="foto_giocatori" width="150" height="150" class="alignleft size-thumbnail wp-image-494" /></a> The project (but also the list of players and categories) is exportable, therefore it is possible to exchange one's study (with the video distributed however separately) also to others.
There is then no lack of possibilities to increase/decrease the speed of the video and to view it in the opposite direction.

The final advice is to use this software, publicise it and contribute to its development also simply by reporting problems or ideas for its evolution.
It is free software, therefore a common good that will only be able to improve if an interested community is created.




<object width="480" height="385"><param name="movie" value="http://www.youtube.com/v/pNC0WYm67xw?fs=1&amp;hl=it_IT"></param><param name="allowFullScreen" value="true"></param><param name="allowscriptaccess" value="always"></param><embed src="http://www.youtube.com/v/pNC0WYm67xw?fs=1&amp;hl=it_IT" type="application/x-shockwave-flash" allowscriptaccess="always" allowfullscreen="true" width="480" height="385"></embed></object>



















