---
layout: project
title: "Wind Turbine Blade Design and Optimization"
description: "Aerodynamic design and experimental validation of a small-scale wind turbine."
---

<div style="max-width:980px;margin:0 auto;line-height:1.65;">
<p style="font-family:system-ui,sans-serif;color:#64748b;font-size:0.95rem;margin:0 0 24px;"><strong>Cornell University &middot; MAE 4272 &middot; Fall 2026</strong></p>
<h2 style="font-size:1.55rem;margin:28px 0 8px;">Project Overview</h2>
<p style="margin:0 0 16px;">Our team designed and experimentally evaluated a small-scale wind turbine blade to maximize mechanical power extraction while satisfying structural and geometric constraints. The design operating point was a wind velocity of 10 m/s and a rotational speed of 1,500 RPM.</p>
<h2 style="font-size:1.55rem;margin:28px 0 8px;">Design Process</h2>
<p style="margin:0 0 16px;">We applied blade element theory and selected a NACA 4412 airfoil with a tapered chord and variable pitch along the span. We translated the analytical geometry into CAD and evaluated predicted torque and bending stress to balance aerodynamic performance with structural reliability.</p>
<h2 style="font-size:1.55rem;margin:28px 0 8px;">Testing and Results</h2>
<p style="margin:0 0 16px;">Variable-load wind tunnel testing across four wind velocities allowed us to evaluate mechanical power, tip speed ratio and power coefficient. Peak measured power was 3.315 W, exceeding our 2–3 W target, while peak measured efficiency was 14.8%, below the 20–35% target. Equipment limitations prevented testing at the original design point, motivating further testing and geometry refinement.</p>
<div style="display:flex;flex-wrap:wrap;gap:12px;margin:24px 0;font-family:system-ui,sans-serif;">
<div style="flex:1;min-width:145px;padding:18px;border:1px solid #cbd5e1;border-radius:8px;"><strong style="font-size:1.65rem;display:block;">3.315 W</strong><span style="font-size:.85rem;">Peak mechanical power</span></div>
<div style="flex:1;min-width:145px;padding:18px;border:1px solid #cbd5e1;border-radius:8px;"><strong style="font-size:1.65rem;display:block;">14.8%</strong><span style="font-size:.85rem;">Peak measured efficiency</span></div>
<div style="flex:1;min-width:145px;padding:18px;border:1px solid #cbd5e1;border-radius:8px;"><strong style="font-size:1.65rem;display:block;">2.7</strong><span style="font-size:.85rem;">TSR at peak measured efficiency</span></div>
</div>
<figure style="margin:24px 0;padding:20px;border:1px solid #cbd5e1;border-radius:8px;font-family:system-ui,sans-serif;">
<strong>Measured performance vs. design targets</strong>
<div style="margin-top:12px;font-size:.9rem;">Peak measured efficiency &mdash; 14.8%</div><div style="height:12px;background:#e2e8f0;border-radius:4px;"><div style="height:12px;width:42.2857%;background:#2563eb;border-radius:4px;"></div></div>
<div style="margin-top:12px;font-size:.9rem;">Minimum target &mdash; 20%</div><div style="height:12px;background:#e2e8f0;border-radius:4px;"><div style="height:12px;width:57.1429%;background:#64748b;border-radius:4px;"></div></div>
<div style="margin-top:12px;font-size:.9rem;">Upper target &mdash; 35%</div><div style="height:12px;background:#e2e8f0;border-radius:4px;"><div style="height:12px;width:100%;background:#64748b;border-radius:4px;"></div></div>
<figcaption style="font-size:.8rem;margin-top:14px;">Comparison of peak measured power coefficient with the target range; not a full experimental curve.</figcaption></figure>
{% assign asset = site.static_files | where: 'path', '/assets/images/wind-turbine/blade-cad.png' | first %}
{% if asset %}
<figure style="margin:24px 0;"><img src="{{ asset.path | relative_url }}" alt="Final blade CAD model" style="max-width:100%;height:auto;"><figcaption>Final blade CAD model</figcaption></figure>
{% endif %}
{% assign asset = site.static_files | where: 'path', '/assets/images/wind-turbine/wind-tunnel.png' | first %}
{% if asset %}
<figure style="margin:24px 0;"><img src="{{ asset.path | relative_url }}" alt="Wind tunnel testing setup" style="max-width:100%;height:auto;"><figcaption>Wind tunnel testing setup</figcaption></figure>
{% endif %}
<h2 style="font-size:1.55rem;margin:28px 0 8px;">My Contribution</h2>
<p style="margin:0 0 16px;">My contribution focused on interpreting experimental aerodynamic performance, evaluating power coefficient versus tip speed ratio, comparing measured results with design objectives, and communicating potential sources of discrepancy and recommendations for future iterations.</p>
</div>
