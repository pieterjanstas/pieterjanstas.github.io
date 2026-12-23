---
permalink: /publications/
title: "Publications"
excerpt: "Research papers and preprints by Pieter-Jan Stas."
---

<section class="publications-section publication-page" id="publication-list">
<div class="publications-intro"><p>Research papers and preprints. <a href="[https://scholar.google.ca/citations?user=rLyCWhoAAAAJ&amp](https://scholar.google.com/citations?user=SGj6oIMAAAAJ&hl=en&oi=ao);hl=en">Google Scholar</a> <span aria-hidden="true">·</span> <a href="{{ '/#research' | relative_url }}">Research overview</a></p>
<p class="publication-co-first-note"><sup class="publication-co-first-marker" aria-hidden="true">&lowast;</sup> Indicates co-first authors.</p></div>
{% assign year_groups = site.data.publications | group_by: 'year' | sort: 'name' | reverse %}
<ol class="publication-list continuous-publications" aria-label="Research papers and preprints, newest first">
{% for group in year_groups %}
{% assign papers = group.items | sort: 'order' | reverse %}
{% for paper in papers %}
{% assign year_anchor = nil %}{% if forloop.first %}{% assign year_anchor = group.name %}{% endif %}
{% include publication-entry.html paper=paper year_anchor=year_anchor %}
{% endfor %}
{% endfor %}
</ol>
