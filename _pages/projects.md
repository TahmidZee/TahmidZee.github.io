---
layout: page
title: Projects
permalink: /projects/
description: Research implementations and earlier engineering projects.
nav: false
nav_order: 3
---

<ul class="project-list">
  {% for project in site.data.portfolio.featured_projects %}
    <li>
      <span class="project-label">{{ project.eyebrow }}</span>
      <h2><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h2>
      <p>{{ project.description }}</p>
      <p class="project-methods">{{ project.tags | join: ' · ' }}</p>
    </li>
  {% endfor %}
</ul>

## Earlier engineering projects

<ul class="project-list">
  {% for project in site.data.portfolio.earlier_projects %}
    <li>
      <h3><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
      <p>{{ project.description }}</p>
    </li>
  {% endfor %}
</ul>
