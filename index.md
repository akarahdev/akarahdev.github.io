---
layout: home
---

Welcome to `akarah.dev`!
tstststs

{% for post in site.posts %}

## [{{post.title}}](.{{post.url}})
{{ post.content | strip_html | truncatewords: 15 }}

{% endfor %}