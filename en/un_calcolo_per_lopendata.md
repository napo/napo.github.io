---
layout: post
lang: en
title: "A \"calculus\" for open data"
date: "2015-02-18 21:54:34"
permalink: "/en/un_calcolo_per_lopendata/"
translation_of: "/un_calcolo_per_lopendata/"
ai_translated: true
original_url: "https://de.straba.us/un_calcolo_per_lopendata/"
render_with_liquid: false
image: "https://de.straba.us/wp-content/uploads/2015/02/calcolo.png"
---

<figure class="featured-image"><img src="https://de.straba.us/wp-content/uploads/2015/02/calcolo.png" alt="A &quot;calculus&quot; for open data" /></figure>

this article is the Italian version, in free translation, of <a href="https://medium.com/@sahuguet/p-b-d-c-1218ee894400">A "calculus" for open data</a> by <a href="https://twitter.com/sahuguet">Arnaud Sahuguet</a> and<a href="https://twitter.com/dsango"> David Sangokoya</a>
---
Open data creates great promises and offers as yet untapped advantages for the decision-making processes of individuals, the public and the private sector. However, these benefits often come with hidden costs and risks. Taking inspiration from the article "<a href="http://journals.cambridge.org/abstract_S0003055400000125">A Theory of the Calculus of Voting</a>", we present you with a modest attempt to formalise the "calculus of open data" to help data providers make this decision.

<figure class="wp-caption"><a href="http://bit.ly/1C8zvIL"><img class="wp-image-97043 size-full" src="http://de.straba.us/wp-content/uploads/2015/02/calculus.jpg" alt="calculus real people" width="1024" height="577" /></a> Photo by Andrés Monroy-Hernández/Flickr at http://bit.ly/1C8zvIL</figure>

&nbsp;
<h2>Introduction</h2>
The value, impact and promise of making data accessible to the public have pushed citizens, government agencies and businesses to embrace open data as a way to increase efficiency, promote transparency and maximise usefulness.

<em>Open data is data that can be freely used, reused and redistributed by anyone, subject at most to the need to cite its source and to share it under the same type of licence under which it was originally released.</em><a href="http://opendatahandbook.org/it/what-is-open-data/">[Open Data Handbook]</a>

McKinsey estimates more than 3 trillion dollars of added value globally as a result of open data. Large-scale studies, such as <a href="http://www.opendata500.com/">OpenData500</a>, highlight an impact across all sectors such as energy, consumer products and healthcare. More than 40 countries have shared more than a million government datasets. The sharing of company data offers mutual advantages to the public and private sectors. E.g. Uber's <a href="http://blog.uber.com/city-data">partnership</a> with the City of Boston, Twitter and MIT's <a href="http://socialmachines.media.mit.edu/">Social Machines Laboratory</a>, Yelp's <a href="http://www.yelp.com/dataset_challenge">Dataset Challenge</a>.

While the rise of the open data movement has increased interest in the topic, bringing a growing enthusiasm to free the potential of open data, data providers have not yet identified a common language to evaluate and weigh the decision to open it up.

Public bodies and their officials often open their data as a result of top-down pressure (that is, from the top downwards) to create models of efficiency, satisfy citizens' requests and increase transparency through the number of datasets released instead of evaluating the impact that this data can create. They often fail to grasp the hidden costs associated with opening data and lose the opportunities to exploit the knowledge of communities or external experts to optimise data sharing.

Companies, for the most part, have taken a wait-and-see attitude. While some have begun to share company data for research purposes or to support public-utility decisions, others are building business models using public administrations' open data. Since data is considered a strategic resource for businesses, companies take great care not to fall into possible risks by producing an advantage for the competition and engaging in an activity that presents new legal and regulatory frameworks.

End users are motivated to share their data. Often, however, they are not its true "owners" in that their data is stored and managed by the companies that provide them with the service (e.g. social media). And even when users own the data, there arises the fear of being spied on by the government or of being at the centre of companies' marketing practices and, therefore, this dissuades them from making their data more accessible to the public.
<h2>Stories from the field</h2>
Let us start right away with a selection of examples to highlight the value and impact of open data and the need for a better decision-making framework when discussing the possibility of opening data.
<h3>Success and horror stories</h3>
We have around us some success stories and numerous examples of open data. Public transport information (often made available by cities through the <a href="https://developers.google.com/transit/gtfs/reference">Google GTFS</a> standard) saves millions of people a lot of time every day. GPS is at the basis of mobile location services and products. Weather information from the <a href="http://www.noaa.gov/">National Oceanic and Atmospheric Administration</a> (NOAA) is used by companies that deal with meteorology and insurance such as, for example, <a href="http://www.weather.com/">The Weather Channel</a> and <a href="http://www.climate.com/">Climate Corporation</a>. The open nature of the <a href="http://www.genome.gov/10001772">Human Genome Project</a> data promoted large-scale collaboration in decoding the human genome and the creation of an innovation ecosystem among university researchers and private companies.

We are, however, also witnesses to horror stories. One of the first examples was the release of AOL's search logs in 2006 for academic purposes. The released data contained some publicly identifiable information (PII - publicly-identifiable information) of AOL users, which thus made it possible to trace people's identity and the history of their internet searches. More recently, <a href="http://chriswhong.com/open-data/foil_nyc_taxi/">the release of the taxi ride data anonymised</a><a href="http://chriswhong.com/open-data/foil_nyc_taxi/"> incorrectly</a> of the New York City Taxi&amp; Limo Commission revealed the identity of taxi drivers, <a href="http://www.fastcompany.com/3036573/fast-feed/nyc-taxi-data-blunder-reveals-which-celebs-dont-tip-and-who-frequents-strip-clubs">the </a><a href="http://www.fastcompany.com/3036573/fast-feed/nyc-taxi-data-blunder-reveals-which-celebs-dont-tip-and-who-frequents-strip-clubs">trips of some celebrities</a> and even the <a href="http://theiii.org/index.php/997/using-nyc-taxi-data-to-identify-muslim-taxi-drivers/">religious orientation of some </a><a href="http://theiii.org/index.php/997/using-nyc-taxi-data-to-identify-muslim-taxi-drivers/">drivers</a>.
<h3>Difficult questions</h3>
For each of these cases, here are some questions that are difficult to answer today:
<ul>
	<li>Why do the interested parties choose to open (or not open) their data?</li>
	<li>What incentives could have been put in place to encourage (or discourage) opening and sharing data?</li>
	<li>Among the various levers available, which is the one to pull so as to convince a provider to open their data?</li>
</ul>
<h3>A calculus for open data</h3>
our calculus revolves around a simple equation:

<span style="font-size: xx-large;">P x B + D&gt; C</span>

where
<ul>
	<li>P is the probability that opening the data will have some effect,</li>
	<li>B is the benefit that the dataset in question can receive from opening,</li>
	<li>D is the global or ecosystem impact, and</li>
	<li>C is the cost.</li>
</ul>
Any increase in P, B or D and a decrease in C will make opening the data lead to greater benefits.

Now we can discuss the variables one by one and identify which factors influence them in practice.
<h3>P for probability</h3>
(P) represents the probability that opening the data will generate potential benefits for the data owner.

The factors that make (P) rise are:
<ul>
	<li><b>standards</b> in publishing data</li>
	<li>a <b>data-driven culture</b> within the public and private sectors, promoted by strong educational offerings.</li>
	<li>an <b>ecosystem</b> of data consumers, with hackers/developers creating products, data storage and curation systems (e.g. <a href="http://enigma.io/">Enigma</a>), online spaces dedicated to data science (e.g. <a href="http://www.kaggle.com/">Kaggle</a>, <a href="http://www.datakind.org/">DataKind</a>, <a href="http://www.bayesimpact.org/">Bayes Impact</a>).</li>
	<li><b>incentives</b> for data consumers to use it. e.g. competitions and challenges (<a href="http://nycbigapps.com/">NYC BigApps</a>, <a href="http://www.netflixprize.com/">Netfix Prize</a>) or funded research (e.g. <a href="https://blog.twitter.com/2014/introducing-twitter-data-grants">Twitter Data Grants</a>)</li>
</ul>
Factors that make (P) fall are:
<ul>
	<li>the <b>absence</b> or <b>rigidity</b> of the <b>legal framework</b></li>
	<li>the <b>lack of trust</b> among the various actors involved</li>
</ul>
<h3>B for benefits</h3>
The potential benefits (B) of opening data include factors such as improving data quality after it has been released:
<ul>
	<li>better <b>accuracy</b> and fewer errors due to the potential public review of the data</li>
	<li>fewer gaps in the data in terms of <b>coverage</b> and <b>granularity</b> coming from external contributions</li>
	<li>better <b>interoperability</b> thanks to the fact that the data is no longer divided into separate silos</li>
	<li><b>sustainability</b> of the data</li>
	<li><b>prioritisation</b> of the data, to help identify the most impactful datasets</li>
	<li>improvement of <b>data collection</b> from other public institutions (decrease in useless duplication and associated costs)</li>
</ul>
Interesting discoveries made on the data can be useful and determine an increase in political, social and economic benefits for the data owner, which include:
<ul>
	<li>development of new products and services</li>
	<li>creation of new knowledge in the public sector</li>
	<li>creation of a new sector adding value to the economy</li>
	<li>creation of new data based on the combination of existing data</li>
	<li>visibility and publicity for the data provider</li>
	<li>improvement of services to citizens</li>
</ul>
This category of benefits varies considerably depending on the type of data being opened.

Moreover, opening data could create some <b>monetisation</b> opportunities. For example, a city could sell real-time access to its data (e.g. investment funds and insurance) making the same dataset publicly accessible on its portal within a week.
<h3>D for duty</h3>
In the original article (D) stands for duty. In our setup it translates more as "ecosystem impact" or "global impact" and is sector-specific. This therefore represents the positive impact of opening data for other actors.

Public bodies will be able to see the value of opening data in terms of <b>better governance</b> (transparency, democratic accountability, collaboration, participation …), <b>improvement of citizens' quality of life</b>, <b>better public-to-public interaction</b>, <b>equal access to data</b> and an <b>improvement in economic development</b>.

Private bodies will be able to see the value more in terms of <b>corporate social responsibility</b>.

End users will see the value in terms of <b>social responsibility</b> and <span style="text-decoration: underline;">pro-social behaviour.</span>
<h3>C for cost</h3>
Finally (C) stands for cost, which is in turn influenced by these factors.
<ul>
	<li><b>Opening costs,</b> that is, the costs of opening the data itself. These costs concern the costs of transitioning data buried inside legacy systems and reformatting the data into an open format.</li>
	<li><b>Operating costs,</b> that is, the costs of publishing the data and updating it. Although there may be attractive commercial offers and open source solutions, there is always a cost in maintaining an open data portal.</li>
	<li><b>Quality costs</b>, therefore the costs of keeping the data constantly updated.</li>
	<li><b>Legal expenses</b>, that is, the costs of opening data in compliance with the various regulations. Finding legal expertise in this relatively new sector can be difficult and therefore expensive. Even worse when it comes to referring to multiple jurisdictions without harmonisation on the topic (e.g. Europe versus the United States).</li>
	<li><b>Liability and risk costs</b>, that is, the costs when something goes wrong, such as privacy, incorrect data, outdated data. Once again, the lack of legal clarity makes this risk more difficult to quantify.</li>
	<li><b>Mandatory costs</b>, that is, when opening is a legal requirement (= a right for citizens) whose failure to open can lead to sanctions (e.g. FOIA costs in the USA).</li>
	<li><b>Competitive costs</b> (a concept valid for <em>companies</em>), that is, the cost of sharing information that can be used by the competition.</li>
	<li><b>Privacy cost</b> (for <em>individuals</em>), therefore the cost of sharing information that can be used by third parties for actions that do not improve quality of life. (e.g. Spam, insurance premiums etc...).</li>
	<li><b>Public relations costs</b>, that is, the cost due to bad publicity or image damage due to information that can be derived from the data (e.g. performance metrics for a city, environmental metrics or gender diversity in a company).</li>
	<li><b>Opportunity costs,</b> because the same resources (money, technical infrastructure, human resources) could be spent doing something else.</li>
</ul>
Each particular category of costs (e.g. transactions, privacy, opportunity) varies from sector to sector.

&nbsp;

<figure class="wp-caption"><a href="http://bit.ly/1AQEvnx"><img class="wp-image-97259 size-large" src="http://de.straba.us/wp-content/uploads/2015/02/P_x_B__D__C-1024x899.png" alt="P x B + D &gt; C" width="1024" height="899" /></a> http://bit.ly/1AQEvnx</figure>

&nbsp;

&nbsp;
<h2>Summing up</h2>
The equation describes a quantity that must be greater than zero to open data in a sensible way. In some practical situations, some variables may be outside the data owner's control. The equation provides guidelines in terms of how the levers can be activated and indicates further decisions to take into consideration.

<b>Focus on P: increasing the probability of benefits</b>
<ul>
	<li>Have we invested in the right people? Is the culture shifting in the direction of this initiative?</li>
	<li>How usable is this data by a hacker community to build something valid?</li>
</ul>
<b>Focus on B: increasing the benefits from data</b>
<ul>
	<li>Is there a simple mechanism for data users to provide feedback?</li>
	<li>How do the data, datasets and connected systems interact (e.g. interoperability)?</li>
</ul>
<b>Focus on D: value of duty and ecosystem impact</b>
<ul>
	<li>What is the potential impact in the value chain of opening the data? Who benefits from opening this data?</li>
	<li>What relationships and how much goodwill towards opening data can be born from making this decision?</li>
</ul>
<b>Focus on C: reducing costs</b>
<ul>
	<li>What are the real costs to transform and reformat the data into a usable format?</li>
	<li>What are the maintenance costs associated with opening the data?</li>
</ul>
The nature of the equation involves a weighted combination of approaches increasing P, B and D and decreasing C. The following examples illustrate these approaches in action towards more optimal sharing.
<h2>Let us review the 3 examples</h2>
We have revisited 3 typical open data cases and looked at how the formula can help identify the levers that can be used to improve the results.
<h3>Example 1: APIs</h3>
Cities (and public administrations more generally) often begin their data-opening process by simply offering raw data and considering APIs only later. This is often a short-sighted decision.

APIs force the use of standards (P↑); they facilitate the organisation of prizes and competitions (P↑).

APIs are by nature hacker-friendly (P↑). APIs are also a natural step for data monetisation (P↑).

APIs can be expensive to create and maintain (C↑); but they also provide better data granularity that helps with privacy and can reduce legal liabilities (C↓).

Overall, APIs present themselves as a good value proposition. Access to easy-to-use tools and the use of pre-existing standards can reduce the cost even further, making this option an obligatory choice.
<h3>Example 2: City open data portals</h3>
A city's open data portal is the place on the web where a city decides to publish the data it is opening.

First of all, maintaining such a portal costs in terms of acquiring storage space and bandwidth (C↑). If the portal allows queries to be run on the data, the cost of computational resources is also introduced (C↑). If the portal contains some social functions such as a forum, then it is necessary to hire a community manager (C↑) to handle people's requests and manage communication problems.

A good open data portal makes it easier for end users to search for data (P↑).

User feedback will improve data quality (B↑) and increase user involvement (P↑, D↑).

A good open data portal will also benefit bodies that can discover and multiply the usefulness of their respective data (D↑). Opening data proactively is also a good way to avoid numerous and expensive FOIA requests (C↓).

Given the availability of good tools to create open data portals (e.g. <a href="http://socrata.com/">Socrata</a>,<a href="http://ckan.org/">CKAN</a>, <a href="http://github.com">Github</a>) and the fact that hosting has relatively low costs, cost C is often low and an open data portal is usually a good option for a city.
<h3>Example 3: the philanthropy of the digital citizen</h3>
User data can be very useful for research purposes, for example in the medical sector or in urban planning. Being myself a user who wants to contribute to the common good, I am interested in donating my personal data. P, B and D are already high but so is C.

In most cases, my data is actually locked in by some service providers who make sharing difficult in the first place (C↑). Moreover, there are few guarantees regarding respect for my privacy (C↑). Added to this is the risk that the data I open will not be used for the same purpose I had in mind; this is included in our equations as a decreasing benefit (B↓).

In this last use case, the critical element seems to be the cost. The existence of institutions acting as intermediaries, making the data anonymous and guaranteeing its appropriate use (to meet the user's desired request), would make this form of philanthropy possible for the user and would reduce cost C. This case also requires a space in which the user is also able to control their data.
<h2>Conclusion</h2>
A simple equation is not able to answer all the questions about open data. Despite all its limits, we believe that this "calculus" can be a useful way to anchor the conversation, similar to what <a href="https://medium.com/@antheaws">Anthea Watson Strong</a> wrote in <a href="https://medium.com/thelist/the-three-levers-of-civic-engagement-cde106b68523">The Three Levers of Civici Engagement.</a>

Looking at the formula, decision makers can see how a given factor can influence the result. Internally, the formula could constitute the logical basis for a tool for measuring results and decision-making processes. Externally, instead, it could be extremely useful for public administrations seeking to involve the private sector in data sharing or for technical communities in searching for solutions that allow reducing the cost or amplifying the benefits.

Looking at the levers offered by the formula, we can foresee that: (1) the existence of data markets in which companies can trade, (2) the existence of independent third parties offering data aggregation and anonymisation systems for end users and the creation of models (3) - both legal and technical - that are incorporated into open data portal software solutions would be able to make the decision to open feasible and rational for data providers.

We hope that our "calculus" for open data can offer a better framing of the topic and can help identify the various levers to activate to facilitate conversation and research in this sector at all levels.
<h2>Some recommended reading</h2>
For the most avid readers, here is some selected reading on the subject.
<h3>Academic research</h3>
<ul>
	<li><a href="http://journals.cambridge.org/abstract_S0003055400000125" target="_blank">A Theory of the Calculus of Voting</a>, by Riker and Ordeshook, 1968.</li>
	<li><a href="http://dx.doi.org/10.1080/10580530.2012.716740" target="_blank">Benefits, Adoption Barriers and Myths of Open Data and Open Government</a>, Janssen et al., 2012.</li>
	<li><a href="http://www.scielo.cl/scielo.php?pid=S0718-18762014000200001&amp;script=sci_arttext&amp;tlng=e" target="_blank">Innovation through Open Data</a>, <a href="http://paperpile.com/b/QvAIzU/oX24" target="_blank">Zuiderwijk et al., 2014</a>.</li>
	<li><a href="http://link.springer.com/chapter/10.1007/978-3-662-44426-9_21" target="_blank">A Decision Model for Data Sharing</a>, Eckartz et al., 2014.</li>
</ul>
<h3>Impact and opportunities</h3>
<ul>
	<li><a href="https://opengovdata.io/" target="_blank">Open government data</a>, J. Tauberer, 2012.</li>
	<li><a href="http://www.mckinsey.com/insights/business_technology/open_data_unlocking_innovation_and_performance_with_liquid_information" target="_blank">Open data: Unlocking innovation and performance with liquid information</a>. McKinsey, 2013.</li>
	<li><a href="http://www.opendatanow.com/" target="_blank">Open Data Now</a><em>, </em>J. Gurin, 2014.</li>
	<li><a href="https://www.scribd.com/doc/219477511/The-Impacts-of-Open-Data" target="_blank">The Impacts of Open Data</a>, Sunlight Foundation, 2014.</li>
	<li><a href="http://unglobalpulse.org/mapping-corporate-data-sharing" target="_blank">Mapping the Next Frontier of Open Data: Corporate Data Sharing</a>, S. Verhulst, 2014.</li>
	<li><a href="http://www.oreilly.com/data/free/data-driven.csp" target="_blank">Data Driven: Creating a Data Culture</a>, DJ Patil and Hilary Mason, 2015.</li>
</ul>
<h3>Data for the public good</h3>
<ul>
	<li><a href="http://www.unglobalpulse.org/data-philanthropy-where-are-we-now" target="_blank">Data philanthropy: Where are we now</a>, <em>UN Global Pulse Blog</em>, 2013.</li>
	<li><a href="http://www.cs.nott.ac.uk/%7Ejog/papers/DataDonation.pdf" target="_blank">Data Donation: Sharing Personal Data for Public Good?</a>, Skatova et al., 2014.</li>
	<li><a href="http://nextcity.org/daily/entry/traffic-data-privacy-sharing-city-planning" target="_blank">Would You Share Private Data for the Good of City Planning?</a>, H. Grabar, 2015.
<a href="http://www.scientificamerican.com/article/donated-personal-data-could-aid-lifestyle-researchers/" target="_blank">Donated Personal Data Could Aid Lifestyle Researchers</a>, Skatova et al., 2015.</li>
	<li>"I Quant NY" at <a href="http://iquantny.tumblr.com/">http://iquantny.tumblr.com</a></li>
</ul>
Stay tuned for a forthcoming version of this work.
