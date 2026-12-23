---
layout: page
title: Resources
excerpt: "Collections of useful links."
lang: en
---



<ul class="archive" id="archive-resources">
{% assign all_resources = site.resources | sort: 'title' %}
{% for p in all_resources %}
<li class="archive-item" data-search="{{ p.title | downcase | escape }}">
<a href="{{ p.url }}" class="archive-title">{{ p.title }}</a>
</li>
{% endfor %}
<li class="archive-item"><a href="https://crodrigoturner.raindrop.page/tools-70533624" target="_blank">Tools</a></li>
<li class="archive-item"><a href="https://crodrigoturner.raindrop.page/cool-sites-69850228" target="_blank">Cool sites</a></li>
<li class="archive-item"><a href="https://crodrigoturner.raindrop.page/the-best-of-the-internet-62384300" target="_blank">The best of the internet</a></li>
</ul>