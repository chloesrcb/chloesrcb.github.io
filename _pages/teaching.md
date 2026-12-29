---
layout: default
title: "Teaching"
permalink: /teaching/
description: "Courses and teaching materials by Chloe Serre-Combe."
classes: [portfolio-academic, portfolio-teaching]
author_profile: false
---
<main id="main" class="portfolio-shell portfolio-academic-shell">
  <header class="portfolio-academic-header">
    <div>
      <h1>Teaching</h1>
      <p class="portfolio-academic-intro">Courses and teaching materials in statistics, mathematics and data analysis.</p>
    </div>
    <div class="portfolio-academic-topics" aria-label="Teaching subjects">
      <span>Statistics</span><span>Mathematics</span><span>Data science</span>
    </div>
  </header>

  <section class="portfolio-section" aria-labelledby="courses-heading">
    <div class="portfolio-section-head"><h2 id="courses-heading">Courses</h2></div>
    {% assign courses = site.teaching %}
    {% if courses == empty or courses == nil %}{% assign courses = site.teachings %}{% endif %}
    <div class="portfolio-course-grid">
      {% for course in courses %}
        {% assign topic = "Mathematics & statistics" %}
        {% assign motif = "motif-spatial" %}
        {% assign summary = "" %}
        {% if course.url contains "DataViz_IG4" %}
          {% assign topic = "Data analysis" %}{% assign motif = "motif-extremes" %}
          {% assign summary = "Statistics, linear regression, data visualisation, R and Shiny." %}
        {% elsif course.url contains "HAS202X" %}
          {% assign topic = "Linear algebra" %}{% assign motif = "motif-grid" %}
        {% elsif course.url contains "ModStat_IG3" %}
          {% assign topic = "Modelling & statistics" %}{% assign motif = "motif-spatial" %}
        {% elsif course.url contains "Proba_DO3" %}
          {% assign topic = "Probability & statistics" %}{% assign motif = "motif-climate" %}
        {% endif %}
        <article class="portfolio-course-card">
          <div class="portfolio-motif {{ motif }}" aria-hidden="true">{% if motif == "motif-extremes" %}<i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>{% endif %}</div>
          <div class="portfolio-feature-meta">{{ topic | escape }}</div>
          <h3><a href="{{ course.url | relative_url }}">{{ course.title | escape }}</a></h3>
          {% if summary != "" %}<p>{{ summary | escape }}</p>{% endif %}
          <a class="portfolio-button portfolio-button--outline" href="{{ course.url | relative_url }}">Course details <span aria-hidden="true">→</span></a>
        </article>
      {% endfor %}
    </div>
    {% if courses == empty or courses == nil %}<p>No courses available.</p>{% endif %}
  </section>
  <div class="portfolio-back"><a href="{{ '/' | relative_url }}">← Back to home</a><a href="{{ '/cv/' | relative_url }}">Curriculum vitae →</a></div>
</main>
