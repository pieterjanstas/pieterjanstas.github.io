---
permalink: /
title: ""
seo_title: "Pieter-Jan Stas"
excerpt: "Quantum physics researcher interested in using solid-state qubit platforms to build and operate quantum networks."
redirect_from:
  - /about/
  - /about.html
---
{% comment %} The photo and CV link appear once these files exist in the repository. {% endcomment %}
{% assign photo = site.static_files | where: 'path', '/assets/images/profile.jpg' | first %}
{% assign cv = site.static_files | where: 'path', '/CV.pdf' | first %}

<header class="profile">
{% if photo %}<img class="profile-photo" src="{{ photo.path | relative_url }}" alt="Portrait of Pieter-Jan Stas" width="128" height="128">{% endif %}
<div class="profile-copy">
<h1>Pieter-Jan Stas</h1>
<p class="profile-email"><a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>{% if cv %}<span aria-hidden="true">·</span><a href="{{ cv.path | relative_url }}">CV (PDF)</a>{% endif %}</p>
</div>
</header>

<div class="introduction">
<p>I am a quantum physics researcher interested in using solid-state qubit platforms to build and operate quantum networks. My PhD work in the Lukin lab at Harvard University focused on Silicon-Vacancy centers in diamond nanophotonic cavities quantum networks, while I'm currently a postdoctoral researcher in Andreas Wallraff's group at ETH Zurich working on quantum networking applications with superconducting qubits.</p>
<p></p>
</div>

<section aria-labelledby="research-heading" class="major-section" id="research" tabindex="-1">
<h2 class="section-heading" id="research-heading">Research</h2>
<p class="section-links" id="publications"><a href="{{ '/publications/' | relative_url }}">Browse publications</a><span aria-hidden="true">·</span><a href="https://scholar.google.com/citations?user=SGj6oIMAAAAJ&amp;hl=en">Google Scholar</a><span aria-hidden="true">·</span><a class="orcid-link" href="https://orcid.org/0000-0002-9880-4562"><img src="{{ '/assets/images/orcid-id.svg' | relative_url }}" alt="" width="16" height="16">ORCID</a></p>
<div class="research-topic">
<h3><a href="https://dash.harvard.edu/entities/publication/e8d08e5d-110d-462c-91b7-46dc86427c4a">Distributed Applications of a Solid State Qubit Quantum Network</a></h3>
<p>PhD thesis, Harvard University, 2026</p>
</div>
{% comment %}
Add research topics here, one block per topic:
<div class="research-topic">
<h3>Topic title</h3>
<p>Description.</p>
</div>
{% endcomment %}
</section>

<section aria-labelledby="education-heading" class="major-section" id="education" tabindex="-1">
<h2 class="section-heading" id="education-heading">Education &amp; CV</h2>
<ol class="positions">
{% for position in site.data.positions %}<li class="position">
<span class="position-date">{{ position.dates }}</span>
<div>
<h3>{{ position.title }}</h3>
<p class="position-details">{{ position.institution }}</p>
</div>
</li>
{% endfor %}</ol>
</section>
