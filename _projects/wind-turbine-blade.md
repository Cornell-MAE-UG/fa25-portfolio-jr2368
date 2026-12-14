---
layout: project
title: "Wind Turbine Blade Design and Optimization"
description: "Aerodynamic design and experimental validation of a small-scale wind turbine."
image: /assets/images/wind-turbine/performance.svg
---

**Cornell University | MAE 4272 | Fall 2026**

## Project Overview

Our team designed and experimentally evaluated a small-scale wind turbine blade to maximize mechanical power extraction while satisfying structural and geometric constraints. The design operating point was a wind velocity of 10 m/s and a rotational speed of 1,500 RPM.

## Design Process

We applied blade element theory and selected a NACA 4412 airfoil with a tapered chord and variable pitch along the span. We translated the analytical geometry into CAD and evaluated predicted torque and bending stress to balance aerodynamic performance with structural reliability.

## Testing and Results

Variable-load wind tunnel testing across four wind velocities allowed us to evaluate mechanical power, tip speed ratio and power coefficient. Peak measured power was 3.315 W, exceeding our 2–3 W target, while peak measured efficiency was 14.8%, below the 20–35% target. Equipment limitations prevented testing at the original design point, motivating further testing and geometry refinement.

<figure>
  <img src="{{ '/assets/images/wind-turbine/performance.svg' | relative_url }}" alt="Peak measured power and efficiency compared with design targets" style="width:100%;max-width:760px;">
  <figcaption>Measured performance compared with design targets.</figcaption>
</figure>

{% assign cad = site.static_files | where: 'path', '/assets/images/wind-turbine/blade-cad.png' | first %}
{% if cad %}
<figure><img src="{{ cad.path | relative_url }}" alt="Final blade CAD model" style="width:100%;max-width:760px;"><figcaption>Final blade geometry.</figcaption></figure>
{% endif %}
{% assign test = site.static_files | where: 'path', '/assets/images/wind-turbine/wind-tunnel.png' | first %}
{% if test %}
<figure><img src="{{ test.path | relative_url }}" alt="Wind tunnel testing setup" style="width:100%;max-width:760px;"><figcaption>Experimental testing setup.</figcaption></figure>
{% endif %}

## My Contribution

My contribution focused on interpreting experimental aerodynamic performance, evaluating power coefficient versus tip speed ratio, comparing measured results with design objectives, and communicating potential sources of discrepancy and recommendations for future iterations.
