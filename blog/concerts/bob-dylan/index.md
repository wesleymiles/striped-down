---
layout: blog.liquid
eleventyComputed:
  title: "{{ concerts | primaryArtist }} at {{ concerts.venue }}"
  description: "with {{ concerts | otherArtists }}"
tags:
  - post
  - concert
date: 2026-11-24
concerts:
  event-date: 2013-07-20
  venue: Comcast Center
  artist:
    - Bob Dylan
    - Wilco
    - My Morning Jacket
    - Ryan Bingham
location:
  town: Mansfield
  state: Massachusetts
---

The star of the show this night was a homemade batch of brownies. I was playing designated driver, so I have more memory of the show than the other crew, but not much, as I had to tend to babysitting duties. Too bad, it was quite a lineup. I did capture some nice skies.


<!-- <div class="grid cols-2 bleed"> -->
{% image "img/bob-dylan-01.jpg", "Bob Dylan at Comcast Center", " " %}
{% image "img/bob-dylan-02.jpg", "Bob Dylan at Comcast Center", " " %}
{% image "img/bob-dylan-03.jpg", "Bob Dylan at Comcast Center", " " %}
{% image "img/bob-dylan-04.jpg", "Bob Dylan at Comcast Center", " " %}


{% image "img/bob-dylan-05.jpg", "Bob Dylan at Comcast Center", " " %}
