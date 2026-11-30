---
layout: blog.liquid
eleventyComputed:
  title: "{{ concerts | primaryArtist }} at {{ concerts.venue }}"
  description: "with {{ concerts | otherArtists }}"
tags:
  - post
  - concert
date: 2026-09-01
concerts:
  event-date: 2005-06-05
  venue: Bank of America Pavilion
  artist: 
    - Radiohead
    - Willy Mason
location:
  town: Boston
  state: Massachusetts 
---

On the *Hail to the Thief* tour at the Pavillion. An early show in my Boston days; a taste of life in a big city where big acts roll through frequently.  


<div class="grid bleed">
{% image "img/RADIOHEAD_20.jpg", "Radiohead on stage", " " %}
</div>


{% image "img/RADIOHEAD_07.jpg", "Radiohead performing at the Tweeter Center, Mansfield", " " %}

{% image "img/RADIOHEAD_09.jpg", "Radiohead on stage during the Hail to the Thief tour", " " %}

{% image "img/RADIOHEAD_14.jpg", "Radiohead live at the Tweeter Center", " " %}



{% image "img/RADIOHEAD_33.jpg", "Radiohead live, purple stage lighting", " " %}

{% image "img/RADIOHEAD_39.jpg", "Thom Yorke in green shirt and blue pants at the Tweeter Center", " " %}
