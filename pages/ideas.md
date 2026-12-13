---
layout: collection-index
id: ideas
title: Ideas
permalink: /ideas
---

{% for idea in site.ideas -%}
  [{{ idea.title }}]({{ idea.url }})

  {{ idea.excerpt }}
{% endfor %}
