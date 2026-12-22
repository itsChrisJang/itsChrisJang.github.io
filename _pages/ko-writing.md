---
layout: page
title: 발표와 기술 글
permalink: /ko/writing/
lang: ko
nav: false
nav_order: 4
description: 쇼핑몰의 동시성 문제와 성능 개선을 다룬 발표와 글
---

<link rel="alternate" hreflang="en" href="{{ site.url }}/writing/">
<link rel="stylesheet" href="{{ "/assets/css/academic.css" | relative_url }}?v=20261108-2">

<div class="page-tools"><span class="page-label">장준환</span><nav class="language-switch" aria-label="언어 선택"><a href="/writing/" lang="en" hreflang="en">EN</a><a href="/ko/writing/" lang="ko" hreflang="ko" aria-current="page">한국어</a></nav></div>

## 컨퍼런스 발표

### 대규모 동시성 이벤트에서의 데이터 정합성: Redis 분산 락 실전 적용기

제4회 SIPE 사담콘 · 2025.08.02

쇼핑몰 룰렛 이벤트에서 같은 사용자가 여러 번 당첨되는 문제가 있었습니다. Redis 분산 락과 정렬 집합(Sorted Set)을 이용해 요청을 순서대로 처리한 과정과, 요청이 몰릴 때 락 대기가 길어지는 문제를 다뤘습니다. Lua 스크립트, Kafka 대기열, 사전 토큰 발급 방식도 비교했습니다.

[발표 영상 보기](https://www.youtube.com/watch?v=82dZiMYlQL0) · [행사 소개](https://4th-sadamcon.sipe.team)

## 기술 글

### [Redis 캐시로 몰려드는 트래픽을 견디다 — 토니모리 공식몰 성능 개선기](https://tonymoly-tech.medium.com/redis-cache-tonymoly-performance-c5a5e18ae83c)

요청이 몰릴 때마다 같은 데이터를 반복해서 조회하는 부담을 줄이기 위해 캐시를 어떻게 구성했는지 정리했습니다.

### [Redis Lettuce로 구현하는 안전한 레디스 분산락 — 실시간 정합성 보장](https://tonymoly-tech.medium.com/redis-lettuce-distributed-lock-for-data-integrity-4bc5c8623f05)

여러 요청이 같은 데이터를 동시에 수정할 때 생기는 문제와 분산 락을 적용한 과정을 소개합니다.

### 토니모리 공식몰 API 응답 시간 개선기

[1편](https://chris-jang.medium.com/test-c0c0a158d72f)에서는 응답 시간이 길어지는 원인을 찾는 과정을, [2편](https://tonymoly-tech.medium.com/tonymoly-api-query-optimization-ae84a4ca4f8b)에서는 SQL 실행 계획을 분석하고 인덱스를 조정한 과정을 다룹니다.

[토니모리 기술 블로그](https://tonymoly-tech.medium.com) · [개인 블로그](https://chris-jang.medium.com/list/engineering-6507a77522cd)

{% if site.data.traffic.enabled and site.data.traffic.endpoint != empty %}
<script data-goatcounter="{{ site.data.traffic.endpoint | escape }}/count" async src="https://gc.zgo.at/count.js"></script>
{% endif %}

<script src="{{ "/assets/js/site-language.js" | relative_url }}?v=ko-copy-1" defer></script>
