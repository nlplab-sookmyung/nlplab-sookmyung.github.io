---
layout: page
permalink: /people/
title: Members
description: members of the lab
nav: true
nav_order: 1
---

<style>
  /* Members page layout. Fonts, palette, nav and the page header come from
     assets/css/main.scss. */
  .people-section + .people-section {
    margin-top: clamp(4rem, 8vw, 6rem);
  }
  .people-group-title {
    margin: 0 0 2rem;
    font-size: clamp(1.5rem, 2.6vw, 2rem);
    font-weight: 700;
    letter-spacing: -0.02em;
  }

  /* names carry the Korean name in parentheses; it is set lighter */
  .people-name {
    margin: 0;
    font-weight: 700;
    letter-spacing: -0.02em;
    color: var(--ink);
  }
  .people-name__alt {
    font-family: var(--font-text);
    font-stretch: 100%;
    font-weight: 400;
    letter-spacing: 0;
    color: var(--text-3);
  }

  /* links: labelled pills */
  .people-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }
  .people-links a {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.45rem 0.9rem;
    border: 1.5px solid var(--mist);
    border-radius: 999px;
    font-family: var(--font-data);
    font-size: 0.8125rem;
    font-weight: 600;
    letter-spacing: 0.02em;
    color: var(--navy);
    text-decoration: none;
    transition:
      background-color 0.2s ease,
      border-color 0.2s ease,
      color 0.2s ease;
  }
  .people-links a i {
    font-size: 0.95rem;
  }
  .people-links a:hover {
    border-color: var(--ink);
    background: var(--ink);
    color: #fff;
  }

  /* the professor: portrait beside the details */
  .people-pi {
    display: grid;
    grid-template-columns: minmax(0, 17rem) minmax(0, 1fr);
    align-items: start;
    gap: 2.5rem clamp(2rem, 5vw, 4rem);
  }
  .people-pi figure,
  .people-card figure {
    margin: 0;
  }
  .people-pi img,
  .people-card img {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 5;
    object-fit: cover;
    border: 1px solid var(--mist); /* keeps the edge on white-backed photos */
    border-radius: 16px;
    background: var(--wash);
  }
  .people-pi .people-name {
    font-size: clamp(2rem, 3.6vw, 2.75rem);
    line-height: 1.1;
  }
  .people-pi .people-name__alt {
    font-family: inherit;
    font-stretch: inherit;
    font-weight: 500;
    color: var(--text-2);
  }
  .people-role,
  .people-address,
  .people-bio {
    font-family: var(--font-data);
    font-stretch: 100%;
  }
  .people-role {
    margin: 1.25rem 0 0;
    font-size: 1.0625rem;
    line-height: 1.55;
    color: var(--text-2);
  }
  .people-role strong {
    color: var(--ink);
  }
  .people-address {
    margin: 0.4rem 0 0;
    font-size: 0.9375rem;
    color: var(--text-3);
  }
  /* the gem colours every span and li; these follow their paragraph */
  .people-nowrap,
  ul.people-bio li {
    color: inherit;
  }
  .people-nowrap {
    white-space: nowrap;
  }
  .people-bio {
    margin: 1.5rem 0 0;
    padding: 1.25rem 0 0;
    border-top: 1px solid var(--mist);
    font-size: 0.9375rem;
    line-height: 1.8;
    color: var(--text-2);
  }
  /* the education lines, one per row */
  ul.people-bio {
    list-style: none;
  }
  .people-pi .people-links {
    margin-top: 1.75rem;
  }

  /* students: portrait grid */
  .people-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(13.5rem, 1fr));
    gap: 2.5rem 1.5rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }
  .people-card .people-photo {
    overflow: hidden;
    border-radius: 16px;
  }
  .people-card img {
    transition: transform 0.6s var(--ease-out-expo);
  }
  .people-card:hover img {
    transform: scale(1.035);
  }
  .people-card .people-name {
    margin-top: 1rem;
    font-size: 1.25rem;
    line-height: 1.25;
  }
  .people-card .people-name__alt {
    font-size: 0.9375rem;
  }
  .people-card .people-role,
  .people-card .people-bio {
    margin: 0.35rem 0 0;
    padding: 0;
    border: none;
    font-size: 0.9375rem;
    line-height: 1.55;
  }
  .people-card .people-links {
    margin-top: 0.9rem;
  }
  .people-card .people-links a {
    padding: 0.35rem 0.75rem;
    font-size: 0.75rem;
  }

  @media (max-width: 767.98px) {
    .people-pi {
      grid-template-columns: minmax(0, 1fr);
    }
    .people-pi .people-photo {
      max-width: 17rem;
    }
  }
  @media (max-width: 479.98px) {
    .people-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 2rem 1rem;
    }
    .people-card .people-name {
      font-size: 1.0625rem;
    }
  }
</style>

{%- comment -%} Splits "English Name (한글)" so the Korean name can be set lighter. {%- endcomment -%}
{% assign pi = site.data.people.pi %}
{% assign pi_name = pi.name | split: ' (' %}

<section class="people-section" aria-labelledby="people-pi-title">
  {% if pi.title %}<h2 class="people-group-title" id="people-pi-title">{{ pi.title }}</h2>{% endif %}
  <div class="people-pi">
    {% if pi.photo %}
      <div class="people-photo">
        {% assign pi_image_path = pi.photo | prepend: 'assets/img/' %}
        {% include figure.liquid loading="eager" path=pi_image_path class="img-fluid" alt=pi.name cache_bust=true %}
      </div>
    {% endif %}
    <div class="people-info">
      <h3 class="people-name">{{ pi_name[0] }}{% if pi_name[1] %} <span class="people-name__alt">({{ pi_name[1] }}</span>{% endif %}</h3>
      {% if pi.role %}<p class="people-role">{{ pi.role | replace: "Sookmyung Women's University", "<span class='people-nowrap'>Sookmyung Women's University</span>" }}</p>{% endif %}
      {% if pi.address %}<p class="people-address">{{ pi.address }}</p>{% endif %}
      {% if pi.bio %}
        {% assign bio_lines = pi.bio | split: '<br>' %}
        <ul class="people-bio">
          {% for line in bio_lines %}{% assign l = line | strip | remove_first: '- ' %}{% if l != '' %}<li>{{ l }}</li>{% endif %}{% endfor %}
        </ul>
      {% endif %}
      {% if pi.email or pi.homepage or pi.linkedin or pi.scholar %}
        <ul class="people-links">
          {% if pi.email %}<li><a href="mailto:{{ pi.email }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i><span>Email</span></a></li>{% endif %}
          {% if pi.homepage %}<li><a href="{{ pi.homepage }}" target="_blank" rel="noopener"><i class="fa-solid fa-globe" aria-hidden="true"></i><span>Homepage</span></a></li>{% endif %}
          {% if pi.linkedin %}<li><a href="{{ pi.linkedin }}" target="_blank" rel="noopener"><i class="fa-brands fa-linkedin" aria-hidden="true"></i><span>LinkedIn</span></a></li>{% endif %}
          {% if pi.scholar %}<li><a href="{{ pi.scholar }}" target="_blank" rel="noopener"><i class="ai ai-google-scholar" aria-hidden="true"></i><span>Google Scholar</span></a></li>{% endif %}
        </ul>
      {% endif %}
    </div>
  </div>
</section>

{% for group in site.data.people.student_groups %}
  {% if group.members and group.members.size > 0 %}
  <section class="people-section" aria-labelledby="people-group-{{ forloop.index }}">
    <h2 class="people-group-title" id="people-group-{{ forloop.index }}">{{ group.title }}</h2>
    <ul class="people-grid">
      {% for s in group.members %}
        {% assign s_name = s.name | split: ' (' %}
        <li class="people-card">
          {% if s.photo %}
            <div class="people-photo">
              {% assign s_image_path = s.photo | prepend: 'assets/img/' %}
              {% include figure.liquid path=s_image_path class="img-fluid" alt=s.name cache_bust=true %}
            </div>
          {% endif %}
          <h3 class="people-name">{{ s_name[0] }}{% if s_name[1] %} <span class="people-name__alt">({{ s_name[1] }}</span>{% endif %}</h3>
          {% if s.role %}<p class="people-role">{{ s.role }}</p>{% endif %}
          {% if s.bio %}<p class="people-bio">{{ s.bio }}</p>{% endif %}
          {% if s.email or s.homepage or s.github or s.scholar %}
            <ul class="people-links">
              {% if s.email %}<li><a href="mailto:{{ s.email }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i><span>Email</span></a></li>{% endif %}
              {% if s.homepage %}<li><a href="{{ s.homepage }}" target="_blank" rel="noopener"><i class="fa-solid fa-globe" aria-hidden="true"></i><span>Homepage</span></a></li>{% endif %}
              {% if s.github %}<li><a href="{{ s.github }}" target="_blank" rel="noopener"><i class="fa-brands fa-github" aria-hidden="true"></i><span>GitHub</span></a></li>{% endif %}
              {% if s.scholar %}<li><a href="{{ s.scholar }}" target="_blank" rel="noopener"><i class="ai ai-google-scholar" aria-hidden="true"></i><span>Scholar</span></a></li>{% endif %}
            </ul>
          {% endif %}
        </li>
      {% endfor %}
    </ul>
  </section>
  {% endif %}
{% endfor %}
