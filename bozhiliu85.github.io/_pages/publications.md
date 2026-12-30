---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

<p class="bz-scholar"><strong>Full publication record on <a href="https://scholar.google.com/citations?user=TcINOZwAAAAJ&hl=en">Google Scholar</a>.</strong></p>

{% assign pubs = site.publications | sort: "ord" | reverse %}
{% assign current_year = nil %}
{% for pub in pubs %}
  {% if pub.year != current_year %}
    {% unless forloop.first %}</ul>{% endunless %}
    <h2>{{ pub.year }}</h2>
    <ul class="bz-pub-list">
    {% assign current_year = pub.year %}
  {% endif %}
  <li class="bz-pub-item">
    {{ pub.authors }} <strong>{{ pub.title }}</strong>.{% if pub.venue %} <em>{{ pub.venue }}</em>.{% endif %}
    {% if pub.paperurl %}<a href="{{ pub.paperurl }}">Paper</a>{% endif %}
    {% if pub.project %}<a href="{{ pub.project | relative_url }}">Details</a>{% endif %}
  </li>
{% endfor %}
</ul>
