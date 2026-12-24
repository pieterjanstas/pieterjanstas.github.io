---
permalink: /news/
title: "News"
excerpt: "News coverage of research by Pieter-Jan Stas."
---

<ol class="news-list">
{% for item in site.data.news %}<li class="news-item">
<time class="news-date" datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: '%b %Y' }}</time>
<div>
<h2><a href="{{ item.url }}">{{ item.title | escape }}</a></h2>
<p class="news-source">{{ item.source }}</p>
<p>{{ item.summary }}</p>
</div>
</li>
{% endfor %}</ol>
