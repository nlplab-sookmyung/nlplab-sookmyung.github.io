---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 2
---

<!-- _pages/publications.md — list styles live in assets/css/main.scss ("Publication list") -->

<div class="publications">

{% bibliography %}

</div>

<script>
  /* Each paper's title links to its page: the HTML link from the BibTeX entry
     if there is one, otherwise its DOI. The HTML/DOI buttons are then folded
     away. Without this script the buttons stay visible under each entry. */
  (function () {
    document.querySelectorAll(".publications ol.bibliography > li").forEach(function (li) {
      var title = li.querySelector(".title");
      if (!title || title.querySelector("a")) return;
      var buttons = Array.prototype.slice.call(li.querySelectorAll(".links a.btn"));
      var named = function (label) {
        return buttons.filter(function (a) {
          return a.textContent.trim().toUpperCase() === label;
        });
      };
      var html = named("HTML");
      var doi = named("DOI");
      var source = html[0] || doi[0];
      if (!source || !source.getAttribute("href")) return;
      var link = document.createElement("a");
      link.href = source.href;
      link.target = "_blank";
      link.rel = "noopener";
      while (title.firstChild) link.appendChild(title.firstChild);
      title.appendChild(link);
      html.concat(doi).forEach(function (a) {
        a.classList.add("is-folded");
      });
    });
  })();
</script>
