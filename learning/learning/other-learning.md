---
layout: page
title: Other Learning
permalink: /learning/other-learning/
---

그 밖의 기술 학습 기록입니다.

## 학습 순서

실제 수강 과정과 순서는 확인 후 등록합니다.

## 발행된 글

{% assign series_posts = site.posts | where: 'series', 'other-learning' | sort: 'series_order' %}
{% for post in series_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) · 발행
{% else %}
아직 발행된 글이 없습니다.
{% endfor %}
