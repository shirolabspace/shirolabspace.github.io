---
layout: page
icon: fas fa-magnifying-glass
title: Research
order: 2
permalink: /research/
---

직접 정의한 기술적 문제와 의문을 바탕으로 독립적인 분석, 실험과 검증 결과를 기록합니다. 최신 위협 동향을 다루는 글은 [Threat Insights]({{ "/threat-insights/" | relative_url }})에서 확인할 수 있습니다.

{% for post in site.categories.Research %}
- [{{ post.title }}]({{ post.url | relative_url }})
{% else %}
아직 공개된 글이 없습니다.
{% endfor %}
