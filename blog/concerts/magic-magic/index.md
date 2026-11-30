---
layout: blog.liquid
eleventyComputed:
  title: "{{ concerts | primaryArtist }} at {{ concerts.venue }}"
  description: "with {{ concerts | otherArtists }}"
tags:
  - post
  - concert
date: 2026-10-23
concerts:
  event-date: 2010-09-10
  venue: "TT the Bear's Place"
  artist:
    - Magic Magic
    - Miniature Tigers
    - The Spinto Band
    - Mount Peru
location:
  town: Cambridge
  state: Massachusetts
---

<div class="grid bleed">
</div>

## Spinto Band

{% image "img/spinto-band-1.jpg", "The Spinto Band at TT the Bear's Place", " " %}
{% image "img/spinto-band-2.jpg", "The Spinto Band at TT the Bear's Place", " " %}
{% image "img/spinto-band-3.jpg", "The Spinto Band at TT the Bear's Place", " " %}
{% image "img/spinto-band-4.jpg", "The Spinto Band at TT the Bear's Place", " " %}
{% image "img/spinto-band-5.jpg", "The Spinto Band at TT the Bear's Place", " " %}


## Miniature Tigers

{% image "img/miniature-tigers-1.jpg", "Miniature Tigers at TT the Bear's Place", " " %}
{% image "img/miniature-tigers-2.jpg", "Miniature Tigers at TT the Bear's Place", " " %}
{% image "img/miniature-tigers-3.jpg", "Miniature Tigers at TT the Bear's Place", " " %}
{% image "img/miniature-tigers-4.jpg", "Miniature Tigers at TT the Bear's Place", " " %}
{% image "img/miniature-tigers-5.jpg", "Miniature Tigers at TT the Bear's Place", " " %}
{% image "img/miniature-tigers-6.jpg", "Miniature Tigers at TT the Bear's Place", " " %}


## Magic Magic

{% image "img/magic-magic-01.jpg", "Magic Magic at TT the Bear's Place", " " %}
{% image "img/magic-magic-02.jpg", "Magic Magic at TT the Bear's Place", " " %}
{% image "img/magic-magic-03.jpg", "Magic Magic at TT the Bear's Place", " " %}
{% image "img/magic-magic-04.jpg", "Magic Magic at TT the Bear's Place", " " %}
{% image "img/magic-magic-05.jpg", "Magic Magic at TT the Bear's Place", " " %}


