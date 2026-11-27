---
layout: default
title: Writing
permalink: /writing/
wide: true
---

{% assign years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
<div class="writing-layout">
  <nav class="year-sidebar">
    <ul>
      {% for year in years %}
      <li><a href="#y{{ year.name }}">{{ year.name }}</a></li>
      {% endfor %}
    </ul>
  </nav>

  <div class="writing-posts">
    <h1>Writing</h1>

    <p>I love to yap. So here's a place to just ramble things I've learned and what God has been working in my life as an encouragement to others.</p>

    {% for year in years %}
    <h2 id="y{{ year.name }}">{{ year.name }}</h2>
    <ul class="post-list">
      {% for post in year.items %}
      <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a>{% if post.description %}: {{ post.description }}{% endif %}</li>
      {% endfor %}
    </ul>
    {% endfor %}
  </div>
</div>
