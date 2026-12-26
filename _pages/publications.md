---
layout: page
permalink: /publications/
title: Publications
description: Papers, preprints, and manuscripts on wireless localization, intelligent surfaces, modulation recognition, and vehicle networks.
nav: true
nav_order: 2
groups:
  - { status: published, title: Journal and conference papers, label: Published }
  - { status: accepted, title: Accepted papers, label: Accepted }
  - { status: under_review, title: Manuscripts under review, label: Under review }
  - { status: in_preparation, title: Manuscripts in preparation, label: In preparation }
  - { status: preprint, title: Preprints, label: Preprints }
  - { status: thesis, title: Thesis, label: Thesis }
---

{% for group in page.groups %}
{% capture count %}{% bibliography_count --query @*[status={{group.status}}] %}{% endcapture %}
{% if count == "0" %}{% continue %}{% endif %}
{% assign anchor = group.title | slugify %}
{% capture links %}{{ links }}<a href="#{{ anchor }}">{{ group.label }} ({{ count }})</a>{% endcapture %}
{% capture sections %}
{{ sections }}

<h2 id="{{ anchor }}">{{ group.title }}</h2>
<div class="publications">
{% bibliography --query @*[status={{group.status}}] --group_by none %}
</div>
{% endcapture %}
{% endfor %}

<nav class="publication-index" aria-label="Publication sections">{{ links }}</nav>

{{ sections }}
