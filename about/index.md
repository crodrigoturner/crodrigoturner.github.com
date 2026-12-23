---
layout: page
title: About
excerpt: "A few facts about me."
lang: en
nav_order: 1 
nav_icon: about
---

<ul class="bulleted">
<li>I'm Carlos Roberto Rodrigo Turner.</li>
<li>I was born when atmospheric CO₂ was 344.92 ppm — it's <a href="https://gml.noaa.gov/ccgg/trends/">about 425 now</a>.</li>
<li>Husband to Mar. Father to Lucas and Nico. Friend to Pancho.</li>
<li>I work with data. Currently at Tecnica y Avance, managing customers and suppliers across multiple countries, building tools, and turning messy inputs into decisions people can actually act on.</li>
<li>What I care about: Data, AI, Design, the internet, science, reading, learning, bike rides, films, and raising two small humans.</li>
<li>What I changed my mind about recently: that the right way to look at life is as a realist. Not optimist, not pessimist. Just see things as they are, then decide what to do.</li>
</ul>

<h3>More about me</h3>

<ul class="bulleted">
{%- assign about_pages = site.pages | where_exp: "p", "p.url contains '/about/'" | sort: "title" -%}
{%- for p in about_pages -%}
{%- unless p.url == page.url %}
<li><a href="{{ p.url }}">{{ p.title }}</a></li>
{%- endunless -%}
{%- endfor %}
</ul>
