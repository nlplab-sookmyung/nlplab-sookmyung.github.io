---
layout: default
title: about
permalink: /
description: SMU-NLP is the Natural Language Processing Lab at Sookmyung Women's University in Seoul, working on AI agents, language model evaluation, data and benchmarks, retrieval and RAG, and multilingual NLP.

announcements:
  enabled: true
  scrollable: false
  limit: 5 # number of news items on the home page
---

{%- comment -%}
  Home page. Styles live in assets/css/main.scss (the "Home page" section).
  Research areas come from _data/research.yml (one box each); news from _news/.
{%- endcomment -%}
{%- capture arrow -%}<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.25" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M5 12h14M13 6l6 6-6 6"/></svg>{%- endcapture -%}
{%- capture arrow_down -%}<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.25" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M12 5v14M6 13l6 6 6-6"/></svg>{%- endcapture -%}
{%- assign lab_email = 'hyns.moon@sookmyung.ac.kr' -%}
{%- assign areas = site.data.research.areas -%}

<div class="lab-home">

<section class="lab-hero" aria-label="SMU-NLP">
  <div class="lab-hero__sign">
    <h1 class="lab-wordmark"><span class="sr-only">SMU-NLP</span><span aria-hidden="true"><span class="lab-char" style="--i: 0">S</span><span class="lab-char" style="--i: 1">M</span><span class="lab-char" style="--i: 2">U</span><span class="lab-char" style="--i: 3">-</span><span class="lab-char" style="--i: 4">N</span><span class="lab-char" style="--i: 5">L</span><span class="lab-char" style="--i: 6">P</span></span></h1>
  </div>
  <div class="lab-intro">
    {%- comment -%} Each .lab-keep is a phrase that stays on one line (see main.scss). {%- endcomment %}
    <p><span class="lab-keep">We study how</span> <span class="lab-keep">language models</span> <span class="lab-keep">act as agents,</span> <span class="lab-keep">retrieve information,</span> <span class="lab-keep">and work across languages.</span> <span class="lab-keep">Central to our work</span> <span class="lab-keep">is designing</span> <span class="lab-keep">benchmarks</span> <span class="lab-keep">and evaluation methods</span> <span class="lab-keep">to understand</span> <span class="lab-keep">what these systems</span> <span class="lab-keep">actually do well</span> <span class="lab-keep">and where they still fall short.</span></p>
    <a class="lab-exit" href="#contact"><span class="lab-exit__label">Contact us</span><span class="lab-exit__icon">{{ arrow_down }}</span></a>
  </div>
</section>

<div class="lab-band">
  <span>Natural Language Processing Lab</span>
  <span>Sookmyung Women's University · Seoul</span>
</div>

<section class="lab-section lab-research" id="research" aria-labelledby="research-heading">
  <div class="lab-section__head lab-section__head--stack">
    <h2 id="research-heading">What we work on</h2>
    <p>Five research areas centered on natural language processing.</p>
  </div>
  <ul class="lab-areas">
    {%- for area in areas %}
    <li class="lab-area" style="--i: {{ forloop.index0 }}">
      <h3>{{ area.title }}</h3>
      <p class="lab-area__summary">{{ area.summary }}</p>
      <p class="lab-area__detail">{{ area.detail }}</p>
    </li>
    {%- endfor %}
    <li class="lab-area lab-area--more" style="--i: {{ areas.size }}">
      <p>Beyond these five, we work across the whole of natural language processing.</p>
      <a class="lab-more" href="{{ '/publications/' | relative_url }}">All publications {{ arrow }}</a>
    </li>
  </ul>
</section>

<section class="lab-section" aria-labelledby="news-heading">
  <div class="lab-section__head">
    <h2 id="news-heading">Latest news</h2>
    <a class="lab-more" href="{{ '/news/' | relative_url }}">All news {{ arrow }}</a>
  </div>
  {% include news.liquid limit=true %}
</section>

<section class="lab-contact" id="contact" aria-labelledby="contact-heading">
  <h2 id="contact-heading">Contact us</h2>
  <div>
    <p><span class="lab-keep">For inquiries about</span> <span class="lab-keep">joining the lab</span> <span class="lab-keep">or collaborating with us,</span> <span class="lab-keep">please reach out by email.</span></p>
    <p class="lab-contact__mail">{{ lab_email }}</p>
  </div>
</section>

</div>

<script>
  /* Research boxes settle into place as they scroll into view. Without this script,
     or with reduced motion, everything is simply shown. */
  (function () {
    var boxes = document.querySelectorAll(".lab-area");
    if (!boxes.length || !("IntersectionObserver" in window)) return;
    if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
    document.documentElement.classList.add("lab-motion");
    var io = new IntersectionObserver(
      function (entries) {
        entries.forEach(function (entry) {
          if (!entry.isIntersecting) return;
          entry.target.classList.add("is-in");
          io.unobserve(entry.target);
        });
      },
      { rootMargin: "0px 0px -8% 0px", threshold: 0.15 }
    );
    boxes.forEach(function (box) {
      io.observe(box);
    });
  })();
</script>
