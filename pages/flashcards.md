---
layout: collection-index
id: flashcards
title: Flashcards
permalink: /flashcards
---

{% for deck in site.flashcards -%}
  * [{{ deck.title }}]({{ deck.url }})
{% endfor %}
