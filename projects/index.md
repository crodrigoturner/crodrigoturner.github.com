---
layout: page
title: Projects
excerpt: "Things I have made."
lang: en
nav_order: 3 
nav_icon: projects
---


<div class="news-table" id="archive-projects">
<div class="news-head" aria-hidden="true">
<span>Title</span>
<span>Description</span>
</div>
{% assign all_projects = site.projects | sort: "title" %}
{% for p in all_projects %}
<a class="news-row archive-item" href="{{ p.url }}" data-search="{{ p.title | downcase | escape }}">
<span class="news-title">{{ p.title }}</span>
<span class="news-description">{{ p.excerpt | strip_html | strip_newlines | truncatewords: 30 }}</span>
</a>
{% endfor %}
</div>
