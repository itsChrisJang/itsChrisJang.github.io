---
layout: page
title: CV
permalink: /cv/
nav: true
nav_order: 5
description: Junhwan (Chris) Jang · Research interests and engineering experience
---

<link rel="alternate" hreflang="ko" href="{{ site.url }}/ko/cv/">
<link rel="stylesheet" href="{{ "/assets/css/academic.css" | relative_url }}?v=20261108-2">

<div class="page-tools"><span aria-hidden="true"></span><nav class="language-switch" aria-label="Language"><a href="/cv/" lang="en" hreflang="en" aria-current="page">EN</a><a href="/ko/cv/" lang="ko" hreflang="ko">한국어</a></nav></div>

[Email](mailto:qiiopasd1@gmail.com) · [GitHub](https://github.com/itsChrisJang) · [LinkedIn](https://www.linkedin.com/in/jun-hwan-jang-aa7567209/)  
Seoul, South Korea

<button class="print-cv" type="button" onclick="window.print()">Print / Save as PDF</button>

Backend engineer with about five years of experience developing and maintaining systems for e-commerce, CRM, and logistics. Research interests include digital twins and simulation-based optimization.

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

Digital twins · Simulation-based optimization · Multi-paradigm simulation · Operations research

I’m interested in using simulation to compare operating strategies for supply chains, renewable energy systems, and smart farms.

## Software Engineering Foundation & Research Plans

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

## Professional Experience

<table>
<thead><tr><th scope="col">Organization</th><th scope="col">Period</th></tr></thead>
<tbody>
{% for item in site.data.career %}
<tr><td>{{ item.company }}</td><td>{{ item.period }}</td></tr>
{% endfor %}
</tbody>
</table>

[Selected work and responsibilities →](/experience/)

## Publications

{% capture publication_list %}{% bibliography %}{% endcapture %}
{% assign publication_text = publication_list | strip_html | strip %}
{% if publication_text != empty %}
<div class="publications">{{ publication_list }}</div>
{% else %}
<div class="publication-empty">Research papers and preprints will be listed here as they become publicly available.</div>
{% endif %}

## Presentation

**[Data Consistency in High-Concurrency Events: A Redis Distributed Lock Case Study](https://www.youtube.com/watch?v=82dZiMYlQL0)**<br>
SIPE 4th Conference · Aug 2, 2025

## Certifications

- Engineer Information Processing · Jun 2024
- SQL Developer (SQLD) · Apr 2021

## Mentoring & Community

<table>
<thead><tr><th scope="col">Activity</th><th scope="col">Role</th><th scope="col">Period</th></tr></thead>
<tbody>
{% for item in site.data.community %}
<tr><td>{{ item.activity }}</td><td>{{ item.role }}</td><td>{{ item.period }}</td></tr>
{% endfor %}
</tbody>
</table>

[Writing & talks](/writing/)

{% if site.data.traffic.enabled and site.data.traffic.endpoint != empty %}
<script data-goatcounter="{{ site.data.traffic.endpoint | escape }}/count" async src="https://gc.zgo.at/count.js"></script>
{% endif %}

<script src="{{ "/assets/js/site-language.js" | relative_url }}?v=20261108-2" defer></script>
