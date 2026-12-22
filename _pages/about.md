---
layout: about
title: About
permalink: /
subtitle: Digital Twins · Simulation · Optimization
profile: false
selected_papers: false
social: true
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<link rel="alternate" hreflang="ko" href="{{ site.url }}/ko/">
<link rel="stylesheet" href="{{ "/assets/css/academic.css" | relative_url }}?v=20261108-2">

<div class="page-tools"><span aria-hidden="true"></span><nav class="language-switch" aria-label="Language"><a href="/" lang="en" hreflang="en" aria-current="page">EN</a><a href="/ko/" lang="ko" hreflang="ko">한국어</a></nav></div>

<div class="academic-hero">
<div class="academic-hero-copy" markdown="1">

I’ll begin my master’s in Industrial and Systems Engineering at **Dongguk University** in March 2027. I plan to study digital twins and simulation-based optimization in [Prof. Sojung Kim’s lab](https://sites.google.com/site/sojungk8/).

I previously built backend services for e-commerce and messaging platforms.

<div class="academic-links"><a href="/cv/">Curriculum Vitae ↗</a><a href="/publications/">Publications ↗</a><a href="https://github.com/itsChrisJang">GitHub ↗</a></div>

</div>
<img class="academic-portrait" src="/assets/img/chris.jpg" alt="Junhwan (Chris) Jang" width="168" height="168">
</div>

<nav class="section-links" aria-label="On this page"><a href="#education">Education</a><a href="#research-interests">Research</a><a href="#publications">Publications</a><a href="#industry-experience">Experience</a></nav>

## Education

<div class="education-list">
{% for item in site.data.education %}
<div class="education-item">
  <div class="education-heading"><strong>{{ item.school }}</strong>{% if item.period %}<span class="period">{{ item.period }}</span>{% endif %}</div>
  <div>{{ item.program }}</div>
  <div class="education-detail">{% if item.status %}<span>{{ item.status }}</span>{% endif %}{% if item.detail %}{% if item.status %} · {% endif %}{% if item.url %}<a href="{{ item.url }}">{{ item.detail }}</a>{% else %}{{ item.detail }}{% endif %}{% endif %}</div>
</div>
{% endfor %}
</div>

## Research Interests

<div class="research-grid">
<article class="research-card"><h3>Digital Twins</h3><p>Using operational data to keep a virtual model in sync with a physical system.</p></article>
<article class="research-card"><h3>Simulation</h3><p>Testing how changes in demand affect inventory and delivery times.</p></article>
<article class="research-card"><h3>Optimization</h3><p>Finding ways to allocate staff and equipment to reduce wait times.</p></article>
</div>

## Publications

{% capture publication_list %}{% bibliography %}{% endcapture %}
{% assign publication_text = publication_list | strip_html | strip %}
{% if publication_text != empty %}
<div class="publications">{{ publication_list }}</div>
{% else %}
<div class="publication-empty">Research papers and preprints will be listed here as they become publicly available.</div>
{% endif %}

[View publication record →](/publications/)

## Engineering Experience & Research Plans

In industry, I measured API response times to locate bottlenecks. In graduate school, I want to use simulation to predict the effects of operational changes.

<details class="foundation-details" markdown="1">
<summary>Software Engineering Foundation <span>Technical experience and research plans</span></summary>

| Capability                        | Foundation & development focus                                                              | Research application                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| System implementation             | Java, Spring Boot, Spring WebFlux; service design and operation                             | Implementing system interfaces and the software infrastructure around simulation models     |
| Event and state management        | Redis, Kafka, concurrency control, distributed locks                                        | Handling events and maintaining consistent system state in data-connected applications      |
| Performance evaluation            | API profiling, SQL execution plans, indexing, caching                                       | Measuring runtime behavior, locating bottlenecks, and comparing implementation alternatives |
| Experiment delivery               | Product planning, deployment, and operation                                                 | Turning models and decision-support ideas into usable software prototypes                   |
| Simulation model implementation   | Planned lab development: agent-based models, discrete-event simulation, and system dynamics | Translating system assumptions into executable models                                       |
| Digital-twin data integration     | Planned lab development: connecting operational data with model state                       | Keeping virtual system representations aligned with observed behavior                       |
| Optimization algorithms           | Planned lab development: simulation-based optimization and scenario search                  | Evaluating operational alternatives under constraints and uncertainty                       |
| Research experiments & validation | Planned lab development: calibration, sensitivity analysis, and reproducible experiments    | Testing model credibility and comparing outcomes systematically                             |

</details>

## Industry Experience

<div class="career-list">
{% for item in site.data.career %}
<div class="career-item">
<div class="education-heading"><strong>{{ item.company }}</strong><span class="period">{{ item.period }}</span></div>
<p>{{ item.summary }}</p>
</div>
{% endfor %}
</div>

[Full experience & mentoring →](/experience/)

## Talks & Writing

**Data Consistency in High-Concurrency Events: A Redis Distributed Lock Case Study**  
SIPE 4th Conference · Aug 2, 2025

Production lessons on race conditions, fair access, atomic operations, and the tradeoffs of lock-based designs.

[Talks, engineering articles & resources →](/writing/)

{% if site.data.traffic.enabled and site.data.traffic.endpoint != empty %}
<script data-goatcounter="{{ site.data.traffic.endpoint | escape }}/count" async src="https://gc.zgo.at/count.js"></script>
{% endif %}

{% if site.data.traffic.enabled and site.data.traffic.endpoint != empty %}
<section class="site-traffic" aria-labelledby="traffic-heading" data-traffic-endpoint="{{ site.data.traffic.endpoint | escape }}">
<h2 id="traffic-heading">Site Visits</h2>
<div class="traffic-grid">
<div><span>Today</span><strong data-count="today">—</strong></div>
<div><span>Last 7 days</span><strong data-count="week">—</strong></div>
<div><span>All time</span><strong data-count="total">—</strong></div>
</div>
<p class="traffic-note" role="status">Visits are counted in Korea Standard Time. Updates may be delayed by up to four hours.</p>
<noscript>Visit statistics require JavaScript.</noscript>
</section>
{% endif %}

<script src="{{ "/assets/js/traffic.js" | relative_url }}?v=20261108-2" defer></script>

<script src="{{ "/assets/js/site-language.js" | relative_url }}?v=20261108-2" defer></script>
