---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: false
classes: wide
author_links:
  "Sepehr Assadi": "https://sepehr.assadi.info/"
  "Nikhil Ayyadevara": "https://scholar.google.com/citations?user=7ZqLL2YAAAAJ&hl=en"
  "Nikhil Bansal": "https://bansal.engin.umich.edu/"
  "Vincent Cohen-Addad": "https://www.di.ens.fr/~vcohen/"
  "Nirmit Joshi": "https://nirmitj6.github.io/static-webpage/"
  "David Saulpic": "https://www.normalesup.org/~saulpic/"
  "Chris Schwiegelshohn": "https://cs.au.dk/~schwiegelshohn/"
  "Vihan Shah": "https://vihanshah72.github.io/"
  "Sahil Singla": "https://faculty.cc.gatech.edu/~ssingla7/"
  "Siddharth M. Sundaram": "https://aco.gatech.edu/users/siddharth-sundaram"
  "Sudarshan Shyam": "https://sudarshanshy.github.io/"
  "Erik Waingarten": "https://sites.google.com/site/erikwaing/home"
  "David Woodruff": "https://www.cs.cmu.edu/~dwoodruf/"
  "Kunal Agrawal": "https://www.cse.wustl.edu/~kunal/"
  "Owen Druzgal": "https://www.linkedin.com/in/owen-druzgal-b00b872a8"
  "Jinhao Zhao": "https://www.moeheart.cn/"
  "Aditya Anand": "https://sites.google.com/view/aditya-anand17/home"
  "Jonathan Conroy": "https://jonathan-conroy.github.io/"
  "Ian DeHaan": "https://ian.how/"
  "Gary Hoppenworth": "https://garytho.github.io/"
  "Chaitanya Nalam": "https://nalamchaitanya.github.io/"
under_submission:
  - title: "A $(4m - 5)$-Competitive Deterministic Algorithm for Online Transportation"
    citation: "Aditya Anand, Jonathan Conroy, Ian DeHaan, Gary Hoppenworth, Chaitanya Nalam"
  - title: "The Price of Capacities for Clustering Coresets"
    citation: "Chris Schwiegelshohn, Sudarshan Shyam"
    paperurl: "https://arxiv.org/abs/2612.07399"
    summary: >-
      We obtain optimal coreset sizes, up to logarithmic factors, for capacitated clustering in Euclidean spaces. We show that capacity constraints can require larger coresets than unconstrained clustering—the first work to identify this gap.
---

<script>
  (function () {
    var savedTheme = localStorage.getItem("site-theme");
    var prefersLight = window.matchMedia && window.matchMedia("(prefers-color-scheme: light)").matches;
    document.documentElement.setAttribute("data-theme", savedTheme || (prefersLight ? "light" : "dark"));
  })();
</script>

<div class="publications-archive-page">
  <header class="publications-archive__topbar">
    <a href="{{ '/' | relative_url }}"><span aria-hidden="true">←</span> Home</a>
    <button class="theme-toggle publications-theme-toggle" type="button" aria-label="Switch to light mode" aria-pressed="false">
      <i class="fas fa-sun theme-toggle__icon" aria-hidden="true"></i>
    </button>
  </header>

  <header class="publications-archive__intro">
    <h1>All publications</h1>
    <p>Research papers and preprints. Authors are listed alphabetically.</p>
  </header>

  <div class="publication-order" role="group" aria-label="Publication ordering" hidden>
    <button class="publication-order__button" type="button" data-publication-order="date" aria-pressed="true" aria-controls="publications-results">Chronological</button>
    <button class="publication-order__button" type="button" data-publication-order="topic" aria-pressed="false" aria-controls="publications-results">By topic</button>
  </div>
  <p class="publication-order__description" id="publication-order-description" aria-live="polite">Newest first.</p>

  {% assign all_papers = site.publications | concat: site.preprints | sort: 'date' | reverse %}
  <div id="publications-results">
  <ol class="publications-archive__list" id="publications-date-list">
    {% for paper in all_papers %}
      <li class="publication-archive-card" data-topic="{{ paper.topic | default: 'Other research' | escape }}">
        <div class="publication-archive-card__header">
          {% if paper.paperurl %}
            <a class="publication-archive-card__title" href="{{ paper.paperurl }}">{{ paper.title }}</a>
          {% else %}
            <span class="publication-archive-card__title">{{ paper.title }}</span>
          {% endif %}
          <span class="publication-archive-card__venue">
            {% if paper.venue_display %}
              {{ paper.venue_display }}
            {% elsif paper.collection == 'preprints' %}
              Preprint {{ paper.date | date: "%Y" }}
            {% else %}
              {{ paper.venue }} {{ paper.date | date: "%Y" }}
            {% endif %}
          </span>
        </div>

        {% if paper.citation %}
          {% assign authors = paper.citation | split: ', ' %}
          <p class="publication-archive-card__authors">with
            {% for author in authors %}
              {% assign author_url = page.author_links[author] %}
              {% if author_url %}<a href="{{ author_url }}">{{ author }}</a>{% else %}{{ author }}{% endif %}{% unless forloop.last %}{% if forloop.length == 2 %} and {% elsif forloop.rindex == 2 %}, and {% else %}, {% endif %}{% endunless %}
            {% endfor %}
          </p>
        {% endif %}

        {% if paper.paperurl or paper.leanurl or paper.summary %}
          <div class="paper-actions">
            {% if paper.summary %}
              <button class="paper-summary-toggle" type="button" aria-expanded="false" aria-controls="publication-summary-{{ forloop.index }}"><span class="paper-summary-toggle__icon" aria-hidden="true">+</span> Summary</button>
            {% endif %}
            {% if paper.paperurl %}
              <a class="paper-link" href="{{ paper.paperurl }}" aria-label="View on arXiv"><i class="ai ai-arxiv" aria-hidden="true"></i><span>arXiv</span></a>
            {% endif %}
            {% if paper.leanurl %}
              <a class="paper-link paper-link--lean" href="{{ paper.leanurl }}" aria-label="View Lean formalization on GitHub"><i class="fab fa-github" aria-hidden="true"></i><span>Lean</span></a>
            {% endif %}
          </div>
        {% endif %}

        {% if paper.summary %}
          <div class="paper-summary-box" id="publication-summary-{{ forloop.index }}" hidden>
            {{ paper.summary }}
          </div>
        {% endif %}
      </li>
    {% endfor %}
  </ol>
  <div class="publications-topic-groups" id="publications-topic-groups" hidden></div>
  </div>

  <section class="publications-archive__submissions" aria-labelledby="under-submission-title">
    <h2 id="under-submission-title">In submission</h2>
    <ol class="publications-archive__list">
      {% for paper in page.under_submission %}
        <li class="publication-archive-card">
          <div class="publication-archive-card__header">
            {% if paper.paperurl %}
              <a class="publication-archive-card__title" href="{{ paper.paperurl }}">{{ paper.title }}</a>
            {% else %}
              <span class="publication-archive-card__title">{{ paper.title }}</span>
            {% endif %}
            <span class="publication-archive-card__venue">In submission</span>
          </div>

          {% assign authors = paper.citation | split: ', ' %}
          <p class="publication-archive-card__authors">with
            {% for author in authors %}
              {% assign author_url = page.author_links[author] %}
              {% if author_url %}<a href="{{ author_url }}">{{ author }}</a>{% else %}{{ author }}{% endif %}{% unless forloop.last %}{% if forloop.length == 2 %} and {% elsif forloop.rindex == 2 %}, and {% else %}, {% endif %}{% endunless %}
            {% endfor %}
          </p>
          {% if paper.paperurl or paper.leanurl or paper.summary %}
            <div class="paper-actions">
              {% if paper.summary %}
                <button class="paper-summary-toggle" type="button" aria-expanded="false" aria-controls="submission-summary-{{ forloop.index }}"><span class="paper-summary-toggle__icon" aria-hidden="true">+</span> Summary</button>
              {% endif %}
              {% if paper.paperurl %}
                <a class="paper-link" href="{{ paper.paperurl }}" aria-label="View on arXiv"><i class="ai ai-arxiv" aria-hidden="true"></i><span>arXiv</span></a>
              {% endif %}
              {% if paper.leanurl %}
                <a class="paper-link paper-link--lean" href="{{ paper.leanurl }}" aria-label="View Lean formalization on GitHub"><i class="fab fa-github" aria-hidden="true"></i><span>Lean</span></a>
              {% endif %}
            </div>
          {% endif %}
          {% if paper.summary %}
            <div class="paper-summary-box" id="submission-summary-{{ forloop.index }}" hidden>
              {{ paper.summary }}
            </div>
          {% endif %}
        </li>
      {% endfor %}
    </ol>
  </section>
</div>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    var controls = document.querySelector(".publication-order");
    var dateList = document.getElementById("publications-date-list");
    var topicGroups = document.getElementById("publications-topic-groups");
    var description = document.getElementById("publication-order-description");

    if (!controls || !dateList || !topicGroups || !description) {
      return;
    }

    /* Move the original cards, preserving summaries, links, and rendered math. */
    var cards = Array.from(dateList.children);
    var topics = [
      "Data compression & coresets",
      "Load balancing & online algorithms",
      "Streaming algorithms",
      "Learning & query complexity"
    ];
    cards.forEach(function (card) {
      var topic = card.getAttribute("data-topic") || "Other research";
      card.setAttribute("data-topic", topic);
      if (topics.indexOf(topic) === -1) {
        topics.push(topic);
      }
    });

    var groups = new Map();
    topics.forEach(function (topic, index) {
      if (!cards.some(function (card) { return card.getAttribute("data-topic") === topic; })) {
        return;
      }
      var section = document.createElement("section");
      section.className = "publications-topic-group";
      var heading = document.createElement("h2");
      heading.className = "publications-topic-group__title";
      heading.id = "publications-topic-title-" + index;
      heading.textContent = topic;
      section.setAttribute("aria-labelledby", heading.id);
      var list = document.createElement("ol");
      list.className = "publications-archive__list";
      section.appendChild(heading);
      section.appendChild(list);
      topicGroups.appendChild(section);
      groups.set(topic, list);
    });

    function setOrder(order) {
      var byTopic = order === "topic";
      cards.forEach(function (card) {
        var destination = byTopic ? groups.get(card.getAttribute("data-topic")) : dateList;
        destination.appendChild(card);
      });
      dateList.hidden = byTopic;
      topicGroups.hidden = !byTopic;
      controls.querySelectorAll("[data-publication-order]").forEach(function (button) {
        button.setAttribute("aria-pressed", button.getAttribute("data-publication-order") === order ? "true" : "false");
      });
      description.textContent = byTopic ? "Grouped by topic; newest first within each group." : "Newest first.";
    }

    controls.querySelectorAll("[data-publication-order]").forEach(function (button) {
      button.addEventListener("click", function () {
        setOrder(button.getAttribute("data-publication-order"));
      });
    });
    controls.hidden = false;
  });
</script>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    var summaryButtons = document.querySelectorAll(".paper-summary-toggle");

    summaryButtons.forEach(function (summaryButton) {
      var summaryId = summaryButton.getAttribute("aria-controls");
      var summary = document.getElementById(summaryId);
      var summaryIcon = summaryButton.querySelector(".paper-summary-toggle__icon");

      if (!summary) {
        return;
      }

      summaryButton.addEventListener("click", function () {
        var willOpen = summaryButton.getAttribute("aria-expanded") !== "true";
        summaryButton.setAttribute("aria-expanded", willOpen ? "true" : "false");
        summary.hidden = !willOpen;

        if (summaryIcon) {
          summaryIcon.textContent = willOpen ? "−" : "+";
        }
      });
    });
  });
</script>

<script>
  (function () {
    var button = document.querySelector(".publications-theme-toggle");
    var icon = button ? button.querySelector(".theme-toggle__icon") : null;

    if (!button) {
      return;
    }

    function setTheme(theme) {
      var isLight = theme === "light";
      document.documentElement.setAttribute("data-theme", theme);
      localStorage.setItem("site-theme", theme);
      button.setAttribute("aria-label", isLight ? "Switch to dark mode" : "Switch to light mode");
      button.setAttribute("aria-pressed", isLight ? "true" : "false");

      if (icon) {
        icon.className = isLight ? "fas fa-moon theme-toggle__icon" : "fas fa-sun theme-toggle__icon";
      }
    }

    setTheme(document.documentElement.getAttribute("data-theme") || "dark");

    button.addEventListener("click", function () {
      setTheme(document.documentElement.getAttribute("data-theme") === "light" ? "dark" : "light");
    });
  })();
</script>



