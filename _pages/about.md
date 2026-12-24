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

I spent about five years as a backend engineer, primarily building and running e-commerce and CRM services. Translating business rules into software made me curious about how those rules are chosen. That curiosity led me to industrial and systems engineering.

My research interests center on decision-making under uncertainty. I’m particularly interested in using simulation to compare operating strategies for supply chains and renewable energy systems when demand or power generation is difficult to predict.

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

<details class="foundation-details" markdown="1">
<summary>Engineering skills and research methods <span>View details</span></summary>

| Background     | Area                | Methods and tools                                                                   |
| -------------- | ------------------- | ----------------------------------------------------------------------------------- |
| Experience     | Backend development | Building and operating APIs with Java, Spring Boot, and Spring WebFlux              |
| Experience     | Event processing    | Kafka for event streams and Redis distributed locks to prevent duplicate processing |
| Experience     | Performance         | API profiling, SQL execution plans, indexing, and caching                           |
| Experience     | Service operations  | Planning, deploying, and maintaining production services                            |
| Research plans | Simulation          | Agent-based modeling, discrete-event simulation, and system dynamics                |
| Research plans | Digital twins       | Updating models with operational data and comparing outputs with observations       |
| Research plans | Optimization        | Testing staffing and equipment allocations under resource constraints               |
| Research plans | Model validation    | Calibration, sensitivity analysis, and reproducible experiments                     |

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

**[Data Consistency in High-Concurrency Events: A Redis Distributed Lock Case Study](https://www.youtube.com/watch?v=82dZiMYlQL0)**<br>
SIPE 4th Conference · Aug 2, 2025

How I used Redis distributed locks to prevent duplicate wins when multiple requests arrived at once.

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
