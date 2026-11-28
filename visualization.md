---
layout: default
title: Visualization
---

# Visualization

Flight traffic information and noise metric contours are visualized in a web application providing 3D geospatial views, built on the [deck.gl](https://deck.gl) library. Historic visualizations draw archived trajectories from the database; real-time visualizations draw streaming trajectories from Kafka.

<div class="card" style="border: 2px solid var(--accent); background: var(--accent-light); padding: 1.5rem; border-radius: 6px; margin: 1.5rem 0;" markdown="0">
  <p><strong><a href="https://www.aircraft-noise.org">Open the Geospatial Visualization application</a></strong> to see historic traffic patterns over the San Francisco Bay Area metroplex in 3D.</p>
</div>

## Why this is part of the system, not a presentation of it

Given the interdependencies between noise levels perceived on the ground and the air traffic patterns that generate them, sharing results through visualization with broad communities of stakeholders is a goal of the project in its own right: a common understanding reached faster leads to better decisions.

Rendering a full day of flights including every aircraft position across the entire Bay Area requires low-latency access to a great deal of data, which is why the database holds specialized trajectory representations optimized for visualization and particularly for animation, alongside the 4D LineStrings used for analysis.

## Real-time noise and overflights together

Real-time access to both sound-level and ADS-B data produced an unanticipated benefit. A second web application displays sound-level metrics overlaid with the times of closest approach of aircraft, marked as vertical lines against the noise trace.

Watching that visualization while simultaneously hearing the aircraft pass overhead turns out to be a powerful way to generate ideas and form hypotheses about how and when overflights produce annoyance.
