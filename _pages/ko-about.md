---
layout: about
title: 소개
permalink: /ko/
lang: ko
subtitle: 디지털 트윈 · 시뮬레이션 · 최적화
profile: false
selected_papers: false
social: true
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<link rel="alternate" hreflang="en" href="{{ site.url }}/">
<link rel="stylesheet" href="{{ "/assets/css/academic.css" | relative_url }}?v=20261108-2">

<div class="page-tools"><span class="page-label">장준환</span><nav class="language-switch" aria-label="언어 선택"><a href="/" lang="en" hreflang="en">EN</a><a href="/ko/" lang="ko" hreflang="ko" aria-current="page">한국어</a></nav></div>

<div class="academic-hero">
<div class="academic-hero-copy" markdown="1">

**주문이 두 배로 늘면 어디서부터 밀릴까요?**

디지털 트윈과 시뮬레이션으로 병목을 예측하고, 인력과 설비를 어떻게 배치하면 지연을 줄일 수 있을지 연구하고 싶습니다. 2027년 3월 **동국대학교 산업시스템공학과** [김소정 교수님 연구실](https://sites.google.com/site/sojungk8/)에서 석사과정을 시작합니다.

백엔드 개발자로 일하며 온라인 쇼핑몰에 Redis 캐시를 적용해 평균 응답 시간을 **27%** 줄였습니다.

<div class="academic-links"><a href="/ko/cv/">이력서 ↗</a><a href="/ko/publications/">논문 ↗</a><a href="https://github.com/itsChrisJang">GitHub ↗</a></div>

</div>
<img class="academic-portrait" src="/assets/img/chris.jpg" alt="Junhwan (Chris) Jang" width="168" height="168">
</div>

<nav class="section-links" aria-label="페이지 목차"><a href="#education">학력</a><a href="#research-interests">관심 연구 분야</a><a href="#publications">논문</a><a href="#industry-experience">경력</a></nav>

<h2 id="education">학력</h2>

<div class="education-list">
{% for item in site.data.education %}
<div class="education-item">
  <div class="education-heading"><strong>{{ item.school_ko }}</strong>{% if item.period %}<span class="period">{{ item.period_ko | default: item.period }}</span>{% endif %}</div>
  <div>{{ item.program_ko }}</div>
  <div class="education-detail">{% if item.status_ko %}<span>{{ item.status_ko }}</span>{% endif %}{% if item.detail_ko %}{% if item.status_ko %} · {% endif %}{% if item.url %}<a href="{{ item.url }}">{{ item.detail_ko }}</a>{% else %}{{ item.detail_ko }}{% endif %}{% endif %}</div>
</div>
{% endfor %}
</div>

<h2 id="research-interests">관심 연구 분야</h2>

<div class="research-grid">
<article class="research-card"><h3>디지털 트윈</h3><p>실제 주문량과 재고 변화를 가상 모델에 반영합니다.</p></article>
<article class="research-card"><h3>시뮬레이션</h3><p>주문량이 늘 때 재고와 배송 시간이 어떻게 달라지는지 실험합니다.</p></article>
<article class="research-card"><h3>최적화</h3><p>같은 인력과 설비로 대기 시간을 줄이는 배치 방안을 찾습니다.</p></article>
</div>

<h2 id="publications">논문</h2>

{% capture publication_list %}{% bibliography %}{% endcapture %}
{% assign publication_text = publication_list | strip_html | strip %}
{% if publication_text != empty %}
<div class="publications">{{ publication_list }}</div>
{% else %}
<div class="publication-empty">아직 공개된 논문이나 프리프린트가 없습니다.</div>
{% endif %}

[논문 목록 보기 →](/ko/publications/)

## 개발 경험과 연구 계획

실무에서는 API 응답 시간과 SQL 실행 계획을 분석해 지연 원인을 찾았습니다. 대학원에서는 시뮬레이션으로 예측한 대기 시간이 실제 관측값과 얼마나 일치하는지 검증하고 싶습니다.

<details class="foundation-details" markdown="1">
<summary>주요 기술과 연구 방법 <span>실무 경험과 연구 계획 보기</span></summary>

| 구분      | 분야        | 주요 내용                                                                         |
| --------- | ----------- | --------------------------------------------------------------------------------- |
| 실무 경험 | 백엔드 개발 | Java, Spring Boot, Spring WebFlux로 API 설계 및 서비스 운영                       |
| 실무 경험 | 이벤트 처리 | Kafka로 이벤트 처리, Redis 분산 락으로 중복 처리 방지                             |
| 실무 경험 | 성능 개선   | API 응답 시간 측정, SQL 실행 계획 분석, 인덱스와 캐시 최적화                      |
| 실무 경험 | 서비스 운영 | 제품 기획부터 배포와 운영까지 전 과정 참여                                        |
| 연구 계획 | 시뮬레이션  | 에이전트 기반 모델링, 이산사건 시뮬레이션, 시스템 다이내믹스를 문제에 맞게 적용   |
| 연구 계획 | 디지털 트윈 | 실제 운영 데이터를 모델에 반영하고 관측값과 모의실험 결과 비교                    |
| 연구 계획 | 최적화      | 인력과 설비가 한정된 상황에서 여러 운영 방안을 비교해 최적의 배치 탐색            |
| 연구 계획 | 모델 검증   | 관측값을 바탕으로 모델을 보정하고, 입력값에 따른 결과의 변화와 실험의 재현성 확인 |

</details>

<h2 id="industry-experience">경력</h2>

<div class="career-list">
{% for item in site.data.career %}
<div class="career-item">
<div class="education-heading"><strong>{{ item.company_ko }}</strong><span class="period">{{ item.period | replace: "Mar 2027 (expected)", "2027.03 (예정)" | replace: "Entered Sep 2025", "2025.09 입학" | replace: "Mar 2023 – Feb 2024", "2023.03 – 2024.02" | replace: "Mar 2024 – Jan 2026", "2024.03 – 2026.01" | replace: "Feb 2023 – Mar 2024", "2023.02 – 2024.03" | replace: "Sep 2022 – Oct 2022", "2022.09 – 2022.10" | replace: "Nov 2020 – Jul 2022", "2020.11 – 2022.07" | replace: "Present", "현재" }}</span></div>
<p>{{ item.summary_ko }}</p>
</div>
{% endfor %}
</div>

[회사별 주요 업무와 멘토링 활동 보기 →](/ko/experience/)

## 발표와 기술 글

**[대규모 동시성 이벤트에서의 데이터 정합성: Redis 분산 락 실전 적용기](https://www.youtube.com/watch?v=82dZiMYlQL0)**

제4회 SIPE 사담콘 · 2025.08.02

룰렛 이벤트에서 중복 당첨이 발생한 원인을 짚고, 참여 요청을 순서대로 처리하기 위해 Redis 분산 락을 적용한 과정을 소개했습니다.

[발표와 기술 글 보기 →](/ko/writing/)

{% if site.data.traffic.enabled and site.data.traffic.endpoint != empty %}
<script data-goatcounter="{{ site.data.traffic.endpoint | escape }}/count" async src="https://gc.zgo.at/count.js"></script>
{% endif %}

{% if site.data.traffic.enabled and site.data.traffic.endpoint != empty %}
<section class="site-traffic" aria-labelledby="traffic-heading" data-traffic-endpoint="{{ site.data.traffic.endpoint | escape }}">
<h2 id="traffic-heading">방문 통계</h2>
<div class="traffic-grid">
<div><span>오늘</span><strong data-count="today">—</strong></div>
<div><span>최근 7일</span><strong data-count="week">—</strong></div>
<div><span>전체</span><strong data-count="total">—</strong></div>
</div>
<p class="traffic-note" role="status">한국 시간 기준으로 집계하며, 방문 수가 반영되기까지 최대 4시간이 걸립니다.</p>
<noscript>방문 통계를 보려면 JavaScript가 필요합니다.</noscript>
</section>
{% endif %}

<script src="{{ "/assets/js/traffic.js" | relative_url }}?v=20261108-2" defer></script>

<script src="{{ "/assets/js/site-language.js" | relative_url }}?v=ko-copy-1" defer></script>
