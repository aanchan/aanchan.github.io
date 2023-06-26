---
layout: page
title: projects
permalink: /projects/
description: Ongoing research projects
nav: true
nav_order: 2
display_categories: [speech]
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
{%- if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {%- for category in page.display_categories %}
  <h2 class="category">{{ category }}</h2>
  {%- assign categorized_projects = site.projects | where: "category", category -%}
  {%- assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
  {% endfor %}

{%- else -%}
<!-- Display projects without categories -->
  {%- assign sorted_projects = site.projects | sort: "importance" -%}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
{%- endif -%}
</div>

***Collaborators***
---
I have the fortune of working with some incredibly talented people. This is a working list!
- [Dr. Vinayak Abrol](https://sites.google.com/view/vinayakabrol/home)
- [Katelyn Eng](https://www.linkedin.com/in/katelyn-eng-606a5965/)
- [Ian Yip](https://www.linkedin.com/in/ian-yip-27bb19b9/)
- [Monideep Chakraborti](https://www.linkedin.com/in/monideepc/)
- [Sashankh Addanki](https://www.linkedin.com/in/sashankh-rao-addanki/)
- [Jordan Lewis](https://www.linkedin.com/in/jordan-lewis-492798228/)
- [Ziwei (Alex) Wang](https://www.linkedin.com/in/alexziweiwang/)
- [Jean Paul Mactal](https://www.linkedin.com/in/jean-paul-mactal-cpa-ca-mst-us-cpa-wa-758619b/)
- [Guoao Wei](https://www.linkedin.com/in/guoao-wei-85b8741b2/)
- [Yuhan Yue](https://www.linkedin.com/in/yuhan-yue-b619431b6/)
- [Jieyu Bu](https://www.linkedin.com/in/mia-jieyu-bu-27050225a/)
- Peter Liu
- Phong Tran