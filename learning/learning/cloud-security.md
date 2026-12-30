---
layout: page
title: Cloud Security
permalink: /learning/cloud-security/
---

클라우드 로그 및 보안 학습 기록입니다.

## 학습 순서

실제 수강 과정과 순서는 확인 후 등록합니다.

## 발행된 글

{% assign series_posts = site.posts | where: 'series', 'cloud-security' | sort: 'series_order' %}
{% for post in series_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) · 발행
{% else %}
아직 발행된 글이 없습니다.
{% endfor %}
