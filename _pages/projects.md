---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
personal_page: true
---

## DrawBZ

When I was comparing spectra from different crystals, I kept redrawing their Brillouin zones by hand. I wrote **DrawBZ**, a small Python tool that builds the bulk and surface Brillouin zones from a crystal structure.

[View the code](https://github.com/Zijia-Cheng/DrawBZ) · [Read the project note]({{ '/posts/2022/07/blog-post-1/' | relative_url }})

## From data to figures

In spectroscopy, the hard part is often deciding what two measurements can tell you when you put them side by side. My [research notes]({{ '/research/' | relative_url }}) show how that plays out in materials ranging from elemental arsenic to kagome magnets.

I’m interested in a related problem in quantitative modeling: how to construct a feature, test whether it holds up, and distinguish a reproducible signal from a coincidence.

## Notes

<div class="paper-list">
  {% for post in site.posts %}
  <article class="paper-card">
    <div class="paper-card__body">
      <p class="paper-card__meta"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %Y" }}</time></p>
      <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
    </div>
    {% if post.cover %}
    <figure class="paper-figure">
      <a href="{{ post.url | relative_url }}"><img src="{{ post.cover | relative_url }}" alt="{{ post.cover_alt | escape }}" loading="lazy" decoding="async"></a>
    </figure>
    {% endif %}
  </article>
  {% endfor %}
</div>
