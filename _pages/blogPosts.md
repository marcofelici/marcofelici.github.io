---
layout: archive
title: "Blog posts"
permalink: /blogPosts/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

{% assign blog_posts = site.blogPosts | sort: 'date' | reverse %}
{% for post in blog_posts %}
  {% include blog-post-item.html %}
{% endfor %}
