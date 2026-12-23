---
layout: post
lang: en
title: "Why OpenStreetMap is in serious trouble"
date: "2018-02-18 10:18:28"
permalink: "/en/perche-openstreetmap-e-in-guai-seri/"
translation_of: "/perche-openstreetmap-e-in-guai-seri/"
ai_translated: true
original_url: "https://de.straba.us/perche-openstreetmap-e-in-guai-seri/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2018/02/Openstreetmap_logo.svg_.png"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2018/02/Openstreetmap_logo.svg_.png" alt="Why OpenStreetMap is in serious trouble" /></figure>

this post is the Italian translation of the article "<a href="https://blog.emacsen.net/blog/2018/02/16/osm-is-in-trouble/">Why OpenStreetMap is in Serious Trouble</a>" by Serge Wroclawski

<hr />

<h1>Why OpenStreetMap is in serious trouble</h1>

I have been a long-time contributor to OpenStreetMap and for a long time I have promoted OpenStreetMap, but the project has stalled while the world of proprietary mapping has continued to improve data quality. For those of us who care about open data, this is a problem.
In this article, I explore the reasons why I believe OSM is stalling, as well as describing solutions to get the project back on track.

I was a contributor to the OpenStreetMap project from 2008 until about 2016. I devoted a lot of energy to the project.
In that period I mapped, organised mapping parties in two cities, contributed to the creation of <a href="https://www.openstreetmap.us/">OpenStreetMap US</a>  - a non-profit organisation dedicated to OpenStreetMap in the United States, held conferences on OpenStreetMap, contributed to the OpenStreetMap.org code, mentored two students for Google Summer of Code, launched a working group dedicated to importing data into OpenStreetMap in the United States, created and coordinated several data verification bots in the United States, moderated the Reddit page <a href="https://reddit.com/r/openstreetmap">r/OpenStreetMap</a> and was a member of the Data Working Group, which gave me increasing privileges (both politically and technically) for the project.
There are few parts of OpenStreetMap in which I have not had any direct or indirect involvement.

I am also the author of an article entitled <a href="https://blog.emacsen.net/blog/2014/01/04/why-the-world-needs-openstreetmap/">Why the World Needs OpenStreetMap</a>, which appeared in important media such as The Guardian Online and Gizmodo, was twice on the front page of Hacker News and was <a href="http://blog.spaziogis.it/2014/01/10/perche-abbiamo-bisogno-di-openstreetmap/">translated </a>into at least four different languages.
I was a proud supporter of OpenStreetMap!

<em>Before criticising the project, I want to state emphatically that I continue to believe with all my heart in the fundamental principles of OpenStreetMap.</em>
We need a free geographic dataset (Free as in Freedom) just as much today as in the past.
When I wrote my article on OSM in 2012, self-driving cars and other services were still a dream
Today the importance of having a highly precise and free geographic dataset is more important than ever and I support those who work to make it happen.

That said, while I still believe in the goals of OpenStreetMap, I believe that the OpenStreetMap project, in its current state, is not able to fulfil this mission because of poor technical and political decisions and a general malaise in the project.
In this article I will describe where I believe OpenStreetMap went wrong.
It is entirely possible that OSM will reform and address the obstacles to its success - and I hope it does.
We need a free geographic dataset (Free as in Freedom).

This post is not a complete list of all the project's problems. They are only those I found, which directly affect the success of the project and which I was not able to address in my time on the project

<h2>When the world needs a map, give it a database</h2>

The first problem I feel is that the OpenStreetMap Foundation considers the mission of the project to be to provide the world with a geographic database, but not geographic services.
OSM offers people the tools to create their own map instead of offering them a simple and immediate solution.
Providing the possibility for people and organisations to create their own map can work well, but it discourages small and medium-sized organisations from using OSM and therefore from engaging in the project. And even if they use our data, their involvement is through third parties, instead of directly with us.

When you go to <a href="http://www.openstreetmap.org">OpenStreetMap.org</a>, you see a map and some extra functions, such as a search box, together with some buttons such as "<a href="https://www.openstreetmap.org/login?referer=%2F">Log in</a>" and "<a href="https://www.openstreetmap.org/edit">Edit</a>". This makes one assume that OpenStreetMap is a map, like Google Maps or other map projects, but while there is a map on OpenStreetMap.org, OpenStreetMap does not want it to be used. Instead, what is wanted is for OpenStreetMap information to be used to create customised maps or to find someone to create the map for you.

<em>If you find this strange or confusing, know that you are not alone.</em>

A map is nothing other than a visualisation of a collection of data. We can understand it in terms of geometry. Let us imagine a furniture shop called Frida's Furniture. Our map is a simple two-dimensional plane, just as we had it in class for geography lessons, and one can therefore locate the shop at position 10,10. We could also imagine a street named Main Street going from position 2,9 to 15,9.

The position of the shop and the street are geographic facts, but if we wanted to represent these data visually, then we must make use of a map. Having to decide to represent the street, what will we choose? A simple line or something more similar to a street? How wide must the line be? What colour? Where should the street name be put? Following the line, or beside it, or in some other position? And do we want to represent the shop as a point or with an icon?

Years ago, map creators handled this process manually. With computers this process (called rendering) now happens automatically and many decisions must be made about how rendering must happen. One must choose what is to be represented in the context in which the map will be used, local conventions or more simply define how the style of the map will have to be maintained by the organisation that uses it.

All this does not interest most people. Most people just want to have a map. OpenStreetMap has a map on its website but discourages its use by third parties. It prefers instead for users to find a commercial service that offers maps based on its data or for individuals to develop the solutions themselves.

The project leaders state this because they want people, using OpenStreetMap, to understand the difference between geographic data and their visual representation and they want to encourage an ecosystem of a free market of map providers. It should also be borne in mind, however, that many of the people who push for this separation also sell commercial map services in turn. Later in the article I will give more details about this conflict of interest.

<h3>Unclear reuse policies</h3>

I previously said that OpenStreetMap discourages the use of its maps on other websites. It does this through technical reuse restrictions. How these restrictions work is a fairly simple matter. The service is granted to a person or an organisation through a certain quantity. The quantity depends on some variables such as the number of map requests, or the bandwidth provided, etc. In OpenStreetMap this concept is completely different in that free use of the map is allowed but at the same time discouraged. No single application that interfaces with the OpenStreetMap map is allowed to go beyond 5% of the available bandwidth. This policy is bizarre on several levels.

To explain this ambiguity I will use a metaphor. Let us imagine that I am an ice cream maker and that I have displayed my recipe for making ice cream outside the door suggesting to anyone to take reference from it to make their own ice cream. At the same time, however, I offer free tastings to be consumed at my home, putting however on the front door a further sign that reads "Please do not ask me for free tastings". It happens, however, that when someone comes in and asks for a tasting, I gladly offer it. This willingness of mine to offer free ice cream is shared with everyone. Now it happens that Fred - a fan of my ice cream - begins to invite all his friends to come by my house to eat ice cream and I continue to distribute ice cream for free to anyone who asks for it. Fred's enthusiasm does not stop and he continues to invite more and more people to my house until I will be forced to close access.

What should normally happen is that I invite Fred to tell his friends to stop, that they have eaten too much free ice cream, instead, in this case, it will be me contacting each single friend.
But what is the maximum number of people I can serve? The answer for OpenStreetMap is beyond five percent of the total amount of free ice cream I distributed that day. Since Fred will never have any idea how many people I served, therefore the only thing he can do in the end is not to bring more people to my house.

This metaphor works to understand the problem: each single service has no idea what the others are doing. There is no way to know how many other applications have made map requests. Moreover, since the best services and applications will change over time, everything could go well one day and badly the next. Again, there is no way to know. Moreover, when the maximum reuse limit of the service is exceeded, those who get an unfriendly message about unavailability are the users of your application and not you.

OpenStreetMap could create a standard usage policy, specifying exactly how much free use is allowed. It could also choose to create "premium subscriptions" and encourage people to use its own tile service (map rendering), but at the moment, using OSM tiles without going through a third party is difficult.

<h3>A terrible geocoder</h3>

Geocoding is when you write the name of an address, and on the map you get the position. When, instead, your GPS or your phone knows where you are and returns the information of a building or an address, you are faced with reverse geocoding. <a href="http://nominatim.openstreetmap.org/">Nominatim</a> is the geocoder present on OpenStreetMap.org and it is terrible.

Nominatim <a href="https://wiki.openstreetmap.org/wiki/Search_engines">is not the only geocoder</a> for OpenStreetMap. Just as it is possible to create different renderings of a map, it is possible to write your own geocoder or use a commercial geocoding service. Only Nominatim is the most popular geocoder available for OpenStreetMap, to the point that it is used on the website, moreover the service is listed on OpenStreetMap.org <a href="https://wiki.openstreetmap.org/wiki/API_v0.6">under its APIs</a>.

In its defence, let me say that geocoding is difficult and Nominatim itself is rather complex, it is almost an engineering feat. The developers who work on it have committed a lot to writing Nominatim. The problem is that such software must be maintained or sometimes completely replaced to be useful. During the maintenance work on Nominatim, it has not been given the time or attention it needs and deserves.

To understand why Nominatim is terrible, one must understand how most people use a geocoder. Usually they search for a business or something vague like "<em>staples downtown Springfield</em>". That simple three-word question requires a lot of analysis. In fact you are asking the computer to know what <em>Springfield</em> is and to limit the request to that area. Moreover, it also asks to limit it to (or near!) an area called "<em>downtown</em>" and, finally, to show results only for "<em>staples</em>".

Nomintim is not able to answer such questions. It can barely handle simple address queries, such as "<em>123 Main Street</em>". For example, if I enter into Nominatim an address near my position in New York, I might get as a result something in Iowa. A wrong result that Nominatim, for some reason, seems more inclined to show me.

Moreover, if I try to specify my position by adding "<em>Manhattan</em>", what happens - at the time I am writing this article - is that Nominatim will suggest that I mean Manhattan in Kansas, ignoring both the prominence of associating Manhattan with New York and the fact that the query itself comes from New York City. Worse still, it is not possible to search for intersections. If I type "<em>53rd and sixth, New York City</em>" it does not understand it. Even if I try to refine the search as "<em>53rd Street and 6th Avenue, New York City</em>", it does not work. Intersections are not addresses. Nominatim does not recognise "nearby" shops or categories such as "restaurant". The results that derive from it are often irrelevant and the service is rather slow.

There are other geocoders for OSM, such as <a href="https://github.com/pelias/pelias">Pelias</a> and <a href="https://github.com/komoot/photon">Photon</a>, but only Nominatim is instantiated and supported by the OpenStreetMap Foundation.

<h2>No moderation/review model</h2>

One of the most significant technical problems with OSM is the lack of a review model, that is, of a change to the map to be staged and then reviewed before application. Not having this functionality has caused several problems throughout the system. I talk about some of these here.

<h3>The new mapper problem</h3>

Entering data into OSM can be difficult for a beginner and, since the project has tried to attract new mappers (contributors), we often come across people who have just mapped incorrectly. Unfortunately, because OSM's data model does not include a review phase, erroneous changes are uploaded to the map anyway and often left undetectable, and if they are then also removed, whoever entered them does not know the reason.

Giving a mapper the possibility to make changes and then review those changes could potentially have left the map with higher quality data through a sort of mentorship model between new contributors and more experienced ones.

I hoped this would improve when I proposed a feature located in OpenStreetMap called "Changeset comments", in which users could leave feedback for each other's changes. Unfortunately, this feature was not used by many in a constructive way, and it was a disaster.

<h3>Without moderation, bots are difficult to develop</h3>

Bots could be very useful in OSM in finding errors caused by imprecise data sources or by modifying errors. For example, if there was a street named "Main Str<em>ee</em>t" connected to another street called "Main Str<em>e</em>t", it is very probably a spelling error and should be corrected. But it would be a good thing if the changes were first examined by a person.

Since OSM does not provide any mechanism for reviewed changes, these types of suggested changes do not exist. Either bot changes are carried out without supervision, which could lead to errors, or they are not carried out at all and the project makes no use of them.

<h3>Data imports are not simple</h3>

Imports are challenging for a series of reasons, but having a moderation or review model would make things much simpler and would allow changes to be staged. The inability to stage and review huge changes to the map has caused problems in the past and many badly done imports have gone unnoticed. If the project had a system that reviews changes before import, the wrong ones could be identified before they begin to cause problems.

OpenStreetMap also lacks staging systems, which have instead been written for other related projects. Currently these systems often require contributors to manually enter these changes. This process requires a lot of work and makes some imports so difficult that they die before they are started.

<h3>Vandalism is difficult to handle</h3>

Like Wikipedia, OpenStreetMap has people who intentionally vandalise the project. Vandalism happens for various reasons. Some vandals belong to the breed of "Internet trolls" who love to cause problems. In other cases there are companies that want to see something on the map despite not having the consent of the community and modify the map according to their needs despite the opposition of the project. Sometimes mappers use OpenStreetMap to make political statements as in the case of contested territories, and sometimes, a game based on geospatial data such as Pokemon Go, uses OpenStreetMap to generate its data with the consequence that players will discover that they can change the map to their advantage.
Whatever the reason, OpenStreetMap has vandals.

Vandalism in OpenStreetMap is difficult to handle because without a moderation system, the first action to fix things is to "clean up" instead of preventing. Identifying acts of vandalism is difficult. Several people have created monitoring tools to try to find problematic changes and imports. I was one of those.

Even if problematic changes are detected, removing them means making further changes. The history of the project is littered with many small changes that are there only to remove some previous changes. Worse still, if vandalism is not detected early, someone else might modify a previously vandalised object, creating a situation in which a tool or a person would have to separate the good changes from the bad, a manual process that can be laborious.

A moderation tool would prevent much of this. Many vandals would quickly discover that their work does not enter the database and would therefore cease the activity. Any malicious changes in progress could be caught quickly before they become a problem.

<h3> External tools are difficult</h3>

One of my contributions to OpenStreetMap was in improving <a href="http://maproulette.org/">MapRoutlette</a>, a tool that helps find problems in OpenStreetMap and that offers users the opportunity to solve them. A feature we wanted in MapRoutlette was to be able to present users with simple "Yes/No" questions. Unfortunately, even if not impossible, this result is complicated in OpenStreetMap. If these changes instead passed through a moderation queue, in some cases we could have been more confident and probably not even necessary for MapRoutlette.

Many developers wanted to solve this same problem, offering the possibility of adding useful but anonymous changes to the project. But since OpenStreetMap requires every change to be made by a single user, rather than by a corporate or bot account, the entry barrier for casual mappers is often too high.

<h2>The lack of layers in OpenStretMap</h2>

Most geographic databases use a multi-level approach (layers) to represent different features. One layer can represent political boundaries, another can represent the road network, a third can represent water features and so on.

Instead of traditional levels, OpenStreetMap chooses to use a single level and then tags (key/value pairs) on single objects. At first it seemed like a good idea, but in the end it ends up creating a great deal of confusion.

<h3>Tools are harder to write</h3>

Imagine wanting to write an editor for OpenStreetMap to handle only the road network. This task appears easy in that we should only extract the features that correspond to tags such as road, such as <code>highway=*</code>. Unfortunately it is not at all.

First of all, an editor that modifies these road features must not only detect the roads (<em>ways</em> in OSM terminology) but also the points (<em>node</em>) that make up that road. Secondly, if the road is particularly complicated, it can be represented as a <em>relation</em>.
Editing with thematic editors would require a lot of time but would be much simpler.

The problem is that it is not, in that a geometry that describes a road could play a double role, such as that of a boundary or any other feature. For example, modifying roads could inadvertently involve modifying a boundary between States.

Having cartographic features that represent such a radically different meaning requires both tool producers and the single editor working on OSM to be aware of any changes that can have consequences that go beyond what they think they are doing.

<h3>Imports are difficult without layers</h3>

One of the keys of the Free and Open Source software movement has been code reuse, the idea that it is possible to integrate software from different sources and make it work perfectly together. One might think it would be more or less the same with geographic data, but because of the lack of layers (levels), it is very difficult to import data into OpenStreetMap.

Without layers, it is difficult to extract a specific area for a feature and analyse or replace it. Instead, because of its complex tagging system, it must be analysed as a whole. Imports are possible but are made more difficult because of the lack of levels that would make the work of analysing the data simpler.

<h2>No support for observations or other types of data</h2>

One of the fundamental principles of OpenStreetMap is that it stores only permanent data verifiable by anyone. The only exceptions to this are political boundaries - and even these exceptions can be problematic. Unfortunately, this also presents a problem with third parties who want to use OpenStreetMap for activities outside the scope of the project.

Take Pokemon Go as an example.
Pokemon Go is an augmented reality game in which real-life features are linked to imaginary creatures which the player must fight and collect. The frequency and position of where these creatures appear is based on various features of the map.

Pokemon Go players wanted to use OpenStreetMap to document the position of creatures to make it easier for other players to find rare creatures and improve their collection. The collection of this type of data is not envisaged in OpenStreetMap. The same goes, for example, for those interested in bird watching. Collecting data on the places where birds have passed appears an interesting datum, but it is not allowed in OpenStreetMap in that it does not represent permanent places. Therefore, whoever entered these types of data immediately saw them removed.

One does not necessarily have to think of something trivial like a game: these levels can also allow the collection of more particular data such as potholes, infrared cameras or even sightings of birds or animals. This would make the project useful to many more people.

<h2>Lack of permanent IDs</h2>

In any database, objects have an ID field, usually a numeric value to look up the record. OpenStreetMap is no different and every object inside its database has an ID field. Unfortunately, the ID fields represent low-level objects rather than any other high-level concept. This creates an enormous problem.
This idea of a high-level concept I define as "conceptual object" and now I will explain to you how the lack of permanent IDs on these types of objects is problematic.

<h3>Deep dive</h3>

To understand why the lack of permanent IDs is a problem, we must dive a little deeper into how OpenStreetMap works. Although many of these low-level details go beyond the scope of this article, I will present the basics of how OSM stores information. A point in OSM is called a <em><a href="https://wiki.openstreetmap.org/wiki/Node">node</a></em> and every node has an ID. Points can be collected into a line, and that line is called a <em><a href="https://wiki.openstreetmap.org/wiki/Way">way</a></em>. Sets of nodes and ways can be combined into a more complex object called a <em>relation</em>. A <a href="https://wiki.openstreetmap.org/wiki/Relation">relation</a> can also contain other relations.
Therefore nodes, ways and relations all have ID fields.

To better understand the problem let us imagine a building with all its properties. The building is located in a given position, has a size, a shape and a specific address. If it is large enough, it might have multiple addresses. There are many properties, but the concept of building appears unique. In OpenStreetMap, a building can be represented by a single node, which in turn represents the address. Or by a way that represents the outline of the building, or by a relation that includes the details of the various heights of the building, levels and roof types. The problem is that if I need to extract a building, there is no simple way to do it in that I will have to search for all the features of the building, such as its address or its position.

<h3>The loss of change history</h3>

As strange as it may seem, in OpenStreetMap it is possible to drag a node from one side of the World to the other and use it for any other purpose. For example, it is possible to take part of a house, move it to another continent and use it as part of a road. Even though this is very unusual it is not forbidden. If I go to check the history of the node, I will see it move in space.
OpenStreetMap therefore maintains the history of the element (= the node) but does not maintain the conceptual history of an object (it was a house).

For example, if we start representing a building as a single node, when we then evolve it into a complex relation, this will not be reflected in the history of the object and therefore changes over time will be lost.

Permanent IDs on conceptual objects could help by providing a history of what the data represent instead of the data themselves.

<h3>Import conflation</h3>

Among other problems, the fact of not having a permanent ID for a conceptual object means one risks confusing objects in other datasets.
For example, if a dataset with buildings is provided by a local public administration, where each building has an ID. At this point we want to compare the single buildings with those present in OpenStreetMap through the IDs of the dataset. To carry out this operation we have two choices: either we create a new identifier (key) based on the set of IDs of the OpenStreetMap objects that make up the conceptual object, or we should use the identifiers of the dataset that the public administration gave us inside OpenStreetMap.
None of these solutions will be the optimal one.

<h3>It is difficult to create connections with other datasets</h3>

Many people have imagined projects that connect to OpenStreetMap to offer reviews or other data, but without a permanent ID, this is not feasible. Objects in OpenStreetMap can contain some data such as the type of cuisine or opening hours together with the name and address, but the review site will have to be able to have a permanent link to objects in OSM, which at the moment is not possible.

<h2>No standard in data representation</h2>

In OpenStreetMap, there are no formal standards in the project for the representation of features on the map. Let us take the example of a sidewalk. Sidewalks are useful things to have on a map because they inform us whether the street is pedestrian. Sometimes sidewalks are represented by an attribute on the street itself. Sometimes sidewalks are represented as a line (way) running parallel to the street. Sometimes these ways have the name of the street as their own name and, sometimes, they have no name at all.

If you are a mapper, this is a source of confusion, since there is no standard way to map things. If you are trying to create tools to work with OpenStreetMap, the lack of data standardisation in the project makes it difficult to work with it as a whole.

There is an informal process for data representation, done mainly on the <a href="https://wiki.openstreetmap.org/wiki/Map_Features">wiki</a>, but since this is not formally applied, and mass data change can be considered a form of vandalism, whoever will then use the data finds themselves forced to write tools that accept many representations of the same data.

<h2>APIs evolve slowly</h2>

At the time I am writing this article, the version of the official OpenStreetMap APIs is 0.6. The APIs have not changed version since 2009. Having stable APIs can be a good thing for a mature software project, in the case of OpenStreetMap however, this is more a reflection of the poor management of the project.

APIs are part of a protocol that allows a client to communicate with a server or servers to communicate with each other. In this case, we are talking about the OpenStreetMap editing APIs used between OSM and editing software.

The OpenStreetMap editing APIs are very powerful and complete, but they have some design choices that made sense in 2009 and have now been largely replaced by better choices. These are small changes, such as the data serialisation format, or more significant changes such as the representation of internal data.

For example, in 2012 several proposals were made to create a new data type called <em>area</em> that would help greatly simplify the representation of certain types of geographic features. Despite this and the offer of technical assistance, the project has made no significant progress on this or on other important technical problems.

<h2>OpenStreetMap has hidden gatekeepers</h2>

Following the previous section, we must ask ourselves why the project has not made further technical progress, and the answer is that unfortunately the keys to the OSM castle are largely not in the hands of the OpenStreetMap Foundation, but in the hands of one or two people who act as guardians of the source code and infrastructure of the project.

Although it is not uncommon for an Open Source software project to have a "benevolent dictator for life", these roles are often replaced by a more formal structure as the needs of the project grow. In the case of OpenStreetMap, there is a formal entity that owns the data, called the OpenStreetMap Foundation. But at the same time, the final choices for the website, the geographic database and the infrastructure are not under the direct control of the Foundation, but are managed by one person, who (while friendly) ranges from sceptical to openly hostile to changes

As a former systems administration professional, I refer to this category of people.
Usually the needs of this category must be balanced by the general needs of the project so that it can progress and maintain momentum to have happy and engaged users.

This is not the case with OpenStreetMap and, all this, is to the detriment of the project.

<h2>The culture of the OpenStreetMap Foundation</h2>

It is easy to compare the OpenStreetMap Foundation (OSMF) to the Wikimedia Foundation, but apart from the high-level vision of both being holders of free data, the two projects are managed in radically different ways.
The Wikimedia Foundation is a multi-million organisation that manages besides Wikipedia also other projects, such as the lesser-known Wikidata and Wikinews. These projects contribute to the vast mission of the organisation to provide high-quality information to the world. To follow this mission, Wikimedia spends a large amount of money on its infrastructure, as well as directing and funding the development of new tools for use by the community.

On the other hand OpenStreetMap relies mainly on donated hosting services and works with a reduced budget. It has no paid employees and does not fund or direct the development of its software base.

This has led some organisations to try to take over and improve the situation, including an organisation I helped found, OpenStreetMap US, (a non-profit organisation that focuses on promoting OpenStreetMap in the United States). Among the goals we had in OpenStreetMap US was to fill the gaps in development and mapping of resources by the OSMF. This succeeded for us partially because of the fragmentation of organisations and we had less success than we had hoped.

Besides OpenStreetMap US and other "chapters" around the world, there is the non-governmental organisation Humanitarian OpenStreetMap Team (HOT) whose mission is to help promote OSM in developing nations and mobilise the OSM community during humanitarian crises. There is no reason why HOT should be an independent organisation beyond the lack of willingness on the part of the OSMF to expand its role. Even Steve Coast, one of the founders of OpenStreetMap, saw and tried to solve this problem with his organisation, "Map Club".

The question that spontaneously arises is to ask why the OpenStreetMap leadership takes the positions it does, despite the evident need for change. The answers in my opinion are the commercial aspects in the project, together with the cultural desire to preserve the feeling of the early days of the project.

While there are companies built around the Wikipedia engine (the Mediawiki server), there are not many companies that make money from repackaging Wikipedia. The OpenStreetMap project, on the other hand, is inserted into a commercial ecosystem where most of the business is creating customised maps for clients.

Many of the founders of the project, as well as others, have launched commercial services based on OSM. Unfortunately, this creates an incentive to keep the project small and limited in the field of applications to trace the gap with the commercial services that can be sold. This also applies to HOT, which has a financial incentive to obtain grants for itself and not have those resources destined for the OSMF.

Besides these conflicts of interest there is the desire to keep the project of limited scope by senior members of the community who see the project as a mapping hobby and want to avoid imports or other activities that could be seen as removing the human factor from the project. They also see the dangers inherent in creating an organisational structure that requires money and fear it would create a perennial cycle of having to find donors simply to support a level of management.

I do not agree and I see the lack of a more active structure on the part of the OSMF as a cause of the stagnation of the project and of significant commercial influence.

<h2>The world has changed</h2>

When OpenStreetMap was launched, governments did not release their data under free licences. They began to do so only <em>because</em> OSM now exists as a competitor. However, because of the problems I have outlined, OSM imports are difficult and updating imports, once they have entered OSM, is almost impossible. This is a critical problem for the project.

Similarly, when OSM was launched, drones were not cheap and available. Artificial intelligence was not able to do good visual detection of roads, and flying cars were still science fiction. Now all these tools exist, yet OpenStreetMap is still largely stuck and data entry happens mostly manually.

If OpenStreetMap relies exclusively on manual labour and is not able to work with other datasets, its data quality will continue to decrease and the project will eventually stagnate and fail.

<h2>Just the roadblocks</h2>

The beginning of this article might give the idea of presenting a complete list of everything I find wrong in OpenStreetMap. It is not. I have many other concerns about the project. I wanted to limit my article to the concerns that I believe can stop the entire project. There will be time to solve the small problems if (and only if) the project as a whole evolves. At that point the small nitpicking problems will in any case be irrelevant.

I sincerely hope that this article is a call to action for OpenStreetMap. There are many brilliant and stimulating people in the project. If I were a pun, I hope that OpenStreetMap once again finds its <em>way</em>.
