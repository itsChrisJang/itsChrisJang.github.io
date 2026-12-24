---
layout: page
title: 이력서
permalink: /ko/cv/
lang: ko
nav: false
nav_order: 5
description: 장준환 · 학력과 경력, 연구 계획
---

<link rel="alternate" hreflang="en" href="{{ site.url }}/cv/">
<link rel="stylesheet" href="{{ "/assets/css/academic.css" | relative_url }}?v=20261108-2">

<div class="page-tools"><span class="page-label">장준환</span><nav class="language-switch" aria-label="언어 선택"><a href="/cv/" lang="en" hreflang="en">EN</a><a href="/ko/cv/" lang="ko" hreflang="ko" aria-current="page">한국어</a></nav></div>

[이메일](mailto:qiiopasd1@gmail.com) · [GitHub](https://github.com/itsChrisJang) · [LinkedIn](https://www.linkedin.com/in/jun-hwan-jang-aa7567209/)  
서울

<button class="print-cv" type="button" onclick="window.print()">인쇄 / PDF 저장</button>

이커머스, CRM, 물류 분야에서 약 5년간 백엔드 시스템을 개발하고 운영했습니다. 관심 연구 분야는 디지털 트윈과 시뮬레이션 기반 최적화입니다.

## 학력

<div class="education-list">
{% for item in site.data.education %}
<div class="education-item">
  <div class="education-heading"><strong>{{ item.school_ko }}</strong>{% if item.period %}<span class="period">{{ item.period_ko | default: item.period }}</span>{% endif %}</div>
  <div>{{ item.program_ko }}</div>
  <div class="education-detail">{% if item.status_ko %}<span>{{ item.status_ko }}</span>{% endif %}{% if item.detail_ko %}{% if item.status_ko %} · {% endif %}{% if item.url %}<a href="{{ item.url }}">{{ item.detail_ko }}</a>{% else %}{{ item.detail_ko }}{% endif %}{% endif %}</div>
</div>
{% endfor %}
</div>

## 관심 연구 분야

디지털 트윈 · 시뮬레이션 기반 최적화 · 경영과학(OR)

공급망, 재생에너지 설비, 스마트팜의 운영 방안을 시뮬레이션으로 비교하는 데 관심이 있습니다.

## 개발 경험과 연구 계획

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

## 경력

<table>
<thead><tr><th scope="col">소속</th><th scope="col">기간</th></tr></thead>
<tbody>
{% for item in site.data.career %}
<tr><td>{{ item.company_ko }}</td><td>{{ item.period | replace: "Mar 2027 (expected)", "2027.03 (예정)" | replace: "Entered Sep 2025", "2025.09 입학" | replace: "Mar 2023 – Feb 2024", "2023.03 – 2024.02" | replace: "Mar 2024 – Jan 2026", "2024.03 – 2026.01" | replace: "Feb 2023 – Mar 2024", "2023.02 – 2024.03" | replace: "Sep 2022 – Oct 2022", "2022.09 – 2022.10" | replace: "Nov 2020 – Jul 2022", "2020.11 – 2022.07" | replace: "Present", "현재" }}</td></tr>
{% endfor %}
</tbody>
</table>

[회사별 주요 업무 보기 →](/ko/experience/)

## 논문

{% capture publication_list %}{% bibliography %}{% endcapture %}
{% assign publication_text = publication_list | strip_html | strip %}
{% if publication_text != empty %}
<div class="publications">{{ publication_list }}</div>
{% else %}
<div class="publication-empty">아직 공개된 논문이나 프리프린트가 없습니다.</div>
{% endif %}

## 발표

**[대규모 동시성 이벤트에서의 데이터 정합성: Redis 분산 락 실전 적용기](https://www.youtube.com/watch?v=82dZiMYlQL0)**

제4회 SIPE 사담콘 · 2025.08.02

## 자격증

- 정보처리기사 · 2024.06
- SQL개발자(SQLD) · 2021.04

## 멘토링과 커뮤니티 활동

<table>
<thead><tr><th scope="col">활동</th><th scope="col">역할</th><th scope="col">기간</th></tr></thead>
<tbody>
{% for item in site.data.community %}
<tr><td>{{ item.activity_ko }}</td><td>{{ item.role_ko }}</td><td>{{ item.period | replace: "Mar 2027 (expected)", "2027.03 (예정)" | replace: "Entered Sep 2025", "2025.09 입학" | replace: "Mar 2023 – Feb 2024", "2023.03 – 2024.02" | replace: "Mar 2024 – Jan 2026", "2024.03 – 2026.01" | replace: "Feb 2023 – Mar 2024", "2023.02 – 2024.03" | replace: "Sep 2022 – Oct 2022", "2022.09 – 2022.10" | replace: "Nov 2020 – Jul 2022", "2020.11 – 2022.07" | replace: "Present", "현재" }}</td></tr>
{% endfor %}
</tbody>
</table>

[발표와 기술 글](/ko/writing/)

{% if site.data.traffic.enabled and site.data.traffic.endpoint != empty %}
<script data-goatcounter="{{ site.data.traffic.endpoint | escape }}/count" async src="https://gc.zgo.at/count.js"></script>
{% endif %}

<script src="{{ "/assets/js/site-language.js" | relative_url }}?v=ko-copy-1" defer></script>
