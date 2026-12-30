---
layout: page
icon: fas fa-code
title: Projects
order: 3
permalink: /projects/
---

독립 프로젝트의 설계와 검증 결과를 기록합니다.

{% for post in site.categories.Projects %}
- [{{ post.title }}]({{ post.url | relative_url }})
{% else %}
아직 공개된 글이 없습니다.
{% endfor %}
