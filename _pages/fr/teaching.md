---
layout: default
title: Enseignements
lang: fr
permalink: /fr/teaching/
translation_url: /teaching/
classes:
- portfolio-academic
- portfolio-teaching
author_profile: false
---

<main id="main" class="portfolio-shell portfolio-academic-shell">
  <header class="portfolio-academic-header">
    <h1>{{ page.title | escape }}</h1>
  </header>

  <section class="portfolio-section" aria-label="Cours">
    {% assign courses = site.teaching | where: "lang", page.lang | sort: "teaching_order" %}
    <ul class="portfolio-course-list">
      {% for course in courses %}
        <li>
          <a href="{{ course.url | relative_url }}">
            <span>{{ course.title | escape }}</span>
            <span aria-hidden="true">→</span>
          </a>
        </li>
      {% endfor %}
    </ul>
  </section>
</main>
