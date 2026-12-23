---
layout: post
lang: en
title: "RHoK in Berlin: an application for georeferenced emergency reporting wins"
date: "2010-12-10 13:34:29"
permalink: "/en/rhok-di-berlino-vincere-una-applicazione-per-la-segnalazione-georiferita-di-emergenze/"
translation_of: "/rhok-di-berlino-vincere-una-applicazione-per-la-segnalazione-georiferita-di-emergenze/"
ai_translated: true
original_url: "https://de.straba.us/rhok-di-berlino-vincere-una-applicazione-per-la-segnalazione-georiferita-di-emergenze/"
render_with_liquid: false
image: "http://farm6.static.flickr.com/5006/5231538220_9bb7cb9860_m.jpg"
---

from:
<a href="http://geospatial.nomad-labs.com/2010/12/07/building-a-real-time-mapping-app-at-random-hacks-of-kindness-berlin/">http://geospatial.nomad-labs.com/2010/12/07/building-a-real-time-mapping-app-at-random-hacks-of-kindness-berlin/</a>

During the Berlin event of "Random Hacks of Kindness" - <a href="http://www.rhok.org/">http://www.rhok.org/</a>

<img src="http://farm6.static.flickr.com/5006/5231538220_9bb7cb9860_m.jpg" alt="RHoK" align="right" />

A group of guys won the competition by developing, over the two days, an application to support the emergency operations of Caritas in Germany.
The architecture requirements are described in the wiki containing the RHoK challenges.
Specifically:
<a href="http://www.wiki.rhok.org/Internet-Based_Map_System">http://www.wiki.rhok.org/Internet-Based_Map_System</a>

The development team thus created a client/server solution based on Ruby on Rails.

On the server side, the data is stored in MongoDB and can be queried through REST services.
The data is displayed through an HTML/JavaScript page with OpenStreetMap as the background map.
Data entry, instead, is done through an iPhone application
(a choice linked to the fact that the team included a developer for that platform).

The scenario is very simple:
the emergency is entered via iPhone.
The information requires one or more tags, a description and the related coordinates.
Once the information is sent, it appears on the map.

The code is available at this GitHub address:
<a href="https://github.com/mschneider/disaster_maps">https://github.com/mschneider/disaster_maps</a>
(although the licence is not clear)

Here is a screencast:
<a href="http://www.screencast.com/users/sabman/folders/Jing/media/f11cae5c-e0b0-49f9-9129-d7cbb2da77f6">http://www.screencast.com/users/sabman/folders/Jing/media/f11cae5c-e0b0-49f9-9129-d7cbb2da77f6</a>
