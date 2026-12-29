---
layout: profile
permalink: /
title: "Short Biography"
redirect_from:
  - /about/
  - /about.html
---

<section class="hero">
  <div class="wrap intro">
    <div class="identity">
      <h1>Xu Chen <span lang="zh">陈旭</span></h1>
      <p class="role">Taobao &amp; Tmall Group, Alibaba</p>
      <div class="location"><span class="icon" aria-hidden="true">&#xf3c5;</span>{{ site.author.location }}</div>
    </div>
    <div class="portrait">
      <img src="{{ '/images/' | append: site.author.avatar | relative_url }}" alt="Xu Chen by the lakeside" width="768" height="1024">
    </div>
    <div class="summary">
      <p>I lead a team working on <strong>Pailitao (拍立淘)</strong>, Taobao’s multimodal search system. We build ranking, relevance and on-device intelligence models for one of China’s largest visual search platforms, serving hundreds of millions of customers.</p>
      <div class="links">
        <a href="{{ site.author.googlescholar }}"><span class="icon" aria-hidden="true">&#xf19d;</span>Google Scholar</a>
        <a href="https://github.com/{{ site.author.github }}"><span class="social" aria-hidden="true">&#xf09b;</span>GitHub</a>
        <a href="{{ site.author.orcid }}"><span class="social" aria-hidden="true">&#xf8d2;</span>ORCID</a>
        <a href="mailto:{{ site.author.email | split: ';' | first }}"><span class="icon" aria-hidden="true">&#xf0e0;</span>Email</a>
      </div>
    </div>
  </div>
</section>
<div class="wrap home">
  <section>
    <h2>Research Interests</h2>
    <div class="topics">
      <div>
        <svg viewBox="0 0 48 42" aria-hidden="true">
          <path d="M6 22 17 6l21 6 3 20-22 5Zm0 0 20-2 12-8M17 6l9 14 15 12M19 37l7-17"/>
          <circle cx="6" cy="22" r="3.6"/><circle cx="17" cy="6" r="3.6"/><circle cx="38" cy="12" r="3.6"/><circle cx="41" cy="32" r="3.6"/><circle cx="19" cy="37" r="3.6"/><circle cx="26" cy="20" r="4.5"/>
        </svg>
        <h3>Representation Learning</h3>
        <p>Graph representation learning and self-supervised learning</p>
      </div>
      <div>
        <svg viewBox="0 0 48 42" aria-hidden="true">
          <circle cx="20" cy="18" r="14"/><path d="m30 28 11 11m-28-17v-6m7 6V11m7 11v-9" stroke-width="3"/>
        </svg>
        <h3>Information Retrieval</h3>
        <p>Ranking, recommendation and sequential modeling</p>
      </div>
      <div>
        <svg viewBox="0 0 48 42" aria-hidden="true">
          <path d="m4 26 20 11 20-11M4 19l20 11 20-11"/><path d="m4 12 20-10 20 10-20 11Z" fill="#dbeaff"/><path d="M16 12h16m-8-4v8"/>
        </svg>
        <h3>Multimodal Large Language Models</h3>
        <p>Reasoning, acceleration, agents and applications</p>
      </div>
    </div>
  </section>
  <section>
    <div class="heading"><h2>Latest Publications</h2><a href="{{ '/publications/' | relative_url }}">View all <span aria-hidden="true">→</span></a></div>
    {% include legend.html %}
    {% for paper in site.data.papers limit:4 %}{% include paper.html paper=paper %}{% endfor %}
  </section>
  <section>
    <h2>Short Biography</h2>
    <p>I earned my PhD from Shanghai Jiao Tong University (SJTU) in September 2021 and completed my dual PhD at the University of Technology Sydney (UTS) in May 2022. I have published more than 15 papers in leading journals and conferences, with over 2,400 citations on <a href="{{ site.author.googlescholar }}">Google Scholar</a>.</p>
    <p>I have served on the program committees of ICML, NeurIPS, ICLR and KDD, and as a <a href="{{ '/service/' | relative_url }}">reviewer</a> for TPAMI, TNNLS, MLJ and TKDE.</p>
  </section>
  {% include experience.html %}
</div>
