---
layout: default
title: "Home"
---

<div class="container-md py-4 py-md-5">
  {% include site-header.html %}
  <main>
    <h1 class="text-body-emphasis">Ministry Atlas</h1>
    <p class="fs-5 col-md-8">Field guides and pathways for ministry at Our Redeemer. Find the guide you need or follow a pathway to get started.</p>

    <hr class="col-3 col-md-2 mb-5">

    <div class="row g-5">
      <div class="col-md-6">
        <h2 class="text-body-emphasis"><i class="bi {{ site.data.site.icons.field_guides }} me-2"></i>Field Guides</h2>
        <p>In-depth guides for ministry programs and practices.</p>
        <ul class="list-unstyled ps-0">
          {% for guide_entry in site.data.guides %}
            {% assign guide_data = guide_entry[1] %}
            <li>
              <a class="d-flex align-items-center gap-2 text-decoration-none mb-1" href="{{ '/guides/' | append: guide_data.slug | append: '/' | relative_url }}">
                <i class="bi bi-arrow-right-circle"></i>
                {{ guide_data.title }}
              </a>
            </li>
          {% endfor %}
        </ul>
        <a href="{{ '/guides/' | relative_url }}" class="d-flex align-items-center gap-2 text-decoration-none">
          <i class="bi bi-arrow-right-circle"></i> Browse all field guides
        </a>
      </div>

      <div class="col-md-6">
        <h2 class="text-body-emphasis"><i class="bi {{ site.data.site.icons.pathways }} me-2"></i>Pathways</h2>
        <p>Curated reading sequences across field guides.</p>
        {% if site.data.pathways %}
          <ul class="list-unstyled ps-0">
            {% for pathway_entry in site.data.pathways %}
              {% assign pathway_data = pathway_entry[1] %}
              <li>
                <a class="d-flex align-items-center gap-2 text-decoration-none mb-1" href="{{ '/pathways/' | append: pathway_data.slug | append: '/' | relative_url }}">
                  <i class="bi bi-arrow-right-circle"></i>
                  {{ pathway_data.title }}
                </a>
              </li>
            {% endfor %}
          </ul>
          <a href="{{ '/pathways/' | relative_url }}" class="d-flex align-items-center gap-2 text-decoration-none">
            <i class="bi bi-arrow-right-circle"></i> Browse all pathways
          </a>
        {% else %}
          <p class="text-body-secondary">Coming soon.</p>
        {% endif %}
      </div>
    </div>
  </main>
</div>
