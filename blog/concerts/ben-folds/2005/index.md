---
layout: blog.liquid
eleventyComputed:
  title: "{{ concerts | primaryArtist }} at {{ concerts.venue }}"
  description: "with {{ concerts | otherArtists }}"
tags:
  - post
  - concert
date: 2026-11-29
concerts:
  event-date: 2005-11-06
  venue: Orpheum Theatre
  artist:
    - Ben Folds
    - The Fray
    - Yut
location:
  town: Boston
  state: Massachusetts
---

A last-minute scalped-ticket affair that happened a few months after I moved to this town. Seeing random shows like this confirmed that I'd made the right decision. 

<div class="grid bleed">
{% image "img/ben-folds-08.jpg", "Ben Folds at Orpheum Theatre", " " %}
</div>

{% image "img/ben-folds-01.jpg", "Ben Folds at Orpheum Theatre", " " %}
{% image "img/ben-folds-02.jpg", "Ben Folds at Orpheum Theatre", " " %}
{% image "img/ben-folds-04.jpg", "Ben Folds at Orpheum Theatre", " " %}
{% image "img/ben-folds-05.jpg", "Ben Folds at Orpheum Theatre", " " %}
{% image "img/ben-folds-06.jpg", "Ben Folds at Orpheum Theatre", " " %}


