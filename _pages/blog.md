---
layout: default
title: blog
permalink: /blog/
tags: blog
---

{% include search-form.html %}

<table>
  <caption class="visually-hidden">{{ site.data.copy.post_table.all }}</caption>
  <thead class="visually-hidden">
    <tr><th scope="col">{{ site.data.copy.post_table.date }}</th><th scope="col">{{ site.data.copy.post_table.title }}</th></tr>
  </thead>
  <tbody>
{% for post in site.posts %}
  <tr>
    <td>{{ post.date | date: "%b %d %Y" }}</td><td><a href="{{ post.url }}">{{ post.title }}</a></td>
  </tr>
{% endfor %}
  </tbody>
</table>
