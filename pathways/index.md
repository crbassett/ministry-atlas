---
layout: default
title: "Pathways"
permalink: /pathways/
---

<div class="container-md py-4 py-md-5">
  {% include site-header.html %}
  <main>
    <h1 class="text-body-emphasis"><i class="bi bi-signpost-split me-2"></i>Pathways</h1>
    <p class="fs-5 col-md-8">Curated reading sequences that guide you through chapters across multiple field guides.</p>

    <hr class="col-3 col-md-2 mb-5">

    {% if site.data.pathways %}
      {% for pathway_entry in site.data.pathways %}
        {% assign pathway_data = pathway_entry[1] %}
        <div class="mb-4">
          <h2 class="text-body-emphasis">
            <a href="{{ '/pathways/' | append: pathway_data.slug | append: '/' | relative_url }}" class="text-decoration-none">
              {{ pathway_data.title }}
            </a>
          </h2>
          {% if pathway_data.subtitle %}
            <p>{{ pathway_data.subtitle }}</p>
          {% endif %}
        </div>
      {% endfor %}
    {% else %}
      <p class="text-body-secondary">Coming soon.</p>
    {% endif %}
  </main>
</div>
