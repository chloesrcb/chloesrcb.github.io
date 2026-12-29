---
layout: default
title: "Teaching"
permalink: /teaching/
classes: [portfolio-academic, portfolio-teaching]
author_profile: false
---

<main id="main" class="portfolio-shell portfolio-academic-shell">

  <header class="portfolio-academic-header">
    <h1>Teaching</h1>
  </header>

  <section class="portfolio-section" aria-label="Courses">

    <ul class="portfolio-course-list">
      {% for course in site.teaching %}
        <li>
          <a href="{{ course.url | relative_url }}">
            <span>{{ course.title }}</span>
            <span aria-hidden="true">→</span>
          </a>
        </li>
      {% endfor %}
    </ul>

  </section>

</main>