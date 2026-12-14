---
title: "Numerical simulations of tropical cyclone landfall"
collection: experience
type: "Research Internship"
permalink: /experience/oist_internship/
location: "Okinawa, Japan"
venue: "Okinawa Institute of Science and Technology (OIST)"
role: "Research Intern, Fluid Mechanics Unit"
date_text: "October 2026 – March 2027"
started: "2026-10"
summary: "I use idealized numerical simulations to investigate why tropical cyclones weaken at different rates as they move onshore despite nearly identical conditions at landfall."
excerpt: "I use idealized numerical simulations to investigate why tropical cyclones weaken at different rates as they move onshore despite nearly identical conditions at landfall."
---

**Research Intern, Fluid Mechanics Unit**<br>
Okinawa Institute of Science and Technology (OIST), Okinawa, Japan<br>
October 2026 – March 2027

I use idealized numerical simulations to investigate why tropical cyclones weaken at different rates as they move onshore despite nearly identical conditions at landfall.

{% assign decay_plot = site.static_files | where_exp: "file", "file.path contains '2026-12-14 15.50.58.png'" | first %}
{% assign moisture_plot = site.static_files | where_exp: "file", "file.path contains '2026-12-14 15.52.16.png'" | first %}

<figure>
  {% if decay_plot %}
  <a href="{{ decay_plot.path | relative_url | escape }}"><img src="{{ decay_plot.path | relative_url | escape }}" alt="Normalized maximum 10 m tangential wind over 48 hours after landfall for 121 simulations. Blue curves show the faster-decaying half and orange curves the slower half."></a>
  {% endif %}
  <figcaption>Even under the same landfall conditions, tropical cyclones can weaken at different rates. We found that differences in atmospheric moisture drive this divergence. Where do these moisture differences come from?</figcaption>
</figure>

<figure>
  {% if moisture_plot %}
  <a href="{{ moisture_plot.path | relative_url | escape }}"><img src="{{ moisture_plot.path | relative_url | escape }}" alt="Cloud Model 1 experiments comparing the control runs with runs in which moisture and winds are equalized in a selected region."></a>
  {% endif %}
  <figcaption>To trace the origin of these differences, I’m running sensitivity experiments in Cloud Model 1 (CM1). I adjust the water vapor content in selected regions and track how the changes affect the rate at which each storm weakens.{% if moisture_plot %} <a href="{{ moisture_plot.path | relative_url | escape }}">View full-size figure</a>{% endif %}</figcaption>
</figure>

### Research interests during the internship

- Numerical modeling of tropical cyclones
- Tropical cyclone dynamics and landfall processes
- Research communication in an international research environment

### Offer Letter

<iframe
  src="/files/Offer_Letter.pdf"
  width="100%"
  height="900px"
  style="border: none;">
</iframe>

[Open the offer letter in a new tab](/files/Offer_Letter.pdf)
