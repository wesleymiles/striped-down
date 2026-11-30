---
layout: blog.liquid
eleventyComputed:
  title: "{{ concerts | primaryArtist }} at {{ concerts.venue }}"
  description: "with {{ concerts | otherArtists }}"
tags:
  - post
  - concert
date: 2026-11-25
concerts:
  event-date: 2007-06-29
  venue: Blue Hills Bank Pavillion
  artist:
    - Wilco
    - Low
location:
  town: Boston
  state: Massachusetts
---

Terrible photos, but I was there! 



This was probably the first time I went to this venue. 


{% image "img/wilco-2007-06.jpg", "Wilco at Blue Hills Bank Pavilion", " " %}

{% image "img/wilco-2007-02.jpg", "Wilco at Blue Hills Bank Pavilion", " " %}
{% image "img/wilco-2007-03.jpg", "Wilco at Blue Hills Bank Pavilion", " " %}

