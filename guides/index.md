---
layout: default
title: "Field Guides"
permalink: /guides/
---

<div class="container-md py-4 py-md-5">
  {% include site-header.html %}
  <main>
    <h1 class="text-body-emphasis"><i class="bi {{ site.data.site.icons.field_guides }} me-2"></i>Field Guides</h1>
    <p class="fs-5 col-md-8">In-depth guides for ministry programs and practices at Our Redeemer.</p>

    <hr class="col-3 col-md-2 mb-5">

    {% for guide_entry in site.data.guides %}
      {% assign guide_data = guide_entry[1] %}
      {% include first-chapter.html guide=guide_data.slug %}

      <div class="mb-5">
        <div class="row g-4 align-items-start">
          {% if guide_data.cover_icon %}
            <div class="col-md-3">
              <div class="card bg-body-secondary border-0 rounded-3 text-center py-4" aria-hidden="true">
                <div class="card-body">
                  <i class="bi {{ guide_data.cover_icon }} display-4 text-body-tertiary"></i>
                </div>
              </div>
            </div>
          {% endif %}
          <div class="{% if guide_data.cover_icon %}col-md-9{% endif %}">
            <h2 class="text-body-emphasis">
              <a href="{{ '/guides/' | append: guide_data.slug | append: '/' | relative_url }}" class="text-decoration-none">
                {{ guide_data.title }}
              </a>
            </h2>
            {% if guide_data.subtitle %}
              <p>{{ guide_data.subtitle }}</p>
            {% endif %}
            {% if first_chapter %}
              <a href="{{ '/guides/' | append: guide_data.slug | append: '/' | append: first_chapter.slug | append: '/' | relative_url }}" class="d-flex align-items-center gap-2 text-decoration-none">
                <i class="bi bi-arrow-right-circle"></i> Start reading
              </a>
            {% else %}
              <a href="{{ '/guides/' | append: guide_data.slug | append: '/' | relative_url }}" class="d-flex align-items-center gap-2 text-decoration-none">
                <i class="bi bi-arrow-right-circle"></i> Start reading
              </a>
            {% endif %}
          </div>
        </div>
      </div>
    {% endfor %}
  </main>
</div>
