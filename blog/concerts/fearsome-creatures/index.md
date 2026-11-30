---
layout: blog.liquid
eleventyComputed:
  title: "{{ concerts | primaryArtist }} at {{ concerts.venue }}"
tags:
  - post
  - concert
date: 2026-11-28
concerts:
  event-date: 2010-01-18
  venue: Some basement
  artist: Fearsome Creatures
location:
  town: Baltimore
  state: Maryland
---

Some shaky photos from a basement show in Baltimore. Fearsome Creatures was a folky female-fronted DIY crew in the indie scene.



{% image "img/fearsome-creatures-01.jpg", "Fearsome Creatures at Some basement", " " %}

{% image "img/fearsome-creatures-02.jpg", "Fearsome Creatures at Some basement", " " %}
