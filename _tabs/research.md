---
layout: page
icon: fas fa-magnifying-glass
title: Research
order: 2
permalink: /research/
---

Detection Engineering, Threat Hunting, Threat Intelligence, Detection Validation 및 Telemetry 연구를 다룹니다.

{% for post in site.categories.Research %}
- [{{ post.title }}]({{ post.url | relative_url }})
{% else %}
아직 공개된 글이 없습니다.
{% endfor %}
