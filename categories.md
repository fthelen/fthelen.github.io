---
layout: page
title: Categories
permalink: /categories/
---

{% assign sorted_categories = site.categories | sort %}
{% assign date_format = site.minima.date_format | default: "%b %-d, %Y" %}
<ul>
  {% for category in sorted_categories %}
  <li id="{{ category[0] | slugify }}">
    <h2>{{ category[0] }}</h2>
    <ul>
      {% for post in category[1] %}
      <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> &middot; {{ post.date | date: date_format }}</li>
      {% endfor %}
    </ul>
  </li>
  {% endfor %}
</ul>
