---
layout: page
title: Threat Insights
icon: fas fa-crosshairs
order: 1.5
permalink: /threat-insights/
---

최신 위협을 Detection Engineering 관점에서 해석합니다. 뉴스 요약에 그치지 않고, 공격 행위가 어떤 데이터로 관측되며 어디까지 탐지할 수 있는지 살핍니다.

- 최신 위협 동향과 APT·랜섬웨어의 주요 행위, 신규 취약점 악용 동향
- MITRE ATT&CK 기반 TTP와 Endpoint·Network·Cloud Telemetry
- 기존 탐지 방식의 한계, 신규 탐지 가능성, 관련 기술 및 연구

## 발행된 글

{% assign entries = site.categories['Threat Insights'] | where_exp: 'entry', 'entry.hidden != true' | sort: 'date' | reverse %}
{% for post in entries %}
- [{{ post.title }}]({{ post.url | relative_url }}) · {{ post.date | date: '%Y-%m-%d' }}
{% else %}
아직 발행된 위협 분석 글이 없습니다.
{% endfor %}
