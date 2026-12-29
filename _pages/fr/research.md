---
layout: default
title: Recherche
permalink: /fr/research/
lang: fr
translation_url: /research/
description: Modélisation statistique des précipitations, des extrêmes et de la dépendance spatio-temporelle.
classes:
- portfolio-academic
- portfolio-research
author_profile: false
---
{% assign research_en = site.pages | where: "permalink", "/research/" | first %}
{% unless research_en %}{% assign research_en = site.pages | where: "url", "/research/" | first %}{% endunless %}
{% if research_en and research_en.thesis %}
<main id="main" class="portfolio-shell portfolio-academic-shell">
  <header class="portfolio-academic-header">
    <div>
      <h1>Recherche</h1>
      <p class="portfolio-academic-intro">Modélisation statistique des précipitations à haute résolution, des extrêmes et de la dépendance spatio-temporelle.</p>
    </div>
    <div class="portfolio-academic-topics" aria-label="Thèmes de recherche">
      <span>Théorie des valeurs extrêmes</span><span>Géostatistique</span><span>Sciences du climat</span>
    </div>
  </header>
  <nav class="portfolio-cv-nav portfolio-academic-nav" aria-label="Sur cette page">
    <a href="#phd-thesis">Thèse de doctorat</a><a href="#publications">Publications</a><a href="#talks">Communications</a>
  </nav>

  <section class="portfolio-section" id="phd-thesis" aria-labelledby="thesis-heading">
    <div class="portfolio-section-head"><h2 id="thesis-heading">Thèse de doctorat</h2></div>
    <article class="portfolio-feature portfolio-academic-thesis">
      <div class="portfolio-feature-meta">2026 · {% include portfolio-fr-text.html text=research_en.thesis.defense %}</div>
      <h3>{{ research_en.thesis.title | escape }}</h3>
      <p>{{ research_en.thesis.authors | escape }}<br>{% include portfolio-fr-text.html text=research_en.thesis.venue %}</p>
      <div class="portfolio-doc-links">
        {% for link in research_en.thesis.links %}
          {% if link.url contains '://' %}{% assign target = link.url %}{% else %}{% assign target = link.url | relative_url %}{% endif %}
          <a class="portfolio-button {% if forloop.first %}portfolio-button--primary{% else %}portfolio-button--outline{% endif %}" href="{{ target | escape }}">{% include portfolio-fr-text.html text=link.label %} <span aria-hidden="true">↗</span></a>
        {% endfor %}
      </div>
    </article>
  </section>

  <section class="portfolio-section" id="publications" aria-labelledby="pub-heading">
    <div class="portfolio-section-head"><h2 id="pub-heading">Publications</h2></div>
    <h3 class="portfolio-academic-subheading" id="preprint">Prépublication</h3>
    <div class="portfolio-publications">
      {% for item in research_en.preprints %}
        <article class="portfolio-publication">
          <div class="portfolio-pub-date">{% include portfolio-fr-text.html text=item.date %}</div>
          <div class="portfolio-pub-body">
            <h4>{{ item.title | escape }}</h4>
            <p class="portfolio-pub-authors">{{ item.authors | escape }}</p>
            <p class="portfolio-pub-venue">{% include portfolio-fr-text.html text=item.venue %}</p>
            <div class="portfolio-doc-links">
              {% for link in item.links %}<a class="portfolio-doc-link" href="{{ link.url | escape }}">{% include portfolio-fr-text.html text=link.label %} ↗</a>{% endfor %}
            </div>
          </div>
        </article>
      {% endfor %}
    </div>
    <h3 class="portfolio-academic-subheading" id="in-proceedings-of-conferences">Actes de conférences</h3>
    <div class="portfolio-publications">
      {% for item in research_en.proceedings %}
        <article class="portfolio-publication">
          <div class="portfolio-pub-date">{% include portfolio-fr-text.html text=item.date %}</div>
          <div class="portfolio-pub-body">
            <h4>{{ item.title | escape }}</h4>
            <p class="portfolio-pub-authors">{{ item.authors | escape }}</p>
            <p class="portfolio-pub-venue">{% include portfolio-fr-text.html text=item.venue %}</p>
            <div class="portfolio-doc-links">
              {% for link in item.links %}<a class="portfolio-doc-link" href="{{ link.url | relative_url | escape }}">{% include portfolio-fr-text.html text=link.label %} ↗</a>{% endfor %}
            </div>
          </div>
        </article>
      {% endfor %}
    </div>
  </section>

  <section class="portfolio-section" id="talks" aria-labelledby="talks-heading">
    <div class="portfolio-section-head"><h2 id="talks-heading">Communications scientifiques</h2></div>
    {% assign years = research_en.talks | group_by: "year" %}
    {% for year in years %}
      <div class="portfolio-talk-year">
        <h3>{{ year.name | escape }}</h3>
        <div class="portfolio-timeline portfolio-talk-timeline">
          {% for item in year.items %}
            <article class="portfolio-timeline-item">
              <div class="portfolio-years">{% include portfolio-fr-text.html text=item.date %}</div>
              <div class="portfolio-timeline-content">
                <h4>{% if item.event_url %}<a href="{{ item.event_url | escape }}">{% include portfolio-fr-text.html text=item.event %}</a>{% else %}{% include portfolio-fr-text.html text=item.event %}{% endif %}</h4>
                <p class="portfolio-talk-title">{{ item.title | escape }}</p>
                <p class="portfolio-timeline-place">{% include portfolio-fr-text.html text=item.venue %}</p>
                <div class="portfolio-doc-links">
                  {% for link in item.links %}<a class="portfolio-doc-link" href="{{ link.url | relative_url | escape }}">{% include portfolio-fr-text.html text=link.label %} ↗</a>{% endfor %}
                </div>
              </div>
            </article>
          {% endfor %}
        </div>
      </div>
    {% endfor %}
  </section>
  <div class="portfolio-back"><a href="{{ '/fr/' | relative_url }}">← Retour à l’accueil</a><a href="{{ '/fr/cv/' | relative_url }}">Curriculum vitae →</a></div>
</main>
{% else %}
<main id="main" class="portfolio-shell">
  <h1>Recherche</h1>
  <p>Les données de recherche sont momentanément indisponibles en français. <a href="{{ '/research/' | relative_url }}">Consulter la version anglaise</a>.</p>
</main>
{% endif %}
