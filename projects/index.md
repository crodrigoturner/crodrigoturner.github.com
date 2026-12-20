---
layout: page
title: Projects
lang: en
nav_order: 3 
nav_icon: projects
---


<ul class="archive" id="archive-projects">
{% assign all_projects = site.projects | sort: 'title' %}
{% for p in all_projects %}
<li class="archive-item" data-search="{{ p.title | downcase | escape }}">
<a href="{{ p.url }}" class="archive-title">{{ p.title }}</a>
</li>
{% endfor %}
</ul>