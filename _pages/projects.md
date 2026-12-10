---
layout: page
title: "Research & Projects"
nav_icon: "🛰️"
permalink: /projects/
description:
nav: true
nav_order: 3
display_categories: [Research Topics]
horizontal: false
---

<div class="projects">

  <!-- RESEARCH SECTION -->

  <h2 class="category" id="research">Research</h2>

  {% assign research = site.projects | where: "category", "Research Topics" | sort: "importance" %}

  <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3">

    {% for project in research %}
      {% include projects.liquid %}
    {% endfor %}

  </div>

  <!-- SECTION DIVIDER -->

  <hr style="margin-top: 50px; margin-bottom: 40px;">

  <!-- PROJECTS SECTION -->

  <h2 class="category" id="projects">Projects</h2>

  {% assign research_projects = site.projects | where: "category", "Research Projects" | sort: "importance" %}

  {% if research_projects.size > 0 %}

    <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3">

      {% for project in research_projects %}
        {% include projects.liquid %}
      {% endfor %}

    </div>

  {% else %}

    <p style="color: var(--global-text-color-light);">
      Research projects will be added soon.
    </p>

  {% endif %}

</div>
