---
permalink: /news/
title: "News & more"
excerpt: "News coverage of research and invited talks by Pieter-Jan Stas."
---

<section class="page-section" aria-labelledby="news-heading" id="news">
<h2 class="section-heading" id="news-heading">News</h2>
<ol class="news-list">
{% for item in site.data.news %}<li class="news-item">
<time class="news-date" datetime="{{ item.date | date: '%Y-%m-%d' }}">{{ item.date | date: '%b %Y' }}</time>
<div>
<h3><a href="{{ item.url }}">{{ item.title | escape }}</a></h3>
<p class="news-source">{{ item.source }}</p>
<p>{{ item.summary }}</p>
</div>
</li>
{% endfor %}</ol>
</section>

<section class="page-section" aria-labelledby="talks-heading" id="talks">
<h2 class="section-heading" id="talks-heading">Invited talks</h2>
<ol class="news-list">
{% for talk in site.data.invited_talks %}<li class="news-item">
<time class="news-date" datetime="{{ talk.date | date: '%Y-%m-%d' }}">{{ talk.date | date: '%b %Y' }}</time>
<div>
<h3>{{ talk.title | escape }}</h3>
<p class="news-source">{{ talk.venue | escape }}, {{ talk.location | escape }}</p>
</div>
</li>
{% endfor %}</ol>
</section>
