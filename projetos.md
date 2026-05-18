---
layout: page
title: Projetos
subtitle: Algumas das coisas que venho construindo.
lang: pt
permalink: /projetos/
---

<ul class="project-grid">
{%- for project in site.data.projects -%}
  <li class="project-card">
    <h3 class="project-card__title">{{ project.name }}</h3>
    <p class="project-card__desc">{{ project.description_pt }}</p>
    {%- if project.stack -%}
    <p class="project-card__desc"><strong>Stack:</strong> {{ project.stack | join: ", " }}</p>
    {%- endif -%}
    <p class="project-card__links">
      {%- if project.url -%}<a href="{{ project.url }}" target="_blank" rel="noopener">Ver projeto</a>{%- endif -%}
      {%- if project.source -%} · <a href="{{ project.source }}" target="_blank" rel="noopener">Código</a>{%- endif -%}
    </p>
  </li>
{%- endfor -%}
</ul>

Quer trocar uma ideia sobre algum desses projetos? [Me chame](/contato/).
