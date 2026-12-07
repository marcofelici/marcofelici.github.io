---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---
{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

**Work in progress**

{% for item in site.data.work_in_progress %}
  {% include wip-item.html %}
{% endfor %}

**Publications**

{% for post in site.publications reversed %}
  {% include research-item.html %}
{% endfor %}

**Working papers**

{% for post in site.research reversed %}
  {% include research-item.html %}
{% endfor %}
