---
layout: default
---

I am a space engineering MSc student at Politecnico di Milano, graduating in April 2027. At OHB Italia I work on
precise orbit determination, and my thesis is the relative orbit determination pipeline for SATURN, a formation of
three SAR CubeSats. My interests are estimation, flight dynamics and space domain awareness.

## Experience

{% include entries.html items=site.data.experience %}

## Education

{% include entries.html items=site.data.education %}

## Skills

<dl class="skills">
{% for group in site.data.skills %}
  <dt>{{ group.name }}</dt>
  <dd>{{ group.items }}</dd>
{% endfor %}
</dl>
