---
layout: profile
title: Publications
permalink: /publications/
description: "Xu Chen’s publications on machine learning, multimodal search, recommendation and reasoning."
---

<div class="pub-tools">
  {% include legend.html %}
  <a href="{{ site.author.googlescholar }}">Google Scholar ↗</a>
</div>
{% assign groups = site.data.papers | group_by: 'year' %}
<nav class="years" aria-label="Publication years">
  {% for group in groups %}<a href="#year-{{ group.name }}">{{ group.name }}</a>{% endfor %}
  <a href="#news">News</a>
</nav>
{% for group in groups %}
<section class="year" id="year-{{ group.name }}">
  <h2>{{ group.name }}</h2>
  {% for paper in group.items %}{% include paper.html paper=paper %}{% endfor %}
</section>
{% endfor %}

<section id="news">
  <h2>News</h2>
  <dl class="timeline">
    <dt>Aug 2026</dt><dd>We previewed our upcoming work on reliable latent reasoning.</dd>
    <dt>Aug 2026</dt><dd>We previewed our upcoming work on reasoning-based v(LLM) embeddings.</dd>
    <dt>Jul 2026</dt><dd>We released our technical report on Pailitao-MMSearch.</dd>
    <dt>Feb 2026</dt><dd>We released our technical report on Pailitao-VL embeddings and reranking.</dd>
  </dl>
</section>
