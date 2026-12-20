---
layout: default
title: Work
permalink: /work/
---

## Research

<article class="entry" markdown="1">
<div class="entry-head">
  <h3>Relative orbit determination for the SATURN formation</h3>
  <span class="dates">2026 – present</span>
</div>
<p class="role">MSc thesis at OHB Italia, supervised by Prof. M. Lavagna</p>

SATURN is a formation of three SAR CubeSats flying in an along-track train, part of ASI's ALCOR program. Using the
spacecraft together as a bistatic radar requires the relative positions between them to be known very precisely.

For my MSc thesis I built the relative orbit determination pipeline in Python on ESA's GODOT. It processes
carrier-phase differential GNSS measurements from the receivers on two spacecraft with a batch square-root
information filter, resolves the integer carrier-phase ambiguities, monitors integrity, and detects cycle slips with
combined geometry-free and Melbourne–Wübbena tests. I tested it in Monte Carlo campaigns covering drag, receiver
noise, multipath, maneuvers and GNSS outages, where it reached millimeter-level relative accuracy, and on GRACE-FO and
Swarm flight data, where it reached the centimeter level. I also studied how inter-satellite link ranging supports
relative navigation during GNSS outages.
</article>

## Publications

{% include entries.html items=site.data.publications %}

## Projects

{% include entries.html items=site.data.projects %}
