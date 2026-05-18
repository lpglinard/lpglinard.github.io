---
layout: page
title: Projects
subtitle: A few of the things I've been building.
lang: en
permalink: /en/projects/
---

<ul class="project-grid">
{%- for project in site.data.projects -%}
  <li class="project-card">
    <h3 class="project-card__title">{{ project.name }}</h3>
    <p class="project-card__desc">{{ project.description_en | default: project.description_pt }}</p>
    {%- if project.stack -%}
    <p class="project-card__desc"><strong>Stack:</strong> {{ project.stack | join: ", " }}</p>
    {%- endif -%}
    <p class="project-card__links">
      {%- if project.url -%}<a href="{{ project.url }}" target="_blank" rel="noopener">View project</a>{%- endif -%}
      {%- if project.source -%} · <a href="{{ project.source }}" target="_blank" rel="noopener">Source</a>{%- endif -%}
    </p>
  </li>
{%- endfor -%}
</ul>

Want to chat about any of these? [Get in touch](/en/contact/).
